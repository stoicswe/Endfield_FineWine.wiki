# Endfield_FineWine Troubleshooting Guide

This document provides solutions to common issues encountered when running Arknights: Endfield through the patched CrossOver Wine build. For deeper technical details, refer to the [technical documentation](technical.md).

## Table of Contents

- [Setup & Deployment Issues](#setup--deployment-issues)
- [In-Game Graphics Problems](#in-game-graphics-problems)
- [Performance & Stability Issues](#performance--stability-issues)
- [Modding & Injection Issues](#modding--injection-issues)
- [Debugging Procedures](#debugging-procedures)
- [Log Analysis Guidance](#log-analysis-guidance)
- [System Requirements Troubleshooting](#system-requirements-troubleshooting)
- [Integration & Compatibility Issues](#integration--compatibility-issues)
- [Escalation & Support](#escalation--support)

---

## Setup & Deployment Issues

### CrossOver Version Mismatch

**Problem:**  
*"CrossOver.app is version X, expected 26.3"* error during setup.

**Solution:**  
Install CrossOver 26.3 specifically. The patched Wine modules require exact ABI matching with CrossOver 26.3 (Wine 11.0).

**Diagnostic Steps:**  
1. Check your CrossOver version:  
   ```bash
   /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash
2. If not 26.3, download and install the correct version from [CodeWeavers](https://www.codeweavers.com/crossover).

### Damaged Application Bundle

**Problem:**  
*"CrossOver_Endfield_Patch is damaged and can't be opened"* or binaries killed with exit 137.

**Cause:**  
The patched bundle's code signature seal is missing or broken, often after manual edits or failed swap operations.

**Solution:**  
1. Click **Cancel** (not *Move to Trash*) when the warning appears
2. Re-run the swap script to re-seal the bundle:  
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you manually edited files inside the patched app, re-seal it:  
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Verification:**  
Confirm the bundle is properly signed:  
```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

### ACE Driver Error 13

**Problem:**  
ACE anti-cheat fails with "driver error 13" after launch.

**Cause:**  
Patched `ntdll.so`/`ntoskrnl.exe` modules aren't loading correctly, or you launched the stock CrossOver app instead of the patched version.

**Solution:**  
1. Verify you're launching from `/Applications/CrossOver_Endfield_Patch.app`, **not** the stock `CrossOver.app`
2. Check that the swap paths are correct:  
   ```bash
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash
3. Re-run the swap script if modules are missing or incorrect

### CrossOver App Stubs Reported as Damaged

**Problem:**  
Spotlight/Launchpad or direct app stubs in `~/Applications/CrossOver/` show as damaged.

**Cause:**  
CrossOver creates unsigned app stubs that fail macOS Gatekeeper verification.

**Solution:**  
Always launch games through the **CrossOver window interface**, not via:  
- App stubs in `~/Applications/CrossOver/`  
- Spotlight search  
- Launchpad icons  
- Dock items pointing to stubs  

Use the patched CrossOver app directly:  
`/Applications/CrossOver_Endfield_Patch.app`

### GRYPHLINK Not Registered in Bottle Menu

**Problem:**  
CrossOver shows only "Uninstall GRYPHLINK" in the bottle menu, with no launch option.

**Cause:**  
Launcher shortcuts weren't registered with CrossOver's menus (common when installing via command line).

**Solution:**  
Re-register the launcher shortcuts:  
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle's page in CrossOver.

---

## In-Game Graphics Problems

### White/Blank Screen After Game Update

**Problem:**  
Game shows white/blank screen, especially after updates.

**Cause:**  
Game updated to use Vulkan or DirectX 12 renderer, which don't work properly under CrossOver 26.3:  
- DX12 → `vkd3d` fails to compile DXIL/SM6 shaders → "Cannot load DXIL conversion library"  
- Native Vulkan requires newer MoltenVK than CrossOver bundles

**Solution:**  
Force DirectX 11 rendering:  
1. **Recommended:** Use the Gryphline launcher dropdown → "Launch with DirectX 11"  
2. **Alternative:** Launch with `-force-d3d11` flag:  
   ```bash
   ./scripts/launch-endfield.sh

# or

   CXR="/Applications/Cross
