# CrossOver Wine Architecture

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution that forms the foundation of the Endfield_FineWine compatibility layer. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is why the source must be published.

This document covers the architecture of CrossOver's Wine on macOS, the `win32on64` mechanism, the Apple Silicon execution model, and the bundle layout that the patching tools interact with.

## What CrossOver Is

CrossOver is a commercial Wine distribution built on top of the open-source Wine project. Key characteristics:

- **Source tarballs:** Available from CodeWeavers (requires browser access; automated fetches receive HTTP 403)
- **Git mirror:** [`tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) (LGPL-2.1)
- **Active community build fork:** [`Gcenx/winecx`](https://github.com/Gcenx/winecx) (branch `crossover-wine`)

## The `win32on64` Mechanism — The Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

### How It Works

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table) / `i386_set_ldt`
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- 16-bit executables are unsupported

### Custom Compiler Requirement

`win32on64` requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**

To obtain the patched compiler:
- `brew install gcenx/wine/cx-llvm` (fast, but verify availability)
- Or compile the `clang/llvm` + `clang/clang` directories inside the CrossOver source tarball (slow, but self-contained and version-matched)

### Configuration

Enabled with:
```bash
./configure --enable-win32on64
```bash

Resulting loader binaries are named `wine32on64` and `wine32on64-preloader`.

> **Note:** This is architecturally different from Microsoft/Wine WoW64 — win32on64 is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

## Apple Silicon: It's x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```json
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

### The arm64 Transition — A Strategic Risk

CodeWeavers has announced **native arm64 CrossOver** builds:
- Linux preview since Nov 2025
- Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**

**Why this matters for Endfield_FineWine:** The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. Pin to an x86_64 CrossOver base for compatibility.

## How CrossOver's Wine Differs from Proton's Wine

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

## Bundle Layout — The Files You Will Edit

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← added to PATH by CrossOver
            │   ├── wine                     wineloader
            │   ├── wine64
            │   ├── wine64-preloader         (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver               (per-prefix daemon, 64-bit macOS process)
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/               ← GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```text

### Runtime Environment

Confirmed from CodeWeavers forum output:
```text
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (Prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, `cxassoc.conf`, `cxmenu.conf`, `cxnsplugin.conf`, `desktopdata`, `windata`.

Bottle-path override: `Contents/SharedSupport/CrossOver/etc/CrossOver.conf` → `[Bottle Defaults]` / `[EnvironmentVariables]` → `CX_BOTTLE_PATH`.

## The Patched Module Swap Architecture

The Endfield_FineWine project builds a **minimal 64-bit-only Wine** and swaps **only three core modules** into a copy of `CrossOver.app`, letting CrossOver provide everything else (D3DMetal/Metal, fonts, TLS):

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

## CrossOver Graphics Backend Selection

CrossOver 26's Advanced Settings expose **five per-bottle backends**: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

### `cxbottle.conf` Keys

The GUI stores backend settings in the bottle's `[EnvironmentVariables]` section:

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

The older `WINED3DMETAL=1` / `WINEDXVK=1` / `WINEESYNC=1` keys are legacy — bottle templates' `upgrade_graphics_settings()` migrates them to `CX_GRAPHICS_BACKEND` / `WINEMSYNC`.

`ROSETTA_ADVERTISE_AVX` needs no key — CrossOver's `bin/wine` wrapper sets it to `1` unless you set it to `0`.

### CrossOver 26 Graphics Stack

```bash
Wine 11.0 · Wine Mono 10.4.1 · vkd3d 1.18 (D3D12→Vulkan) · DXMT v0.72 · D3DMetal 3.0
```python

## Building CrossOver's Wine from Source

For the full build guide, see the [Building CrossOver Wine from Source](building-crossover-wine.md) documentation. Key points:

- The DIY FOSS build produces **x86_64 (Intel) Wine binaries that run under Rosetta 2** — it is NOT a native arm64 Wine
- GabLeRoux's `build_local.sh` hard-forces this with the shebang `#!/usr/bin/env arch -x86_64 bash`
- This is good news for the port: the dw-proton int3 hack is `#ifdef __x86_64__`, and this build path is exactly an x86_64 build — so the hack *will* compile in
- Build target = CrossOver 26.3 source (the release whose `CrossOver.app` is installed)
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs) — only 3 core modules are swapped into CrossOver

## Swapping Modules Into CrossOver

For the complete swap and code-signing guide, see [Swapping Modules into CrossOver](swapping-into-crossover.md). The process:

1. Copy `/Applications/CrossOver.app` (must be 26.3, matching the build's Wine 11.0 ABI)
2. Swap in the 3 patched modules
3. Patch bundle identifier (`CFBundleIdentifier -> com.codeweavers.CrossOvEF`)
4. Re-seal the bundle with ad-hoc signature
5. Verify before first launch

## Related Documentation

| Document | Topic |
|---|---|
| [Building CrossOver Wine from Source](building-crossover-wine.md) | Toolchain, dependencies, configure flags |
| [Swapping Modules into CrossOver](swapping-into-crossover.md) | CXPatcher mechanism, code-signing, SIP, quarantine |
| [Graphics and GPTK Overview](graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's renderers |
| [Rosetta 2 and Windows Spoofing](rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface, Wine-hiding levers |
| [The Working Solution](working-solution.md) | The complete patch set and deployment |

## Primary Sources

- Gcenx/wine-on-mac README — <https://github.com/Gcenx/wine-on-mac>
- Gcenx/winecx `configure.ac` — <https://github.com/Gcenx/winecx/blob/crossover-wine/configure.ac>
- carette.xyz CrossOver deep-dive — <https://carette.xyz/posts/deep_dive_into_crossover/>
- CodeWeavers "What's in and out for CrossOver 27" — <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27>
- CrossOver source — <https://www.codeweavers.com/crossover/source>
- Apple: Rosetta translation environment — <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment>
