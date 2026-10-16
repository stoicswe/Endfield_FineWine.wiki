# Graphics Backends — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Stable (October 2026)
>
> This page is the definitive engineering reference for the graphics backends available when running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine build. It covers backend selection, configuration, performance characteristics, DLSS/upscaling behavior, and troubleshooting for each rendering path.

---

## 1. Overview

Arknights: Endfield is a **Unity IL2CPP** title that offers three renderers: **Vulkan (default)**, **DirectX 12**, and **DirectX 11**. Under CrossOver on Apple Silicon, the game must run in **DirectX 11 mode** (`-force-d3d11`) for stable rendering. DX12 fails under `vkd3d` (missing DXIL conversion library → white screen), and native Vulkan requires a newer MoltenVK than CrossOver ships.

Once the game is on a DirectX path, CrossOver translates DirectX calls to Apple's **Metal** API through one of several backends. The choice of backend has a major impact on frame rate, memory usage, upscaling support, and mod compatibility.

> **Key rule:** The CrossOver *backend* setting does not override the game's own renderer. You must set the game to **DirectX 11** *and* choose a bottle backend. See [§5 Configuration](#5-configuration-guide) for the exact steps.

---

## 2. Backend Comparison

| Backend | CrossOver Key | Launch Flag | Rendering | Mods (EFMI/3DMigoto) | Upscaling | Best For |
|---|---|---|---|---|---|---|
| **DXMT** | `dxmt` | `-force-d3d11` | ✅ Full 3D | ✅ Working | TAAU / FSR3; DLSS via MetalFX with NGX fix | **Recommended** — best FPS, lowest RAM |
| **D3DMetal** | `d3dmetal` | `-force-metal` or `-force-d3d11` | ✅ Full 3D | ✅ Working | DLSS via MetalFX | GPTK4 upgrade path; DX12 titles |
| **DXVK** | `dxvk` | `-force-d3d11` | ⚠️ Partial | ❌ Fails | None | Fallback only; extra Vulkan hop |
| **Vulkan** | *(native)* | `-force-vulkan` | ⚠️ Experimental | ⚠️ Unverified | TAAU / FSR3 | Experimental; MoltenVK 1.4.2+ required |

### Quick recommendation (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the NGX resource-parameter fix |
| **GPTK4** | Optional; upgrades the separate D3DMetal backend, not DXMT |

---

## 3. Backend Details

### 3.1 DXMT (DirectX-to-Metal Translation) — Recommended

**DXMT** (`3Shain/dxmt`) is a thin, direct D3D11→Metal translation layer. It maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction that D3DMetal introduces.

**Characteristics:**
- **RAM usage:** ~8–12 GB (up to 50% lower than D3DMetal)
- **Max settings FPS:** ~120 FPS on M4 Pro / M3 Pro / M4 Max (24 GB+)
- **Shader stutters:** Occasional, less frequent than DXVK; diminish as the shader cache warms
- **Mod support:** EFMI's 3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT's D3D11 implementation
- **DLSS:** Requires the NGX resource-parameter fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)); otherwise use TAAU or FSR3

**Why DXMT wins for Endfield:**
1. Thinner translation layer than D3DMetal
2. GPTK4 synergy benefits Metal shader compilation and resource management
3. EFMI mod compatibility — proxy → real-d3d11 handoff works cleanly
4. Stable frame pacing; no DXVK-style shader compilation stutter
5. Dramatically lower memory usage, making the game viable on 16 GB machines

---

### 3.2 D3DMetal / GPTK4

**D3DMetal** is Apple's Game Porting Toolkit (GPTK) translator, converting DirectX 11/12 directly to Metal. CrossOver 26.3 bundles **D3DMetal 3.0** (= GPTK 3.0). **GPTK4** upgrades this to D3DMetal 4 (DirectX 12 → Metal 4, MetalFX frame-generation, HDR).

**Characteristics:**
- **RAM usage:** ~16 GB
- **Max settings FPS:** Playable but lower than DXMT
- **Upscaling:** DLSS via MetalFX
- **GPTK4 note:** macOS 27-era software; optional, advanced upgrade. Not required for DXMT.

> **Important:** GPTK4 is **not** a DXMT dependency. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

**Installing GPTK4 (optional):**
1. Download *"Evaluation environment for Windows games 4.x"* from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG; note the volume name (`ls /Volumes/`)
3. Apply to your patched CrossOver copy:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

Or manually replace the two D3DMetal libraries and re-seal the bundle (see [installation.md → Installing GPTK4](installation.md#installing-gptk4-optional)).

---

### 3.3 DXVK (Fallback)

**DXVK** translates DirectX 10/11 → Vulkan → MoltenVK → Metal. It is a full native D3D11 implementation but adds an extra translation hop.

**Characteristics:**
- Heavy shader compilation stutter
- No DLSS
- EFMI injection fails under this path
- Not recommended for Endfield; keep as fallback only

---

### 3.4 Vulkan (Experimental)

Endfield's native Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting.

**Requirements:**
- MoltenVK **1.4.2+** (CrossOver 26.2 bundles 1.2.10, which has a swapchain recreation bug → black window after FPS/V-Sync changes)
- `swap-into-crossover.sh` downloads 1.4.2 by default (`MVK_VER` to pin another release)

**Known issues:**
- Teleporting to Snowy Forest can hang the GPU (macOS kills WindowServer → logout)
- TAAU/FSR3 artifacts near Recycling Stations
- Stutter until Metal's pipeline cache is built
- After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete the pipeline cache:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

**Launch:**
```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

---

## 4. Configuration Guide

### 4.1 Step 1: Force the Game to DirectX 11

Endfield defaults to Vulkan/DX12. You must override this every time you launch.

**Option A — Gryphline Launcher (recommended):**
1. Open the Gryphline launcher via the double-clickable **`Arknights Endfield.app`**
2. Click the dropdown next to **Start**
3. Select **Launch with DirectX 11** (passes `-force-d3d11`)

**Option B — Direct launch script:**
```bash
./scripts/launch-endfield.sh

# This appends -force-d3d11 automatically (override with GFXARGS)

```bash

**Option C — Manual wine invocation:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Warning:** A game update can reset the renderer back to Vulkan/DX12. If you suddenly get a white/blank screen, re-select DirectX 11.

---

### 4.2 Step 2: Select the Bottle Backend

#### Via CrossOver GUI

1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Go to **Advanced Settings → Graphics**
4. Choose the backend:
  - **DXMT** (recommended)
  - **D3DMetal**
  - **DXVK**
  - **Wine (wined3d)**
5. Enable **MSync** (already configured by `create-bottle.sh`)
6. For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the NGX fix

#### Via `cxbottle.conf` (manual)

The bottle configuration lives at:
```yaml
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```yaml

Relevant keys (verified against CrossOver 26.3.0):

| GUI Setting | Key | Values |
|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

Example snippet:
```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```bash

> **Note:** The older `WINED3DMETAL=1` / `WINEDXVK=1` / `WINEESYNC=1` keys are legacy. CrossOver's bottle templates migrate them to the `CX_*` / `WINEMSYNC` keys above.

#### Via `scripts/create-bottle.sh`

The project's bottle creation script sets the backend and toggles automatically:

```bash

# Default: Windows 11 64-bit, D3DMetal + DLSS + MSync

./scripts/create-bottle.sh

# Re-apply settings to an existing bottle with DXMT backend

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync for troubleshooting launcher crashes

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```sql

The script writes the `cxbottle.conf` keys listed in [06-graphics-and-gptk.md → Selecting a backend](06-graphics-and-gptk.md#selecting-a-backend-in-crossover-26).

---

### 4.3 Step
