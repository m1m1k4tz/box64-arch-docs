# Native Library Wrapping, Signatures & Callbacks (`src/wrapped/`)

Box64's defining "twist" is wrapping host system libraries (`libc`, `libm`, `libpthread`, `libGL`, `libvulkan`, `SDL2`, `GTK`, etc.) natively instead of emulating their x86_64 binaries. This document describes the `wrapped*_private.h` macro DSL, 64-bit and 32-bit (`BOX32`) signature codes, custom `my_*` / `my32_*` wrappers, guest callback trampolines, and code-generation scripts.

---

## 1. Directory & Tooling Overview

| Path | Role |
| :--- | :--- |
| `src/wrapped/wrapped<lib>_private.h` | Declarative symbol export table (`GO*` / `DATA*` macros) for 64-bit guest libraries. |
| `src/wrapped/wrapped<lib>.c` | Library loader hooks (`wrapped<lib>_init` / `_fini`), `my_*` custom C wrappers, and guest callback trampolines. |
| `src/wrapped32/wrapped<lib>_private.h` & `.c` | 32-bit (`BOX32`) counterparts handling 32-bit pointer truncation (`ptr_t` / `ulong_t`), i386 `R_ESP` stack ABI, and 32↔64 struct layout conversion (`my32_*`). |
| `rebuild_wrappers.py` / `rebuild_wrappers_32.py` | Code generators invoked by CMake (or manually; **generated files must be committed in PRs** per `CONTRIBUTING.md`) producing `src/wrapped{,32}/generated/*`. |
| `rebuild_vulkan.py` | Standalone generator for Vulkan wrapper tables from `vk.xml` (not run during CMake builds). |
| `wrapperhelper/` | Standalone C preprocessor/type-solver (`bin/wrapperhelper`) that reads `#pragma wrappers` support headers and fills or checks `wrapped*_private.h` signatures. |
| `src/tools/bridge.c` & `callback.c` | `onebridge_t` (`0xCC 'S' 'C'`) native-call bridge allocator and `RunFunction*` host→guest callback runners. |

---

## 2. How Wrapped Symbol Dispatch Works

1. When guest ELF symbol resolution binds an import (e.g. `deflate` from `libz.so.1`), Box64 looks up the symbol in the wrapped library's hash maps populated from `wrapped<lib>_private.h`.
2. Box64 allocates a 32-byte `onebridge_t` (`src/tools/bridge_private.h`) starting with `0xCC, 'S', 'C'` (`INT3` + magic), storing:
   - `wrapper_t w`: a generated marshaling thunk such as `iFpi(x64emu_t* emu, uintptr_t fcn)` in `src/wrapped/generated/wrapper.c` that reads arguments from guest registers/stack (`R_RDI, R_RSI, ...` / `emu->xmm[...]`), calls `((iFpi_t)fcn)(...)`, and writes the return value back to `R_RAX` / `emu->xmm[0]` / `fpu`.
   - `uintptr_t f`: either the `dlsym()`-resolved host function pointer (`GO`/`GOW`) or Box64's custom `my_<sym>` function (`GOM`/`GOWM`/`GO2`).
3. Both the interpreter (`0xCC` trap in `Run()`) and DynaRec (`isNativeCallInternal()` direct/inline native call emission) invoke `(w)(emu, f)` seamlessly.

---

## 3. `wrapped*_private.h` Macro Reference

Every `wrapped*_private.h` file begins with a 4-line SPDX + `#if !(defined(GO) && defined(GOM) && defined(GO2) && defined(DATA))` guard (`wrapperhelper` unconditionally skips the first 4 lines) followed by sorted macro entries:

| Macro | Weak Variant | Meaning |
| :--- | :--- | :--- |
| `GO(sym, sig)` | `GOW(sym, sig)` | Direct pass-through to host `dlsym(lib, "sym")` using generated wrapper thunk `sig`. **Must not** include `E` in `sig`. |
| `GOM(sym, sig)` | `GOWM(sym, sig)` | Routes to custom `EXPORT ... my_sym(...)` (64-bit) or `my32_sym(...)` (32-bit) in `wrapped<lib>.c` and adds `sym` to the generated `SUPER()` function-pointer table (`my->sym`). Almost always takes `E` (`x64emu_t*`) as its first parameter (unless annotated with `//%noE`). |
| `GO2(sym, sig, target)` | `GOW2(sym, sig, target)` | Redirects `sym` to an arbitrary C function `target` (e.g. `my_signal` or `my_pthread_cond_wait_old` for `sym@GLIBC_2.2.5`). |
| `GOD(sym, sig, target)` | `GOWD(sym, sig, target)` | `long double` (`HAVE_LD80BITS`) conditional wrapper: behaves like `GO`/`GOW` on hosts with native 80-bit `long double`, and redirects to `target` (`GO2`/`GOW2`) on hosts where `long double` is 64-bit or 128-bit IEEE. |
| `GOS(sym, sig)` | `GOWS(sym, sig)` / `GOSM` | Return-by-hidden-pointer struct return convention (guest passes hidden `sret` pointer in `RDI` / stack, forwarded accurately to host). |
| `DATA(sym, size)` | **`DATAV(sym, size)`** | Direct global data symbol export of `size` bytes *(note: weak data uses **`DATAV`**, **not** `DATAW`)*. |
| `DATAB(sym, size)` | — | BSS / copy-relocation data object. |
| `DATAM(sym, size)` | — | Custom-Hooked data symbol resolved to `my_sym` in `wrapped<lib>.c`. |

### Special Comments & Directives Parsed by `rebuild_wrappers*.py`
- **`//%S <Char> <CStructType> <FlatSig>`**: Declares a library-local single-letter by-value struct alias `<Char>` expanded to `<FlatSig>` (via generated `*defs.h` / `*undefs.h`) while emitting accurate `<CStructType>` in `*types.h` typedefs.
- **`//%noE`**: Placed at the end of a `GOM(...)` line when `my_<sym>` intentionally omits the leading `x64emu_t* emu` parameter (e.g. `GOM(calloc, pFLL) //%noE`).
- **Symbol versions (`sym@VER`)**: Non-default ELF compatibility versions are written `GO2(pthread_cond_wait@GLIBC_2.2.5, iFEpp, my_pthread_cond_wait_old)`. Default ELF versions (`sym@@VER`) use the bare symbol name `sym`.
- **`#ifdef` / `#ifndef` / `#else` / `#endif`**: Supported around platform- or feature-conditional symbols (`STATICBUILD`, `ANDROID`, etc.), tracked as boolean `Clauses` by `rebuild_wrappers*.py`.

---

## 4. Signature String Format (`<ret><conv><args...>`)

Every function signature has at least 3 characters:
1. **Character 0 (`<ret>`):** Return type letter.
2. **Character 1 (`<conv>`):** Calling convention:
   - **`F`**: System V AMD64 ABI (or i386 cdecl in `wrapped32/`).
   - **`W`**: Windows x64 ABI (`RCX, RDX, R8, R9` + shadow space).
3. **Characters 2+ (`<args...>`):** Ordered parameter types (`v` alone means `(void)` no parameters; if `E` is used, `E` **must** be Character 2—the very first parameter—and the macro **must** be `GOM`/`GOWM`/`GO2`, never `GO`).

### 64-Bit Type Letters (`rebuild_wrappers.py`)

| Letter | C Type / Meaning | Notes |
| :---: | :--- | :--- |
| `v` | `void` | Return type, or sole parameter (`xFv`) for 0 arguments. |
| `E` | `x64emu_t*` | Current emulator pointer; **only** valid at index 2 (`?FE...`) in `GOM`/`GOWM`/`GO2`. |
| `c` / `C` | `int8_t` / `uint8_t` | Signed / unsigned 8-bit integer. |
| `w` / `W` | `int16_t` / `uint16_t` | Signed / unsigned 16-bit integer. |
| `i` / `u` | `int32_t` / `uint32_t` | Signed / unsigned 32-bit integer (`int` / `unsigned`). |
| `I` / `U` | `int64_t` / `uint64_t` | Signed / unsigned 64-bit integer. |
| `l` / `L` | `intptr_t` / `uintptr_t` | Pointer-sized signed (`long` on LP64) / unsigned (`size_t`, `ulong`). |
| `f` / `d` | `float` / `double` | Passed/returned in XMM registers. |
| `D` | `long double` | 80-bit x87 `long double` when `HAVE_LD80BITS`, else converted via `LD2localLD` (`double` fallback in `td_types_nold`). |
| `K` | `double` (from x86 `long double`) | Converts 80-bit x87 guest `long double` argument into host `double` (`FromLD`). |
| `p` | `void*` | Generic pointer. |
| `V` | `...` (variadic) | Guest variadic arguments; inside `my_*`, passed as `void*` stack/register cursor or unpacked with `myStackAlign`. |
| `A` | `va_list` | Guest x86_64 `va_list` (`__va_list_tag*`) requiring conversion via `CONVERT_VALIST` (`myalign.h`) before calling host `v*printf`! |
| `O` | `int32_t` (`open` flags) | Automatically translates x86 Linux `O_*` bitflags (`of_convert`) to host architecture `O_*` flags (e.g. `O_DIRECTORY`, `O_DIRECT`, `O_LARGEFILE` differ on ARM64!). |
| `S` | `void*` (`FILE*`) | Translates `_IO_2_1_stdin_`/`stdout_`/`stderr_` guest symbols to host `stdin`/`stdout`/`stderr` (`io_convert`). |
| `N` | `...` (optional `mode_t`) | 3rd argument of `open`/`openat` read only when `O_CREAT`/`O_TMPFILE` is present. |
| `H` | `unsigned __int128` | 128-bit integer pair (`RDX:RAX` or two GPRs). |
| `P` | `void*` (by-value struct ptr) | Small struct passed on stack/by address adapter. |
| `x` / `X` / `Y` | `complexf_t` / `complex_t` / `complexl_t` | C99 `_Complex float`, `_Complex double`, `_Complex long double`. |
| `0` / `1` | Constant `0` / `1` | Synthetic constant arguments injected during signature redirection. |

### Additional `BOX32` (`src/wrapped32/` / `rebuild_wrappers_32.py`) Extensions
On 64-bit hosts running 32-bit x86 guests (`BOX32`), pointers and `long` differ in width (`ptr_t = uint32_t`, `long_t = int32_t`), and all arguments sit on the 32-bit stack (`R_ESP + offset`):
- Always convert pointers with `from_ptrv(ptr32)` / `to_ptrv(host_ptr)` and `long`/`ulong` with `from_long` / `to_long` (`box32.h`). Host allocations returned to 32-bit guests **must** reside in the low 4 GiB address space (`box32` custom allocator / low-mmap).
- `rebuild_wrappers_32.py` supports inline multi-character pointer-to-struct marshaling delimiters:
  - **`r<fields>_`** (read-only `in` struct), **`B<fields>_`** (write-only `out` struct), **`b<fields>_`** (read-write `inout` struct) — automatically stack-allocates a 64-bit host struct, widens fields before the call, and narrows fields back into 32-bit guest memory after the call (e.g. `iFEpprLL_` for `struct timespec*`).
  - Domain marshalers: `h`/`H` (hash tables), `a`/`A` (`locale_t`), `X` (`Display*` via `getDisplay`), `n` (`xcb_connection_t*` via `align_xcb_connection32`), `2` (two-`uint32_t` struct), `M` (pair of 32-bit pointers).

---

## 5. Custom `my_*` Wrappers & Guest Callback Trampolines

### Writing a `GOM` (`my_*`) Wrapper
A function needs `GOM` (and an `EXPORT <ret> my_<name>(x64emu_t* emu, ...)` implementation in `wrapped<lib>.c`) whenever:
1. **Guest function pointers (callbacks)** are passed into a native library (`qsort`, `pthread_create`, `SDL_AddTimer`, `XML_SetElementHandler`, `atexit`, `signal`, X11/GTK hooks).
2. **Struct layouts or alignments differ** between x86_64/i386 and the host (`struct stat`, `epoll_event` which is `packed` 12 bytes on x86_64 vs 16 bytes on ARM64/RV64!, `jmp_buf`, `ucontext_t`, `va_list`) — see `src/include/myalign.h` and `myalign32.h`.
3. **`dlopen`/`dlsym`/symbol interception** or emulator state (`emu->quit`, `fork`, signals, Vulkan `pNext` chain alignment) is involved.

Inside `wrapped<lib>.c`, `#include "generated/wrapped<lib>types.h"` defines `SUPER()` listing every `GOM` symbol, and `#include "wrappercallback.h"` instantiates `<lib>_my_t* my` so `my->orig_func(...)` calls the real underlying host library function.

### The Callback Trampoline Pattern (`find_*_Fct` + `RunFunctionFmt`)
Host C libraries cannot jump directly to an x86 guest function address—doing so executes x86 machine bytes on an ARM64/RV64/LA64/PPC64LE CPU and crashes immediately with `SIGILL`/`SIGSEGV`. Every guest callback pointer `fct` passed to a native library must be wrapped:

```c
#define SUPER() GO(0) GO(1) GO(2) GO(3)

#define GO(A)                                                      \
static uintptr_t my_Cmp_fct_##A = 0;                               \
static int my_Cmp_##A(const void* a, const void* b)                \
{                                                                  \
    return (int)RunFunctionFmt(my_Cmp_fct_##A, "pp", a, b);        \
}
SUPER()
#undef GO

static void* find_Cmp_Fct(void* fct)
{
    if (!fct) return NULL;
    // Fast path: if `fct` is ALREADY a Box64 bridge wrapping a native function,
    // unwrap and hand the raw native function pointer straight back to the host!
    if (GetNativeFnc((uintptr_t)fct)) return GetNativeFnc((uintptr_t)fct);
    #define GO(A) if (my_Cmp_fct_##A == (uintptr_t)fct) return my_Cmp_##A;
    SUPER()
    #undef GO
    #define GO(A) if (my_Cmp_fct_##A == 0) { my_Cmp_fct_##A = (uintptr_t)fct; return my_Cmp_##A; }
    SUPER()
    #undef GO
    printf_log(LOG_NONE, "Warning, no more slot for <lib> Cmp callback\n");
    return NULL;
}
```

- **Reverse callback unwrapping:** If a native library *returns* a previously registered callback to guest code (e.g. `signal()`, `XSetErrorHandler()`), provide a matching `reverse_*_Fct()` that maps `my_Cmp_##A` back to `(void*)my_Cmp_fct_##A` (or wraps an unknown native callback via `AddCheckBridge()`).
- **`RunFunction*` family (`src/include/callback.h`):** `RunFunctionFmt( guest_addr, "fmt", ... )` (and `RunFunctionFmtD` for `double` returns) sets up a nested or re-entrant `x64emu_t` call frame with a sentinel exit bridge (`f == 0`), marshals arguments according to `"fmt"` signature letters, runs guest code (via DynaRec or interpreter), and returns the guest result.

---

## 6. Generated Files & Verification Checklist

- **Never hand-edit files inside `src/wrapped/generated/` or `src/wrapped32/generated/`** (`wrapper.c`, `wrapper.h`, `functions_list.txt`, `wrapped*types.h`, `wrapped*defs.h`, `wrapped*undefs.h`).
- After editing any `src/wrapped/wrapped*_private.h` or `src/wrapped32/wrapped*_private.h`:
  1. Run `./rebuild_wrappers.py` and/or `./rebuild_wrappers_32.py` (or build the CMake target, which runs them automatically).
  2. Stage and commit the updated `src/wrapped{,32}/generated/*` files alongside your `_private.h` and `.c` changes (`CONTRIBUTING.md` requirement).
  3. Build Box64 and run `ctest` (100% pass required).
