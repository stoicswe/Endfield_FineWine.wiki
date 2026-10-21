# Known Issues — Endfield_FineWine

> **Section:** Troubleshooting  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** Active reference — updated as new regressions and workarounds are discovered  
> **Applies to:** Patched CrossOver 26.3 (Wine 11.0 ABI), Apple Silicon Macs, macOS 15 (Sequoia) or newer

This page is a categorized reference of known issues when running **Arknights: Endfield** through the patched CrossOver build. It complements the step-by-step guides in [installation.md](../installation.md) and the deep-dives in [troubleshooting.md](../troubleshooting.md). If you encounter something not listed here, capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue.

---

## Quick Reference

| Category | Symptom | Quick Fix | See |
|---|---|---|---|
| **Setup** | "CrossOver.app is version X, expected 26.3" | Install CrossOver 26.3 | [Deployment](#deployment--setup) |
| **Setup** | Patched app flagged as "damaged" / exit 137 | Re-seal with `codesign` | [Deployment](#deployment--setup) |
| **ACE** | Driver error 13 | Verify patched modules load; launch patched app | [Anti-Cheat](#anti-cheat-ace) |
| **ACE** | `KeBugCheckEx 65636157` — game won't launch | Apply `ace-core/` patches (fixed in current releases) | [Anti-Cheat](#anti-cheat-ace) |
| **ACE** | `KeBugCheckEx 65636154` ("Tace") — services STOPPED | Harmless for gameplay; user-mode ACE still connected | [Anti-Cheat](#anti-cheat-ace) |
| **Graphics** | Black screen with `NGX: missing evaluation parameter Color` | Use TAAU or FSR3 on stock DXMT 0.80 | [Graphics](#graphics--rendering) |
| **Graphics** | White/blank screen after game update | Force DirectX 11 (`-force-d3d11`) | [Graphics](#graphics--rendering) |
| **Graphics** | Vulkan: Snowy Forest teleport logs you out | Use patched MoltenVK 1.4.2 or play that area in DX11 | [Graphics](#graphics--rendering) |
| **Graphics** | Vulkan: bushes/grass stretched after MoltenVK update | Delete `vulkan_pso_cache.bin` | [Graphics](#graphics--rendering) |
| **Launcher** | Launcher opens then immediately closes | Start via direct `wine --cx-app` path, not GUI Start button | [Launcher](#gryphline-launcher) |
| **Performance** | Freeze with sound still playing (16 GB Mac) | Memory-pressure freeze; force-quit, free memory, relaunch | [Performance](#performance) |
| **General** | Old bottle stubs open stock CrossOver | Delete stubs, recreate from patched app | [General](#general) |

---

## Deployment & Setup

These issues occur while building, deploying, or first configuring the patched CrossOver copy.

### CrossOver Version Mismatch

**Symptom:** The swap script or patched app reports `"CrossOver.app is version X, expected 26.3"`.

**Cause:** The patched Wine modules are built against CrossOver 26.3's Wine 11.0 ABI. Swapping them into a different CrossOver version causes ABI incompatibilities.

**Fix:** Install **CrossOver 26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) and re-run the swap:

```bash
./scripts/swap-into-crossover.sh
```bash

### Patched App Flagged as "Damaged" / Exit 137

**Symptom:** `CrossOver_Endfield_Patch` is damaged and can't be opened (repeatedly), or binaries inside are killed with exit code 137 (`SIGKILL`).

**Cause:** The bundle's code-signature seal is missing or broken after module replacement. macOS Gatekeeper kills every binary in an unsigned/broken-seal bundle.

**Fix:**

1. Click **Cancel** (not *Move to Trash*) on the dialog.
2. Re-run the swap script, which re-seals the bundle:

   ```bash
   ./scripts/swap-into-crossover.sh
```bash

3. If you manually edited files inside the patched app, re-seal it:

   ```bash
   codesign --force --sign - --preserve-metadata=entitlements \
     /Applications/CrossOver_Endfield_Patch.app
```bash

4. Verify before first launch:

   ```bash
   codesign --verify --deep --strict \
     /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

> **Do not** simply strip the seal. A bundle with a broken seal gets flagged as damaged and every binary in it is killed. See [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### Old Program Stubs Open Stock CrossOver

**Symptom:** Clicking a bottle's program (or an old `Arknights Endfield.app`) opens the **stock** CrossOver instead of the patched copy.

**Cause:** CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it. Anything created before patching stays bound to the stock app.

**Fix:**

1. Quit both CrossOver apps.
2. Delete the stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this automatically).

### Program Returns Exit Code 11 with Only `msync:` Lines

**Symptom:** A Windows program in the patched CrossOver returns `11`, and the CrossOver error dialog shows only two `msync:` lines.

**Cause:** Those two lines are normal wineserver startup output — the dialog has truncated the useful error. Status `11` is macOS reporting a process killed by `SIGSEGV`, i.e. a Wine-side crash.

**Fix:** Run the same program through the patched app's wine from Terminal to see the real error:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all \
  -- ~/Downloads/GRYPHLINK_*.exe
```bash

Include your macOS version and exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in any report.

### GRYPHLINK Not Listed in the Bottle

**Symptom:** CrossOver shows only "Uninstall GRYPHLINK" — the launcher's shortcuts weren't registered with CrossOver's menus.

**Cause:** Seen after installing the launcher from the command line.

**Fix:** Re-register the shortcuts, then reopen the bottle's page:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

---

## Anti-Cheat (ACE)

These issues relate to the ACE anti-cheat and the patched `ntoskrnl.exe`, `kernel32.dll`, and `ntdll.so` modules.

### ACE "Driver Error 13"

**Symptom:** ACE reports "driver error 13" and the game won't start.

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading, or you launched the **stock** CrossOver app instead of the patched copy.

**Fix:**
- Verify the swap paths are correct.
- Confirm you launched `CrossOver_Endfield_Patch.app`, not `/Applications/CrossOver.app`.
- Re-run `./scripts/swap-into-crossover.sh` to re-deploy the patched modules.

### Game Stopped Launching — `KeBugCheckEx 65636157`

**Symptom:** The game stops launching after a late-2026 update; the log ends with:

```text
err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0
```bash

**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry` (not a missing-export crash).

**Fix:** This is **fixed** by the `ace-core/0001–0014` patches. The game now launches and is playable. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

Capture a failure log with:

```bash
scripts/01-capture-failure.sh

# Use: WINEDEBUG=+ntoskrnl,+module,+loaddll

```bash

### `KeBugCheckEx 65636154` ("Tace") — Services Report STOPPED

**Symptom:** The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED` with exit code `1067`.

**Cause:** `65636154` decodes to `"Tace"`. ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 s for an event, then bug-checks and `ExitProcess()`es its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067` (`ERROR_PROCESS_ABORTED`).

**Impact:** **Harmless for gameplay.** The user-mode ACE process is separate and stays connected, so the game plays normally — but the kernel component is *not* actually running.

**Fix:** None required. See [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md) for analysis and an experimental fix (`ace-core/0015`).

### Launcher Crashes, Leaves `winedevice`/`.exe` Processes Behind

**Symptom:** The launcher opens inconsistently, then crashes and leaves Wine processes behind.

**Cause:** On Apple Silicon this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal.

**Fix:**

1. Force-quit leftover Wine processes.
2. Re-apply the bottle with MSync disabled:

   ```bash
   MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```python

3. If the problem started after switching to DXMT, test the known-stable fallback: set the bottle backend to D3DMetal, launch the game in Vulkan, and do not run the DX11 path.
4. If disabling MSync does not help, capture the failure with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) before reopening the issue. Repeated `c0000005` nested exceptions ending in a stack overflow point to the Wine/ACE timing path rather than graphics settings.

---

## Graphics & Rendering

These issues relate to DirectX 11, Vulkan, D3DMetal, DXMT, and the rendering pipeline.

### DXMT: DLSS Turns the Scene Black

**Symptom:** Enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color` in the log.

**Cause:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Fix:** Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

See [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### White / Blank Screen After Game Update

**Symptom:** The game shows a white or blank screen, very common after a game update.

**Cause:** The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`).

**Fix:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), **or**
- Launch Unity with `-force-d3d11`.

DirectX 11 uses the mature D3DMetal/DXMT path
