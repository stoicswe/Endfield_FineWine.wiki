# Graphics Backends — Engineering Reference

> **Section:** Engineering Reference  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** Stable  
> **Applies to:** CrossOver 26.2 / 26.3 on Apple Silicon (M-series), macOS 15+

This page documents the graphics backends available for Arknights: Endfield under the patched CrossOver build, how to select and configure them, and how they interact with the game's renderers, upscaling options, and Apple's Game Porting Toolkit (GPTK).

> **Graphics is a downstream concern.** The anti-cheat patches are what let the game launch; graphics backends only matter once the game gets past ACE. Nothing here unblocks the launch itself.

---

## 1. Quick Reference

| Backend | Bottle key (`CX_GRAPHICS_BACKEND`) | Rendering path | Best for | DLSS | Notes |
|---|---|---|---|---|---|
| **DXMT** | `dxmt` | DirectX 11 → Metal (direct) | **Recommended** — best FPS, lowest RAM | Via MetalFX (with NGX fix) | Requires `-force-d3d11` |
| **D3DMetal** | `d3dmetal` | DirectX 11/12 → Metal (via GPTK) | Fallback / GPTK4 users | Via MetalFX | Bundled D3DMetal 3.0; GPTK4 upgrades to 4 |
| **DXVK** | `dxvk` | DirectX 10/11 → Vulkan → MoltenVK → Metal | Compatibility fallback | No | Extra translation hop; slower |
| **WineD3D** | `wined3d` | DirectX → OpenGL (software) | Debug only | No | Not recommended for gameplay |
| **Vulkan** | *(game-side, not bottle)* | Vulkan → MoltenVK → Metal | Alternative renderer | No (TAAU / FSR3) | Launched with `-force-vulkan` |

**Recommended configuration (October 2026):**

```ini

# In cxbottle.conf [EnvironmentVariables]

CX_GRAPHICS_BACKEND = dxmt
WINEMSYNC = 1
DXMT_ENABLE_NVEXT = 1   # only if DXMT has the NGX fix; otherwise leave unset
```python

Launch the game with **DirectX 11** (`-force-d3d11`) from the Gryphline launcher.

---

## 2. The Renderers vs. the Backends (Important Distinction)

Endfield offers three renderers, but the bottle backend does **not** choose the renderer — the game does.

| Game renderer | Bottle backend needed | Works under CrossOver? |
|---|---|---|
| **DirectX 11** (`-force-d3d11`) | DXMT or D3DMetal | ✅ Yes — most tested |
| **Vulkan** | *(bottle backend ignored)* | ✅ Yes — via MoltenVK |
| **DirectX 12** | D3DMetal (attempted) | ❌ No — white screen (`vkd3d` cannot compile DXIL/SM6 shaders) |

### How to force DirectX 11

The in-game graphics settings have no API option, and the plain **Start** button uses the default renderer (Vulkan/DX12).

**Supported method:** Open the Gryphline launcher from the patched CrossOver bottle page and choose **Launch with DirectX 11** from the dropdown next to Start. This passes `-force-d3d11`.

**Reference method (unsupported):** Launch `Endfield.exe` directly with `-force-d3d11` via `scripts/launch-endfield.sh`. Direct launches are not supported and can stop at a black window on recent game builds.

> A game update can reset the renderer back to DirectX 12 — that is the usual cause when a white screen "comes back." Re-select DirectX 11 (or Vulkan) in the launcher.

### The Vulkan renderer

Vulkan runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The patched app bundles a patched MoltenVK 1.4.2.

- **CrossOver's stock MoltenVK 1.2.10** renders, but once the game recreates its swapchain (changing FPS or V-Sync) the window stays black ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).
- **Stock MoltenVK 1.4.2** fixes the black screen. The FineWine Patcher ships patched MoltenVK 1.4.2 from 1.1.0 on.
- **After swapping MoltenVK**, delete the game's pipeline cache or meshes may render with wrong shader data:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

Launch Vulkan with:
```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash
*(Direct launch — unsupported, can stop at a black window on recent builds.)*

---

## 3. Backend Details

### DXMT (Recommended)

**DXMT** (`3Shain/dxmt`) is a direct D3D11 → Metal translation layer. It maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction that D3DMetal introduces.

**Configuration:**
- Bottle backend: `CX_GRAPHICS_BACKEND=dxmt`
- Launch flag: `-force-d3d11`
- Upscaling: TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the NGX fix

**Why DXMT wins for Endfield:**
1. **Thinner translation layer** — direct D3D11 → Metal mapping
2. **Lower memory usage** — ~8–12 GB RAM vs D3DMetal's ~16 GB (up to 50% reduction)
3. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT
4. **Stable frame pacing** — no shader compilation stutter like DXVK

> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

### D3DMetal (GPTK)

**D3DMetal** translates DirectX 11 and 12 directly to Metal via Apple's Game Porting Toolkit.

**Configuration:**
- Bottle backend: `CX_GRAPHICS_BACKEND=d3dmetal`
- DLSS: `D3DM_ENABLE_METALFX=1`
- GPTK4: Optional upgrade from D3DMetal 3.0 → 4

CrossOver 26.3 bundles **D3DMetal 3.0** (= GPTK 3.0). Apple's **Game Porting Toolkit 4** upgrades that to **D3DMetal 4** (DirectX 12 → Metal 4, MetalFX frame-generation, HDR). GPTK4 is macOS 27-era software and is optional/advanced.

#### Installing GPTK4 (optional)

Apple's GPTK is evaluation-only software — download it yourself; it is never bundled.

1. Download **"Evaluation environment for Windows games 4.x"** from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Mount the DMG (check `ls /Volumes/` for the exact volume name).
3. Apply to your **patched** CrossOver copy:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

Or manually:
```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Caveats:** GPTK4 wants macOS 27 (beta) + Metal 4. On macOS 26, stay on the bundled D3DMetal 3.0. Only the `redist/lib/external/` libraries are needed — do not copy the DMG's `redist/lib/wine/` DLLs.

### DXVK

**DXVK** translates DirectX 10/11 → Vulkan → MoltenVK → Metal. It is a fallback with an extra translation hop.

- No DLSS
- Heavy shader compilation stutter
- EFMI (3DMigoto) injection fails under this path
- Not recommended for Endfield

### WineD3D

Software OpenGL renderer. Not recommended for gameplay; useful only for debugging backend issues.

---

## 4. Bottle Configuration (`cxbottle.conf`)

CrossOver 26 stores per-bottle graphics settings in `cxbottle.conf` under `[EnvironmentVariables]`. The patched `scripts/create-bottle.sh` writes these for you.

| GUI setting | Key | Values | Notes |
|---|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` | Absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` | D3DMetal + DXMT only |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` | Requires DXMT with NGX fix |
| MSync | `WINEMSYNC` | `1` | Enable for smoother frame pacing |
| Metal HUD | `METAL_HUD` | `1` | Apple Metal Performance HUD overlay |

**Example `create-bottle.sh` invocation:**
```bash

# Create bottle with DXMT, DLSS, MSync

./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync for a bottle (e.g. launcher crashes under Rosetta)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Enable Metal Performance HUD

METAL_HUD=1 ./scripts/create-bottle.sh
```json

> **AVX2:** No setting needed. CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1` on macOS 15+.

---

## 5. Upscaling: DLSS, TAAU, FSR3

Endfield does not expose an API option in-game, but upscaling is controlled through the bottle backend and DXMT/D3DMetal capabilities.

| Upscaler | Backend | Requirement | Notes |
|---|---|---|---|
| **DLSS (MetalFX)** | D3DMetal | `D3DM_ENABLE_METALFX=1` | Works with D3DMetal 3.0/4 |
| **DLSS (MetalFX)** | DXMT | `DXMT_ENABLE_NVEXT=1` + NGX fix | Stock DXMT 0.80 is broken |
| **TAAU** | Any | None | Recommended on stock DXMT |
| **AMD FSR3** | Any | None | Good alternative; Native AA looked best |

### DLSS under DXMT: stock vs. patched builds

DXMT's `nvngx.dll` implements DLSS upscaling through MetalFX Temporal. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion causes `NGX: missing evaluation parameter Color` and a black scene.

- **Stock CrossOver 26.3 / DXMT 0.80:** Use **TAAU** or **AMD FSR3**. FineWine 1.2.3 retains the source app's DXMT modules, so installing that release alone leaves this bug in place.
- **DXMT with the NGX fix** ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)): DLSS upscaling tested working. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in-game.

---

## 6. Performance Comparison

Measured on the reference **M4 Pro** (MacBook Pro, 24 GB, macOS 27.0, CrossOver 26.3).

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM Usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max Settings FPS** | Playable but lower | **~120 FPS** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS with NGX fix |
| **Mod Support (EFMI)** | ✅ | ✅ |
| **CPU Cores Used** | ~4 cores | ~4 cores |

> **16 GB Macs:** Endfield fits, but only just — GPU allocations share unified memory with everything else. DXMT's lower memory footprint directly relieves compressor/page-in pressure. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for measured numbers and settings.

---

## 7. Step-by-Step: Switching Backends

### Via CrossOver GUI

1. Open **CrossOver_Endfield_Patch.app** (not the stock app).
2. Select the **Arknights Endfield** bottle.
3. Go to **Advanced Settings → Graphics**.
4. Choose the backend:
  - **DXMT** — recommended
  - **D3DMetal** — if using GPTK4
  - **DXVK** — fallback only
5. Enable **MSync**.
6. For DLSS: enable **DLSS (MetalFX)** with D3DMetal, or set `DXMT_ENABLE_NVEXT=1` with a patched DXMT.
7. Launch
