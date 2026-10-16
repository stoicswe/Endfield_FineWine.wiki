# Known Issues - Troubleshooting Guide

## Overview

This page documents common issues encountered when using **Endfield_FineWine** on Apple Silicon macOS. Each issue includes:
- **Symptom**: What you see or experience
- **Root Cause**: Why it happens
- **Solution**: How to fix it
- **Related Documentation**: Links to deeper technical details

> **⚠️ Important**: Before troubleshooting, ensure you have the latest version of the project and have followed the [installation guide](installation.md) correctly.

---

## 🚨 Critical Issues (Game Won't Launch)

### 1. "CrossOver.app is version X, expected 26.3"

**Symptom**: Error message during module swap indicating version mismatch.

**Root Cause**: The patched Wine modules require CrossOver 26.3 specifically due to Wine ABI compatibility.

**Solution**:
```bash

# Uninstall current CrossOver

sudo rm -rf "/Applications/CrossOver.app"

# Download and install CrossOver 26.3 from codeweavers.com

# Then run the swap script

./scripts/swap-into-crossover.sh
```text

**Related**: [Installation Guide](installation.md#requirements)

---

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Symptom**: macOS reports the patched app is damaged, and binaries crash with exit 137.

**Root Cause**: Broken code signature seal on the patched bundle.

**Solution**:
```bash

# Click Cancel (not Move to Trash) when prompted

# Then re-run the swap script to re-seal

./scripts/swap-into-crossover.sh

# Or manually re-seal:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```text

**Related**: [Swapping into CrossOver](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 3. ACE "driver error 13" persists

**Symptom**: Game fails to launch with ACE driver errors despite patches.

**Root Cause**: Patched modules aren't being loaded correctly, or the game is launching the wrong CrossOver instance.

**Solution**:
1. Verify you're launching `/Applications/CrossOver_Endfield_Patch.app`, NOT `/Applications/CrossOver.app`
2. Check that the patched modules exist:
   ```bash
   ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/"*ntdll.so
```bash
3. Restart the bottle and ensure the patched app is used

**Related**: [Working Solution](13-working-solution.md), [ACE Core Regression](14-ace-core-regression.md)

---

## ⚠️ High Priority Issues (Gameplay Impact)

### 4. White/Blank Screen After Game Update

**Symptom**: Game renders a white screen after an update, typically when the renderer resets to Vulkan/DX12.

**Root Cause**: Endfield defaults to Vulkan/DX12, which don't work well under CrossOver 26.3.

**Solution**:
1. **Force DirectX 11** via the launcher:
  - Use the double-clickable `Arknights Endfield.app` (created by the installer)
  - Or launch with `-force-d3d11`: `./scripts/launch-endfield.sh`
2. **Set renderer in-game** to DirectX 11
3. **DO NOT** try to fix by overwriting CrossOver's D3D DLLs

**Related**: [Graphics Performance](graphics-performance.md), [Troubleshooting](troubleshooting.md)

---

### 5. Launcher Opens and Immediately Closes

**Symptom**: The Gryphline launcher starts, shows briefly, then crashes.

**Root Cause**: The QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes when started from CrossOver's GUI path.

**Solution**:
1. **Use the direct launch path** (recommended):
  - Double-click `Arknights Endfield.app` (created by installer)
  - This launches via `wine --cx-app` path, bypassing the problematic GUI path
2. **Alternative**: Launch directly with `./scripts/launch-endfield.sh`

**Related**: [Launcher Crash](15-launcher-qtwebengine-crash.md)

---

### 6. "Missing or corrupt unityplayer.dll" (Error 1114)

**Symptom**: Game fails to initialize with Windows error 1114.

**Root Cause**: Usually caused by tampering with CrossOver's graphics DLLs.

**Solution**:
1. **Restore default CrossOver graphics DLLs**:
   ```bash

# Restore from stock CrossOver

   cp /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/
```yaml
2. **Launch via the Gryphline launcher** (not directly)
3. **Ensure you're using the patched app**, not stock CrossOver

**Related**: [Graphics Performance](graphics-performance.md)

---

## 🔧 Medium Priority Issues (Performance/Configuration)

### 7. High Resolution Mode Causes White Screen

**Symptom**: Enabling "High Resolution Mode" in bottle settings results in a white screen.

**Root Cause**: CrossOver's handling of Retina displays with High Resolution Mode enabled.

**Solution**:
1. **Leave High Resolution Mode OFF** (recommended)
2. Use macOS Display settings for scaling instead
3. If needed, temporarily disable and test

**Related**: [Troubleshooting](troubleshooting.md#high-resolution-mode)

---

### 8. DLSS Causes Black Screen

**Symptom**: Enabling DLSS results in a black screen with "NGX: missing evaluation parameter Color".

**Root Cause**: CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug.

**Solution**:
1. **Use TAAU or AMD FSR3** instead of DLSS with stock DXMT
2. **Install DXMT with NGX fix** (requires custom DXMT build)
3. **Enable GPTK4** for better MetalFX support

**Related**: [Graphics Performance](graphics-performance.md#dlss-under-dxmt-stock-and-patched-builds)

---

### 9. Vulkan Mode: Screen Goes Black After FPS/V-Sync Changes

**Symptom**: Changing FPS or V-Sync in Vulkan mode makes the screen black.

**Root Cause**: CrossOver's MoltenVK doesn't survive swapchain recreation.

**Solution**:
1. **Use DirectX 11 mode** (recommended for stability)
2. **Upgrade MoltenVK** to 1.4.2+ (included in patched app)
3. **Avoid changing FPS/V-Sync** in Vulkan mode
4. **Force quit** with: `wineserver -k`

**Related**: [Graphics Performance](graphics-performance.md#experimental-the-vulkan-renderer)

---

## 💡 Low Priority Issues (Minor Inconveniences)

### 10. Two Copies of Game Running

**Symptom**: Game errors about file access conflicts when running both via launcher and direct launch.

**Root Cause**: Both methods try to access the same game files simultaneously.

**Solution**:
1. **Quit both instances**
2. **Start only one** (prefer launcher for installation/updates)
3. Use direct launch only after game is fully installed

**Related**: [General Issues](troubleshooting.md#two-copies-of-the-game-running)

---

### 11. Freeze on 16GB Macs

**Symptom**: Game freezes with sound still playing on Macs with 16GB RAM.

**Root Cause**: Memory pressure during large area transitions.

**Solution**:
1. **Quit background applications** before playing
2. **Free memory** (close browsers, Discord, etc.)
3. **Relaunch** after freeing memory
4. **Lower graphics settings** if needed

**Related**: [Performance on 16GB Macs](14-performance-on-16gb-macs.md)

---

## 🔍 Debugging Tips

### Common Debugging Commands

```bash

# Capture full debug log

DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Direct wine with debug channels

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh ./scripts/launch-endfield.sh

# Force quit leftover processes

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wineserver" -k
```python

### Log Analysis Tips

1. **Check for ACE errors**: Look for `KeBugCheckEx` in logs
2. **Watch for ntoskrnl imports**: Missing exports indicate incomplete patching
3. **Monitor graphics backend**: Verify `using d3dmetal as the graphics backend`
4. **Check for Rosetta issues**: Look for `EXCEPTION_PRIV_INSTRUCTION` or `EXCEPTION_ILLEGAL_INSTRUCTION`

---

## 📋 Quick Reference Checklist

### Before Running:

- [ ] CrossOver version is 26.3
- [ ] Using `CrossOver_Endfield_Patch.app` (not original)
- [ ] Bottle is `Arknights Endfield`
- [ ] Graphics backend is set (D3DMetal/DXMT/DXVK)
- [ ] MSync is enabled
- [ ] GPTK4 is installed (recommended)

### First Launch:

- [ ] Launch via `Arknights Endfield.app` (double-clickable launcher)
- [ ] Login to Gryphline launcher
- [ ] Use launcher to install game
- [ ] Launch game via launcher (not direct)

### Common Fixes:

- [ ] White screen → Force DX11 (`-force-d3d11`)
- [ ] Launcher crash → Use direct launch path
- [ ] Error 1114 → Restore default D3D DLLs
- [ ] Black screen → Use TAAU/FSR3 or install NGX fix

---

## 🚨 Emergency Procedures

### If Game Won't Launch:

1. **Check version mismatch** → Re-run swap script
2. **Verify patched app** → Re-seal with `codesign`
3. **Check logs** → Look for `KeBugCheckEx` or `unimplemented function`
4. **Restart bottle** → Completely remove and recreate if needed

### If Graphics Issues Occur:

1. **White screen** → Force DX11
2. **Black screen** → Check DLSS/NGX settings
3. **Performance issues** → Lower settings, close background apps
4. **Vulkan problems** → Switch to DX11 or upgrade MoltenVK

---

## 📚 Related Resources

- **Installation Guide**: [installation.md](installation.md)
- **Technical Architecture**: [technical.md](technical.md)
- **Performance Guide**: [performance.md](performance.md)
- **Graphics Backend Guide**: [graphics-performance.md](graphics-performance.md)
- **Launcher Crash Details**: [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)
- **ACE Anti-Cheat**: [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md)
- **Rosetta Fixes**: [12-stage1-protector-fault.md](12-stage1-protector-fault.md)

---

## 🆘 Getting Help

If you're stuck:
1. **Check the logs** - Look for error messages and stack traces
2. **Reproduce the issue** - Can you consistently reproduce the problem?
3. **Document what you tried** - List all steps taken to fix it
4. **Capture debug info** - Use `DEBUG=1 ./scripts/launch-endfield.sh`
5. **Search existing issues** - Check GitHub issues for similar problems

---

> **💡 Pro Tip**: The most common issues are version mismatches, wrong CrossOver app, and graphics backend problems. Always verify you're using the correct setup before diving into complex debugging.

---

*This page is continuously updated based on user feedback and new discoveries. Report issues at [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues).*
