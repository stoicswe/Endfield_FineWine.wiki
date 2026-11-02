# Crossover Wine Architecture

## Overview

The `crossover_wine_architecture` page documents the architecture of CrossOver's Wine distribution on macOS and how Endfield_FineWine surgically modifies it to run **Arknights: Endfield** on Apple Silicon. This is the engineering reference for the build, swap, and deployment pipeline.

**CrossOver** (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers patches, still governed by **LGPL-2.1** for the Wine portions. The active build fork used by the community is **`Gcenx/winecx`** (branch `crossover-wine`).

> **Key fact:** On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2** to arm64. This is the only configuration where the load-bearing dw-proton `#ifdef __x86_64__` int3 dispatcher spoof compiles.

---

## 1. How CrossOver's Wine Differs from Upstream Wine

| | CrossOver (macOS) | Proton (Linux) | Upstream Wine |
|---|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | classic multilib / WoW64 | native WoW64 (Linux) |
| **GUI driver** | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` | X11 / Wayland |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan | Software rendering / native |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) | Unix signals |
| **App/anti-cheat hacks** | CrossOver-specific | Proton/dw-proton-specific | none |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

---

## 2. `win32on64` — the Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table) / `i386_set_ldt`.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named **`wine32on64`** (and `wine32on64-preloader`).

> ⚠️ **Note for Endfield_FineWine:** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, and all game DLLs at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the custom compiler entirely.

### The arm64 Transition (Strategic Risk)

- CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since Nov 2025, Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**.
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.

**Why this matters:** the dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. **Pin to an x86_64 CrossOver base for now.**

---

## 3. Bundle Layout — The Files You Will Edit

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

---

## 4. The Three Swapped Modules

Endfield_FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules** into a copy of `CrossOver.app`. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The fix (now automated in `swap-into-crossover.sh`):

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```python

---

## 5. Graphics Translation Pipeline

### Backend Selection

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Rendering | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | **Recommended.** Smooth, fast |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | 🔶 Slower | Works but lower FPS |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader compilation stutter |

Enable **MSync**. For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds).

The `cxbottle.conf` keys (verified 2026-09 against CrossOver 26.3.0):

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

### The Four D3D11 Implementations Inside CrossOver

| # | `d3d11.dll` | Size | What it is |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425 552 B | Wine **wined3d** D3D11 (stock, copied into bottle's `system32`) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114 240 B | **D3DMetal / GPTK shim** — thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4 772 768 B | **DXMT** — full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3 165 760 B | **DXVK** — full native D3D11→Vulkan implementation |

**The bottle's `system32/d3d11.dll` is NOT rewritten.** The backend is applied by redirecting the *load*, not by copying files into the prefix.

---

## 6. The Build Process

### Dependencies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

### Build Steps

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh
```bash

### Step-by-Step Breakdown

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang.

---

## 7. Code-Signing and Deployment

### The Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

**(A) Strip the signature** fails once the copy carries a `com.apple.provenance` xattr. With the seal stripped, **every binary inside is SIGKILLed** (`wineserver --version` exits 137) and a *"CrossOver_Endfield_Patch" is damaged and can't be opened* dialog appears.

**(B) Re-seal the outer bundle ad-hoc** works cleanly:

```bash

# on a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```text

- Nested binaries keep CodeWeavers' Developer ID signatures. `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them.
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`.

### Bundle Identifier Separation

If the patched app keeps `CFBundleIdentifier` as `com.codeweavers.CrossOver`, macOS Launch Services considers both original and patched copies interchangeable. Bottle-created app launchers frequently delegate to the original `CrossOver.app`, bypassing the anti-cheat wine modules.

The fix:
1. `CFBundleIdentifier` → `com.codeweavers.CrossOvEF` (25 characters, byte-identical length)
2. Seed launcher templates (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) are patched to target `com.codeweavers.CrossOvEF`
3. Newly created app launchers automatically route to the patched build

---

## 8. The Two Rosetta 2 Signal Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs
