# CrossOver Wine Architecture on macOS

**Engineering Reference** | **Endfield_FineWine Project**

---

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution that enables running Windows applications on macOS and Linux. Its Wine implementation is a **fork of upstream Wine** with CodeWeavers-specific patches, governed by **LGPL-2.1** for the Wine portions. This document details the macOS-specific architecture that makes CrossOver work on Apple Silicon, which is critical context for understanding the Endfield_FineWine compatibility patches.

> **Source:** [CrossOver Source](https://www.codeweavers.com/crossover/source) | [Git Mirror](https://github.com/tbodt/crossover-wine) | [Community Build Fork](https://github.com/Gcenx/winecx/tree/crossover-wine)

---

## The `win32on64` Architecture

### The Core Problem

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and traditional WoW64 therefore cannot run on modern macOS.

### CrossOver's Solution: `win32on64`

CrossOver developed **`win32on64`**, a macOS-specific architecture that runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.

| Aspect | Implementation |
|--------|----------------|
| **Mechanism** | Uses a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (Local Descriptor Table)** / `i386_set_ldt` |
| **SIP History** | On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need |
| **Process Model** | All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit |
| **16-bit Support** | Unsupported |
| **Compiler Requirement** | Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.** |
| **Build Flag** | Enabled with `./configure --enable-win32on64` |
| **Binary Names** | `wine32on64` and `wine32on64-preloader` |

> ⚠️ **Architectural Distinction:** This is **fundamentally different from Microsoft/Wine WoW64**. `win32on64` is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

---

## Apple Silicon: x86_64 Under Rosetta 2

### Current Execution Model

On Apple Silicon, CrossOver Wine is an **x86_64 build**. The entire 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and `win32on64`'s 32-bit guest code is x86-emulated on top of that.

```json
Windows API
     │
     ▼
Wine (x86_64)
     │
     ├─► Rosetta 2 (x86_64 → arm64) ──► arm64 CPU
     │
     ├─► Graphics: D3DMetal / DXMT / DXVK+MoltenVK ──► Metal
     │
     └─► Sync: MSync (kqueue / Mach semaphores)
```python

> ⚠️ **Important Clarification:** The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being dropped (see below).

### The arm64 Transition — Strategic Risk

CodeWeavers has announced **native arm64 CrossOver** builds:
- Linux preview since November 2025
- Mac in progress
- Intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**

**CrossOver 27** will:
- Retire `win32on64` / 32-bit bottles in favor of 64-bit bottles
- Drop Intel Mac support entirely
- Require Apple Silicon on **macOS 14 Sonoma or later**

> **Why This Matters for Endfield_FineWine:** The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. See [Risks & Unknowns](08-risks-unknowns-open-questions.md#risk-2-the-linux-fixes-dont-port-to-crossovers-wine).

---

## CrossOver Wine vs. Proton Wine: Key Divergences

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

| Component | CrossOver (macOS) | Proton (Linux) |
|-----------|-------------------|----------------|
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI Driver** | Mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/Anti-cheat Hacks** | CrossOver-specific | Proton/dw-proton-specific |

---

## Bundle Layout — Files You Will Edit

Understanding the bundle structure is essential for the module swap deployment strategy used by Endfield_FineWine.

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← Added to PATH by CrossOver
            │   ├── wine                     # wineloader
            │   ├── wine64
            │   ├── wine64-preloader         # (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver               # Per-prefix daemon, 64-bit macOS process
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/               ← GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```bash

### Runtime Environment (Confirmed)

```bash
CX_ROOT            = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH              += .../SharedSupport/CrossOver/bin
WINESERVER         = .../bin/wineserver
WINELOADER         = .../bin/wineloader
DYLD_LIBRARY_PATH  = .../lib64
```yaml

### Bottle (Prefix) Structure

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` with:
- `cxbottle.conf` — bottle configuration
- `*.reg` — registry files
- `drive_c` — C: drive
- `dosdevices` — DOS device mappings
- `cxassoc.conf`, `cxmenu.conf`, `cxnsplugin.conf`, `desktopdata`, `windata`

See [Swapping into CrossOver](05-swapping-into-crossover.md) for editing these.

---

## The Module Swap Strategy

Endfield_FineWine uses a **surgical module swap** rather than replacing the entire CrossOver bundle. Only three core modules are replaced:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

**dyld resolves rpaths through the calling binary (`ntdll.so`).** Because the minimal Wine build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The fix: bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Building CrossOver Wine from Source

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Source** | CrossOver 26.3 source tarball (~142 MB) from `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz` |
| **Compiler** | Standard Apple/Homebrew clang + `mingw-w64` (no `cx-llvm` needed for 64-bit-only build) |
| **Dependencies** | `bison` (≥3.0, ahead of system 2.3 on PATH), `mingw-w64`, `meson`, `pkg-config`, `git`, `make`, `flex` |
| **Architecture** | Build runs under `arch -x86_64` (Rosetta host) |

### Why No `cx-llvm` / `win32on64` Needed

Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, `EndfieldBase.dll` and all game DLLs at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code. A **64-bit-only Wine** builds with the **standard toolchain**, sidestepping the (now-unavailable) patched CrossOver clang.

See [Building CrossOver Wine](04-building-crossover-wine.md) for complete build instructions.

---

## Code Signing & Deployment

After swapping modules, the bundle must be re-signed:

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # Must pass before first launch
```text

Key points:
- Nested binaries keep CodeWeavers' Developer ID signatures
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`
- Swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`

See [Swapping into CrossOver](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4) for the complete verified recipe.

---

## Open Questions

| Question | Status |
|----------|--------|
| Exact newest CrossOver source tarball filename/version | Directory listing returns HTTP 403 |
| Whether modern CrossOver (26/27) still ships `wine32on64` or has fully moved to WoW64-style 32-on-64 | Unknown |
| Upstream Wine base version each CrossOver release forks from | Needed for patch rebasing reasoning |
| Whether CrossOver v20.0.0 shipped modified LLVM/Clang in-tarball and v20.0.1+ removed them | **Unverifiable** from primary sources |

---

## Primary Sources

- [Gcenx/wine-on-mac README](https://github.com/Gcenx/wine-on-mac)
- [Gcenx/winecx `configure.ac`](https://github.com/Gcenx/winecx/blob/crossover-wine/configure.ac)
- [sarimarton compile gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647)
- [carette.xyz CrossOver deep-dive](https://carette.xyz/posts/deep_dive_into_crossover/)
- [CodeWeavers "What's in and out for CrossOver 27"](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27)
- [CrossOver Source](https://www.codeweavers.com/crossover/source)

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building from source |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Module swap, code-signing, SIP, quarantine |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, graphics backends |
| [13-working-solution.md](13-working-solution.md) | The complete working solution with all patches |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Risk register including arm64 transition impact |

---

## Navigation

← [02 — dw-proton ACE Patches](02-dwproton-ace-patches.md) | **Engineering Reference Index** | [04 — Building CrossOver Wine](04-building-crossover-wine.md) →

---

*Last updated: 2026-09-23 | Part of the Endfield_FineWine Engineering Reference*
