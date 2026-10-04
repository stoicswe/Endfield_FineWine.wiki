# CrossOver Wine Architecture on macOS

> **Engineering Reference** — Deep technical documentation of CrossOver's Wine implementation on Apple Silicon, covering the `win32on64` architecture, Rosetta 2 translation layer, bundle structure, and implications for compatibility work.

---

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution that enables running Windows applications on macOS and Linux. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, governed by **LGPL-2.1** for the Wine portions — which is why source code must be published.

| Aspect | Details |
|--------|---------|
| **License (Wine portions)** | LGPL-2.1-or-later |
| **Source availability** | [CodeWeavers source page](https://www.codeweavers.com/crossover/source) · [Git mirror](https://github.com/tbodt/crossover-wine) |
| **Community build fork** | [`Gcenx/winecx`](https://github.com/Gcenx/winecx) (branch `crossover-wine`) |
| **Current base** | CrossOver 26.x → Wine 11.x · CrossOver 27 → Wine 12.x (native arm64) |

---

## The `win32on64` Architecture

### Why It Exists

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run.

### How It Works

`win32on64` runs **32-bit x86 Windows code inside a single 64-bit macOS process**:

- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (Local Descriptor Table)** / `i386_set_ldt`
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- 16-bit executables are unsupported

### Compiler Requirement

`win32on64` **requires a custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary.

```bash

# Stock upstream LLVM/Clang CANNOT build this

./configure --enable-win32on64  # Requires CodeWeavers' patched clang
```bash

**Resulting loader binaries:**
- `wine32on64` — main 32-on-64 loader
- `wine32on64-preloader` — preloader variant (naming consistent with upstream conventions)

> **Architectural difference:** This is **macOS-specific and compiler-dependent**, which is why upstream Wine never merged it. Microsoft/Wine WoW64 uses a completely different approach.

---

## Apple Silicon: x86_64 Under Rosetta 2

### Current Execution Model

On Apple Silicon, CrossOver Wine is an **x86_64 build** translated by Apple's **Rosetta 2** (x86_64 → arm64):

```json
Windows API
    │
    ▼
Wine (x86_64)
    │
    ▼
Rosetta 2 (x86_64 → arm64 JIT translation)
    │
    ▼
arm64 CPU (Apple Silicon)
    │
    ├─ Graphics: D3DMetal / DXMT / DXVK+MoltenVK → Metal
    └─ Sync:     MSync (kqueue / Mach semaphores)
```python

> ⚠️ **Important nuance:** The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" oversimplifies. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being dropped (see below).

### The arm64 Transition (Strategic Risk)

CodeWeavers has announced **native arm64 CrossOver** builds:

| Milestone | Details |
|-----------|---------|
| **Linux preview** | November 2025 |
| **Mac in progress** | Targeting CrossOver 27+ |
| **Goal** | Drop Rosetta 2 **before Apple removes it (~macOS 28 / 2027)** |
| **CrossOver 27** | Retires `win32on64` / 32-bit bottles, drops Intel Mac support entirely, requires Apple Silicon on **macOS 14 Sonoma or later** |

**Why this matters for compatibility work:** The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish.

---

## CrossOver vs. Proton: Key Architectural Differences

| Component | CrossOver (macOS) | Proton (Linux) |
|-----------|-------------------|----------------|
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI driver** | Mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/anti-cheat hacks** | CrossOver-specific | Proton/dw-proton-specific |

**Implication:** dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine with different architecture, graphics stack, and synchronization primitives.

---

## Bundle Layout — Files You Will Edit

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← Added to PATH by CrossOver
            │   ├── wine                     # wineloader
            │   ├── wine64
            │   ├── wine64-preloader         # and/or wine32on64 / wine32on64-preloader
            │   ├── wineserver               # Per-prefix daemon, 64-bit macOS process
            │   └── wineloader
            ├── lib/wine/                    # 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                  # 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/               # GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           # [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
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

```yaml
cxbottle.conf          # Bottle configuration (backend, DLSS, MSync, etc.)
*.reg                  # Registry hives (user.reg, system.reg, etc.)
drive_c/               # Virtual C: drive
dosdevices/            # DOS device mappings (z: → /, etc.)
cxassoc.conf           # File associations
cxmenu.conf            # Menu/shortcut registrations
cxnsplugin.conf        # Browser plugin config
desktopdata/           # Desktop integration data
windata/               # Window manager data
```yaml

---

## Graphics Backend Selection

CrossOver 26 exposes **five per-bottle backends** via Advanced Settings:

| Backend | Key | Description |
|---------|-----|-------------|
| **Auto** | (key absent) | CrossOver chooses |
| **D3DMetal** | `d3dmetal` | DirectX 11/12 → Metal (Apple GPTK) |
| **DXMT** | `dxmt` | D3D11/10 → Metal (3Shain/dxmt) |
| **DXVK** | `dxvk` | DirectX 9/10/11 → Vulkan → MoltenVK |
| **WineD3D** | `wined3d` | Wine's built-in D3D implementation |

### Configuration Keys (`cxbottle.conf`)

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = d3dmetal        # or dxmt, dxvk, wined3d
CX_ACTIVE_GRAPHICS_BACKEND = d3dmetal # runtime-active backend
D3DM_ENABLE_METALFX = 1               # DLSS via MetalFX (D3DMetal)
DXMT_ENABLE_NVEXT = 1                 # DLSS via MetalFX (DXMT)
WINEMSYNC = 1                         # Mach-semaphore sync
```sql

> **Legacy keys** (`WINED3DMETAL=1`, `WINEDXVK=1`, `WINEESYNC=1`) are migrated by bottle templates' `upgrade_graphics_settings()`.

### Backend Selection Mechanism

`lib/wine/x86_64-unix/cxcompatdb.so` is the **per-process backend selector**. It is `dlopen()`ed by `ntdll.so` at process start (CW Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`).

Key strings from `cxcompatdb.so`:
```sql
CX_ACTIVE_GRAPHICS_BACKEND
CX_GRAPHICS_BACKEND
d3dmetal
dxmt
dxvk
lib/dxmt
lib/dxvk
lib/vkd3d-proton
redirect_nvngx_to_d3dmetal
set_graphics_backend
using %s as the graphics backend
```text

**Critical detail:** The bottle's `system32/d3d11.dll` is **NOT rewritten** — it remains the stock wined3d file. The backend is applied by redirecting the *load*, not by copying files into the prefix.

---

## The Four D3D11 Implementations Inside CrossOver 26.x

Measured in `CrossOver_Endfield_Patch.app` (v26.2):

| # | Path | Size | Description |
|---|------|------|-------------|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425 KB | Wine **wined3d** D3D11 (stock, also in bottle's `system32`) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114 KB | **D3DMetal / GPTK shim** — thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4.7 MB | **DXMT** — full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3.1 MB | **DXVK** — full native D3D11→Vulkan implementation |

Same four-way split exists for `dxgi.dll`, `d3d12.dll`, `nvapi64.dll`, `nvngx.dll`. DXMT also ships `winemetal.dll` + unix-side `winemetal.so`.

**Consequence for hooking frameworks:** A *real*, full D3D11 implementation exists as a normal PE DLL for DXMT and DXVK — the same kind of file 3DMigoto/ReShade hook on Windows and Linux. The D3DMetal path is a **shim**, not a full implementation.

---

## Building CrossOver Wine from Source

### Prerequisites

| Tool | Source | Notes |
|------|--------|-------|
| **CodeWeavers patched clang** | `gcenx/wine/cx-llvm` (Homebrew) or compile from tarball | Required for `--enable-win32on64` |
| **bison ≥ 3.0** | `brew install bison` | Must be ahead of system bison (2.3) on PATH |
| **mingw-w64** | `brew install mingw-w64` | Cross-compiler for PE binaries |
| **meson** | `brew install meson` | For DXVK/vkd3d |
| **pkg-config, git, make, flex** | Xcode CLT / Homebrew | Standard build tools |

### Build Process (Two-Stage)

```bash

# Environment setup (from GabLeRoux build_local.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Stage 1: 64-bit tree

mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# Stage 2: 32-on-64 tree (depends on wine64)

mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"
CC=clang CXX=clang++ <same CFLAGS/LDFLAGS> \
<src>/configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
  --without-sane --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```bash

### Critical Build Notes

1. **Build runs under `arch -x86_64`** — the DIY FOSS build produces x86_64 binaries that run under Rosetta 2. This is **not** a native arm64 Wine.
2. **`cx-llvm` availability** — `gcenx/wine/cx-llvm` Homebrew bottle was reported unavailable (GabLeRoux issue #51, May 2025). May need to compile bundled `clang/llvm` from CrossOver source tarball.
3. **Source tarball** — `crossover-sources-<VERSION>.tar.gz` from CodeWeavers (directory listing returns 403 to automated fetchers; use browser).
4. **Minimal build** — For module swapping, a 64-bit-only build with standard toolchain suffices (Endfield is 64-bit only).

---

## Swapping Custom Wine into CrossOver

### The Surgical Module Swap Approach

Instead of replacing the entire CrossOver bundle, swap **only the patched modules**:

| Module | Location in CrossOver | Respons
