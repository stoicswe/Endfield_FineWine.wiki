# Graphics Backends — Engineering Reference

> **Part of:** [Endfield_FineWine Engineering Reference](../README.md) → [Technical Architecture](technical.md) → Graphics Backends
>
> **Status:** ✅ Validated on CrossOver 26.3 / macOS 27.0 (M4 Pro) and CrossOver 26.2 / macOS 26.5 (M3)
>
> **Last Updated:** 2026-09-23

---

## Overview

Arknights: Endfield is a **Unity 2021.3.34f5 IL2CPP** title with a heavily customised rendering pipeline. On macOS under CrossOver, the game's DirectX/Vulkan commands must be translated to Apple's Metal API. CrossOver 26.x provides **four distinct translation paths**, each with different performance characteristics, compatibility, and requirements.

> **Critical Constraint:** Endfield **must run in DirectX 11 mode** (`-force-d3d11`). The game defaults to Vulkan/DirectX 12, which either fail to render (DX12 → `vkd3d` cannot compile the game's DXIL/SM6 shaders) or require a newer MoltenVK than CrossOver ships. The graphics backend selection in CrossOver's bottle settings **does not** override the game's renderer choice — you must launch with `-force-d3d11` (via the Gryphline launcher's "Launch with DirectX 11" dropdown or the launch script).

---

## Backend Comparison Matrix

| Backend | CrossOver Setting (`CX_GRAPHICS_BACKEND`) | Translation Path | DX11 Support | DX12 Support | Vulkan Support | DLSS/MetalFX | Mod Support (EFMI) | RAM Usage (M4 Pro) | Max Settings FPS |
|---------|-------------------------------------------|------------------|--------------|--------------|----------------|--------------|---------------------|---------------------|------------------|
| **DXMT** ⭐ | `dxmt` | D3D11 → Metal (direct) | ✅ Native | ❌ | ❌ | ❌ (use TAAU/FSR3) | ✅ Working | **~8–12 GB** | **~120 FPS** |
| **D3DMetal** | `d3dmetal` | D3D11/12 → Metal (via GPTK) | ✅ Via shim | ✅ Native | ❌ | ✅ MetalFX (spoofed) | ✅ Working | ~16 GB | ~60 FPS |
| **DXVK** | `dxvk` | D3D11 → Vulkan → MoltenVK → Metal | ✅ Native | ❌ | ❌ | ❌ | ❌ Fails | Higher | Lower |
| **WineD3D** | `wined3d` | D3D11 → OpenGL → Metal (via MoltenVK) | ✅ Builtin | ❌ | ❌ | ❌ | ❌ | Highest | Lowest |

> **⭐ Recommended:** **DXMT + `-force-d3d11` + GPTK4** — best performance, lowest memory, stable frame pacing.

---

## Detailed Backend Analysis

### 1. DXMT (DirectX 11 → Metal Translation) — **Recommended**

**What it is:** CrossOver's built-in D3D11-to-Metal translation layer (based on [3Shain/dxmt](https://github.com/3Shain/dxmt), open source, CodeWeavers-funded). Maps D3D11 API calls almost 1:1 to Metal with a thin shader converter (`airconv`: DXBC → LLVM IR / Apple AIR).

**Location in CrossOver bundle:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/dxmt/x86_64-windows/d3d11.dll
```bash
Size: **~4.7 MB** (full native implementation, not a shim)

**Dependencies in same directory:** `d3d10core.dll`, `dxgi.dll`, `nvapi64.dll`, `nvngx.dll`, `winemetal.dll` + unix-side `winemetal.so`

**Configuration:**
```bash

# In bottle's cxbottle.conf (set by create-bottle.sh)

CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1          # Enables DLSS/MetalFX toggle in DXMT
WINEMSYNC=1                  # Mach semaphore sync (recommended)
```bash

**Launch requirement:** Game **must** be started with `-force-d3d11`:
```bash

# Via launch script (adds -force-d3d11 automatically)

./scripts/launch-endfield.sh

# Or manually

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

**Why DXMT wins for Endfield:**
1. **Thinner translation layer** — Direct D3D11→Metal mapping avoids D3DMetal's heavier abstraction
2. **GPTK4 synergy** — Game Porting Toolkit 4 improves Metal shader compilation/resource management, benefiting DXMT's direct pipeline disproportionately
3. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper correctly chains through DXMT's D3D11 implementation
4. **Stable frame pacing** — No shader compilation stutter (unlike DXVK)
5. **50% less RAM** — ~8–12 GB vs D3DMetal's ~16 GB, making 16 GB Macs viable

**Upscaling options (DXMT path):**
| Method | Works? | Notes |
|--------|--------|-------|
| **TAAU** (Temporal AA Upscaling) | ✅ | Built into engine, zero dependencies |
| **AMD FSR3** | ✅ | Shader-based, works on any GPU |
| **NVIDIA DLSS** | ❌ | **Black screen** — requires real NVIDIA tensor cores; MetalFX spoof not available through DXMT code path |

---

### 2. D3DMetal (Apple Game Porting Toolkit) — **Fallback / DX12 Path**

**What it is:** Apple's closed-source `D3DMetal.framework` translating **both D3D11 and D3D12 directly to Metal**, skipping Vulkan entirely. CrossOver 26 bundles **D3DMetal 3.0** (GPTK 3.0 era). **GPTK4 upgrades this to D3DMetal 4.0** (DirectX 12 → Metal 4, MetalFX frame generation, HDR).

**Location in CrossOver bundle:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/wine/x86_64-windows/d3d11.dll
```bash
Size: **~114 KB** (thin forwarder shim into `D3DMetal.framework`)

**Configuration:**
```bash

# In bottle's cxbottle.conf

CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1        # Enables DLSS-powered-by-MetalFX (D3DMetal only)
WINEMSYNC=1
```bash

**GPTK4 Installation (Optional but Highly Recommended):**
> Apple's GPTK is evaluation-only software — **download it yourself; you may not redistribute it**.

```bash

# 1. Download "Evaluation environment for Windows games 4.x" DMG from:

# https://developer.apple.com/download/all/?q=game%20porting%20toolkit

# (Free Apple Developer account required)

# 2. Mount the DMG, then apply to patched CrossOver copy:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or manually:

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/<mounted GPTK volume>"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Caveats:**
- **GPTK4 requires macOS 27 (beta) + Metal 4**. On macOS 26, stay on bundled D3DMetal 3.0.
- **DLSS via MetalFX** only works on D3DMetal path — not available through DXMT.
- Higher CPU overhead due to GPU-sync model; ~16 GB RAM usage.
- D3D12 path: Endfield's DXIL/SM6 shaders fail to compile under `vkd3d` → white screen. D3DMetal is the only path that *can* run DX12, but Endfield's DX12 mode is not validated.

---

### 3. DXVK (D3D11 → Vulkan → MoltenVK) — **Not Recommended**

**What it is:** Classic two-hop translation: DirectX 11 → Vulkan (DXVK) → Metal (MoltenVK). CrossOver 26 bundles DXVK and MoltenVK 1.2.10.

**Location:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/dxvk/x86_64-windows/d3d11.dll
```bash
Size: **~3.1 MB**

**Configuration:**
```bash
CX_GRAPHICS_BACKEND=dxvk
WINEMSYNC=1
```python

**Problems for Endfield:**
- **Shader compilation stutter** — Extremely slow first-time pipeline compilation
- **EFMI injection fails** — Mod loader cannot hook correctly
- **No DLSS/MetalFX** — Upscaling limited to TAAU/FSR3
- **Extra translation hop** — Adds latency and memory overhead
- **MoltenVK version** — CrossOver's bundled 1.2.10 has swapchain recreation bug (black screen after FPS/V-Sync change). Upgrading to 1.4.2+ helps but doesn't match DXMT performance.

---

### 4. WineD3D (Built-in Wine D3D11 → OpenGL) — **Avoid**

**What it is:** Wine's own D3D11 implementation translating to OpenGL, which then goes through MoltenVK to Metal. Slowest path, highest memory, no modern features.

**Configuration:**
```bash
CX_GRAPHICS_BACKEND=wined3d
```bash

**Only use for:** Debugging/comparison. Not playable for Endfield.

---

## Selecting a Backend in CrossOver 26

### Via GUI (CrossOver_Endfield_Patch.app)

1. Open **CrossOver_Endfield_Patch.app** (not stock CrossOver)
2. Select **Arknights Endfield** bottle
3. Click **Advanced Settings** → **Graphics**
4. Set **Graphics Backend** to **DXMT**
5. Enable **DLSS (MetalFX)** → **On** (sets `DXMT_ENABLE_NVEXT=1`)
6. Enable **MSync** → **On** (sets `WINEMSYNC=1`)
7. **High Resolution Mode** → **Off** (causes white screen, [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

### Via Script (Automated)

```bash
./scripts/create-bottle.sh

# Creates "Arknights Endfield" bottle with:

# - Windows 11 64-bit

# - CX_GRAPHICS_BACKEND=dxmt

# - DXMT_ENABLE_NVEXT=1

# - WINEMSYNC=1

# - High Resolution Mode = off

```text

### Via `cxbottle.conf` (Manual)

```ini

# ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf

[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```bash

### Verification

Launch with debug logging to confirm backend selection:
```bash
DEBUG=light ./scripts/launch-endfield.sh 2>&1 | grep "graphics backend"

# Expected: "set_graphics_backend using dxmt as the graphics backend"

```bash

---

## GPTK4 Integration Details

### What GPTK4 Provides

| Feature | GPTK3 (CrossOver 26 bundled) | GPTK4 (Manual Install) |
|---------|------------------------------|------------------------|
| D3DMetal Version | 3.0 | 4.0b2 |
| DirectX 12 → Metal | Metal 3 | **Metal 4** |
| MetalFX Frame Gen | Basic | **Enhanced** |
| HDR Support | Limited | **Full** |
| Shader Compilation | Standard | **Optimised** |
| RAM Usage (Endfield) | ~16 GB | **~8–12 GB** |
| Max FPS (M4 Pro) | ~60 FPS | **~120 FPS** |

### When to Install GPTK4

- **macOS 27 (beta) or later** — GPTK4 targets Metal 4 APIs only available on macOS 27+
- **You want maximum performance** — 2× FPS, 50% RAM reduction
- **You have 16 GB RAM** — GPTK4 makes Endfield playable on 16 GB machines

### When to Stay on Bundled D3DMetal 3.0

- **macOS 26 (Sequoia) or earlier** — GPTK4 not compatible
- **Stability over peak performance** — Bundled version is tested with CrossOver 26.3
- **You don't want to manage DMG mounts** — GPTK4 requires manual DMG handling

### Reverting GPTK4

```bash

# Rebuild patched app without GPTK4 (uses bundled D3DMetal 3.0)

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

---

## Performance Benchmarks (Measured)

### Test Machine: Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3

| Configuration | RAM Usage | GPU Memory | GPU Utilisation | Avg FPS (Max Settings) | Notes |
|---------------|-----------|------------|-----------------|------------------------|-------|
| **DXMT + GPTK4 + `-force-d3d11`** | **8–12 GB** | 5–6 GB | 55–65% | **~120 FPS** | Occasional minor shader stutters |
| DXMT + Bundled D3DMetal 3.0 + `-force-d3d11` | 10–14 GB | 5–6 GB | 50–60% | ~90 FPS | Good, but more memory pressure |
| D3DMetal 3.0 + `-force-metal` | ~16 GB | 5–6 GB | 56% | ~60 FPS | Higher CPU overhead |
| D3DMetal 4.0b2 (GPTK4) + `-force-d3d11` | 12–14 GB | 5–6 GB | 54–66% | ~80 FPS | Better than 3.0, but DXMT still wins |
| DXVK + MoltenVK
