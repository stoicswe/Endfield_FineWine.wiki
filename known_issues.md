# Known Issues

Comprehensive reference of all known issues, workarounds, and resolutions for **Arknights: Endfield** running on Apple Silicon macOS through the patched CrossOver Wine. This page is maintained as the definitive troubleshooting reference.

> **Last updated:** Issues documented through the 2026-09-23 working release. For the quickest fixes, see [Quick Start](#quick-start-issues) below.

---

## Table of Contents

1. [Quick Start Issues](#quick-start-issues)
2. [Setup & Deployment Issues](#setup--deployment-issues)
3. [Anti-Cheat & Launch Issues](#anti-cheat--launch-issues)
4. [Graphics & Rendering Issues](#graphics--rendering-issues)
5. [Performance Issues](#performance-issues)
6. [Game Update Issues](#game-update-issues)
7. [Known Unresolved Issues](#known-unresolved-issues)

---

## Quick Start Issues

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Symptoms:** The patched app fails to launch with a repeated "damaged" dialog, or binaries are killed with exit code 137.

**Cause:** The patched bundle's code signature is missing or broken. This commonly happens when:
- The bundle was launched before verification completed
- Files inside the patched app were edited by hand
- The bundle carries a `com.apple.provenance` xattr from a Gatekeeper-checked source

**Solution:**
```bash

# Re-seal the bundle (recommended)

./scripts/swap-into-crossover.sh

# Or manually re-sign

codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app

# Verify before launching

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```python

**⚠️ Important:** Click **Cancel** (not *Move to Trash*) when the dialog appears, then re-run the swap script. Deleting the bundle can leave it in a state where macOS blocks further edits.

**Related:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### "CrossOver.app is version X, expected 26.3"

**Symptoms:** The swap script or patcher refuses to proceed because the installed CrossOver version doesn't match.

**Cause:** The patched modules must match the Wine ABI of the installed CrossOver. This project targets **CrossOver 26.3** specifically.

**Solution:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). Do not use other versions.

---

### ACE "driver error 13" comes back

**Symptoms:** The game launches briefly then fails with ACE driver error 13.

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` modules aren't loading properly, or the wrong CrossOver app was launched.

**Solution:**
1. Verify you launched **`CrossOver_Endfield_Patch.app`** (not the stock CrossOver)
2. Check the swap paths in `./scripts/swap-into-crossover.sh`
3. Re-run the swap script to ensure all three patched modules are in place:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`

**Related:** [13-working-solution.md](13-working-solution.md)

---

## Setup & Deployment Issues

### Start programs from the CrossOver window, not per-program app stubs

**Symptoms:** Clicking a game shortcut from `~/Applications/CrossOver/` or Launchpad results in "damaged app" errors.

**Cause:** CrossOver creates per-program app stubs in `~/Applications/CrossOver/` whose signatures don't verify with macOS. The `codesign` error is: "code has no resources but signature indicates they must be present."

**Solution:** Always start programs from the main **CrossOver** window, not from the per-program stubs.

---

### GRYPHLINK isn't listed in the bottle

**Symptoms:** CrossOver shows only "Uninstall GRYPHLINK" instead of the launcher in the bottle's program list.

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus. This commonly occurs after installing the launcher from the command line.

**Solution:** Re-register the shortcuts, then reopen the bottle's page:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

---

### Manual swap fails or modules don't load

**Symptoms:** After manually swapping modules, the game fails to launch or graphics fall back to software rendering.

**Cause:** Missing `LC_RPATH` on the swapped `ntdll.so`. CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Without the correct rpath, `cxcompatdb.so` fails to load silently.

**Solution:** The swap script handles this automatically, but manually you must:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

**Symptom of this failure:** `d3d11: failed to create device and context (80004005)` and fallback to Vulkan.

**Related:** [13-working-solution.md → The 2026-07-16 regression](13-working-solution.md#the-2026-07-16- regression)

---

## Anti-Cheat & Launch Issues

### White / blank screen after a game update (very common)

**Symptoms:** After a game update, the screen goes white or blank at the login screen or during loading.

**Cause:** The game update resets its renderer to **Vulkan** or **DirectX 12**, neither of which works well under CrossOver 26.3:
- **DX12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → "Cannot load DXIL conversion library"
- **Vulkan** → Requires a newer MoltenVK than CrossOver ships by default

**Solution:** Run the game in **DirectX 11** mode:
- Use the Gryphline launcher's **"Launch with DirectX 11"** (dropdown next to Start button)
- Or launch with `-force-d3d11` flag

**⚠️ Important:** Do **not** fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).

**Related:** [graphics-performance.md](graphics-performance.md)

---

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Symptoms:** Windows error 1114 when launching the game.

**Cause:** A DLL-init failure, usually from:
- Swapping graphics DLLs (see white screen fix above)
- Launching `Endfield.exe` directly without the launcher's working directory

**Solution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`
2. Launch via the Gryphline launcher, not directly

---

### Black screen on later launches

**Symptoms:** After a successful launch, subsequent launches show a black screen.

**Cause:** Reported in [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2). The game's registry data becomes corrupted.

**Solution:** Delete the game's registry data and log in again:
```bash

# Via CrossOver → Run Command → regedit

# Delete (or rename) these keys:

# HKCU\Software\Gryphline\Endfield

# HKCU\Software\Gryphline\sdk_data\...

```text

**Note:** This resets in-game settings and login cache.

---

### High Resolution Mode renders a white screen

**Symptoms:** Enabling High Resolution Mode in the bottle's Advanced Settings causes a white screen.

**Cause:** Known issue documented in [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

**Solution:** Leave High Resolution Mode **off**.

---

## Graphics & Rendering Issues

### Vulkan mode: black screen after FPS or V-Sync change

**Symptoms:** In Vulkan mode, changing FPS or V-Sync settings causes the screen to go black. The game keeps running but won't close normally.

**Cause:** CrossOver's bundled MoltenVK doesn't survive the game recreating its swapchain.

**Solution:**
```bash

# Force-close the game

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arkinsights Endfield"
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

Then either:
- Install **MoltenVK 1.4.2** or the patched version (see [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer))
- Or play in **DirectX 11** mode

**Related:** [graphics-performance.md → Experimental Vulkan renderer](graphics-performance.md#experimental-the-vulkan-renderer)

---

### Vulkan mode: logged out after teleporting to Snowy Forest

**Symptoms:** In Vulkan mode, teleporting to Snowy Forest causes a GPU hang that makes macOS kill WindowServer, logging out all apps.

**Cause:** Documented in [issue #22](https://github.com/stoicswe/Endfield_FineWine/issues/22). The stock MoltenVK has issues with this area.

**Solution:**
- Use the **patched MoltenVK** from `patches/moltenvk` (ported from mary-ext's fork)
- Or play that area in **DirectX 11** mode

**Related:** [graphics-performance.md](graphics-performance.md)

---

### Two copies of the game running

**Symptoms:** Two instances of the game run simultaneously, causing file access errors.

**Cause:** Starting the game both via a direct `launch-endfield.sh` script and from the launcher.

**Solution:** Quit both instances and start only one. The error message is: "The process cannot access the file…" in `Player.log`.

---

## Performance Issues

### Freeze with sound still playing on a 16 GB Mac

**Symptoms:** The game freezes while sound continues playing. Common on Macs with 16 GB unified memory.

**Cause:** Memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md). The Unity main thread spins waiting for memory that never arrives.

**Solution:**
1. Force-quit `Endfield.exe`
2. Free memory by closing background applications (browsers, chat apps, etc.)
3. Relaunch the game

**Early warning sign:** Swap climbing past ~6 GB with free memory near zero.

**Related:** [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

---

### MacBook Air thermal throttling

**Symptoms:** Severe stuttering, freezes, and stalls on MacBook Air.

**Cause:** MacBook Air has no active cooling. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling.

**Solution:** **MacBook Air is not supported.** An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

**Related:** [performance.md](performance.md)

---

### CPU maxed out at 100%

**Symptoms:** One CPU core at 100% sustained during gameplay.

**Cause:** This is **normal**. Rosetta 2 JIT translation overhead combined with Unity IL2CPP's single-threaded render dispatch pegs at least one core.

**Solution:** No fix needed — this is expected behavior. Close background applications to free up memory bandwidth.

**Related:** [performance.md](performance.md)

---

## Game Update Issues

### Game updates reset the renderer

**Symptoms:** After a game update, the white screen returns even though it was working before.

**Cause:** Endfield updates reset the renderer to Vulkan or DirectX 12.

**Solution:** Re-select **DirectX 11** in the launcher or in-game graphics settings. The setting persists in `Software\Gryphline\Endfield` registry.

**Related:** [13-working-solution.md → Operational notes](13-working-solution.md#operational-notes)

---

### Game updates break the anti-cheat patches

**Symptoms:** After a game update, the game fails to launch past ACE.

**Cause:** Endfield's ACE behavior changes with updates. The late-January-2026 update broke the game on GE-Proton while it kept working on dw-proton.

**Solution:**
1. Ensure you're using the latest FineWine Patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Check the [troubleshooting.md](troubleshooting.md) for the specific error
3. Capture logs with `scripts/01-capture-failure.sh` and open an issue

---

## Known Unresolved Issues

### ACE thread abort on `PsGetProcessExitStatus`

**Status:** Non-fatal residual. An ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` during initialization. The game reaches the login screen regardless.

**Note:** dw-proton's maintainer noted this abort "isn't really related" to the blocker. A trivial stub = clean follow-up.

**Related:** [13-working-solution.md](13-working-solution.md)

---

### MoltenVK swapchain recreation bug

**Status:** Workaround available (upgrade to MoltenVK 1.4.2+). CrossOver's bundled MoltenVK 1.2.10 has a swapchain recreation bug.

**Related:** [graphics-performance.md](graphics-performance.md)

---

### Rosetta 2 AVX-512 unsupported

**Status:** Known limitation. macOS 15 added AVX and AVX2 support under Rosetta 2, but **AVX-512 is still unsupported**. A binary probing for AVX can detect translation or crash.

**Note:** Endfield doesn't appear to use AVX-512, so this is a general concern rather than a specific blocker.

**Related:** [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)

---

## Getting Help

If you encounter an issue not documented here:

1. **Capture a failure log:**
   ```bash
   ./scripts/01-capture-failure.sh
```bash

2. **Check existing issues:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)

3. **Open a new issue** with:
  - Your macOS version (`sw_vers`)
  - CrossOver version
  - Mac chip type and RAM
  - The relevant log excerpt
  - Steps to reproduce

**Related:** [installation.md → Debug logging](installation.md#debug-logging)

---

## Quick Reference: Common Fixes

| Symptom | Fix |
|---|---|
| "Damaged app" dialog | Re-run `./scripts/swap-into-crossover.sh` |
| White/blank screen | Launch with DirectX 11 |
| Error 1114 | Restore default DLLs, use launcher |
| Black screen after FPS change | Upgrade MoltenVK to 1.4.2+ |
| Two copies running | Quit both, start one |
| Freeze on 16 GB Mac | Close background apps, force-quit, relaunch |
| Game update broke launch | Re-select DirectX 11, check for new patcher |
| ACE driver error 13 | Verify patched app launched, re-swap modules |
| Memory pressure freeze | Free memory, relaunch, lower texture quality |

---

## Related Documentation

- **[troubleshooting.md](troubleshooting.md)** — Quick troubleshooting guide
- **[installation.md](installation.md)** — Full setup and debug logging
- **[graphics-performance.md](graphics-performance.md)** — Graphics backends and GPTK4
- **[13-working-solution.md](13-working-solution.md)** —
