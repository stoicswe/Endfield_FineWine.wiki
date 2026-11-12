# Graphics Backends — Endfield_FineWine Engineering Reference

> **Section:** Engineering Reference  
> **Page:** `graphics_backends`  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** Stable  
> **Related:** [installation.md](installation.md) · [graphics-performance.md](graphics-performance.md) · [technical.md](technical.md) · [troubleshooting.md](troubleshooting.md)

---

## Overview

Arknights: Endfield is a **Unity IL2CPP** title that defaults to the **Vulkan** renderer, with **DirectX 12** and **DirectX 11** as alternatives. Under CrossOver on Apple Silicon, the game cannot use DirectX 12 (vkd3d cannot compile its DXIL shaders → white screen), so the practical rendering choice is between:

- **DirectX 11** (`-force-d3d11`) — the recommended, most-tested path
- **Vulkan** — works through MoltenVK, but has known swapchain and pipeline-cache issues
- **DirectX 12** — broken under CrossOver 26.3; do not use

Once the game is on a DirectX path, CrossOver translates the graphics calls to Apple **Metal** through one of several backends. This page documents those backends, how to select and configure them, and how to troubleshoot graphics-related issues.

> [!IMPORTANT]
> Graphics tuning is **downstream of anti-cheat compatibility**. The game must first pass the ACE anti-cheat and VMProtect protector stages before graphics backends matter. See [technical.md](technical.md) for the anti-cheat architecture.

---

## Available Graphics Backends

CrossOver 26 exposes **five per-bottle graphics backends** in Advanced Settings → Graphics:

| Backend | `CX_GRAPHICS_BACKEND` value | Translation path | DLSS (MetalFX) | Recommended for Endfield |
|---|---|---|---|---|
| **DXMT** | `dxmt` | DirectX 11 → Metal (direct) | Yes, with NGX fix | ✅ **Yes — primary recommendation** |
| **D3DMetal** | `d3dmetal` | DirectX 11/12 → Metal (via GPTK/D3DMetal framework) | Yes | ⚠️ Functional, but slower than DXMT |
| **DXVK** | `dxvk` | DirectX 10/11 → Vulkan → MoltenVK → Metal | No | ❌ Not recommended (extra hop, stutter) |
| **wined3d** | `wined3d` | DirectX → OpenGL → Metal (legacy) | No | ❌ Not recommended |
| **Auto** | *(key absent)* | CrossOver chooses | Varies | ⚠️ May pick DXVK or wined3d |

### DXMT (DirectX-to-Metal Translation)

DXMT is CodeWeavers-funded, open-source D3D11→Metal translation. It maps D3D11 API calls almost 1:1 to Metal, making it the thinnest and fastest translation layer for Endfield.

- **Launch flag:** `-force-d3d11` (or "Launch with DirectX 11" in the Gryphline launcher)
- **Best upscaling:** TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds)
- **Memory usage:** ~8–12 GB on M4 Pro (roughly half of D3DMetal)
- **Mod support:** EFMI/3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT

### D3DMetal (Game Porting Toolkit)

D3DMetal is Apple's proprietary DirectX→Metal translator, shipped as part of the Game Porting Toolkit (GPTK). CrossOver 26.3 bundles **D3DMetal 3.0** (= GPTK 3.0). GPTK4 upgrades this to **D3DMetal 4** (DirectX 12 → Metal 4, MetalFX frame generation, HDR).

- **Launch flag:** `-force-d3d11` (DX11) or `-force-metal` (DX12 — not recommended for Endfield)
- **Best upscaling:** DLSS via MetalFX (requires GPTK4 + matching DLLs)
- **Memory usage:** ~16 GB on M4 Pro
- **GPTK4:** Optional, advanced upgrade; see [Installing GPTK4](#installing-gptk4-optional)

### DXVK (DirectX-to-Vulkan)

DXVK translates DirectX 10/11 to Vulkan, which MoltenVK then translates to Metal. This is an extra translation hop and is not recommended for Endfield.

- **Known issue:** Heavy shader compilation stutter; EFMI mods fail to load under this path
- **No DLSS** under Vulkan

### wined3d (Legacy)

Wine's built-in DirectX→OpenGL translation. Slowest option, no modern upscaling support. Not recommended for Endfield.

---

## Backend Comparison (Measured, October 2026)

| Metric | DXMT (`-force-d3d11`) | D3DMetal (`-force-metal`) | DXVK (`-force-d3d11`) |
|---|---|---|---|
| **Max Settings FPS (M4 Pro)** | **~120 FPS** | Playable, lower | Playable, heavy stutter |
| **RAM Usage** | ~8–12 GB | ~16 GB | ~16 GB+ |
| **Shader Stutters** | Occasional (less frequent) | Occasional | Frequent |
| **Upscaling** | TAAU / FSR3; DLSS with NGX fix | DLSS via MetalFX | TAAU / FSR3 only |
| **Mod Support (EFMI)** | ✅ Working | ✅ Working | ❌ Fails |
| **CPU Cores Used** | ~4 cores | ~4 cores | ~4 cores |

> [!TIP]
> On 16 GB Macs, DXMT's lower memory footprint is often the difference between playable and unplayable. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## Selecting a Backend

### Method 1: CrossOver GUI (Recommended)

1. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver).
2. Select the **Arknights Endfield** bottle.
3. Click **Advanced Settings → Graphics**.
4. Choose the backend from the dropdown:
  - **DXMT** — for best performance and memory efficiency
  - **D3DMetal** — if you need DLSS via MetalFX with GPTK4
5. Toggle **DLSS (MetalFX)** if using D3DMetal or a patched DXMT build.
6. Enable **MSync** (Mach-semaphore synchronization).
7. Close and relaunch the bottle for changes to take effect.

### Method 2: `cxbottle.conf` (Scripted / Manual)

CrossOver stores backend settings in the bottle's `[EnvironmentVariables]` section:

```yaml
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```yaml

| GUI Setting | Config Key | Values |
|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

#### Example: DXMT with TAAU

```text
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"WINEMSYNC" = "1"
```text

#### Example: D3DMetal with DLSS

```text
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"D3DM_ENABLE_METALFX" = "1"
"WINEMSYNC" = "1"
```bash

### Method 3: `scripts/create-bottle.sh`

The project's bottle creation script can set the backend and toggles for you:

```bash

# Create bottle with DXMT backend (recommended)

./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Custom backend and MSync

BACKEND=dxmt MSYNC=1 UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync if the launcher crashes under Rosetta

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Enable Metal Performance HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh
```json

> [!NOTE]
> `ROSETTA_ADVERTISE_AVX` needs no manual key — CrossOver's `bin/wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1` on macOS 15+.

---

## Renderer: DirectX 11 vs Vulkan vs DirectX 12

The **CrossOver backend** controls how API calls are translated to Metal, but the **game renderer** controls which API the game uses. These are independent settings.

### DirectX 11 (Recommended)

Endfield must be forced into DirectX 11 mode. The game defaults to Vulkan/DX12.

**Supported launch methods:**

1. **Gryphline launcher:** Open the launcher from the patched CrossOver bottle page → **Start** → choose **Launch with DirectX 11** from the dropdown next to Start. This passes `-force-d3d11`.
2. **Direct launch (unsupported):** `scripts/launch-endfield.sh` appends `-force-d3d11`. Kept for reference only; can stop at a black window on recent game builds.

```bash

# Direct launch example (reference only)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Vulkan

Endfield's default renderer. Runs through MoltenVK (Vulkan → Metal), **not** the bottle's D3DMetal setting.

- Works with **MoltenVK 1.4.2+** (CrossOver's stock 1.2.10 has a swapchain recreation bug → black window after FPS/V-Sync changes)
- The patched MoltenVK from `patches/x64/moltenvk` fixes additional issues (GPU hangs on teleport, TAAU/FSR3 artifacts)
- No DLSS under Vulkan; game offers TAAU and AMD FSR3 instead

```bash

# Launch with Vulkan (direct launch, unsupported)

GFXARGS=-force-vulkan scripts/launch-endfield.sh
```python

> [!WARNING]
> After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete the game's pipeline cache:
> ```bash
> rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
> ```
> The next launch recompiles pipelines (slower first launch).

### DirectX 12 (Broken)

Endfield's DX12 path uses vkd3d, which cannot compile the game's DXIL/SM6 shaders under CrossOver 26.3 → `Cannot load DXIL conversion library` → white screen.

> [!WARNING]
> **Do not** try to fix the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` copies. Those DLLs are only meant to load through CrossOver's own D3DMetal backend mechanism. Dropping them in as defaults makes `unityplayer.dll` fail to initialize (Windows error **1114**).

---

## DLSS Under DXMT: Stock vs Patched Builds

DXMT implements DLSS upscaling through **MetalFX Temporal**. However, CrossOver 26.3's bundled DXMT 0.80 has a parameter-conversion bug:

- The game stores input textures through NGX's `SetVoidPointer`
- `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`
- The missing conversion in `castable()` causes `NGX: missing evaluation parameter Color` → black scene

### Stock CrossOver 26.3 / DXMT 0.80

- **Use TAAU or AMD FSR3**
- FineWine 1.2.3 retains the source CrossOver app's DXMT modules, so installing that release alone leaves this bug in place

### DXMT with NGX Fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt#235))

- DLSS upscaling tested working in Endfield's D3D11 path
- Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`)
- Select DLSS in the game's graphics settings

> [!IMPORTANT]
> GPTK updates affect the separate D3DMetal backend. This DXMT fix belongs in `nvngx.dll`, not GPTK.

---

## Installing GPTK4 (Optional)

Apple's Game Porting Toolkit 4 upgrades CrossOver's bundled D3DMetal 3.0 → 4.0 (DirectX 12 → Metal 4, MetalFX frame generation, HDR). It is **macOS 27-era software** and optional.

> [!CAUTION]
> Apple's GPTK is evaluation-only software. Download it yourself; it is never bundled or redistributed by this project.

### Prerequisites

- macOS 27 (beta) recommended; on macOS 26, stay on bundled D3DMetal 3.0
- Apple Developer account (free tier historically sufficient)
- Mounted GPTK DMG ("Evaluation environment for Windows games 4.x")

### Scripted Installation

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

The script:
1. Replaces `lib64/apple_gptk/external/D3DMetal.framework` and `libd3dshared.dylib`
2. Installs matching Windows-side DLLs from `redist/lib/wine/x86_64-windows/`
3. Makes each `x86_64-unix/*.so` a symlink to `../../external/libd3dshared.dylib`
4. Re-seals the bundle ad-hoc and verifies it

### Manual Installation

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --
