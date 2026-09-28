# Known Issues

Comprehensive list of known issues, workarounds, and resolutions for **Endfield_FineWine** — running *Arknights: Endfield* on Apple Silicon macOS via patched CrossOver Wine.

For general failures not listed here, see [troubleshooting.md](troubleshooting.md). To capture logs for a bug report, see [Debug logging](installation.md#debug-logging) in the installation guide.

---

## Issue Severity Guide

| Severity | Meaning |
|---|---|
| 🔴 **Blocker** | Game will not launch or progress without this |
| 🟡 **Major** | Game runs but with broken features or frequent crashes |
| 🟢 **Minor** | Cosmetic issues, edge cases, or optional features |

---

## 🔴 Blocker Issues

### 1. CrossOver version mismatch

**Symptoms:**
- `CrossOver.app is version X, expected 26.3` error during swap
- Patched app fails to launch with signature errors

**Cause:** The swapped Wine modules must match the build's Wine 11.0 ABI. Only CrossOver 26.3 is supported.

**Resolution:**
```bash

# Install the correct CrossOver version

# Download from https://www.codeweavers.com/crossover

# Version 26.3 specifically required

```text

**Status:** ⚠️ Hard requirement — no workaround available.

---

### 2. Patched bundle signature broken / "damaged and can't be opened"

**Symptoms:**
- macOS reports "CrossOver_Endfield_Patch is damaged and can't be opened"
- Binaries killed with exit code 137 (SIGKILL)
- Happens repeatedly after first failed launch

**Cause:** The patched bundle's ad-hoc signature seal is missing or broken. macOS rejects the bundle and kills every binary inside it. Once a bundle fails its first launch check, macOS tags it with `com.apple.macl` and blocks further edits.

**Resolution:**

**Option A — Re-seal via script (recommended):**
```bash

# Click "Cancel" (NOT "Move to Trash") on the dialog, then:

./scripts/swap-into-crossover.sh

# This re-seals the bundle and moves old copies macOS won't let delete

```javascript

**Option B — Manual re-seal:**
```bash

# If you edited files inside the patched app by hand:

codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app

# Verify before first launch:

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

**Prevention:** Never launch the patched app before verifying its signature. A failed first launch leaves the bundle tagged and read-only.

**Details:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 3. ACE "driver error 13" on launch

**Symptoms:**
- Game launches briefly then force-quits
- ACE anti-cheat reports driver error 13
- No game content loads

**Cause:** The patched `ntdll.so` or `ntoskrnl.exe` modules aren't loading properly. The ACE anti-cheat kernel shim fails its driver initialization check.

**Resolution:**
1. Verify you are launching through the **patched** app (`CrossOver_Endfield_Patch.app`), not stock CrossOver
2. Check the swap paths in `swap-into-crossover.sh` executed correctly
3. Confirm the three patched modules are present:
   ```bash
   ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
   ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll"
   ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash
4. Re-run the swap script if any are missing

**Status:** ✅ Resolvable — the patches are confirmed working when properly deployed.

---

### 4. White / blank screen after game update

**Symptoms:**
- Game launches but shows only white/blank screen
- Most common after downloading a new Endfield update

**Cause:** The game update reset its renderer to **Vulkan** or **DirectX 12**, neither of which works under CrossOver 26.3:
- **DX12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- **Vulkan** → needs a newer MoltenVK than CrossOver ships (see [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer))

**Resolution:**
- **Run the game in DirectX 11** — use the Gryphline launcher's **"Launch with DirectX 11"** (dropdown next to the Start button)
- Or launch with `-force-d3d11`:
  ```bash
  ./scripts/launch-endfield.sh

# GFXARGS override: GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh

```python

**⚠️ Important:** Do **not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

**Background:** [graphics-performance.md](graphics-performance.md)

**Status:** ✅ Resolvable — set renderer to DirectX 11.

---

### 5. `unityplayer.dll` "missing or corrupt" (error 1114)

**Symptoms:**
- Windows error 1114 on launch
- Game fails to initialize

**Cause:** DLL-init failure, usually from one of:
- Swapping graphics DLLs manually (see Issue 4 warning above)
- Launching `Endfield.exe` directly without the launcher's working directory setup
- Corrupted game installation

**Resolution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`
2. Launch via the Gryphline launcher (not direct `Endfield.exe`)
3. If the issue persists, verify the game installation in the launcher

**Status:** ✅ Resolvable — use the launcher and don't modify graphics DLLs.

---

## 🟡 Major Issues

### 6. High Resolution Mode renders white screen

**Symptoms:**
- Game screen appears white when High Resolution Mode is enabled
- Issue #2 reported

**Cause:** High Resolution Mode (192 DPI) is incompatible with the current setup.

**Resolution:** Leave High Resolution Mode **off** in the bottle's Advanced Settings.

**Status:** 🟡 Known limitation — avoid this setting.

---

### 7. Black screen on later launches

**Symptoms:**
- First launch works, subsequent launches show black screen
- Reported in issue #2

**Cause:** The game's registry data retains settings that cause conflicts on restart.

**Resolution:**
Delete the game's registry data and log in again:
```bash

# Via CrossOver → Run Command → regedit

# Delete these keys:

# HKCU\Software\Gryphline\Endfield

# HKCU\Software\Gryphline\sdk_data\...

```text
⚠️ This resets in-game settings and login cache.

**Status:** 🟡 Workaround available — documented in issue #2.

---

### 8. Two copies of the game running

**Symptoms:**
- Game appears to launch twice simultaneously
- "The process cannot access the file…" errors in `Player.log`

**Cause:** A direct `launch-endfield.sh` start plus one from the launcher are fighting over the same files.

**Resolution:** Quit both instances and start only one.

**Status:** 🟡 User error — careful launch management required.

---

### 9. GRYPHLINK not listed in bottle

**Symptoms:**
- CrossOver shows only "Uninstall GRYPHLINK" in the bottle
- Launcher shortcuts not registered with CrossOver's menus
- Seen after installing the launcher from the command line

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menu system.

**Resolution:**
```bash

# Re-register the shortcuts, then reopen the bottle's page:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```text

**Status:** 🟡 Resolvable — re-register menus.

---

### 10. Vulkan mode: black screen after FPS/V-Sync change

**Symptoms:**
- In Vulkan mode, changing FPS or V-Sync causes black screen
- Game keeps running but won't close normally

**Cause:** CrossOver's bundled MoltenVK doesn't survive the game recreating its swapchain.

**Resolution:**
```bash

# Force-kill wineserver:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
Then either:
- Install MoltenVK 1.4.2 or the patched version (see [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer))
- Or play in DirectX 11 mode

**Status:** 🟡 Vulkan is experimental — DirectX 11 is the stable path.

---

### 11. Vulkan mode: GPU hang after teleporting to Snowy Forest

**Symptoms:**
- Logged out with every app closed after teleporting to Snowy Forest
- macOS kills WindowServer
- Issue #22 reported

**Cause:** GPU hang that makes macOS terminate the display server. The patched MoltenVK is meant to fix this.

**Resolution:**
- With stock MoltenVK, play that area in DirectX 11 mode
- Use the patched MoltenVK from `patches/moltenvk` (build with `scripts/build-moltenvk.sh`)

**Status:** 🟡 Experimental — patched MoltenVK addresses this.

---

### 12. Freeze with sound playing on 16 GB Macs

**Symptoms:**
- Game freezes while audio continues playing
- Memory-pressure freeze on machines with 16 GB RAM or less

**Cause:** Memory pressure causes the game thread to stall. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

**Resolution:**
1. Force-quit the game
2. Free memory (quit browsers, Discord, other heavy apps)
3. Relaunch with lower settings
4. Monitor swap usage: `sysctl vm.swapusage`

**Status:** 🟡 Hardware limitation — close other apps before playing.

---

## 🟢 Minor Issues

### 13. Start programs from CrossOver window, not per-program stubs

**Symptoms:**
- Launching from `~/Applications/CrossOver/` stubs fails
- `codesign`: "code has no resources but signature indicates they must be present"

**Cause:** Per-program app stubs created by CrossOver have signatures that don't verify.

**Resolution:** Always start programs from the main CrossOver window, not from Spotlight/Launchpad or per-program stubs.

**Status:** 🟢 Known behavior — use the main CrossOver window.

---

### 14. Rosetta 2 AVX-512 unsupported

**Symptoms:**
- Games probing for AVX-512 may crash with SIGILL
- macOS 15+ added AVX and AVX2, but AVX-512 remains unsupported

**Cause:** Rosetta 2 translates x86_64 to arm64 but does not support AVX-512 instructions.

**Resolution:** Not currently applicable to Endfield, but noted for completeness. CrossOver's `wine` wrapper sets `ROSETTA_ADVERTISE_AVX=1` automatically.

**Status:** 🟢 Not affecting Endfield currently.

---

## Quick Reference: Common Fixes

| Symptom | First thing to try |
|---|---|
| "Damaged and can't be opened" | Re-run `./scripts/swap-into-crossover.sh` |
| White/blank screen | Switch to DirectX 11 in launcher |
| Error 1114 | Restore default DLLs, use launcher |
| Driver error 13 | Verify patched modules loaded |
| Black screen (Vulkan) | Kill wineserver, switch to DX11 |
| Game freeze (16 GB) | Close other apps, lower settings |
| GRYPHLINK missing | Run `cxmenu --bottle "Arknights Endfield" --install` |
| Two copies running | Quit both, start one |

---

## Reporting Issues

If you encounter an issue not listed here:

1. Capture a failure log using:
   ```bash
   ./scripts/01-capture-failure.sh
```bash
2. Open an issue on GitHub with:
  - Your Mac model, macOS version, CrossOver version
  - Relevant log excerpts
  - Steps to reproduce

**How the capture loop was used to find the original failure:** [10-milestone-1-results.md](10-milestone-1-results.md)

---

## Related Documentation

- **[troubleshooting.md](troubleshooting.md)** — General failures and fixes
- **[installation.md](installation.md)** — Setup guide with debug logging
- **[graphics-performance.md](graphics-performance.md)** — Renderer and backend details
- **[13-working-solution.md](13-working-solution.md)** — The complete solution breakdown
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Memory-constrained Macs
- **[08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)** — Risk register
