# Endfield_FineWine Troubleshooting Guide

This guide covers common failures when running **Arknights: Endfield** on Apple Silicon macOS with the patched CrossOver Wine, and what to do about them. It follows a problem‑solution structure and draws on the project’s documented knowledge base.

---

## 1. Installation & Setup Issues

### 1.1 “CrossOver.app is version X, expected 26.3”

**Cause:** The swap needs a matching Wine ABI.  
**Fix:** Install CrossOver **26.3** specifically from [CodeWeavers](https://www.codeweavers.com/crossover).

### 1.2 “CrossOver_Endfield_Patch is damaged and can’t be opened” / binaries killed with exit 137

**Cause:** The patched bundle’s signature seal is missing or broken.  
**Fix:**
- Click **Cancel** (not *Move to Trash*).
- Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the app and moves old copies to Trash).
- If you edited files by hand, re‑seal manually:
  ```bash
  codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash
Details: [05‑swapping‑into‑crossover.md → Verified recipe](docs/project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### 1.3 Clicking a bottle’s program opens the *stock* CrossOver

**Cause:** CrossOver bakes the creating app’s bundle identifier into every program stub.  
**Fix:**
- Quit both apps.
- Delete the stubs under `~/Applications/CrossOver/…`.
- Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher’s **Automated Setup…** does this).

### 1.4 ACE “driver error 13” comes back

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren’t loading.  
**Fix:** Verify the swap paths and ensure you launched the *patched* app.

### 1.5 The Gryphline launcher opens and then immediately closes

**Cause:** The launcher’s Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the GUI path.  
**Fix:** Start `Launcher.exe` through the direct `wine` command instead:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
Details: [15‑launcher‑qtwebengine‑crash.md](docs/project-information/15-launcher-qtwebengine-crash.md).

### 1.6 GRYPHLINK isn’t listed in the bottle

**Cause:** The launcher’s shortcuts weren’t registered with CrossOver’s menus.  
**Fix:** Re‑register them:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

---

## 2. Launch & Runtime Failures

### 2.1 White / blank screen (very common after a game update)

**Cause:** A game update reset the renderer to **DirectX 12**, which doesn’t work under CrossOver 26.3 (`vkd3d` can’t compile DXIL/SM6 shaders).  
**Fix:** Run the game in **DirectX 11**:
- Use the launcher’s **Launch with DirectX 11** (dropdown next to Start), or
- Launch with `-force-d3d11`.

**Do NOT** overwrite CrossOver’s `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (error 1114).

### 2.2 Black window when starting `Endfield.exe` directly

**Cause:** Direct launches are unsupported and can stop at a black window on recent game builds.  
**Fix:** Start the game from the Gryphline launcher instead.

### 2.3 Game stopped launching after a late‑2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.  
**Fix:** The `ace-core/0001–0014` patches address this; ensure they are applied and the patched modules are deployed. See [14‑ace‑core‑regression.md](docs/project-information/14-ace-core-regression.md).

### 2.4 `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`

**Cause:** Harmless for gameplay. `65636154` decodes to `"Tace"`; ACE-CORE arms callbacks (all stubs in Wine) and a background watchdog waits 1 s, then bugchecks `ExitProcess()`-ing its `winedevice` host.  
**Status:** Gameplay is unaffected; the kernel component is not actually running. See [14‑ace‑core‑regression.md §13.9](docs/project-information/14-ace-core-regression.md).

### 2.5 ACE Center dialog `(1-1812-1020)`

**Cause:** An exception occurred in the game security component. This is a later ACE wall; see [14‑ace‑core‑regression.md §12.3](docs/project-information/14-ace-core-regression.md) for analysis and status.

### 2.6 Two copies of the game running

**Cause:** An unsupported direct `launch-endfield.sh` start plus one from the launcher fight over the same files.  
**Fix:** Quit both and start one.

---

## 3. Performance Problems

### 3.1 Low FPS, stutters, or thermals

**Cause:** Performance is CPU + RAM bound, not GPU. Rosetta 2 JIT overhead, Unity IL2CPP main thread, and unified memory pressure are the bottlenecks.  
**Fix:**
- Close background apps (browsers, Discord, etc.).
- Use `-force-d3d11` (or select “Launch with DirectX 11”).
- Cap the frame rate to 60 FPS in-game.
- Lower render resolution or use 70–80 % render scale.
- Prefer the **DXMT** backend for memory headroom (uses ~8–12 GB RAM vs ~16 GB for D3DMetal).
- Ensure you are using an **actively cooled Mac** (MacBook Air is off‑limits).

See [performance.md](docs/performance.md) and [14‑performance‑on‑16gb‑macs.md](docs/14-performance-on-16gb-macs.md).

### 3.2 Memory‑pressure freeze (sound keeps playing, picture freezes)

**Cause:** On 16 GB Macs, the game’s GPU allocations share unified memory; swap climbs to several GB with free memory near zero.  
**Fix:** Force‑quit `Endfield.exe` (progress is saved server‑side), free memory, and relaunch. Lower Texture Quality first — it’s the main memory lever. See [14‑performance‑on‑16gb‑macs.md](docs/14-performance-on-16gb-macs.md).

### 3.3 MacBook Air thermal throttling

**Cause:** No active cooling; sustained Rosetta translation causes severe throttling.  
**Fix:** Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

---

## 4. Graphics & Backend Issues

### 4.1 Choosing the right backend

CrossOver → bottle → Advanced Settings → Graphics:
- **D3DMetal** — DirectX 11/12 → Metal, with DLSS via MetalFX. GPTK updates replace this backend’s D3DMetal payload.
- **DXMT** — DirectX 11 → Metal; supports DLSS via MetalFX when its NGX resource‑parameter fix is present.
- **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback; extra hop, no DLSS).

Enable **MSync**. For DLSS, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the [NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). With CrossOver 26.3’s stock DXMT 0.80, use **TAAU** or **AMD FSR3**.

The `cxbottle.conf` keys are:
| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

See [graphics‑performance.md](docs/graphics-performance.md).

### 4.2 DLSS turns the scene black (`NGX: missing evaluation parameter Color`)

**Cause:** CrossOver 26.3’s bundled DXMT 0.80 cannot retrieve textures stored through NGX’s `SetVoidPointer` as D3D resource pointers.  
**Fix:** Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 alone does not replace DXMT with a fixed build.

### 4.3 Vulkan mode: logged out after teleporting to Snowy Forest

**Cause:** A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).  
**Fix:** The patched MoltenVK bundled by the Patcher fixes this; with an older/stock MoltenVK, play that area in DirectX 11.

### 4.4 Vulkan mode: bushes/grass render as odd, stretched polygons

**Cause:** The game’s Vulkan pipeline cache is stale.  
**Fix:** Delete the cache and let the game rebuild it:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
The next launch is slower while pipelines recompile.

### 4.5 Installing GPTK4 (optional)

GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS. Mount the Apple “Evaluation environment for Windows games” DMG and use the patcher or `swap-into-crossover.sh` to install it. See [graphics‑performance.md](docs/graphics-performance.md).

---

## 5. Anti‑Cheat (ACE) Specific Errors

### 5.1 “driver error 13”

**Cause:** The ACE kernel driver’s `mov rbx, cr3` probe is mis‑classified by Rosetta 2.  
**Fix:** The patched `ntdll.so` delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`. Ensure the patched modules are loaded.

### 5.2 `KeBugCheckEx 0x65636157` (new ACE‑CORE driver)

**Cause:** The new `ACE-CORE*.sys` driver aborts during `DriverEntry`.  
**Fix:** The `ace-core/0001–0014` patches address this; the downstream fix is `dwproton/0004` (sets bits 48‑63 of the `DriverInit` return address) plus `macos/0007` (adds `lsass.exe`). See [14‑ace‑core‑regression.md](docs/project-information/14-ace-core-regression.md).

### 5.3 `KeBugCheckEx 0x65636154` (“Tace”) — harmless

**Cause:** A background watchdog waits 1 s for a notify‑routine handshake that Wine never delivers.  
**Status:** Gameplay is unaffected; the kernel component is non‑functional but the user‑mode ACE path keeps the game playable. See [14‑ace‑core‑regression.md §13.9](docs/project-information/14-ace-core-regression.md).

---

## 6. Modding & EFMI Issues

### 6.1 Injection fails with “d3d11.dll is missing expected entry point”

**Cause:** Module‑name collision — Wine serves its builtin `d3d11.dll` instead of the mod’s.  
**Fix:**
- Set `WINEDLLOVERRIDES="d3d11=n,b;dxgi=n,b;d3dcompiler_47=n,b"` (or per‑app `AppDefaults`).
- Use the **DXMT** backend (a full native `d3d11.dll` is more hookable than the D3DMetal shim).
- Ensure the game is running in **DirectX 11** (EFMI is DX11‑only).

See [mod‑injection/02‑wine‑dll‑loading‑and‑mod‑dlls.md](mod-injection/02-wine-dll-loading-and-mod-dlls.md) and [mod‑injection/07‑load‑ordering‑and‑chaining.md](mod-injection/07-load-ordering-and-chaining.md).

### 6.2 Mods don’t render (game runs unmodded)

**Cause:** The game is running DX12/Vulkan, or the mod’s `d3dx.ini` chain ends at wined3d.  
**Fix:**
- Ensure the game
