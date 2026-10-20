# Troubleshooting — Endfield_FineWine

This document covers common issues, diagnostic steps, and solutions for running **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver build.

---

## Table of Contents

1. [Setup & Deployment Issues](#setup--deployment-issues)
2. [In-Game Graphics Problems](#in-game-graphics-problems)
3. [General Runtime Issues](#general-runtime-issues)
4. [Debugging & Log Analysis](#debugging--log-analysis)
5. [System Requirements](#system-requirements)
6. [Integration & Compatibility](#integration--compatibility)
7. [Support & Escalation](#support--escalation)

---

## Setup & Deployment Issues

### "CrossOver.app is version X, expected 26.3"

**Problem:** The swap script requires CrossOver 26.3 to match the Wine ABI.

**Solution:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). The patched Wine modules are built for this specific version.

---

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is broken or missing.

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If you edited files manually, re-seal with:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Verification:** Run `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`

---

### ACE "driver error 13" persists

**Problem:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading correctly.

**Solution:**
1. Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not stock CrossOver
2. Check that the three module swaps succeeded:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`

---

### Gryphline launcher crashes immediately

**Problem:** The launcher's Chromium/QtWebEngine renderer crashes when started from CrossOver's GUI.

**Solution:** Use the double-clickable `Arknights Endfield.app` launcher alias created next to the patched app. This uses the direct `wine --cx-app` path which stays up.

To start the game directly (once installed):
```bash
./scripts/launch-endfield.sh
```bash

---

### Game stopped launching after update — `err:ntoskrnl:KeBugCheckEx 65636157`

**Problem:** Game update replaced `ACE-BASE.sys` with new `ACE-CORE*.sys` driver.

**Solution:** This is fixed by the `ace-core/0001-0014` patches. Ensure you're using FineWine 1.2.3 or later.

**Diagnostic:** Capture failure log with:
```bash
WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/01-capture-failure.sh
```bash

---

### ACE-CORE services report STOPPED, exit code 1067

**Problem:** `KeBugCheckEx 65636154` ("Tace") — harmless for gameplay.

**Solution:** This is cosmetic. The kernel component isn't running but the user-mode ACE process stays connected. Gameplay is unaffected.

---

### Launcher opens inconsistently, leaves zombie processes

**Problem:** Rosetta/ACE timing path interacting with MSync.

**Solution:**
1. Force-quit leftover Wine processes
2. Re-apply bottle with MSync disabled:
   ```bash
   MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

---

### GRYPHLINK not listed in bottle

**Problem:** Launcher shortcuts weren't registered with CrossOver's menus.

**Solution:** Re-register them:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

---

## In-Game Graphics Problems

### DXMT: DLSS causes black screen

**Problem:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug.

**Solution:** Use **TAAU** or **AMD FSR3** instead.

For DLSS support, use DXMT with the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).

---

### White/blank screen after game update

**Problem:** Game reset renderer to Vulkan or DirectX 12.

**Solution:** Run in DirectX 11:
- Use launcher's **Launch with DirectX 11** dropdown
- Or add `-force-d3d11` flag

---

### Vulkan mode: black screen after FPS/V-Sync change

**Problem:** CrossOver's MoltenVK doesn't survive swapchain recreation.

**Solution:** Stop with:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

Then use TAAU/FSR3 or upgrade MoltenVK.

---

### Vulkan mode: black screen in Snowy Forest

**Problem:** GPU hang causing macOS to kill WindowServer.

**Solution:** Use DirectX 11 mode. The patched MoltenVK fixes this, but DX11 is more stable.

---

### Vulkan mode: corrupted rendering after MoltenVK update

**Problem:** Stale pipeline cache from previous module build.

**Solution:** Delete the cache:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

---

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Problem:** DLL-init failure from swapping graphics DLLs.

**Solution:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll` and launch via Gryphline launcher.

---

### High Resolution Mode renders white screen

**Problem:** Known issue with bottle setting.

**Solution:** Leave High Resolution Mode off.

---

### Black screen on later launches

**Problem:** Game reset its renderer settings.

**Solution:** Reset registry data:
- Delete `HKCU\Software\Gryphline\Endfield` and related keys via CrossOver → *Run Command* → `regedit`
- Log in again

---

## General Runtime Issues

### Two copies of the game running

**Problem:** They fight over the same files.

**Solution:** Quit both instances and start one.

---

### Freeze with sound playing on 16 GB Mac

**Problem:** Memory-pressure freeze.

**Solution:** Force-quit, free memory, relaunch. See [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md).

---

## Debugging & Log Analysis

### Capturing Failure Logs

Use the provided script:
```bash
./scripts/01-capture-failure.sh
```bash

For custom channels:
```bash
WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/01-capture-failure.sh
```python

### Key Log Channels

| Channel | Purpose |
|---------|---------|
| `+ntoskrnl` | Kernel driver initialization |
| `+module` | DLL loading and imports |
| `+loaddll` | Module load order |
| `+seh` | Exception handling |
| `+process` | Process creation |

### Log Analysis Guidance

Look for:
- `KeBugCheckEx` codes (e.g., `0x65636157`, `0x65636154`)
- `unimplemented function` errors
- `collided unwind` loops
- `stack overflow` messages

---

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series) |
| **macOS** | 15 (Sequoia) or newer |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | 26.3 licensed version |
| **Disk Space** | ~5 GB for build tree |

### MacBook Air Limitation

**Not supported** — no active cooling. Expect severe thermal throttling.

---

## Integration & Compatibility

### Mod Injection Issues

If using EFMI/XXMI mods:
1. Ensure DXMT backend with `-force-d3d11`
2. Check `EFMI/d3d11_log.txt` for "Proxy loading active"
3. Verify `d3d11.dll` chain resolves to CrossOver's backend

### GPTK4 Installation

Mount Apple's "Evaluation environment for Windows games" DMG and use:
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

---

## Support & Escalation

### When to Open an Issue

- Game fails to launch with clear error messages
- Patches don't apply cleanly
- Performance issues on supported hardware
- Mod injection problems

### Information to Include

1. Hardware specs (chip, RAM)
2. macOS version
3. CrossOver version
4. FineWine version
5. Full debug log (`CX_LOG=1` output)
6. Steps to reproduce

### Contact Points

- **GitHub Issues:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Documentation:** [docs/](docs/)
- **Discord:** Check project README for community links

---

## Quick Reference: Common Fixes

| Issue | Quick Fix |
|-------|-----------|
| Damaged app | Re-run `swap-into-crossover.sh` |
| Black screen | Use `-force-d3d11` |
| DLSS broken | Use TAAU/FSR3 |
| Memory freeze | Close other apps, monitor swap |
| Launcher crash | Use `Arknights Endfield.app` alias |
| ACE error 13 | Verify patched app, check ntoskrnl |
