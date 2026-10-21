# Performance on 16 GB Macs

## Overview

Running **Arknights: Endfield** on a Mac with **16 GB of unified memory** is possible and can be enjoyable, but it requires careful configuration and realistic expectations. This guide covers measured performance, optimal settings, and how to avoid the memory-pressure freeze that can occur on memory-constrained machines.

> **Tested configuration:** Apple M4 (10-core CPU), 16 GB unified memory, macOS 27.0, CrossOver 26.2.0 with FineWine patched modules, Endfield 1.5.3 in DirectX 11 mode.

---

## ⚠️ The Short Version

| Concern | Reality |
|---|---|
| **Can it run?** | ✅ Yes — at mostly Low settings it is very playable |
| **What's the bottleneck?** | **Memory**, not the GPU or CPU |
| **What should I do first?** | Close every other application before launching |
| **What's the main risk?** | The **memory-pressure freeze** (see below) |
| **What settings to use?** | See the recommended configuration below |

---

## Why 16 GB Is Tight

On a Windows PC with 16 GB of RAM **plus** a dedicated 8 GB graphics card, the game has effectively twice as much memory available. On an Apple Silicon Mac, **unified memory means the GPU VRAM allocations (5–6 GB) come out of the same 16 GB pool as the OS and the game.** This is the fundamental constraint.

| Memory User | Typical Usage |
|---|---|
| `Endfield.exe` process | 7.7–11 GB |
| GPU memory (AGX "In use system memory") | 5.3–6.2 GB |
| macOS kernel + compressor overhead | 1–2 GB |
| **Total** | **Approaching or exceeding 16 GB** |

When the total approaches the physical limit, macOS starts **compressing memory** and eventually **swapping** to disk, which causes stutters and can trigger the freeze.

---

## Recommended Settings for 16 GB Macs

These settings were tested and found to be "seriously very playable" on a 16 GB M4. Adjust up or down based on your tolerance for stutters.

### In-Game Graphics Settings

| Setting | Recommended Value | Why |
|---|---|---|
| **Graphics Quality** | *Very Low* (then customise) | Starting point; see customisation below |
| **Resolution** | 1800×1169 fullscreen | Lower resolution = less GPU memory |
| **FPS Cap** | 120 (or 60 if unstable) | A 60 cap gives steadier pacing |
| **V-Sync** | Off | Reduces input latency |
| **Global & Teammate Skill Effects** | *Low* | Adds draw calls → main-thread work |
| **Shadow Quality** | *Very Low* | Reduces GPU memory |
| **Texture Quality** | **Medium** | ⭐ **Main memory lever** — see below |
| **Volumetric Fog** | Off | Expensive GPU effect |
| **Volumetric Cloud** | *Very Low* | Expensive GPU effect |
| **Anisotropic Filtering** | ×4 | Minor memory impact |
| **Ambient Occlusion** | *Very Low* | GPU-bound |
| **Scene / Vegetation Density** | *Low* | Adds draw calls |
| **Screen Space Reflections** | Off | GPU-bound |
| **Image Enhancement** | **DLSS → DLAA** (or TAAU/FSR3) | Native-resolution AA looks sharpest |
| **Sharpening** | 0–0.5 | Helps with DLSS softness |
| **Chromatic Aberration** | Off | Turns off a deliberate blur for free sharpness |
| **NVIDIA Reflex** | On | Reduces input latency |
| **Contact Shadows** | On | Minor cost |

### What Each Lever Actually Costs

| Lever | Cost Type | Impact on 16 GB Mac |
|---|---|---|
| **Texture Quality** | **Memory** | ⭐ The primary memory lever. Lower it first if you see hitches or freezes. |
| **Resolution / AA** | GPU | The GPU has headroom on M4; spend here for image quality. |
| **Shadows, Scene Details, Vegetation** | Draw calls → CPU | The main thread is already the bottleneck. |
| **Volumetric Fog / Cloud** | GPU | Set low or off. |

### CrossOver Bottle Settings

Ensure your `Arknights Endfield` bottle has:

| Setting | Value | Where to set |
|---|---|---|
| **Graphics Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Bottle Advanced Settings → Graphics |
| **DLSS (MetalFX)** | On (`DXMT_ENABLE_NVEXT=1`) | Only if using a DXMT build with the NGX fix |
| **MSync** | On (`WINEMSYNC=1`) | Bottle Advanced Settings → Graphics |
| **Launch Flag** | `-force-d3d11` | Gryphline launcher dropdown or `launch-endfield.sh` |

> **Note on DXMT vs D3DMetal:** DXMT uses roughly **half the RAM** of the D3DMetal path on 16 GB machines. If you are memory-constrained, prefer DXMT. On CrossOver 26.3's bundled DXMT 0.80, use **TAAU** or **AMD FSR3** instead of DLSS (DLSS is broken until the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) is included).

---

## The Memory-Pressure Freeze

### What It Looks Like

The game's picture **freezes completely while the sound keeps playing**. The machine may appear unresponsive. This is **not** a crash — it is macOS running out of usable memory and the kernel's memory compressor thrashing.

### How to Recognise It Early

While playing, open a Terminal and run:

```bash
sysctl vm.swapusage          # Look for swap climbing past ~6 GB
memory_pressure | tail -1    # System-wide free percentage
```bash

If swap is climbing past several GB and free memory is near zero, the freeze is likely coming. Force-quit `Endfield.exe` (progress is saved server-side), free memory by quitting other apps, and relaunch.

### What Happens During the Freeze

On a 16 GB M4 during the freeze (measured):

| Metric | Value |
|---|---|
| Game CPU usage | ~99–100% on one thread for 5+ minutes |
| GPU memory in use | **Collapsed from 5.4 GB to 0.4 GB** |
| GPU state | Mostly idle |
| Disk paging | Had calmed down to a few MB/s — the stall persists after swapping stops |

The Unity main/render thread is spinning on something that never arrives. The game **will not recover** on its own.

### Prevention

1. **Quit everything else.** Browsers, Discord, chat apps, Creative Cloud, AI assistants — every gigabyte another app holds is a gigabyte the compressor has to juggle.
2. **Cap the frame rate** at 60 or 120 rather than running uncapped.
3. **Lower Texture Quality first** — it is the single most effective memory lever.
4. **Use DXMT** rather than D3DMetal for the ~50% RAM reduction.
5. **Avoid large area transitions** (teleporting into a new zone) when memory is already tight.

---

## Vulkan vs DirectX 11 on 16 GB

Both renderers work. The choice is a trade-off:

| | DirectX 11 (DXMT) | Vulkan (MoltenVK) |
|---|---|---|
| **Memory usage** | 7.7–11 GB | 7.9–9.0 GB |
| **GPU memory in use** | 5.3–6.2 GB | 1.1–3.6 GB |
| **GPU busy** | 54–66% | 26–98% |
| **Swap used** | 2.4–4.9 GB | 5.6–5.8 GB |
| **Frame pacing** | Good | **Smoother** — better frame pacing |
| **DLSS** | ✅ Available | ❌ Not available (TAAU/FSR3 only) |
| **Shader compile time** | Faster | ~10 min first launch, ~3–4 min subsequent |

**Recommendation:** On 16 GB, **Vulkan** can feel smoother and uses less GPU memory, but it uses more swap. If you are already swap-constrained, stick with **DirectX 11 + DXMT**. The patched MoltenVK bundled by the FineWine Patcher fixes the black-screen-after-swapchain issue that affected earlier versions.

To launch in Vulkan mode:

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

---

## Thermal Considerations

Even on an actively cooled 16 GB MacBook Pro, expect:

- **CPU at ~100%** on at least one core sustained (Rosetta 2 JIT translation overhead)
- **Temperatures reaching ~90 °C** — this is normal for this workload
- **No throttling issues** on MacBook Pro, Mac Studio, or Mac mini

⚠️ **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac is required.**

---

## Troubleshooting Performance Issues

### "The game was running fine, now it's stuttering"

1. Check `sysctl vm.swapusage` — if swap is climbing, quit background apps.
2. Check that no other game instance is running (two copies fight over the same files).
3. Lower **Texture Quality** and **Resolution**.
4. If using Vulkan, delete the stale pipeline cache:
   ```bash
   rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### "The game freezes but sound keeps playing"

This is the memory-pressure freeze. Force-quit `Endfield.exe`, free memory, and relaunch with the recommended settings above.

### "I get a white/blank screen"

The game may have reset its renderer to **DirectX 12** after an update. DirectX 12 does not work under CrossOver 26.3. Fix: run the game in **DirectX 11** — use the Gryphline launcher's "Launch with DirectX 11" (dropdown next to Start), or launch with `-force-d3d11`.

### "I get error 1114 on unityplayer.dll"

This is usually caused by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies, or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default DLLs and launch via the Gryphline launcher.

### "The launcher opens and then immediately closes"

The launcher's Chromium/QtWebEngine renderer crashes on the GUI path. This is unrelated to performance. Use the direct wine path instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

Details: [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md).

---

## Monitoring Your Own Machine

Use these commands to diagnose performance live:

```bash

# Swap usage

sysctl vm.swapusage

# System-wide free memory percentage

memory_pressure | tail -1

# Biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU busy / VRAM

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# 5 seconds of call stacks (look for MTLCompiler / AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

---

## See Also

- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — the full measured breakdown including the memory-pressure freeze analysis
- **[graphics-performance.md](graphics-performance.md)** — graphics backends, GPTK4, and the Vulkan renderer
- **[troubleshooting.md](troubleshooting.md)** — common failures and fixes
- **[installation.md](installation.md)** — how to set up the bottle and launch the game
- **[performance.md](performance.md)** — hardware specs and FPS targets for other Mac configurations
