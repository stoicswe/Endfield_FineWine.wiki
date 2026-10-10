# Endfield_FineWine Troubleshooting Guide

Comprehensive troubleshooting documentation for running Arknights: Endfield on Apple Silicon Macs through the patched CrossOver Wine build.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Installation and Setup Issues](#installation-and-setup-issues)
3. [Runtime and Performance Problems](#runtime-and-performance-problems)
4. [Graphics and Rendering Issues](#graphics-and-rendering-issues)
5. [Anti-Cheat and Security Issues](#anti-cheat-and-security-issues)
6. [Mod Loading and Compatibility Issues](#mod-loading-and-compatibility-issues)
7. [Diagnostic Procedures and Tools](#diagnostic-procedures-and-tools)
8. [Log Analysis Guidance](#log-analysis-guidance)
9. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
10. [Escalation and Support Contact Information](#escalation-and-support-contact-information)

---

## Introduction

This guide covers common issues encountered when running Arknights: Endfield through the Endfield_FineWine patched CrossOver build, along with their solutions. For deeper technical details, refer to the [technical documentation](technical.md) and [research documents](../project-information/).

Before troubleshooting, ensure you're using the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

---

## Installation and Setup Issues

### CrossOver Version Mismatch

**Symptom:**  
- "CrossOver.app is version X, expected 26.3" error during swap
- Build fails with ABI mismatch errors

**Solution:**  
- Install CrossOver 26.3 specifically from [codeweavers.com](https://www.codeweavers.com/crossover)
- Verify version: `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version`
- Do not use CrossOver 26.2 or 26.4 - the patched modules require exact ABI match

### Damaged Application Bundle

**Symptom:**  
- "CrossOver_Endfield_Patch is damaged and can't be opened" dialog (repeated)
- Binaries killed with exit 137
- Application fails to launch after swap

**Solution:**  
1. Click **Cancel** (not *Move to Trash*) when the dialog appears
2. Re-run the swap script: `./scripts/swap-into-crossover.sh`
3. If you manually edited files inside the patched app, re-seal it:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash
4. Verify the seal: `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`

**Note:** This issue occurs when the ad-hoc signature seal is broken. The swap script re-applies the seal and moves problematic copies to Trash.

### ACE Driver Error 13

**Symptom:**  
- ACE anti-cheat fails with "driver error 13" message
- Game crashes shortly after launcher starts

**Solution:**  
1. Verify you launched the *patched* application (`CrossOver_Endfield_Patch.app`), not the stock CrossOver app
2. Confirm the patched modules are loaded:
   ```bash

# Check if ntdll.so has the Rosetta fixes

   otool -L /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Should show @loader_path/../../../lib64 rpath

```bash
3. Re-run the swap script to ensure proper module replacement:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

### GRYPHLINK Not Registered in Bottle

**Symptom:**  
- CrossOver shows only "Uninstall GRYPHLINK" in the bottle menu
- Launcher shortcuts missing from CrossOver interface

**Solution:**  
Re-register the launcher with CrossOver's menu system:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle's page in CrossOver.

### Per-Program App Stubs Issues

**Symptom:**  
- "damaged" errors when launching from Spotlight/Launchpad
- Application stubs in `~/Applications/CrossOver/` fail to verify

**Solution:**  
Always launch programs from the CrossOver window interface, not from:
- Per-program app stubs in `~/Applications/CrossOver/`
- Spotlight or Launchpad icons
- Dock items created by CrossOver

These stubs have broken signatures that macOS flags as damaged.

---

## Runtime and Performance Problems

### Memory-Pressure Freeze (16GB Macs)

**Symptom:**  
- Game freezes with sound still playing
- High swap usage (>6GB) with near-zero free memory
- Occurs when teleporting to large areas or after extended play
- Common on 16GB Mac configurations

**Solution:**  
1. Force-quit the game: `Cmd+Option+Esc` → Select Endfield → Force Quit
2. Free memory before relaunching:
  - Quit background applications (browsers, Discord, Creative Cloud)
  - Run `purge` in Terminal to clear inactive memory
  - Restart if necessary
3. Prevent recurrence:
  - Quit all non-essential apps before launching
  - Use [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) recommended settings:
    - Graphics Quality: Very Low → Custom
    - Texture Quality: Medium (primary memory lever)
    - Resolution: Match native display or use 70-80% render scale
    - Disable Volumetric Fog/Clouds
    - Set Anisotropic to ×4
  - Enable MSync in bottle settings
  - Use DXMT backend with `-force-d3d11` flag

### High CPU Utilization and Thermal Throttling

**Symptom:**  
- Sustained 90-100°C temperatures
- Performance degradation over time
- Fan running at maximum speed
- Occurs on actively cooled Macs (MacBook Pro, Mac Studio, Mac mini)

**Solution:**  
This is expected behavior due to Rosetta 2 translation overhead:
1. Ensure adequate ventilation - use on hard surface, not soft surfaces
2. Consider external cooling solutions for extended sessions
3. Monitor temperatures with `istats` or `iStat Menus`
4. Take breaks to allow cooling if temperatures approach 100°C
5. Note: Apple Silicon is designed to operate up to 100-105°C before hard throttling

### Two Copies of Game Running

**Symptom:**  
- "The process cannot access the file..." errors in Player.log
- Launch failures or instability
- Multiple Endfield processes visible in Activity Monitor

**Solution:**  
1. Quit all instances of the game:
  - From CrossOver interface
  - Using `Cmd+Option+Esc` to force quit
  - Terminal: `pkill -f Endfield.exe`
2. Launch only one instance:
  - Preferred: Use Gryphline launcher → "Launch with DirectX 11"
  - Alternative: Use `./scripts/launch-endfield.sh`
3. Avoid launching directly from `Endfield.exe` without proper environment

---

## Graphics and Rendering Issues

### White/Blank Screen After Game Update

**Symptom:**  
- Game launches but shows only white/blank screen
- Audio may play but no visuals
- Common after Endfield updates

**Solution:**  
The game has likely reset its renderer to Vulkan or DirectX 12:
1. Launch with DirectX 11 forced:
  - **Preferred:**
