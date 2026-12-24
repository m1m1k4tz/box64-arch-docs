# Interpreter & `x64emu_t` State Invariants (`src/emu/`)

This document summarizes the architectural state, memory-layout rules, and execution contracts of Box64's x86/x86_64 interpreter (`src/emu/` and `src/include/regs.h`). Both the C interpreter and every DynaRec backend operate directly on the per-thread `x64emu_t` structure.

---

## 1. Key Source Files

| Path | Role |
| :--- | :--- |
| `src/include/regs.h` | Architectural register enums (`_RAX`–`_R15`, `_ES`–`_GS`), `reg64_t`, `x64flags_t`, `deferred_flags_t`, x87/MMX/SSE/AVX unions. |
| `src/emu/x64emu_private.h` | Full `x64emu_t` layout, `x64test_t` differential-testing state, `emu_flags_t`, and `getXMM()`/`getYMM()` accessors. |
| `src/emu/x64run_private.h` | Prefix decoders (`rex_t`, `vex_t`, `FillVEXFromEVEX`), ModR/M operand helpers (`GetE*`, `GetG*`, `TestE*`), `CHECK_FLAGS`/`RESET_FLAGS`, and `mxcsr_setround()`. |
| `src/emu/x64primop.h` / `x64compstrings.h` | Lazy flag-setting arithmetic/logic primitives and `UpdateFlags(x64emu_t*)`. |
| `src/emu/x64run.c` / `x64run*.c` | Main interpreter fetch-decode-execute loop (`Run()`) and per-prefix opcode tables (`0F`, `66`, `660F`, `F20F`, `F30F`, `D8`–`DF`, `AVX*`). |
| `src/emu/x64step.c` (`Step` / `Test`) | Single-instruction stepping and `BOX64_DYNAREC_TEST` lockstep reference execution. |

---

## 2. `x64emu_t` Memory Layout & Offset Invariants

`x64emu_t` (`src/emu/x64emu_private.h`) is **not** a freely reorderable C struct—assembly bridges (`*_prolog.S`, `*_epilog.S`, `*_next.S`) and JIT emitters address its hot fields via immediate offsets from `xEmu`:

1. **Top-of-struct hot region (must remain within signed 12-bit load/store immediate range):**
   - `regs[16]` (offset `0`, `16 * 8 = 128` bytes), `eflags` (`offset 128`), and `ip` (`offset 136`) are loaded/stored as pairs (`ldp`/`stp` on ARM64) at the very start of `x64emu_t`.
   - Fixed assembly offsets exist in backend headers (for example, `mxcsr` at offset `800`—`ARM64_EMU_MXCSR_OFFSET` / `EMU_MXCSR` / `800(Emu)` in RV64—and `xSPSave` right after `mxcsr` at offset `808` on RV64/PPC64LE).
   - **Never insert, reorder, or change field sizes above `scratch[N_SCRATCH]`** (`src/emu/x64emu_private.h:124`) without auditing every `.S` file and `offsetof(x64emu_t, ...)` use across all DynaRec backends.
2. **Large-offset boundary (`scratch[N_SCRATCH]`):**
   - Fields placed *below* `uint64_t scratch[N_SCRATCH]` (`old_xmm` under `HAVE_TRACE`, thread stack pointers, `jmpbuf`, LDT/GDT tables, deferred signal arrays, `BOX32` ctype mirrors, `dr[8]`) exceed single-instruction displacement limits on RISC hosts and must only be accessed from C or via multi-instruction offset calculation.
3. **128-bit alignment of `scratch`:**
   - `__int128_t dummy_align` immediately precedes `scratch[N_SCRATCH]` to guarantee 16-byte alignment for aligned 128-bit/64-bit temporaries.

---

## 3. Register File & Aliasing Rules

### General-Purpose Registers (`regs[16]`)
- Indexed in x86 architectural encoding order (`src/include/regs.h:5-10`):
  `_RAX(0), _RCX(1), _RDX(2), _RBX(3), _RSP(4), _RBP(5), _RSI(6), _RDI(7), _R8(8).._R15(15)`.
- Accessor macros (`R_RAX`, `R_EAX`, `R_AX`, `R_AL`, `R_AH`, etc.) alias views into `reg64_t` (`q[0]`, `dword[0]`, `word[0]`, `byte[0]`, `byte[1]`).
- **x86_64 width-write invariant:**
  - Any **32-bit GPR write MUST zero-extend** into bits `[63:32]` (`R_EAX = val` writes `regs[_RAX].q[0] = (uint32_t)val`).
  - **8-bit and 16-bit GPR writes MUST preserve** bits `[63:8]` and `[63:16]` respectively.
  - Without a REX prefix (`rex.rex == 0`), byte indices `4..7` map to high-byte registers `AH, CH, DH, BH` (`byte[1]` of `_RAX.._RBX`); when *any* REX prefix is present (`0x40`–`0x4F`), indices `4..7` map to `SPL, BPL, SIL, DIL` (`byte[0]` of `_RSP.._RDI`).

### SSE / AVX Vector Storage (`xmm`, `ymm`, `ymm256`)
- `x64emu_t` unions `avx_regs_t ymm256[16]` with split `struct { sse_regs_t xmm[16]; sse_regs_t ymm[16]; }`, where `xmm[i]` holds bits `[127:0]` and `ymm[i]` holds the upper lane `[255:128]`.
- Always use `getXMM(emu, i)` and `getYMM(emu, i)` (`src/emu/x64emu_private.h:206-225`) in target-independent code because non-ARM64 backends can switch between split (`box64_ymm_split = 1`) and contiguous 256-bit (`ymm256[i]`) layouts (e.g., RV64 RVV 256-bit VLEN).
- **SSE vs. VEX upper-lane rule:**
  - Legacy SSE instructions (`0F`, `66 0F`, `F2 0F`, `F3 0F`) **preserve** `ymm[i]` (`[255:128]`).
  - VEX/EVEX 128-bit instructions (`vex.l == 0`) **zero** `ymm[i]` (`[255:128]`).

### x87 FPU & MMX State
- `x87[8]` stores host `double` values indexed physically (`(emu->top + i) & 7` for `ST(i)`), paired with `sw` (status word), `top` (cached separately from `sw.f.F87_TOP` for speed—must be synced before reading/writing full `sw`), `fpu_stack` (active depth), `cw` (control word), and `fpu_tags` (2 bits per physical slot, stacked).
- **80-bit & 64-bit integer fidelity sidecars:**
  - `fpu_ld[8]` (`HAVE_LD80BITS` native `long double` or software `longdouble_t` + `uref` tag) and `fpu_ll[8]` (`sq` + `sref` tag) shadow exact 80-bit extended floats and 64-bit `FILD`/`FISTP` integers that would otherwise lose precision in 64-bit IEEE `double` (`x87[slot]`), unless `BOX64_X87_NO80BITS` is set.
- `mmx[8]` holds 64-bit MMX registers; executing MMX instructions resets x87 tag state until `EMMS` restores empty tags.
- **Rounding synchronization:** Guest `mxcsr.f.MXCSR_RC` (`ROUND_Nearest`, `ROUND_Down`, `ROUND_Up`, `ROUND_Chop`) is applied to the host FP environment via `mxcsr_setround(emu)` and restored afterward when `BOX64_SYNC_ROUNDING` or explicit rounding-sensitive ops run.

### Segments (`segs[6]`, `segs_offs[6]`)
- `_FS(4)` and `_GS(5)` base addresses are precomputed in `segs_offs[_FS]` and `segs_offs[_GS]` (used for Linux TLS `%fs:...`, 32-bit `%gs:...` TLS in `BOX32`, and Windows TEB access under Wine/Box64EC).

---

## 4. Lazy / Deferred EFLAGS (`df`, `op1`, `op2`, `res`)

Computing all six arithmetic status flags (`CF, PF, AF, ZF, SF, OF`) after every ALU instruction is expensive. Box64 uses a **lazy deferred-flags state machine**:

1. When an ALU instruction executes in the interpreter (or in DynaRec fallback/exit paths), instead of computing `emu->eflags`, it records:
   - `emu->df`: operation tag from `deferred_flags_t` (`d_add32`, `d_sub64`, `d_and8`, `d_shl32`, etc.; `d_none = 0` means `emu->eflags` is already up to date).
   - `emu->op1`, `emu->op2`, `emu->res`: raw operands and result in `multiuint_t` unions.
2. **Invariants when reading or overwriting flags (`src/emu/x64run_private.h:199-200`):**
   - **Before reading any arithmetic flag (`CF, PF, AF, ZF, SF, OF`)**—including `Jcc`, `CMOVcc`, `SETcc`, `ADC`/`SBB` (which read incoming `CF`!), `PUSHF`, signal frame construction, or partial-flag updates like `INC`/`DEC` (which preserve `CF`)—code **must** call `CHECK_FLAGS(emu)` (`if (emu->df) UpdateFlags(emu)`), which materializes `eflags` and sets `emu->df = d_none`.
   - **When writing all 6 arithmetic flags directly** into `emu->eflags` (e.g., `POPF`, `SAHF`, or custom flag helpers), code **must** call `RESET_FLAGS(emu)` (`emu->df = d_none`) so a stale `emu->df` does not overwrite the new `eflags` on the next `CHECK_FLAGS(emu)`.
   - Note the distinction between `d_add32` (64-bit `res` carrying carry-out in bit 32) and `d_add32b` (32-bit `res`); `d_dec8..d_inc64` must remain contiguous in `deferred_flags_t` (`src/include/regs.h:56`).

---

## 5. Instruction Decoding, Native Bridges & Differential Testing

- **Prefix folding (`rex_t` & `vex_t`):**
  - The prefix loop folds `0x66` (`is66`), `0x67` (`is67`), `0xF0` (`isf0`), `0xF2`/`0xF3` (`rep = 1` or `2`), segment overrides (`seg`, `offset = segs_offs[seg]`), and `0x40`–`0x4F` (`rex`) into `rex_t`. In 32-bit mode (`rex.is32bits == 1`), `0x40`–`0x4F` remain single-byte `INC`/`DEC` opcodes, not REX prefixes.
  - `FillVEXFromEVEX()` (`src/emu/x64run_private.h:108-140`) folds 128-bit and 256-bit AVX-512 EVEX instructions that use `xmm0`–`xmm15`/`ymm0`–`ymm15` without opmasks (`k1`–`k7`), embedded broadcast, or SAE (`p2 & 0x97 == 0`) into `vex_t` (`vex.evex = 1`) so existing VEX handlers execute them transparently.
- **Native call bridge trap (`0xCC 'S' 'C'`):**
  - Wrapped native functions are exposed to guest x86 code as 32-byte `onebridge_t` trampolines (`src/tools/bridge_private.h`).
  - Bytes `0..2` are `0xCC, 'S', 'C'` (`INT3` followed by magic `'S''C'`), followed by `wrapper_t w` (e.g. `iFpp`) and native function pointer `uintptr_t f`, plus `0xC3` (`RET`) or `0xC2 N` (`RET N`).
  - When `Run()` encounters `0xCC` and `IsBridgeSignature(ip[1], ip[2])` holds:
    - If `f == 0`, the emulator sets `emu->quit = 1` (used as the sentinel return address by `RunFunction*` callbacks to exit guest execution cleanly).
    - Otherwise, it pops the guest return address into `R_RIP` and invokes `w(emu, f)`.
- **`BOX64_DYNAREC_TEST` lockstep invariant (`x64test_t`):**
  - When `emu->test.test` is active, DynaRec emits calls to `x64test_step(emu, ip)` before each guest instruction.
  - `x64test_step` copies architectural state into a shadow `ref` `x64emu_t`, single-steps one instruction using the `Test*` operand accessors (`TestEd`, `TestEx`, etc. in `src/emu/x64run_private.h:149-195`), which redirect guest memory stores into `test.mem[32]` (`test.memsize`, `test.memaddr`) **without mutating real guest memory twice**, and compares GPRs, `eflags` (after `CHECK_FLAGS`), SIMD/FPU registers, and written memory bytes against the DynaRec's execution.
