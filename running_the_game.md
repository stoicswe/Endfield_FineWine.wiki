# Running the Game - Endfield_FineWine Getting Started Guide

## Overview

This guide covers how to launch Arknights: Endfield after installation using the patched CrossOver Wine build. The game can be launched either through the Gryphline launcher or directly via the Endfield executable, with different options for graphics backends and performance tuning.

## Quick Start

```bash

# Launch the game directly (recommended after initial installation)

./scripts/launch-endfield.sh

# Or launch via wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Launch Methods

### Method 1: Using the Launcher Script (Recommended)

The `launch-endfield.sh` script handles wineserver cleanup, graphics arguments, and debug logging automatically.

#### Basic Usage

```bash

# Launch the game with default settings

./scripts/launch-endfield.sh

# Launch with debug logging (useful for troubleshooting)

./scripts/launch-endfield.sh --debug

# Launch with specific graphics arguments

./scripts/launch-endfield.sh --gfxargs="-force-d3d11 -width 1920 -height 1080"
```bash

#### Script Features

- Automatically manages wineserver processes
- Handles graphics backend arguments
- Supports debug logging options
- Provides consistent launch behavior across sessions

### Method 2: Direct Wine Command

For advanced users who need more control over launch parameters:

```bash

# Set environment variables and launch

export CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
export WINEDEBUG="err+all"

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 \
  --debugmsg "err+all,+seh,+module"
```bash

### Method 3: Using the Gryphline Launcher

The Gryphline launcher is required for initial game installation and updates, but can also be used to launch the game:

```bash

# Launch the launcher itself (for updates/installs)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Launch the game through the launcher

# (Open CrossOver GUI → Arknights Endfield bottle → Start button)

```python

> **⚠️ Important:** The Gryphline launcher\'s Chromium/QtWebEngine renderer crashes on the GUI path. Use the direct wine path for launcher operations.

## Graphics Backend Options

### DirectX 11 (Recommended)

```bash

# Force DirectX 11 renderer (required for mods and optimal performance)

./scripts/launch-endfield.sh --gfxargs="-force-d3d11"

# Or via wine command

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

**Why DX11?** Endfield defaults to Vulkan/DX12, but DX12 fails under CrossOver 26.3 (`vkd3d` can\'t compile DXIL shaders → white screen). DX11 uses the mature D3DMetal/DXMT path.

### Vulkan Renderer

```bash

# Launch with Vulkan renderer

./scripts/launch-endfield.sh --gfxargs="-force-vulkan"

# Or via wine command

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-vulkan
```bash

**Notes:**
- Vulkan works through the patched MoltenVK bundled by the Patcher
- Requires MoltenVK 1.4.2+ (the patched app includes this)
- May have performance differences compared to DX11

## Graphics Backend Configuration

### CrossOver Bottle Settings

Configure the graphics backend in the CrossOver bottle settings:

1. Open `CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Go to **Advanced Settings → Graphics**
4. Choose your preferred backend:
  - **D3DMetal** (DirectX 11/12 → Metal, with DLSS upscaling)
  - **DXMT** (DirectX 11 → Metal, recommended for mods)
  - **DXVK** (DirectX 10/11 → Vulkan → MoltenVK)

### Environment Variables

```bash

# Set graphics backend via environment variable

export CX_GRAPHICS_BACKEND=dxmt
./scripts/launch-endfield.sh

# Enable DLSS for DXMT (requires NGX fix)

export DXMT_ENABLE_NVEXT=1
./scripts/launch-endfield.sh

# Enable MSync for better performance

export WINEMSYNC=1
./scripts/launch-endfield.sh
```bash

## Performance Optimization

### Recommended Settings for Apple Silicon

```bash

# Optimal DX11 setup with DXMT backend

export CX_GRAPHICS_BACKEND=dxmt
export DXMT_ENABLE_NVEXT=1  # For DLSS if available
export WINEMSYNC=1         # For better performance
./scripts/launch-endfield.sh --gfxargs="-force-d3d11"
```bash

### Frame Rate Limiting

```bash

# Cap frame rate to reduce CPU usage

./scripts/launch-endfield.sh --gfxargs="-force-d3d11 -fps 60"

# Or set in-game graphics settings

# In-game: Graphics → Frame Rate → 60

```bash

### Memory Management

```bash

# Close background applications before launching

# (browsers, Discord, Creative Cloud, AI assistants, etc.)

# Launch with minimal memory pressure

./scripts/launch-endfield.sh --gfxargs="-force-d3d11 -width 1600 -height 900"
```bash

## Debug Logging

### Basic Debug Logging

```bash

# Light debug logging (Wine errors only)

./scripts/launch-endfield.sh --debug

# Full debug logging (CrossOver log - heavy)

./scripts/launch-endfield.sh --debug=1
```bash

### Wine-Specific Debug Channels

```bash

# Capture specific Wine debug channels

export WINEDEBUG="err+all,+seh,+module,+loaddll"
./scripts/launch-endfield.sh

# Or via wine command

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 \
  --debugmsg "err+all,+seh,+module,+loaddll"
```bash

### Debug Log Location

Debug logs are saved to:
```text
~/endfield-debug/YYYYMMDD-HHMMSS/cxlog.txt
```bash

## Troubleshooting Common Issues

### Issue 1: White Screen / Black Screen

**Cause:** Game defaults to DirectX 12 (unsupported) or Vulkan swapchain recreation bug.

**Solution:**
```bash

# Force DirectX 11 renderer

./scripts/launch-endfield.sh --gfxargs="-force-d3d11"

# Or use Vulkan with patched MoltenVK

./scripts/launch-endfield.sh --gfxargs="-force-vulkan"
```bash

### Issue 2: Launcher Window Closes Immediately

**Cause:** Gryphline launcher\'s Chromium/QtWebEngine renderer crashes under Wine.

**Solution:** Use direct wine path for launcher operations:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue 3: Graphics Backend Not Working

**Cause:** Missing rpath in ntdll.so or incorrect backend configuration.

**Solution:**
```bash

# Verify backend configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Recreate bottle with correct settings

./scripts/create-bottle.sh UPDATE=1
```bash

### Issue 4: ACE Anti-Cheat Errors

**Cause:** Anti-cheat not properly patched.

**Solution:** Ensure you're using the patched CrossOver app:
```bash

# Verify you're using the patched app, not stock CrossOver

ls -la /Applications/CrossOver*.app

# Should show CrossOver_Endfield_Patch.app, not CrossOver.app

```bash

## Advanced Launch Options

### Custom Graphics Arguments

```bash

# Pass custom graphics arguments

./scripts/launch-endfield.sh --gfxargs="-force-d3d11 -width 2560 -height 1440 -refresh 144"

# Multiple arguments

./scripts/launch-endfield.sh --gfxargs="-force-d3d11 -width 1920 -height 1080 -fps 120 -vsync"
```bash

### Environment Variable Overrides

```bash

# Override bottle settings via environment

export CX_GRAPHICS_BACKEND=dxmt
export DXMT_ENABLE_NVEXT=1
export WINEMSYNC=1
export D3DM_MAX_FPS=60
./scripts/launch-endfield.sh
```bash

### Wine Debug Configuration

```bash

# Comprehensive Wine debugging

export WINEDEBUG="err+all,+seh,+module,+loaddll,+ntoskrnl,+virtual"
export CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
./scripts/launch-endfield.sh
```bash

## Performance Monitoring

### System Resource Monitoring

```bash

# Monitor system resources during gameplay

# In another terminal:

top -l 1 -o cpu -n 10 -stats command,mem
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1
```bash

### Graphics Backend Verification

```bash

# Verify which backend is being used

./scripts/launch-endfield.sh --gfxargs="-force-d3d11" 2>&1 | grep -i "graphics backend\|using.*backend"
```bash

## Best Practices

### Before Launching

1. **Close background applications** (browsers, Discord, Creative Cloud, AI assistants)
2. **Ensure sufficient free memory** (at least 2-3 GB for the game)
3. **Verify you're using the patched CrossOver app**
4. **Check bottle configuration** for correct graphics backend

### During Gameplay

1. **Monitor system resources** using the commands above
2. **Adjust graphics settings** based on performance
3. **Save progress frequently** (progress is saved server-side)
4. **Force-quit if freezing occurs** (Ctrl+Shift+Esc → Endfield.exe → Quit)

### After Issues

1. **Check debug logs** for error messages
2. **Verify bottle settings** are correct
3. **Ensure CrossOver app is properly patched**
4. **Recreate bottle** if settings are corrupted

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - How the compatibility layer works
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained system optimization

## Command Reference

| Command | Description | Use Case |
|---------|-------------|----------|
| `./scripts/launch-endfield.sh` | Launch game with defaults | Standard gameplay |
| `./scripts/launch-endfield.sh --debug` | Launch with debug logging | Troubleshooting |
| `./scripts/launch-endfield.sh --gfxargs="-force-d3d11"` | Force DirectX 11 | Mod compatibility |
| `./scripts/launch-endfield.sh --gfxargs="-force-vulkan"` | Force Vulkan renderer | Alternative rendering |
| `scripts/create-bottle.sh UPDATE=1` | Update bottle settings | After configuration changes |

This guide provides comprehensive coverage of running Arknights: Endfield with the Endfield_FineWine compatibility layer, from basic launches to advanced troubleshooting and performance optimization.
