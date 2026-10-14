# Endfield_FineWine Troubleshooting Guide

This document provides comprehensive troubleshooting for common issues encountered when running Arknights: Endfield through the patched CrossOver build. Follow the sections below to diagnose and resolve problems systematically.

## Table of Contents

- [Setup & Deployment Issues](#setup--deployment-issues)
- [Anti-Cheat & ACE Issues](#anti-cheat--ace-issues)
- [Graphics & Rendering Problems](#graphics--rendering-problems)
- [Performance & Stability Issues](#performance--stability-issues)
- [Mod Loading Issues](#mod-loading-issues)
- [Diagnostic Procedures](#diagnostic-procedures)
- [Log Analysis Guidance](#log-analysis-guidance)
- [System Requirements Troubleshooting](#system-requirements-troubleshooting)
- [Integration & Compatibility Issues](#integration--compatibility-issues)
- [Escalation & Support](#escalation--support)

---

## Setup & Deployment Issues

### CrossOver Version Mismatch

**Symptom:**  
`"CrossOver.app is version X, expected 26.3"` error during swap process

**Cause:**  
The patched Wine modules require CrossOver 26.3 specifically to match the Wine 11.0 ABI

**Solution:**  
1. Download and install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Verify version: `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version`
3. Re-run the swap script: `./scripts/swap-into-crossover.sh`

### Damaged Application Error

**Symptom:**  
`"CrossOver_Endfield_Patch is damaged and can't be opened"` (repeated) or binaries killed with exit 137

**Cause:**  
Broken code signature seal on the patched application bundle

**Solution:**  
1. Click **Cancel** (not *Move to Trash*) when the error appears
2. Re-run the swap script to re-seal the bundle:  
   `./scripts/swap-into-crossover.sh`
3. If you manually edited files inside the patched app, re-seal it:  
   `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### ACE Driver Error 13

**Symptom:**  
ACE reports "driver error 13" during launch

**Cause:**  
Patched `ntdll.so`/`ntoskrnl.exe` modules not loading properly

**Solution:**  
1. Verify you launched the *patched* app (`CrossOver_Endfield_Patch.app`), not stock CrossOver
2. Check that the swap completed successfully:
   ```bash
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash
3. Re-run the swap script: `./scripts/swap-into-crossover.sh`

### Launcher Process Issues

**Symptom:**  
Launcher opens inconsistently, crashes, leaves `winedevice`/`.exe` processes behind

**Cause:**  
Rosetta/ACE timing path interacting with MSync, especially with D3DMetal backend

**Solution:**  
1. Force-quit leftover Wine processes:
   ```bash
   pkill -f wineserver
   pkill -f Endfield.exe
   pkill -f PlatformProcess.exe
```bash
2. Re-create the bottle with MSync disabled:
   ```bash
   MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
3. If issue persists, capture failure logs before reopening issue:
   ```bash
   ./scripts/01-capture-failure.sh
```bash

### Application Stub Signature Problems

**Symptom:**  
macOS reports program stubs as damaged when launched from Spotlight/Launchpad

**Cause:**  
CrossOver-created app stubs in `~/Applications/CrossOver/` lack proper signatures

**Solution:**  
Always launch games from the **CrossOver window**, not from per-program app stubs:
1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK** to launch

### GRYPHLINK Not Registered in Bottle

**Symptom:**  
CrossOver shows only "Uninstall GRYPHLINK" in the bottle menu

**Cause:**  
Launcher shortcuts weren't registered with CrossOver's menus (common after command-line installation)

**Solution:**  
Re-register the launcher shortcuts:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle's page in CrossOver.

---

## Anti-Cheat & ACE Issues

### Persistent Driver Error 13

**Symptom:**  
ACE driver error 13 persists after patch application

**Cause:**  
Patched modules not loading due to incorrect paths or missing dependencies

**Solution:**  
1. Verify module paths in the patched app:
   ```bash

# Should exist and be non-zero size

   test -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so" && echo "ntdll.so OK"
   test -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll" && echo "kernel32.dll OK"
   test -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe" && echo "ntoskrnl.exe OK"
```bash
2. Check for required dependencies:
   ```bash

# ntdll.so needs lib64 rpath for cxcompatdb

   otool -l "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so" | grep -A2 -B2 "@loader_path/../../../lib64"
```bash
3. Reapply the rpath if missing:
   ```bash
   install_name_tool -add_rpath "@loader_path/../../../lib64" "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
   codesign --force --sign - "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
```bash

### ACE Timing Sensitivity Issues

**Symptom:**  
Game launches but crashes during play with timing-related ACE errors

**Cause:**  
QPC timing loops interacting poorly with Rosetta 2 translation overhead

**Solution:**  
1. Ensure MSync is enabled in bottle settings (recommended for stability)
2. Try disabling MSync as a diagnostic step:
   ```bash
   MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
3. If disabling MSync helps, the issue is timing-related; consider:
  - Closing background applications to reduce CPU load
  - Ensuring adequate thermal headroom
  - Using DXMT backend instead of D3DMetal for better timing stability

---

## Graphics & Rendering Problems

### White/Blank Screen After Game Update

**Symptom:**  
Game launches to white/blank screen, particularly after updates

**Cause:**  
Game reset renderer to Vulkan or DirectX 12, which don't work well under CrossOver 26.3

**Solution:**  
1. Force DirectX 11 rendering:
  - In Gryphline launcher: Click dropdown next to Start → **"Launch with DirectX 11"**
  - Or launch with: `./scripts/launch-endfield.sh` (includes `-force-d3d11`)
  - Or directly: `"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11`
2. **Do NOT** try to fix by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies (causes error 1114)

### Vulkan Mode: Black Screen After FPS/V-Sync Change

**Symptom:**  
Screen goes black after changing FPS or V-Sync settings in Vulkan mode

**Cause:**  
CrossOver's MoltenVK doesn't survive swapchain recreation

**Solution:**  
1. Force-quit the hung process:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
2. Either:
  - Install MoltenVK 1.4.2 or newer (see [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer))
  - Switch to DirectX 11 mode (recommended)
  - Avoid changing FPS/V-Sync settings in Vulkan mode

### Vulkan Mode: GPU Hang in Snowy Forest

**Symptom:**  
Logged out with every app closed after teleporting to Snowy Forest

**Cause:**  
GPU hang that makes macOS kill WindowServer

**Solution:**  
1. Use the patched MoltenVK from `patches/moltenvk` (included in FineWine Patcher)
2. If issue persists, play that area in DirectX 11 mode:
   ```bash

# Launch with DX11 forced

   ./scripts/launch-endfield.sh
```python

### Vulkan Mode: Stretched/Broken Geometry

**Symptom:**  
Bushes/grass render as odd, stretched polygons or blocky lines

**Cause:**  
Stale Vulkan pipeline cache after module changes

**Solution:**  
1. Delete the pipeline cache to force rebuild:
   ```bash
   rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
2. Next launch will be slower while pipelines recompile (normal behavior)
3. **Note:** This only affects Vulkan renderer; DirectX 11 is unaffected

### Vulkan Mode: Sampler Attribute Errors

**Symptom:**  
Logged errors like: `VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`

**Cause:**  
Shader uses more than 16 combined image samplers, exceeding Metal's 16-slot limit for push-descriptor sets

**Solution:**  
1. These are usually unused material permutations; if visible objects are missing/black:
  - Try lowering graphics settings that affect material complexity
  - Use TAAU or FSR3 instead of DLSS (if applicable)
  - Report to MoltenVK upstream if critical objects are affected
2. Diagnose with: `MVK_CONFIG_LOG_LEVEL=3` in a failure capture

### UnityPlayer.dll Missing/Corrupt (Error 1114)

**Symptom:**  
`unityplayer.dll` "missing or corrupt" error (Windows error 1114)

**Cause:**  
DLL-init failure from swapping graphics DLLs or launching without proper working directory

**Solution:**  
1. **Never** manually overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies
2. Restore defaults if accidentally modified:
   ```bash

# From stock CrossOver

   ditto --noextattr --noqtn /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll
   ditto --noextattr --noqtn /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d12.dll /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d12.dll
   ditto --noextattr --noqtn /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/dxgi.dll /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/dxgi.dll
```text
3. Always launch via Gryphline launcher or `./scripts/launch-endfield.sh` to ensure proper working directory

### High Resolution Mode White Screen

**Symptom:**  
Enabling High Resolution Mode in bottle settings results in white screen

**Cause:**  
Known issue with Endfield and High Resolution Mode

**Solution:**  
Leave High Resolution Mode **off** in bottle settings (Advanced Settings → Graphics)

### Black Screen on Later Launches

**Symptom:**  
Game launches correctly first time but shows black screen on subsequent launches

**Cause:**  
Corrupted game registry data (settings/login cache)

**Solution:**  
1. Reset game registry data:
  - Open CrossOver → **Arknights Endfield** → *Run Command* → `regedit`
  - Navigate to and delete:
    - `HKEY_CURRENT_USER\Software\Gryphline\Endfield`
    - `HKEY_CURRENT_USER\Software\Gryphline\sdk_data\...` (entire sdk_data key)
2. Launch game again and log in fresh (settings will reset)

---

## Performance & Stability Issues

### Thermal Throttling & Performance Drops

**Symptom:**  
Performance degrades over time, temperatures reach ~90°C+, frequent stuttering

**Cause:**  
CPU-bound workload with Rosetta 2 translation overhead; unified memory pressure

**Solution:**  
1. **Critical:** Use actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) - **MacBook Air is OFF-LIMITS**
2. Quit background applications before launching (browsers, Discord, heavy apps)
3. Monitor temperatures with `istats` or Activity Monitor
4. If temperatures consistently exceed 95°C:
  - Improve ventilation (use laptop stand)
  - Consider external cooling solution
  - Reduce graphics settings to lower CPU load

### Memory Pressure Freeze (1
