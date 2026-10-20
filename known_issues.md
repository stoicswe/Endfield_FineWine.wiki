# Known Issues

Comprehensive list of known issues, root causes, and workarounds for **Arknights: Endfield** running on Apple Silicon macOS through the patched CrossOver Wine build. Issues are grouped by category and ordered by severity and likelihood.

> **Last updated:** Based on FineWine 1.2.3 / CrossOver 26.3 testing
> **Status legend:** 🔴 = Blocks gameplay · 🟡 = Degrades experience · 🟢 = Cosmetic / informational

---

## Table of Contents

1. [Launcher & Setup](#launcher--setup)
2. [Anti-Cheat & ACE](#anti-cheat--ace)
3. [Graphics & Rendering](#graphics--rendering)
4. [Performance & Memory](#performance--memory)
5. [Modding (EFMI / XXMI)](#modding--efmi--xxmi)
6. [Build & Deployment](#build--deployment)
7. [General](#general)

---

## Launcher & Setup

### 1. Gryphline Launcher crashes via CrossOver GUI's Start button 🔴

**Symptom:** Clicking the GRYPHLINK/Endfield link in the CrossOver bottle or using the bottle's **Start** button opens the launcher window for 1–2 seconds, then it closes. The game itself launches fine via the workaround.

**Root cause:** The launcher's Chromium **renderer** process (`QtWebEngineProcess.exe`) dies with exception `0xe0000008` — Chromium's "out of memory" fatal code. The compositor tile workers (`CompositorTileWorker1..4`) crash right after the renderer starts its compositor. Instrumented Wine syscalls (`NtCreateSection`, `NtMapViewOfSection`, etc.) show **zero failures**, confirming this is not a Wine-side bug but a Chromium-on-Wine renderer incompatibility.

**Workaround:** Use the direct wine path instead of the GUI's Start button:
- Double-click **`Arknights Endfield.app`** (created next to the patched CrossOver by the installer/Patcher), which opens the Gryphline launcher via the direct `wine --cx-app` path.
- To start the game directly (once installed), use `scripts/launch-endfield.sh`.

**Details:** [docs/15](project-information/15-launcher-qtwebengine-crash.md)

---

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137 🔴

**Symptom:** The patched app bundle fails to launch, macOS reports it as damaged, and `wineserver --version` exits 137 (SIGKILL).

**Root cause:** The patched bundle's signature seal is missing or broken. This happens when:
- The bundle was edited by hand after creation
- The bundle carries a `com.apple.provenance` xattr (e.g., files created by an AI coding agent)
- The seal was stripped instead of re-signed

**Fix:** Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle (it moves an old copy macOS won't let it delete to the Trash). If you edited files inside the patched app by hand:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```javascript

**Prevention:** Never edit files inside the patched app bundle directly. Always use the swap script or Patcher app.

**Details:** [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 3. GRYPHLINK isn't listed in the bottle (only "Uninstall GRYPHLINK")

**Symptom:** CrossOver shows only "Uninstall GRYPHLINK" instead of the launcher entry.

**Root cause:** The launcher's shortcuts weren't registered with CrossOver's menus (common after installing the launcher from the command line).

**Fix:** Re-register the shortcuts, then reopen the bottle's page:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

---

## Anti-Cheat & ACE

### 4. ACE "driver error 13" comes back after working 🔴

**Symptom:** The game previously launched but now fails with ACE driver error 13.

**Root cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading — typically because you launched the *stock* CrossOver app instead of the patched one, or the swap paths are incorrect.

**Fix:** Verify you're launching `/Applications/CrossOver_Endfield_Patch.app` (not the stock CrossOver), and that the swap was applied correctly:

```bash

# Verify the patched modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```text

---

### 5. Game stopped launching — log ends in `KeBugCheckEx 65636157` 🔴

**Symptom:** After a late-2026 game update, the game won't launch. The log shows:

```bash
err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0
```bash

**Root cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`. The new driver checks that the `DriverInit` return address is a kernel address (bits 48–63 set), which fails under Wine. Additionally, it requires `lsass.exe` to be running.

**Fix:** The `ace-core/0001–0014` patches address this. Ensure your build includes them:

```bash
./scripts/build-wine.sh all          # rebuilds with ace-core patches
./scripts/swap-into-crossover.sh     # redeploys
```bash

**Details:** [docs/14](project-information/14-ace-core-regression.md)

---

### 6. `KeBugCheckEx 65636154` ("Tace") — harmless but persistent 🟡

**Symptom:** The log shows `KeBugCheckEx 65636154` and both ACE-CORE services report `STOPPED` with exit code `1067`, but **the game plays normally**.

**Root cause:** `65636154` decodes to `"Tace"` — ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits ~1 second for an event that never fires, then deliberately bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees the aborted host as `STOPPED`/`1067`. The user-mode ACE process is separate and stays connected.

**Status:** This is **cosmetic for gameplay** but the kernel component is not actually running. Any check that later requires a live CORE driver would still fail. This is an active area of research.

**Details:** [docs/14 §13.9](project-information/14-ace-core-regression.md#the-mdlsection-view-fix-2026-10-15-a-real-advance-to-a-new-ace-wall)

---

### 7. `unityplayer.dll` "missing or corrupt" (error 1114) 🔴

**Symptom:** Windows error 1114 — a DLL-init failure.

**Root cause:** Usually from swapping graphics DLLs (overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies), or launching `Endfield.exe` directly without the launcher's working directory.

**Fix:**
- Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`
- Launch via the Gryphline launcher (not direct `Endfield.exe`)

**⚠️ Important:** Do **not** overwrite CrossOver's D3D DLLs with the `apple_gptk` copies — those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

---

## Graphics & Rendering

### 8. White / blank screen after a game update 🔴

**Symptom:** The game launches but shows a white/blank screen.

**Root cause:** A game update reset the renderer to **Vulkan or DirectX 12**, neither of which works well under CrossOver 26.3:
- **DX12** → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- **Vulkan** → needs a newer MoltenVK than CrossOver ships

**Fix:** Run the game in **DirectX 11** mode:
- Start via the launcher's **"Launch with DirectX 11"** (dropdown next to Start button)
- Or launch with `-force-d3d11`: `GFXARGS=-force-d3d11 ./scripts/launch-endfield.sh`

**Note:** The plain Start button uses the default renderer (Vulkan/DX12). A game update can reset this — re-select DirectX 11 after each update.

**Details:** [graphics-performance.md](graphics-performance.md)

---

### 9. DXMT: DLSS turns the scene black (`NGX: missing evaluation parameter Color`) 🟡

**Symptom:** Enabling DLSS under DXMT produces a black screen with the log entry `NGX: missing evaluation parameter Color`.

**Root cause:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers. The missing conversion in `castable()` makes the lookup fail.

**Fix:** Use **TAAU** or **AMD FSR3** with the stock DXMT build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

**Details:** [technical.md → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds)

---

### 10. Vulkan mode: black screen after changing FPS or V-Sync 🟡

**Symptom:** In Vulkan mode, changing FPS or V-Sync settings causes the screen to go black. The game keeps running but won't close normally.

**Root cause:** CrossOver's bundled MoltenVK doesn't survive the game recreating its swapchain.

**Fix:**
1. Force-quit the game:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
   CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
2. Install MoltenVK 1.4.2 or the patched version ([graphics-performance.md → Experimental: the Vulkan renderer](graphics-performance.md#experimental-the-vulkan-renderer))
3. Or simply play in DirectX 11 mode

---

### 11. Vulkan mode: GPU hang after teleporting to Snowy Forest 🟡

**Symptom:** In Vulkan mode, teleporting to Snowy Forest causes a GPU hang; macOS then kills WindowServer, logging you out.

**Root cause:** Known MoltenVK issue with this specific area. The patched MoltenVK (`patches/moltenvk`) is meant to fix this.

**Fix:** With stock MoltenVK, play that area in DirectX 11 mode.

**Details:** [#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)

---

### 12. Vulkan mode: bushes/grass render as odd, stretched polygons 🟡

**Symptom:** After updating the patched MoltenVK, bushes/grass render as odd, stretched polygons or blocky lines in Vulkan mode.

**Root cause:** The game's Vulkan pipeline cache (`vulkan_pso_cache.bin`) is stale — it was compiled by the previous module build and contains MSL/pipelines that no longer match.

**Fix:** Delete the cache and let the game rebuild it:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected — DirectX 11 is not.

---

### 13. Vulkan mode: pipelines fail to compile (sampler attribute out of bounds) 🟡

**Symptom:** `VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`

**Root cause:** MoltenVK binds descriptors for push-descriptor sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit.

**Fix:** These are usually unused material permutations. If a visible object is missing or black, this is the cause. Visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture. This is an upstream MoltenVK limitation.

---

### 14. High Resolution Mode renders a white screen 🟡

**Symptom:** Enabling High Resolution Mode in the bottle's Advanced Settings renders a white screen.

**Root cause:** Known issue with the Retina rendering path.

**Fix:** Leave High Resolution Mode **off**.

**Details:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

---

### 15. Black screen on later launches 🟡

**Symptom:** The game works on first launch but shows a black screen on subsequent launches.

**Root cause:** Stale registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`) — settings and login cache.

**Fix:** Delete the game's registry data via CrossOver → *Run Command* → `regedit`, then log in again. This resets the in-game settings.

**Details:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

---

## Performance & Memory

### 16. Memory-pressure freeze on 16 GB Macs 🔴

**Symptom:** On a 16 GB Mac, the game freezes with sound still playing. Swap climbs past ~6 GB with free memory near zero.

**Root cause:** Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as everything else. The Unity main thread spins waiting for memory that never arrives, and the game never recovers.

**Fix:** Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for the full breakdown and settings that work.

**Prevention:**
- **Quit other apps before playing** — browsers, chat, Creative Cloud, AI assistants
- **Texture Quality is the main memory lever** — Low or Medium on 16 GB
- Start with Graphics Quality *Very Low* and customize upward

**Details:** [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

---

### 17. MacBook Air thermal throttling 🔴

**Symptom:** Severe stuttering, freezes, and stalls on MacBook Air.

**Root cause:** MacBook Air has **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling.

**Fix:** An **actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) is required. MacBook Air is **OFF-LIMITS**.

---

### 18. "Device Load: Hardware overloaded" warning 🟢

**Symptom:** In-game warning appears.

**Root cause:** The game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread.

**Status:** This can be **ignored** — it's a false positive from the hardware spoofing.

---

## Modding (EFMI / XXMI)

### 19. `d3d11
