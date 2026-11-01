# Graphics Backends — Engineering Reference

> **Section:** Engineering Reference  
> **Status:** ✅ Current as of FineWine 1.2.3 / CrossOver 26.3  
> **Applies to:** Arknights: Endfield on Apple Silicon macOS via patched CrossOver Wine

---

## Overview

Arknights: Endfield (Unity 2021.3 IL2CPP) offers three rendering backends on Windows: **Vulkan (default)**, **DirectX 12**, and **DirectX 11**. On macOS through CrossOver, these translate through different graphics stacks:

| Game Renderer | CrossOver Backend | Translation Path | Status |
|---------------|-------------------|------------------|--------|
| **DirectX 11** (`-force-d3d11`) | **DXMT** (recommended) | D3D11 → Metal (direct) | ✅ Best performance, lowest memory |
| DirectX 11 | D3DMetal | D3D11 → Metal (via GPTK) | ✅ Works, higher memory/CPU |
| DirectX 11 | DXVK | D3D11 → Vulkan → MoltenVK → Metal | ⚠️ Slow shader compilation, no DLSS |
| **Vulkan** (default) | MoltenVK | Vulkan → Metal | ✅ Works with MoltenVK 1.4.2+ |
| DirectX 12 | vkd3d | DX12 → Vulkan → MoltenVK → Metal | ❌ White screen (DXIL compilation fails) |
| DirectX 12 | D3DMetal | DX12 → Metal (direct) | ❌ Not functional in CrossOver 26.3 |

**Critical:** The game **must run in DirectX 11 or Vulkan**. DirectX 12 does not work under CrossOver 26.3. Set `-force-d3d11` via the Gryphline launcher's "Launch with DirectX 11" dropdown or the launch script.

---

## Backend Comparison Matrix

| Aspect | **DXMT** (`dxmt`) | **D3DMetal** (`d3dmetal`) | **DXVK** (`dxvk`) | **MoltenVK** (Vulkan) |
|--------|-------------------|---------------------------|-------------------|----------------------|
| **Translation** | D3D11 → Metal (direct) | D3D11/12 → Metal (GPTK) | D3D11 → Vulkan → Metal | Vulkan → Metal |
| **DX11 Support** | ✅ Full | ✅ Full | ✅ Full | N/A |
| **DX12 Support** | ❌ No | ✅ Yes (but broken) | Via vkd3d | N/A |
| **Vulkan Support** | N/A | N/A | N/A | ✅ 1.4.2+ |
| **DLSS/MetalFX** | ✅ With NGX fix* | ✅ Native | ❌ No | ❌ No |
| **TAAU/FSR3** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Memory Usage** | **~8–12 GB** | ~16 GB | ~12–16 GB | ~8–10 GB |
| **Max FPS (M4 Pro)** | **120 FPS** | ~60–80 FPS | ~40–60 FPS | ~90–110 FPS |
| **Shader Stutter** | Low (warms fast) | Medium | **High** | Medium |
| **EFMI Mods** | ✅ Works | ✅ Works | ❌ Fails | ✅ Works |
| **GPTK4 Dependent** | **No** | Yes | No | No |
| **Maturity** | High (0.80+) | High (3.0/4.0) | High | High (1.4.2+) |

> * **DLSS on DXMT:** CrossOver 26.3 bundles DXMT 0.80 which has an NGX resource-parameter bug causing black screen with DLSS. Use **TAAU** or **AMD FSR3** on stock DXMT. The fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) enables DLSS via MetalFX. FineWine 1.2.3 does not include this DXMT fix.

---

## Backend Deep Dives

### DXMT (DirectX 11 → Metal Translation)

**Recommended backend for Endfield.** DXMT is CodeWeavers' open-source D3D11-to-Metal translation layer, independent of Apple's GPTK/D3DMetal.

#### Architecture

```json
Endfield.exe (D3D11, -force-d3d11)
       │
       ▼
DXMT (lib/dxmt/x86_64-windows/d3d11.dll + winemetal.so)
       │  • airconv: DXBC → LLVM IR / Apple AIR shader compilation
       │  • Direct Metal API mapping (thin layer)
       ▼
Metal Framework → Apple Silicon GPU
```json

#### Key Characteristics

- **No GPTK dependency** — DXMT has its own D3D11→Metal implementation
- **Lower memory footprint** — ~50% less RAM than D3DMetal path
- **Faster shader warm-up** — Fewer compilation stutters than DXVK
- **DLSS via MetalFX** — Requires NGX fix (see below)
- **Best EFMI mod compatibility** — 3DMigoto chains cleanly

#### Configuration

```bash

# In cxbottle.conf [EnvironmentVariables]

CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1          # Enable DLSS/MetalFX (needs NGX fix)
WINEMSYNC=1                  # Enable MSync
```text

Or via CrossOver GUI: **Bottle → Advanced Settings → Graphics → DXMT**

#### DLSS Compatibility (Critical)

| DXMT Build | DLSS Status | Workaround |
|------------|-------------|------------|
| Stock 0.80 (CX 26.3) | ❌ Black screen (`NGX: missing evaluation parameter Color`) | Use **TAAU** or **AMD FSR3** |
| With [#235 fix](https://github.com/3Shain/dxmt/pull/235) | ✅ Works via MetalFX | Enable `DXMT_ENABLE_NVEXT=1` + in-game DLSS |

The bug: Endfield stores input textures via `SetVoidPointer`, but `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource*`. Missing conversion in `castable()` fails the lookup.

---

### D3DMetal (Apple Game Porting Toolkit)

Apple's proprietary DirectX→Metal translator, updated via GPTK releases.

#### Architecture

```text
Endfield.exe (D3D11/D3D12)
       │
       ▼
D3DMetal.framework (lib64/apple_gptk/wine/x86_64-windows/d3d11.dll)
       │  • Thin shim (~114 KB) → D3DMetal.framework
       │  • GPTK version determines Metal feature level
       ▼
Metal Framework → Apple Silicon GPU
```text

#### GPTK Versions & CrossOver

| CrossOver | Bundled D3DMetal | GPTK Equivalent | Metal Version |
|-----------|------------------|-----------------|---------------|
| 26.2/26.3 | 3.0 | GPTK 3.0 | Metal 3 |
| 27+ (future) | 4.x | GPTK 4.x | Metal 4 + MetalFX FG |

#### GPTK4 Installation (Optional, Advanced)

> **GPTK4 is macOS 27+ only.** On macOS 26, stay on bundled D3DMetal 3.0.

```bash

# 1. Download "Evaluation environment for Windows games 4.x" from Apple Developer

# 2. Mount DMG, note volume path (e.g., /Volumes/GamePortingToolkit4)

# 3. Apply to patched CrossOver copy:

GPTK_DIR="/Volumes/GamePortingToolkit4/redist/lib/external" ./scripts/swap-into-crossover.sh
```javascript

**What GPTK4 changes:** Upgrades D3DMetal 3.0 → 4.0 (DX12→Metal 4, MetalFX frame gen, HDR). **Does not affect DXMT path.**

#### When to Use D3DMetal

- Testing DX12 path (currently non-functional)
- Comparing Metal 4 features (HDR, frame gen) on macOS 27+
- Fallback if DXMT has regressions

---

### DXVK (D3D11 → Vulkan → MoltenVK)

Classic two-hop translation path.

#### Architecture

```text
Endfield.exe (D3D11)
       │
       ▼
DXVK (lib/dxvk/x86_64-windows/d3d11.dll)
       │  • D3D11 → Vulkan translation
       ▼
MoltenVK (lib64/libMoltenVK.dylib)
       │  • Vulkan → Metal translation
       ▼
Metal Framework → Apple Silicon GPU
```python

#### Characteristics

- **Heavy shader compilation stutter** — First-run compiles thousands of pipelines
- **No DLSS** — MetalFX not exposed through Vulkan path
- **EFMI mods fail** — 3DMigoto chain breaks
- **Higher CPU overhead** — Extra translation hop
- **Use case:** Fallback only; debugging Vulkan path issues

---

### MoltenVK (Native Vulkan Renderer)

Endfield's default Vulkan renderer runs through MoltenVK directly.

#### Requirements

- **MoltenVK 1.4.2+** — CrossOver 26.2 bundles 1.2.10 (has swapchain recreation bug)
- FineWine patches MoltenVK 1.4.2 (from mary-ext fork) — fixes:
  - GPU hang on Snowy Forest teleport (WindowServer kill)
  - TAAU/FSR3 artifacts near Recycling Stations
  - Stutter until pipeline cache builds

#### Configuration

```bash

# Launch with Vulkan renderer

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```python

#### Pipeline Cache Management

**After any MoltenVK update or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` change:**
```bash

# Delete stale cache (manual — not auto-cleared)

rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```bash
Stale cache causes: bushes/grass as stretched polygons, black meshes, wrong materials.

#### Known Vulkan Limitations

| Issue | Cause | Workaround |
|-------|-------|------------|
| `sampler` attribute out of bounds (0–15) | Push-descriptor sets exceed Metal's 16-slot limit | Usually unused permutations; ignore if not visible |
| No DLSS | MetalFX not exposed via Vulkan | Use TAAU / AMD FSR3 |
| FSR Frame Gen slower | Driver overhead | Disable Frame Generation |

---

## Bottle Configuration Reference

### cxbottle.conf Keys (CrossOver 26.3)

```ini
[EnvironmentVariables]
; Graphics backend: d3dmetal | dxmt | dxvk | wined3d (Auto if absent)
CX_GRAPHICS_BACKEND=dxmt

; Active backend (read-only, set by cxcompatdb.so)
CX_ACTIVE_GRAPHICS_BACKEND=dxmt

; DLSS/MetalFX for D3DMetal
D3DM_ENABLE_METALFX=1

; DLSS/MetalFX for DXMT (needs NGX fix)
DXMT_ENABLE_NVEXT=1

; MSync (Mach semaphore sync) — strongly recommended
WINEMSYNC=1

; High Resolution Mode (Retina 192 DPI) — causes white screen, leave OFF
; WINED3D_HIGHDPI=1

; Rosetta AVX advertisement — set by CrossOver wrapper automatically
; ROSETTA_ADVERTISE_AVX=1
```bash

### Scripted Bottle Creation

```bash

# Default: DXMT + DLSS + MSync

./scripts/create-bottle.sh

# Override backend

BACKEND=d3dmetal ./scripts/create-bottle.sh
BACKEND=dxvk ./scripts/create-bottle.sh

# Disable MSync (for launcher stability)

MSYNC=0 BACKEND=d3dmetal ./scripts/create-bottle.sh

# Enable Metal HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh
```sql

### Manual Bottle Setup (CrossOver GUI)

1. **Bottle → Advanced Settings → Graphics**
2. **Backend:** Select `DXMT` (recommended) or `D3DMetal`
3. **DLSS (MetalFX):** Enable for D3DMetal; for DXMT only with NGX fix
4. **MSync:** Enable
5. **High Resolution Mode:** **Disable** (causes white screen)

---

## Performance Tuning by Backend

### DXMT (Optimal Configuration)

```bash

# Launch flags

-force-d3d11

# In-game settings for 16 GB Macs

Graphics Quality: Custom
Resolution: 1080p or 70-80% render scale
FPS Cap: 60 (stable) or 120 (if sustained)
Texture Quality: Medium (main memory lever)
Volumetric Fog/Cloud: Low/Off
Shadow Quality: Very Low
DLSS: TAAU (stock) or DLSS Quality (with NGX fix)
FSR3: Native AA (if TAAU unavailable)
```bash

**Memory pressure indicators:**
```bash
sysctl vm.swapusage                    # Swap > 6 GB = pressure
memory_pressure | tail -1              # Free % < 20% = pressure
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

### D3DMetal (GPTK4 on macOS 27)

- Similar settings to DXMT
- Enable `D3DM_ENABLE_METALFX=1` for DLSS
- Expect ~30-40% higher RAM usage vs DXMT
- MetalFX Frame Generation available (test for stability)

### Vulkan (MoltenVK 1.4.2+)

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash
- Texture Quality: **High** (Vulkan uses ~half GPU memory of DX11)
- FSR3 Native AA recommended
- Disable FSR Frame Generation
- Delete `vulkan_pso_cache.bin` after MoltenVK updates

---

## Troubleshooting Graphics Issues

### White/Blank Screen After Game Update

**Cause:** Game update reset renderer to **DirectX 12** (default).
**Fix:** Re-select DirectX 11:
- Gryphline launcher → dropdown next to Start → **Launch with DirectX 11**
- Or ensure `-force-d3d11` in launch script

> **Do NOT** fix by overwriting `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — breaks `unityplayer.dll` init (error 1114).

### DXMT: DLSS Enables → Black Screen

**Cause:** Stock DXMT 0.80 NGX parameter bug.
**Fix:** Use **TAAU** or **AMD FSR3** until DXMT with [#235 fix](https://github.com/3Shain/dxmt/pull/235) is available.

### Vulkan
