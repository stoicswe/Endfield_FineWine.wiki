# Endfield_FineWine – Patch and Script Reference

**How It Works** – *Endfield_FineWine*  

This page documents the **patches** and **scripts** that enable **Arknights: Endfield** to run on Apple Silicon macOS under a custom‑patched **CrossOver** Wine build. It is the technical reference for the *How It Works* section of the wiki.

---  

## Table of Contents

1. [Overview](#overview)  
2. [Prerequisites](#prerequisites)  
  - [macOS & Apple Silicon](#macos-apple-silicon)  
  - [CrossOver version](#crossover-version)  
  - [Rosetta 2](#rosetta-2)  
  - [System tools](#system-tools)  
3. [Building the patched Wine](#building-the-patched-wine)  
  - [Clone the repository](#clone-the-repository)  
  - [Install dependencies](#install-dependencies)  
  - [Build the Wine tree](#build-the-wine-tree)  
  - [Apply patches](#apply-patches)  
  - [Verify the build](#verify-the-build)  
4. [Deploying the patched Wine into CrossOver](#deploying-the-patched-wine-into-crossover)  
  - [Copy the CrossOver app](#copy-the-crossover-app)  
  - [Swap the patched modules](#swap-the-patched-modules)  
  - [Add the `lib64` rpath to `ntdll.so`](#add-the-lib64-rpath-to-ntdll-so)  
  - [Re‑sign and quarantine the bundle](#re-sign-and-quarantine-the-bundle)  
5. [Creating the game bottle](#creating-the-game-bottle)  
  - [Run the automated bottle creator](#run-the-automated-bottle-creator)  
  - [Manual bottle configuration (optional)](#manual-bottle-configuration-optional)  
6. [Launching the game](#launching-the-game)  
  - [Gryphline launcher (recommended)](#gryphline-launcher-recommended)  
  - [Direct launch via script](#direct-launch-via-script)  
  - [Debug logging](#debug-logging)  
7. [Debugging and troubleshooting](#debugging-and-troubleshooting)  
  - [Common failure signatures](#common-failure-signatures)  
  - [Log locations and capture methods](#log-locations-and-capture-methods)  
  - [Typical fixes](#typical-fixes)  
8. [Known issues & references](#known-issues--references)  
9. [FAQ](#faq)  
10. [References](#references)  

---  

## Overview

The *patch_and_script_reference* page explains **how** the Endfield_FineWine project:

1. **Builds** a minimal, x86_64‑only Wine binary (the “patched Wine”) that contains the required Rosetta 2 and anti‑cheat fixes.  
2. **Swaps** only three core Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of the **CrossOver** application bundle.  
3. **Adds** the required `@loader_path/../../../lib64` rpath to `ntdll.so` so that CrossOver’s `cxcompatdb.so` can load the D3DMetal backend.  
4. **Re‑signs** the bundle and removes the macOS quarantine flag so the patched app can be launched.  
5. **Creates** a CrossOver bottle (`Arknights Endfield`) with the proper graphics backend (`dxmt` or `d3dmetal`) and optional MSync.  
6. **Launches** the game either through the **Gryphline launcher** (recommended) or via a direct `wine` command.

All steps are scripted; the only manual steps are signing the bundle and removing the quarantine flag.

---  

## Prerequisites

### macOS & Apple Silicon

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| macOS | **15 (Sequoia)** or newer | Tested on macOS 27.0 (M4 Pro) and macOS 26.5 (M3). |
| Apple Silicon | **M1, M2, M3, M4, M5** (any Apple‑silicon chip) | Intel Macs are **not supported**. |
| Rosetta 2 | **Installed** (if you run a non‑native x86_64 CrossOver) | `softwareupdate --install-rosetta --agree-to-license` |

> **⚠️** The patched Wine is built for **x86_64** (Intel) and runs under Rosetta 2 on Apple Silicon. Native arm64 CrossOver is not supported yet.

### CrossOver version

| Requirement | Value |
|-------------|-------|
| CrossOver | **26.3** (or newer) | The Wine ABI must match the patched Wine (Wine 11.0). |
| CrossOver source | **26.3.0** or newer | The source tarball is `crossover-sources-26.3.0.tar.gz`. |

### Rosetta 2

If you are using a **stock CrossOver** (x86_64) on Apple Silicon, Rosetta 2 must be installed:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

> **Note:** The patched Wine is built for x86_64 and **does not** contain native arm64 code. It will always run under Rosetta 2.

### System tools

| Tool | Install command |
|------|-----------------|
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** (Apple Silicon) | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **bison** (≥ 3.0) | `brew install bison` |
| **mingw-w64** | `brew install mingw-w64` |
| **meson** | `brew install meson` |
| **git** | pre‑installed |
| **make** | pre‑installed |
| **flex** | `brew install flex` |
| **pkg-config** | `brew install pkg-config` |
| **bison** (if not present) | `brew install bison` |

> **Tip:** Verify that `bison` is the Homebrew version, not the system one (`which bison`).

---  

## Building the patched Wine

### Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Install dependencies

```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config meson
```bash

> **Note:** `cx-llvm` provides a patched clang/LLVM that can compile the `win32on64` target. If the bottle is unavailable (see issue #51), you must compile the bundled clang/LLVM from the CrossOver source tarball.

### Build the Wine tree

```bash

# Ensure the correct compiler is first on PATH

export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14   # avoids linker errors

# Build the 64‑bit Wine tree (the only one we need for Endfield)

mkdir -p build/wine64 && cd build/wine64
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../sources/wine configure \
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
make -j$(sysctl -n hw.ncpu)
```bash

> **⚠️** The `configure` script expects the **x86_64** architecture. The shebang in `scripts/build-wine.sh` forces `arch -x86_64` so the build runs under Rosetta 2.

### Apply patches

```bash

# Apply all patches in the repository (the patch set is stored in the `patches/` directory)

git apply --patch series/patches/*.patch
```bash

> **Tip:** If you need to inspect a specific patch, use `git apply --check` first.

### Verify the build

```bash

# Verify that the three required modules are present and correctly built

ls -l build/wine64/dlls/ntdll.so build/wine64/dlls/kernel32.dll build/wine64/dlls/ntoskrnl.exe
```bash

You should see files roughly the size of the originals (ntdll ≈ 425 KB, kernel32 ≈ 425 KB, ntoskrnl ≈ 10 MB).  

If any of the modules are missing, re‑run `make clean` and rebuild.

---  

## Deploying the patched Wine into CrossOver

### Copy the CrossOver app

```bash

# Make a copy that will hold the patched Wine

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
```bash

> **Why?** The original CrossOver bundle must stay untouched so you can always fall back to the stock version.

### Swap the patched modules

```bash

# Path to the patched Wine tree

PATCHED_WINE="build/wine64"

# Copy the three patched modules into the CrossOver bundle

cp "$PATCHED_WINE/dlls/ntdll.so" \
   "$PATCHED_WINE/dlls/kernel32.dll" \
   "$PATCHED_WINE/dlls/ntoskrnl.exe" \
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
```bash

> **⚠️** Do **not** replace the entire `lib/wine` or `lib64/wine` directories – only the three files above.

### Add the `lib64` rpath to `ntdll.so`

CrossOver’s `cxcompatdb.so` loads `ntdll.so` via its **`LC_RPATH`** entry. The patched Wine’s `ntdll.so` does **not** contain the required `@loader_path/../../../lib64` rpath, so the backend fails silently.

```bash

# Add the rpath (adjust the path if your CrossOver bundle lives elsewhere)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/ntdll.so
```python

### Re‑sign and quarantine the bundle

```bash

# Remove any existing quarantine flag (important after copying)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app

# Re‑sign the bundle (ad‑hoc signature is required on Apple Silicon)

codesign --force --deep --sign - \
  --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app

# Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```html

> **⚠️** If you see “operation not permitted”, make sure the bundle has never been launched before (the first launch creates the quarantine flag). Delete the app and repeat the copy step.

---  

## Creating the game bottle

### Run the automated bottle creator

```bash

# The script will:

# 1. Create a new CrossOver bottle named "Arknights Endfield"

# 2. Configure the graphics backend (default: dxmt)

# 3. Enable MSync (default: on)

# 4. Install the Gryphline launcher into the bottle

./scripts/create-bottle.sh
```bash

The script writes a `cxbottle.conf` file inside the bottle directory (`~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/`). It also creates a `user.reg` file with the default Windows 11 Pro profile.

### Manual bottle configuration (optional)

If you prefer to edit the bottle manually:

```bash

# Open the bottle configuration

open ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

Typical settings you may want to adjust:

| Key | Recommended value for Endfield |
|-----|--------------------------------|
| `CX_GRAPHICS_BACKEND` | `dxmt` (force DirectX 11) or `d3dmetal` (use Apple D3DMetal) |
| `WINEMSYNC` | `0` (disable MSync) – improves stability on some machines |
| `D3DM_ENABLE_METALFX` | `1` (enable MetalFX upscaling) |
| `D3DM_ENABLE_NVEXT` | `1` (enable DLSS via MetalFX) – only works with a patched DXMT build |

After editing, **restart CrossOver** so the new settings take effect.

---  

## Launching the game

### Gryphline launcher (recommended)

1. Open the **Gryphline** launcher from the patched CrossOver bottle’s **Start** button.  
2. In the launcher’s **Graphics** dropdown, select **Launch with DirectX 11** (this passes `-force-d3d11` to the game).  
3. Click **Play**. The game will download the launcher if needed, then launch the game.

> **Why DirectX 11?** The game’s DX12 path is not supported under CrossOver 26/27; DX11 uses the mature D3DMetal/DXMT backend.

### Direct launch via script

If you prefer to start the game without the GUI launcher:

```bash

# Path to the patched CrossOver bundle

CXBIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin"

# Launch the game with DirectX 11 and enable debug logging (optional)

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
"$CXBIN/wine" --bottle "Ar
