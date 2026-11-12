# Graphics & Performance

Arknights: Endfield runs on Apple Silicon macOS through a custom-patched CrossOver Wine. Once the anti-cheat compatibility layer is in place, the remaining challenge is making the game **render well**. This page covers graphics backends, renderer selection, upscaling, the optional GPTK4 upgrade, performance expectations, and practical tuning tips.

> **Scope:** Graphics is a downstream concern. The anti-cheat fixes must be working first (see [installation.md](installation.md)). Nothing here unblocks the game launch; this page exists so you can tune a game that already boots.

---

## TL;DR — Recommended Setup

| Setting | Value |
|---|---|
| **Renderer** | DirectX 11 (`-force-d3d11` / "Launch with DirectX 11") |
| **Graphics backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix |
| **MSync** | Enabled (`WINEMSYNC=1`) |
| **GPTK4** | Optional, highly recommended on macOS 27+ |

**Why DXMT + DirectX 11?** DXMT maps D3D11 calls almost 1:1 to Metal, uses roughly **half the RAM** of D3DMetal (~8–12 GB vs ~16 GB on an M4 Pro), and avoids the shader-compilation stutter that affects DXVK. On the reference M4 Pro it delivers **~120 FPS on Max settings**.

---

## 1. Graphics Backends

CrossOver exposes four per-bottle graphics backends. They are stored in the bottle's `cxbottle.conf` under `[EnvironmentVariables]` as `CX_GRAPHICS_BACKEND`.

| Backend | Key value | How it works | Best for |
|---|---|---|---|
| **DXMT** | `dxmt` | DirectX 10/11 → Metal (native D3D11→Metal translation) | **Recommended.** Best FPS, lowest RAM, stable frame pacing |
| **D3DMetal** | `d3dmetal` | DirectX 11/12 → Metal via Apple's Game Porting Toolkit | Works, but higher CPU overhead and RAM usage than DXMT |
| **DXVK** | `dxvk` | DirectX 10/11 → Vulkan → MoltenVK → Metal | Fallback; extra translation hop, no DLSS, heavy shader stutter |
| **WineD3D** | `wined3d` | Wine's builtin software/OpenGL D3D | Not usable for Endfield 3D |

### DXMT (Recommended)

DXMT is CrossOver's open-source D3D11-to-Metal translation layer. It is thinner than D3DMetal and is the path that has been most thoroughly tested with Endfield.

- **Launch flag:** `-force-d3d11` (or "Launch with DirectX 11" in the Gryphline launcher)
- **Upscaling:** TAAU or AMD FSR3 on stock DXMT. DLSS through MetalFX works only with a DXMT build containing the [NGX resource-parameter fix](https://github.com/3Shain/dxmt/pull/235).
- **Memory:** ~8–12 GB on an M4 Pro — roughly half of D3DMetal.
- **Mods:** EFMI/3DMigoto `d3d11.dll` wrappers chain correctly through DXMT.

### D3DMetal

D3DMetal translates DirectX 11/12 directly to Metal using Apple's Game Porting Toolkit payload.

- **Launch flag:** `-force-d3d11` (DX11) or default (DX12 — **broken**, see below)
- **Upscaling:** DLSS via MetalFX (when supported by the D3DMetal version)
- **Memory:** ~16 GB on an M4 Pro
- **Note:** Setting the CrossOver backend to D3DMetal does **not** reroute a game that has already chosen DirectX 12. The game itself must run in DirectX 11 or Vulkan.

### DXVK

DXVK adds an extra hop (DirectX → Vulkan → Metal). It is not recommended for Endfield:

- Heavy shader-compilation stutter on first encounters
- EFMI mods fail to load under this path
- No DLSS

### Vulkan (via MoltenVK)

Endfield defaults to Vulkan. It renders through MoltenVK (Vulkan → Metal), not the bottle's D3DMetal setting.

- Works with **MoltenVK 1.4.2+** (the patched app bundles this by default)
- CrossOver's stock MoltenVK 1.2.10 goes black after swapchain recreation (FPS/V-Sync changes)
- No DLSS under Vulkan; TAAU or FSR3 only
- Useful as an alternative if DirectX 11 misbehaves after a game update

Launch with: `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (direct launch, unsupported)

---

## 2. Renderer Selection (Critical)

Endfield offers three renderers: **Vulkan (default)**, **DirectX 12**, and **DirectX 11**.

| Renderer | Status under CrossOver | Recommendation |
|---|---|---|
| **DirectX 11** | ✅ Works via D3DMetal/DXMT | **Use this.** Most stable, best tested |
| **Vulkan** | ⚠️ Works via MoltenVK 1.4.2+ | Good alternative; no DLSS |
| **DirectX 12** | ❌ Broken (`vkd3d` cannot compile DXIL shaders → white screen) | **Avoid** |

### How to force DirectX 11

The in-game graphics settings have no API option, and the plain **Start** button uses the default renderer (usually Vulkan/DX12).

**Supported method:** Start the game from the Gryphline launcher, then choose **Launch with DirectX 11** from the dropdown next to Start. This passes `-force-d3d11`.

**Unsupported method:** Launch `Endfield.exe` directly with `-force-d3d11` via `scripts/launch-endfield.sh`. This is kept for reference only and can stop at a black window on recent game builds.

> **Game updates can reset the renderer.** If you suddenly get a white/blank screen after an update, the game likely reverted to DirectX 12. Re-select DirectX 11 in the launcher.

---

## 3. GPTK4 / D3DMetal 4 (Optional Upgrade)

Apple's Game Porting Toolkit 4 upgrades CrossOver's bundled D3DMetal 3.0 → 4.0, adding DirectX 12 → Metal 4 translation and MetalFX frame generation.

> **GPTK4 is evaluation-only software.** Download it yourself from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). It is never bundled or redistributed by this project.

### When to use it

- **macOS 27+:** GPTK4 is recommended for the newest/fastest path.
- **macOS 26:** Stay on CrossOver's bundled D3DMetal 3.0. GPTK4 is macOS 27-era software.

### Installation

Mount the *"Evaluation environment for Windows games …"* DMG, then apply it to your **patched** CrossOver copy:

```bash

# Scripted (recommended)

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```html

Or manually replace the D3DMetal libraries and DLLs in `lib64/apple_gptk/`, then re-seal the bundle (see [installation.md](installation.md#2-deploy-into-crossover-scripted-recommended)).

### Caveats

- **D3DMetal 4.0b3+ requires matching DLLs.** The framework and the Windows-side DLLs must come from the same release. Mixing 4.0b3 framework with CrossOver 26.3's 3.0 DLLs causes every DirectX 11 program to crash inside `d3d11.dll`.
- **CrossOver 27 as source:** A CrossOver 27 app ships D3DMetal 4.0b3 with matching DLLs and can be used as the GPTK source.
- **DXMT is unaffected.** GPTK4 upgrades the separate D3DMetal backend; it does not change DXMT rendering or FPS.

---

## 4. Upscaling & DLSS

| Upscaler | Backend | Notes |
|---|---|---|
| **TAAU** | DXMT / D3DMetal / Vulkan | Recommended first choice on stock DXMT |
| **AMD FSR3** | DXMT / D3DMetal / Vulkan | Good alternative; Native AA looked best in testing |
| **DLSS (MetalFX)** | DXMT (with NGX fix) / D3DMetal | Requires DXMT build with [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) |

### DLSS under DXMT

CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug: the game stores input textures through `SetVoidPointer`, but `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion causes `NGX: missing evaluation parameter Color` and a black scene.

- **Stock DXMT 0.80:** Use TAAU or AMD FSR3.
- **DXMT with NGX fix:** DLSS upscaling works through MetalFX. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in-game.

FineWine 1.2.3 does **not** ship a DXMT build with this fix. Installing that release alone leaves the bug in place.

---

## 5. Performance Expectations

Measured on an Apple **M4 Pro** (MacBook Pro, 12-core CPU, 24 GB unified memory), macOS 27.0, CrossOver 26.2/26.3.

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| M3 (base, 8-core) — 14" MBP, 24 GB | Custom; DXMT or D3DMetal — cap 60 FPS, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

### Memory Usage

| Backend | RAM Usage |
|---|---|
| D3DMetal (`-force-metal`) | ~16 GB |
| DXMT (`-force-d3d11`) | ~8–12 GB (fluctuates) |

DXMT's lower memory footprint makes the game viable on 16 GB machines with headroom to spare. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed 16 GB measurements.

---

## 6. Thermal & CPU Behaviour

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal; Apple Silicon is designed to operate up to 100–105 °C before hard throttling.
- **Swap Pressure:** Gameplay performance is dictated by **CPU single-core strength and RAM capacity/bandwidth**, not the GPU. Unified memory means GPU VRAM allocations (5–6 GB) and system RAM share the same pool. Quit background applications before launching.

---

## 7. ⚠️ MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal-throttling, heavy stuttering, freezes, and stalls very quickly.

**An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

---

## 8. Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; VMProtect obfuscation dramatically increases unique instruction blocks requiring JIT compilation.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

---

## 9. Tips to Improve Performance

- Close browsers, Discord, and other heavy background apps before launching.
- Use `-force-d3d11` (or "Launch with DirectX 11" in the Gryphline launcher).
- Set in-game resolution to **1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure if you experience VRAM-induced stutters.
- Enable **MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).
- On 16 GB Macs, lower **Texture Quality** first (textures live in unified memory), then Shadows/Scene Details/Vegetation Density (draw calls for the already-bottlenecked main thread).
- Cap the frame rate at **60 FPS** if 120 FPS is unstable; a capped loop paces more evenly than an uncapped, GPU-saturated one.
- Enable Apple's **Metal Performance HUD** via **Tools → Metal HUD…** in the patcher app, or set `METAL_HUD=1` when running `scripts/create-bottle.sh`.

---

## 10. Common Graphics Issues & Fixes

| Issue | Cause | Fix |
|---|---|---|
| White / blank screen after game update | Game reset renderer to DirectX 12 | Re-select **Launch with DirectX 11** in the Gryphline launcher |
| DXMT + DLSS → black scene (`NGX: missing evaluation parameter Color`) | DXMT 0.80 NGX resource-parameter bug | Use **TAAU** or **AMD FSR3**; DLSS needs the NGX fix |
| Vulkan: black window after FPS/V-Sync change | MoltenVK 1.2.10 swapchain bug | Upgrade to MoltenVK 1.4.2 (bundled by the patcher) |
| Vulkan: bushes/grass as stretched polygons | Stale Vulkan pipeline
