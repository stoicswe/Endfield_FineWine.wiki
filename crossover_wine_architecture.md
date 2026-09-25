# CrossOver Wine Architecture on macOS

**Engineering Reference** | **Endfield_FineWine Project**

---

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution that enables running Windows applications on macOS and Linux. Its Wine implementation is a **fork of upstream Wine** with CodeWeavers-specific patches, governed by **LGPL-2.1** for the Wine portions. This document details the architecture of CrossOver's Wine on macOS, with emphasis on Apple Silicon (M-series) systems.

> **Source**: CrossOver source tarballs at <https://media.codeweavers.com/pub/crossover/source/> (directory listing returns HTTP 403 to automated fetches)  
> **Git mirror**: `tbodt/crossover-wine` (LGPL-2.1)  
> **Community build fork**: `Gcenx/winecx` (branch `crossover-wine`)

---

## The `win32on64` Architecture

### Problem: No 32-bit Support on macOS 10.15+

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run.

### Solution: `win32on64`

CrossOver's answer is **`win32on64`** — a macOS-specific architecture that runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.

| Aspect | Detail |
|--------|--------|
| **Mechanism** | Uses a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (Local Descriptor Table)** / `i386_set_ldt` |
| **SIP History** | On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need |
| **Process Model** | All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit |
| **16-bit Support** | Unsupported |
| **Compiler Requirement** | Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.** |
| **Configure Flag** | `./configure --enable-win32on64` |
| **Output Binaries** | `wine32on64` (and `wine32on64-preloader` — the `-preloader` suffix is consistent with upstream naming) |

> **Key Distinction**: This is **architecturally different from Microsoft/Wine WoW64**. `win32on64` is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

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

> ⚠️ **Important Clarification**: The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" oversimplifies. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being dropped (see below).

### The arm64 Transition (Strategic Risk)

| Milestone | Detail |
|-----------|--------|
| **Linux Preview** | Native arm64 CrossOver builds since November 2025 |
| **Mac Progress** | In progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)** |
| **CrossOver 27** | Retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, requires Apple Silicon on **macOS 14 Sonoma or later** |

**Why This Matters for Endfield_FineWine**: The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. This is a key architectural constraint for long-term viability.

---

## CrossOver Wine vs. Proton Wine

| Component | CrossOver (macOS) | Proton (Linux) |
|-----------|-------------------|----------------|
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI Driver** | Mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/Anti-cheat Hacks** | CrossOver-specific | Proton/dw-proton-specific |

**Implication**: dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine. Rebase conflicts are expected.

---

## Bundle Layout

The files you will edit when modifying CrossOver's Wine:

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← Added to PATH by CrossOver
            │   ├── wine                     ← wineloader
            │   ├── wine64
            │   ├── wine64-preloader         ← (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver               ← Per-prefix daemon, 64-bit macOS process
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/               ← GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```bash

### Runtime Environment

```bash
CX_ROOT           = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH             += .../SharedSupport/CrossOver/bin
WINESERVER        = .../bin/wineserver
WINELOADER        = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```yaml

### Bottle (Prefix) Structure

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` with:

- `cxbottle.conf` — bottle configuration
- `*.reg` — registry files
- `drive_c` — C: drive
- `dosdevices` — DOS device mappings
- `cxassoc.conf`, `cxmenu.conf`, `cxnsplugin.conf` — integration configs
- `desktopdata`, `windata` — desktop integration data

See [Swapping into CrossOver](05-swapping-into-crossover.md) for editing these.

---

## Building CrossOver Wine from Source

### Prerequisites

| Dependency | Purpose |
|------------|---------|
| `cx-llvm` (CodeWeavers patched Clang/LLVM) | Required for `--enable-win32on64`; stock LLVM cannot build it |
| `mingw-w64` | Windows cross-compiler |
| `bison` ≥ 3.0 | Must be ahead of system bison (2.3) on PATH |
| `meson`, `pkg-config`, `flex`, `git`, `make` | Build toolchain |
| `freetype`, `gnutls`, `molten-vk`, `sdl2` | Runtime libraries |

### Build Process (Two-Stage)

```bash

# Stage 1: Build 64-bit tree

mkdir -p build/wine64 && cd build/wine64
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../../sources/wine/configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# Stage 2: Build 32-on-64 tree against 64-bit tree

mkdir -p ../wine32on64 && cd ../wine32on64
CC=clang CXX=clang++ <same CFLAGS/LDFLAGS> \
../../sources/wine/configure --enable-win32on64 --with-wine64=../wine64 \
  --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
  --without-sane --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```bash

> **Note**: The build runs under `arch -x86_64` (Rosetta host) because the output is x86_64 binaries.

### Critical Toolchain Issue

The `cx-llvm` Homebrew bottle (`gcenx/wine/cx-llvm`) was reported **unavailable as of May 2025** (GabLeRoux issue #51). If unavailable, you must compile the bundled `clang/llvm` + `clang/clang` from the CrossOver source tarball — a multi-hour process.

---

## Swapping Custom Wine into CrossOver

### The Surgical Approach

Instead of replacing the entire CrossOver app, swap only the modified modules:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Signal handling, exception dispatch, syscall layer |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Kernel32 API, `KiUser*Dispatcher` spoofing |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | NT kernel API backports for anti-cheat |

### Code Signing Requirements

Editing binaries inside a signed `.app` invalidates the bundle seal. On Apple Silicon with hardened runtime + library validation, replacement dylibs not signed by Apple or the **same Team ID** won't load.

**Approach A — Strip Signature** (what CXPatcher does):
```bash
rm -rf CrossOver_patched.app/Contents/_CodeSignature
rm -rf CrossOver_patched.app/Contents/CodeResources
xattr -drs com.apple.quarantine CrossOver_patched.app
```bash

**Approach B — Ad-hoc Re-sign** (more robust):
```bash
codesign --force --deep --sign - CrossOver_patched.app
xattr -drs com.apple.quarantine CrossOver_patched.app
spctl -a -vv CrossOver_patched.app
```bash

> **Verified Recipe (2026-09, CrossOver 26.3 / macOS 27.0 / M4)**: Stripping only works while the copy has no `com.apple.provenance` xattr. Re-sealing the outer bundle ad-hoc with `--preserve-metadata=entitlements` works reliably. See [05-swapping-into-crossover.md](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

---

## Graphics Architecture

CrossOver 26 bundles multiple graphics backends:

| Backend | Description | Status |
|---------|-------------|--------|
| **D3DMetal 3.0** | DirectX 11/12 → Metal directly (Apple GPTK 3) | Bundled, default |
| **DXMT** | Open-source D3D11/10 → Metal (CodeWeavers-funded) | Bundled v0.72 |
| **DXVK + MoltenVK** | DirectX 9/10/11 → Vulkan → Metal | Bundled |
| **vkd3d 1.18** | DirectX 12 → Vulkan → MoltenVK → Metal | Bundled |

### Per-Bottle Backend Selection (CrossOver 26)

Configured via `cxbottle.conf` `[EnvironmentVariables]`:

| GUI Setting | Config Key | Values |
|-------------|------------|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

Legacy keys (`WINED3DMETAL=1`, `WINEDXVK=1`, `WINEESYNC=1`) are migrated automatically.

---

## The `cxcompatdb.so` Dependency Chain

A critical but often overlooked detail: CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

**dyld resolves rpaths through the calling binary (`ntdll.so`)**. CodeWeavers' `ntdll.so` carries `@loader_path/../../../lib64`; a minimal Wine build's `ntdll.so` only has `@loader_path/`. Without the correct rpath, `cxcompatdb.so` silently fails to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Fix**: Bake `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH`:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" .../x86_64-unix/ntdll.so
codesign --force --sign - .../x86_64-unix/ntdll.so
```bash

---

## Open Questions

1. **Exact newest CrossOver source tarball filename/version** — directory listing returns HTTP 403
2. **Whether modern CrossOver (26/27) still ships `wine32on64`** or has fully moved to WoW64-style 32-on-64, and the exact version where `win32
