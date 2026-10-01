# Building CrossOver's Wine from Source on Apple Silicon

> **Engineering Reference** — This document details the complete process for building CrossOver's Wine from source on Apple Silicon Macs, specifically tailored for the Endfield_FineWine patch set. This is a **64-bit-only build** that runs under Rosetta 2 translation.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Toolchain & Dependencies](#toolchain--dependencies)
- [Source Acquisition](#source-acquisition)
- [Build Configuration](#build-configuration)
- [Build Process](#build-process)
- [Output & Verification](#output--verification)
- [Common Issues & Troubleshooting](#common-issues--troubleshooting)
- [Architecture Notes](#architecture-notes)
- [Related Documentation](#related-documentation)

---

## Overview

The Endfield_FineWine project requires a custom-patched Wine build based on **CrossOver 26.3** (Wine 11.0). Unlike standard Wine builds, CrossOver uses a **`win32on64`** architecture for 32-bit Windows support, which requires CodeWeavers' patched Clang/LLVM compiler.

**Key characteristics of this build:**
- **Target:** CrossOver 26.3 Wine source (Wine 11.0 base)
- **Architecture:** x86_64 only (64-bit Wine), runs under Rosetta 2 on Apple Silicon
- **Compiler:** Requires CodeWeavers' patched `cx-llvm` (or building bundled LLVM from source)
- **Output:** Minimal Wine build — only core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are swapped into CrossOver
- **Build time:** ~20–60 minutes on M-series Macs (10+ cores); 1.5–2.5 hours on CI runners

> ⚠️ **Important:** This build produces **x86_64 binaries** that run under Rosetta 2 translation. It is **not** a native arm64 Wine build. The `win32on64` compiler is only needed if you require 32-bit Windows support; for Endfield (64-bit only), a 64-bit-only build with the standard toolchain is sufficient and recommended.

---

## Prerequisites

| Requirement | Version / Details |
|-------------|-------------------|
| **Hardware** | Apple Silicon Mac (M1/M2/M3/M4 series) — Intel Macs **not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover) — must match build target |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | Apple Silicon installation (`/opt/homebrew`) — [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB for build tree |
| **Time** | 20–60 min (M4 Pro 10-core); longer on fewer cores |

---

## Toolchain & Dependencies

### Required Homebrew Packages

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config flex git make

# Runtime libraries (for Wine dependencies)

brew install freetype gnutls molten-vk sdl2

# Optional but recommended for full compatibility

brew install gphoto2 gst-plugins-base krb5 sane-backends

# For DXVK support (v21+)

brew install glslang
```bash

### Critical: Bison Version

**The #1 build failure is an outdated bison.** macOS ships with bison 2.3; Wine configure requires **≥ 3.0**.

```bash

# Verify bison is from Homebrew and first on PATH

which bison          # Must be /opt/homebrew/bin/bison (NOT /usr/bin/bison)
bison --version      # Must show 3.x or higher

# If needed, force Homebrew bison first in your shell profile:

export PATH="/opt/homebrew/opt/bison/bin:$PATH"
```bash

### The `cx-llvm` Compiler (for `win32on64`)

CrossOver's `win32on64` thunking **requires CodeWeavers' patched Clang/LLVM**. Stock LLVM **cannot** build `--enable-win32on64`.

```bash

# Preferred: prebuilt bottle (fast)

brew install gcenx/wine/cx-llvm

# If unavailable (GabLeRoux issue #51), you must compile bundled LLVM from the CrossOver source tarball

# This adds ~1–2 hours to the build. See [Building Bundled LLVM](#building-bundled-llvm-from-source-tarball).

```html

> ⚠️ **GabLeRoux Issue #51 (May 2025):** The `cx-llvm` bottle may be unavailable from `gcenx/wine` tap. If `brew install gcenx/wine/cx-llvm` fails, you must compile the bundled `clang/llvm` + `clang/clang` from the CrossOver source tarball.

---

## Source Acquisition

### Download CrossOver 26.3 Source Tarball

```bash

# Official source page (requires browser — 403 for automated fetch)

# https://www.codeweavers.com/crossover/source

# Direct tarball URL (version-specific)

VERSION="26.3.0"
wget "https://media.codeweavers.com/pub/crossover/source/crossover-sources-${VERSION}.tar.gz"

# Or use curl:

curl -LO "https://media.codeweavers.com/pub/crossover/source/crossover-sources-${VERSION}.tar.gz"
```bash

### Extract & Initialize Git Repository

```bash
tar -xzf "crossover-sources-${VERSION}.tar.gz"
cd "crossover-sources-${VERSION}"

# The Wine source is in sources/wine/

cd sources/wine

# Initialize git repo for patch application

git init
git add -A
git commit -m "CrossOver ${VERSION} Wine 11.0 baseline"
```bash

> **Note:** The tarball is ~142 MB and contains: `android`, `cabextract`, `freetype`, `glib`, `gnutls`, `makedep`, `moltenvk`, `po4a`, `vkd3d`, `wine` — **no `clang`/`llvm`** in CrossOver 26.3+.

---

## Build Configuration

### Environment Setup

```bash

# Build directories

export BUILDROOT="$PWD/../../build"
export INSTALLROOT="$PWD/../../install"
mkdir -p "$BUILDROOT/wine64" "$INSTALLROOT"

# Compiler (use cx-llvm if available, else system clang)

export CC="$(brew --prefix cx-llvm 2>/dev/null)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"

# Deployment target (avoids "segment DLL" linker errors)

export MACOSX_DEPLOYMENT_TARGET=10.14

# Build flags

export CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format"
export CXXFLAGS="$CFLAGS"
export LDFLAGS="-Wl,-headerpad_max_install_names"
export CROSSCFLAGS="-g -O2"
```javascript

### Configure 64-bit Wine (Run under Rosetta 2)

**The entire configure + build must run under `arch -x86_64`** to produce x86_64 binaries.

```bash
cd "$BUILDROOT/wine64"

arch -x86_64 bash -c "
  CC=clang CXX=clang++ CROSSCFLAGS='-g -O2' \
  CFLAGS='-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format' \
  LDFLAGS='-Wl,-headerpad_max_install_names' \
  ../../sources/wine/configure \
    --enable-win64 \
    --with-vulkan \
    --disable-tests \
    --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
    --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
    --without-quicktime --without-x \
    --prefix=/usr/local
"
```bash

### Configure 32-on-64 (Optional — Only if 32-bit Support Needed)

Endfield is **64-bit only**, so this step is **not required** for this project. Included for completeness.

```bash
cd "$BUILDROOT/wine32on64"

arch -x86_64 bash -c "
  CC=clang CXX=clang++ \
  CFLAGS='-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format' \
  LDFLAGS='-Wl,-headerpad_max_install_names' \
  ../../sources/wine/configure \
    --enable-win32on64 \
    --with-wine64=\"$BUILDROOT/wine64\" \
    --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
    --without-sane --without-vulkan --disable-vulkan_1 --disable-winedbg \
    --disable-winevulkan --disable-tests \
    --prefix=/usr/local
"
```text

---

## Build Process

### Automated Build (Recommended)

The repository provides a build script that handles all steps:

```bash

# From the Endfield_FineWine repo root

./scripts/build-wine.sh all
```bash

This runs: `deps` → `fetch` → `apply` → `configure` → `build`

### Step-by-Step Manual Build

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch & prepare CrossOver Wine source

./scripts/build-wine.sh fetch

# 3. Apply all patches (24 patches verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure (64-bit only, under Rosetta)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```bash

### Manual Make Commands

```bash

# Build 64-bit Wine

cd "$BUILDROOT/wine64"
make -j$(sysctl -n hw.ncpu)

# Build 32-on-64 (if configured)

cd "$BUILDROOT/wine32on64"
make -j$(sysctl -n hw.ncpu)
```bash

---

## Output & Verification

### Build Artifacts

After successful build, key binaries are in:

```bash
build/wine-build64/
├── dlls/ntdll/ntdll.so                              # Unix-side ntdll (Rosetta fixes + QPC timing)
├── dlls/kernel32/x86_64-windows/kernel32.dll       # PE kernel32 (int3 dispatcher spoof)
└── dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe   # PE ntoskrnl (17 kernel backports)
```bash

### Verify Build

```bash

# Check architecture

file build/wine-build64/dlls/ntdll/ntdll.so

# Should show: Mach-O 64-bit dynamically linked shared library x86_64

# Check key exports exist

nm build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe | grep -E "KeAcquireGuardedMutex|PsGetProcessImageFileName"

# Verify ntdll.so has the Rosetta NOP fix

strings build/wine-build64/dlls/ntdll/ntdll.so | grep -i "0f 1f"
```bash

### Strip Quarantine (Required for Execution)

```bash
sudo xattr -r -d com.apple.quarantine build/wine-build64
```bash

---

## Common Issues & Troubleshooting

### 1. "Your bison version is too old"

**Cause:** System bison (2.3) found before Homebrew bison (≥3.0).

**Fix:**
```bash
export PATH="/opt/homebrew/opt/bison/bin:$PATH"
which bison  # Verify it's /opt/homebrew/bin/bison

# Re-run configure

```bash

### 2. `cx-llvm` Formula Not Found

**Cause:** `gcenx/wine/cx-llvm` bottle unavailable (GabLeRoux issue #51).

**Fix:** Build bundled LLVM from source tarball:

```bash

# From crossover-sources-26.3.0/sources/

cd clang/llvm
./configure --prefix=/opt/homebrew/opt/cx-llvm --enable-optimized --disable-assertions --enable-targets=x86
make -j$(sysctl -n hw.ncpu)
make install

cd ../clang
./configure --prefix=/opt/homebrew/opt/cx-llvm --enable-optimized --disable-assertions
make -j$(sysctl -n hw.ncpu)
make install

export CC="/opt/homebrew/opt/cx-llvm/bin/clang"
export CXX="/opt/homebrew/opt/cx-llvm/bin/clang++"
```bash

### 3. Configure Fails: Missing `wine/include/distversion.h`

**Cause:** Generated header not created during configure.

**Fix:** Create manually (exact content varies — check gist comments):

```bash
mkdir -p ../../sources/wine/include
cat > ../../sources/wine/include/distversion.h <<'EOF'

# define WINE_VERSION "11.0"

# define WINE_VERSION_STRING "wine-11.0 (CrossOver 26.3)"

EOF
```bash

### 4. Linker Errors: "segment DLL"

**Cause:** `MACOSX_DEPLOYMENT_TARGET` not set or too high.

**Fix:**
```bash
export MACOSX_DEPLOYMENT_TARGET=10.14

# Re-run configure and build

```bash

### 5. Build Hangs or Runs Extremely Slow

**Cause:** Building bundled LLVM (if `cx-llvm` unavailable) is the long pole.

**Mitigation:** Use `make -j$(sysctl -n hw.ncpu)` and ensure adequate cooling. Expect 1.5–2.5 hours on 3-vCPU CI runners.

---

## Architecture Notes

### Why 64-bit Only?

- **Endfield is 64-bit only** — `Endfield.exe` loads at `0x140000000`, all game DLLs at 64-bit addresses
- **`win32on64` exists only for 32-bit guest code** — not needed here
- **Standard toolchain (Apple/Homebrew clang + mingw-w64) suffices** — sidesteps `cx-llvm` requirement
- **Minimal build** — no bundled fonts, TLS, graphics libs; CrossOver provides these at runtime

### Rosetta 2 Translation

```python
Windows API → Wine (x86_64) → Rosetta 2 (x86_64→arm64) → Apple Silicon CPU
                  │
                  ├─ Graphics: D3DMetal / DXMT / DXVK+MoltenVK → Metal
                  └─ Sync: MSync (kqueue / Mach semaphores)
```python

The `#ifdef __x86_64__` guards in dw-proton patches (e.g., int3 dispatcher spoof) **compile in** because this is an x86_64 build.

### CrossOver vs. Upstream Wine

| Aspect | CrossOver (macOS) | Upstream Wine |
|--------|-------------------|---------------|
| 32-on-64 | `win32on64` + custom Clang | `--enable-archs=i386,x86_64` (WoW64) |
| GUI Driver | `winemac.drv` (Cocoa/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | D3DMetal, DXMT, DXVK+MoltenVK | DXVK
