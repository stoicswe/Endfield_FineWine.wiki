# Graphics Backends — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Stable
>
> This page is the authoritative reference for graphics backends in the patched CrossOver build. It covers backend selection, configuration, DLSS/upscaling, GPTK4 integration, performance characteristics, and troubleshooting for **Arknights: Endfield** on Apple Silicon macOS.

---

## 1. Overview

Arknights: Endfield is a **Unity IL2CPP** title that offers three renderers: **DirectX 11**, **DirectX 12**, and **Vulkan**. Under CrossOver on Apple Silicon, the game does not choose its translation layer directly — instead, CrossOver applies a **graphics backend** per bottle, and the game chooses its renderer independently. Both choices matter:

| Decision | Controlled by | Options |
|---|---|---|
| **Game renderer** | In-game settings / launch flag | DirectX 11 (`-force-d3d11`), DirectX 12, Vulkan |
| **CrossOver backend** | Bottle `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` (Auto) |

> **Recommended configuration (October 2026):** DirectX 11 (`-force-d3d11`) + **DXMT** backend (`CX_GRAPHICS_BACKEND=dxmt`). This is the fastest, most memory-efficient path and is the only one with verified mod (EFMI/3DMigoto) compatibility.

---

## 2. Backend Comparison

| Backend | Bottle key | Translation chain | DLSS | Mods (EFMI) | Performance | Best for |
|---|---|---|---|---|---|---|
| **DXMT** | `dxmt` | D3D11 → Metal (direct) | Via MetalFX (needs NGX fix) | ✅ Working | ⭐ Best | Daily play, 16 GB Macs, modding |
| **D3DMetal** | `d3dmetal` | D3D11/12 → Metal (via GPTK/D3DMetal.framework) | Via MetalFX | ✅ Working | 🔶 Slower | Unmodded play, DirectX 12 titles |
| **DXVK** | `dxvk` | D3D10/11 → Vulkan → MoltenVK → Metal | ❌ No | ❌ Fails | 🔴 Slow | Fallback only |
| **wined3d** | *(absent/Auto)* | D3D11 → Wine builtin → Vulkan | ❌ No | ⚠️ Poor | 🔴 Slow | Not recommended |

### Why DXMT wins for Endfield

1. **Thinner translation layer** — DXMT maps D3D11 API calls nearly 1:1 to Metal, avoiding the heavier abstraction D3DMetal introduces.
2. **Lower memory usage** — DXMT uses ~8–12 GB RAM versus ~16 GB on D3DMetal on the reference M4 Pro (up to a 50% reduction), making the game viable on 16 GB machines.
3. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT's native D3D11 implementation.
4. **Stable frame pacing** — No shader-compilation stutter comparable to DXVK; frame times are consistent.
5. **GPTK4 independence** — DXMT has its own D3D11→Metal implementation and does **not** load D3DMetal. GPTK4 changes only the separate D3DMetal path.

---

## 3. Detailed Backend Reference

### 3.1 DXMT (Recommended)

**Bottle key:** `CX_GRAPHICS_BACKEND=dxmt`  
**Launch flag:** `-force-d3d11`  
**Upscaling:** TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the NGX resource-parameter fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235))

DXMT is CrossOver's native D3D11→Metal implementation. It ships as a full `d3d11.dll` (~4.7 MB) inside the patched app:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/
  lib/dxmt/x86_64-windows/d3d11.dll
```bash

**Configuration:**

```bash

# Create bottle with DXMT backend

./scripts/create-bottle.sh   # writes CX_GRAPHICS_BACKEND=dxmt to cxbottle.conf

# Or apply to existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```html

**Verify in `cxbottle.conf`:**

```ini
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"   # enables DLSS via MetalFX on patched DXMT builds
```html

> **DLSS note:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black scene with DLSS (`NGX: missing evaluation parameter Color`). Use **TAAU** or **AMD FSR3** with stock DXMT 0.80. FineWine 1.2.3 does not ship the DXMT NGX fix.

---

### 3.2 D3DMetal (GPTK)

**Bottle key:** `CX_GRAPHICS_BACKEND=d3dmetal`  
**Launch flag:** `-force-d3d11` (or `-force-metal`)  
**Upscaling:** DLSS via MetalFX  
**GPTK4:** Optional upgrade from D3DMetal 3.0 → 4

D3DMetal translates Direct3D 11 and 12 directly to Metal via Apple's Game Porting Toolkit. The shim lives in:

```python
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/
  lib64/apple_gptk/wine/x86_64-windows/d3d11.dll   (114 KB GPTK shim)
  lib64/apple_gptk/external/D3DMetal.framework
```python

**Important:** Setting the bottle backend to D3DMetal is **not** enough to reroute a DirectX 12 game off `vkd3d`. The game itself must run in DirectX 11 or Vulkan. DirectX 12 fails under CrossOver 26.3 (`vkd3d` cannot compile DXIL/SM6 shaders → white screen).

**Installing GPTK4 (optional, advanced):**

```bash

# Mount Apple's "Evaluation environment for Windows games 4.x" DMG first

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external"
GPTK_DIR="$GPTK_DIR" ./scripts/swap-into-crossover.sh
```bash

> GPTK4 is evaluation-only software from Apple — download it yourself; it is never bundled or redistributed by this project. GPTK4 targets macOS 27-era software; on macOS 26, stay on the bundled D3DMetal 3.0.

---

### 3.3 DXVK (Fallback)

**Bottle key:** `CX_GRAPHICS_BACKEND=dxvk`  
**Translation:** D3D10/11 → Vulkan → MoltenVK → Metal  
**DLSS:** ❌ Not supported  
**Mods:** ❌ EFMI injection fails under this path

DXVK adds an extra hop (Vulkan → MoltenVK) and suffers from heavy shader-compilation stutter. It is structurally similar to the Linux/Proton setups where EFMI is proven working, but it is **not recommended** for Endfield on macOS.

---

### 3.4 Vulkan Renderer (Game-level, not a bottle backend)

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), independent of the bottle's `CX_GRAPHICS_BACKEND` setting.

**Launch:**

```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

**Requirements:** MoltenVK 1.4.2+ (CrossOver 26.2's stock 1.2.10 has a swapchain-recreation bug that blacks the window after FPS/V-Sync changes). The patched app bundles MoltenVK 1.4.2 by default.

**After changing MoltenVK or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`:**

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```bash

---

### 3.5 DirectX 12 — Broken

DirectX 12 does **not** work under CrossOver 26.3. `vkd3d` cannot compile the game's DXIL/SM6 shaders, producing `Cannot load DXIL conversion library` and a white screen. A game update can reset the renderer to DirectX 12 — this is the usual cause when a previously working setup suddenly shows a white screen.

**Fix:** Re-select DirectX 11 in the launcher (dropdown next to Start → "Launch with DirectX 11") or launch with `-force-d3d11`.

---

## 4. Configuration Guide

### Step 1: Choose the renderer

The game must run on **DirectX 11** (recommended) or **Vulkan**. DirectX 12 is unsupported.

**Via the Gryphline launcher:**
1. Open the bottle in `CrossOver_Endfield_Patch.app`.
2. Click the dropdown next to **Start**.
3. Select **Launch with DirectX 11** (passes `-force-d3d11`).

**Via command line:**

```bash
./scripts/launch-endfield.sh   # already appends -force-d3d11
```bash

Or directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Step 2: Set the bottle backend

**Scripted (recommended):**

```bash
./scripts/create-bottle.sh    # Creates "Arknights Endfield" bottle: Win11 64-bit, DXMT + DLSS + MSync
```bash

**Manual (`cxbottle.conf`):**

Locate your bottle config:

```bash
BOTTLE="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

Set the keys:

```ini
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"      # DLSS via MetalFX (DXMT patched builds only)
"D3DM_ENABLE_METALFX" = "1"    # DLSS via MetalFX (D3DMetal backend)
"WINEMSYNC" = "1"              # MSync enabled
```bash

Then apply:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

### Step 3: Verify the active backend

CrossOver applies the backend per process via `cxcompatdb.so`. Check the log:

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

Look for:

```bash
set_graphics_backend using dxmt as the graphics backend
```bash

Or inspect the running process:

```bash

# Check which d3d11.dll the game actually loaded

WINEDEBUG=+loaddll ./scripts/launch-endfield.sh 2>&1 | grep -i d3d11
```bash

---

## 5. DLSS & Upscaling

| Backend | Stock build (CrossOver 26.3) | With NGX fix (DXMT 0.80+) |
|---|---|---|
| **DXMT** | TAAU or AMD FSR3 | DLSS via MetalFX |
| **D3DMetal** | DLSS via MetalFX | DLSS via MetalFX |

### DXMT DLSS (MetalFX)

Enable the bottle toggle:

```ini
"DXMT_ENABLE_NVEXT" = "1"
```sql

Then select DLSS in the game's graphics settings. If the scene goes black with `NGX: missing evaluation parameter Color`, you are on stock DXMT 0.80 — switch to TAAU or FSR3, or apply the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).

### D3DMetal DLSS

Enable:

```ini
"D3DM_ENABLE_METALFX" = "1"
```text

GPTK4 (D3DMetal 4) improves Metal shader compilation and MetalFX frame generation, but it is **macOS 27-era software** and optional.

---

## 6. Performance Characteristics

Measured on Apple **M4 Pro** (12-core, 24 GB), macOS 27.0, CrossOver 26.3:

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| RAM usage | ~16 GB | ~8–12 GB |
| Max settings FPS | Playable, lower | **~120 FPS** |
| Shader stutters | Occasional | Occasional (less frequent) |
| Upscaling | DLSS via MetalFX | TAAU / FSR3; DLSS with NGX fix |

> **16 GB Macs:** Memory, not GPU, is the limit. DXMT's ~50% RAM reduction is critical. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for measured settings and the memory-pressure freeze warning.

> **MacBook Air:** OFF-LIMITS. No active cooling → severe thermal throttling. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

---

## 7. Backend Selection in CrossOver 26 (GUI)

1. Open `CrossOver_Endfield_Patch.app`.
2. Select the **Arknights Endfield** bottle.
3. **Advanced Settings → Graphics**.
4. Choose backend:
  - **DXMT** — recommended for Endfield.
  - **D3DMetal** — alternative; enables DL
