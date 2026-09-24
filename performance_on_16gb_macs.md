# Performance on 16 GB Macs

## 📄 Page Location
**Endfield_FineWine Wiki** → **User Guide** → **Performance on 16 GB Macs**

*This page documents measured performance, memory behavior, and optimization settings for running Arknights: Endfield on Apple Silicon Macs with 16 GB unified memory using the patched CrossOver Wine build.*

---

## 📋 Quick Overview

| Metric | 16 GB Mac (this repo) | 24 GB Mac (repo's test machine) |
|--------|----------------------|--------------------------------|
| **Game memory usage** | 7.7–11 GB (peaks at area loads) | 8.9 GB baseline |
| **GPU memory** | 5.3–6.2 GB | 5.4 GB baseline |
| **Frame rate** | 54–66% GPU utilization | 55–65% GPU utilization |
| **Playability** | "Seriously very playable" (session 2) | Stutter/freeze possible (session 1) |
| **Memory pressure** | 20–30% free at play | ~23% free, 80 MB truly free |

*Performance varies significantly based on background applications, in-game settings, and GPTK version.*

---

## 🎯 TL;DR (Too Long; Didn't Read)

- **Endfield runs on 16 GB Macs**, but memory is the limiting factor, not GPU performance
- **Quit all unnecessary apps** before playing — browsers, chat clients, Creative Cloud, AI assistants
- **Texture Quality** is the primary memory lever — keep at **Low** or **Medium** on 16 GB
- **DLSS → DLAA** provides the best balance of performance and image quality
- **Memory-pressure freezes** can occur; force-quit and relaunch if they happen
- **High Resolution Mode** should remain **off** (causes white screen on this configuration)

---

## 📊 Measured Performance Data

### Session 1: D3DMetal 3.0, other apps open

| Metric | Value |
|--------|-------|
| Endfield.exe memory (`top` MEM) | **8.9 GB** |
| GPU memory in use (AGX "In use system memory") | **5.4 GB** |
| GPU busy (AGX "Device Utilization %") | **56%** |
| Swap used | **6.8 GB of 8 GB** (1.1 M swap-outs); compressor holding 8.9 GB in 4.8 GB |
| Free memory (`memory_pressure`) | **~23% reported**, ~80 MB of truly free pages |
| Busiest game threads (`ps -M`) | **one at ~100% CPU** |
| `kernel_task` (includes memory compressor) | **47% CPU** |
| **Outcome** | ❌ **Stutter; froze after teleporting into a large area** |

**Other memory users in session 1:**
- Chrome: ~2.1 GB
- Game's `PlatformProcess.exe`: ~1.4 GB
- Claude desktop app: ~1.3 GB
- WindowServer: ~1.2 GB
- Gryphline launcher: ~1 GB
- Discord: ~0.4 GB
- Creative Cloud: ~0.4 GB

### Session 2: GPTK 4.0b2, browsers/chat closed

| Metric | Value |
|--------|-------|
| Endfield.exe memory (`top` MEM) | **7.7 GB → 11 GB** (as areas loaded and settings raised) |
| GPU memory in use (AGX "In use system memory") | **5.3 → 6.2 GB** |
| GPU busy (AGX "Device Utilization %") | **54–66%** |
| Swap used | **2.4 GB at launch → 4.9 GB** |
| Free memory (`memory_pressure`) | **70% at launch → 20–30% in play** |
| Busiest game threads (`ps -M`) | **~100%, 27–36%, 20–26%** |
| `kernel_task` | *not measured* |
| **Outcome** | ✅ **"Seriously very playable", no freeze** |

### Key Observations

1. **Memory is the bottleneck**, not GPU — a PC with 16 GB RAM + 8 GB graphics card has effectively ~24 GB total
2. **Closing browsers/chat** significantly improves free memory at launch (70% vs 23%)
3. **GPU utilization stays steady** at ~55–66% regardless of session — the Unity main thread under Rosetta (~100% of one core) is the frame-rate limiter
4. **GPTK 4.0b2** improves launch memory pressure but doesn't eliminate the 16 GB constraint

---

## 🧠 The Memory-Pressure Freeze

### What Happens

In session 1, teleporting into a large area caused the picture to freeze while **sound kept playing**. During the freeze:

- **One game thread** (Unity main/render thread) at **~99–100% CPU** for 5+ minutes, ~20% in the kernel, with very high context-switch and Mach-call counts — spinning on something that never arrived
- **GPU memory in use collapsed from 5.4 GB to 0.4 GB**, GPU mostly idle, no GPU hang/restart in system log
- **No `Player.log` output** after the new area's assets finished loading
- **Disk paging** calmed to a few MB/s — the stall persisted after swapping did
- **Never recovered** on its own

### Recovery Procedure

1. **Force-quit `Endfield.exe`** — progress is saved server-side
2. **Free memory** (close other apps)
3. **Relaunch the game**

### Early Warning Sign

While playing, monitor if **swap climbing past ~6 GB** with **free memory near zero** — this is a strong predictor of an impending freeze.

---

## ⚙️ Settings That Work on 16 GB Macs

### Recommended Starting Configuration

| Setting | Recommended Value | Why |
|---------|------------------|-----|
| **Graphics Quality** | **Very Low** → customize | Primary memory lever; textures live in unified memory |
| **Resolution** | **1800×1169 fullscreen** ("More Space") | Balanced pixel count; "Default" (1512×982) is ~30% fewer pixels |
| **FPS** | **120** (if stable) / **60** (for steadier pacing) | 120 holds if GPU has headroom; 60 gives steadier pacing |
| **V-Sync** | **Off** | Reduces input lag; avoids forcing frame caps |
| **Global Skill Effects** | **Low** | Adds draw calls for main thread bottleneck |
| **Teammate Skill Effects** | **Low** | Same as above |
| **Shadow Quality** | **Very Low** | Adds draw calls; secondary memory impact |
| **Texture Quality** | **Medium** (drop to Low if hitches/freezes) | *Main* memory lever — textures in unified memory |
| **Volumetric Fog** | **Off** | Reduces memory usage |
| **Volumetric Cloud** | **Very Low** | Reduces