# Graphics & Performance

Comprehensive guide to graphics backends, performance optimization, and rendering configuration for **Arknights: Endfield** on Apple Silicon via the patched CrossOver Wine build.

---

## Table of Contents

- [Overview](#overview)
- [Graphics Backends](#graphics-backends)
- [Renderer Selection](#renderer-selection)
- [GPTK4 / D3DMetal 4 Integration](#gptk4--d3dmetal-4-integration)
- [Performance Benchmarks](#performance-benchmarks)
- [Memory & Thermal Behavior](#memory--thermal-behavior)
- [Bottleneck Analysis](#bottleneck-analysis)
- [Optimization Tips](#optimization-tips)
- [Mod Compatibility (EFMI/3DMigoto)](#mod-compatibility-efmi3dmigoto)
- [Troubleshooting Graphics Issues](#troubleshooting-graphics-issues)
- [Related Documentation](#related-documentation)

---

## Overview

The Endfield_FineWine project enables **Arknights: Endfield** to run on Apple Silicon Macs by patching CrossOver's Wine to support the game's anti-cheat (ACE) and VMProtect/TenProtect protector. Once the game launches, graphics performance becomes the primary concern.

**Key architectural fact:** Endfield is a **Unity 2021.3.34f5 IL2CPP** game with a heavily customized renderer (not Unreal Engine 5). It offers three rendering backends:
- **Vulkan** (default)
- **DirectX 12**
- **DirectX 11**

On macOS, only **DirectX 11** and **Vulkan** work reliably through the translation layers. DirectX 12 fails due to `vkd3d`'s inability to compile the game's DXIL/SM6 shaders.

---

## Graphics Backends

CrossOver 26.x provides four distinct D3D11 implementations. Understanding their differences is critical for performance tuning.

### Backend Comparison Matrix

| Backend | Internal Name | Size | Architecture | DLSS/MetalFX | Best For |
|---------|---------------|------|--------------|--------------|----------|
| **DXMT** | `dxmt` | 4.7 MB | DirectX 11 → Metal (direct) | ✅ With NGX fix | **Maximum performance** |
| **D3DMetal** | `d3dmetal` | 114 KB | DirectX 11/12 → Metal (via GPTK) | ✅ Native | Stability, compatibility |
| **DXVK** | `dxvk` | 3.1 MB | DirectX 11 → Vulkan → MoltenVK | ❌ | Fallback only |
| **WineD3D** | `wined3d` | 425 KB | Wine's built-in D3D11 → Vulkan | ❌ | Debugging only |

### Backend Selection in CrossOver

Configure via **CrossOver → Bottle → Advanced Settings → Graphics**:

```ini

# cxbottle.conf keys (written by create-bottle.sh)

CX_GRAPHICS_BACKEND = "dxmt"        # d3dmetal | dxmt | dxvk | wined3d
DXMT_ENABLE_NVEXT   = "1"           # Enable DLSS via MetalFX on DXMT
D3DM_ENABLE_METALFX = "1"           # Enable DLSS via MetalFX on D3DMetal
WINEMSYNC           = "1"           # Enable MSync (Mach semaphore sync)
```python

> **Important:** The `CX_GRAPHICS_BACKEND` setting applies to **all applications in the bottle**. You cannot mix backends per-application.

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer** — DXMT maps D3D11 API calls almost 1:1 to Metal
2. **GPTK4 synergy** — Game Porting Toolkit 4 improves Metal shader compilation, benefiting DXMT's direct pipeline
3. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper chains correctly through DXMT
4. **Stable frame pacing** — No shader compilation stutter (unlike DXVK)
5. **50% less RAM** — DXMT uses ~8–12 GB vs D3DMetal's ~16 GB

---

## Renderer Selection

### The Critical Rule: Force DirectX 11

Endfield **defaults to Vulkan/DirectX 12**, which do not work optimally on CrossOver. You **must** force DirectX 11.

#### Method 1: Gryphline Launcher (GUI)

1. Open the Gryphline launcher in the patched CrossOver
2. Click the **dropdown arrow** next to the **Start** button
3. Select **"Launch with DirectX 11"**

#### Method 2: Launch Script (Recommended)

```bash

# Using the provided launch script (handles cleanup, args, logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Method 3: Environment Variable (Persistent)

Add to your shell profile or launch script:
```bash
export GFXARGS="-force-d3d11"
./scripts/launch-endfield.sh
```bash

### Vulkan Renderer (Alternative)

Vulkan works through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting.

```bash

# Launch with Vulkan renderer

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```python

**Vulkan-specific notes:**
- Requires **MoltenVK 1.4.2+** (CrossOver 26.2 bundles 1.2.10; the patcher upgrades to 1.4.2)
- No DLSS support (TAAU/FSR3 only)
- Uses ~50% less GPU memory than DX11
- First launch compiles shaders for ~10 minutes
- **Delete pipeline cache after MoltenVK updates:**
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

---

## GPTK4 / D3DMetal 4 Integration

Apple's **Game Porting Toolkit 4** (released June 2026) upgrades D3DMetal **3.0 → 4.0**, adding:
- DirectX 12 → Metal 4 translation
- MetalFX frame generation
- HDR support

### Do You Need GPTK4?

| Scenario | Recommendation |
|----------|----------------|
| Using **DXMT backend** (`CX_GRAPHICS_BACKEND=dxmt`) | **Not required** — DXMT has its own D3D11→Metal implementation |
| Using **D3DMetal backend** | **Highly recommended** for best DX12 performance |
| macOS 26 (Sequoia) | Stay on bundled D3DMetal 3.0 |
| macOS 27 (Tahoe) + CrossOver 26.3 | GPTK4 4.0b2 tested working |

### Installing GPTK4 (Optional)

> **Legal:** GPTK is evaluation-only software. Download it yourself; this project cannot redistribute it.

#### Via FineWine Patcher.app (Easiest)

1. Download "Evaluation environment for Windows games 4.x" from [Apple Developer](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
2. Mount the DMG
3. In Patcher.app, enable **"GPTK4 / D3DMetal"** step and point to the mounted volume

#### Manual Installation

```bash

# Mount GPTK4 DMG first, then:

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or manually:

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/<GPTK volume>"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd -
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

#### Via CXPatcher / Procyon (Alternative)

- [CXPatcher](https://github.com/italomandara/CXPatcher) — drag CrossOver in, enable "Integrate D3DMetal (GPTK)", point at GPTK DMG
- [Procyon](https://github.com/italomandara/Procyon) — successor with GPTK4 support
- **Apply both:** Run `swap-into-crossover.sh` on the CXPatcher/Procyon output to add anti-cheat patches

---

## Performance Benchmarks

### Test Configuration (Reference)

- **Hardware:** Apple M4 Pro (12-core: 8P + 4E), 24 GB Unified Memory
- **OS:** macOS 27.0 (Tahoe)
- **CrossOver:** 26.3.0
- **Game:** Arknights: Endfield 1.5.3
- **Settings:** Max, DXMT + `-force-d3d11` + TAAU

### Frame Rate Targets by Hardware Tier

| Mac Tier | Configuration | Expected FPS | Notes |
|----------|---------------|--------------|-------|
| **M4 Pro / M3 Pro / M4 Max** (24 GB+) | Max, DXMT + `-force-d3d11` + TAAU | **~120 FPS** | Occasional minor stutters |
| **M4 Pro / M3 Pro** (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS | Higher memory usage |
| **Base M3** (8-core, 24 GB) | Custom, cap 60 FPS, 1080p-class | ~45–60 FPS | GPU-bound above 1440p |
| **Base M1/M2/M3/M4** (16 GB) | Medium/Low, DXMT + TAAU | ~45–60 FPS | Memory constrained |
| **MacBook Air** (any chip) | ❌ **Not recommended** | — | No active cooling |

> ⚠️ **MacBook Air is OFF-LIMITS** — sustained Rosetta 2 translation causes severe thermal throttling.

### Measured Performance: DXMT vs D3DMetal (M4 Pro, 24 GB)

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|--------|---------------------------|----------------------|
| **RAM Usage** | ~16 GB | **~8–12 GB** (50% reduction) |
| **Max Settings FPS** | Playable but lower | **120 FPS** |
| **Shader Stutters** | Occasional | Less frequent |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS with NGX fix |
| **Mod Support** | ✅ | ✅ |
| **CPU Cores Used** | ~4 cores | ~4 cores |

### Base M3 (8-core, 24 GB) Deep Dive

Measured on MacBook Pro 14" (Mac15,3), macOS 27.2, patched CrossOver 26.3 + GPTK4:

| Metric | Value |
|--------|-------|
| GPU Utilization | 67–99% |
| GPU Memory In Use | ~6.2 GB |
| `Endfield.exe` Physical Footprint | **~11.8 GB** |
| Free Memory / Compressor | ~32–151 MB free, **~9.3 GB compressed** |
| Page-ins | ~1,300/s sustained |
| Load Average | **13–16** on 8 cores |
| Game CPU (`ps`) | 265–352% |
| `MTLCompilerService` | **126–218% CPU, continuous** |

**Two stacked bottlenecks on 8-core M3:**
1. **Pipeline-compilation stutter** — `MTLCompilerService` dominates profiles; first-seen shaders compile synchronously
2. **Memory-reclaim stalls** — <150 MB free + 9 GB compressed = continuous compression/decompression micro-stalls

---

## Memory & Thermal Behavior

### Thermal Profile

- **CPU:** Expect **~90 °C** sustained on actively cooled machines (MacBook Pro, Mac Studio, Mac mini)
- **Design limit:** Apple Silicon operates up to 100–105 °C before hard throttling
- **90 °C is normal** for this workload — Rosetta 2 JIT + Unity main thread pegs cores at 100%

### Memory Pressure (Unified Memory Architecture)

- **GPU VRAM allocations (5–6 GB) share physical RAM** with system and game
- **Even M4 Pro experiences significant swap pressure** under sustained play
- **Quit background apps** (browsers, Discord, Creative Cloud, AI assistants) before launching

### 16 GB Macs: The Memory-Pressure Freeze

On 16 GB machines, a specific failure mode occurs:
1. Swap climbs past ~6 GB
2. Free memory approaches zero
3. **Picture freezes while sound continues playing**
4. GPU memory collapses from 5+ GB to ~0.4 GB
5. **Never recovers** — must force-quit `Endfield.exe` and relaunch

**Early warning:** `sysctl vm.swapusage` showing >6 GB swap with near-zero free memory.

---

## Bottleneck Summary

Gameplay performance is **overwhelmingly CPU and RAM bound**, not GPU:

| Rank | Bottleneck | Impact |
|------|------------|--------|
| **1** | **Rosetta 2 JIT overhead** | VMProtect obfuscation → 100k+ unique instruction blocks → massive JIT compilation |
| **2** | **Unity IL2CPP single-threaded render dispatch** | Main thread at ~100% sustained on one core |
| **3** | **Unified memory pressure** | 5–6 GB GPU VRAM competes with OS/game for same RAM pool |

> The GPU is rarely the limiter — even on base M3, GPU sits at 55–65% busy while CPU is the constraint.

---

## Optimization Tips

### Immediate Wins (Zero Cost)

```bash

# 1. Close everything unnecessary before launching

# Browsers, Discord, Slack, Creative Cloud, AI apps, etc.

# 2. Cap frame rate (reduces GPU contention, steadies pacing)

# In-game: Settings → Graphics → Frame Rate Limit → 60

# Or via D3DMetal: export D3DM_MAX_FPS=60

# 3. Use DXMT backend (half the RAM of D3DMetal)

# CrossOver → Bottle → Advanced → Graphics → DXMT

# 4. Launch with -force-d3d11 (avoids broken DX12 path)

./scripts/launch-endfield.sh
```text

### In-Game Settings Priority (16 GB Macs)

| Priority | Setting | Recommendation | Reason |
|----------|---------|----------------|--------|
| **1** | Texture Quality | **Low / Medium** | Main *memory* lever — textures live in unified memory |
| **2** | Shadow Quality | Very Low | Adds draw calls → main thread work |
| **3** | Volumetric Fog / Cloud | Off / Very Low | Most expensive GPU effects |
| **4** | Scene / Ambient Details | Low | Draw call reduction |
| **5** | Vegetation Density | Low | Draw call reduction |
| **6** | Resolution / Render Scale | 1080p / 70–80% | GPU work (GPU has headroom) |
| **
