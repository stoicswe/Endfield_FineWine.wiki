# Known Issues - Troubleshooting Guide

## Overview

This document provides a comprehensive list of known issues encountered when running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine build. Each issue includes detailed symptoms, root causes, and step-by-step solutions to help you get the game running smoothly.

> **Note:** This page complements the main [Troubleshooting Guide](troubleshooting.md) and focuses specifically on the most frequently reported issues with their verified solutions.

## Table of Contents

1. [Setup & Deployment Issues](#setup--deployment-issues)
2. [Graphics & Rendering Problems](#graphics--rendering-problems)
3. [Anti-Cheat & Compatibility Issues](#anti-cheat--compatibility-issues)
4. [Performance & Memory Issues](#performance--memory-issues)
5. [Mod Loading Issues](#mod-loading-issues)
6. [General Troubleshooting Tips](#general-troubleshooting-tips)
7. [Getting Help & Reporting Issues](#getting-help--reporting-issues)

---

## Setup & Deployment Issues

### CrossOver Version Mismatch

**Symptoms:**
- Error: "CrossOver.app is version X, expected 26.3"
- The patched Wine modules won't load properly
- Game fails to launch with anti-cheat errors

**Root Cause:**
The patched Wine modules are built specifically for CrossOver 26.3. Using a different version breaks the ABI compatibility.

**Solution:**
1. Ensure you have **CrossOver 26.3** installed from [codeweavers.com](https://www.codeweavers.com/crossover)
2. If you have a different version, uninstall it and install 26.3
3. Re-run the deployment scripts:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

**Verification:**
After deployment, check that the patched app launches correctly:
```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

---

### Patched App Damage & Signature Issues

**Symptoms:**
- "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly)
- Binaries killed with exit 137
- macOS reports "The app is damaged and can't be opened"

**Root Cause:**
The patched bundle's signature seal is missing or broken, often due to manual file edits.

**Solution:**
1. **Cancel** (not "Move to Trash") when macOS reports damage
2. Re-run the deployment script:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you edited files manually, re-seal the bundle:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Alternative Manual Fix:**
```bash

# If you prefer manual approach

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup original modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

---

### Bottle Configuration Issues

**Symptoms:**
- GRYPHLINK isn't listed in the bottle (CrossOver shows only "Uninstall GRYPHLINK")
- Game installation fails or appears incomplete

**Root Cause:**
The bottle's graphics backend or settings aren't properly configured.

**Solution:**
1. Ensure the bottle is named **"Arknights Endfield"** (exact match)
2. Set graphics backend to **D3DMetal** in bottle settings
3. Enable **DLSS (MetalFX)** and **MSync**
4. Re-register the launcher:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
     --bottle "Arknights Endfield" \
     --install
```bash

---

## Graphics & Rendering Problems

### White/Blank Screen After Game Update

**Symptoms:**
- Game launches but shows a white/blank screen
- Often occurs after an Endfield update
- Game appears to be running but no graphics

**Root Cause:**
Endfield shipped an update that reset its renderer to Vulkan or DirectX 12, neither of which work well under CrossOver 26.3.

**Solution:**
1. **Force DirectX 11** mode:
  - Use the Gryphline launcher's **"Launch with DirectX 11"** option (dropdown next to Start)
  - Or launch with `-force-d3d11`:
     ```bash
     ./scripts/launch-endfield.sh
```python
  - Or manually:
     ```bash
     CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
     "$CXR/bin/wine" --bottle "Arknights Endfield" \
       --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

**Important:**
- Do NOT try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with apple_gptk copies
- Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism

---

### Vulkan Mode Issues

**Symptoms:**
- Screen goes black after changing FPS or V-Sync
- Game keeps running but won't close normally
- WindowServer hangs and you get logged out (teleport to Snowy Forest)

**Root Cause:**
CrossOver's MoltenVK doesn't survive the game recreating its swapchain.

**Solution:**
1. **Force DirectX 11** mode (recommended) OR
2. **Upgrade MoltenVK** to 1.4.2+:
   ```bash

# The swap-into-crossover.sh script downloads 1.4.1 by default

# For 1.4.2+, build the patched MoltenVK from patches/moltenvk

   ./scripts/build-moltenvk.sh
   ./scripts/package.sh
   ./scripts/apply-modules.sh
```bash
3. **Force Vulkan mode** (experimental):
   ```bash
   GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

**Emergency Fix (if stuck in black screen):**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python

---

### Pipeline Cache Corruption

**Symptoms:**
- After updating the patched MoltenVK, bushes/grass render as odd, stretched polygons
- Some visible objects are missing or black
- Game looks visually broken

**Root Cause:**
The game\'s Vulkan pipeline cache (`vulkan_pso_cache.bin`) was compiled under the previous module build. When modules change, the game can reuse entries that no longer match.

**Solution:**
1. **Quit the game**
2. **Delete the pipeline cache:**
   ```bash
   rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
3. **Let the game rebuild** the cache (slower on first launch)

**Note:** This project deliberately does NOT delete the cache automatically to preserve performance on subsequent launches.

---

### Shader Compilation Errors

**Symptoms:**
- Errors like: `VkShaderModule ... 'sampler' attribute parameter is out of bounds: must be between 0 and 15`
- Some pipelines fail to compile

**Root Cause:**
MoltenVK binds descriptors for push-descriptor sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal\'s 16-slot limit.

**Solution:**
- This is an upstream MoltenVK limitation
- Usually affects unused material permutations
- If a visible object is missing or black, this is likely the cause
- **Workaround:** Play with lower graphics settings or disable specific effects that might trigger these shaders

---

## Anti-Cheat & Compatibility Issues

### ACE "Driver Error 13"

**Symptoms:**
- ACE anti-cheat reports "driver error 13"
- Game fails to launch with anti-cheat errors
- ACE-Service64.exe fails to initialize

**Root Cause:**
The patched `ntdll.so`/`ntoskrnl.exe` aren't loading correctly, or the patched app isn't being launched.

**Solution:**
1. **Verify you're launching the patched app**, not stock CrossOver:
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app   # CORRECT

# NOT:

   open /Applications/CrossOver.app
```bash
2. **Check deployment paths** and ensure modules were swapped correctly
3. **Verify the patched app signature**:
   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

---

### UnityPlayer.dll "Missing or Corrupt" (Error 1114)

**Symptoms:**
- Error: "unityplayer.dll is missing or corrupt" (error 1114)
- Game fails to initialize Unity engine

**Root Cause:**
Usually caused by swapping graphics DLLs incorrectly or launching `Endfield.exe` directly without the launcher\'s working directory.

**Solution:**
1. **Restore CrossOver's default graphics DLLs** (if you modified them):
   ```bash

# Restore from stock CrossOver

   cp /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/
```text
2. **Launch via the Gryphline launcher** (recommended)
3. **Use the `-force-d3d11` flag** when launching directly

---

### High Resolution Mode Issues

**Symptoms:**
- White screen when High Resolution Mode is enabled
- Graphics rendering problems

**Solution:**
**Leave High Resolution Mode OFF** ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)). This is a known issue that causes problems with the patched CrossOver build.

---

### Black Screen on Later Launches

**Symptoms:**
- Game launches fine initially, but subsequent launches show a black screen
- Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

**Solution:**
1. **Delete the game\'s registry data** and log in again:
   ```bash

# Using CrossOver's Run Command

   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children "C:/Program Files/GRYPHLINK/Launcher.exe"
   
# Or manually via regedit

# In CrossOver: Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield and ...\Gryphline\sdk_data\...

```bash
2. **Reset in-game settings** by logging out and back into the Gryphline launcher

---

## Performance & Memory Issues

### Memory-Pressure Freeze (16 GB Macs)

**Symptoms:**
- Game freezes with sound still playing
- GPU memory usage collapses from 5+ GB to 0.4 GB
- One game thread at ~100% CPU for 5+ minutes
- No `Player.log` output after area assets finish loading

**Root Cause:**
Memory pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md). Unified memory means the game\'s 5-6 GB GPU allocations compete with everything else for the same 16 GB pool.

**Solution:**
1. **Quit background applications** before launching (browsers, Discord, Creative Cloud, AI assistants)
2. **Force DirectX 11 mode** (reduces GPU memory usage)
3. **Lower graphics settings** first:
  - Texture Quality: Medium or Low
  - Shadow Quality: Very Low
  - Scene Details: Low
  - Vegetation Density: Low
4. **Monitor memory usage**:
   ```bash
   sysctl vm.swapusage                                   # swap used
   memory_pressure | tail -1                             # system-wide free percentage
   top -l 1 -o mem -n 10 -stats command,mem              # biggest memory users
```bash

---

### Thermal Throttling

**Symptoms:**
- Performance drops when MacBook gets hot
- Stuttering, frame drops
- System becomes unresponsive

**Root Cause:**
Apple Silicon chips reach ~90°C under sustained play. MacBook Airs have no active cooling and are **OFF-LIMITS**.

**Solution:**
1. **Use an actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini)
2. **Close background applications** to reduce CPU load
3. **Monitor temperatures**:
   ```bash

# Check system temperature

   sudo powermetrics -n 1 -s 1 | grep "CPU die temperature"
```bash
4. **Take breaks** during extended gameplay sessions

---

## Mod Loading Issues

### XXMI/EFMI Mod Loading Problems

**Symptoms:**
- "Failed to inject d3d11.dll" errors
- Mods don't load or render incorrectly
- Injection race conditions

**Root Cause:**
Complex interaction between XXMI Launcher, EFMI, and CrossOver's graphics backend.

**Solution:**

#### Basic Setup (Working Configuration)

1. **Install XXMI Launcher** in the bottle (requires Wine 9.22+)
2. **Install EFMI** from XXMI Launcher
3. **Set graphics backend to DXMT** (not D3DMetal)
4. **Enable overrides**:
   ```bash
   WINEDLLOVERRIDES="d3d11=n,b;dxgi=n,b;d3dcompiler_47=n,b"
```bash
5. **Delete nvapi64.dll** from EFMI folder (XXMI removes it on deploy)

#### Advanced Configuration (Chain Loading)

For mods to work with CrossOver's D3DMetal backend:
1. **Set backend to D3DMetal** in bottle settings
2. **Apply the mod chain fix** (see [08-patcher-integration-plan.md](08-patcher-integration-plan.md))
3. **Edit EFMI\'s d3dx.ini**:
   ```ini
   [System]
   proxy_d3d11=Z:\Applications\CrossOver_Endfield_Patch.app\Contents\SharedSupport\CrossOver\lib64\apple_gptk\wine\x86_64-windows\d3d11.dll
   load_library_redirect=0
   ; FineWine chain: d3dmetal <hash> <date>
```html

---

### Injection Race Conditions

**Symptoms:**
- Mods load inconsistently
- Sometimes works, sometimes fails
- "Failed to inject d3d11.dll" errors

**Solution:**
1. **Use XXMI\'s "Start method = Shell"** workaround
2. **Enable "Custom Launch → Bypass"** and add EFMI\'s `d3d11.dll` to Inject Libraries
3. **Use the patched app** (not stock CrossOver) for injection

---

## General Troubleshooting Tips

### Debug Logging

**Lightweight Debug (errors only):**
```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

**Full Debug Log (heavy):**
```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

**Custom Wine Debug Channels:**
```bash

# For specific channels (e.g., errors, modules, ntdll)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+seh,+loaddll" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Common Commands

```bash

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Check game registry

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe"

# Force quit stuck processes

CXR="/Applications/C
