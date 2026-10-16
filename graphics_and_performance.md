# Graphics & Performance

## Overview

This page covers the graphics configuration, performance optimization, and backend selection for running **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine build. After successfully launching the game (past the VMProtect/TenProtect protector and ACE anti-cheat), this section guides you through achieving optimal performance and visual quality.

> **Note:** Graphics configuration is only relevant **after** the game reaches the login screen. The anti-cheat fixes (Rosetta 2 signal fixes + dw-proton patches) must be in place first.

---

## ⚠️ Critical Graphics Rule: Force DirectX 11

**Endfield defaults to Vulkan/DirectX 12.** Under CrossOver 26.3, both fail:

| Renderer | Result |
|---|---|
| **DirectX 12** → `vkd3d` | White/blank screen: `Cannot load DXIL conversion library` (DXIL/SM6 shaders never compile) |
| **Native Vulkan** → MoltenVK | Black screen after swapchain recreation; GPU hangs (Snowy Forest) → macOS kills WindowServer |
| **DirectX 11** → D3DMetal/DXMT | ✅ **Works correctly** |

**Always launch with `-force-d3d11`** via the Gryphline launcher dropdown or `scripts/launch-endfield.sh`.

> **Game update warning:** A late-2026 update can reset the renderer back to Vulkan/DX12, returning the white screen. Re-select DirectX 11.

---

## Graphics Backend Selection

CrossOver 26 exposes five per-bottle backends: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen — `vkd3d` can't compile shaders |

### Backend Details

- **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`): DirectX 11 → Metal translation layer (`3Shain/dxmt`). Thinnest translation path; maps D3D11 API calls almost 1:1 to Metal. Supports DLSS upscaling through MetalFX when NGX fix is present.
- **D3DMetal**: Apple's Game Porting Toolkit translator (D3D11/12 → Metal). GPTK4 upgrades this from 3.0 → 4.0 (Metal 4, MetalFX frame-generation, HDR).
- **DXVK**: DirectX 10/11 → Vulkan → MoltenVK. Extra hop; no DLSS. Shader compilation stutter.

> **Preferred configuration (October 2026):** `DXMT` + `-force-d3d11` + GPTK4 patch.

---

## DLSS Under DXMT: Stock vs Patched Builds

DXMT's `nvngx.dll` implements DLSS upscaling through **MetalFX Temporal**. Behavior varies by DXMT build:

| Build | DLSS Behavior | Recommended Upscaler |
|---|---|---|
| **CrossOver 26.3 stock DXMT 0.80** | ❌ Black scene: `NGX: missing evaluation parameter Color` (resource-pointer conversion bug) | **TAAU** or **AMD FSR3** |
| **DXMT with NGX fix** (3Shain/dxmt#235) | ✅ DLSS upscaling via MetalFX | DLSS in-game settings |
| **FineWine 1.2.3** | ❌ Retains stock DXMT bug; does not include NGX fix | TAAU/FSR3 |

**Fix:** Use TAAU or FSR3 with CrossOver 26.3's bundled DXMT. DLSS works only with a patched DXMT build containing the resource-pointer conversion fix.

> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behavior.

---

## Performance Targets (Measured on M4 Pro, 24 GB, macOS 27.0)

### Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

> **⚠️ CrossOver 26.3's bundled DXMT 0.80 needs an NGX fix for DLSS.** Use **TAAU** or **AMD FSR3** on that build. With the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), Endfield can use DLSS upscaling via MetalFX. FineWine 1.2.3 alone does not install this DXMT fix.

### Thermal & CPU Behaviour

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal for this workload; Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.
- **Swap Pressure:** Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU. Unified memory means GPU VRAM allocations (5–6 GB) and system RAM share the same pool.

> **⚠️ MacBook Air — OFF LIMITS:** No active cooling fans. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.**

### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; VMProtect obfuscation dramatically increases unique instruction blocks.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

---

## Performance Tips

### Close Background Applications

Quit browsers, Discord, and other heavy apps before launching. Even an M4 Pro experiences significant swap pressure under sustained play.

### Resolution & Render Scale

- Set in-game resolution to **1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure.
- **High Resolution Mode** (192 DPI, pixel doubling) is **not recommended** — it would quadruple the pixel count and cause a white screen ([issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

### Upscaling Selection

| Upscaler | When to Use |
|---|---|
| **TAAU** | Default on stock DXMT 0.80; works well for most scenes |
| **AMD FSR3** | Alternative on stock DXMT; FSR3 *Native AA* looked best in Vulkan measurements |
| **DLSS** | Only with DXMT containing the [NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds); enable MetalFX toggle in bottle |

### Memory Management (16 GB Macs)

- **Quit other apps** before playing — browsers, chat, Creative Cloud, AI assistants.
- **Texture Quality** is the main memory lever — textures live in unified memory. Use **Low** or **Medium** on 16 GB.
- **Shadow Quality**, **Scene Details**, **Vegetation Density** add draw calls for the main thread (already the bottleneck). Lower these first if large areas hitch or freeze.
- **DLSS DLAA** (native-resolution AA) looked sharpest; switch to Quality if you need frames.
- **Chromatic Aberration** is a deliberate colour-fringe blur — turning it off sharpens the image for free.
- **Contact Shadows** can remain on with minimal performance cost.

### Vulkan Renderer (Experimental)

Same Mac, 2026-09-24, CrossOver 26.2, launched with `GFXARGS=-force-vulkan scripts/launch-endfield.sh`:

| Metric | Vulkan (CrossOver MoltenVK 1.2.10) | Vulkan (Stock 1.4.2) | DX11 + GPTK 4.0b2 |
|---|---|---|---|
| Endfield.exe memory | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | Smooth until FPS change turns it black | Smooth; FPS/V-Sync changes fine | "Seriously very playable" |

**Vulkan notes:**
- CrossOver's bundled MoltenVK 1.2.10 has a swapchain recreation bug → black window after FPS/V-Sync change. Upgrade to 1.4.2 (default in `swap-into-crossover.sh`).
- Patched MoltenVK (`patches/moltenvk`) fixes teleport-to-Snowy-Forest GPU hangs, TAAU/FSR3 artifacts, and pipeline cache staleness.
- Delete `vulkan_pso_cache.bin` after swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`.
- No DLSS under Vulkan; game offers TAAU and AMD FSR3 instead.
- Frame pacing felt smoother than DX11, but GPU is busier and uses about half the memory.

---

## GPTK4 Installation (Optional, Advanced)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.**

### When to Install

- **Highly recommended** for 120 FPS, ~50% RAM reduction on M4 Pro.
- On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.
- On **macOS 27**, GPTK4 upgrades D3DMetal 3.0 → 4.0 (Metal 4, MetalFX frame-generation, HDR).

### Download from Apple

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with Apple ID (free Developer account historically sufficient)
3. Download **"Evaluation environment for Windows games 4.x"** (DMG holds D3DMetal redistributable in `redist/lib/external/`)

### Apply to Patched CrossOver

**Scripted (recommended):**
```bash
GPTK
