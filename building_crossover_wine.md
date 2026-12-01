# Building CrossOver Wine from Source on Apple Silicon

> **Engineering Reference** — This document covers the complete process of building CrossOver's Wine from source on Apple Silicon Macs, including toolchain requirements, build configuration, and deployment considerations.

---

## Overview

Building CrossOver Wine from source is a critical step in creating the patched Wine runtime used by Endfield_FineWine. The build produces **x86_64 Wine binaries that run under Rosetta 2** — this is **not** a native arm64 Wine build. This architecture is essential because the dw-proton anti-cheat patches (specifically the int3 dispatcher spoof) are guarded by `#ifdef __x86_64__` and only compile in an x86_64 build.

### Key Build Facts

| Aspect | Detail |
|--------|--------|
| **Output Architecture** | x86_64 (Intel) — runs under Rosetta 2 on Apple Silicon |
| **Target CrossOver Version** | 26.3 (Wine 11.0 base) |
| **Build Time** | Multi-hour (primarily LLVM/Clang compilation) |
| **32-bit Support** | Via `win32on64` (requires patched Clang/LLVM) |
| **64-bit Only Build** | Possible with standard toolchain (recommended for Endfield) |

> ⚠️ **Important**: Arknights: Endfield is a **64-bit only** game. The `win32on64` layer exists solely to run 32-bit Windows applications. A **64-bit-only Wine build uses the standard toolchain** (Apple/Homebrew clang + `mingw-w64`) and **does not require the custom CrossOver Clang/LLVM**.

---

## Build-Viability Findings (Verified 2026-07-14)

### 1. `cx-llvm` (Prebuilt Patched Clang) is Unavailable

```bash

# This no longer works

brew tap gcenx/wine
brew install gcenx/wine/cx-llvm  # ❌ Formula not found
```text

The `gcenx/wine` tap now provides **only casks**, no `cx-llvm` formula. This confirms [GabLeRoux issue #51](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues/51).

### 2. CrossOver 26.3 Source Tarball Does Not Bundle Clang/LLVM

The source tarball (~142 MB at `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz`) contains:
```text
sources/
├── android, cabextract, freetype, glib, gnutls, makedep
├── moltenvk, po4a, vkd3d, wine
└── ❌ NO clang, NO llvm
```bash

### 3. 64-bit-Only Build Sidesteps the Compiler Blocker

Since Endfield is 64-bit only, you can build a **64-bit-only Wine** with the **standard toolchain** — no custom compiler needed. This is the **recommended path** for this project.

### 4. Toolchain Gaps on a Clean Machine

| Tool | Required Version | Install Command |
|------|------------------|-----------------|
| `bison` | ≥ 3.0 (system is 2.3) | `brew install bison` + prepend to PATH |
| `mingw-w64` | Latest | `brew install mingw-w64` |
| `meson` | Latest | `brew install meson` |
| `pkg-config`, `git`, `make`, `flex` | System provided | Usually present |

> ⚠️ **Critical**: `bison` **must be ≥ 3.0 and ahead of `/usr/bin/bison` on PATH**, or configure fails with "Your bison version is too old" — often after a multi-hour build.

---

## Source Download

### Official Source Page

- **Web**: <https://www.codeweavers.com/crossover/source> (⚠️ Returns HTTP 403 to automated fetchers; use a browser)
- **Tarball Pattern**: `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz`
- **Current Target**: `crossover-sources-26.3.0.tar.gz` (CrossOver 26.3 atop Wine 11.0)

### Version Context

| CrossOver | Wine Base | Release Date |
|-----------|-----------|--------------|
| 25.x | 10.0 | 2025-03-11 |
| **26.x** | **11.0** | **Feb 2026** |
| 27.x | 11.x | 2026-06+ |

---

## The `win32on64` Compiler Requirement

### What is `win32on64`?

CrossOver's solution for running 32-bit Windows code on macOS 10.15+ (which removed 32-bit support):
- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Uses Catalina-era kernel feature: **32-bit code segment in 64-bit process** via `i386_set_ldt`
- Requires **CodeWeavers-patched Clang/LLVM** that emits thunk code for 32/64-bit boundary crossing
- **Stock upstream LLVM/Clang cannot build `--enable-win32on64`**

### When You Need It

| Scenario | Need `win32on64`? |
|----------|-------------------|
| Running 32-bit Windows apps/installers | **Yes** |
| **Arknights: Endfield (64-bit only)** | **No** |
| Building full CrossOver compatibility | Yes |

---

## Dependencies (Homebrew)

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional (from CI workflow)

brew install gphoto2 gst-plugins-base krb5 sane-backends

# CrossOver < 22 additionally

brew install faudio little-cms2 libpng mpg123

# DXVK (v21+)

brew install meson glslang
```bash

---

## Environment Setup

Based on [GabLeRoux `build_local.sh`](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/blob/main/build_local.sh):

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14        # Avoids "segment DLL" / linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

> **Note**: For 64-bit-only builds, you can use Apple's clang instead of `cx-llvm`:
> ```bash
> export CC=clang
> export CXX=clang++
> ```

---

## Build Order: Two-Stage Process

### Stage 1: Build 64-bit Wine (`wine64`)

```bash
mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"

CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x

make -j$(sysctl -n hw.ncpu)
```bash

### Stage 2: Build 32-on-64 Wine (`wine32on64`) — **Only if Needed**

```bash
mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"

CC=clang CXX=clang++ <same CFLAGS/LDFLAGS> \
<src>/configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
  --without-sane --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests

make -j$(sysctl -n hw.ncpu)
```bash

### Minimal Single-Tree Example (Historical Reference)

```bash
CC=clang CXX=clang++ ./configure --enable-win32on64 --disable-winedbg --without-x --without-vulkan --disable-mscms && make
```bash

### Common Configure Flags Explained

| Flag | Purpose |
|------|---------|
| `--enable-win64` | Build 64-bit Wine (x86_64) |
| `--enable-win32on64` | Build 32-bit-on-64-bit Wine (requires patched Clang) |
| `--with-wine64=PATH` | Path to 64-bit build (required for 32on64) |
| `--with-vulkan` | Enable Vulkan support (for DXVK/MoltenVK) |
| `--disable-tests` | Skip test suite (faster build) |
| `--without-*` | Disable optional dependencies not needed on macOS |
| `MACOSX_DEPLOYMENT_TARGET=10.14` | Minimum macOS version for compatibility |

---

## Output & De-quarantine

### Build Artifacts

- Binaries land in `usr/local/bin/` inside the install/artifact tree:
  - `wine64` — 64-bit Wine loader
  - `wine32on64` — 32-on-64 Wine loader (if built)
  - `wineserver` — Wine server daemon

### De-quarantine (Required for Execution)

```bash

# Remove quarantine attribute recursively

sudo xattr -r -d com.apple.quarantine <folder>
```bash

### Build Time Expectations

| Component | Time |
|-----------|------|
| Bundled LLVM/Clang compile | 2–4 hours (long pole) |
| Wine 64-bit build | 30–60 minutes |
| Wine 32on64 build | 20–40 minutes |
| **Total (with cx-llvm bottle)** | ~1–2 hours |
| **Total (compiling LLVM)** | 4–6+ hours |

---

## For Orientation: Upstream WoW64 / arm64 Alternative

Modern **upstream Wine** replaces `win32on64` with different approaches:

| Platform | Configure Flags |
|----------|-----------------|
| Linux x86_64 (classic WoW64) | `--enable-archs=i386,x86_64` |
| **Apple Silicon Native** | `--enable-archs=arm64ec,aarch64,i386` with llvm-mingw / LLVM 21 |

> ⚠️ **CrossOver community recipes do NOT use `--enable-archs`** — they use `--enable-win32on64`. Don't mix the two mental models. The DIY FOSS build produces **x86_64 Wine under Rosetta 2**, not native arm64 Wine.

---

## Build Scripts in This Repository

The repository provides automated build scripts:

```bash

# One-shot build (deps → fetch → apply patches → configure → build)

./scripts/build-wine.sh all

# Step-by-step (useful for debugging)

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # Apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

### What the Scripts Handle

- Automatic dependency installation via Homebrew
- Source download and git initialization
- Patch application (24 patches across multiple categories)
- 64-bit-only configuration under `arch -x86_64`
- Parallel build with all CPU cores

---

## Deploying into CrossOver

After building, the patched modules must be swapped into a copy of CrossOver.app:

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment (for auditing)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for CrossOver's lib64 (critical for D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```javascript

### Modules Swapped

| Module | Location | Contains |
|--------|----------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

---

## Verified Recipe (2026-09, CrossOver 26.3 / macOS 27.0 / M4)

### Why Simple Signature Stripping Fails

macOS attaches `com.apple.provenance` xattr to files created by Gatekeeper-checked apps. A provenance-tagged bundle with stripped signature gets **every binary SIGKILLed** (exit 137) and
