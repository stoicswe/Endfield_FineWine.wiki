# Performance on 16 GB Macs

Run **Arknights: Endfield** on Apple Silicon Macs with 16 GB of unified memory. This page covers what to expect, how to tune the game, and how to avoid the memory-pressure freeze that is the main risk on memory-constrained machines.

> **Bottom line:** Endfield runs on 16 GB Macs, and at mostly Low settings it is very playable — but **memory is the limit, not the GPU**. Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as macOS and everything else you have open. A PC with 16 GB of RAM *plus* a discrete graphics card has effectively more memory available to games.

---

## What This Page Covers

| Section | What you'll find |
|---|---|
| [What to Expect](#what-to-expect) | FPS targets per chip and realistic settings |
| [Memory: The Real Limit](#memory-the-real-limit) | Why 16 GB behaves differently than a PC with discrete VRAM |
| [Recommended Settings](#recommended-settings) | A starting configuration that plays well on 16 GB |
| [Step-by-Step Optimization](#step-by-step-optimization) | Practical workflow from closing apps to in-game tweaks |
| [Monitoring & Diagnostics](#monitoring--diagnostics) | Terminal commands to watch swap, memory, and GPU load |
| [Troubleshooting](#troubleshooting) | Memory-pressure freeze, stuttering, and common failures |
| [Related Documentation](#related-documentation) | Links to installation, graphics, and technical docs |

---

## What to Expect

Measurements below were taken on a **MacBook Pro 14", Apple M4 (10-core CPU), 16 GB unified memory, macOS 27.0**, CrossOver 26.2, Endfield 1.5.3 in DirectX 11 mode, display at "More Space" (1800×1169).

### Frame-Rate Targets

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| M4 Pro / M3 Pro / M4 Max (16 GB) | Medium / High, DXMT + `-force-d3d11` + TAAU | ~60–90 FPS |
| MacBook Air (16 GB or more) | Low / Medium, capped 60 FPS | ~30–50 FPS (thermal throttling likely) |

> [!WARNING]
> **MacBook Air is supported only with 16 GB of RAM or more recommended.** It has no fan, so it throttles under sustained load: expect about 90 °C, and frame rates that start high and drop after several minutes of play. Lower settings, a frame-rate cap, or MetalFX upscaling help it hold a steadier rate. A cooling pad or a hard, flat surface helps too.

### Where the Bottleneck Is

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU-bound:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; the game's protector obfuscation dramatically increases the number of unique blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot (often ~100% of one core).
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

---

## Memory: The Real Limit

On a PC with 16 GB of system RAM and an 8 GB graphics card, the game can use 8 GB of dedicated video memory *plus* system memory. On Apple Silicon, the game's GPU allocations (typically 5–6 GB) and system RAM share the same 16 GB pool. That is why a 16 GB Mac behaves like a PC with roughly **10–11 GB of effective game memory**.

### Typical Memory Breakdown (16 GB M4, playable session)

| Component | Approximate Usage |
|---|---|
| `Endfield.exe` process | 7.7 GB → 11 GB as areas load |
| GPU memory in use | 5.3 GB → 6.2 GB |
| Chrome / other apps | 2–4 GB (if left open) |
| WindowServer / system | ~1–2 GB |
| Swap used | 2.4 GB → 4.9 GB |
| Free memory | 70% at launch → 20–30% in play |

### The Memory-Pressure Freeze

This is the most important failure mode on 16 GB machines.

**Symptoms:**
- The picture freezes while **the sound keeps playing**.
- GPU memory in use collapses (e.g., from 5.4 GB to 0.4 GB).
- GPU becomes mostly idle; no GPU hang in the system log.
- No new `Player.log` output after assets finish loading.
- The freeze never recovers.

**Recovery:**
1. Force-quit `Endfield.exe` (progress is saved server-side).
2. Free memory (quit browsers, chat apps, Creative Cloud, etc.).
3. Relaunch the game.

**Early warning:** Swap climbing past ~6 GB with free memory near zero while playing.

> [!TIP]
> The single most effective zero-risk action on a 16 GB Mac is to **quit every application you are not using** before launching Endfield. Every gigabyte another app holds is a gigabyte the memory compressor has to juggle.

---

## Recommended Settings for 16 GB

This starting point was measured as "seriously very playable" on a 16 GB M4 with browsers and chat closed:

| Setting | Recommended Value | Why |
|---|---|---|
| Graphics Quality | **Very Low**, then customised | Reduces draw calls on the CPU-bound main thread |
| Resolution | **1800×1169** fullscreen ("More Space") | Native Retina-ish; avoid "Default" (1512×982) if you want sharpness, but it costs ~30% fewer pixels |
| FPS Cap | **120** (or **60** for steadier pacing) | Prevents GPU saturation and reduces heat |
| V-Sync | **Off** | Lowers input latency and frame-pacing variance |
| Global / Teammate Skill Effects | **Low** | Fewer particle effects = less GPU and memory work |
| Shadow Quality | **Very Low** | Shadows add draw calls for the CPU-bound main thread |
| **Texture Quality** | **Medium** (drop to Low if hitching) | **Main memory lever** — textures live in unified memory |
| Volumetric Fog | **Off** | One of the most expensive GPU effects |
| Volumetric Cloud | **Very Low** | Heavy GPU cost |
| Anisotropic Filtering | **×4** | Minor cost, good image quality |
| Ambient Occlusion | **Very Low** | Minor GPU cost |
| Scene / Ambient Details | **Low** | Reduces draw calls |
| Vegetation Density | **Low** | Reduces draw calls and memory |
| Screen Space Reflections | **Off** | GPU cost with little visual benefit |
| Image Enhancement | **NVIDIA DLSS → DLAA** (or Quality) | DLAA looked sharpest; switch to Quality if you need frames |
| Sharpening | **0** (or 0.3–0.5 with DLSS) | Helps with DLSS softness |
| NVIDIA Reflex | **On** | Low latency, minimal cost |
| Contact Shadows | **On** | Minor cost |

> [!NOTE]
> The in-game **"Device Load: Hardware overloaded"** warning can be ignored. The game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread, not your actual Mac.

### Upscaling on 16 GB

- **CrossOver 26.3's bundled DXMT 0.80** has an NGX bug that gives a black screen with DLSS in Endfield. Use **TAAU** or **AMD FSR3** on that build.
- With the [DXMT NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds), DLSS upscaling through MetalFX works. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in-game.
- **DLAA** (native-resolution anti-aliasing) looked sharpest on 16 GB; switch to DLSS Quality if you need more frames.

---

## Step-by-Step Optimization

Follow this order for the best results on a 16 GB Mac.

### 1. Close Background Applications

Before launching, quit:

- Web browsers (Chrome, Safari, Firefox, etc.)
- Discord, Slack, Messages
- Adobe Creative Cloud
- AI assistants, local LLMs, Docker
- Any other heavy background apps

### 2. Create or Update the Bottle

Use the patched CrossOver app. The [installation guide](installation.md) covers bottle creation. Recommended bottle settings for 16 GB:

```bash

# Example: create or update the bottle with DXMT, DLSS, and MSync

./scripts/create-bottle.sh
```bash

Or manually in CrossOver → **Arknights Endfield** → **Advanced Settings → Graphics**:

| Setting | Value |
|---|---|
| Graphics Backend | **DXMT** (best memory headroom) or **D3DMetal** |
| DLSS (MetalFX) | **On** (if DXMT build has the NGX fix; otherwise off) |
| MSync | **On** |
| High Resolution Mode | **Off** (causes white screen) |

> [!TIP]
> To enable Apple's Metal Performance HUD overlay, run `METAL_HUD=1 ./scripts/create-bottle.sh` or toggle it in the Patcher app under **Tools → Metal HUD…**. Restart the bottle after toggling.

### 3. Launch with DirectX 11

Endfield defaults to Vulkan/DX12. **DX12 fails under CrossOver 26.3** (white screen). Start the game from the Gryphline launcher and choose **Launch with DirectX 11** from the dropdown next to Start.

Alternatively, launch with `-force-d3d11`:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> [!IMPORTANT]
> Direct launches without the Gryphline launcher are **not supported** and can stop at a black window on recent game builds. Use the launcher whenever possible.

### 4. Apply In-Game Settings

Start with the [recommended settings](#recommended-settings) above, then adjust:

- If you see **hitching in large areas**, drop **Texture Quality** to **Low** first.
- If the game **freezes with sound still playing**, you hit the memory-pressure freeze. Quit apps, lower settings, and relaunch.
- If you want **steadier frame pacing**, cap at **60 FPS** instead of 120.

### 5. Monitor During Play

Open Terminal and watch memory and swap:

```bash

# Check swap usage

sysctl vm.swapusage

# Check system-wide memory pressure

memory_pressure | tail -1

# See biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# Check GPU utilization and memory

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Monitoring & Diagnostics

### One-Line Health Check

```bash
sysctl vm.swapusage && memory_pressure | tail -1
```bash

If swap is several GB and free memory is near zero, you are at risk of the memory-pressure freeze.

### Metal Performance HUD

Enable real-time FPS, frame timing, and Metal memory on screen:

```bash
METAL_HUD=1 ./scripts/create-bottle.sh
```bash

Or toggle it in the Patcher app under **Tools → Metal HUD…**, then restart the bottle.

### Interpreting the Numbers

| Metric | Healthy | At Risk |
|---|---|---|
| Swap used | < 2 GB | > 4–6 GB |
| Free memory | > 20% | < 10% |
| GPU busy | 50–70% | 95–100% sustained |
| Main thread CPU | < 100% of one core | Pinned at 100% |

---

## Vulkan vs. DirectX 11 on 16 GB

| | DirectX 11 (DXMT) | Vulkan (MoltenVK) |
|---|---|---|
| **GPU memory** | ~5.3–6.2 GB | ~2.8–3.6 GB (about half) |
| **System memory** | Higher | Lower |
| **GPU busy** | 54–66% | 39–98% |
| **Frame pacing** | Good | Often smoother |
| **DLSS** | Yes (with NGX fix) | No (TAAU / FSR3 only) |
| **Best for** | General play, DLSS users | Memory-constrained situations |

On a 16 GB M4, Vulkan felt smoother with better frame pacing and used about half the GPU memory, but there is no DLSS under Vulkan. If DX11 is stuttering due to memory pressure,
