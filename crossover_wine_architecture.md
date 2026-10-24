# CrossOver Wine Architecture

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution that enables Windows applications and games to run on macOS and Linux without a Windows license. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions — which is why the source must be published.

For **Arknights: Endfield** on Apple Silicon, understanding CrossOver's Wine architecture is essential. The patched build used by this project is an **x86_64 Wine translated by Rosetta 2** to arm64, with a custom graphics stack and synchronization layer.

```mermaid
flowchart TD
    WindowsAPI["Windows API Calls"] --> Wine["Wine (x86_64)"]
    Wine --> Rosetta["Rosetta 2 Translation (x86_64 → arm64)"]
    Rosetta --> CPU["Apple Silicon CPU (arm64)"]
    
    Wine --> Graphics["Graphics: D3DMetal / DXMT / DXVK+MoltenVK → Metal"]
    Wine --> Sync["Sync: MSync (kqueue / Mach semaphores)"]
```html

> **Key fact:** On Apple Silicon, CrossOver's Wine is an **x86_64 build**. The entire 64-bit Wine process is translated by Apple's Rosetta 2, and any win32on64 32-bit guest code runs on top of that.

---

## `win32on64` — The Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

### How It Works

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table) / `i386_set_ldt`
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- 16-bit executables are unsupported

### The Custom Compiler Requirement

`win32on64` requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**

```bash

# Enabled with:

./configure --enable-win32on64

# Resulting loader binaries are named:

# wine32on64

# wine32on64-preloader

```text

This is **architecturally different from Microsoft/Wine WoW64** — win32on64 is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

---

## Apple Silicon: x86_64 Under Rosetta 2

On Apple Silicon, CrossOver Wine is an **x86_64 build**. The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```python
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

### Why This Matters for the dw-proton Patches

The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish:

- CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since Nov 2025, Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**

> ⚠️ **Strategic risk:** The working fix needs an **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64**. Pin to an x86_64 CrossOver base for the current working configuration.

---

## How CrossOver's Wine Differs from Proton's Wine

| Aspect | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

---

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
            │   └── apple_gpt/               ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```bash

### Runtime Environment

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (Prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

### The Three Swapped Modules

The patched build swaps only three core modules into CrossOver:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

---

## The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The fix (now automated in `swap-into-crossover.sh`):

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```python

This ensures every process logs `set_graphics_backend using d3dmetal as the graphics backend` and DX11 device creation succeeds.

---

## Graphics Translation Pipeline

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### The Four D3D11 Implementations Inside CrossOver 26.x

| # | `d3d11.dll` | Size | What it is |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425,552 B | Wine **wined3d** D3D11 (the "stock" one) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114,240 B | **D3DMetal / GPTK shim** — thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4,772,768 B | **DXMT** — full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3,165,760 B | **DXVK** — full native D3D11→Vulkan implementation |

The backend is chosen **per process** from the bottle's `CX_GRAPHICS_BACKEND`, applied by `cxcompatdb.so`. The bottle's `system32/d3d11.dll` is **NOT rewritten** — the backend is applied by redirecting the *load*, not by copying files into the prefix.

### Backend Selection in CrossOver 26

The GUI stores backend settings in the bottle's `[EnvironmentVariables]` section:

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

---

## Synchronization: MSync

CrossOver uses **MSync** (Mach-semaphore-based synchronization) instead of the Linux esync/fsync eventfd/futex model. This is enabled in the bottle via `WINEMSYNC=1` in `cxbottle.conf`.

MSync is important for performance under Rosetta 2, where the x86_64→arm64 translation overhead makes every syscall expensive. The Mach semaphore primitive provides lower-latency wakeups than traditional futex-based synchronization.

---

## Building CrossOver's Wine from Source

### Dependencies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

### Build Script

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

### Key Build Characteristics

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else
- The build renders a live dashboard in the terminal (step checklist, progress bars, a scrolling tail of each step's log; full logs land in `build/*.log`). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it

---

## The arm64 Transition — Strategic Implications

CodeWeavers is actively developing **native arm64 CrossOver** builds. This has significant implications for this project:

| Configuration | int3 Hack Compiles? | Status |
|---|---|---|
| x86_64 Wine under Rosetta 2 | ✅ Yes (`#ifdef __x86_64__` satisfied) | **Current working configuration** |
| Native arm64 Wine | ❌ No — `int3_stub` and the spoof branch vanish | Future direction |

The DIY FOSS build path produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. A native arm64 port keeps the em-backports and the QPC fix but **loses the int
