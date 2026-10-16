# Endfield_FineWine Troubleshooting Guide

This document provides solutions to common issues encountered when running Arknights: Endfield through the patched CrossOver Wine build. For deeper engineering details, refer to the research documentation in [`docs/`](README.md#subsystem-research-engineering-reference).

## Table of Contents

- [Setup & Deployment Issues](#setup--deployment-issues)
- [Launcher Problems](#launcher-problems)
- [ACE Anti-Cheat Issues](#ace-anti-cheat-issues)
- [In-Game Graphics Problems](#in-game-graphics-problems)
- [Performance & Stability Issues](#performance--stability-issues)
- [Mod Injection Problems](#mod-injection-problems)
- [Diagnostic Tools & Procedures](#diagnostic-tools--procedures)
- [Log Analysis Guidance](#log-analysis-guidance)
- [System Requirements Troubleshooting](#system-requirements-troubleshooting)
- [Escalation & Support](#escalation--support)

---

## Setup & Deployment Issues

### CrossOver Version Mismatch

**Problem:**  
`"CrossOver.app is version X, expected 26.3"` error during setup.

**Solution:**  
Install CrossOver 26.3 specifically from [codeweavers.com](https://www.codeweavers.com/crossover). The patched Wine modules require exact ABI matching with CrossOver 26.3.

**Verification:**  
```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should output: wine-11.0 (CrossOver 26.3.0)

```bash

### Damaged Application Error

**Problem:**  
`"CrossOver_Endfield_Patch is damaged and can't be opened"` or binaries killed with exit 137.

**Root Cause:**  
The patched bundle's code signature seal is missing or broken, typically after manual file edits or failed re-sealing.

**Solution:**  
1. Click **Cancel** (not *Move to Trash*) when the error appears
2. Re-run the swap script to re-seal the bundle:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you manually edited files inside the patched app, re-seal it:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Prevention:**  
Never launch the patched app before verifying the seal with:
```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE Driver Error 13

**Problem:**  
ACE reports "driver error 13" during initialization.

**Root Cause:**  
Patched `ntdll.so`/`ntoskrnl.exe` modules aren't loading, or you launched the stock CrossOver app instead of the patched version.

**Solution:**  
1. Verify you're launching `/Applications/CrossOver_Endfield_Patch.app`, not the stock CrossOver app
2. Confirm the swap was successful by checking for patched modules:
   ```bash
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash
3. Re-run the swap script if modules appear to be stock versions:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

### Launcher Chromium Renderer Crash

**Problem:**  
Gryphline launcher opens and immediately closes when started from the CrossOver app's bottle *Start* button.

**Root Cause:**  
The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the CrossOver GUI launch path due to shared memory allocation issues in Chromium under Wine.

**Solution:**  
**Do not use the CrossOver GUI's Start button.** Instead:
1. Use the double-clickable **`Arknights Endfield.app`** launcher created next to the patched app
2. Or launch directly using: `scripts/launch-endfield.sh`

**Verification:**  
The direct wine path (`wine --cx-app`) bypasses the Chromium renderer crash:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### ACE-CORE Driver Initialization Failure (Late 2026 Update)

**Problem:**  
Game stops launching after late-2026 update; log ends with `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`.

**Root Cause:**  
Game replaced `ACE-BASE.sys` with new `ACE-CORE*.sys` driver that aborts during `DriverEntry` when return address bits indicate user space (Wine/emulator).

**Solution:**  
Apply the `ace-core/0001–0014` patches which:
1. Set kernel return-address bits so ACE-CORE's entry check passes
2. Add required `lsass.exe` stub

**Implementation:**  
These patches are included in the `stage2-dwproton/ace-core/` directory. Ensure your build includes them:
```bash
./scripts/build-wine.sh all  # Includes ace-core patches
```bash

### ACE-CORE Watchdog Timeout (Harmless)

**Problem:**  
Game runs but log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and ACE-CORE services report `STOPPED`, exit code `1067`.

**Root Cause:**  
Harmless background watchdog timeout. `65636154` decodes to `"Tace"`; ACE-CORE arms process/thread/image callbacks (stubs in Wine) and waits 1s for events, then bug-checks `ExitProcess()`-ing its `winedevice` host.

**Solution:**  
**No action required.** The user-mode ACE process remains connected and functional:
- Gameplay is unaffected
- Only the kernel-component watchdog thread exits
- This is expected behavior with current patches

### Intermittent Launcher Crashes with Leftover Processes

**Problem:**  
Launcher opens inconsistently, then crashes leaving `winedevice`/`.exe` processes behind.

**Root Cause:**  
Rosetta/ACE timing path interacting with MSync, especially with D3DMetal backend.

**Solution:**  
1. Force-quit leftover Wine processes:
   ```bash
   pkill -f "Endfield.exe\|wineserver\|wine"
```bash
2. Re-create bottle with MSync disabled:
   ```bash
   MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
3. If issue started after switching to DXMT, test D3DMetal fallback:
   ```bash
   BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### Incorrect Program Stub Usage

**Problem:**  
Various instability issues when launching from per-program app stubs in `~/Applications/CrossOver/`.

**Root Cause:**  
Those stubs have invalid signatures (`codesign`: "code has no resources but signature indicates they must be present"), causing macOS to report them as damaged.

**Solution:**  
**Always start programs from the CrossOver window**, not from:
- `~/Applications/CrossOver/` stubs
- Spotlight/Launchpad icons
- Dock items

Use the CrossOver GUI or the direct launcher scripts instead.

### Missing GRYPHLINK in Bottle Menu

**Problem:**  
CrossOver shows only "Uninstall GRYPHLINK" in the bottle menu; launcher shortcuts not registered.

**Root Cause:**  
Launcher's shortcuts weren't registered with CrossOver's menus (typically after command-line installation).

**Solution:**  
Re-register the launcher shortcuts:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle's page in CrossOver.

---

## Launcher Problems

### Direct Game Launch Bypass

**Problem:**  
Want to skip the Gryphline launcher entirely and launch game directly.

**Solution:**  
Use the provided launch script:
```bash
./scripts/launch-endfield.sh
```bash
Or invoke wine directly with required parameters:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Launcher Target Modification

**Problem:**  
Want the double-clickable launcher to start the game instead of the launcher.

**Solution:**  
Recreate the launcher with game target:
```bash
./scripts/make-launcher-app.sh --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" --gfxargs "-force-d3d11"
```bash

---

## ACE Anti-Cheat Issues

### Driver Signature Verification Problems

**Problem:**  
ACE fails to load due to signature verification issues with Wine graphics drivers.

**Root Cause:**  
ACE checks driver signatures and fails on Wine's `winemac.drv`.

**Solution:**  
While not required for basic functionality, you can try:
1. Enable Wine export hiding (may help with detection):
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y
```javascript
2. Set Windows version to 10/11 via winecfg:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg

# Go to Applications tab → Windows Version → Windows 10 or 11

```bash

**Note:** These are experimental and may not resolve all ACE issues. The core solution is the patched Wine modules.

### Service Connection Timeouts

**Problem:**  
ACE reports "Unable to connect to ACE service" `(1-1705-0)` during extended debugging.

**Root Cause:**  
Debugging tools (like single-step tracers) slow down execution, triggering ACE's service connection timeout.

**Solution:**  
Avoid invasive debugging during ACE initialization. For troubleshooting:
1. Use standard logging first: `DEBUG=light ./scripts/launch-endfield.sh`
2. Only enable verbose debugging if basic logs don't reveal the issue
3. Never use single-step tracing during ACE service handshake

---

## In-Game Graphics Problems

### White/Blank Screen After Game Update

**Problem:**  
Game shows white/blank screen, especially after updates.

**Root Cause:**  
Game reset renderer to Vulkan or DirectX 12, which don't work well under CrossOver 26.3:
- DX12 → `vkd3d` fails to compile DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- Native Vulkan → MoltenVK issues with swapchain recreation

**Solution:**  
**Force DirectX 11 mode:**
1. In Gryphline launcher: Click dropdown next to Start → "Launch with DirectX 11"
2. Or add launch flag: `-force-d3d11` (handled by `scripts/launch-endfield.sh`)
3. Verify in-game settings persist: Graphics → DirectX 11

**Critical:** Do **not** try to fix by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies - this breaks `unityplayer.dll` init (error 1114).

### Vulkan Mode: Black Screen After FPS/V-Sync Change

**Problem:**  
Screen goes black after changing FPS or V-Sync in Vulkan mode; game unresponsive.

**Root Cause:**  
CrossOver's MoltenVK doesn't survive swapchain recreation (KhronosGroup/MoltenVK#2722).

**Solution:**  
1. Force-quit the game:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
2. **Either:**
  - Install MoltenVK 1.4.2 or newer (default in `swap-into-crossover.sh`)
  - Use the patched MoltenVK from `patches/moltenvk`
  - **Recommended:** Switch to DirectX 11 mode (`-force-d3d11`)

### Vulkan Mode: Logged Out After Snowy Forest Teleport

**Problem:**  
GPU hang when teleporting to Snowy Forest, causing WindowServer crash and logout.

**Root Cause:**  
Known issue with stock MoltenVK in certain areas (#22).

**Solution:**  
1. **Use patched MoltenVK** (included
