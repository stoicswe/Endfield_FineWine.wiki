# Performance on 16 GB Macs

Running **Arknights: Endfield** on an Apple Silicon Mac with 16 GB of unified memory is entirely possible, but memory — not the GPU — is the limiting factor. This guide covers what to expect, which settings work, how to avoid the memory-pressure freeze, and how to monitor your system while playing.

> **Tested machine:** Apple **M4** (MacBook Pro 14", 10-core CPU), **16 GB unified memory**, macOS 27.0, CrossOver 26.2.0 with this project's patched Wine modules, Endfield 1.5.3 in DirectX 11 mode.
>
> The reference machine for the rest of this project is an M4 Pro with 24 GB. On 16 GB machines the same settings generally apply, but you have less headroom and must close background applications.

---

## What to Expect

| Item | 16 GB Mac behavior |
|------|-------------------|
| **Playable?** | Yes — at Low to Medium settings it is very playable |
| **Main bottleneck** | **Unified memory** (CPU and RAM), not the GPU |
| **GPU usage** | Typically 55–65 % busy — the GPU has headroom |
| **CPU usage** | One core near 100 % (Rosetta 2 translation + Unity main thread) |
| **Typical FPS** | ~45–60 FPS on Medium/Low with DXMT + `-force-d3d11` + TAAU |
| **MacBook Air** | ❌ **Not recommended** — no active cooling leads to severe thermal throttling |

### Why memory is the limit

On Apple Silicon, the GPU and CPU share the same pool of RAM (**unified memory**). Endfield allocates roughly **5–6 GB of GPU memory** out of that same 16 GB. A Windows PC with 16 GB of system RAM *plus* a dedicated 8 GB graphics card effectively has more memory available to the game than a 16 GB Mac does.

When other applications (browsers, Discord, Creative Cloud, AI assistants) are running, they consume gigabytes that the game needs. macOS then compresses memory and swaps to disk, which causes stuttering and, in the worst case, the **memory-pressure freeze** described below.

---

## Recommended Settings for 16 GB

This configuration was measured as "seriously very playable" on a 16 GB M4 with browsers and chat closed:

| Setting | Recommended value | Why |
|---------|------------------|-----|
| Graphics Quality | **Very Low** (then customise) | Reduces draw calls and memory |
| Resolution | **1800×1169** fullscreen ("More Space") | Native Retina resolution; avoids soft scaling |
| FPS cap | **120** (or **60** if pacing feels uneven) | Caps reduce heat and memory-bandwidth contention |
| V-Sync | **Off** | Lowers input latency and frame-time variance |
| Global / Teammate Skill Effects | **Low** | Fewer particles and post-processing |
| Shadow Quality | **Very Low** | Shadows add draw calls for the CPU-bound main thread |
| **Texture Quality** | **Medium** (drop to **Low** first if hitching) | Textures live in unified memory — this is the main memory lever |
| Volumetric Fog | **Off** | Expensive GPU effect |
| Volumetric Cloud | **Very Low** | Expensive GPU effect |
| Anisotropic Filtering | **×4** | Minor cost |
| Ambient Occlusion | **Very Low** | Minor cost |
| Scene / Ambient Details | **Low** | Reduces draw calls |
| Vegetation Density | **Low** | Reduces draw calls |
| Screen Space Reflections | **Off** | GPU cost |
| Image Enhancement | **NVIDIA DLSS → DLAA** (or Quality if you need frames) | DLSS works through MetalFX on D3DMetal |
| Sharpening | **0** (or 0.3–0.5 with DLSS) | Sharpness for free |
| NVIDIA Reflex | **On** | Lowers latency |
| Contact Shadows | **On** | Minor cost |

> **High Resolution Mode** (CrossOver bottle Advanced Settings) causes a white screen — leave it **off**. It would also quadruple the pixel count.

### What each lever costs on a Mac

- **Texture Quality** — the main *memory* lever. Textures occupy unified memory. Lower this first if large areas hitch or freeze.
- **Shadows, Scene Details, Vegetation Density** — add draw calls, which load the already-bottlenecked Unity main thread under Rosetta 2.
- **Resolution / anti-aliasing** — GPU work. The GPU usually has headroom on 16 GB Macs, so you can spend spare GPU capacity on image quality rather than draw-call-heavy settings.
- **Frame cap** — 120 FPS is fine if it holds; a 60 FPS cap gives steadier pacing when the system is under memory pressure.

---

## Graphics Backend Recommendations for 16 GB

### DXMT + DirectX 11 (recommended for memory)

DXMT uses roughly **half the RAM** of the D3DMetal path (~8–12 GB vs ~16 GB), which directly relieves compressor and page-in pressure on 16 GB machines.

- **Backend:** `DXMT` (`CX_GRAPHICS_BACKEND=dxmt`)
- **Launch flag:** `-force-d3d11` (use the Gryphline launcher's **Launch with DirectX 11**)
- **Upscaler:** **TAAU** or **AMD FSR3** on CrossOver 26.3's stock DXMT 0.80 (DLSS is broken until the NGX resource-parameter fix is applied)
- **DLSS:** Only with a DXMT build containing the [NGX fix](https://github.com/3Shain/dxmt/pull/235)

### Vulkan (alternative, lower GPU memory)

Vulkan through MoltenVK uses about **half the GPU memory** of DX11/DXMT and can feel smoother, but there is no DLSS under Vulkan (use TAAU or AMD FSR3 instead).

- Launch with: `GFXARGS=-force-vulkan scripts/launch-endfield.sh`
- Best settings measured: FPS 60, V-Sync off, Texture Quality **High**, FSR3 → Native AA, Frame Generation off

> DirectX 12 does not work under CrossOver 26.3 (`vkd3d` cannot compile the game's DXIL shaders → white screen). Do not force DX12.

---

## Step-by-Step: Before You Launch

1. **Quit background applications.** Browsers (Chrome, Safari), Discord, Creative Cloud, AI assistants, and any other heavy apps should be closed. In the measured session with other apps open, swap reached 6.8 GB and the game froze; with them closed, the same machine was "seriously very playable."
2. **Use the patched CrossOver app.** Launch from `/Applications/CrossOver_Endfield_Patch.app`, not the stock CrossOver.
3. **Select DirectX 11.** In the Gryphline launcher, choose **Launch with DirectX 11** from the dropdown next to Start.
4. **Enable MSync.** MSync is configured by `scripts/create-bottle.sh` and should be on in the bottle's Advanced Settings.
5. **Apply the settings above.** Start with Very Low and raise Texture Quality to Medium if memory allows.

---

## Monitoring Your System While Playing

Use these commands in Terminal to check whether you are approaching memory pressure:

```bash

# Swap usage

sysctl vm.swapusage

# System-wide free memory percentage

memory_pressure | tail -1

# Largest memory consumers

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization and memory

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

### What the numbers mean

| Metric | Healthy | Warning |
|--------|---------|---------|
| Swap used | Under ~4 GB | Climbing past ~6 GB |
| Free memory | 20–30 %+ | Near zero |
| GPU memory in use | 3–6 GB | Approaching 8 GB+ |
| GPU busy | 50–70 % | Sustained 95–100 % with stutters |
| Game main thread | ~100 % of one core | Normal under Rosetta 2 |

---

## The Memory-Pressure Freeze

### Symptoms

- The **picture freezes** while **the sound keeps playing**
- The game never recovers on its own
- GPU memory in use collapses (e.g., from 5.4 GB to 0.4 GB)
- No new output in `Player.log` after assets finish loading
- Disk paging has calmed down, but the stall persists

### What to do

1. **Force-quit `Endfield.exe`** — progress is saved server-side, so you will not lose progress.
2. **Free memory** — quit background applications.
3. **Relaunch** the game.

### Early warning

Watch swap climbing past **~6 GB** with free memory near zero. If you see that, lower Texture Quality, close more apps, or cap the frame rate to 60 FPS before a freeze occurs.

---

## Metal Performance HUD (optional)

You can view real-time FPS, frame timing, and Metal memory directly on screen:

```bash
METAL_HUD=1 ./scripts/create-bottle.sh
```bash

Or toggle it in the FineWine Patcher app under **Tools → Metal HUD…**. Restart the bottle after toggling.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Game freezes, sound continues | Memory-pressure freeze | Force-quit, close background apps, lower Texture Quality, relaunch |
| Stuttering in large areas | Texture memory pressure | Drop Texture Quality to Low; close browsers and other apps |
| Uneven frame pacing | GPU saturated / uncapped frame loop | Cap FPS to 60 in-game or with `D3DM_MAX_FPS=60` |
| White/blank screen after game update | Renderer reset to DirectX 12 | Launch with **DirectX 11** (`-force-d3d11`) |
| `unityplayer.dll` missing/corrupt (error 1114) | Wrong D3D DLLs overwritten | Restore stock `d3d11/d3d12/dxgi.dll`; launch via the Gryphline launcher |
| Game won't launch on MacBook Air | Thermal throttling (no fan) | Use an actively cooled Mac (MacBook Pro, Mac mini, Mac Studio) |

---

## Related Documentation

- [Installation & setup](../installation.md) — building the patched Wine, creating the bottle, installing the game
- [Graphics & performance](../graphics-performance.md) — backend selection (D3DMetal/DXMT/DXVK) and the optional GPTK4 upgrade
- [Troubleshooting](../troubleshooting.md) — common failures and fixes
- [Hardware specs & real-world performance](../performance.md) — FPS targets per chip, thermals, and tuning for the patched CrossOver
- [Technical architecture](../technical.md) — how the CrossOver patches and graphics pipeline work

---

## Quick Reference Checklist

- [ ] Close all background applications (browsers, Discord, etc.)
- [ ] Launch from `CrossOver_Endfield_Patch.app`
- [ ] Use **Launch with DirectX 11** in the Gryphline launcher
- [ ] Set Texture Quality to **Medium** (or **Low** if you hitch)
- [ ] Cap FPS to **60** if you experience uneven pacing
- [ ] Leave **High Resolution Mode off**
- [ ] Watch swap usage; force-quit and relaunch if the picture freezes with sound still playing
