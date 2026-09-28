# Known Issues

Comprehensive catalog of known problems when running **Arknights: Endfield** through the patched CrossOver build on Apple Silicon macOS, their symptoms, root causes, and workarounds. Issues are grouped by subsystem and ordered by severity and frequency.

For deeper engineering detail on any issue below, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](installation.md#debug-logging) in [installation.md](installation.md).

---

## Table of Contents

1. [Setup & Deployment](#setup--deployment)
2. [Code Signing & Bundle Integrity](#code-signing--bundle-integrity)
3. [Anti-Cheat & ACE Startup](#anti-cheat--ace-startup)
4. [In-Game Graphics](#in-game-graphics)
5. [Vulkan Renderer (Experimental)](#vulkan-renderer-experimental)
6. [Performance & Memory](#performance--memory)
7. [Game Updates & Progression](#game-updates--progression)
8. [General Issues](#general-issues)
9. [Issue Reporting](#issue-reporting)

---

## Setup & Deployment

### "CrossOver.app is version X, expected 26.3"

**Symptoms:** The swap script fails with a version mismatch error.

**Root cause:** The patched Wine modules must match the Wine ABI of the installed CrossOver. The scripts target **CrossOver 26.3** specifically.

**Solution:** Install the matching CrossOver version:
```bash

# Download CrossOver 26.3 from CodeWeavers

# https://www.codeweavers.com/crossover

```text

### "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly)

**Symptoms:**
- macOS shows a repeated "damaged" dialog
- Binaries inside the patched app are killed with exit code 137 (SIGKILL)
- The bundle cannot be launched no matter how many times you try

**Root cause:** The patched bundle's code-signature seal is missing or broken. macOS enforces signature integrity at launch, and a broken seal causes every binary inside to be rejected.

**Solution:** Re-seal the bundle. **Click Cancel** (not *Move to Trash*) when macOS asks, then re-run the swap script:

```bash
./scripts/swap-into-crossover.sh
```bash

This re-seals the bundle. If you manually edited files inside the patched app, re-seal it directly:

```bash
codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app
```bash

**Prevention:** Never manually edit files inside the patched app. If you must, always re-seal afterward.

**Details:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

### ACE "driver error 13" comes back after working

**Symptoms:** The game previously launched, but now returns to the ACE driver error 13 screen.

**Root cause:** The patched `ntdll.so` / `ntoskrnl.exe` modules aren't loading. This can happen if:
- The swap wasn't applied to the correct CrossOver copy
- You launched the stock `CrossOver.app` instead of `CrossOver_Endfield_Patch.app`
- A CrossOver update replaced the patched modules

**Solution:**
1. Verify you launched `/Applications/CrossOver_Endfield_Patch.app` (not the stock CrossOver)
2. Re-run `./scripts/swap-into-crossover.sh` to re-apply the patches
3. Check that the three patched modules exist:
```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Start programs from the CrossOver window, not per-program app stubs

**Symptoms:** Double-clicking a game shortcut from `~/Applications/CrossOver/` (or Spotlight/Launchpad) doesn't work properly.

**Root cause:** CrossOver creates per-program app stubs in `~/Applications/CrossOver/`. These stubs' signatures don't verify with macOS (`codesign` reports "code has no resources but signature indicates they must be present"), so macOS can report them as damaged.

**Solution:** Always start programs from the main CrossOver window, not from the per-program stubs.

### GRYPHLINK isn't listed in the bottle

**Symptoms:** CrossOver shows only "Uninstall GRYPHLINK" in the bottle — the launcher's shortcuts aren't registered with CrossOver's menus.

**Root cause:** This happens after installing the launcher from the command line. The shortcuts weren't registered with CrossOver's menu system.

**Solution:** Re-register the shortcuts, then reopen the bottle's page:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

---

## Code Signing & Bundle Integrity

### The bundle becomes read-only after a failed launch

**Symptoms:** After a failed launch attempt, you can't edit the patched app — "Operation not permitted" when trying to modify files inside.

**Root cause:** macOS tags the bundle with `com.apple.macl` after a failed first launch, and App Management protects apps that have been launched. Moving the whole bundle to the Trash still works, but editing inside it doesn't.

**Solution:** Build a fresh copy each time using the scripted path:
```bash
./scripts/swap-into-crossover.sh
```bash

The script stages in `$TMPDIR` and moves into place, avoiding the read-only tag.

### Provenance-tagged bundles fail signature-stripping

**Symptoms:** Signature-stripping (removing `Contents/CodeResources` and `Contents/_CodeSignature`) causes every binary to be SIGKILLed (exit 137).

**Root cause:** If the copy carries a `com.apple.provenance` xattr (attached by apps that were Gatekeeper-checked after download), macOS checks the signature at first exec. With the seal stripped, every binary inside is killed.

**Solution:** Re-seal the outer bundle ad-hoc instead of stripping:
```bash
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

**Note:** This preserves CodeWeavers' nested Developer ID signatures and the app's entitlements.

---

## Anti-Cheat & ACE Startup

### The game force-quits after the launcher shows one frame

**Symptoms:** The Gryphlink launcher renders a single ~1 ms frame, then the app is force-quit. This matches CodeWeavers' original "Installs, Will Not Run" rating.

**Root cause:** This is the historical blocker. The patched Wine modules (Rosetta NOP fix, privileged-instruction fix, int3 dispatcher spoof, ntoskrnl backports) are required to get past this stage. If you're seeing this on the patched app, the modules aren't loading.

**Solution:** Ensure you're running the patched app and the three modules are swapped in (see [Setup & Deployment](#setup--deployment) above).

### ACE thread abort on `PsGetProcessExitStatus` (non-fatal)

**Symptoms:** A single ACE thread aborts with an unimplemented function call to `ntoskrnl.exe.PsGetProcessExitStatus`, but the game continues to the login screen.

**Root cause:** This is a known non-fatal residual. dw-proton's maintainer noted this abort "isn't really related" to the blocker; it's not in the em-backports set.

**Solution:** The game reaches login regardless. This is a polish item, not a blocker. A trivial stub for `PsGetProcessExitStatus` would silence it completely.

### Driver error 13 on stock CrossOver (historical)

**Symptoms:** Before applying the patches, ACE shows "driver error 13."

**Root cause:** Rosetta 2 mis-classifies `mov rbx, cr3` (a privileged instruction ACE uses as an anti-VM probe) as an invalid-opcode fault instead of a general protection fault. Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`, causing ACE to fail.

**Solution:** The `signal_x86_64.c` patch (in `patches/stage1-macos/`) adds a check for privileged instructions on the Rosetta path. This is included in the patched `ntdll.so`.

---

## In-Game Graphics

### White / blank screen after a game update (very common)

**Symptoms:** The game launches but shows a white or blank screen. This is the most common post-update issue.

**Root cause:** Game updates reset the renderer to **Vulkan** or **DirectX 12**, neither of which works well under CrossOver 26.3:
- **DX12** → `vkd3d` can't compile the game's DXIL/SM6 shaders → "Cannot load DXIL conversion library"
- **Vulkan** → needs a newer MoltenVK than CrossOver ships by default

**Solution:** Run the game in **DirectX 11** mode:

**Option A — Launcher (recommended):** Use the dropdown next to the Start button in the Gryphline launcher → **"Launch with DirectX 11"**. This passes `-force-d3d11` to Unity.

**Option B — Direct launch:**
```bash
./scripts/launch-endfield.sh

# The script appends -force-d3d11 by default

# Override with GFXARGS if needed: GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh

```python

**Option C — In-game settings:** Some versions allow setting the renderer in the graphics settings, but the launcher dropdown is the most reliable.

**⚠️ Important:** Do **not** fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

**Background:** [graphics-performance.md](graphics-performance.md)

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Symptoms:** Windows error 1114 — "A required DLL failed to load."

**Root cause:** Usually caused by one of:
- Overwriting graphics DLLs with GPTK copies (see above)
- Launching `Endfield.exe` directly without the launcher's working directory setup
- Corrupted game installation

**Solution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`:
```bash

# Restore from stock CrossOver

cp /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll \
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll

# Same for d3d12.dll and dxgi.dll

```text
2. Launch via the Gryphline launcher (not direct `Endfield.exe`)
3. If the issue persists, repair the game installation through the launcher

### High Resolution Mode renders a white screen

**Symptoms:** Enabling High Resolution Mode in the bottle's Advanced Settings causes a white screen.

**Root cause:** Known issue with the 192 DPI setting disabling pixel doubling incorrectly.

**Solution:** Leave High Resolution Mode **off**.

**Reference:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

### Black screen on later launches

**Symptoms:** After a successful launch, subsequent launches show a black screen.

**Root cause:** The game's registry data retains settings that conflict with the new session.

**Solution:** Delete the game's registry data and log in again:
```bash

# Via CrossOver → Run Command → regedit

# Or via command line:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg delete "HKCU\Software\Gryphline\Endfield" /f
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg delete "HKCU\Software\Gryphline\sdk_data" /f
```text

This resets in-game settings and login cache.

**Reference:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

---

## Vulkan Renderer (Experimental)

### Vulkan mode: black screen after changing FPS or V-Sync

**Symptoms:** In Vulkan mode, changing the FPS cap or V-Sync setting causes the screen to go black. The game keeps running but won't close normally.

**Root cause:** CrossOver's bundled MoltenVK (1.2.10) doesn't survive the game recreating its swapchain. This is a known MoltenVK issue ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).

**Solution:** Stop the game with:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

Then either:
- Switch to DirectX 11 mode (recommended)
- Install MoltenVK 1.4.2 or the patched version

**See:** [graphics-performance.md → Experimental: the Vulkan renderer](graphics-performance.md#experimental-the-vulkan-renderer)

### Vulkan mode: logged out after teleporting to Snowy Forest

**Symptoms:** In Vulkan mode with stock MoltenVK, teleporting to Snowy Forest causes a GPU hang that makes macOS kill WindowServer, logging you out of the system.

**Root cause:** A GPU hang in the Vulkan/MoltenVK path that crashes the display server.

**Solution:** The patched MoltenVK from `patches/moltenvk` (ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) is meant to fix this. With stock MoltenVK, play that area in DirectX 11 mode.

**Reference:** [#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)

---

## Performance & Memory

### Freeze with sound still playing on a 16 GB Mac

**Symptoms:** The game freezes — video stalls but audio continues playing. Common on Macs with 16 GB unified memory.

**Root cause:** Memory-pressure freeze. The game's GPU allocations (5–6 GB) share unified memory with the OS and other apps. When memory runs out, the system's memory compressor works furiously and the game stalls.

**Solution:**
1. Force-quit `Endfield.exe` (progress is saved server-side)
2. Free memory by quitting background applications
3. Relaunch the game

**Prevention:**
- Quit browsers, Discord, chat apps, and Creative Cloud before launching
- Lower Texture Quality first (the main memory lever)
- Lower resolution and shadow settings

**Details:** [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

### MacBook Air thermal throttling

**Symptoms:** Severe stuttering, freezes, and stalls on MacBook Air.

**Root cause:** MacBook Air has no active cooling fans. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling.

**Solution:** MacBook Air is **OFF-LIMITS** for this workload. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### CPU maxed at 100% (expected)

**Symptoms:** One or more CPU cores at 100% continuously during gameplay.

**Root cause:** This is **expected behavior**. Rosetta 2 JIT translation overhead combined with Unity IL2CPP's single-threaded render dispatch pegs at least one core at ~100% sustained.

**Solution:** Nothing to fix — this is the nature of the workload. Close background applications to reduce competition for CPU time.

---

## Game Updates & Progression

### Game update resets renderer to Vulkan/DX12

**Symptoms:** After a game update, the screen goes white/black again even though it worked before.

**Root cause:** Game updates reset the renderer preference back to Vulkan or DirectX 12.

**Solution:** Re-apply the DirectX 11 setting:
1. In the Gryphline launcher, use the dropdown next to Start → **"Launch with
