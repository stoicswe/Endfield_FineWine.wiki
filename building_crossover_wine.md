# Building CrossOver Wine for Arknights: Endfield

## Overview

This documentation provides a comprehensive guide for building a custom-patched CrossOver Wine distribution specifically for running Arknights: Endfield on Apple Silicon macOS. This project solves the compatibility challenges that prevent the game from launching on macOS through CrossOver.

## Why Custom Build is Necessary

Arknights: Endfield faces multiple compatibility barriers on macOS:

1. **ACE Anti-Cheat**: Requires kernel driver emulation and specific NT kernel exports
2. **VMProtect/TenProtect**: Uses multi-byte NOP instructions that trigger Rosetta 2 exceptions
3. **Graphics Translation**: Requires specific D3DMetal/DXMT configurations
4. **Rosetta 2 Bugs**: Specific privileged instruction handling issues

The standard CrossOver Wine cannot handle these requirements, necessitating a custom build with targeted patches.

## Prerequisites

### Hardware Requirements

- Apple Silicon Mac (M-series)
- Minimum 16 GB RAM (24 GB+ recommended for optimal performance)
- Actively cooled Mac (MacBook Pro, Mac Studio, or Mac mini)

### Software Requirements

- macOS 15 (Sequoia) or newer
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- CrossOver 26.3 (licensed from codeweavers.com)
- Xcode Command Line Tools (`xcode-select --install`)
- Homebrew (`brew.sh`)

### Build Dependencies

```bash

# Core build tools

brew install bison git make pkg-config flex mingw-w64 meson

# CrossOver-specific dependencies

brew install freetype gnutls molten-vk sdl2

# Optional: For GPTK4 integration

# (Download Apple's Game Porting Toolkit separately)

```bash

## Building the Patched Wine

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2: Build Dependencies

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step-by-step for troubleshooting

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```yaml

### Step 3: Understanding the Build Process

The build script orchestrates several critical steps:

1. **Dependencies**: Installs Homebrew packages and system dependencies
2. **Fetch**: Downloads CrossOver 26.3 Wine source (~142 MB)
3. **Apply**: Applies all 24 patches to the Wine source
4. **Configure**: Sets up a 64-bit-only Wine build under Rosetta 2
5. **Build**: Compiles Wine with custom patches

### Step 4: Verify the Build

```bash

# Check if the build completed successfully

ls -la build/wine-build64/bin/
./build/wine-build64/bin/wine --version
```text

## The Custom Patches

### Stage 1: macOS-Specific Rosetta 2 Fixes

These patches address Rosetta 2 bugs that prevent VMProtect/TenProtect from working:

1. **NOP Exception Handling** (`dlls/ntdll/unix/signal_x86_64.c`)
  - Fixes Rosetta 2's incorrect handling of multi-byte `0F 1F` NOP instructions
  - Prevents infinite SEH recursive fault loops

2. **Privileged Instruction Classification** (`dlls/ntdll/unix/signal_x86_64.c`)
  - Correctly identifies privileged instructions like `mov rbx, cr3`
  - Ensures ACE's anti-VM checks pass

### Stage 2: dw-proton ACE Patches

These patches port Linux ACE compatibility fixes to macOS:

1. **Kernel32 Dispatcher Spoof** (`dlls/kernel32/module.c`)
  - Spoofs `KiUserApcDispatcher` and `KiUserCallbackDispatcher` with int3 stubs
  - Defeats ACE's TenProtect dispatcher hooks

2. **NtDelayExecution QPC Timing** (`dlls/ntdll/unix/sync.c`)
  - Replaces relative waits with high-resolution QueryPerformanceCounter
  - Prevents ACE timing check failures

3. **ntoskrnl.exe Em-backports** (`dlls/ntoskrnl.exe/*`)
  - Implements 17 missing NT kernel functions
  - Includes `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, and more

## Deploying into CrossOver

### Step 1: Create Patched CrossOver Copy

```bash

# This creates a copy of CrossOver with the patched Wine modules

./scripts/swap-into-crossover.sh
```bash

### Step 2: Manual Deployment (Alternative)

```bash

# Copy CrossOver to staging area

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Swap the three patched modules

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign and verify

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

### Step 3: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh

# The bottle is configured with:

# - Windows 11 64-bit

# - D3DMetal backend with DLSS

# - MSync enabled

# - GPTK4 optional upgrade path

```bash

## Running the Game

### Direct Launch (Recommended)

```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Through the Launcher

1. Open the patched CrossOver app
2. Navigate to the "Arknights Endfield" bottle
3. Click "Start" to launch the Gryphline launcher
4. Install the game if not already installed
5. Launch the game through the launcher

## Graphics Backend Options

### DXMT (Recommended)

```bash

# Set DXMT as the backend

MSYNC=1 BACKEND=dxmt ./scripts/create-bottle.sh

# Launch with DirectX 11

./scripts/launch-endfield.sh
```bash

### D3DMetal

```bash

# Set D3DMetal as the backend

MSYNC=1 BACKEND=d3dmetal ./scripts/create-bottle.sh

# Launch with DirectX 11

./scripts/launch-endfield.sh
```bash

### Vulkan

```bash

# Set DXVK as the backend (uses MoltenVK)

MSYNC=1 BACKEND=dxvk ./scripts/create-bottle.sh

# Launch with Vulkan

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```html

## GPTK4 Integration (Optional)

### Download GPTK4

1. Download Apple's Game Porting Toolkit 4 from the Apple Developer website
2. Mount the DMG and locate the `redist/lib/external/` folder

### Apply GPTK4

```bash

# Point the swap script at the GPTK4 DMG

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or manually replace the D3DMetal libraries

GPTK_VOL="/Volumes/<GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

## Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver.app is version X, expected 26.3"

**Solution**: Ensure you're using CrossOver 26.3. The patched Wine modules must match the CrossOver build.

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**: Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle. If you edited files manually:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue: ACE "driver error 13"

**Solution**: Verify you're launching the patched CrossOver app, not the stock one. Check that the patched modules are in place.

#### Issue: White screen after game update

**Solution**: The game may have reset to DirectX 12. Force DirectX 11:
- Use the launcher's "Launch with DirectX 11" option
- Or add `-force-d3d11` to launch arguments

#### Issue: Launcher crashes immediately

**Solution**: Use the direct wine path instead of the GUI launcher:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Debug Logging

```bash

# Lightweight debug logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging (verbose)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+seh,+module" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Performance Optimization

### For 16 GB Macs

- Lower texture quality settings
- Reduce resolution to 1080p or use 70-80% render scale
- Disable volumetric fog and volumetric clouds
- Use TAAU instead of DLSS (DXMT stock build limitation)

### For 24 GB+ Macs

- Use maximum settings with DXMT + `-force-d3d11`
- Enable DLSS with GPTK4 for best performance
- Monitor memory usage and close background applications

## Verification Checklist

After building and deploying:

1. [ ] CrossOver_Endfield_Patch.app verifies with `codesign --verify`
2. [ ] Bottle is created with correct settings
3. [ ] Game launches past ACE initialization
4. [ ] Login screen renders
5. [ ] Graphics backend is correctly applied
6. [ ] Performance is acceptable for your hardware

## Advanced Configuration

### Custom Bottle Settings

```bash

# Update an existing bottle with custom settings

MSYNC=1 BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Enable Metal Performance HUD

METAL_HUD=1 ./scripts/create-bottle.sh
```bash

### Environment Variables

```bash

# Set graphics backend

export CX_GRAPHICS_BACKEND=dxmt

# Enable MSync

export WINEMSYNC=1

# Force DirectX 11

export GFXARGS="-force-d3d11"
```text

## Support and Further Reading

- **Documentation**: See `docs/` for detailed technical information
- **Troubleshooting**: Check `docs/troubleshooting.md` for common issues
- **Performance**: Review `docs/performance.md` for optimization tips
- **Architecture**: Deep dive in `docs/technical.md`

This build system provides a comprehensive solution for running Arknights: Endfield on Apple Silicon macOS, addressing the specific compatibility challenges through targeted Wine patches and careful deployment.
