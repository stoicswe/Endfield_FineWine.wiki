# Swapping Into Crossover

## Overview

This document provides comprehensive documentation for the `swap-into-crossover.sh` script and the process of deploying a custom-patched Wine build into a CrossOver application bundle. This is a critical step in the Endfield_FineWine project that enables Arknights: Endfield to run on Apple Silicon macOS.

## What This Document Covers

- Understanding the swap process and its purpose
- Prerequisites and requirements
- Step-by-step deployment instructions
- Code signing and bundle integrity
- Troubleshooting common issues
- Advanced configuration options

## Background: Why We Need to Swap

CrossOver (CodeWeavers' commercial Wine distribution) provides a robust platform for running Windows applications on macOS. However, for Arknights: Endfield to function properly, we need to inject custom Wine modules that:

1. Fix Rosetta 2 signal handling bugs
2. Implement missing NT kernel functions for ACE anti-cheat compatibility
3. Enable proper timing mechanisms

Rather than building a complete replacement for CrossOver, we surgically swap only the necessary modules into an existing CrossOver installation.

## Prerequisites

### System Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) |

### Build Artifacts

Before running the swap script, ensure you have:

- A successfully built patched Wine (from `scripts/build-wine.sh all`)
- The build output in `build/wine-build64/`

## The Swap Process

### Basic Usage

```bash
./scripts/swap-into-crossover.sh
```bash

This script performs the following operations:

1. Copies `/Applications/CrossOver.app` to a staging location
2. Swaps in the patched Wine modules
3. Optionally installs GPTK4/D3DMetal if `GPTK_DIR` is set
4. Re-signs the bundle with an ad-hoc signature
5. Verifies the signature integrity
6. Moves the patched app to `/Applications/CrossOver_Endfield_Patch.app`
7. Creates a double-clickable launcher alias

### Manual Deployment (Advanced)

If you prefer to understand or audit the process, here's the manual approach:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are

# kept) and verify it BEFORE the first launch — a bundle with a broken seal gets flagged as

# "damaged" and every binary in it is killed. Don't just delete the seal.

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Module Swap Details

### What Gets Swapped

| Module | Location | Purpose |
|--------|----------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Why These Specific Modules

The swap is intentionally minimal:

- **ntdll.so**: Contains the core Rosetta 2 fixes for handling multi-byte NOPs and privileged instructions
- **kernel32.dll**: Provides the anti-cheat dispatcher spoof
- **ntoskrnl.exe**: Implements missing NT kernel functions required by ACE

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

## Code Signing and Bundle Integrity

### The Challenge

CrossOver's bundle is signed with CodeWeavers' Developer ID. When we modify binaries inside the bundle, we must re-sign them. However, simply stripping the signature can cause issues with macOS's library validation.

### The Solution

Our approach:

1. **Ad-hoc re-sign the outer bundle** with `codesign --force --sign - --preserve-metadata=entitlements`
2. **Keep nested binaries signed** with CodeWeavers' original signatures
3. **Verify integrity** before first launch

### Verification Steps

```bash

# Check the patched app's signature

codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app

# Verify the bundle

spctl -a -vv /Applications/CrossOver_Endfield_Patch.app

# Deep verification

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

## GPTK4 Integration (Optional)

If you have Apple's Game Porting Toolkit 4 installed, you can integrate it during the swap:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or manually:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Advanced Options

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `GPTK_DIR` | Path to GPTK4 redist directory for D3DMetal integration |
| `SKIP_GPTK` | Set to `1` to skip GPTK4 installation |
| `MOD_CHAIN` | Set to `1` to enable mod chain support |
| `MOD_BOTTLE` | Specify the bottle name for mod chain |

### Command Line Flags

```bash

# Skip GPTK4 installation

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Enable mod chain support

MOD_CHAIN=1 MOD_BOTTLE="Arknights Endfield" ./scripts/swap-into-crossover.sh

# Rebuild with GPTK4

GPTK_DIR="/path/to/gptk/redist/lib/external" ./scripts/swap-into-crossover.sh
```text

## Troubleshooting

### Common Issues

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause**: The bundle's signature is broken or the quarantine attribute wasn't properly removed.

**Solution**:
```bash

# Remove quarantine and re-sign

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

#### "Operation not permitted" when modifying the app

**Cause**: macOS's App Management protection prevents modifications to launched apps.

**Solution**: Use the scripted path which builds a fresh copy, or move the app to Trash before modifying.

#### "error while loading shared libraries" or similar

**Cause**: The rpath for `cxcompatdb.so` is incorrect, preventing D3DMetal from loading.

**Solution**: Ensure the rpath is correctly set:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

### Verification Checklist

Before launching the patched app:

- [ ] `codesign --verify --deep --strict` passes
- [ ] No `com.apple.quarantine` xattr remains
- [ ] The three patched modules are in place
- [ ] Original modules are backed up with `.cxorig` extension

## Related Documentation

- [Installation & Setup](installation.md) - Complete setup guide
- [Technical Architecture](technical.md) - Deep dive into the patches
- [Graphics Performance](graphics-performance.md) - Backend selection and GPTK4
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Building Wine](04-building-crossover-wine.md) - Build process details

## Best Practices

1. **Always backup your original CrossOver.app** before running the swap script
2. **Verify the signature** before first launch to avoid macOS marking the bundle as damaged
3. **Use the scripted approach** unless you have specific debugging needs
4. **Keep the original CrossOver.app** for comparison and recovery
5. **Test with a simple application first** before launching Endfield

## The Swap Script in Detail

The `swap-into-crossover.sh` script (located in `scripts/`) automates the entire process. Here's what it does:

```bash

# !/bin/bash

# Key operations in swap-into-crossover.sh

# 1. Set up paths

DEST_APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$DEST_APP/Contents/SharedSupport/CrossOver"

# 2. Copy CrossOver if needed

if [ ! -d "$DEST_APP" ]; then
    ditto --noextattr --noqtn /Applications/CrossOver.app "$DEST_APP"
fi

# 3. Swap modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp build/wine-build64/dlls/ntdll/ntdll.so "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 4. Fix rpath and sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5. Re-sign outer bundle

xattr -drs com.apple.quarantine "$DEST_APP"
xattr -rd com.apple.FinderInfo "$DEST_APP"
codesign --force --sign - --preserve-metadata=entitlements "$DEST_APP"

# 6. Verify

codesign --verify --deep --strict "$DEST_APP"
```bash

## Conclusion

The swap process is a delicate operation that requires careful attention to code signing and bundle integrity. By following the documented procedures and understanding the underlying mechanisms, you can successfully deploy a patched CrossOver that enables Arknights: Endfield to run on Apple Silicon macOS.

Remember to always verify the signature before first launch, and keep your original CrossOver.app for recovery if needed.
