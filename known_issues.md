# Known Issues - Troubleshooting Guide

This document provides comprehensive troubleshooting information for **Arknights: Endfield** on macOS using the **Endfield_FineWine** compatibility layer. It covers common failures, graphics issues, anti-cheat problems, launcher issues, performance problems, and setup/deployment issues with practical solutions and examples.

---

## Table of Contents

1. [Setup & Deployment Issues](#setup--deployment-issues)
2. [Anti-Cheat & Launch Problems](#anticheat--launch-problems)
3. [Graphics & Rendering Issues](#graphics--rendering-issues)
4. [Launcher & UI Problems](#launcher--ui-problems)
5. [Performance & Memory Issues](#performance--memory-issues)
6. [Mod Injection & Compatibility Issues](#mod-injection--compatibility-issues)
7. [Troubleshooting Methodology](#troubleshooting-methodology)

---

## Setup & Deployment Issues

### CrossOver Version Mismatch

**Problem:** "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3 specifically, as the patched modules require this exact version for Wine 11.0 ABI compatibility.

```bash

# Check your CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# If not 26.3, reinstall CrossOver 26.3

```text

**Prevention:** Always use the exact version specified in the documentation. The swap scripts validate this and will fail if the version doesn't match.

### Damaged Bundle Issues

**Problem:** "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Click Cancel (not Move to Trash), then re-run the swap script to re-seal the bundle:

```bash
./scripts/swap-into-crossover.sh
```bash

**Why:** CrossOver writes the creating app's bundle identifier into launchers it generates. A bottle or program launcher created before patching stays bound to the stock app. Delete old stubs and recreate from the patched app.

### Bottle Creation Issues

**Problem:** "GRYPHLINK isn't listed in the bottle"

**Solution:** Re-register the launcher with CrossOver's menus:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/cxmenu" --bottle "Arknights Endfield" --install
```bash

---

## Anti-Cheat & Launch Problems

### ACE "Driver Error 13" Issues

**Problem:** ACE anti-cheat fails with "driver error 13"

**Root Cause:** Missing or incompatible `ntoskrnl.exe` kernel backports

**Solution:** Ensure all three patched modules are loaded:
```bash

# Verify patched modules exist

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

**Fix:** Rebuild and reapply the patched Wine modules using:
```bash
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
```bash

### ACE-CORE Regression (Oct 2026)

**Problem:** Game stopped launching after a late-2026 update with `KeBugCheckEx 65636157`

**Solution:** Apply the ACE-CORE patches in `patches/x64/stage2-dwproton/ace-core/`:
```bash

# Apply the ACE-CORE patches

cd build/wine-src
git apply patches/x64/stage2-dwproton/ace-core/0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch

# ... apply other patches as needed

```python

**Note:** The game now launches but ACE-CORE services report `STOPPED` with exit code `1067` - this is expected behavior for gameplay.

### VMProtect/TenProtect Exception Loop

**Problem:** "collided unwind" and stack overflow during `EndfieldBase.dll` loading

**Root Cause:** Rosetta 2 incorrectly handling multi-byte NOP instructions (`0F 1F`)

**Solution:** Apply the Rosetta fix in `patches/x64/stage1-macos/`:
```bash

# The fix is already included in the patched Wine modules

# No additional action needed if using the patched build

```text

---

## Graphics & Rendering Issues

### White Screen After Game Update

**Problem:** Game resets to DirectX 12 after update, causing white screen

**Solution:** Force DirectX 11 in the launcher:
1. Open the Gryphline launcher
2. Select "Launch with DirectX 11" from the dropdown next to Start
3. Alternatively, launch with `-force-d3d11` flag

**Why:** DirectX 12 fails under CrossOver 26.3 (`vkd3d` can't compile DXIL shaders). DirectX 11 uses the mature D3DMetal/DXMT path.

### DXMT DLSS Issues

**Problem:** Enabling DLSS in DXMT turns scene black with "NGX: missing evaluation parameter Color"

**Solution:** Use TAAU or AMD FSR3 with CrossOver 26.3's bundled DXMT 0.80:
```bash

# In bottle settings, select TAAU or AMD FSR3 instead of DLSS

# Or install DXMT with the NGX resource-parameter fix from 3Shain/dxmt#235

```bash

### D3DMetal 4.0b3+ Compatibility

**Problem:** D3DMetal 4.0b3+ framework with CrossOver's 3.0 DLLs causes crashes

**Solution:** Ensure GPTK4's D3DMetal DLLs are installed:
```bash

# Use the patcher's GPTK4 step or manual GPTK installation

GPTK_DIR="/Volumes/<GPTK DMG>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### MoltenVK Swapchain Recreation Bug

**Problem:** Vulkan mode turns black after changing FPS or V-Sync

**Solution:** Use patched MoltenVK 1.4.2+:
```bash

# The swap-into-crossover.sh script downloads 1.4.2 by default

# Or manually replace with patched version from patches/x64/moltenvk

```text

---

## Launcher & UI Problems

### Launcher Window Closes Immediately

**Problem:** Gryphline launcher opens and immediately closes

**Root Cause:** Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on GUI path

**Solution:** Launch through the `wine` command instead:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Black Margin Around Launcher Window

**Problem:** Launcher window has black margins around rounded corners

**Solution:** Apply the `patches/x64/stage1-macos/0009` fix:
```bash

# This fix is included in the patched Wine modules

# No additional action needed

```html

### Launcher QtWebEngine Crash

**Problem:** Launcher crashes with unhandled exception `0xe0000008`

**Solution:** Use the direct wine path workaround mentioned above. This is unrelated to ACE fixes.

---

## Performance & Memory Issues

### Memory-Pressure Freeze (16 GB Macs)

**Problem:** Game freezes with sound still playing on 16 GB Macs

**Symptoms:**
- Swap climbing past ~6 GB with free memory near zero
- Picture freezes while sound continues
- Never recovers

**Solution:**
1. Quit all background applications before launching
2. Use lower graphics settings
3. Monitor memory usage with:
```bash
sysctl vm.swapusage
memory_pressure | tail -1
```python

**Settings that work on 16 GB Macs:**
- Graphics Quality: Very Low → Custom
- Texture Quality: Medium (first lever to drop)
- Volumetric Fog/Cloud: Very Low or off
- Resolution: 1080p-class or use 70-80% render scale

### Performance Tips for 16 GB Macs

```bash

# Set frame rate cap to reduce pressure

export D3DM_MAX_FPS=60

# Close background apps before playing

pkill -9 Chrome || true
pkill -9 Discord || true
```text

---

## Mod Injection & Compatibility Issues

### Mod Loading Failures

**Problem:** 3DMigoto mods fail to load with "d3d11.dll is missing expected entry point"

**Root Cause:** Module-name collision with CrossOver's builtin `d3d11.dll`

**Solution:** Apply 3DMigoto's chain-load option:
```ini
[System]
proxy_d3d11=Z:\Applications\CrossOver_Endfield_Patch.app\Contents\SharedSupport\CrossOver\lib\dxmt\x86_64-windows\d3d11.dll
load_library_redirect=0
```text

### Load Order Issues

**Problem:** Mod's `d3d11.dll` conflicts with CrossOver's backend

**Solution:** Use 3DMigoto's `[System] proxy_d3d11` option to chain-load the backend after the mod:
```ini
[System]
proxy_d3d11=d3d11_cxdxmt.dll  ; Copy backend d3d11.dll next to EFMI's d3d11.dll
load_library_redirect=0
```bash

---

## Troubleshooting Methodology

### Systematic Approach

1. **Capture Debug Logs First**
```bash

# Full debug log

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt" \
  ./scripts/launch-endfield.sh --debugmsg err+all

# Lightweight error-only

WINEDEBUG=err+all ./scripts/launch-endfield.sh --debugmsg err+all
```bash

2. **Check Bottle Configuration**
```bash

# Review current bottle settings

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

3. **Verify Module Loading**
```bash

# Check if patched modules are loaded

ps aux | grep Endfield.exe | grep wineserver
```bash

4. **Isolate the Problem**
```bash

# Test different backends

# 1. Try DXMT

UPDATE=1 CX_GRAPHICS_BACKEND=dxmt ./scripts/create-bottle.sh

# 2. Try D3DMetal

UPDATE=1 CX_GRAPHICS_BACKEND=d3dmetal ./scripts/create-bottle.sh

# 3. Test with launcher vs direct launch

```bash

### Common Debugging Commands

```bash

# Check system state

sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep "Device Utilization"

# Check Wine processes

ps -M -p $(pgrep -f 'Endfield[.]exe' | head -1)

# Sample game thread

sample $(pgrep -f 'Endfield[.]exe' | head -1) 5 1
```bash

---

## Emergency Procedures

### If Everything Fails

1. **Reset Bottle**
```bash

# Delete and recreate bottle

rm -rf ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield
./scripts/create-bottle.sh
```bash

2. **Check for Conflicts**
```bash

# Ensure no other CrossOver instances are running

pkill -9 wineserver || true
pkill -9 Endfield.exe || true
```bash

3. **Verify Patch Application**
```bash

# Check if all patches applied

cd build/wine-src && git status
```bash

### Getting Help

1. **Collect Logs**
```bash

# Create comprehensive debug package

./scripts/01-capture-failure.sh
```bash

2. **Document Everything**
- macOS version
- CrossOver version
- Game version
- Exact error messages
- Commands used to reproduce

---

## Best Practices

### Before Reporting Issues

1. **Test with Known Good Configuration**
  - Use the exact steps from the documentation
  - Ensure all dependencies are installed
  - Verify the patched app is being used

2. **Isolate Variables**
  - Test one change at a time
  - Document the exact configuration
  - Use version control for bottle settings

3. **Check for Known Issues**
  - Review this document for similar symptoms
  - Look for workarounds before asking for help

### Documentation Standards

- Always include exact error messages
- Provide macOS version and hardware specs
- Include commands used to reproduce
- Document the exact configuration that works

---

## Conclusion

The Endfield_FineWine project successfully runs Arknights: Endfield on Apple Silicon macOS by addressing three main challenges:

1. **Rosetta 2 signal handling bugs** (NOP and privileged instruction fixes)
2. **ACE anti-cheat compatibility** (dw-proton patches)
3. **Graphics translation** (D3DMetal/DXMT/MoltenVK paths)

The solution requires careful setup and configuration but provides a stable platform for gameplay. For the most current information and troubleshooting, refer to the latest documentation and community resources.

**Key Success Factors:**
- Use the exact CrossOver version specified
- Apply all three patched modules
- Configure the bottle correctly
- Monitor system resources on 16 GB Macs
- Use the launcher for stable gameplay

For ongoing support and updates, refer to the project's GitHub repository and community forums.
