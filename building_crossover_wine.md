# Building CrossOver Wine from Source

## Overview

This document provides comprehensive instructions for building CrossOver's Wine from source on Apple Silicon. This custom build is necessary to apply the anti-cheat patches that allow **Arknights: Endfield** to run on macOS.

The build produces an **x86_64 Wine** binary that runs under Rosetta 2 — it is **not** a native arm64 Wine. This architecture choice is deliberate: the dw-proton int3 dispatcher spoof patch is guarded by `#ifdef __x86_64__` and only compiles into an x86_64 build.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## Table of Contents

1. [Why Build from Source](#why-build-from-source)
2. [Prerequisites](#prerequisites)
3. [Toolchain Requirements](#toolchain-requirements)
4. [Source Acquisition](#source-acquisition)
5. [Build Process](#build-process)
6. [Configuration Options](#configuration-options)
7. [Building Step by Step](#building-step-by-step)
8. [Common Issues & Troubleshooting](#common-issues--troubleshooting)
9. [Post-Build Steps](#post-build-steps)
10. [Related Documentation](#related-documentation)

---

## Why Build from Source

CrossOver's stock Wine lacks the patches needed to bypass ACE (Anti-Cheat Expert). The custom build applies:

| Patch Set | Purpose |
|---|---|
| `stage1-macos/` | Two novel Rosetta 2 signal-handling fixes (NOP skip, privileged instruction classification) |
| `stage2-dwproton/` | dw-proton anti-cheat ports (17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, QPC timing) |
| `ace-core/` | ACE-CORE driver compatibility patches for late-2026 game updates |

Only **three core modules** are swapped into CrossOver after the build:

| Module | Contains |
|---|---|
| `ntdll.so` | Rosetta 2 signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | 17 backported NT kernel functions |

---

## Prerequisites

### Hardware & OS

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner |

### Software

| Dependency | Command |
|---|---|
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |

### Homebrew Dependencies

```bash

# Toolchain

brew install bison flex pkg-config meson mingw-w64

# Runtime libs

brew install freetype gnutls molten-vk sdl2

# Also pulled by the build workflow

brew install gphoto2 gst-plugins-base krb5 sane-backends
```yaml

> ⚠️ **The #1 documented failure: `bison`.** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or configure dies with "Your bison version is too old" — often *after* a multi-hour build. Verify with `which bison` (must NOT be `/usr/bin/bison`).

---

## Toolchain Requirements

### The `cx-llvm` Situation

Building `win32on64` requires CodeWeavers' patched clang/LLVM. However:

1. **`cx-llvm` (the prebuilt patched CrossOver clang bottle) is GONE.** `brew tap gcenx/wine` now provides only casks, no `cx-llvm` formula. (Confirms GabLeRoux issue #51.)

2. **The CrossOver 26.3.0 source tarball does NOT bundle `clang`/`llvm`.** It's ~142 MB at `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz` and its `sources/` contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — **no `clang`, no `llvm`**.

### ✅ The Recommended Path: 64-bit-Only Build

**You almost certainly don't need `win32on64` at all.** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, `EndfieldBase.dll` and all game DLLs at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code.

A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), no custom compiler. This sidesteps the `cx-llvm` blocker entirely.

### Toolchain Gaps to Fix

```bash

# System bison is 2.3 — need ≥3.0

brew install bison && which bison  # must NOT be /usr/bin/bison

# Missing packages

brew install mingw-w64 meson

# Verify

which bison clang make flex pkg-config
```bash

---

## Source Acquisition

### Download

```bash

# Page: https://www.codeweavers.com/crossover/source

# ⚠️ 403s to automated fetchers; use a browser.

# Tarball pattern:

# https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz

```bash

### Extract & Initialize

```bash
tar xzf crossover-sources-26.3.0.tar.gz
cd crossover-sources-26.3.0/sources/wine

# Initialize git (needed for patch application)

git init
git add -A
git commit -m "base: CrossOver 26.3 Wine source"
```bash

---

## Build Process

### The One-Shot Script

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

### Step by Step

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source (~142 MB), git-init it

./scripts/build-wine.sh fetch

# 3. Apply all patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure (64-bit-only, under `arch -x86_64` Rosetta host)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```bash

### Environment Setup

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix bison)/bin/clang"  # or system clang
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Configure Command

```bash
mkdir -p "$BUILDROOT/wine-build64" && cd "$BUILDROOT/wine-build64"

# 64-bit-only build under Rosetta

arch -x86_64 ../sources/wine/configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa \
  --without-capi \
  --without-dbus \
  --without-inotify \
  --without-oss \
  --without-pulse \
  --without-udev \
  --without-usb \
  --without-v4l2 \
  --without-gsm \
  --without-quicktime \
  --without-x
```bash

### Build

```bash

# Use all available cores

make -j$(sysctl -n hw.ncpu)
```bash

---

## Configuration Options

### Key Configure Flags

| Flag | Purpose |
|---|---|
| `--enable-win64` | Build 64-bit Wine only (no `win32on64`) |
| `--with-vulkan` | Enable Vulkan support |
| `--disable-tests` | Skip test suite (faster build) |
| `--without-x` | Disable X11 support (not needed on macOS) |
| `--without-alsa` | Disable ALSA audio |
| `--without-pulse` | Disable PulseAudio |
| `--without-dbus` | Disable D-Bus |
| `--without-capi` | Disable CAPTCHA support |

### What Gets Built

The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.

Output modules of interest:

| Module | Path |
|---|---|
| `ntdll.so` | `dlls/ntdll/ntdll.so` |
| `kernel32.dll` | `dlls/kernel32/x86_64-windows/kernel32.dll` |
| `ntoskrnl.exe` | `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` |

---

## Common Issues & Troubleshooting

### Build Failures

| Error | Solution |
|---|---|
| **"Your bison version is too old"** | `brew install bison` and ensure it's first on PATH. Verify: `which bison` must NOT return `/usr/bin/bison` |
| **Missing `mingw-w64`** | `brew install mingw-w64` |
| **Missing `meson`** | `brew install meson` |
| **Missing `pkg-config`** | `brew install pkg-config` |
| **`distversion.h` not found** | Create it by hand in `wine/include/distversion.h` |
| **Configure fails silently** | Check that you're running under `arch -x86_64` (Rosetta) |

### Post-Build: The `LC_RPATH` Fix

After building, the `ntdll.so` needs CrossOver's `lib64` rpath so that `cxcompatdb.so` can load its dependencies:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  build/wine-build64/dlls/ntdll/ntdll.so
```bash

This is **critical** — without it, `cxcompatdb.so` silently fails to load, D3DMetal is never applied, and the game falls back to wined3d with error `80004005`.

### Build Verification

```bash

# Check the built Wine version

file build/wine-build64/dlls/ntdll/ntdll.so

# Should be: Mach-O 64-bit x86_64 executable

# Verify it's x86_64 (not arm64)

arch -x86_64 build/wine-build64/dlls/wine/wine64 --version
```text

---

## Post-Build Steps

### Swap into CrossOver

After building, deploy the patched modules into a copy of CrossOver:

```bash

# Automated swap (recommended)

./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies it, then moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
5. Creates a double-clickable `Arknights Endfield.app` launcher

### Manual Swap (for auditing)

```bash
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

# Add rpath and re-sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Create the Bottle

```bash
./scripts/create-bottle.sh

# Creates "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

```bash

---

## Related Documentation

| Document | Topic |
|---|---|
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | This document — build process details |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Swapping modules into CrossOver, code-signing, SIP |
| [installation.md](installation.md) | Full installation guide (build → deploy → bottle → launch) |
| [13-working-solution.md](13-working-solution.md) | The complete working solution and patch set |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | The dw-proton ACE patch inventory |
| [14-ace-core-regression.md](14-ace-core-regression.md) | ACE-CORE driver regression analysis |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [graphics-performance.md](graphics-performance.md) | Graphics backends and GPTK4 |
| [technical.md](technical.md) | Full architectural deep dive |

---

## Quick Reference

```bash

# Full build pipeline (one command)

./scripts/build-wine.sh all

# Swap into CrossOver

./scripts/swap-into-crossover.sh

# Create the game bottle

./scripts/create-bottle.sh

# Launch the game

./scripts/launch-endfield.sh
```html

> **For the latest release patcher** (no build required), see the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). Releases ship `Arknights.Endfield.app.zip` — a double-clickable launcher alias you can drop next to the patched app.
