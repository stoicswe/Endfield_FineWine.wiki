# Running the Game

This page covers how to launch and run **Arknights: Endfield** after installation is complete. It provides step-by-step instructions for different launch methods, graphics backend configuration, and troubleshooting common launch issues.

## Quick Start

Once the game is installed in your CrossOver bottle, you have two primary ways to launch it:

### Method 1: Direct Game Launch (Recommended for testing)

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Method 2: Using the Gryphline Launcher

1. Open CrossOver → select the "Arknights Endfield" bottle
2. Click **Start** → choose the Gryphline launcher
3. The launcher will open and download the game if needed

> **Note:** The Gryphline launcher sometimes crashes due to its Chromium/QtWebEngine renderer. If it closes immediately, use the direct launch method instead.

## Graphics Backend Selection

The game supports multiple graphics backends. Choose based on your needs:

### DirectX 11 with DXMT (Recommended)

```bash

# This is the most-tested configuration

./scripts/launch-endfield.sh  # Uses -force-d3d11 by default
```bash

**Why DXMT?**
- Best performance (120 FPS on M4 Pro)
- Lower memory usage (~8-12 GB vs ~16 GB for D3DMetal)
- Supports DLSS with the NGX fix
- Most stable for modding

### DirectX 11 with D3DMetal

```bash

# Set backend in bottle settings

# CrossOver → Arknights Endfield → Advanced → Graphics → D3DMetal

# Then launch with:

./scripts/launch-endfield.sh
```bash

**Considerations:**
- Higher memory usage (~16 GB)
- Slower performance than DXMT
- Works well with GPTK4 upgrade

### Vulkan (Alternative)

```bash

# Launch with Vulkan backend

GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

**Notes:**
- Requires MoltenVK 1.4.2+ (patched by this project)
- Good memory efficiency (uses ~50% less GPU memory)
- Slower frame pacing than DX11
- No DLSS support

## Launch Options and Flags

### Force DirectX 11

The game defaults to Vulkan/DX12, which doesn't work well under CrossOver. Use `-force-d3d11`:

```bash

# In scripts/launch-endfield.sh

# Add this line at the top:

GFXARGS="${GFXARGS} -force-d3d11"
```bash

Or directly:
```bash
./scripts/launch-endfield.sh  # Already includes -force-d3d11
```bash

### Debug Logging

Capture detailed logs for troubleshooting:

```bash

# Lightweight logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Or invoke wine directly with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all,+loaddll,+seh,+module \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Graphics Backend Configuration

### Setting Backend in CrossOver

1. Open **CrossOver** → select **"Arknights Endfield"** bottle
2. Go to **Advanced Settings** → **Graphics**
3. Choose your preferred backend:
  - **D3DMetal** (DirectX 11/12 → Metal)
  - **DXMT** (DirectX 11 → Metal)
  - **DXVK** (DirectX 10/11 → Vulkan → MoltenVK)

### Backend-Specific Settings

#### DXMT Settings

```bash

# Enable DLSS if using patched DXMT with NGX fix

# Set in bottle: WINEDLLOVERRIDES="nvngx=n"

# Or use environment variable:

export DXMT_ENABLE_NVEXT=1
```bash

#### D3DMetal Settings

```bash

# Enable MetalFX/DLSS

# Set in bottle: D3DM_ENABLE_METALFX=1

```bash

#### MSync (Recommended)

```bash

# Enable MSync for better performance

# Set in bottle: WINEMSYNC=1

```text

## Performance Optimization

### For Best Performance

1. **Use DXMT backend** with `-force-d3d11`
2. **Enable MSync** in bottle settings
3. **Close background applications** before launching
4. **Set frame rate limit** if experiencing stutters:
   ```bash
   export D3DM_MAX_FPS=60
```bash

### Memory-Constrained Macs (16 GB)

If you have 16 GB RAM or less:

1. **Use DXMT** (uses ~50% less RAM)
2. **Lower graphics settings** in-game
3. **Quit browsers and other apps**
4. **Monitor swap usage**: `sysctl vm.swapusage`

```bash

# Check memory pressure

memory_pressure | tail -1

# Check swap usage

sysctl vm.swapusage
```text

## Common Launch Issues and Solutions

### Issue 1: White Screen / Black Screen

**Symptoms:** Game launches but shows white/black screen

**Solutions:**
1. **Ensure DX11 is forced**: `-force-d3d11` is required
2. **Check backend**: Must be DXMT or D3DMetal (not DXVK or wined3d)
3. **Verify GPTK4**: Install GPTK4 for best D3DMetal performance

**Debug:**
```bash

# Check which backend is being used

WINEDEBUG=+process ./scripts/launch-endfield.sh
```bash

### Issue 2: Launcher Immediately Closes

**Symptoms:** Gryphline launcher opens and immediately closes

**Solution:** Use direct launch method:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Issue 3: ACE Anti-Cheat Errors

**Symptoms:** "Driver error 13" or ACE-related crashes

**Solution:** Ensure patched modules are loaded:
- Verify you're using `CrossOver_Endfield_Patch.app`, not stock CrossOver
- Check that all three patched modules are present:
  - `ntdll.so` (Rosetta fixes)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (ACE kernel backports)

### Issue 4: Vulkan Mode Issues

**Symptoms:** Black screen after FPS change, or Vulkan not working

**Solutions:**
1. **Use DX11** for most stable experience
2. **Update MoltenVK**: Ensure you're using MoltenVK 1.4.2+
3. **Delete Vulkan cache**:
   ```bash
   rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```bash

## Modding Support

### For 3DMigoto / EFMI Mods

1. **Install EFMI** via XXMI Launcher (if you want mods)
2. **Apply mod chain** using the patcher tools:
   ```bash

# This will configure the mod chain automatically

   ./scripts/swap-into-crossover.sh --mod-chain
```bash
3. **Launch with DXMT** for best modding compatibility:
   ```bash

# Set backend to DXMT

# CrossOver → Arknights Endfield → Advanced → Graphics → DXMT

# Then launch:

   ./scripts/launch-endfield.sh
```bash

## Troubleshooting Guide

### Check Game Status

```bash

# Check if game process is running

pgrep -f "Endfield.exe"

# Check for Wine processes

ps aux | grep wine

# Check system resources during launch

top -l 1 -o cpu -n 10
```bash

### Capture Full Debug Log

```bash

# Create debug directory

mkdir -p ~/endfield-debug
cd ~/endfield-debug

# Run with full logging

DEBUG=1 ./scripts/launch-endfield.sh 2>&1 | tee launch.log

# Or use the capture script

./scripts/01-capture-failure.sh
```html

### Common Error Messages and Solutions

| Error Message | Likely Cause | Solution |
|---|---|---|
| `Cannot load DXIL conversion library` | Game trying DX12 | Force DX11: `-force-d3d11` |
| `80004005` (DirectX device creation failure) | Backend initialization issue | Check backend settings, ensure GPTK4 installed |
| `err:ntoskrnl:KeBugCheckEx 65636157` | ACE-CORE driver issue | Ensure patched Wine modules are loaded |
| `unityplayer.dll` "missing or corrupt" (error 1114) | DLL tampering | Restore default CrossOver DLLs, use launcher |

## Advanced Launch Options

### Environment Variables

```bash

# Set graphics backend

export CX_GRAPHICS_BACKEND=dxmt

# Enable MSync

export WINEMSYNC=1

# Set frame rate limit

export D3DM_MAX_FPS=60

# Enable debug logging

export DEBUG=1
```bash

### Command Line Arguments

```bash

# All arguments passed to wine

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 \
  --debugmsg err+all \
  --wait-children
```bash

## Post-Launch Support

### Getting Help

If you encounter issues:

1. **Capture logs** using the debug methods above
2. **Check the bottle** for any error messages
3. **Refer to troubleshooting.md** for common issues
4. **Open an issue** with full logs in the repository

### Performance Monitoring

Monitor game performance using:

```bash

# GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep "Device Utilization %"

# Memory usage

top -l 1 -o mem -n 10 -stats command,mem

# System swap

sysctl vm.swapusage
```bash

## Best Practices

### Before Launching

1. **Quit all background applications** (browsers, Discord, etc.)
2. **Ensure GPTK4 is installed** for best performance
3. **Verify bottle settings** are correct
4. **Check for updates** to the patched CrossOver

### During Gameplay

1. **Monitor temperature** on actively cooled Macs
2. **Watch for memory pressure** freezes
3. **Use frame rate limiting** if experiencing stutters
4. **Save progress frequently** (progress is saved server-side)

### After Issues

1. **Force-quit** the game if it freezes
2. **Restart the bottle** after configuration changes
3. **Clear caches** if graphics issues persist
4. **Document the exact configuration** that works

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - How the compatibility layer works
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained optimization

This page provides the essential information needed to successfully launch and run Arknights: Endfield on Apple Silicon with the patched CrossOver Wine compatibility layer.
