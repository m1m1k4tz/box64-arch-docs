# box64-arch-docs

Scoped architecture and invariant reference documents for [Box64](https://github.com/ptitSeb/box64)'s three core execution subsystems—covering the macro, assembly, and code-generation contracts that standard C/C++ static indexers (`clangd`, `scip-clang`, ctags) cannot infer on their own.

> **Context:** Created from Item 1 of [ptitSeb/box64#4939](https://github.com/ptitSeb/box64/issues/4939) as a standalone companion repository alongside [box64-dynarec-oracle](https://github.com/m1m1k4tz/box64-dynarec-oracle), [box64-opcode-matrix](https://github.com/m1m1k4tz/box64-opcode-matrix), and [box64-wrapper-diff](https://github.com/m1m1k4tz/box64-wrapper-diff), keeping upstream `ptitSeb/box64` free of AI-authored pull requests per Box64's `CONTRIBUTING.md` and `AGENTS.md` policy.

## Documents (`docs/`)

| Document | Box64 Scope | What It Covers |
| :--- | :--- | :--- |
| [`docs/EMU.md`](docs/EMU.md) | `src/emu/`, `src/include/regs.h` | `x64emu_t` memory/offset invariants, GPR/XMM/YMM/x87/MMX aliasing, lazy `deferred_flags_t` (`df`/`op1`/`op2`/`res`), `rex_t`/`vex_t`/EVEX decoding, `0xCC 'S' 'C'` bridge traps, and `BOX64_DYNAREC_TEST` lockstep execution. |
| [`docs/DYNAREC.md`](docs/DYNAREC.md) | `src/dynarec/{arm64,rv64,la64,ppc64le}/` | `PASS0`–`PASS3` (`STEP == 0..3`) compilation lifecycle, `.S` prolog/epilog/next ABI contracts and host register maps across all 4 architectures, deferred vs. native flag fusion, `STRONGMEM` levels `0`–`4`, SMC/`CALLRET`, RV64 RVV/`xtheadvector` invariants, and common emit pitfalls. |
| [`docs/WRAPPED.md`](docs/WRAPPED.md) | `src/wrapped/`, `src/wrapped32/`, `rebuild_wrappers*.py`, `wrapperhelper/` | `GO*`/`DATA*` macro semantics in `wrapped*_private.h`, 64-bit & 32-bit signature type-letter tables, custom `my_*`/`my32_*` wrappers, `SUPER()`/`RunFunctionFmt` guest callback trampolines, and generated header workflows. |
| [`docs/ELF_LOADER.md`](docs/ELF_LOADER.md) | `src/elfs/`, `src/librarian/`, `src/wrapped/wrappedlibdl.c`, `src/custommem.c` | ELF64/ELF32 loading & PLT resolution, `DT_GNU_HASH` vs. SYSV `DT_HASH`, `SHT_GNU_VERSYM`/`VERSYM_HIDDEN`/`veropt` version matching, `dlsym`/`dlvsym`/`RTLD_NEXT`/`RTLD_DEEPBIND`, and Box32 `box_mmap`/`MAP_32BIT` low-4GB invariants. |

## Use Cases for Maintainers

### General
- **Onboard new contributors without lore-hunting**: Point contributors to `docs/EMU.md`, `docs/DYNAREC.md`, `docs/WRAPPED.md`, and `docs/ELF_LOADER.md` for `x64emu_t` offsets, `PASS0`–`PASS3` compilation rules, `deferred_flags_t`, `GO*`/`DATA*`/`SUPER()` macro semantics, and ELF/symbol-versioning contracts that C indexers (`clangd`, ctags) cannot infer.
- **Speed up PR code review**: Double-check subtle ABI, callback trampoline, `STRONGMEM` barrier, `STEP == 0..3` emit, and GNU symbol-versioning invariants against a single scoped reference before approving tricky DynaRec, loader, or wrapper changes.
- **Ground AI-assisted research safely**: Hand the relevant doc to a reviewer or local assistant so explanations follow Box64's real contracts instead of hallucinating x86/JIT assumptions.

### RISC-V (RV64) Specific
- **Check RV64 host register, `.S` prolog/epilog, and RVV/`xtheadvector` contracts**: Quickly verify RV64's register allocation map, `SET_ELEMENT_WIDTH`/`rvv_set_vl_for_width` tracking, `xtheadvector` divergences, and `VFREDOSUM_VS` vs. `VFREDUSUM_VS` semantics in `docs/DYNAREC.md` when reviewing `src/dynarec/rv64/` patches.
- **Audit deferred vs. native flag fusion (`#3527`)**: Cross-reference how deferred flags interact with RV64's native flag fusion, `SPILL_NF_REGISTERS`, and `BOX64_DYNAREC_TEST` lockstep execution (`docs/EMU.md` + `docs/DYNAREC.md`).
- **Compare backend conventions side-by-side**: Contrast ARM64, RV64, LA64, and PPC64LE register maps and `STRONGMEM` levels when porting fixes or new instructions across backends.

## License

MIT — see [LICENSE](LICENSE).
