# Endfield_FineWine Installation Documentation

> **⚠️ Important:** Endfield_FineWine is **not** a typical software project installed via pip/conda. It is a **custom-patched CrossOver Wine compatibility layer** for running Windows games on Apple Silicon macOS. The following documentation covers building and deploying the patched Wine runtime.

## 📋 Project Overview

Endfield_FineWine enables running **Arknights: Endfield** and other Windows games on Apple Silicon Macs through a custom-patched CrossOver Wine. This is **not** installed via package managers - it requires building a custom Wine runtime from source and deploying it into CrossOver.

## 🔧 System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series: M1, M2, M3, M4) |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** specifically (licensed install from CodeWeavers) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for build tree |
| **Time** | Build takes ~20–60 minutes |
| **Game** | Licensed Arknights: Endfield |

## 📦 Installation Methods

### Method 1: Build from Source (Recommended)

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Install dependencies

./scripts/build-wine.sh deps

# 3. Build the patched Wine

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # make -j
```yaml

### Method 2: Using the FineWine Patcher App (GUI)

1. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Open the app and follow the **Automated Setup** flow
3. The app will:
  - Create a patched CrossOver copy (`/Applications/CrossOver_Endfield_Patch.app`)
  - Optionally install GPTK4/D3DMetal 4
  - Create the game bottle
  - Start the Gryphline installer

### Method 3: Scripted Deployment

```bash

# 1. Build patched Wine (see Method 1)

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle and install game

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit

# 4. Install game via CrossOver GUI or command line

# Use: /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe

```bash

## 🛠️ Dependency Installation

### Homebrew Packages

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Verify

which bison        # Must NOT be /usr/bin/bison
which clang        # Should be from cx-llvm
```bash

### System Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Rosetta 2 (required for x86_64 Wine under macOS)

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver is 26.3

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

## 🚀 Build and Deploy Workflow

### Step 1: Build the Patched Wine

```bash
cd Endfield_FineWine

# Full build (deps → fetch → patches → configure → build)

./scripts/build-wine.sh all

# Or individual steps:

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit Wine under Rosetta
./scripts/build-wine.sh build      # Compile with make -j
```bash

### Step 2: Deploy into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Manual (if preferred)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Swap 3 patched modules

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Patch ntdll rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign and verify

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Step 3: Create Bottle and Install Game

```bash

# Create the bottle (name, backend, MSync, upscaler editable)

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit

# Or with GUI settings

UPDATE=1 ./scripts/create-bottle.sh  # Re-apply settings to existing bottle

# Install the Gryphline launcher

# Option A: CrossOver GUI → Arknights Endfield → Install Application

# Option B: Command line

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash

### Step 4: Run the Game

```bash

# From the patched CrossOver app

open /Applications/CrossOver_Endfield_Patch.app

# Or via command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \\
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## 🔍 Verification Steps

### Verify Patched Wine Build

```bash

# Check wine version

wine --version

# Verify patched modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Should show ntdll.so, kernel32.dll, ntoskrnl.exe

# Check rpath is set

otool -L /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Should show @loader_path/../../../lib64

```bash

### Verify Game Launch

```bash

# Launch from the patched app

open /Applications/CrossOver_Endfield_Patch.app

# Or test via command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe 2>&1 | head -50
```bash

### Check Graphics Backend

```bash

# Verify D3DMetal is active

CX_LOG="$HOME/cxlog.txt" "$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +process \\
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" 2>&1 | grep "set_graphics_backend"

# Should show: "set_graphics_backend using d3dmetal as the graphics backend"

```bash

## 🛠️ Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is damaged"** | Re-seal the bundle: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **"ntdll.so library not loaded"** | Ensure rpath is set: `install_name_tool -add_rpath "@loader_path/../../../lib64" .../ntdll.so` |
| **ACE "driver error 13"** | Verify you're using CrossOver 26.3 and the patched modules are deployed |
| **White screen / black screen** | Ensure `-force-d3d11` is set in launcher options; DX12 defaults cause issues |
| **Game crashes on launch** | Check CX_LOG for error messages; verify all 3 modules are swapped |
| **Launcher crashes (QtWebEngine)** | Use direct `wine` path: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Memory pressure on 16 GB Macs** | Quit background apps; lower graphics settings; see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |

### Debug Logging

```bash

# Full log capture

CX_LOG="$HOME/endfield-debug/cxlog.txt" "$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+process,+module,+loaddll,+seh" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > wine.log 2>&1

# Lightweight log

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > wine.log 2>&1
```bash

## 📄 Related Documentation

- [installation.md](installation.md) - Full requirements and building instructions
- [graphics-performance.md](graphics-performance.md) - Backend selection and GPTK4 upgrade
- [troubleshooting.md](troubleshooting.md) - Common failures and fixes
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) - Memory-constrained Macs
- [notproton.md](notproton.md) - Running via Steam/NotProton
- [13-working-solution.md](13-working-solution.md) - The complete working solution
- [04-building-crossover-wine.md](04-building-crossover-wine.md) - Building Wine from source
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) - Module swap and code-signing
- [patches/README.md](patches/README.md) - Every patch and its origin

## 💡 Quick Start Summary

```bash

# 1. Build

git clone <url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy

./scripts/swap-into-crossover.sh

# 3. Create bottle

./scripts/create-bottle.sh

# 4. Install game

# Use CrossOver GUI or command line to install Gryphline launcher

# 5. Run

open /Applications/CrossOver_Endfield_Patch.app

# Or: wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

```html

> **⚠️ Note:** This project requires an licensed CrossOver 26.3 install and Apple Silicon Mac. The build process takes 20-60 minutes and produces a custom CrossOver app at `/Applications/CrossOver_Endfield_Patch.app` that can run Arknights: Endfield and other supported Windows games.
