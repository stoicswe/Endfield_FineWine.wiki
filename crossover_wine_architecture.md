# CrossOver Wine Architecture — Engineering Reference

> **Section:** Engineering Reference  
> **Page:** `crossover_wine_architecture`  
> **Project:** Endfield_FineWine  
> **Status:** Stable — describes the CrossOver 26.x Wine architecture on Apple Silicon and the FineWine module-swap layer built on top of it.

This document is the engineering reference for **CrossOver's Wine on macOS**. It explains how CrossOver packages Wine, how the bundle is laid out, how the runtime environment is constructed, and how FineWine surgically replaces specific Wine modules to run Arknights: Endfield on Apple Silicon.

If you are looking for the user-facing setup steps, see [Installation & setup](../installation.md). For the patch-level details of the Wine modifications, see [Technical Architecture & Under the Hood](../technical.md).

---

## 1. Overview

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers patches, still governed by **LGPL-2.1** for the Wine portions — which is why the source must be published.

```json
Windows API
    │
    ▼
Wine (x86_64 under Rosetta 2 on Apple Silicon)
    │
    ├─ graphics:  D3DMetal / DXMT / DXVK + MoltenVK  →  Metal
    ├─ sync:      MSync (kqueue / Mach semaphores)
    └─ GUI:       winemac.drv (Cocoa / Quartz / Metal)
```python

On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Apple's Rosetta 2** to arm64. The entire 64-bit Wine process runs under translation; there is no native arm64 Wine in CrossOver 26.x.

> **Architectural note:** CrossOver is moving toward native arm64 builds (CrossOver 27 retires 32-bit bottles and Intel Macs). The FineWine patches target the x86_64-under-Rosetta configuration because the dw-proton int3 dispatcher spoof is `#ifdef __x86_64__`-guarded and only compiles into an x86_64 Wine.

---

## 2. What CrossOver Is

| Property | Detail |
|----------|--------|
| **License** | LGPL-2.1 for Wine portions (`COPYING.LIB`); proprietary for CodeWeavers-specific components |
| **Source** | <https://media.codeweavers.com/pub/crossover/source/> (directory listing returns HTTP 403 to automated fetches) |
| **Git mirror** | `github.com/tbodt/crossover-wine` (LGPL-2.1) |
| **Community build fork** | `Gcenx/winecx` (branch `crossover-wine`) |
| **Wine base (CrossOver 26)** | Wine 11.0 + NTSync |
| **GUI driver** | `winemac.drv` (mature Cocoa/Quartz/Metal driver) |

### win32on64 — the central macOS innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** / `i386_set_ldt`.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits thunk code to marshal calls across the 32/64-bit boundary. Stock upstream LLVM/Clang cannot build `--enable-win32on64`.
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named `wine32on64` (and `wine32on64-preloader`).

> **Endfield is 64-bit only.** FineWine builds a **64-bit-only Wine** with the standard toolchain (Apple/Homebrew clang + `mingw-w64`), sidestepping the custom compiler requirement entirely. See [04 — Building CrossOver Wine from Source](04-building-crossover-wine.md).

### The arm64 transition

CodeWeavers has announced native arm64 CrossOver builds intended to drop Rosetta 2 before Apple removes it (~macOS 28, 2027). CrossOver 27 requires Apple Silicon on macOS 14 Sonoma or later and retires `win32on64` / 32-bit bottles.

This matters for FineWine because the dw-proton int3 hack exists **only in an x86_64 Wine**. The platform trend is toward native arm64 exactly where that fix would vanish.

---

## 3. How CrossOver's Wine Differs from Proton's Wine

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| **GUI driver** | `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/anti-cheat hacks** | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

---

## 4. Bundle Layout

The files you will edit or inspect live inside the CrossOver application bundle:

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
```bash

### Runtime environment

Confirmed from CodeWeavers forum output:

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (prefixes)

Bottles live at:

```text
~/Library/Application Support/CrossOver/Bottles/<name>/
```html

Each bottle contains `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc. See [05 — Swapping Modules into CrossOver](05-swapping-into-crossover.md) for editing these.

---

## 5. Graphics Stack

CrossOver 26 bundles the following graphics components:

```text
Wine 11.0 · Wine Mono 10.4.1 · vkd3d 1.18 (D3D12→Vulkan) · DXMT v0.72 · D3DMetal 3.0
```text

### Backends

CrossOver 26's Advanced Settings expose **five per-bottle backends**: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

| Backend | Translation | DLSS (MetalFX) | Notes |
|---------|-------------|----------------|-------|
| **D3DMetal** | DirectX 11/12 → Metal directly | Yes | Apple's GPTK/D3DMetal payload; higher CPU sync overhead |
| **DXMT** | DirectX 10/11 → Metal | Yes (with NGX fix) | Thinner layer; recommended for Endfield with `-force-d3d11` |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK | No | Extra hop; no DLSS |
| **Wine (wined3d)** | WineD3D | No | Software fallback; not recommended for 3D games |
| **Auto** | CrossOver decides | — | Default |

### The `cxbottle.conf` keys

The GUI stores backend settings in the bottle's `[EnvironmentVariables]` section:

| GUI setting | Key | Values |
|-------------|-----|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

`ROSETTA_ADVERTISE_AVX` needs no key — CrossOver's `bin/wine` wrapper sets it to `1` unless you set it to `0`.

> **Endfield note:** The game defaults to Vulkan/DX12. DX12 fails under CrossOver 26.3 (`vkd3d` can't compile DXIL shaders → white screen). **DirectX 11** (`-force-d3d11`) is the most-tested renderer. Setting the CrossOver backend to D3DMetal is **not** enough to reroute DX12 — the game itself must run in DirectX 11 or Vulkan.

---

## 6. FineWine Module Swap Architecture

Instead of replacing the entire monolithic CrossOver app, FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules** into a copy of CrossOver. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### Swapped modules

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### The `LC_RPATH` / `cxcompatdb.so` dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because FineWine's minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## 7. Building CrossOver Wine from Source

FineWine builds a 64-bit-only Wine from CrossOver 26.3 source. This avoids the `cx-llvm` / `win32on64` custom compiler requirement because Endfield is 64-bit only.

### Prerequisites

| Tool | Requirement |
|------|-------------|
| macOS | Apple Silicon, macOS 15+ |
| Xcode CLT | `xcode-select --install` |
| Homebrew | Apple Silicon, `/opt/homebrew` |
| Rosetta 2 | `softwareupdate --install-rosetta --agree-to-license` |
| CrossOver | 26.3 (licensed, installed) |

### Homebrew dependencies

```bash
brew install bison mingw-w64 meson pkg-config
brew install freetype gnutls molten-vk sdl2
```python

> **Important:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` — it must NOT be `/usr/bin/bison`.

### Build script

FineWine provides `scripts/build-wine.sh`:

```bash

# One shot: de
