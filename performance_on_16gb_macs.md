# Performance on 16GB Macs

> **Tested on:** MacBook Pro 14", Apple **M4** (10-core CPU), **16 GB** unified memory, macOS 27.0, CrossOver 26.2.0 with Endfield_FineWine patches, Endfield 1.5.3 in DirectX 11 mode.

This guide covers what to expect, how to optimize, and how to troubleshoot performance on memory-constrained Macs. For the full technical breakdown, see [Technical Architecture](technical.md).

---

## What to Expect

### Frame Rate Targets

| Settings | Expected FPS | Notes |
|---|---|---|
| Very Low + 1080p | 35–45 FPS | Playable, may stutter in heavy scenes |
| Low + 1080p | 30–40 FPS | Stable for casual play |
| Medium + 1080p | 25–35 FPS | CPU-bound; GPU has headroom |
| High + 1080p | 20–30 FPS | Not recommended on 16GB |

**Key insight:** Performance is **CPU and RAM bound**, not GPU. The game's Unity main thread runs at ~100% under Rosetta 2 translation, and unified memory means GPU allocations (5–6 GB) compete directly with system RAM.

### Thermal Behavior

- **CPU:** Fully maxed out during gameplay
- **Temperatures:** ~90°C on actively cooled Macs (normal for this workload)
- **Fan noise:** Expect constant fan activity on MacBook Pro; Mac mini/Mac Studio are quieter

⚠️ **MacBook Air is NOT recommended** — no active cooling causes severe thermal throttling within minutes.

---

## Memory Management

### The Unified Memory Constraint

Unlike PCs with dedicated VRAM, Macs share system RAM with the GPU. On 16GB machines:

- **Game memory usage:** 7.7–11 GB (varies by loaded areas)
- **GPU memory:** 5.3–6.2 GB
- **Available for OS/other apps:** ~4–5 GB

### Preventing the Memory-Pressure Freeze

The game may freeze with sound still playing when memory is exhausted. Warning signs:

- Swap usage climbing past 6 GB
- Free memory near zero (`memory_pressure` reports <20%)
- One game thread at ~100% CPU for 5+ minutes

**If this happens:** Force-quit Endfield, free memory, relaunch. Progress is saved server-side.

### Recommended Background Apps

Close these before launching:
- Chrome/Edge (2+ GB each)
- Discord (~0.4 GB)
- Creative Cloud (~0.4 GB)
- Any other browser tabs

---

## Optimization Guide

### Step 1: Set the Renderer to DirectX 11

**This is mandatory.** Endfield defaults to Vulkan/DX12, which fails under CrossOver.

**Via Gryphline launcher:**
1. Open CrossOver_Endfield_Patch.app
2. Select "Arknights Endfield" bottle
3. Double-click GRYPHLINK
4. Click the dropdown next to **Start** → **"Launch with DirectX 11"**

**Via command line:**
```bash
./scripts/launch-endfield.sh

# Or with custom graphics args:

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh
```yaml

### Step 2: Configure In-Game Settings

**Recommended starting point for 16GB:**

1. Open Endfield → Settings → Graphics
2. Set **Graphics Quality** to *Very Low*
3. Set **Resolution** to 1800×1169 (or "Default" for 1512×982 on 14")
4. Set **FPS** to 120, **V-Sync** off
5. Adjust these memory-sensitive settings:

| Setting | Recommended | Why |
|---|---|---|
| Texture Quality | Medium or Low | Main memory lever |
| Shadow Quality | Very Low | Reduces draw calls |
| Scene/Ambient Details | Low | CPU-bound |
| Vegetation Density | Low | CPU-bound |
| Volumetric Fog | Off | GPU memory |
| Volumetric Cloud | Very Low | GPU memory |
| Screen Space Reflections | Off | GPU memory |
| Anisotropic Filtering | ×4 | Minimal impact |
| Image Enhancement | DLAA or Quality | DLSS works via MetalFX |
| NVIDIA Reflex | On | Reduces input lag |

### Step 3: Enable MSync

MSync reduces input lag. The `create-bottle.sh` script sets this automatically, but verify:

1. Open CrossOver_Endfield_Patch.app
2. Select "Arknights Endfield" bottle → **Advanced Settings**
3. Ensure **MSync** is enabled

### Step 4: Monitor Performance

Use these commands to check your Mac's status:

```bash

# Check swap usage

sysctl vm.swapusage

# Check system-wide free memory

memory_pressure | tail -1

# Find biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check game thread CPU usage

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Troubleshooting

### Low Frame Rates

**Symptom:** FPS below 30 on Low settings

**Check:**
1. Is the game running in DirectX 11? (Vulkan/DX12 won't work properly)
2. Are background apps consuming memory?
3. Is swap usage high? (`sysctl vm.swapusage`)

**Fix:** Close background apps, lower Texture Quality to Low, ensure MSync is on.

### Stuttering in Large Areas

**Symptom:** Hitches when teleporting or loading new areas

**Cause:** Memory pressure — the game is swapping.

**Fix:**
1. Lower Texture Quality to Low
2. Close all other applications
3. Consider restarting the game to clear memory

### White Screen After Game Update

**Symptom:** Game updates and screen goes white/blank

**Cause:** Update reset renderer to Vulkan/DX12.

**Fix:** Re-select "Launch with DirectX 11" in the launcher dropdown.

### High CPU Usage but Low FPS

**Symptom:** CPU at 100%, GPU at 50–60%, FPS low

**Explanation:** This is expected on 16GB Macs. The Unity main thread under Rosetta 2 is the bottleneck. No settings change will fix this — it's a hardware limitation.

### Vulkan Mode Issues (Experimental)

If you're using Vulkan (not recommended on 16GB):

- **Black screen after FPS/V-Sync change:** MoltenVK swapchain bug. Use DX11 instead.
- **Stretched polygons:** Stale pipeline cache. Delete `vulkan_pso_cache.bin`:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

---

## When to Consider Upgrading

| Symptom | Likely Cause | Solution |
|---|---|---|
| Consistent <25 FPS on Very Low | CPU bottleneck | M4 Pro/Max or faster |
| Frequent freezes | Memory pressure | 24GB+ unified memory |
| Thermal throttling | Cooling limitation | Actively cooled Mac (Pro/Mini/Studio) |
| Swap usage >7GB | RAM insufficient | 24GB+ or close more apps |

---

## Related Documentation

- **[Installation Guide](installation.md)** — Full setup instructions
- **[Graphics & Performance](graphics-performance.md)** — Backend selection, GPTK4
- **[Troubleshooting](troubleshooting.md)** — Common failures and fixes
- **[Technical Architecture](technical.md)** — Under-the-hood details
- **[14-Performance Measurements](14-performance-on-16gb-macs.md)** — Raw measurement data

---

## Quick Reference

```bash

# Launch with DirectX 11 (recommended)

./scripts/launch-endfield.sh

# Launch with debug logging (if reporting issues)

DEBUG=light ./scripts/launch-endfield.sh

# Check memory pressure

memory_pressure | tail -1

# Check swap

sysctl vm.swapusage
```text

**Remember:** On 16GB Macs, Endfield is playable but memory is the limit, not the GPU. Close background apps, use DirectX 11, and keep Texture Quality at Low or Medium for the best experience.
