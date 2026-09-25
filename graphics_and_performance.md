# Graphics & Performance

Complete guide to graphics configuration, backend selection, performance tuning, and hardware requirements for running **Arknights: Endfield** on Apple Silicon via Endfield_FineWine.

---

## Quick Reference

| Setting | Recommendation |
|---------|----------------|
| **Game Renderer** | **DirectX 11** (mandatory — see [The One Rule](#the-one-rule-run-endfield-in-directx-11)) |
| **CrossOver Backend** | **D3DMetal** (recommended) or **DXMT** |
| **DLSS / MetalFX** | Enabled (D3DMetal + DXMT only) |
| **MSync** | Enabled |
| **High Resolution Mode** | **Disabled** (causes white screen) |
| **GPTK4** | Optional upgrade for macOS 27+ (Metal 4, frame gen) |

---

## The One Rule: Run Endfield in DirectX 11

**This is the single most important setting.** Endfield defaults to Vulkan/DirectX 12, but under CrossOver 26.3:

- **DirectX 12** → `vkd3d` cannot compile the game's DXIL/Shader Model 6 shaders → `Cannot load DXIL conversion library` → white screen
- **Vulkan** → MoltenVK translation fails → white/black screen
- **DirectX 11** → Routes directly to **Apple D3DMetal** (zero intermediate hops) → **renders correctly**

### How to Force DirectX 11

**Option A: Gryphline Launcher (Recommended)**
1. Open the patched `CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Click the **dropdown next to the Start button** → **"Launch with DirectX 11"**

**Option B: Direct Launch with Flag**
```bash

# Via launch script (adds -force-d3d11 automatically)

./scripts/launch-endfield.sh

# Or manually

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```javascript

> ⚠️ **Game updates can reset the renderer** back to Vulkan/DX12. If the white screen returns, re-select "Launch with DirectX 11".

---

## Graphics Backend Selection

CrossOver 26 exposes five backends per bottle. Configure via **CrossOver → Arknights Endfield → Advanced Settings → Graphics**, or let [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) set them automatically.

| Backend | Best For | DLSS/MetalFX | Notes |
|---------|----------|--------------|-------|
| **D3DMetal** ✅ | **DirectX 11/12 → Metal direct** | ✅ Yes | Recommended. With GPTK4: DX12 → Metal 4 + frame gen. |
| **DXMT** | DirectX 11 titles | ✅ Yes | Open-source D3D11→Metal. Good alternative. |
| **DXVK** | Fallback only | ❌ No | DX10/11 → Vulkan → MoltenVK (extra hop). |
| **WineD3D** | Legacy | ❌ No | Software fallback. Slow. |
| **Auto** | — | — | CrossOver chooses; may pick wrong one. |

### Recommended Bottle Settings (`cxbottle.conf`)

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = d3dmetal
D3DM_ENABLE_METALFX = 1          # DLSS via MetalFX (D3DMetal)
DXMT_ENABLE_NVEXT = 1            # DLSS via MetalFX (DXMT)
WINEMSYNC = 1                    # Mach semaphore sync

# HIGH_RES_MODE = 1              # DO NOT ENABLE — causes white screen

```text

---

## Game Porting Toolkit 4 (GPTK4) — Optional Upgrade

CrossOver 26.3 bundles **D3DMetal 3.0** (GPTK 3). **GPTK4** upgrades this to **D3DMetal 4.0** with:
- DirectX 12 → **Metal 4** translation
- **MetalFX frame generation** (DLSS equivalent)
- HDR support

### When You Need GPTK4

- Running on **macOS 27 (beta)** or newer
- Want the absolute best DX12 performance + frame gen
- Have an M3/M4 chip with Metal 4 support

### When to Stay on Bundled D3DMetal 3.0

- Running on **macOS 26 (Sequoia)** — matched version, no action needed
- Playing in **DirectX 11 mode** (the recommended path) — D3DMetal 3.0 handles DX11 excellently
- Want zero-maintenance stability

### Installing GPTK4 (macOS 27+)

```bash

# 1. Download "Evaluation environment for Windows games 4.x" from:

# https://developer.apple.com/download/all/?q=game%20porting%20toolkit

# (Free Apple Developer account required)

# 2. Mount the DMG, then apply to your PATCHED CrossOver copy:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or copy the folder locally for repeat builds:

cp -R "/Volumes/<GPTK volume>/redist/lib/external" ~/Downloads/GPTK_4/

# Future runs auto-detect ~/Downloads/GPTK_4/redist/lib/external

```html

> **Alternative:** Use **[Procyon](https://github.com/italomandara/Procyon)** (CXPatcher successor) — drag your patched CrossOver in, enable "Integrate D3DMetal (GPTK)", point at the GPTK4 DMG. Then run `swap-into-crossover.sh` on the Procyon output to add the anti-cheat patches.

---

## Performance Expectations by Hardware

> **Tested:** Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3 — **~60 FPS on Medium at 100% render scale**

| Mac Tier | CPU | RAM | Settings | Expected FPS |
|----------|-----|-----|----------|--------------|
| **M4 Pro / M3 Pro / M4 Max** | 10–16 core | 24–48 GB | Medium, 100% scale | **~60 FPS** |
| **Base M1 / M2 / M3 / M4** | 8–10 core | 16 GB | Low / Very Low | **30–45 FPS** |
| **MacBook Air (any chip)** | — | — | ❌ **Not recommended** | — |

### Why MacBook Air is Off-Limits

No active cooling → sustained Rosetta 2 JIT translation generates intense heat → severe thermal throttling → stuttering/freezes within minutes. **Actively cooled Mac required** (MacBook Pro, Mac Studio, Mac mini).

---

## Bottleneck Analysis

Performance is **CPU + RAM bound**, not GPU bound:

| Bottleneck | Impact | Mitigation |
|------------|--------|------------|
| **Rosetta 2 JIT overhead** | VMProtect obfuscation → 100k+ unique x86 blocks → continuous JIT compilation | Close background apps; avoid thermal throttling |
| **Unity IL2CPP main thread** | Single-threaded render dispatch pegs 1 P-core at ~100% | Lower draw-call-heavy settings (shadows, vegetation) |
| **Unified memory pressure** | 5–6 GB GPU VRAM + game + OS share same 16/24 GB pool | Quit browsers/Discord; lower Texture Quality first |

---

## Settings Guide for 16 GB Macs

> **Measured on M4 10-core / 16 GB / macOS 27 / CrossOver 26.3 / GPTK 4.0b2**

### Playable Baseline (Very Low → Customized)

| Setting | Value | Reason |
|---------|-------|--------|
| **Graphics Quality** | Very Low (base) | Starting point |
| **Texture Quality** | **Medium** | Main *memory* lever; Low if large areas hitch |
| **Shadow Quality** | Very Low | Adds draw calls → main thread load |
| **Volumetric Fog** | Off | GPU memory + draw calls |
| **Volumetric Cloud** | Very Low | |
| **Anisotropic Filtering** | ×4 | Free quality |
| **Ambient Occlusion** | Very Low | |
| **Scene Details / Vegetation** | Low | Draw call reduction |
| **Screen Space Reflections** | Off | |
| **DLSS / Upscaling** | **DLAA** (native AA) | Sharpest; switch to Quality if needed |
| **NVIDIA Reflex** | On | Latency reduction |
| **Contact Shadows** | On | Cheap visual gain |
| **Chromatic Aberration** | Off | Free sharpness |
| **Sharpening** | 0.3–0.5 | Helps with DLSS |

### Memory-Saving Priority Order

1. **Texture Quality** (biggest VRAM impact)
2. **Resolution / Render Scale** (70–80% if VRAM stutters)
3. **Shadow Quality / Scene Details / Vegetation** (draw calls → main thread)
4. **Volumetric effects**

### Display Resolution Note

- **High Resolution Mode** (bottle setting): **OFF** — causes white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))
- macOS **Displays → Default** (1512×982 on 14") renders 2:1 on Retina — sharper than "More Space" (1800×1169, 1.68× stretch) and ~30% fewer pixels

---

## Monitoring Your System

```bash

# Swap usage

sysctl vm.swapusage

# System memory pressure

memory_pressure | tail -1

# Top memory consumers

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization & VRAM (Apple Silicon)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of game process

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

### Warning Signs

- **Swap > 6 GB** with **free memory near zero** → memory-pressure freeze imminent
- **GPU memory collapses** (5+ GB → <1 GB) while sound continues → main thread stalled on memory
- **kernel_task > 40% CPU** → memory compressor working overtime

---

## Troubleshooting Graphics Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| **White/blank screen** | Game reset to Vulkan/DX12 after update | Re-select **"Launch with DirectX 11"** in launcher |
| **`unityplayer.dll` error 1114** | Overwrote `d3d11/d3d12/dxgi.dll` with GPTK copies | Restore stock CrossOver DLLs; launch via Gryphline launcher |
| **Black screen on later launches** | Corrupted settings cache | Delete `HKCU\Software\Gryphline\Endfield` via `regedit` in bottle |
| **High Resolution Mode = white screen** | Known issue | Keep **disabled** ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |
| **Two game instances running** | Launcher + direct launch conflict | Quit both; start one |

> **Never** replace CrossOver's `d3d11.dll`/`d3d12.dll`/`dxgi.dll` with the `apple_gptk` copies — they only work through CrossOver's backend loader. Doing so breaks `unityplayer.dll` init (error 1114).

---

## Advanced: Vulkan (Experimental)

As of **MoltenVK 1.4.2+** ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/issues/2722)), Vulkan now renders on Apple Silicon. CrossOver 26.2 bundles MoltenVK 1.2.10 (has swapchain bug); `swap-into-crossover.sh` upgrades to 1.4.2 by default.

```bash

# To try Vulkan (experimental):

# 1. In bottle Advanced Settings → Graphics → DXVK

# 2. Launch game WITHOUT -force-d3d11 (uses default Vulkan)

# 3. If black window after FPS change → known MoltenVK issue

```text

**Verdict:** Treat Vulkan as experimental. DirectX 11 + D3DMetal remains the stable path.

---

## Related Documentation

| Document | Covers |
|----------|--------|
| [installation.md](installation.md) | Full setup: build, deploy, bottle creation, game install |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Detailed 16 GB measurements, freeze analysis |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | Deep technical: backends, Endfield engine, `cxbottle.conf` keys |
| [technical.md](technical.md) | Architecture overview: Rosetta fixes, anti-cheat ports, graphics pipeline |

---

## Summary Checklist

- [ ] Game renderer set to **DirectX 11** (launcher dropdown or `-force-d3d11`)
- [ ] Bottle graphics backend: **D3DMetal** (or DXMT)
- [ ] **DLSS/MetalFX** enabled for your backend
- [ ] **MSync** enabled
- [ ] **High Resolution Mode** disabled
- [ ] Background apps closed (browser, Discord, etc.)
- [ ] On 16 GB: Texture Quality → Medium, Shadows → Very Low
- [ ] GPTK4 installed only if on macOS 27+ and wanting DX12/frame gen

---

*Last updated: 2026-09-23 | Tested on M4 Pro 24 GB / M4 16 GB / M3 24 GB | CrossOver 26.3.0*
