# Box64 ELF Loader, Symbol Resolution & Box32 Mapping Invariants (`src/elfs/`, `src/librarian/`)

> **Scope:** `src/elfs/{elfloader.c,elfloader32.c,elfparser.c,elfparser32.c,elfhash.c,elfhash32.c,elfload_dump.c,elfhacks.c}`, `src/librarian/{librarian.c,library.c,symbols.c,globalsymbols.c,globalsymbols32.c}`, `src/wrapped/wrappedlibdl.c`, and `src/custommem.c`.

---

## 1. ELF64 / ELF32 Loading & Dispatch Lifecycle

Box64 loads emulated x86_64 (`ELFCLASS64`) and Box32 i386 (`ELFCLASS32`) executables and shared libraries in userspace via `elfheader_t` (`src/elfs/elfloader_private.h`). Top-level dispatchers in `src/elfs/elfloader.c` branch on `box64_is32bits`:

| Phase | 64-bit Implementation | 32-bit (Box32) Implementation | Key Responsibility |
| :--- | :--- | :--- | :--- |
| **Header & Dynamic Parsing** | `LoadAndCheckElfHeader64` (`elfparser.c`) | `LoadAndCheckElfHeader32` (`elfparser32.c`) | Parses `PT_LOAD`, `PT_DYNAMIC`, `PT_TLS`, `PT_GNU_RELRO`, `DT_HASH`, `DT_GNU_HASH`, `DT_VERNEED`, `DT_VERDEF`, `DT_VERSYM`, `DT_RELR`/`DT_REL`/`DT_RELA`/`DT_JMPREL`. |
| **Segment Mapping** | `AllocLoadElfMemory` (`elfloader.c`) | `AllocLoadElfMemory32` (`elfloader32.c`) | Reserves contiguous virtual address range (using `box_mmap` with `MAP_32BIT` for Box32 so all guest addresses fit in 32-bit pointers), computes `h->delta`, maps segments, zero-fills `.bss`, and registers code ranges with `custommem` / DynaRec. |
| **Relocations** | `RelocateElf64` (`elfloader.c`) | `RelocateElf32` (`elfloader32.c`) | Processes `DT_RELR` (`RelocateElfRELR`), `DT_REL` (`RelocateElfREL`), and `DT_RELA` (`RelocateElfRELA`), applying `R_X86_64_COPY` / `R_386_COPY` via `my_context->globdata`. |
| **PLT & Lazy Binding** | `RelocateElfPlt64` + `SeedPltResolver64` (`PltResolver64`) | `RelocateElfPlt32` + `SeedPltResolver32` (`PltResolver32`) | Seeds GOT[1]/GOT[2] with `elfheader_t*` and a `vFE` bridge to `PltResolver64` / `PltResolver32`, or resolves eagerly when `bindnow` (`RTLD_NOW` / `DF_BIND_NOW` / `BOX64_LD_PRELOAD`) is active. |
| **Init / Fini** | `RunElfInit` / `RunElfFini` | `RunElfInit32` / `RunElfFini32` | Executes `DT_PREINIT_ARRAY`, `DT_INIT`, `DT_INIT_ARRAY` (and reverse teardown in `DT_FINI_ARRAY`/`DT_FINI`) in dependency order. |

---

## 2. Hash Tables: `DT_GNU_HASH` vs. Legacy `DT_HASH` (SYSV)

`src/elfs/elfhash.c` (`ElfLookup64`) and `src/elfs/elfhash32.c` (`ElfLookup32`) accelerate symbol lookup inside loaded emulated ELFs:

1. **Preferred path — `DT_GNU_HASH` (`new_elf_lookup`):**
   - When `h->gnu_hash` is non-NULL, Box64 computes the DJB2 hash (`gnu_hash`, `h = h*33 + c`), checks the 64-bit (or 32-bit in Box32) Bloom filter, indexes `buckets[hash % nbuckets]`, and walks the `chain` array comparing `(hash | 1) == (symhash | 1)` until the LSB stop bit (`symhash & 1`) is set.
   - Only when both hash and `strcmp(name, symname)` match does it validate symbol versioning via `SymbolMatch()`.
2. **Fallback path — SYSV `DT_HASH` (`old_elf_lookup`):**
   - Used when `h->gnu_hash == 0` and `h->hash != 0`. Computes `elf_hash()`, indexes `buckets[hash % nbucket]`, and follows `chains[i]` until `STN_UNDEF (0)`.
3. **Host ELF inspection (`src/elfs/elfhacks.c`):**
   - `eh_find_sym_gnu_hash()` / `eh_find_sym_hash()` mirror the same `DT_GNU_HASH`-first preference when introspecting native host shared libraries (e.g. `dl_iterate_phdr` lookups).

---

## 3. Symbol Versioning (`SHT_GNU_VERSYM`, `VerNeed`/`VerDef`, `veropt` / `VER_FLG_WEAK`)

GNU symbol versioning is one of the most subtle areas in Box64's loader and `librarian`:

- **Version index encoding (`Elf*_Versym` / `h->VerSym`):**
  - `version == -1`: unversioned lookup (no `VerSym` table or `dlsym` without version).
  - `version == 0` (`VER_NDX_LOCAL`): local symbol, never exported.
  - `version == 1` (`VER_NDX_GLOBAL`): global unversioned symbol.
  - `version >= 2`: index into `DT_VERNEED` (`Elf*_Verneed` / `Elf*_Vernaux`, `GetSymbolVersion64/32`) or `DT_VERDEF` (`Elf*_Verdef`, `GetParentSymbolVersion64/32`).
  - **Bit 15 (`0x8000`, `VERSYM_HIDDEN`)**: marks a non-default compatibility version (`sym@VER` rather than `sym@@VER`). Box64 masks `version &= 0x7fff` before matching against `VerNeed`/`VerDef` and checks `0x8000` to distinguish default vs. legacy compat versions.
- **Optional/weak version matching (`veropt` & `VER_FLG_WEAK`):**
  - When a relocation or `VerNeed` entry carries `veropt = 1` (weak/optional version requirement), `SymbolMatch()` (`src/elfs/elfhash.c:234`) and `SameVersion()` (`src/librarian/symbols.c:53`) allow a versioned query (`ver > 1 && veropt`) to match an unversioned global definition (`version < 2`)—critical when wrapped native libraries export unversioned bridge entries for versioned glibc/libstdc++ symbols!
- **Librarian symbol map (`src/librarian/symbols.c`):**
  - Each `kh_mapsymbols_t` (`mapsymbols`) maps a symbol name to a dynamic `versymbols_t` array of `versymbol_t` entries (`{version, veropt, vername, onesymbol_t{offs, sz}}`).
  - Lookup functions (`GetSymbolStartEnd`, `GetGlobalSymbolStartEnd`, `GetLocalSymbolStartEnd`, `GetNoSelfSymbolStartEnd`) enforce exact-version matches first, then optional-version / default-version fallbacks, while separating strong (`mapsymbols`) from weak (`wmapsymbols`) and local (`lmapsymbols`) tables.

---

## 4. `dlsym`, `dlvsym`, `RTLD_DEFAULT` & `RTLD_NEXT` (`src/wrapped/wrappedlibdl.c`)

Emulated calls to `dlsym`/`dlvsym` never hit the host dynamic linker directly; they route through `my_dlsym` / `my_dlvsym` → `my_dlsym_internal_unlocked`:

1. **`RTLD_DEFAULT` (`handle == NULL`):** Searches the global `my_context->maplib` chain (including wrapped native libraries and globally loaded emulated ELFs) in load order.
2. **`RTLD_NEXT` (`handle == (void*)-1`):** Identifies the calling emulated ELF from the guest return address (`R_RIP`/`R_RSP`) and searches *after* the caller's own library in the `maplib` chain so interposers (`LD_PRELOAD` hooks, OpenGL/Vulkan layers, malloc overrides) forward to the next symbol instead of recursing infinitely.
3. **Explicit `dlopen` handle (`RTLD_LOCAL` vs `RTLD_GLOBAL`, `RTLD_DEEPBIND`):**
   - Looks up the `dlprivate_t` handle table (`dl->dllibs[nlib]`) via `my_dlsym_lib()`.
   - When a library is loaded with `RTLD_DEEPBIND` (`deepbind = 1`), `RelocateElfRELA` and `PltResolver64`/`PltResolver32` search `local_maplib` **before** `my_context->maplib` so the plugin resolves against its own dependencies first.
4. **`dlvsym(handle, symbol, vername)`:** Passes an explicit `version = 2` and `vername` into `my_dlsym_internal()`, forcing `SameVersion()` / `SymbolMatch()` to match that exact version string (allowing access to non-default `VERSYM_HIDDEN` compat symbols).

---

## 5. Box32 Virtual Address & `box_mmap` / `MAP_32BIT` Contracts (`src/custommem.c`)

Because 32-bit guest code stores pointers in 32-bit registers and structs, **all guest-visible memory in Box32** (emulated ELF segments, stack, `brk`, guest `mmap`, and 32-bit bridge/wrapper structs) must reside below `4 GiB` (`< 0x100000000ULL`, or `< 2 GiB` when `MAP_32BIT` semantics apply):

- **`box_mmap` (`src/custommem.c:3671`):**
  - Linux's kernel `MAP_32BIT` flag only exists on `x86_64` (it is ignored or undefined on `arm64`, `rv64`, `la64`, and `ppc64le`).
  - `box_mmap()` strips `MAP_32BIT` from the kernel `mmap()` flags and uses Box64's userspace 32-bit virtual-memory allocator (`find32bitBlock` / `box32` address-space tracker) to pick a guaranteed free low-4GB hint address before calling `mmap()` and verifying the returned address fits in 32 bits.
- **Practical triage invariant:**
  - If a 32-bit guest fails with `MAP_FAILED` / `ENOMEM` or segfaults on a truncated high address (`0x7f...` truncated to 32 bits), check whether a native library or custom wrapper returned a 64-bit host pointer directly to guest code instead of allocating via `box_mmap(..., MAP_32BIT, ...)` or converting it in `src/wrapped32/`.
  - On non-x86_64 hosts (RV64, ARM64), native host libraries (`libc`, GPU drivers, Vulkan ICDs) and the Box64 executable itself are loaded high by the kernel, while guest ELF32 mappings and Box32 heaps live strictly in the low 4 GiB managed by `custommem.c`.
