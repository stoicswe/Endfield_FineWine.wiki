# Swapping Into CrossOver

This document provides a comprehensive guide on how to deploy custom Wine patches into a CrossOver installation, enabling Arknights: Endfield to run on macOS through patched Wine modules.

## Overview

The `swap-into-crossover.sh` script is responsible for taking the custom-built Wine modules and integrating them into a copy of CrossOver. This surgical approach allows us to maintain compatibility with CrossOver's existing infrastructure while applying the necessary patches for Endfield's anti-cheat and rendering requirements.

## The Swap Process

### What Gets Swapped

Only three core Wine modules are replaced in the CrossOver bundle:

| Module | Location | Purpose |
|--------|----------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Why Only Three Modules?

Instead of compiling and replacing the entire monolithic CrossOver application (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a minimal 64-bit-only Wine and swap only three core modules. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

## The Swap Script

The `scripts/swap-into-crossover.sh` script automates the entire deployment process:

```bash

# !/bin/bash

# Simplified view of the swap process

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

# kept) and verify it BEFORE the first launch

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Manual Deployment

If you prefer to do it by hand (e.g., to understand or audit it):

### Step 1: Copy CrossOver

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
```bash

### Step 2: Swap the Modules

```bash
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Step 3: Fix RPATH and Sign

```bash

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Step 4: Re-seal the Bundle

```bash

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are

# kept) and verify it BEFORE the first launch

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Why Re-seal Instead of Stripping the Seal?

Re-sealing is necessary because:

1. A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed
2. Don't just delete the seal - macOS will refuse to modify the app if it's been launched
3. The `codesign --force --sign - --preserve-metadata=entitlements` command creates a valid ad-hoc signature while preserving the original entitlements

## Verified Recipe (2026-09, CrossOver 26.2.0 / macOS 27.0 / M4)

The following steps have been verified to work:

```bash

# On a fresh copy that has never been launched (the script stages it in $TMPDIR, then mv's it into place)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app   # else: "resource fork, Finder information, or similar detritus not allowed"
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```python

## Important Notes

### Code Signing Requirements

- **Nested binaries keep CodeWeavers' Developer ID signatures**
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own - stock CrossOver's PE files have none
- The bundle seal covers them
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature ("Software Signing") when copied with `ditto --noextattr`

### Common Issues

#### "CrossOver.app is version X, expected 26.3"

The swap needs a matching Wine ABI. Install CrossOver 26.3.

#### "CrossOver_Endfield_Patch is damaged and can't be opened" (over and over) / binaries killed with exit 137

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app.

#### Start programs from the CrossOver window

Don't start programs from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/` (also what Spotlight/Launchpad find). Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged.

#### GRYPHLINK isn't listed in the bottle

The launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line). Re-register them, then reopen the bottle's page:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

## Including GPTK4

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first. It is never bundled or redistributed, only read from the copy you supply.

### Scripted Approach (Recommended)

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Manual Approach

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"   # editing the app broke its seal
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## See Also

- [Installation & setup](installation.md) - Full requirements, building the patched Wine, creating the bottle, installing the game, and launching
- [Graphics & performance](graphics-performance.md) - Graphics backends and the optional GPTK4 upgrade
- [Troubleshooting](troubleshooting.md) - Common failures and fixes
- [Technical architecture](technical.md) - Deep dive into the compatibility architecture
- [scripts/README.md](../scripts/README.md) - Every script, including the failure-capture helper
