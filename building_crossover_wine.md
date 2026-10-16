# Building CrossOver Wine

## Overview

This document provides comprehensive documentation for building a custom-patched version of CrossOver Wine specifically for running **Arknights: Endfield** on Apple Silicon Macs. The build process involves compiling Wine from source with specialized patches that enable the game's anti-cheat system (ACE) to function properly under macOS.

## Why Build Custom Wine?

Standard CrossOver Wine cannot run Arknights: Endfield due to three critical blockers:

1. **VMProtect/TenProtect protector** (`EndfieldBase.dll`) - triggers Rosetta 2 faults
2. **ACE anti-cheat kernel dependencies** - missing `ntoskrnl.exe` exports
3. **Dispatcher spoofing** - ACE's environment detection mechanisms

The custom build addresses these through:
- Two novel Rosetta 2 signal handling fixes
- Port of Linux dw-proton anti-cheat patches
- Surgical module replacement into CrossOver

## Prerequisites

### Hardware Requirements

- **Apple Silicon Mac** (M1/M2/M3/M4 series)
- **Intel Macs are not supported**
- Adequate cooling (MacBook Air is OFF-LIMITS)

### Software Requirements

| Component | Version | Notes |
|-----------|---------|-------|
| macOS | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| CrossOver | **26.3** | Licensed version from codeweavers.com |
| Xcode Command Line Tools | Latest | `xcode-select --install` |
| Homebrew | Latest | `/opt/homebrew` on Apple Silicon |
| Rosetta 2 | Required | `softwareupdate --install-rosetta --agree-to-license` |

### Disk Space & Time

- **Build tree**: ~5 GB
- **Build time**: 20-60 minutes on M4 Pro, 1.5-2.5 hours on 3-vCPU CI runner

## Build Process

### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Step 2: Install Dependencies

```bash

# Install Homebrew dependencies

brew install bison mingw-w64 meson pkg-config flex

# Install Xcode Command Line Tools if not already done

xcode-select --install
```bash

### Step 3: Build the Patched Wine

The build process is automated through the `build-wine.sh` script:

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step-by-step for debugging

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build
./scripts/build-wine.sh build      # Compile (make -j)
```bash

### Build Configuration Details

The build is configured as **64-bit-only** under `arch -x86_64` (Rosetta host):

```bash

# Key configure flags (from build-wine.sh)

./configure \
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
```text

**Note**: No `cx-llvm` or `win32on64` is needed because Endfield is 64-bit only.

## The Patch Set

The build applies 24 patches organized into three stages:

### Stage 1: macOS-Specific Fixes (`patches/stage1-macos/`)

- **Rosetta 2 NOP fix**: Skips multi-byte `0F 1F` NOPs that cause illegal instruction faults
- **Privileged instruction fix**: Delivers correct `EXCEPTION_PRIV_INSTRUCTION` for `mov cr3`

### Stage 2: dw-proton ACE Patches (`patches/stage2-dwproton/`)

- **17 ntoskrnl.exe backports**: Kernel function implementations ACE requires
- **KiUser*Dispatcher int3 spoof**: Defeats ACE's environment detection
- **NtDelayExecution QPC timing**: High-resolution timing for ACE checks

### Stage 3: Build Fixes

- Minor adjustments for CrossOver's Wine tree compatibility

See [patches/README.md](../patches/README.md) for detailed patch descriptions.

## Deployment

After building, deploy the patched modules into a copy of CrossOver:

```bash

# Automated deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment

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

# Fix rpath for cxcompatdb.so dependency

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

## Verification

Verify the build succeeded:

```bash

# Check the patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Verify Wine version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check for patched modules

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

## Troubleshooting

### Common Build Issues

#### "bison version too old"

```bash

# Ensure Homebrew bison is first on PATH

export PATH="$(brew --prefix bison)/bin:$PATH"
which bison  # Should show /opt/homebrew/bin/bison
bison --version  # Should be >= 3.0
```bash

#### "No such file or directory: cx-llvm"

The `gcenx/wine/cx-llvm` Homebrew bottle is no longer available. The build script now uses the standard toolchain since Endfield is 64-bit only.

#### Build fails with "unrecognized configure option"

CrossOver 26.3 may have different configure flags than older versions. Check the build script for the correct flags.

### Deployment Issues

#### "CrossOver_Endfield_Patch.app is damaged"

This indicates the bundle signature is broken. Re-run the swap script or manually re-seal:

```bash
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### "dyld: Library not loaded: @rpath/libgnutls.30.dylib"

The rpath wasn't set correctly on `ntdll.so`. Fix it:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

## Related Documentation

- [Installation & Setup](installation.md) - Complete deployment guide
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Deep dive into the patches
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory optimization tips

## Next Steps

After building and deploying:

1. Create the game bottle: `./scripts/create-bottle.sh`
2. Install the Gryphline launcher through CrossOver's GUI
3. Launch the game using the provided alias or `scripts/launch-endfield.sh`

## References

- [dw-proton patches](https://dawn.wine/dawn-winery/wine-dwproton) - Linux ACE compatibility work
- [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) - Prior art for Rosetta/VMProtect issues
- [CodeWeavers CrossOver source](https://www.codeweavers.com/crossover/source) - Official Wine fork
