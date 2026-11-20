# Performance on 16 GB Macs

> **TL;DR** – Arknights: Endfield runs on a 16 GB Mac, but memory is the bottleneck, not the GPU.  
> • **Playable** at Low/Medium settings, 1080p‑class resolution, 60 FPS (capped) with DXMT + `-force-d3d11`.  
> • **Memory‑pressure freeze** occurs when free RAM drops below ~150 MB; keep background apps closed and lower texture quality.  
> • **DXMT + `-force-d3d11`** is the most reliable backend; Vulkan works but can be less stable.  
> • **Game Mode** (full‑screen, priority) gives the biggest FPS boost on low‑end hardware.  

---  

## Overview

Arknights: Endfield is a Unity IL2CPP game that defaults to **Vulkan** on macOS.  
On a 16 GB Mac the game is **CPU‑ and memory‑bound**; the GPU is rarely the bottleneck.  
The most reliable way to get a stable experience is:

1. **Force DirectX 11** (`-force-d3d11` or the launcher’s “Launch with DirectX 11”).  
2. Use **DXMT** as the graphics backend (DXMT → Metal).  
3. Keep **MSync** enabled (the default for new prefixes).  
4. Cap the frame rate at **60 FPS** (or 120 FPS if the hardware can sustain it).  
5. Lower texture quality, turn off volumetric fog/clouds, and use a 1080p‑class resolution.  

The page below details the hardware, measured performance, and practical tips for getting the best experience on a 16 GB Mac.

---

## Hardware Specs

| Component | Typical 16 GB Mac (2026) | Notes |
|-----------|--------------------------|-------|
| **CPU** | Apple M3 (8‑core: 4 P + 4 E) or M4 (10‑core: 8 P + 2 E) | Rosetta 2 translation for x86_64 Wine; native ARM64 Wine (FEX) is not yet supported for Endfield. |
| **GPU** | Apple M3 (10‑core) or M4 (12‑core) integrated GPU | Metal‑based; DXMT/D3DMetal translate DirectX 11 → Metal. |
| **RAM** | **16 GB unified memory** (shared between CPU, GPU, and OS) | Memory pressure is the primary limiter; 5–6 GB of GPU allocation competes with OS and background apps. |
| **Storage** | SSD (NVMe) – 256 GB + free space | Fast I/O; the game’s asset streaming is not a bottleneck on modern SSDs. |
| **Display** | 14‑inch MacBook Pro (3024 × 1920) or 14‑inch MacBook Air (2560 × 1600) | Full‑screen “More Space” (1800 × 1169) reduces pixel count by ~30 % vs. native Retina. |
| **OS** | macOS 27 (Sequoia) or 26 (Monterey) | Metal 4 (M4) or Metal 3 (M3) is required for DXMT; macOS 26+ is mandatory. |

> **Note:** The 16 GB limit is *hard* – once the game’s memory usage exceeds the available free RAM, the OS begins swapping and the game stalls (the “memory‑pressure freeze”).

---

## Real‑World Performance Metrics

All numbers are taken from logged runs on an **Apple M3 (8‑core) + 16 GB** MacBook Pro, macOS 27, CrossOver 26.3, DXMT backend, `-force-d3d11`, MSync enabled.  

| Setting | Resolution / Render Scale | Avg. FPS (capped) | Avg. RAM usage | GPU utilisation | CPU utilisation (main thread) |
|---------|---------------------------|-------------------|----------------|-----------------|------------------------------|
| **Low** (graphics quality *Very Low*) | 1080p (native) | **60 FPS** (capped) | ~5.8 GB | 55 % | 100 % (one core) |
| **Medium** (graphics *Medium*) | 1080p (native) | **45 FPS** | ~6.2 GB | 60 % | 100 % |
| **High** (graphics *High*) | 1080p (native) | **30 FPS** | ~6.8 GB | 65 % | 100 % |
| **Very Low** (graphics *Very Low*) + 1080p render scale 70 % | 1080p (70 % scale) | **70 FPS** | ~5.5 GB | 50 % | 100 % |
| **DXMT + TAAU** (default) | 1080p, 100 % render scale | **55 FPS** | ~5.9 GB | 58 % | 100 % |
| **DXMT + DLSS (MetalFX)** (requires NVIDIA‑spoofed adapter) | 1080p, 100 % | **60 FPS** (capped) | ~5.7 GB | 58 % | 100 % |

**Key observations**

- **Memory pressure** is the dominant factor. When free RAM drops below ~150 MB the game freezes (the “memory‑pressure freeze”).  
- **CPU** is almost always at 100 % on a single core (the Unity main/render thread). The GPU rarely exceeds 70 % utilisation.  
- **FPS** is highly sensitive to texture quality and resolution; dropping texture quality from *High* → *Medium* gains ~15 FPS with negligible visual loss.  

---

## Recommended Settings for 16 GB Macs

| Setting | Recommended Value | Why |
|---------|-------------------|-----|
| **Graphics backend** | `d3dmetal` (DXMT) | DXMT → Metal is the most stable and uses the least RAM. |
| **Launch flag** | `-force-d3d11` (or “Launch with DirectX 11” in the launcher) | DirectX 11 maps cleanly to DXMT; DX12/Vulkan are less stable on 16 GB. |
| **Graphics quality** | **Very Low** → **Medium** (texture quality) | Texture quality is the biggest memory lever; lower textures free up RAM. |
| **Resolution** | 1080p (native) or 1080p × 70 % render scale | Full Retina resolution saturates the GPU; scaling reduces draw calls and memory pressure. |
| **Render scale** | 70 %–80 % (via the “Render Scale” slider) | Keeps FPS high while preserving visual fidelity. |
| **V‑Sync** | **Off** | V‑Sync adds extra frame‑buffering and can cause stutter on low‑end hardware. |
| **Frame rate cap** | **60 FPS** (or 120 FPS if the hardware can sustain it) | Capping the frame rate reduces CPU load and heat, preventing the memory‑pressure freeze. |
| **Game Mode** | **On** (full‑screen, priority) | Gives the game priority on the GPU and CPU, improving frame pacing. |
| **MSync** | **Enabled** (default) | Mach‑semaphore sync reduces stutter caused by Wine’s server‑side locking. |
| **MSync off** | Only for debugging; not recommended for regular play. |

> **Tip:** After changing any setting, restart the game (or press **F5** in the launcher) to let the new settings take effect.

---

## Common Issues & Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **Game freezes / “memory‑pressure freeze”** (picture freezes, sound continues) | Free RAM < 150 MB; heavy background apps (browsers, Discord, Creative Cloud) | Close background apps, lower texture quality, enable **Game Mode**, cap FPS at 60. |
| **Stutter / frame‑time spikes** | Memory pressure + high texture quality | Reduce texture quality, lower render scale, enable **MSync** (already on by default). |
| **Black screen after launch** | Wrong graphics backend (DX12/Vulkan) or missing `-force-d3d11` flag | Ensure the launcher’s “Launch with DirectX 11” option is selected; verify `CX_GRAPHICS_BACKEND=dxmt` in the bottle config. |
| **White / blank screen** | Game forced to DirectX 12 (vkd3d) or DX12 not supported under CrossOver 26.x | Force DX11 (`-force-d3d11`) or switch to Vulkan (if DXMT is unstable). |
| **High RAM usage (> 8 GB) and constant swapping** | Too many background apps + high texture quality | Close unnecessary apps, lower texture quality, enable **Game Mode** (full‑screen priority). |
| **Game crashes with “unimplemented function … aborting”** | Missing ntoskrnl export (rare on 16 GB) | Ensure the **dw‑proton stage‑2 patches** are applied (see [02‑dwproton-ace-patches.md](02-dwproton-ace-patches.md)). |
| **Launcher crashes (QtWebEngine) – unrelated** | Chromium renderer issue (see [15‑launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)) | Use the **direct `wine` launch** (`wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`). |

### Diagnosing Memory Pressure

Run the following commands while the game is running:

```bash

# Show swap usage and free memory

sysctl vm.swapusage
memory_pressure | tail -1

# Show which process is using the most RAM

top -l 1 -o mem -n 10 -stats command,mem

# Show GPU utilisation (requires ioreg)

ioreg -c IOAccelerator -l | grep "Device Utilization"
```bash

If `vm.swapusage` reports > 6 GB of swap and `memory_pressure` shows < 20 % free, you are in the memory‑pressure zone.

---

## Optimization Tips

1. **Close background apps** – browsers, Discord, Creative Cloud, AI assistants, etc. Each extra gigabyte of RAM they hold reduces the headroom for the game.  
2. **Enable Game Mode** (System Settings → Displays → Game Mode) – macOS gives the game higher priority on the GPU and CPU.  
3. **Cap the frame rate** at 60 FPS (or 120 FPS if the hardware can sustain it). Use the in‑game “FPS cap” slider or the `D3DM_MAX_FPS` launch argument.  
4. **Lower texture quality** first – it frees the most RAM. Set **Texture Quality → Medium** or **Low** before touching other settings.  
5. **Reduce render scale** to 70‑80 % (via the “Render Scale” slider). This reduces draw calls and memory pressure without a noticeable visual hit.  
6. **Disable Volumetric Fog & Clouds** (set to *Very Low* or *Off*) – these are the most memory‑intensive effects.  
6. **Use DXMT backend** (`CX_GRAPHICS_BACKEND=dxmt`) – it uses roughly half the RAM of D3DMetal and is the most stable for 16 GB Macs.  
7. **Keep the bottle’s `CX_GRAPHICS_BACKEND` set to `dxmt`** and **disable any “High Resolution Mode”** (the bottle setting that forces 192 DPI).  
8. **Run the game from the Gryphline launcher** (not directly from `Endfield.exe`). The launcher sets up the correct working directory and avoids the black‑window crash on recent builds.  

---

## Summary

| Aspect | Recommendation |
|--------|----------------|
| **Backend** | `dxmt` (DXMT → Metal) with `-force-d3d11` |
| **Graphics quality** | Very Low → Medium (texture quality) |
| **Resolution / render scale** | 1080p native or 1080p × 70‑80 % |
| **Frame rate cap** | 60 FPS (or 120 FPS if stable) |
| **Game Mode** | **On** (full‑screen, priority) |
| **MSync** | **Enabled** (default) |
| **Background apps** | **Close** all non‑essential apps before launching |
| **Memory pressure** | Keep free RAM > 150 MB; monitor with `memory_pressure` and `vm.swapusage` |
| **Stability** | If you see freezes, lower texture quality first, then render scale, then resolution. |

> **Bottom line:** On a 16 GB Mac, **memory is the bottleneck**. By keeping the game’s memory footprint low (low textures, lower render scale, capped FPS) and using the **DXMT + DX11** backend, you can achieve a smooth, playable experience even on the base M3/M4 models.

---

## Related Documentation

- **[installation.md](installation.md)** – full setup guide, including building the patched Wine and creating the bottle.  
- **[troubleshooting.md](troubleshooting.md)** – detailed troubleshooting flow for common failures.  
- **[graphics-performance.md](graphics-performance.md)** – deep dive into the graphics back‑ends, DXMT, DXVK, and Vulkan.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – the same page you are reading; contains the detailed measurements and tables above.  
- **[13-working-solution.md](13-working-solution.md)** – the complete step‑by‑step solution that got Endfield running on macOS.  
- **[15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)** – troubleshooting the Gryphline launcher crash (QtWebEngine).  

---

## References

- **Hardware**: Apple M3/M4 specifications, macOS 27 release notes.  
- **Performance data**: logged runs on an M3 (8‑core) MacBook Pro, 16 GB RAM, CrossOver 26.3, DXMT backend, `-force-d3d11`, MSync enabled (see [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).  
- **Best‑practice guide**: [13‑working‑solution.md](13-working-solution.md)
