# graphics_and_performance

## Overview

This page covers the graphics configuration, performance optimization, and backend selection for running **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine build from the Endfield_FineWine project. After successfully launching the game (past the VMProtect/TenProtect protector and ACE anti-cheat), proper graphics configuration is essential for playable frame rates and stability.

> **Note:** This documentation assumes you have [successfully launched the game](installation.md) and reached the login screen. If you haven't yet gotten the game running, start with the [installation guide](installation.md).

## Graphics Backend Selection

CrossOver 26.x exposes five per-bottle graphics backends accessible via **Advanced Settings → Graphics** or the `CX_GRAPHICS_BACKEND` environment variable:

| Backend | Flag | Rendering | Mod Support (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | Recommended. Smooth, fast, with GPTK4 patch. Uses DXMT (D3D11→Metal) translation layer. |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path. |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it. |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter; EFMI injection fails. |
| **Wine (wined3d)** | Auto/default | ⚠️ 2D only | N/A | N/A | Black/grey screen — no 3D rendering without `-force-d3d11`. |

### How to Select a Backend

**Via CrossOver GUI:**
1. Open **CrossOver_Endfield_Patch** (not stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Click **Advanced Settings → Graphics**
4. Choose your desired backend

**Via command line:**
```bash

# DXMT (recommended)

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# D3DMetal

CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh

# DXVK

CX_GRAPHICS_BACKEND=dxvk ./scripts/launch-endfield.sh
```python

> **Important:** The backend is set per-bottle and persists in `cxbottle.conf`. Changes apply to all apps in the bottle.

## The DirectX 11 Requirement

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan/DX12, and under CrossOver 26.3 both fail:

- **DX12** → `vkd3d` can't compile the game's DXIL/SM6 shaders → white screen (`Cannot load DXIL conversion library`)
- **Native Vulkan** → CrossOver's bundled MoltenVK (1.2.10) has a swapchain recreation bug → black window after FPS/V-Sync changes

**Fix:** Set the renderer to **DirectX 11** in the launcher's / in-game graphics settings (persists in `Software\\Gryphline\\Endfield`). Use one of these methods:

- **Gryphline launcher:** Select **"Launch with DirectX 11"** from the dropdown next to the Start button (passes `-force-d3d11`)
- **Direct launch:** `./scripts/launch-endfield.sh` or `Endfield.exe -force-d3d11`

> **⚠️ A game update can reset the renderer back to Vulkan/DX12** → white screen returns. Re-select DirectX 11.

## GPTK4 (Game Porting Toolkit 4) — Optional but Highly Recommended

> **Apple's GPTK is evaluation-only software — download it yourself.** This repo cannot bundle or redistribute GPTK.

### Why GPTK4 Matters

- **Performance gains:** The 120 FPS benchmark and ~50% RAM reduction (~8–12 GB vs ~16 GB) were achieved with GPTK4 installed
- **D3DMetal 4:** GPTK4 upgrades bundled D3DMetal 3.0 → 4.0 (DirectX 12 → Metal 4, MetalFX frame-generation, HDR)
- **DXMT synergy:** GPTK4 patch improves Metal shader compilation and resource management, benefiting DXMT's direct pipeline more than D3DMetal's internal pipeline

### How to Install GPTK4

**Option 1: FineWine Patcher.app (recommended)**
1. Download GPTK from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the *"Evaluation environment for Windows games …"* DMG
3. Run the patcher's optional **GPTK4 / D3DMetal** step (reads the DMG you supplied, never bundles it)

**Option 2: Manual via `swap-into-crossover.sh`**
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Option 3: CXPatcher / Procyon**
- Use [CXPatcher](https://github.com/italomandara/CXPatcher) or its successor [Procyon](https://github.com/italomandara/Procyon)
- Drag your CrossOver app in, enable "Integrate D3DMetal (GPTK)", point at your GPTK DMG

### Caveats

- **GPTK4 wants macOS 27 (beta)** + Metal 4. On **macOS 26**, stay on the bundled D3DMetal 3.0
- Keep `-old` / `external.cxorig` backups and be ready to revert (`SKIP_GPTK=1 ./scripts/swap-into-crossover.sh`)
- GPTK4 installed with CrossOver 26.3: D3DMetal **4.0b2** runs Endfield in DX11 mode on M4 / macOS 27.0 (verified 2026-09-23)

## Performance Targets & Real-World Numbers

### Reference Machine: Apple M4 Pro (12-core, 24 GB RAM), macOS 27.0, CrossOver 26.3

| Configuration | Expected FPS | Notes |
|---|---|---|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | **~120 FPS** (Max settings, occasional minor stutters) | DXMT + `-force-d3d11` + GPTK4 |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | ~60 FPS | Medium, 100% render scale, D3DMetal |
| **Base M1 / M2 / M3 / M4 (16 GB)** | ~45–60 FPS | Medium/Low, DXMT + `-force-d3d11` + GPTK4 |
| **MacBook Air (any chip)** | ❌ **Not recommended** | No active cooling; expect ~90 °C thermals; performance CPU + RAM bound |

### Thermal & CPU Behaviour

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead + Unity IL2CPP main render thread pegs at least one core at ~100% sustained
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal; Apple Silicon chips operate up to 100–105 °C before hard throttling
- **Swap Pressure:** Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU

> **⚠️ MacBook Air is OFF-LIMITS** (no active cooling fans). Sustained CPU translation under Rosetta generates intense heat, causing severe thermal-throttling, freezes, and stalls very quickly. Actively cooled Mac (Pro, Studio, mini) is required.

### Memory & RAM Behavior

- **Unified memory:** 5–6 GB GPU VRAM allocations share the same pool as system RAM
- **16 GB Macs:** Game fits, but memory is the limit, not the GPU. Quit other apps (browsers, Discord, Creative Cloud) before launching
- **Memory-pressure freeze:** On 16 GB machines, teleporting into large areas can freeze the picture while sound keeps playing. One game thread hits ~99–100% CPU for 5+ minutes. **Force-quit, free memory, and relaunch.**

## Upscaling & Anti-Aliasing

### ⚠️ Critical: NVIDIA DLSS Causes Black Screen

> **Do NOT enable NVIDIA DLSS** in the in-game graphics settings when using DXMT — it causes a complete black screen / broken 3D rendering. DLSS requires actual NVIDIA hardware tensor cores; the MetalFX "spoof" that D3DMetal provides is not available through the DXMT code path.

### Safe Upscaling Options

| Method | Compatibility | Notes |
|---|---|---|
| **TAAU** (Temporal Anti-Aliasing Upscaling) | ✅ DXMT + GPTK4 | Built into the engine, zero external dependencies |
| **AMD FSR3** | ✅ DXMT + GPTK4 | Shader-based, works on any GPU |
| **DLAA** (DLSS-like AA at native resolution) | ✅ D3DMetal | Looks sharpest; switch to Quality if you need frames |

### Recommended Settings for 16 GB Macs

Starting point that was "seriously very playable" (Session 2: GPTK 4.0b2, browsers/chat closed):

- **Graphics Quality:** Very Low → customize
- **Resolution:** 1800×1169 fullscreen
- **FPS:** 120
