# Running the Game

## Overview

This guide covers how to run **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine build. This documentation assumes you have already completed the setup process described in the installation documentation.

## Prerequisites

Before running the game, ensure you have:

- **Patched CrossOver Application**: `/Applications/CrossOver_Endfield_Patch.app`
- **Game Bottle**: Created with the patched CrossOver
- **Gryphline Launcher**: Installed in the bottle
- **Apple Silicon Mac**: M-series (M1-M4) with macOS 15+ and Rosetta 2 active

## Running the Game Through the Gryphline Launcher

### Method 1: Using the CrossOver GUI

1. **Open the Patched CrossOver**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Navigate to the Bottle**
  - In the CrossOver window, locate the **"Arknights Endfield"** bottle
  - Click on the bottle to open its contents

3. **Start the Gryphline Launcher**
  - The bottle will show available programs
  - Click **Start** next to the Gryphline launcher

4. **Select DirectX 11 Mode**
  - A dropdown menu appears next to the **Start** button
  - Select **"Launch with DirectX 11"** from the options
  - This ensures the game uses the supported rendering path

5. **Launch the Game**
  - Click **Start** to launch the game through the launcher
  - The game will initialize ACE anti-cheat and Unity engine

### Method 2: Direct Wine Command (Advanced)

If the GUI launcher encounters issues, you can launch directly using Wine:

```bash

# Navigate to CrossOver directory

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch the Gryphline launcher with DirectX 11

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```python

### Method 3: Direct Game Launch (Unsupported)

> **⚠️ Important**: Direct game launch is **not supported** and may stop at a black window on recent game builds. Use only for reference.

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Debug Logging

### Basic Debug Logging

To capture debug information for troubleshooting:

```bash

# Basic error logging

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Comprehensive logging (heavy)

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +all --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Debug Logging Script

The repository provides a dedicated debug logging script:

```bash

# Using the debug script

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log
```text

## Troubleshooting Common Issues

### Issue 1: Black Screen on Launch

**Symptoms**: Game window appears but remains black

**Solutions**:
1. Ensure you're using DirectX 11 mode (not Vulkan/DX12)
2. Check graphics backend settings in bottle configuration
3. Verify `-force-d3d11` flag is being passed

### Issue 2: Launcher GUI Crash

**Symptoms**: Gryphline launcher window opens and immediately closes

**Solution**: Use the direct Wine command method instead of the GUI launcher

### Issue 3: ACE Anti-Cheat Failures

**Symptoms**: "Driver error 13" or ACE initialization failures

**Solution**: Ensure you're using the patched CrossOver with all three modules:
- `ntdll.so` (Rosetta fixes + NtDelayExecution)
- `kernel32.dll` (KiUser*Dispatcher int3 spoof)
- `ntoskrnl.exe` (ACE kernel service stubs)

### Issue 4: Graphics Backend Problems

**Symptoms**: White screen or rendering issues

**Solution**:
1. Verify graphics backend is set correctly (`d3dmetal`, `dxmt`, or `dxvk`)
2. Ensure MSync is enabled (recommended for performance)
3. Check for GPTK4 installation if needed for optimal performance

## Performance Optimization

### Recommended Settings

For optimal performance on Apple Silicon:

```bash

# Create/update bottle with recommended settings

MSYNC=1 CX_GRAPHICS_BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Or using the patcher app:

# Automated Setup → Windows 11 64-bit, D3DMetal + DLSS + MSync

```text

### Graphics Backend Comparison

| Backend | Performance | Memory Usage | Mod Support | Recommendation |
|---------|-------------|--------------|-------------|----------------|
| **DXMT** | ⭐ Best | ~8-12 GB | ✅ Working | **Recommended** |
| **D3DMetal** | 🔶 Good | ~16 GB | ✅ Working | Fallback |
| **DXVK** | ❌ Poor | High | ❌ Fails | Not recommended |

## Advanced Launch Options

### Custom Launch Arguments

You can modify launch arguments by editing the bottle configuration:

```bash

# Add custom launch flags

wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f
```bash

### Environment Variables

Set environment variables before launching:

```bash
export CX_LOG=1
export WINEDEBUG=+seh,+loaddll
export CX_GRAPHICS_BACKEND=dxmt
```bash

## Monitoring and Diagnostics

### System Monitoring

Monitor game performance and system resources:

```bash

# Check swap usage

sysctl vm.swapusage

# Monitor memory pressure

memory_pressure | tail -1

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game process monitoring

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

### Game Performance Monitoring

```bash

# Sample game performance data

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

## Known Limitations

### Unsupported Features

- **Direct game launch** (`Endfield.exe` without launcher) is not supported
- **Steam integration** requires separate setup (see `notproton.md`)
- **Some graphics features** may not work with all backends

### Compatibility Notes

- **macOS version**: Tested on macOS 27.0, 26.5, and 26.2
- **Rosetta 2**: Required for x86_64 Wine under macOS
- **GPTK4**: Highly recommended for best performance (optional)
- **16 GB Macs**: Playable but memory-constrained; may need settings adjustments

## Further Reading

For additional information and troubleshooting:

- [Graphics & Performance](graphics-performance.md) - Graphics backend details and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [NotProton Integration](notproton.md) - Running through Steam
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained machine guidance

## Support

If you encounter issues while running the game:

1. **Check the troubleshooting guide** first
2. **Capture debug logs** using the methods above
3. **Provide detailed information** about your system configuration
4. **Consult the community** for known workarounds and solutions

The game should now launch successfully through the Gryphline launcher with DirectX 11 mode, providing the best compatibility and performance on Apple Silicon macOS.
