# Running the Game - Endfield_FineWine

## Overview

This page covers the practical aspects of running **Arknights: Endfield** on Apple Silicon after completing the setup process. It focuses on gameplay optimization, launch configurations, and troubleshooting common issues encountered during actual gameplay.

---

## Quick Launch Options

### Using the FineWine Patcher (Recommended)

If you installed the game using the FineWine Patcher, launch the game through the patched CrossOver app:

1. **Open the patched CrossOver app:**
```sql
   /Applications/CrossOver_Endfield_Patch.app
```sql

2. **Select your bottle:**
  - Choose "Arknights Endfield" from the bottle list
  - Double-click the **GRYPHLINK** launcher

3. **Choose your graphics mode:**
  - **"Launch with DirectX 11"** (recommended for best performance)
  - **Start** (default Vulkan renderer - experimental)

### Command Line Launch

For advanced users who prefer direct control:

```bash

# Using the provided launcher script

./scripts/launch-endfield.sh

# Or direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Graphics Backend Selection

### Recommended Configuration (October 2026)

| Setting | Recommended Value | Notes |
|---------|------------------|-------|
| **Graphics Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance, stable |
| **Launch Flag** | `-force-d3d11` | Required for DX11 path |
| **Upscaling** | `TAAU` or `AMD FSR3` | Avoid NVIDIA DLSS (causes black screen) |
| **MSync** | Enabled | Improves frame pacing |

### Backend Comparison

| Backend | Performance | Stability | Mod Support | Recommendation |
|---------|-------------|-----------|-------------|----------------|
| **DXMT** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ Full | **Best choice** |
| **D3DMetal** | ⭐⭐⭐ | ⭐⭐⭐⭐ | ✅ Full | Good fallback |
| **DXVK** | ⭐⭐ | ⭐⭐ | ⚠️ Limited | Experimental |
| **Vulkan** | ⭐⭐⭐ | ⭐⭐ | ✅ Full | Use only if DXMT fails |

---

## Performance Optimization

### System Preparation

Before launching the game:

```bash

# Close background applications that consume memory

# Browsers, Discord, Creative Cloud, AI assistants

# Verify system state

sysctl vm.swapusage
memory_pressure | tail -1
top -l 1 -o mem -n 10 -stats command,mem
```bash

### In-Game Settings for Best Performance

**On 16 GB Macs:**
- Graphics Quality: **Very Low** → customize
- Resolution: **1080p** or use **70-80% render scale**
- FPS Limit: **120** (or **60** for stability)
- Texture Quality: **Medium** (main memory lever)
- Shadows: **Very Low**
- Scene Details: **Low**
- Vegetation Density: **Low**
- Volumetric Effects: **Off/Low**

**On 24 GB+ Macs:**
- Graphics Quality: **Max Settings**
- Resolution: **Native** (1800×1169 or macOS Default)
- FPS Limit: **120**

### Memory Management

- **Quit all non-essential applications** before launching
- **Monitor swap usage** during first play-through
- **Use Activity Monitor** to identify memory-heavy processes
- **Consider reducing browser cache** if using multiple tabs

---

## Launch Options Explained

### `-force-d3d11` Flag

**Why it's required:**
- Endfield defaults to Vulkan/DX12 which fail under CrossOver
- DX11 uses the mature D3DMetal/DXMT path
- Required for mod support (EFMI/3DMigoto)

**How to use:**
```bash

# In launcher: dropdown next to Start → "Launch with DirectX 11"

# Command line: -force-d3d11

# Script: ./scripts/launch-endfield.sh

```bash

### `-force-metal` vs `-force-d3d11`

| Option | When to use | Notes |
|--------|-------------|-------|
| `-force-d3d11` | **Default recommendation** | Works with DXMT/D3DMetal |
| `-force-metal` | D3DMetal-only testing | May have lower performance |

---

## Troubleshooting Common Issues

### Black Screen Problems

**Most common cause:** Game update reset renderer to Vulkan/DX12

**Solution:**
1. **Use the launcher\'s "Launch with DirectX 11" option**
2. **Or add `-force-d3d11` flag**
3. **Check game settings** → Graphics → Renderer → DirectX 11

**If black screen persists:**
```bash

# Verify backend selection

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +process
```bash

### Performance Issues

**Symptoms:** Stuttering, frame drops, memory pressure freeze

**Solutions:**
```bash

# 1. Close background apps

# 2. Reduce in-game settings (start with Very Low)

# 3. Use 70-80% render scale on 16GB Macs

# 4. Enable MSync in bottle settings

# 5. Use TAAU instead of DLSS

```bash

**Memory Pressure Freeze Detection:**
```bash

# Check for swap usage during gameplay

top -l 1 -o mem | grep Endfield.exe
ioreg -r -d 1 -w 0 -c IOAccelerator | grep "In use system memory"
```yaml

### Mod Loading Issues

**If mods don't load:**
1. **Verify backend is DXMT** (`CX_GRAPHICS_BACKEND=dxmt`)
2. **Check EFMI/d3d11_log.txt** for "Proxy loading active"
3. **Ensure `[System] proxy_d3d11` is set** in `d3dx.ini`
4. **Restart game** after configuration changes

---

## Debug Logging

### Light Debug Mode (Recommended)

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

**What you get:**
- Wine errors only
- Minimal performance impact
- Good for identifying launch issues

### Full Debug Mode (Heavy)

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

**What you get:**
- Complete CrossOver log
- All Wine channels
- Heavy performance impact
- Use only for debugging specific issues

### Targeted Debug Channels

```bash

# For module loading issues

WINEDEBUG=+loaddll ./scripts/launch-endfield.sh

# For graphics issues

WINEDEBUG=+d3d11,+dxgi ./scripts/launch-endfield.sh

# For anti-cheat issues

WINEDEBUG=+seh,+ntoskrnl ./scripts/launch-endfield.sh
```bash

---

## Advanced Launch Options

### Environment Variables

```bash

# Set graphics backend

export CX_GRAPHICS_BACKEND=dxmt

# Enable MSync

export WINEMSYNC=1

# Force DirectX 11

export GFXARGS="-force-d3d11"

# Launch with all options

CX_GRAPHICS_BACKEND=dxmt WINEMSYNC=1 GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh
```yaml

### Bottle Configuration

Access bottle settings through CrossOver GUI:
1. Open `CrossOver_Endfield_Patch.app`
2. Select "Arknights Endfield" bottle
3. **Advanced Settings → Graphics**
4. Configure:
  - **Graphics Backend:** `dxmt`
  - **DLSS (MetalFX):** `off` (for DXMT)
  - **MSync:** `on`
  - **High Resolution Mode:** `off`

---

## Gameplay Tips

### First-Time Performance

- **Expect shader compilation stutter** during first encounters
- **Let DXMT cache warm up** - performance improves over time
- **Quit background apps** during initial gameplay
- **Monitor temperatures** - expect ~90°C on M4 Pro

### Mod Compatibility

- **EFMI mods** work best with DXMT backend
- **3DMigoto handoff** requires `[System] proxy_d3d11` configuration
- **First mod encounter** may show brief texture glitches (expected)

### Save Management

- **Progress is saved server-side** - quitting mid-game is safe
- **Force-quit** if experiencing memory-pressure freezes
- **Free memory** before resuming gameplay

---

## Known Issues & Workarounds

### Issue: White Screen After Game Update

**Problem:** Game update resets renderer to Vulkan/DX12

**Workaround:** Always use "Launch with DirectX 11" or `-force-d3d11`

### Issue: NVIDIA DLSS Black Screen

**Problem:** DLSS causes black screen under DXMT

**Workaround:** Use TAAU or AMD FSR3 instead

### Issue: Performance on 16 GB Macs

**Problem:** Memory pressure freeze during large areas

**Workaround:**
- Lower graphics settings
- Use 70-80% render scale
- Quit background apps
- Accept lower but stable FPS

### Issue: Vulkan Renderer Problems

**Problem:** CrossOver's MoltenVK has swapchain recreation bug

**Workaround:** Use DXMT with `-force-d3d11` (recommended)

---

## Monitoring System Resources

### During Gameplay

```bash

# Real-time monitoring

watch -n 1 'top -l 1 -o cpu -n 10 | grep -E "(Endfield|unityplayer)"'

# GPU memory usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep "In use system memory"

# Swap usage

sysctl vm.swapusage
```bash

### Performance Baseline

Record baseline before gameplay:
```bash

# Save current state

cp ~/endfield-debug/baseline.log $(date +%Y%m%d-%H%M%S).log
```bash

---

## Frequently Asked Questions

### Q: Should I use D3DMetal or DXMT?

**A:** DXMT is recommended for best performance and stability. Use D3DMetal only if DXMT has issues.

### Q: Is GPTK4 necessary?

**A:** GPTK4 provides performance improvements but isn't required. DXMT works well without it.

### Q: Can I play with mods?

**A:** Yes! Mods work best with DXMT backend and proper `[System] proxy_d3d11` configuration.

### Q: What if the game crashes on launch?

**A:** Check debug logs, verify backend selection, ensure `-force-d3d11` is used, and restart CrossOver.

### Q: How often should I update the patched Wine?

**A:** Update when you install a new CrossOver version or encounter issues. The build scripts handle this automatically.

---

## Emergency Procedures

### Game Won't Launch

```bash

# 1. Check logs

cat ~/endfield-debug/*/cxlog.txt | grep -i "error\|fail"

# 2. Verify bottle settings

open ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"

# 3. Reapply settings if needed

./scripts/create-bottle.sh
```bash

### Performance Degrades Over Time

```bash

# 1. Free memory

sudo purge

# 2. Restart wineserver

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wineserver" -k

# 3. Quit background apps

# 4. Relaunch with minimal settings

```bash

### Mod Loading Fails

```bash

# 1. Check EFMI configuration

cat ~/Library/Application\ Support/XXMI\ Launcher/EFMI/d3dx.ini

# 2. Verify backend

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +loaddll

# 3. Reapply mod chain if needed

./scripts/swap-into-crossover.sh --mod-chain
```bash

---

## Best Practices

1. **Always use the patched CrossOver app** (`CrossOver_Endfield_Patch.app`)
2. **Launch via the Gryphline launcher** for best compatibility
3. **Use DXMT backend** for optimal performance
4. **Monitor system resources** during first gameplay sessions
5. **Keep debug logs** for troubleshooting
6. **Backup bottle settings** before major changes
7. **Test one configuration change at a time** to isolate issues

---

## Support Resources

- **Documentation:** `docs/` directory for detailed technical information
- **Troubleshooting:** `troubleshooting.md` for common issues
- **Performance:** `performance.md` and `14-performance-on-16gb-macs.md` for optimization
- **Technical Details:** `technical.md` for architecture explanation

---

*Last updated: October 2026*  
*For the latest documentation, refer to the official Endfield_FineWine repository*
