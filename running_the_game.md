# Running the Game

## Overview

This section covers how to launch Arknights: Endfield after installation is complete. The game can be started through multiple methods, each with different trade-offs between convenience and control.

## Quick Start

```bash

# Method 1: Using the easy launcher script (recommended)

./scripts/launch-endfield.sh

# Method 2: Direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Launch Methods

### 1. Using the Launcher Script (Recommended)

The `scripts/launch-endfield.sh` script provides a convenient way to start the game with proper cleanup and configuration:

```bash

# Basic usage

./scripts/launch-endfield.sh

# With debug logging (Wine errors only)

./scripts/launch-endfield.sh --debug light

# With full debug logging (CrossOver log - heavy)

./scripts/launch-endfield.sh --debug 1

# With custom graphics arguments

./scripts/launch-endfield.sh --gfxargs "-force-d3d11 -force-vulkan"
```bash

**What this script does:**
- Cleans up any existing `wineserver` processes
- Applies graphics arguments (`-force-d3d11` for DX11, `-force-vulkan` for Vulkan)
- Handles debug logging configuration
- Ensures proper environment setup

### 2. Direct Wine Command

For advanced users who want full control over launch parameters:

```bash

# Set CrossOver path

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch with DX11 (recommended for stability)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# Launch with Vulkan

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-vulkan

# With additional debugging

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  --debugmsg err+all --wait-children
```bash

### 3. Using the Gryphline Launcher

The Gryphline launcher is primarily needed for installation and updates, but can also launch the game:

```bash

# Launch the launcher itself (for installation/updates)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Note: If the launcher window closes immediately, use the direct wine path instead

# The launcher\'s QtWebEngine renderer crashes on the GUI path (see docs/15 for workaround)

```bash

## Graphics Backend Selection

### DX11 Path (Recommended)

DX11 provides the most stable experience and is the most thoroughly tested:

```bash

# Using the script

./scripts/launch-endfield.sh --gfxargs "-force-d3d11"

# Direct command

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Why DX11?**
- Most mature rendering path
- Better compatibility with CrossOver 26.3
- Lower memory usage than D3DMetal
- Works with GPTK4 optional upgrade

### Vulkan Path

Vulkan offers better performance but requires more setup:

```bash

# Using the script

./scripts/launch-endfield.sh --gfxargs "-force-vulkan"

# Direct command

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-vulkan
```bash

**Vulkan considerations:**
- Requires patched MoltenVK (included in the patcher)
- May have shader compilation stutter on first launch
- Uses about half the GPU memory of DX11
- No DLSS support (uses TAAU or AMD FSR3)

## Debug Logging

### Basic Debug Logging

```bash

# Lightweight - Wine errors only (recommended for gameplay)

./scripts/launch-endfield.sh --debug light

# Full debug - CrossOver log (heavy, for troubleshooting)

./scripts/launch-endfield.sh --debug 1
```bash

### Direct Wine Debug

```bash

# Error messages only

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  --debugmsg err+all

# All channels (heavy)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  --debugmsg all
```python

**Important:** Use `--debugmsg` not `WINEDEBUG` - CrossOver's wrapper overwrites `WINEDEBUG`.

## Troubleshooting Common Issues

### Issue: Game crashes immediately on launch

**Symptoms:** Black screen, immediate crash, or error dialogs

**Solutions:**

```bash

# Try DX11 path (most stable)

./scripts/launch-endfield.sh --gfxargs "-force-d3d11"

# If that fails, try Vulkan

./scripts/launch-endfield.sh --gfxargs "-force-vulkan"

# Check for debug output

./scripts/launch-endfield.sh --debug 1
```bash

### Issue: Launcher crashes immediately

**Symptoms:** Gryphline launcher window opens and closes immediately

**Solutions:**

```bash

# Use direct wine path instead of GUI

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Or use the workaround script

./scripts/launch-endfield.sh --gfxargs "-force-d3d11"
```html

**Root cause:** The launcher's Chromium/QtWebEngine renderer crashes on the GUI path due to Rosetta/ACE timing interactions. This is unrelated to the anti-cheat fixes.

### Issue: White screen or graphics errors

**Symptoms:** White screen, graphics corruption, or rendering issues

**Solutions:**

```bash

# Force DX11 (most reliable)

./scripts/launch-endfield.sh --gfxargs "-force-d3d11"

# Check for specific errors in debug log

./scripts/launch-endfield.sh --debug 1 | grep -i "error\|failed\|cannot"
```yaml

**Common causes:**
- Game update reset to DX12 (DX12 doesn't work under CrossOver 26.3)
- Missing or corrupted graphics DLLs
- Backend configuration issues

### Issue: Memory pressure freezes

**Symptoms:** Game freezes while sound continues, macOS reports high swap usage

**Solutions:**

```bash

# Close background applications before launching

./scripts/launch-endfield.sh

# For 16GB Macs, consider lower settings

# (see docs/14-performance-on-16gb-macs.md for optimized settings)

```bash

## Performance Optimization

### For Better FPS

```bash

# Use DXMT backend with GPTK4 for best performance

# (requires GPTK4 installation - see docs/graphics-performance.md)

# Or use DX11 with TAAU upscaling

./scripts/launch-endfield.sh --gfxargs "-force-d3d11"
```bash

### For 16GB Macs

```bash

# Use the performance-optimized settings from docs/14

# Lower texture quality, resolution, and effects

./scripts/launch-endfield.sh --gfxargs "-force-d3d11"
```bash

## Advanced Launch Options

### Custom Environment Variables

```bash

# Set graphics backend

export CX_GRAPHICS_BACKEND=dxmt

# Enable MSync

export WINEMSYNC=1

# Launch with custom args

./scripts/launch-endfield.sh --gfxargs "-force-d3d11" --env "CX_GRAPHICS_BACKEND=dxmt"
```bash

### Bottle Configuration

Ensure your bottle is configured correctly:

```bash

# Check bottle settings

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Update bottle settings if needed

MSYNC=1 BACKEND=dxmt ./scripts/create-bottle.sh
```bash

## Script Reference

### launch-endfield.sh

This script handles the common tasks of launching the game:

```bash

# !/bin/bash

# launch-endfield.sh - Easy game launcher with cleanup and debugging

set -euo pipefail

# Default options

DEBUG=""
GFXARGS=""
ENV_VARS=""

# Parse arguments

while [[ $# -gt 0 ]]; do
    case $1 in
        --debug)
            DEBUG="$2"
            shift 2
            ;;
        --gfxargs)
            GFXARGS="$2"
            shift 2
            ;;
        --env)
            ENV_VARS="$ENV_VARS $2"
            shift 2
            ;;
        *)
            echo "Unknown option: $1"
            exit 1
            ;;
    esac
done

# Find CrossOver path

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Cleanup wineserver

if command -v pkill >/dev/null 2>&1; then
    pkill -f "wineserver" || true
fi

# Set environment variables

for var in $ENV_VARS; do
    export "$var"
done

# Build command

CMD="$CXR/bin/wine --bottle \"Arknights Endfield\" --wait-children"

# Add graphics args

if [[ -n "$GFXARGS" ]]; then
    CMD="$CMD $GFXARGS"
fi

# Add game path

CMD="$CMD --cx-app \"C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe\""

# Add debug logging

if [[ -n "$DEBUG" ]]; then
    case $DEBUG in
        light)
            CMD="$CMD --debugmsg err+all"
            ;;
        1)
            CMD="$CMD --debugmsg all"
            ;;
    esac
fi

# Execute

eval $CMD
```bash

## Related Documentation

- **[Installation Guide](installation.md)** - Complete setup instructions
- **[Graphics Performance](graphics-performance.md)** - Backend selection and optimization
- **[Troubleshooting](troubleshooting.md)** - Common issues and fixes
- **[16GB Mac Performance](14-performance-on-16gb-macs.md)** - Memory-constrained optimization
- **[Technical Architecture](technical.md)** - Under-the-hood details

## Best Practices

1. **Always use the patched CrossOver app** (`CrossOver_Endfield_Patch.app`), never the stock one
2. **Create the bottle with the patched app** - CrossOver stamps launchers with the creating app's bundle identifier
3. **Use DX11 for stability** - It's the most tested and reliable path
4. **Close background apps** before launching for better performance
5. **Use debug logging sparingly** - Full debug logs are heavy and should only be used for troubleshooting
6. **Backup before changes** - Always backup important files before making changes

## Common Pitfalls

1. **Using the stock CrossOver app** - Always use `CrossOver_Endfield_Patch.app`
2. **Not creating the bottle with the patched app** - This causes launchers to open the stock CrossOver
3. **Trying DX12** - DX12 doesn't work under CrossOver 26.3
4. **Overwriting graphics DLLs** - This breaks `unityplayer.dll` initialization
5. **Ignoring memory pressure** - Background apps consume unified memory that the game needs

This documentation should provide everything needed to successfully run Arknights: Endfield on Apple Silicon Mac with the patched CrossOver Wine build.
