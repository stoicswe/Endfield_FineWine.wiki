# Swapping Into CrossOver - Engineering Reference

## Overview

The "swapping into crossover" page documents the technical process of replacing Wine modules within CrossOver Wine to enable Arknights: Endfield to run on Apple Silicon macOS. This is a critical compatibility layer that allows the game to bypass anti-cheat protections and render correctly through Apple's graphics stack.

## Key Concepts

### What Is Module Swapping?

Module swapping involves replacing specific Wine components (`.dll`, `.so`, executable files) within a CrossOver installation with custom-built versions that include necessary patches for Endfield compatibility. This is different from modifying the entire Wine build—it's a surgical replacement of only the essential modules.

### Why Swapping Is Necessary

- **Anti-Cheat Compatibility**: Endfield requires specific kernel and user-mode patches to bypass ACE (Anti-Cheat Expert) protections
- **Graphics Translation**: Custom Wine modules needed for proper D3DMetal/DXMT integration with Apple's Metal framework
- **Rosetta 2 Compatibility**: Fixes for Rosetta 2-specific bugs that prevent the game from launching

## Technical Architecture

### Core Components Swapped

The following Wine modules are replaced in the CrossOver installation:

| Module | Location in CrossOver | Purpose |
|--------|---------------------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP exception handling |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoofing for ACE |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel backports for ACE compatibility |

### Additional Dependencies

- **`cxcompatdb.so`**: Graphics backend selector (requires proper rpath configuration)
- **`D3DMetal.framework`**: Apple's graphics translation layer (optional GPTK4 upgrade)
- **`MoltenVK`**: Vulkan-to-Metal translation layer (patched version)

## Step-by-Step Implementation

### Prerequisites

```bash

# System requirements

- macOS 15 (Sequoia) or newer
- Apple Silicon Mac (M-series)
- Rosetta 2 installed: softwareupdate --install-rosetta --agree-to-license
- CrossOver 26.3 (licensed)
- Xcode Command Line Tools
- Homebrew for dependencies

# Build dependencies

brew install bison mingw-w64 meson pkg-config git make flex
```bash

### Step 1: Clone and Build Custom Wine

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (this takes 20-60 minutes)

./scripts/build-wine.sh all
```bash

**Build Process Breakdown:**
1. **Dependencies**: Install build tools and libraries
2. **Fetch**: Download CrossOver 26.3 Wine source (~142 MB)
3. **Apply**: Apply all 24 patches to the Wine source
4. **Configure**: Set up 64-bit-only build under Rosetta
5. **Build**: Compile with `make -j$(sysctl -n hw.ncpu)`

### Step 2: Deploy Into CrossOver

```bash

# Create a backup of the original CrossOver

APP="/Applications/CrossOver.app"
APP_PATCH="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn "$APP" "$APP_PATCH"

# Swap the three essential modules

CXR="$APP_PATCH/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup original modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign and verify the patched app

xattr -drs com.apple.quarantine "$APP_PATCH"
xattr -rd com.apple.FinderInfo "$APP_PATCH"
codesign --force --sign - --preserve-metadata=entitlements "$APP_PATCH"
codesign --verify --deep --strict "$APP_PATCH" && echo "patched app verifies"
```bash

### Step 3: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle with optimal settings

./scripts/create-bottle.sh

# Bottle configuration:

# - Windows 11 64-bit

# - D3DMetal backend with DLSS and MSync enabled

# - GPTK4 optional for enhanced performance

```bash

### Step 4: Install the Game

```bash

# Install the Gryphline launcher into the bottle

# Method 1: Using CrossOver GUI

# 1. Open CrossOver_Endfield_Patch.app

# 2. Select "Arknights Endfield" bottle

# 3. Choose "Install Application into Bottle"

# 4. Run the GRYPHLINK launcher and install the game

# Method 2: Command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "~/Downloads/GRYPHLINK_*.exe"
```bash

### Step 5: Launch the Game

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Advanced Configuration

### Graphics Backend Selection

```bash

# Set bottle backend to DXMT (recommended for performance)

# In CrossOver GUI: Advanced Settings → Graphics → DXMT

# Or via command line:

export CX_GRAPHICS_BACKEND=dxmt
```bash

### Optional GPTK4 Integration

```bash

# Mount Apple's GPTK4 DMG and apply it to the patched CrossOver

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external"
./scripts/swap-into-crossover.sh
```bash

### Debug Logging

```bash

# Light debug logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging (complete CrossOver log)

DEBUG=1 ./scripts/launch-endfield.sh

# Wine-specific debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+seh,+module,+process"
```bash

## Troubleshooting Common Issues

### Issue: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. The Wine ABI must match exactly.

### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
1. Click Cancel (not Move to Trash)
2. Re-run `./scripts/swap-into-crossover.sh`
3. The script will re-seal the bundle with a new signature

### Issue: ACE "driver error 13"

**Solution:** Verify all three patched modules are present and you're launching from the patched app, not the stock CrossOver.

### Issue: Launcher crashes immediately

**Solution:** Use the direct wine path instead of the GUI Start button:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Best Practices

### 1. Always Use the Patched App

```bash

# NEVER use the stock CrossOver.app for creating bottles or launchers

# Always use the patched version:

open /Applications/CrossOver_Endfield_Patch.app
```bash

### 2. Maintain Backups

```bash

# Keep backups of original modules

# The swap script creates .cxorig backups automatically

# Verify backups exist before re-running

ls -la "$CXR/lib/wine/"*cxorig
```bash

### 3. Verify Signatures

```bash

# Always verify the patched app before first launch

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### 4. Use Scripts for Consistency

```bash

# Prefer the provided scripts over manual steps

# They handle signing, verification, and best practices automatically

./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
./scripts/launch-endfield.sh
```sql

## Related Documentation

- **[Installation Guide](installation.md)**: Complete setup instructions
- **[Graphics Performance](graphics-performance.md)**: Backend selection and optimization
- **[Technical Architecture](technical.md)**: Deep dive into the compatibility layer
- **[Troubleshooting](troubleshooting.md)**: Common issues and solutions
- **[Module Injection](mod-injection/README.md)**: Advanced modding integration

## License and Credits

- **Original tooling, scripts, documentation**: GNU GPL-3.0-or-later
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights
- **Not affiliated with**: Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

## Support

For issues with the swapping process, refer to the troubleshooting guide or open an issue in the repository with the full debug logs from your launch attempt.
