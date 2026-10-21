# Graphics Backends — Engineering Reference

> **Part of:** [Endfield_FineWine Engineering Reference](../README.md)  
> **Related:** [Installation Guide](../installation.md) · [Performance Analysis](../performance.md) · [Technical Architecture](../technical.md) · [Troubleshooting](../troubleshooting.md)

---

## Overview

Endfield_FineWine supports multiple graphics translation backends to run Arknights: Endfield's DirectX 11/Vulkan renderer on Apple Silicon. This document provides a comprehensive technical reference for each backend, their architecture, configuration, and trade-offs.

### Backend Comparison Matrix

| Backend | Translation Path | DX11 Support | DX12 Support | Vulkan Support | DLSS/FSR | Maturity | Recommended For |
|---------|-----------------|--------------|--------------|----------------|----------|----------|-----------------|
| **DXMT** | DX11 → Metal | ✅ Native | ❌ | ❌ | TAAU/FSR3 (DLSS via MetalFX*) | High | **Primary choice** — best performance, lowest memory |
| **D3DMetal** | DX11/12 → Metal | ✅ Via GPTK | ✅ Native | ❌ | DLSS via MetalFX | High | Fallback, DX12 titles |
| **DXVK** | DX11 → Vulkan → Metal | ✅ Native | ❌ | ✅ Native | FSR only | Medium | Vulkan-native titles |
| **MoltenVK** | Vulkan → Metal | ❌ | ❌ | ✅ Native | FSR only | High | Native Vulkan games |

> **\* DLSS on DXMT:** Requires DXMT with the [NGX resource-parameter fix](https://github.com/3Shain/dxmt/pull/235). CrossOver 26.3's bundled DXMT 0.80 lacks this fix — use **TAAU** or **AMD FSR3** instead.

---

## DXMT (DirectX 11 → Metal Translation)

### Architecture

DXMT (`3Shain/dxmt`) is a **direct D3D11-to-Metal translation layer** that maps D3D11 API calls almost 1:1 to Metal. It bypasses the Vulkan intermediate layer entirely.

```json
Endfield.exe (DX11 via -force-d3d11)
       │
       ▼
DXMT (lib/dxmt/x86_64-windows/d3d11.dll)
       │  ├── d3d10core.dll
       │  ├── dxgi.dll
       │  ├── nvapi64.dll / nvngx.dll (DLSS)
       │  └── winemetal.dll + winemetal.so (Metal backend)
       ▼
Metal Framework / Apple Silicon GPU
```json

### Key Characteristics

| Property | Details |
|----------|---------|
| **Translation Scope** | D3D11.1 feature level only (no D3D12) |
| **Shader Compiler** | `airconv` — DXBC → LLVM IR → Apple AIR → Metal |
| **Memory Model** | Direct Metal resource management; ~50% less RAM than D3DMetal |
| **DLSS Support** | Via `nvngx.dll` → MetalFX Temporal (requires NGX fix) |
| **Upscaling Options** | TAAU, AMD FSR3, DLSS (with fixed DXMT) |
| **CrossOver Version** | Bundled since CrossOver 26 (v0.72); 26.3 ships v0.80 |

### Configuration

**Bottle Settings (`cxbottle.conf`):**
```ini
CX_GRAPHICS_BACKEND = "dxmt"
DXMT_ENABLE_NVEXT = "1"          # Enable DLSS/MetalFX (requires fixed DXMT)
WINEMSYNC = "1"                  # Recommended for frame pacing
```bash

**Launch Flags:**
```bash

# Required: force Unity to use DX11 renderer

-force-d3d11

# Optional: explicit backend selection (redundant if bottle configured)

CX_GRAPHICS_BACKEND=dxmt
```yaml

### Performance Profile (M4 Pro, 24 GB, macOS 27.0)

| Metric | Value |
|--------|-------|
| **Max Settings FPS** | ~120 FPS |
| **RAM Usage** | 8–12 GB |
| **GPU Utilization** | 60–80% |
| **Shader Stutters** | Occasional (diminishes with cache warm-up) |
| **Mod Support (EFMI)** | ✅ Working |

### Known Issues & Workarounds

| Issue | Cause | Workaround |
|-------|-------|------------|
| **Black screen with DLSS** | NGX resource-parameter bug in DXMT 0.80 | Use TAAU or AMD FSR3; wait for DXMT fix |
| **First-launch shader stutter** | Pipeline compilation on first encounter | Play through areas once; cache persists |
| **No D3D12 support** | DXMT is D3D11-only | Use D3DMetal backend for DX12 titles |

---

## D3DMetal (Game Porting Toolkit / GPTK)

### Architecture

D3DMetal is Apple's **closed-source DirectX-to-Metal translator** distributed via the Game Porting Toolkit (GPTK). It translates both D3D11 and D3D12 directly to Metal.

```text
Endfield.exe (DX11 or DX12)
       │
       ▼
D3DMetal.framework (lib64/apple_gptk/wine/x86_64-windows/d3d11.dll — 114 KB shim)
       │
       ▼
Metal Framework / Apple Silicon GPU
```python

### GPTK Versions

| GPTK Version | D3DMetal Version | Metal Version | CrossOver Bundled | Status |
|--------------|------------------|---------------|-------------------|--------|
| GPTK 3.x | 3.0 | Metal 3 | CrossOver 26.x | **Default** |
| GPTK 4.x | 4.0 | Metal 4 | **Not bundled** (manual install) | Optional upgrade |

> **Important:** GPTK4 requires **macOS 27 (beta)**. On macOS 26, stay on bundled D3DMetal 3.0.

### Installation (Optional)

```bash

# 1. Download "Evaluation environment for Windows games 4.x" DMG from Apple Developer

# 2. Mount the DMG

# 3. Apply to patched CrossOver copy:

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or use FineWine Patcher.app → "Automated Setup" → optional GPTK4 step

```yaml

### Configuration

**Bottle Settings:**
```ini
CX_GRAPHICS_BACKEND = "d3dmetal"
D3DM_ENABLE_METALFX = "1"        # Enable DLSS via MetalFX
WINEMSYNC = "1"
```text

### Performance Profile

| Metric | D3DMetal 3.0 | D3DMetal 4.0 (GPTK4) |
|--------|--------------|----------------------|
| **Max Settings FPS** | ~60 FPS | ~70–80 FPS (est.) |
| **RAM Usage** | ~16 GB | ~14 GB (est.) |
| **DLSS Support** | ✅ Via MetalFX | ✅ Enhanced |
| **Frame Generation** | ❌ | ✅ MetalFX FG |
| **HDR Support** | Limited | ✅ Full |

### Trade-offs vs DXMT

| Factor | DXMT | D3DMetal |
|--------|------|----------|
| **DX11 Performance** | ⭐⭐⭐ Best | ⭐⭐ Good |
| **DX12 Support** | ❌ | ✅ Native |
| **Memory Usage** | Low (8–12 GB) | High (~16 GB) |
| **DLSS Stability** | Needs fixed build | Stable (GPTK3+) |
| **Open Source** | ✅ | ❌ (Apple proprietary) |
| **Mod Compatibility** | ✅ | ✅ |

---

## DXVK (DirectX 11 → Vulkan → MoltenVK)

### Architecture

DXVK translates D3D11/D3D10 to Vulkan, which then runs through MoltenVK (Vulkan → Metal).

```text
Endfield.exe (DX11 via -force-d3d11)
       │
       ▼
DXVK (lib/dxvk/x86_64-windows/d3d11.dll)
       │
       ▼
MoltenVK (lib64/libMoltenVK.dylib) → Metal
```yaml

### Configuration

**Bottle Settings:**
```ini
CX_GRAPHICS_BACKEND = "dxvk"
WINEMSYNC = "1"

# No DLSS support

```text

### Performance Profile

| Metric | Value |
|--------|-------|
| **Max Settings FPS** | ~40–50 FPS |
| **RAM Usage** | ~10–14 GB |
| **Shader Compilation** | Heavy stutter (first run ~10 min) |
| **DLSS Support** | ❌ |
| **FSR Support** | ✅ AMD FSR3 |
| **Mod Support (EFMI)** | ❌ Fails to load |

### When to Use DXVK

- Debugging DXMT/D3DMetal issues
- Games that specifically require Vulkan path
- Comparison baseline

---

## MoltenVK (Native Vulkan → Metal)

### Architecture

For games with native Vulkan renderers (Endfield defaults to Vulkan), MoltenVK translates Vulkan directly to Metal.

```text
Endfield.exe (Vulkan native)
       │
       ▼
MoltenVK (lib64/libMoltenVK.dylib) → Metal
```python

### Version Requirements

| MoltenVK Version | Status | Notes |
|------------------|--------|-------|
| **1.2.10** (CrossOver 26.2 bundled) | ❌ Broken | Black screen after swapchain recreation |
| **1.4.2+** | ✅ Working | Fixes swapchain bug ([#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)) |
| **Patched (this repo)** | ✅ Best | Fixes Snowy Forest GPU hang, TAAU artifacts, pipeline cache stutter |

### Installation

The FineWine Patcher bundles the patched MoltenVK 1.4.2. For manual builds:

```bash

# Build patched MoltenVK (requires full Xcode)

./scripts/build-moltenvk.sh

# Package and apply

./scripts/package.sh
./scripts/apply-modules.sh
```bash

### Configuration

**Launch Flag:**
```bash
-force-vulkan
```bash

**Environment Variables (optional):**
```bash
MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS=1   # May improve performance
MVK_CONFIG_LOG_LEVEL=3                    # Debug logging
```bash

### Performance Profile (16 GB M4, CrossOver 26.2)

| Metric | Stock 1.4.2 | Patched (this repo) |
|--------|-------------|---------------------|
| **RAM Usage** | 8.7–9.0 GB | Similar |
| **GPU Memory** | 2.8–3.6 GB | Similar |
| **GPU Utilization** | 39–98% | Similar |
| **Swap Usage** | 5.6 GB flat | Similar |
| **Snowy Forest** | ❌ GPU hang → logout | ✅ Fixed |
| **TAAU/FSR3 Artifacts** | Present | ✅ Fixed |
| **Pipeline Cache Stutter** | Present | ✅ Reduced |

### Pipeline Cache Management

**Critical:** After updating MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, **delete the Vulkan pipeline cache**:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The cache is compiled per-MoltenVK-build; stale entries cause rendering corruption (stretched polygons, missing bushes/grass).

---

## Backend Selection Guide

### Decision Flowchart

```sql
START: What renderer does the game use?
│
├─► Game runs in DX11 (forced via -force-d3d11)
│   │
│   ├─► Want best performance & lowest memory?
│   │   └─► USE DXMT (recommended)
│   │
│   ├─► Need DLSS on stock CrossOver 26.3?
│   │   └─► USE D3DMetal (GPTK3 bundled) or wait for DXMT fix
│   │
│   └─► Running DX12 title?
│       └─► USE D3DMetal (GPTK4 recommended)
│
├─► Game runs in Vulkan (native)
│   │
│   ├─► Want to test Vulkan path?
│   │   └─► USE MoltenVK (patched version required)
│   │
│   └─► Prefer DX11 translation?
│       └─► Force -force-d3d11 → USE DXMT
│
└─► Game runs in DX12 (native)
    └─► USE D3DMetal (GPTK4 required for Metal 4)
```bash

### Recommended Configuration (October 2026)

```bash

# Bottle: Arknights Endfield (Windows 11 64-bit)

CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1          # Enable when DXMT has NGX fix
WINEMSYNC=1

# Launch:

-force-d3d11

# Upscaling (stock DXMT 0.80):

# In-game: TAAU or AMD FSR3

# With fixed DXMT: DLSS Quality/Balanced

```text

---

## GPTK Integration Details

### What GPTK Provides

| Component | Path in CrossOver | Purpose |
|-----------|-------------------|---------|
| `D3DMetal.framework` | `lib64/apple_gptk/external/D3DMetal.framework` | Core DX→Metal translator |
| `libd3dshared.dylib` | `lib64/apple_gptk/external/libd3dshared.dylib` | Shared D3D utilities |
| Wine glue DLLs | `lib64/apple_gptk/wine/x86_64-windows/` | `d3d11.dll`, `d3d12.dll`, `dxgi.dll` shims |

### What GPTK Does NOT Provide

- ❌ **DXMT** — separate open-source project
- ❌ **MoltenVK** — separate Khronos project
- ❌ **DXVK** — separate Valve/Community project
- ❌ **Vulkan ICD** — MoltenVK provides this

### GPTK4 Installation Caveats

```bash

# WRONG: Don't copy the DMG's wine/ DLLs

# cp -r /Volumes/GPTK/redist/lib/wine/* .../lib64/apple_gptk/wine/  # BREAKS unityplayer.dll (error 1114)

# CORRECT: Only copy external/ payload

ditto --noextattr --noqtn /Volumes/GPTK/redist/lib/external/ .../lib64/apple_gptk/external/
```bash

### Verification

```bash

# Check which D3DMetal is loaded

grep "using.*as the graphics backend" ~/endfield-debug/*/cxlog.txt

# Should show: "using d3dmetal as the graphics backend" or "using dxmt as the graphics backend"

# Verify GPTK4 framework version

otool -L /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gpt
