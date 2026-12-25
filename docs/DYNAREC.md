# DynaRec Multi-Pass Architecture & Invariants (`src/dynarec/`)

This document covers the compilation pipeline, host ABI register contracts, flag optimization passes, memory-ordering barriers, and emitter invariants shared across Box64's four dynamic recompiler backends (`arm64`, `rv64`, `la64`, and `ppc64le`).

---

## 1. Directory & File Structure

| Path | Role |
| :--- | :--- |
| `src/dynarec/dynarec_native.c` | `FillBlock64()` / `fill_block64()`: 4-pass block compiler state machine, CFG/predecessor construction, backward flag liveness (`updateNeed`), block allocation, `X31_hash_code` verification, and icache flush. |
| `src/dynarec/dynarec_native_pass.c` | Shared instruction-walk loop (`native_pass()`), compiled **four separate times** per backend with `#define STEP 0`, `1`, `2`, `3` (`STEPNAME(native_pass)` → `native_pass0`..`native_pass3`). |
| `src/dynarec/dynarec_private.h` | Target-independent `instruction_x64_t` metadata, `X_*` flag bitmasks, `SF_*` state flags, and `BARRIER_*` constants. |
| `src/dynarec/dynarec_helper.h` | `STRONGMEM` (`SMREAD`, `SMWRITE`, `SMWRITE2`, `WILLWRITE`, `SMSTART`, `SMEND`) and `AREFLAGSNEEDED()` macros. |
| `src/dynarec/<arch>/<arch>_mapping.h` | Host GPR/SIMD mapping (`xRAX`–`xR15`, `xFlags`, `xRIP`, `xEmu`, `xSavedSP`, `x87pc`, `x1`–`x7`) shared between C emitters and `.S` assembly bridges. |
| `src/dynarec/<arch>/<arch>_{prolog,epilog,next,lock}.S` | Host C ↔ JIT execution bridges, dynamic jump dispatcher (`native_next`), and atomic LL/SC or CAS helpers (`arm64` also has `*_ec.S` for `BOX64EC`). |
| `src/dynarec/<arch>/dynarec_<arch>_pass{0..3}.h` | Per-pass macro definitions (`EMIT`, `NEW_INST`, `INST_EPILOG`, `INST_NAME`, `TABLE64*`, `CALLRET_*`, `MESSAGE`). |
| `src/dynarec/<arch>/dynarec_<arch>_*.c` | Per-prefix opcode translators (`_00`, `_0f`, `_66`, `_660f`, `_f20f`, `_f30f`, `_d8`–`_df`, `_avx*`), each compiled 4 times (`STEP 0`..`3`). |

---

## 2. The Four-Pass Compilation Pipeline (`STEP 0`–`3`)

Every opcode translator (`dynarec_<arch>_*.c`) and `dynarec_native_pass.c` is compiled into four object files (`native_pass0`..`native_pass3`) by redefining `STEP` and `STEPNAME(name)`:

```text
FillBlock64(addr)
  │
  ├─► PASS 0 (STEP == 0): Decode & Block Discovery
  │     EMIT() is a no-op. Decodes x86 instructions, records insts[ninst].x64.{addr,size,jmp},
  │     records set_flags / use_flags / state_flags, collects jump targets (add_jump / add_next),
  │     and stops at unmapped/non-exec pages, hotpages, hardware breakpoints, or MAX_INSTS (32760).
  │     BIGBLOCK controls extension past unconditional jumps:
  │       0 = single basic block; 1 = follow forward jumps;
  │       2 = extend across ELF/file-mapped code; 3 = extend even in anonymous/JIT memory.
  │
  ├─► Inter-Pass CFG & Backward Liveness Analysis (in fill_block64 before native_pass1)
  │     - Resolves intra-block jump targets (x64.jmp -> x64.jmp_insts; -1 if out-of-block).
  │     - Builds predecessor graph (sizePredecessors / fillPredecessors).
  │     - Runs backward flag dataflow (updateNeed) computing x64.need_before, x64.need_after
  │       (including X_PEND on block exits whose target needs deferred flags), and x64.gen_flags.
  │     - Trims unreachable trailing instructions (!x64.alive) and runs RV64/LA64 upper-32-bit
  │       liveness / RSP-merge passes.
  │
  ├─► PASS 1 (STEP == 1): Register Cache, Native Flags & StrongMem Planning
  │     EMIT() is still a no-op. Simulates SIMD/x87/MMX register allocation (neoncache_t /
  │     ssecache / extcache), computes cache barriers/preloads at control-flow joins, determines
  │     native-flag fusion chains (NAT_FLAG_OP_*), and marks STRONGMEM will_write / last_write.
  │
  ├─► PASS 2 (STEP == 2): Exact Native Size & Literal Pool Sizing
  │     EMIT() increments insts[ninst].size and dyn->native_size without writing memory.
  │     Populates Table64 literal-pool entries and callrets[] offsets. If total native_size
  │     exceeds MAXBLOCK_SIZE, fill_block64 truncates inst_max and restarts compilation cleanly.
  │
  └─► PASS 3 (STEP == 3): Buffer Allocation, Code Emission & I-Cache Flush
        Allocates single contiguous executable buffer:
          [block ptr][native code][table64 literals][jmpnext trampoline][instsize][arch][callrets]
        EMIT() writes machine words to dyn->block (advancing size2), resolves PC-relative branch
        and TABLE64 offsets, verifies X31_hash_code didn't change concurrently during compilation,
        asserts size2 == size and table64 count parity, and calls ClearCache() to flush icache.
```

### Critical Multi-Pass Invariant: `PASS2` / `PASS3` Size Parity
In `PASS3`, `NEW_INST` verifies `dyn->insts[ninst].address == (uintptr_t)dyn->block - dyn->native_start`, and `fill_block64` rejects the entire block if `oldnativesize != helper.native_size` or `oldtable64size < helper.table64size` (`src/dynarec/dynarec_native.c:1091`).
- **Never** make an emission branch decision in `STEP == 3` that could evaluate differently from `STEP == 2` (for example, testing a mutable `dyn->...` field that changed later in `PASS2`, or depending on the absolute address `dyn->block` which is `NULL` in `PASS2`!).
- If an optimization decision must be fixed during `PASS2`, store it in `dyn->insts[ninst].pass2choice` in `STEP == 2` and read `pass2choice` in `STEP == 3`.

---

## 3. Host Register Contracts & `.S` ABI Bridges

`*_prolog.S` transitions from host C (`int (*prolog)(x64emu_t* emu, void* block)`) into JIT code: it saves host callee-saved GPRs/FPRs and host FP control state, syncs guest `emu->mxcsr` rounding mode (offset `800`) to host FP control (`FPCR` / `FRM` / `FCSR`), loads all 16 guest GPRs + `eflags` + `ip` from `x64emu_t` into their pinned host registers, records the base host stack pointer (`xSavedSP` or `emu->xSPSave`), and branches to the compiled block. `*_epilog.S` performs the exact inverse when returning to C.

### Cross-Architecture Host Register Map (`*_mapping.h`)

| Guest / Role | ARM64 (Linux) | ARM64 (`BOX64EC`) | RV64 | LA64 | PPC64LE (ELFv2) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`xEmu`** (`x64emu_t*`) | `x0` | `x0` | `x25` (`s9`) | `r31` (`s8`) | `r31` |
| **`xRAX`..`xRDI`** (`0`..`7`) | `x10`..`x17` (`xRAX + reg`) | `x10,x11,x12,x8,x20,x21,x16,x17` | `a6,a3,a2,s8,s1,s0,a1,a0` | `t0,a3,a2,a6,a7,t1,a1,a0` | `r14`..`r21` (callee-saved) |
| **`xR8`** (`8`) | `x18` (`x9` on `WOA`+`WOW64`) | `x15` (`x18` = Windows TEB) | `x14` (`a4`) | `r8` (`a4`) | `r22` |
| **`xR9`..`xR15`** (`9`..`15`) | `x19`..`x25` | `x6,x23,x9,x22,x25,x26,x19` | `a5,s10,s11,s2,s3,s4,s5` | `a5,s0,s1,s2,s3,s4,s5` | `r23`..`r29` |
| **`xFlags`** (`eflags`) | `x26` | `x7` | `x23` (`s7`) | `r30` (`s7`) | `r30` |
| **`xRIP`** (`ip`) | `x27` | `x27` | `x22` (`s6`) | `r29` (`s6`) | `r9` (caller-saved) |
| **`xSavedSP` / `CALLRET`** | `x28` (`xSP` stack) | `x28` (private `xCallRetSP`) | `emu->xSPSave` (`808(Emu)`) | `r22` (`fp`) | `emu->xSPSave` (`808(Emu)`) |
| **`x87pc`** (precision ctrl) | `x7` | `x5` (normal scratch) | `x5` (`t0`) | `r21` (`rx`) | `r11` |
| **Scratch GPRs** | `x1`–`x6` (and `x7` if `!x87pc`) | `x1`–`x5` (**never `x6`!**) | `x1`–`x7` → `t1,t2,t3..t6,a7` | `x1`–`x7` → `t2`..`t8` (`r14`–`r20`) | `x1`–`x7` → `r3`–`r8, r10` |

### Key ABI & Calling Hazards
- **Native C helper calls inside JIT (`CALL` / `CALL_` / `call_c` / `call_n`):**
  - On ARM64, `x0` (`xEmu`), `x10`–`x18` (`RAX`–`R8`), and NEON `v0`–`v7` / `v16`–`v31` (plus upper 64 bits of `v8`–`v15`) are **caller-saved** in AAPCS64! Never emit raw `BL` to a C function; always go through the backend's `CALL` / `CALL_` / `CALL_S` macros, which spill caller-saved guest GPRs and active SIMD cache registers around the call and reload `xEmu` (and `x18` TEB on Windows).
  - On RV64 and LA64, guest SysV argument registers (`RDI, RSI, RDX, RCX, R8, R9`) intentionally map onto native `a0`–`a5` for zero-move native call forwarding, which likewise makes them caller-saved across internal C helper calls.
  - On PPC64LE, `r0` reads as literal `0` in D-form base addressing (`ADDI`, `LD`, `STD`) even though `xZR` is defined as `0`—never assume `r0` is a general zero register in X-form or ALU instructions!

---

## 4. Flag Handling: Deferred Flags & Native Flag Fusion

### Deferred Flag Protocol in Opcode Emitters
Backward analysis (`updateNeed`) populates `dyn->insts[ninst].x64.need_before`, `need_after`, and `gen_flags` using `X_CF, X_PF, X_AF, X_ZF, X_SF, X_OF, X_ALL` and `X_PEND` (pending `emu->df` state allowed/required across block boundary):

1. **Declare flag effects unconditionally in `PASS0` (`SETFLAGS` / `READFLAGS`):**
   - `READFLAGS(mask)`: declares that this instruction reads `mask` (e.g. `X_CF` for `ADC`, `X_ZF|X_CF` for `JBE`). Materializes `UpdateFlags` at runtime only if `dyn->f == status_unk` or `status_set`.
   - `SETFLAGS(mask, mode)` (`mode` from `SF_SET`, `SF_SET_PENDING`, `SF_SUBSET`, `SF_SUBSET_PENDING`, `SF_SET_DF`, `SF_SET_NODF`): declares which flags the instruction modifies and whether it writes `xFlags` directly (`SF_SET`, emitting `DF_NONE()` when needed), emits either deferred operands or direct flags depending on `X_PEND` (`SF_PENDING`), or delegates `emu->df` setup to a C helper (`SF_SET_DF`).
2. **Guard flag-generation code with `IFX(flag)` / `IFX_PENDOR0`:**
   - Only emit instructions to compute a flag bit when `IFX(X_CF)`, `IFX(X_OF)`, etc. is true (`dyn->insts[ninst].x64.gen_flags & flag`), or `IFX_PENDOR0` when storing `op1`/`op2`/`res`/`df` for `X_PEND`. If no downstream consumer needs flags (`!dyn->insts[ninst].x64.gen_flags && !(need_after & X_PEND)`), flag computation is skipped completely!
   - Use `MAYUSE(var)` to silence unused-variable warnings when operands are only consumed inside `IFX(...)`.

### Native Host Flag Fusion (`BOX64_DYNAREC_NATIVEFLAGS`)
- On ARM64 (NZCV) and LA64/PPC64LE, `PASS1` tracks when a flag-producing instruction (e.g., `CMP`, `TEST`, `ADD`, `SUB`, `AND`) can feed a subsequent flag consumer (`Jcc`, `CMOVcc`, `SETcc`) directly through hardware condition codes (`NF_EQ`, `NF_SF`, `NF_VF`, `NF_CF`) without touching `xFlags` or `emu->df`.
- **ARM64 carry vs. borrow inversion:** ARM64 `SUBS`/`CMP` sets `C = 1` on *no borrow* (`op1 >= op2`), which is the **inverse** of x86 `CF` (`CF = 1` on borrow). Backends track `normal_carry` / `gen_inverted_carry` across fused pairs—if an intervening instruction clobbers NZCV without declaring `NAT_FLAG_OP_UNUSABLE`, conditional branches will silently invert or misbranch!
- **RV64 `F_OF2` invariant (`src/dynarec/rv64/rv64_mapping.h:43-44`):** RV64 stores overflow internally in `F_OF2` (`F_res3`, bit 5, which fits in RV64's 12-bit signed immediate mask!) instead of architectural `F_OF` (bit 11, `0x800`, which sign-extends negative in 12-bit immediates) and shifts `F_OF2` into `F_OF` at epilog/call boundaries. **Always use `F_OF2` inside RV64 emitters, never `F_OF` directly.**
- **`BOX64_DYNAREC_SAFEFLAGS`:** Controls inter-block flag preservation on `CALL`/`RET` (`0` = assume calls/returns clobber flags; `1` = preserve when needed via `interblock_flags_needed()` `PEEK_FLAGS_INSTS` lookahead; `2` = always preserve flags across block exits).

---

## 5. `STRONGMEM` Memory-Ordering Emulation (`src/dynarec/dynarec_helper.h`)

x86_64 guarantees Total Store Order (TSO), whereas ARM64, RV64, LA64, and PPC64LE are weakly ordered. Box64 groups contiguous guest memory writes (terminated by branches/calls/returns/`SMEND()`) into a **`SEQ`** and inserts barriers according to `STRONGMEM_LEVEL()` (`0`..`4`, plus per-instruction `volatile_fences` overrides):

| Level | Constants / Behavior | Barriers Inserted |
| :---: | :--- | :--- |
| **`0`** | Default (relaxed) | Only explicit `LOCK`-prefixed / `XCHG` atomics (`SMREADLOCK` / `SMWRITELOCK` → full `DMB_ISH` or acquire/release atomics) and `CLFLUSH`/`MFENCE`/`SFENCE`/`LFENCE`. |
| **`1`** | `STRONGMEM_LAST_WRITE` (scalar writes) | Load-acquire barrier (`DMB_ISHLD`) at start of scalar write `SEQ` (`WILLWRITE()`), store-release (`DMB_ISHST`) right before the *last* scalar store in the `SEQ` (`last_write` computed in `PASS1`), and `DMB_ISHST` at `SMEND()` (or ARMv8.3 `LDAPR`/LRCPC when available). |
| **`2`** | `STRONGMEM_SIMD_WRITE` | Everything in Level `1`, extended to SSE/AVX vector stores (`SMWRITE2()`). |
| **`3`** | `STRONGMEM_SEQ_WRITE` | Everything in Level `2`, plus a `DMB_TSO()` barrier after every **3rd** memory store inside a long `SEQ`. |
| **`4`** | `STRONGMEM_QEMU` | Load barrier (`DMB_ISHLD`) before **every** guest memory read (`SMREAD()`) and TSO barrier after **every** guest memory write (`SMWRITE()`). |

**Emitter placement rules:** Call `SMREAD()` *before* emitting a guest memory load; call `WILLWRITE()` *before* and `SMWRITE()` (scalar) or `SMWRITE2()` (SIMD) *after* emitting a guest memory store; call `SMEND()` before branches, calls, or helper exits.

---

## 6. SMC, `CALLRET` & Common Emitter Pitfalls

1. **Self-Modifying Code (SMC) & Hotpages:**
   - `protectDB()` write-protects guest code pages (`PROT_READ | PROT_EXEC`) and installs a `SIGSEGV` handler that invalidates or marks dirty any `dynablock_t` overlapping a guest write. Pages with frequent code+data sharing become *hotpages* (or `always_test` / inline `autocrc`), checked via `X31_hash_code` before entry.
   - Under `BOX64_DYNAREC_CALLRET >= 2`, direct `CALL`/`RET` pairs push native return addresses onto the stack; `callrets[]` records a 4-byte slot (`ARCH_NOP` when clean, patched to `ARCH_UDF` `SIGILL` trap when dirty!) right at each return site so mutated return targets never execute stale native code.
2. **Scratch Clobbering Across `geted()` and Helpers:**
   - `GETED(D)` typically uses `x1` for the loaded value (`ed`) and `x2` for the effective memory address (`wback`). Calling another helper (such as `sse_get_reg`, `x87_do_push`, or a second `geted`) can clobber `x1`–`x3` unless the register usage of that helper is checked or `GETEDH`/`GETEDW` hints are chosen carefully.
3. **32-Bit Upper-Half Zeroing:**
   - Every 32-bit x86_64 GPR destination write must clear bits `[63:32]` (automatic with ARM64 `W`-register writes, **not** automatic on RV64, LA64, or PPC64LE where 32-bit ops sign-extend or preserve upper bits unless zero-extended via `zext.w` / `bstrpick.d` / `clrldi`, gated by `updateUpperLiveness` on RV64/LA64).
4. **Control-Flow Joins & SIMD/x87 Cache State:**
   - Intra-block jump targets (`BARRIER_FLOAT` / `pred_sz > 1`) require compatible register-cache mappings across all incoming edges. Never allocate or evict an XMM/YMM/x87 slot conditionally in `PASS3` differently from `PASS1`, and always zero upper YMM lanes (`vmov`/`ymm_zero`) on VEX 128-bit instructions while preserving them on legacy SSE instructions.

---

## 7. RV64 RVV & `xtheadvector` Invariants (`src/dynarec/rv64/`)

RV64 maintains paired scalar (`dynarec_rv64_*`) and vector (`dynarec_rv64_*_vector.c`) opcode tables plus a tracked `vtype`/`vl` state (`dyn->rvv` / `dyn->vector_eew`, `src/dynarec/rv64/dynarec_rv64_simd.c`, `rv64_emitter.h`):

1. **Vector Configuration Tracking (`SET_ELEMENT_WIDTH` & `rvv_set_vl_for_width`):**
   - `SET_ELEMENT_WIDTH(s1, sew)` expands to `dyn->vector_eew = rvv_set_vl_for_width(dyn, ninst, s1, sew, VECTOR_LMUL1, 16)` (128-bit XMM lane count = `16 >> sew`).
   - `rvv_set_vl_for_width(dyn, ninst, s1, sew, lmul, bytes)` tracks the active `(sew, lmul, vl)` in `dyn->rvv` and elides redundant `VSETVLI`/`VSETIVLI` emissions when the configuration already matches (`VECTOR_SEWANY` reuses the current `sew` whenever `lmul` and `vl << sew == bytes` already match).
   - **Invariant:** Never emit raw `VSETVLI`/`VSETIVLI` without updating `dyn->rvv` (or restoring it afterward), or subsequent `SET_ELEMENT_WIDTH` calls will falsely assume the old `vtype` is still live and silently compute with the wrong `SEW`/`VL`.
   - For AVX 256-bit (`vex.l == 1`), callers pass `bytes = 16 << vex.l` and adjust `lmul` according to `cpuext.vlen` (`VLEN=128` requires `LMUL=2` for 256-bit YMM; `VLEN>=256` fits a full YMM in `LMUL=1`).
2. **RVV 1.0 vs. `xtheadvector` (RVV 0.7.1) Divergences (`rv64_emitter.h:1595-1613`):**
   - `xtheadvector` (T-Head C906/C910/C920) differs from ratified RVV 1.0 in several critical ways that emitters must guard with `cpuext.xtheadvector`:
     - **No `vsetivli`, no fractional `LMUL` (`MF2`/`MF4`/`MF8`), no whole-register moves (`vmv1r.v`), no `vlm.v`/`vsm.v`, and no `vrgatherei16.vv`.**
     - **`vta`/`vma` policy is fixed to `TAMU`** (cannot configure tail/mask undisturbed vs. agnostic independently).
     - **Mask bit layout:** RVV 1.0 packs mask bits consecutively (`vl` bits in `v0`); `xtheadvector` spaces mask bits at `MLEN = SEW / LMUL` stride across `VLEN` (handled by `rvv_mask()` in `dynarec_rv64_simd.c:1319`).
     - **Indexed load/store encoding & SEW == EEW rule:** `VLUXEI*`/`VSUXEI*` use distinct encodings under `cpuext.xtheadvector`, and `SEW` in `vtype` must match the load/store `EEW` for `xtheadvector` compatibility.
     - **Overlap constraint:** Destination vector register cannot overlap source vector register groups for `vmadc`/`vmsbc` and widening/narrowing arithmetic.
     - When an RVV 1.0 sequence relies on fractional `LMUL`, `vrgatherei16`, or RVV 1.0-only extensions, guard with `if (cpuext.xtheadvector) DEFAULT_VECTOR;` (or `return 0;`) so `xtheadvector` falls back cleanly to the scalar RV64 table.
3. **Floating-Point Reductions (`VFREDOSUM_VS` vs. `VFREDUSUM_VS`):**
   - `VFREDOSUM_VS` performs **ordered** left-to-right IEEE-754 floating-point summation (`(((s0 + v[0]) + v[1]) + ...)`), matching x86 `DPPS`/`DPPD`/`VDPPS` rounding and NaN/signed-zero propagation deterministically across every VLEN and microarchitecture.
   - `VFREDUSUM_VS` permits **unordered** tree reduction, which can produce different ULP rounding or signed-zero results on different hardware implementations—use `VFREDOSUM_VS` whenever exact IEEE-754 x86 horizontal sum order matters (e.g., `VDPPS` in `dynarec_rv64_avx_66_0f3a_vector.c:833`), and note `dynarec_rv64_660f_vector.c:1746` currently uses `VFREDUSUM_VS` for SSE4.1 `DPPS`.

