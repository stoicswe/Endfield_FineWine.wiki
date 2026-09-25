# Endfield_FineWine Troubleshooting Guide

This document provides comprehensive troubleshooting steps for common issues encountered when running Arknights: Endfield through the Endfield_FineWine patched CrossOver setup. Follow these steps systematically to diagnose and resolve problems.

## Table of Contents

- [Installation and Setup Issues](#installation-and-setup-issues)
- [Launch and Runtime Problems](#launch-and-runtime-problems)
- [Graphics and Display Issues](#graphics-and-display-issues)
- [Performance and Stability Issues](#performance-and-stability-issues)
- [Anti-Cheat and Security Issues](#anti-cheat-and-security-issues)
- [Debugging and Log Analysis](#debugging-and-log-analysis)
- [System Requirements and Compatibility](#system-requirements-and-compatibility)
- [Escalation and Support](#escalation-and-support)

---

## Installation and Setup Issues

### CrossOver Version Mismatch

**Problem:**  
`"CrossOver.app is version X, expected 26.3"` error during swap process.

**Cause:**  
The patched Wine modules require CrossOver 26.3 specifically due to ABI compatibility.

**Solution:**  
1. Uninstall any existing CrossOver version
2. Download and install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
3. Verify installation: `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version` should show Wine 11.0
4. Re-run `./scripts/swap-into-crossover.sh`

### Damaged Application Error

**Problem:**  
`"CrossOver_Endfield_Patch is damaged and can't be opened"` or binaries killed with exit 137.

**Cause:**  
The patched bundle's code signature seal is missing or broken, often due to:
- Manual file modifications inside the patched app
- Failed re-sealing during swap process
- macOS Gatekeeper quarantine attributes

**Solution:**  
1. **Do not** click "Move to Trash" - click "Cancel" instead
2. Re-run the swap script: `./scripts/swap-into-crossover.sh`
  - This re-seals the bundle with an ad-hoc signature
  - Moves problematic copies to Trash automatically
3. If you manually edited files inside the patched app:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash
4. Remove quarantine attributes:
   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
```bash

### Stub Application Signature Issues

**Problem:**  
Spotlight/Launchpad finds damaged stub apps in `~/Applications/CrossOver/` with errors like `"code has no resources but signature indicates they must be present"`.

**Cause:**  
CrossOver creates per-program app stubs in `~/Applications/CrossOver/` that don't inherit the patched bundle's proper signatures.

**Solution:**  
1. **Always launch from the patched bundle directly:** `/Applications/CrossOver_Endfield_Patch.app`
2. **Never use** the stub apps in `~/Applications/CrossOver/` or Spotlight/Launchpad shortcuts
3. To remove problematic stubs:
   ```bash
   rm -rf ~/Applications/CrossOver/
```bash
4. Launch the game exclusively through the Gryphline launcher inside the patched CrossOver bottle

### GRYPHLINK Not Registered in Bottle

**Problem:**  
CrossOver shows only "Uninstall GRYPHLINK" in the bottle menu instead of the launcher.

**Cause:**  
Launcher shortcuts weren't registered with CrossOver's menus (common when installing via command line).

**Solution:**  
1. Re-register the launcher shortcuts:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash
2. Restart CrossOver_Endfield_Patch.app
3. Verify GRYPHLINK appears in the bottle's application list

### ACE Driver Error 13 Persists

**Problem:**  
ACE "driver error 13" continues to appear after patching.

**Cause:**  
Patched `ntdll.so`/`ntoskrnl.exe` modules aren't loading, or you're launching the stock CrossOver app instead of the patched version.

**Solution:**  
1. Verify you're launching **only** from `/Applications/CrossOver_Endfield_Patch.app` (not stock CrossOver)
2. Check swap paths in the patched app:
   ```bash
   ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/"
```bash
   Should show:
  - `x86_64-unix/ntdll.so` (patched)
  - `x86_64-windows/kernel32.dll` (patched)
  - `x86_64-windows/ntoskrnl.exe` (patched)
3. Confirm you launched the patched app by checking the title bar: it should say "CrossOver_Endfield_Patch"
4. Re-run swap script if modules appear incorrect:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

---

## Launch and Runtime Problems

### Game Fails to Launch (Immediate Exit)

**Problem:**  
Game launches but exits immediately with no error window or only a brief launcher frame.

**Cause:**  
Most commonly the VMProtect/TenProtect protector fault (exception loop in EndfieldBase.dll) before ACE even loads.

**Solution:**  
1. Capture debug logs using: `DEBUG=light ./scripts/launch-endfield.sh`
2. Look for these signatures in the log:
  - `seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268`
  - `err:virtual:virtual_setup_exception stack overflow`
  - Repeated `seh:unwind_exception_handler detected collided unwind` messages
3. If you see this pattern, the protector fault is occurring - proceed to [Protector Fault Solutions](#protector-fault-solutions)
4. If you see `wine: Call from ... to unimplemented function ntoskrnl.exe.<X>, aborting`, proceed to [ACE Kernel API Solutions](#ace-kernel-api-solutions)

### Protector Fault Solutions (EndfieldBase.dll Loop)

**Problem:**  
Game stuck in protector exception loop before ACE loads (signature: repeated execute faults at 0x6CD268 → collided unwind → stack overflow).

**Cause:**  
Rosetta 2 misbehavior with multi-byte NOPs (`0F 1F`) or privileged instructions (`mov cr3`) used by VMProtect/TenProtect.

**Solution:**  
1. Verify the two Rosetta fixes are applied:
   ```bash
   grep -A5 -B5 "0F 1F" "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so" | grep "case 0x1F"
   grep -A5 -B5 "is_privileged_instr" "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
```javascript
2. If missing, reapply patches:
   ```bash
   ./scripts/build-wine.sh all
   ./scripts/swap-into-crossover.sh
```javascript
3. Ensure you're using the patched bundle (not stock CrossOver)
4. As a last resort, manually verify the signal handler fixes are present in the ntdll.so binary

### ACE Kernel API Solutions (ntoskrnl Unimplemented Functions)

**Problem:**  
Game progresses past protector but fails with: `wine: Call from <addr> to unimplemented function ntoskrnl.exe.<name>, aborting`

**Cause:**  
Missing ntoskrnl.exe implementations required by ACE anti-cheat.

**Solution:**  
1. Identify the missing function from the error message (e.g., `PsGetProcessImageFileName`)
2. Verify dw-proton patches are applied:
   ```bash
   ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"
   strings "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe" | grep "<missing_function>"
```javascript
3. If missing functions, rebuild and reapply patches:
   ```bash
   ./scripts/build-wine.sh all
   ./scripts/swap-into-crossover.sh
```javascript
4. Ensure `PROTON_ENABLE_INT3_HACK=1` is set if needed (though the bottle should auto-configure this)
5. Launch with: `PROTON_ENABLE_INT3_HACK=1 ./scripts/launch-endfield.sh`

### Launch via Command Line Issues

**Problem:**  
`unityplayer.dll` "missing or corrupt" (error 1114) when launching Endfield.exe directly.

**Cause:**  
DLL initialization failure from:
- Swapping graphics DLLs incorrectly
- Launching without proper working directory
- Missing launcher environment setup

**Solution:**  
1. **Always prefer** the Gryphline launcher method:
  - Open CrossOver_Endfield_Patch.app
  - Select Arknights Endfield bottle
  - Double-click GRYPHLINK
  - Use dropdown next to Start → "Launch with DirectX 11"
2. If command line is necessary, use the provided script:
   ```bash
   ./scripts/launch-endfield.sh
```bash
3. For manual wine invocation, **always** include:
   ```bash
   --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash
4. Never swap `d3d11/d3d12/dxgi.dll` manually - this breaks unityplayer.dll init
5. If you accidentally swapped graphics DLLs, restore from stock CrossOver:
   ```bash
   cp "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll" \
      "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll"

# Repeat for d3d12.dll and dxgi.dll

```text

### Black Screen on Later Launches

**Problem:**  
Game launches to login screen initially but shows black screen on subsequent launches.

**Cause:**  
Corrupted game registry/settings causing rendering initialization failure.

**Solution:**  
1. Delete game registry data via CrossOver's regedit:
  - Open CrossOver_Endfield_Patch.app
  - Select Arknights Endfield bottle
  - Click "Run Command"
  - Enter: `regedit`
  - Navigate to and delete:
    - `HKEY_CURRENT_USER\Software\Gryphline\Endfield`
    - `HKEY_CURRENT_USER\Software\Gryphline\sdk_data\...` (all subkeys)
2. Alternatively, delete the bottle's user data:
   ```bash
   rm -rf "~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/$USER/Application Data/Gryphline"
```bash
3. Relaunch the game and log in fresh - this resets in-game settings to defaults
4. Immediately set renderer to DirectX 11 in launcher dropdown to prevent reset

### Multiple Game Instances Conflict

**Problem:**  
"The process cannot access the file..." errors in Player.log, or game fails to start properly.

**Cause:**  
Two instances of the game running simultaneously (e.g., launcher + direct launch script) fighting over file locks.

**Solution:**  
1. Force quit all Endfield processes:
   ```bash
   pkill -f Endfield.exe
   pkill -f GRYPHLINK
   pkill -f wineserver
```bash
2. Check for remaining processes:
   ```bash
   ps aux | grep -E "(Endfield|GRYPHLINK|wineserver)"
```bash
3. Launch **only one** method:
  - Either use the Gryphline launcher dropdown → "Launch with DirectX 11"
  - Or run `./scripts/launch-endfield.sh`
  - **Never** use both simultaneously
4. If using launch-endfield.sh, ensure it's not already running in background

---

## Graphics and Display Issues

### White/Blank Screen (Most Common)

**Problem:**  
Game launches but shows only white/blank screen after protector/ACE checks pass.

**Cause:**  
Game reset to Vulkan or DirectX 12 renderer (common after updates), which don't work properly under CrossOver 26.3:
- DX12 → vkd3d fails to compile DXIL/SM6 shaders ("Cannot load DXIL conversion library")
- Native Vulkan → MoltenVK fails due to swapchain issues in older versions

**Solution:**  
1. **Force DirectX 11 renderer** - this is the **single most important fix**:
  - In Gryphline launcher: Click dropdown next to Start → "Launch with DirectX 11"
  - Or launch with: `./scripts/launch-endfield.sh` (includes `-force-d3d11`)
  - Or manually: `"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11`
2. Verify in-game settings persist:
  - After launching via DirectX 11, check in-game graphics settings
  - Ensure it shows "DirectX 11" as the renderer (not Vulkan/DX12)
  - Settings should persist between launches
3. If white screen returns after game update:
  - Repeat step 1 - updates often reset renderer to Vulkan/DX12 default
4. **Do NOT** attempt to fix by overwriting CrossOver's d3d11/d3d12/dxgi.dll with apple_gptk copies - this causes error 1114

### High Resolution Mode
