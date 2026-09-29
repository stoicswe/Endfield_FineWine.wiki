# Swapping Into Crossover

This document provides a comprehensive guide to deploying custom Wine modules into a CrossOver installation, enabling advanced compatibility fixes for games like Arknights: Endfield.

## Overview

The `swap-into-crossover` process involves replacing specific Wine modules in a CrossOver installation with custom-built versions that include compatibility patches. This surgical approach allows for targeted fixes without requiring a complete rebuild of the CrossOver application.

## Why Swap Modules?

CrossOver bundles its own Wine build with proprietary modifications and integrated graphics backends. Rather than compiling an entirely new Wine environment, we can:

1. Build a minimal custom Wine with only the necessary patches
2. Swap specific modules into the existing CrossOver installation
3. Preserve CrossOver's integrated graphics stack (D3DMetal, DXMT, etc.)
4. Maintain compatibility with CrossOver's bottle management system

## The Three Critical Modules

| Module | Location | Purpose |
|--------|----------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

## Prerequisites

Before beginning the swap process, ensure you have:

- A working CrossOver 26.3 installation
- Successfully built the patched Wine modules
- Basic familiarity with macOS Terminal commands

## Method 1: Automated Script (Recommended)

The easiest approach uses the provided automation script:

```bash
./scripts/swap-into-crossover.sh
```bash

This script handles:
- Copying CrossOver to a staging location
- Swapping the three patched modules
- Installing GPTK4/D3DMetal if available
- Re-signing the bundle
- Verifying the installation

### With GPTK4 Support

To integrate Apple's Game Porting Toolkit 4:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Method 2: Manual Process

For auditing or custom deployments, follow these manual steps:

### Step 1: Prepare the CrossOver Copy

```bash

# Create a copy of CrossOver (must be version 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Set up paths

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

### Step 2: Swap the Patched Modules

```bash

# Backup and replace the three core modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Step 3: Fix Library Paths

The `ntdll.so` module requires a specific runtime library path to load CrossOver's compatibility database:

```bash

# Add the required rpath for cxcompatdb.so to find libgnutls

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Step 4: Code Signing and Verification

macOS requires proper code signing for modified applications:

```bash

# Remove quarantine attributes

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-sign the bundle with ad-hoc signature

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the signature

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Understanding the rpath Issue

A critical discovery during development was that the custom-built `ntdll.so` lacked the proper runtime library path. This caused `cxcompatdb.so` to fail loading, which prevented D3DMetal from initializing properly.

### The Problem

CrossOver's `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` located in `lib64/`. When `ntdll.so` loads `cxcompatdb.so`, dyld resolves the rpath through `ntdll.so`'s own `LC_RPATH`.

### The Solution

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This ensures that when `cxcompatdb.so` is loaded, it can find its dependencies in the correct location.

## Common Issues and Solutions

### "CrossOver_Endfield_Patch is damaged and can't be opened"

This error occurs when:
1. The bundle signature is broken
2. The app was launched before proper re-signing
3. Quarantine attributes weren't properly removed

**Solution:**
```bash

# Remove quarantine and re-sign

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

### Error 1114: "Missing or corrupt" unityplayer.dll

This typically happens when:
- Incorrect graphics DLLs are swapped
- The game is launched directly without the launcher's working directory

**Solution:**
1. Restore CrossOver's default graphics DLLs
2. Always launch through the Gryphline launcher

### ACE "driver error 13" Returns

If the anti-cheat still fails:
1. Verify you're using the patched application
2. Check that all three modules were properly swapped
3. Confirm the bottle has proper Windows version spoofing

## Verified Recipe (2026-09)

For CrossOver 26.2/26.3 on macOS 27.0 with M4 chips:

```bash

# 1. Copy CrossOver

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"

# 2. Swap modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp build/wine-build64/dlls/ntdll/ntdll.so "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-sign and verify

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

## Alternative: CXPatcher Integration

For users preferring GUI tools, CXPatcher can handle the graphics backend integration:

1. Apply CXPatcher's GPTK/DXVK upgrades to CrossOver
2. Then run the module swap script to add anti-cheat patches
3. This combines both approaches for maximum compatibility

## Troubleshooting Checklist

Before seeking help, verify:

- [ ] CrossOver version is 26.3 (matching the build)
- [ ] All three modules were swapped correctly
- [ ] The rpath was added to `ntdll.so`
- [ ] The bundle was properly re-signed
- [ ] No quarantine attributes remain
- [ ] You're launching the patched application, not the original CrossOver

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Building CrossOver Wine](04-building-crossover-wine.md) - Source compilation details
- [Technical Architecture](technical.md) - Deep dive into the implementation
- [Troubleshooting Guide](troubleshooting.md) - Common issues and solutions

## Security Considerations

When swapping modules:

1. **Never modify the original CrossOver.app** - always work on a copy
2. **Maintain proper code signatures** - macOS will reject unsigned binaries
3. **Verify all downloads** - ensure build dependencies are legitimate
4. **Keep backups** - preserve original files for comparison

## Performance Notes

The swapped modules maintain CrossOver's optimized performance characteristics while adding the necessary compatibility fixes. The surgical approach ensures minimal overhead compared to a full Wine rebuild.
