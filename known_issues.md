# Known Issues — Endfield_FineWine Troubleshooting

> **Section:** Troubleshooting  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** Active — issues are tracked per-release; see the [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) for the live tracker.

This page catalogs known issues when running **Arknights: Endfield** through the FineWine-patched CrossOver Wine on Apple Silicon macOS. It is organized by category, with symptoms, causes, workarounds, and links to deeper documentation.

If you encounter an issue not listed here, see **[Reporting a New Issue](#reporting-a-new-issue)** at the bottom of this page.

---

## Quick Reference: Issues by Category

| Category | Common Issues | Severity |
|---|---|---|
| **Setup & Deployment** | "Damaged" app, wrong CrossOver version, bottle opens stock app | 🔴 High |
| **Anti-Cheat (ACE)** | Driver error 13, ACE-CORE regression, `KeBugCheckEx` | 🔴 High |
| **Graphics & Rendering** | DX12 white screen, DXMT DLSS black screen, Vulkan black window | 🟠 Medium |
| **Launcher** | QtWebEngine crash, black margin, CN launcher D3DMetal mismatch | 🟠 Medium |
| **Performance** | MacBook Air thermal throttle, 16 GB memory-pressure freeze | 🟡 Low–Medium |
| **Code Signing** | Ad-hoc signature, quarantine, `com.apple.provenance` | 🔴 High |
| **ARM (Experimental)** | Logo freeze, world-load crash, ACE drivers not starting | 🟡 Low |

---

## 1. Setup & Deployment

### 1.1 "CrossOver_Endfield_Patch is damaged and can't be opened"

**Symptom:** macOS displays a dialog stating the patched app is damaged and cannot be opened. Repeated attempts fail, and binaries inside the bundle are killed with exit code `137`.

**Cause:** The patched bundle's code-signing seal is missing or broken. This happens when:
- Files inside the app bundle were edited by hand without re-sealing.
- The bundle carries a `com.apple.provenance` xattr (common when created by non-Apple terminal apps).
- The bundle was launched before re-sealing, causing macOS to tag it as damaged and read-only.

**Solution:**
1. Click **Cancel** (not *Move to Trash*) in the dialog.
2. Re-run the deployment script, which re-seals the bundle:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you edited files manually, re-seal the outer bundle:
   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "verified"
```bash
4. **Never launch the bundle before it passes `codesign --verify --deep --strict`.** A failed first launch leaves the bundle tagged and read-only.

**Related:** [docs/05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 1.2 Bottle or Program Launcher Opens the Stock CrossOver App

**Symptom:** Clicking the `Arknights Endfield` bottle launcher (or an old `Arknights Endfield.app`) launches the **stock** CrossOver instead of `CrossOver_Endfield_Patch.app`, bypassing the anti-cheat patches and causing an instant crash.

**Cause:** CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver instance that created it. Anything created before patching remains bound to the stock app.

**Solution:**
1. Quit both CrossOver apps.
2. Delete the stale stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the Gryphline launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher app's **Automated Setup…** does this automatically).
4. Verify the patched bundle identifier is `com.codeweavers.CrossOvEF`:
   ```bash
   defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info CFBundleIdentifier
```bash

**Related:** [docs/installation.md → Quick Start](installation.md#quick-start)

---

### 1.3 Wrong CrossOver Version

**Symptom:** The swap script aborts with *"CrossOver.app is version X, expected 26.3"*.

**Cause:** The patched Wine modules are built against CrossOver 26.3's Wine 11.0 ABI. Other versions are incompatible.

**Solution:** Install **CrossOver 26.3** specifically from [codeweavers.com](https://www.codeweavers.com/crossover). Do not use CrossOver 27 or Preview builds for the x86_64/Rosetta workflow unless you have rebuilt the Wine modules against that specific version.

---

## 2. Anti-Cheat (ACE)

### 2.1 ACE "Driver Error 13"

**Symptom:** The game aborts during ACE initialization with `driver error 13`.

**Cause:** Rosetta 2 mis-classifies the privileged `mov rbx, cr3` instruction (used by `ACE-BASE.sys` as an anti-VM probe) as an invalid opcode instead of a General Protection Fault. Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`, and ACE's SEH verification fails.

**Solution:** This is fixed by the **Rosetta Fix 2** patch in `dlls/ntdll/unix/signal_x86_64.c`. Ensure you are using the patched `ntdll.so` and that you launched the **patched** CrossOver app, not the stock one.

**Related:** [docs/technical.md → Bug 2: Privileged Instructions](technical.md#bug-2-rosetta-mis-classifies-privileged-instructions)

---

### 2.2 ACE-CORE Regression (Late-2026 Update)

**Symptom:** After a game update, the log ends with:
```text
err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0
```text
or both ACE-CORE services report `STOPPED` with exit code `1067`.

**Cause:** Endfield replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that validates the `DriverInit` return address (must appear to be a kernel address) and scans for `lsass.exe`. Wine's `ntoskrnl.exe` does not satisfy these checks.

**Solution:** Apply the `ace-core/` patch series (patches `0002`–`0007` in `patches/x64/stage2-dwproton/ace-core/`):
- `ace-core/0003` — Sets bits 48–63 of the `DriverInit` return address so ACE's kernel-vs-user check passes.
- `ace-core/0007` — Adds an `lsass.exe` stub and starts it from `wineboot`.

**Status:** Fixed in the `mary-ext/crossover-wine-endfield` downstream fork and ported into this repo. Hardware verification pending for some variants.

**Related:** [docs/project-information/14-ace-core-regression.md](project-information/14-ace-core-regression.md), [GitHub Issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43)

---

### 2.3 Residual ACE Thread Abort (`PsGetProcessExitStatus`)

**Symptom:** The game reaches the login screen and is playable, but one ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus`.

**Cause:** This is a known residual issue. The dw-proton maintainer noted this abort "isn't really related" to the launch blocker. It is not in the em-backports set.

**Solution:** Trivial stub follow-up. Add `PsGetProcessExitStatus` as an em-backport stub if you want a clean log. Gameplay is unaffected.

**Related:** [docs/13-working-solution.md → Follow-ups](13-working-solution.md#follow-ups)

---

## 3. Graphics & Rendering

### 3.1 White / Blank Screen After Game Update

**Symptom:** The game shows a white or blank screen, often after an update.

**Cause:** Endfield defaults to Vulkan/DirectX 12. DirectX 12 fails under CrossOver 26.3 because `vkd3d` cannot compile the game's DXIL/SM6 shaders (`Cannot load DXIL conversion library`).

**Solution:** Run the game in **DirectX 11**:
- Start it from the Gryphline launcher with **Launch with DirectX 11** (dropdown next to Start), or
- Add `-force-d3d11` to launch options.

**Do not** overwrite `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error 1114).

**Related:** [docs/troubleshooting.md → White / blank screen](troubleshooting.md#white--blank-screen-very-common-after-a-game-update), [docs/graphics-performance.md → Renderer](graphics-performance.md#renderer-directx-11-recommended-or-vulkan)

---

### 3.2 DXMT: Enabling DLSS Turns the Scene Black

**Symptom:** With DXMT backend and DLSS enabled, the scene goes black with `NGX: missing evaluation parameter Color` in the log.

**Cause:** CrossOver 26.3's bundled DXMT 0.80 has a resource-parameter conversion bug: the game stores textures through `SetVoidPointer`, but `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` causes the lookup to fail.

**Solution:**
- **Stock DXMT 0.80:** Use **TAAU** or **AMD FSR3** instead of DLSS.
- **DXMT with NGX fix:** Apply the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), then enable DLSS (MetalFX) with `DXMT_ENABLE_NVEXT=1`.

**Related:** [docs/technical.md → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds), [docs/troubleshooting.md → DXMT DLSS black](troubleshooting.md#dxmt-enabling-dlss-turns-the-scene-black)

---

### 3.3 D3DMetal 4.0b3+ Framework with CrossOver 26.3 DLLs (CN Launcher Crash)

**Symptom:** The CN Gryphline launcher (or global launcher) never shows a window with D3DMetal, but works with DXMT. `Games.exe` faults inside `d3d11.dll`'s `DllMain` with a loader-lock hang.

**Cause:** The patched app mixes D3DMetal 4.0b3+ framework with CrossOver 26.3's D3DMetal 3.0 DLLs. From 4.0b3 on, Apple's DLLs reach the framework through a jump table, while the 3.0 DLLs use `__wine_unix_call` with garbage arguments.

**Solution:**
- The FineWine Patcher shows **Repair D3DMetal** for mixed copies.
- Re-patch with the GPTK DMG mounted (installs matching DLLs), or without the GPTK step.
- The patcher refuses a 4.0b3+ framework without matching DLLs.

**Related:** [docs/project-information/18-d3dmetal-glue-mismatch.md](project-information/18-d3dmetal-glue-mismatch.md)

---

### 3.4 Vulkan: Black Window After FPS / V-Sync Change

**Symptom:** In Vulkan mode, changing FPS or V-Sync leaves the window black; the game must be force-closed.

**Cause:** CrossOver's stock MoltenVK 1.2.10 has a swapchain recreation bug ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/issues/2722)).

**Solution:** Upgrade to MoltenVK 1.4.2+ (the patcher and `swap-into-crossover.sh` do this by default). If using an older build, play that area in DirectX 11 instead.

**Related:** [docs/graphics-performance.md → The Vulkan renderer](graphics-performance.md#the-vulkan-renderer)

---

### 3.5 Vulkan: Bushes/Grass Render as Stretched Polygons After MoltenVK Update

**Symptom:** After updating the patched MoltenVK, vegetation renders as odd, stretched polygons or blocky lines.

**Cause:** The game's Vulkan pipeline cache (`vulkan_pso_cache.bin`) is stale and was compiled under the previous module build.

**Solution:** Delete the cache and let the game rebuild it:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected.

**Related:** [docs/troubleshooting.md → Vulkan stretched polygons](troubleshooting.md#vulkan-mode-bushesgrass-render-as-odd-stretched-polygons)

---

### 3.6 `unityplayer.dll` Missing or Corrupt (Error 1114)

**Symptom:** `unityplayer.dll` fails to initialize with Windows error 1114 ("missing or corrupt").

**Cause:** Usually from swapping graphics DLLs (overwriting `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies) or launching `Endfield.exe` directly without the launcher's working directory.

**Solution:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`, and launch via the Gryphline launcher.

**Related:** [docs/troubleshooting.md → unityplayer.dll error 1114](troubleshooting.md#unityplayerdll-missing-or-corrupt-error-1114)

---

## 4. Launcher Issues

### 4.1 Gryphline Launcher Closes Immediately (QtWebEngine Renderer Crash)

**Symptom:** The launcher window opens for 1–2 seconds, then closes. `QtWebEngineProcess.exe` crashes with `0xe0000008` (Chromium OOM/fatal).

**Cause:** A Chromium-on-Wine renderer incompatibility in the compositor/GPU/shared-memory path. Instrumented Wine syscalls show **no failing call**, so there is no targeted Wine patch. This is **not** ACE-related.

**Workaround:** Launch the launcher directly via `wine`, not through the CrossOver GUI's Start
