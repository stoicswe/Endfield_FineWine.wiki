# Known Issues - Troubleshooting Guide

This document covers the most common issues encountered when running Arknights: Endfield on Apple Silicon macOS with the Endfield_FineWine patches. Each issue includes the symptoms, root causes, and step-by-step solutions.

---

## Table of Contents

1. [Setup & Deployment Issues](#setup--deployment-issues)
2. [Graphics & Rendering Issues](#graphics--rendering-issues)
3. [Anti-Cheat & Compatibility Issues](#anticheat--compatibility-issues)
4. [Performance & System Issues](#performance--system-issues)
5. [Modding & Injection Issues](#modding--injection-issues)
6. [Game Update Compatibility Issues](#game-update-compatibility-issues)

---

## Setup & Deployment Issues

### CrossOver Version Mismatch

**Symptoms:**
- Error: "CrossOver.app is version X, expected 26.3"
- The patched Wine modules won't load properly

**Root Cause:**
The patched Wine modules are built for CrossOver 26.3 specifically. Using a different version breaks the ABI compatibility.

**Solution:**
```bash

# Verify your CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# If not 26.3, reinstall CrossOver 26.3 from codeweavers.com

# Then re-run the swap script

./scripts/swap-into-crossover.sh
```text

**Related:** [Installation Guide](installation.md)

---

### Damaged CrossOver Endfield Patch

**Symptoms:**
- "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly)
- Binaries killed with exit 137
- macOS reports "The app is damaged and can't be opened"

**Root Cause:**
The patched bundle's signature seal is missing or broken after manual edits.

**Solution:**
```bash

# Click Cancel (not "Move to Trash") when macOS reports damage

# Then re-run the swap script to re-seal

./scripts/swap-into-crossover.sh

# If you edited files manually, re-seal:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```text

**Related:** [Installation Guide](installation.md)

---

### ACE "Driver Error 13"

**Symptoms:**
- Game crashes with "driver error 13"
- ACE anti-cheat fails to initialize
- Game launches but immediately exits

**Root Cause:**
The patched `ntdll.so`, `kernel32.dll`, or `ntoskrnl.exe` modules aren't loading correctly, or the Rosetta fixes aren't working.

**Solution:**
```bash

# Verify the patched app is running (not stock CrossOver)

open /Applications/CrossOver_Endfield_Patch.app

# Check if the patched modules are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-*/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-*/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-*/ntoskrnl.exe

# If missing, re-run the swap script

./scripts/swap-into-crossover.sh
```text

**Related:** [Technical Architecture](technical.md)

---

## Graphics & Rendering Issues

### White/Blank Screen After Game Update

**Symptoms:**
- Game updates reset renderer to Vulkan/DX12
- White screen or "Cannot load DXIL conversion library" error
- Game appears to launch but shows no graphics

**Root Cause:**
Endfield defaults to Vulkan/DX12, but CrossOver 26.3 has issues with both:
- DX12 → `vkd3d` can't compile DXIL shaders
- Vulkan needs newer MoltenVK than CrossOver ships

**Solution:**
```bash

# Force DirectX 11 via launcher

# In Gryphline launcher: dropdown next to Start → "Launch with DirectX 11"

# Or use launch script:

./scripts/launch-endfield.sh

# Or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Related:** [Graphics Performance](graphics-performance.md)

---

### Black Screen After FPS/V-Sync Changes (Vulkan Mode)

**Symptoms:**
- Screen goes black after changing FPS or V-Sync in Vulkan mode
- Game continues running but window stays black
- Must force-close with wineserver

**Solution:**
```bash

# Force-kill wineserver to recover

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k

# Install newer MoltenVK or use DX11 instead

# For DX11: use -force-d3d11 flag

# For Vulkan: use patched MoltenVK from patches/moltenvk

```text

**Related:** [Graphics Performance](graphics-performance.md)

---

### NVIDIA DLSS Causes Black Screen

**Symptoms:**
- Enabling NVIDIA DLSS in game settings causes complete black screen
- 3D rendering breaks

**Root Cause:**
DLSS requires actual NVIDIA hardware tensor cores, which aren't available through the MetalFX "spoof" in DXMT.

**Solution:**
```bash

# Use supported upscaling methods instead

# In game settings: TAAU or AMD FSR3

# For FSR3:

# In bottle settings: Graphics → DLSS → AMD FSR3

# In game: Image Enhancement → AMD FSR3 → Native AA

# For TAAU:

# In game: Image Enhancement → TAAU

```text

**Related:** [Graphics Performance](graphics-performance.md)

---

## Anti-Cheat & Compatibility Issues

### ACE "Driver Error 13" (Repeated)

**Symptoms:**
- Same as above, but persists after initial attempts

**Root Cause:**
Multiple potential causes:
1. Missing Rosetta fixes
2. Incorrect module swap
3. Environment detection issues

**Solution:**
```bash

# 1. Verify all three patched modules are present

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  if [ ! -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/$f" ]; then
    echo "Missing: $f"
  fi
done

# 2. Re-run swap script with verification

./scripts/swap-into-crossover.sh

# 3. Verify the patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

**Related:** [Technical Architecture](technical.md)

---

### UnityPlayer.dll "Missing or Corrupt" (Error 1114)

**Symptoms:**
- Error 1114: "unityplayer.dll is missing or corrupt"
- Game fails to initialize Unity engine

**Root Cause:**
Usually caused by swapping graphics DLLs incorrectly or launching without proper working directory.

**Solution:**
```bash

# 1. Restore CrossOver's default graphics DLLs

# (if you manually swapped them)

# Check current state:

ls -la ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/drive_c/windows/system32/

# 2. Launch via Gryphline launcher (recommended)

open /Applications/CrossOver_Endfield_Patch.app

# Select "Arknights Endfield" bottle

# Double-click GRYPHLINK

# 3. If launching directly, ensure correct working directory

cd "C:/Program Files/GRYPHLINK/games/Arknights Endfield"

# Then launch Endfield.exe

```text

**Related:** [Installation Guide](installation.md)

---

## Performance & System Issues

### Memory-Pressure Freeze (16GB Macs)

**Symptoms:**
- Game freezes while sound continues playing
- System deep in swap before game starts
- Performance degrades significantly after loading large areas

**Root Cause:**
Unified memory means GPU allocations (5-6 GB) compete with system RAM. With only 16 GB total, memory pressure causes freezes.

**Solution:**
```bash

# 1. Quit background applications before playing

# Browsers, Discord, Creative Cloud, AI assistants

# 2. Use recommended settings for 16GB:

# Graphics Quality: Very Low → Medium

# Texture Quality: Medium (first lever to drop)

# Resolution: 1080p or use 70-80% render scale

# Shadows: Very Low

# Scene Details: Low

# Vegetation Density: Low

# 3. Monitor memory usage:

top -l 1 -o mem -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -o '"(Device Utilization %|In use system memory)"=[0-9]\+'

# 4. If freeze occurs:

# Force-quit Endfield.exe, free memory, relaunch

```text

**Related:** [Performance on 16GB Macs](14-performance-on-16gb-macs.md)

---

### High Temperature & Thermal Throttling

**Symptoms:**
- MacBook Pro reaches ~90°C under sustained play
- Performance drops, stuttering occurs
- Air-cooled MacBook Air is not recommended

**Root Cause:**
Rosetta 2 JIT translation overhead + Unity IL2CPP main thread pegs at ~100% CPU.

**Solution:**
```bash

# 1. Use actively cooled Mac (MacBook Pro, Mac Studio, Mac mini)

# MacBook Air is OFF-LIMITS

# 2. Close background applications

# Reduce CPU load from other processes

# 3. Monitor temperatures:

# iStat Menus or similar temperature monitoring app

# 4. Accept thermal throttling as normal for this workload

# Apple Silicon designed to operate up to 100-105°C

```text

**Related:** [Hardware Specs & Performance](performance.md)

---

## Modding & Injection Issues

### XXMI/EFMI Mods Won't Load

**Symptoms:**
- Mods don't appear in game
- "d3d11.dll is missing expected entry point" error
- Injection fails

**Root Cause:**
Module-name collision between Wine builtin and mod DLL, or incorrect backend configuration.

**Solution:**
```bash

# 1. Ensure correct backend for modding

# For DXMT (recommended for modding):

# Bottle → Advanced Settings → Graphics → DXMT

# Or set via env var:

export CX_GRAPHICS_BACKEND=dxmt

# 2. Apply mod chain (EFMI integration)

# This makes the game load CrossOver's backend d3d11.dll instead of wined3d

# See mod-injection/08-patcher-integration-plan.md for details

# 3. Check injection logs

# Look at EFMI/d3d11_log.txt for "Proxy loading active, Forcing load_library_redirect=0"

# 4. Verify mod loader is working

# Check that XXMI Launcher shows mods in the list

```text

**Related:** [Mod Injection Research](mod-injection/README.md)

---

### 3DMigoto Injection Race Condition

**Symptoms:**
- Mods load inconsistently
- Sometimes works, sometimes fails
- Error: "Failed to inject d3d11.dll"

**Root Cause:**
Game launches before mod DLL is injected into process.

**Solution:**
```bash

# 1. Use XXMI's Custom Launch → Bypass mode

# In XXMI Launcher: Custom Launch → Bypass

# Inject Libraries: add EFMI/d3d11.dll

# 2. Or use the documented workaround:

# In XXMI Launcher: Start method = Shell

# This gives time for injection before game starts

# 3. For manual injection:

# Launch game suspended, then inject

sudo lsof -ti:$(ps aux | grep 'Endfield.exe' | grep -v grep | cut -d' ' -f1) | xargs kill -STOP

# Inject d3d11.dll

sudo lsof -ti:$(ps aux | grep 'Endfield.exe' | grep -v grep | cut -d' ' -f1) | xargs kill -CONT
```bash

**Related:** [XXMI EFMI Mod Loading](mod-injection/01-xxmi-efmi-mod-loading.md)

---

## Game Update Compatibility Issues

### Game Update Resets Renderer

**Symptoms:**
- Game update resets graphics renderer to Vulkan/DX12
- White screen returns after update
- DX11 settings no longer work

**Root Cause:**
Game updates can change the renderer selection logic, overriding previous DX11 settings.

**Solution:**
```bash

# 1. Check current renderer settings

# In game: Graphics → Rendering → Renderer

# Should show "DirectX 11"

# 2. Force DX11 via launcher every time

# Gryphline launcher: dropdown next to Start → "Launch with DirectX 11"

# 3. Update bottle settings if needed

# CrossOver → Arknights Endfield → Advanced Settings → Graphics

# Ensure DXMT or D3DMetal is selected

# 4. Clear game settings if needed

# In CrossOver → Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield

# And: HKCU\Software\Gryphline\sdk_data\...

# Then log in again

```text

**Related:** [Troubleshooting](troubleshooting.md)

---

### Incompatible Game Version

**Symptoms:**
- Game version mismatch with patches
- New features break existing setup
- ACE updates change detection logic

**Root Cause:**
Patches are version-specific and may not work with newer game versions.

**Solution:**
```bash

# 1. Check game version

# In game: Settings → About → Version

# 2. Update patches if available

# Check releases page for newer patcher versions

# https://github.com/stoicswe/Endfield_FineWine/releases

# 3. Test with known working version

# Some users report success with specific game versions

# Try version 1.5.3 (as mentioned in docs)

# 4. Document version for reproducibility

# Record game version in troubleshooting logs

```text

**Related:** [Technical Architecture](technical.md)

---

## Advanced Troubleshooting

### Debug Logging Setup

**Symptoms:**
- Hard to diagnose complex issues
- Need detailed logs for bug reports

**Solution:**
```bash

# Light debug logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# For direct wine calls:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 --debugmsg err+all
```bash

**Related:** [Installation Guide](installation.md)

---

### System Information Capture

**Symptoms:**
- Hard to reproduce issues
- Need system specs for bug reports

**Solution:**
```bash

# Create debug directory

mkdir -p ~/endfield-debug/$(date +%Y%m%d-%H%M%S)

# Capture system info

echo "=== System Info ===" > ~/endfield-debug/$(date +%Y%m%d-%H%M%S)/system.txt
uname -a >> ~/endfield-debug/$(date +%Y%m%d-%H%M%S)/system.txt
sw_vers >> ~/endfield-debug/$(date +%Y%m%d-%H%M%S)/system.txt
sysctl hw.ncpu >> ~/endfield-debug/$(date +%Y%m%d-%H%M%S)/system.txt

# Capture CrossOver version

echo "=== CrossOver Info ===" >> ~/endfield-debug/$(date +%Y%m%d-%H%M%S)/system.txt
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString >> ~/endfield-debug/$(date +%Y%m%d-%H%M%S)/system.txt

# Capture game info

echo "=== Game Info ===" >> ~/endfield-debug/$(date +%Y%m%d-%H%M%S)/system.txt

# Add game version, settings, etc.

```bash

**Related:** [Installation Guide](installation.md)

---

## Getting Help & Community Support

### When to File an Issue

File an issue if you encounter:
- Persistent crashes after trying all solutions
- New problems not covered in this guide
- Issues with specific hardware configurations
- Problems with game updates

### Information to Include in Bug Reports

When reporting issues, always include:
1. System information (macOS version, hardware)
2. CrossOver version and Wine build
3. Game version
4. Error messages and logs
5. Steps to reproduce
6. What you\'ve already tried

**Related:** [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Quick Reference

### Common Commands

```bash

# Launch game with DX11 (recommended)

./scripts/launch-endfield.sh

# Full debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Check system resources

top -l 1 -o mem -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -o '"(Device Utilization %|In use system memory)"=[0-9]\+'

# Force-kill wineserver

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bott
