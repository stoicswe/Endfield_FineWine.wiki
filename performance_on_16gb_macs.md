# Performance on 16 GB Macs

> **TL;DR** – Endfield runs on a 16 GB Mac, but memory is the limiting factor, not the GPU.  
> Use DirectX 11, keep graphics settings low‑medium, close background apps, and expect ~30–45 FPS. Memory‑pressure freezes can occur if swap exceeds ~6 GB.

---

## Frame Rate & Quality Settings

| Mac Tier | Recommended Settings | Expected FPS |
|----------|----------------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Medium, 100 % render scale | ~60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Low / Very Low | 30–45 FPS |
| **MacBook Air (any chip)** | ❌ Not recommended | — |

> For tuning notes specific to 16 GB machines, see **[14 — Performance on 16 GB Macs](#14-performance-on-16gb-macs)**.

---

## Thermal & CPU Behaviour

### CPU Utilization

- The Unity main/render thread runs at ~100 % of a single core under Rosetta 2 JIT translation.  
- All other cores remain idle; the CPU is the primary bottleneck.

### Temperatures

- Expect the chip to reach **~90 °C** under sustained play on actively cooled machines.  
- Apple Silicon is designed to operate up to **100–105 °C** before hard throttling.

### Swap Pressure

- Unified memory means the game’s 5–6 GB GPU allocation competes with the OS and other apps for the same physical RAM pool.  
- **Swap usage > 6 GB** is a warning sign; free memory near zero often precedes a freeze.

---

## ⚠️ MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained Rosetta 2 translation generates intense heat, causing severe thermal throttling, frequent stalls, and rapid battery drain. An **actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) is required for reliable performance.

---

## Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** – every x86_64 instruction block is translated to ARM64 at runtime, inflating the instruction count.  
2. **Unity IL2CPP single‑threaded render dispatch** – the main thread is extremely hot and runs at ~100 % of a core.  
3. **Unified memory pressure** – 5–6 GB GPU allocations share the same physical RAM pool with the OS and other apps.

---

## Tips to Improve Performance

- **Close heavy background apps** (browsers, Discord, Creative Cloud, AI assistants) before launching.  
- **Force DirectX 11** (`-force-d3d11` or “Launch with DirectX 11” in the Gryphline launcher) to avoid the experimental Vulkan path.  
- **Set in‑game resolution to 1080p** or use the **70–80 % render scale** slider to reduce GPU memory pressure.  
- **Enable MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).  
- For 16 GB Macs, lower **Texture Quality** first, then adjust **Shadows**, **Scene Details**, and **Vegetation Density** before touching resolution or anti‑aliasing.

---

## Checking your own machine

Run these commands to see your own resource usage:

```bash

# Swap usage

sysctl vm.swapusage

# System‑wide free percentage

memory_pressure | tail -1

# Largest memory consumers

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization (requires ioreg)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

---

## Vulkan renderer (experimental)

The game’s Vulkan renderer runs through **MoltenVK** (Vulkan → Metal). It works with **MoltenVK 1.4.2+**, but may black out after an FPS or V‑Sync change due to a swapchain recreation bug. To use it:

```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

If you experience a black screen, reinstall MoltenVK 1.4.2 or the patched version, or fall back to DirectX 11.

---

## Conclusion

Performance on a 16 GB Mac is achievable with the right settings and environment. The key is to keep the CPU and memory load low, use DirectX 11, and avoid the MacBook Air. For deeper analysis, see the full performance report in **[14 — Performance on 16 GB Macs](#14-performance-on-16gb-macs)**.
