# Building CrossOver's Wine from Source on Apple Silicon

**Endfield_FineWine — Engineering Reference**

*Generated: 2026-09-23*

---

## Overview

This document provides comprehensive instructions for building CrossOver's Wine from source on Apple Silicon Macs. The resulting patched Wine enables **Arknights: Endfield** to run on macOS by implementing Rosetta 2 signal fixes, anti-cheat patches, and module swapping techniques.

**Status (2026-09-23):** ✅ Verified working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB.

> **⚠️ Important:** The DIY FOSS build produces **x86_64 (Intel) Wine binaries** that run under **Rosetta 2** — it is **not** a native arm64 Wine. This is intentional and required for the anti-cheat patches to compile.

---

## Prerequisites

### Hardware Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |

### Software Dependencies

| Dependency | Installation |
|---|---|
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **bison** | `brew install bison` (version ≥ 3.0; system bison 2.3 is too old) |
| **flex** | `brew install flex` |
| **mingw-w64** | `brew install mingw-w64` |
| **meson** | `brew install meson` |
| **pkg-config** | `brew install pkg-config` (usually pre-installed) |
| **git** | `brew install git` (usually pre-installed) |
| **make** | `brew install make` (usually pre-installed) |
| **clang** | `brew install llvm` **or** `brew install gcenx/wine/cx-llvm` (see below) |
| **freetype** | `brew install freetype` |
| **gnutls** | `brew install gnutls` |
| **molten-vk** | `brew install molten-vk` |
| **sdl2** | `brew install sdl2` |

> **⚠️ Critical:** Verify `which bison` returns a Homebrew path (e.g., `/usr/local/bin/bison`), **not** `/usr/bin/bison`. The system bison is version 2.3 and will cause configure to fail.

### CrossOver Source

- Download CrossOver 26.3 source from: <https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz>
- **⚠️ Note:** The tarball HTTP endpoint may return 403 to automated fetches; use a browser to download, then `mv` the file to your working directory.

---

## Build Environment Setup

### 1. Path and Environment Configuration

Add the following to your shell profile (e.g., `~/.zprofile` or `~/.bash_profile`):

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix llvm)/bin/clang"     # or cx-llvm if available
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 2. Verify bison Version

```bash
bison --version

# Must report version ≥ 3.0

# If system bison (2.3) is on PATH first, prepend Homebrew path:

export PATH="/usr/local/bin:$PATH"
```bash

### 3. Optional: Install cx-llvm (recommended if available)

```bash
brew tap gcenx/wine
brew install gcenx/wine/cx-llvm
```bash

> **⚠️ Issue #51 (May 2025):** `cx-llvm` may be unavailable from the tap. If installation fails, you'll need to compile bundled clang/LLVM from the CrossOver source tarball (see "Fallback: Compile Bundled clang/LLVM" below).

---

## Build Order: Two-Stage Wine Construction

### Stage 1: Build 64-bit Wine (`wine64`)

```bash

# Create build directory and navigate

mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"

# Configure 64-bit Wine (stock clang + mingw-w64)

CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration \
        -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
/path/to/crossover-sources/configure \
    --enable-win64 \
    --with-vulkan \
    --disable-tests \
    --without-alsa --without-capi --without-dbus \
    --without-inotify --without-oss --without-pulse \
    --without-udev --without-v4l2 --without-gsm \
    --without-quicktime --without-x

# Build (time varies by core count)

make -j$(sysctl -n hw.ncpu)
```bash

**Expected output:** Binaries land in `usr/local/bin/` inside the `install/` artifact tree.

### Stage 2: Build 32-on-64 Wine (`wine32on64`)

> **⚠️ `win32on64` requires CodeWeavers' patched clang/LLVM.** Stock Homebrew `llvm` will not correctly build `--enable-win32on64`.

```bash
mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"

CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration \
        -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
/path/to/crossover-sources/configure \
    --enable-win32on64 \
    --with-wine64="$BUILDROOT/wine64" \
    --without-cms --without-openal --without-gstreamer \
    --without-gphoto --without-krb5 --without-sane \
    --without-vulkan --disable-vulkan_1 --disable-winedbg \
    --disable-winevulkan --disable-tests

make -j$(sysctl -n hw.ncpu)
```bash

### Fallback: Compile Bundled clang/LLVM (if cx-llvm unavailable)

If `brew install gcenx/wine/cx-llvm` fails:

1. Extract the CrossOver source tarball
2. Locate `clang/` and `clang/clang` directories
3. Prepend their `bin/` to PATH:
   ```bash
   export PATH="/path/to/crossover-sources/clang/bin:/path/to/crossover-sources/clang/clang/bin:$PATH"
```bash
4. Re-run the configure/make steps above.

> **⚠️ Both build recipes (sarimarton gist and GabLeRoux cloud builder) are aging** and may need adaptation for CrossOver 25+/26+. The roadmap milestone 4 specifically addresses this.

---

## Post-Build: Strip Quarantine

Strip macOS quarantine from built binaries:

```bash
sudo xattr -r -d com.apple.quarantine "$INSTALLROOT"
```bash

---

## Deploying into CrossOver

### 1. Copy CrossOver.app

```bash

# Must use CrossOver 26.3 (matching the build's Wine 11.0 ABI)

cp -a /Applications/CrossOver.app "$BUILDROOT/CrossOver_patched.app"
```bash

### 2. Swap Patched Modules

Copy the 3 critical patched modules into the CrossOver bundle:

```bash
CXR="$BUILDROOT/CrossOver_patched.app/Contents/SharedSupport/CrossOver"

# Swap ntdll.so (Rosetta 2 signal fixes + QPC timing)

cp "$BUILDROOT/wine64/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Swap kernel32.dll (int3 dispatcher spoof)

cp "$BUILDROOT/wine64/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"

# Swap ntoskrnl.exe (17 em-backports)

cp "$BUILDROOT/wine64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 3. Re-sign and Seal the Bundle

```bash

# Change bundle identifier to isolate from stock CrossOver

# (Edit Contents/Info.plist: CFBundleIdentifier -> com.codeweavers.CrossOvEF)

# Re-seal the outer bundle ad-hoc (keeps nested CodeWeavers signatures)

xattr -drs com.apple.quarantine "$BUILDROOT/CrossOver_patched.app"
xattr -rd com.apple.FinderInfo "$BUILDROOT/CrossOver_patched.app"
codesign --force --sign - --preserve-metadata=entitlements \
    "$BUILDROOT/CrossOver_patched.app"

# Verify before first launch

codesign --verify --deep --strict "$BUILDROOT/CrossOver_patched.app" && echo "patched app verifies"
```bash

> **⚠️ Critical:** If the copy carries a `com.apple.provenance` xattr (from Gatekeeper-checked download), stripping only the outer seal may fail. In this case, also remove provenance:
> ```bash
> xattr -d com.apple.provenance "$BUILDROOT/CrossOver_patched.app"
> ```

### 4. Create Launchers

```bash

# Create double-clickable launcher app next to patched CrossOver

./scripts/make-launcher-app.sh
```bash

> **⚠️ Why an alias at all?** The Gryphline launcher's Chromium renderer crashes when started from CrossOver's GUI *Start* button, but stays up when started via the direct `wine --cx-app` path. The generated `Arknights Endfield.app` uses this direct path.

---

## Creating the Game Bottle

### 1. Build and Deploy First

Ensure the patched CrossOver is built and deployed as described above before creating the bottle.

### 2. Create Bottle via Script

```bash
./scripts/create-bottle.sh
```bash

**Script options:**

| Option | Effect |
|---|---|
| `UPDATE=1` | Re-applies settings to existing bottle |
| `MSYNC=0` | Disables Mach semaphore sync (helps if launcher crashes with leftover processes) |
| `BACKEND=d3dmetal` | Sets D3DMetal as graphics backend |
| `DXMT` | Sets DXMT as graphics backend (`CX_GRAPHICS_BACKEND=dxmt`) |

### 3. Manual Bottle Configuration (if needed)

After script creation, verify bottle settings:

```bash

# Check cxbottle.conf

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"

# Expected key settings:

# CX_GRAPHICS_BACKEND = dxmt (or d3dmetal)

# CX_ACTIVE_GRAPHICS_BACKEND = same

# WINEMSYNC = 0 (or 1, depending on preference)

# DXMT_ENABLE_NVEXT = 1 (for DLSS on DXMT; use TAAU/FSR3 on stock DXMT 0.80)

```sql

### 4. Install Gryphline Launcher

Use CrossOver's GUI:

1. Open CrossOver_Endfield_Patch.app
2. Navigate to **Arknights Endfield** bottle
3. Select **Install Application into Bottle**
4. Download Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
5. Follow the installer — the launcher will download the game

> **Alternative:** Use the command line:
> ```bash
> /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
> ```

---

## Running the Game

### Option 1: Double-Click Launcher App

Double-click **`Arknights Endfield.app`** (created next to `CrossOver_Endfield_Patch.app` by the installer).

> This opens the Gryphline launcher via the direct `wine --cx-app` path, avoiding the Chromium renderer crash.

### Option 2: Direct Game Launch

```bash

# Using the launch script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **⚠️ Important:** Always use `-force-d3d11` flag. Endfield defaults to Vulkan/DX12, which fail under CrossOver 26.3 (white/blank screen).
