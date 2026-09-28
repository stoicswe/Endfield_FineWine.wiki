# Performance on 16 GB Macs

*Endfield_FineWine – User Guide*  

> **TL;DR** – Endfield runs on a 16 GB Mac, but memory is the bottleneck, not the GPU. Quit background apps, use DirectX 11, keep texture quality medium, and you’ll get a playable experience. See the detailed measurements, settings that work, and how to monitor your own machine below.  

---  

## 1. TL;DR

- **Endfield fits** on a 16 GB Mac (M4, macOS 27.0, CrossOver 26.2/26.3) with **Low/Very Low** graphics.  
- **Frame‑rate** is limited by the **CPU** (Rosetta 2 JIT + Unity IL2CPP main thread) – the GPU is only ~55 % busy.  
- **Memory pressure** is the real limit: the game’s 5–6 GB of GPU allocations share the same 16 GB pool as the OS and other apps.  
- **Quit heavy background apps** (browsers, chat, Creative Cloud, AI assistants) before launching.  
- **Set the game to DirectX 11** (via the Gryphline launcher or `-force-d3d11`). Vulkan is experimental and needs a newer MoltenVK.  
- **Enable MSync** in the bottle settings (already configured by `create-bottle.sh`).  
- **Watch for the memory‑pressure freeze** (sound keeps playing, picture freezes, swap climbs past ~6 GB).  

---  

## 2. Hardware & Real‑World Setup

| Item | Value (tested) |
|------|----------------|
| **Mac** | Apple **M4** (10‑core CPU: 8P + 2E), **16 GB** unified memory |
| **macOS** | 27.0 (Sequoia) |
| **CrossOver** | 26.2.0 / 26.3.0 (both tested) |
| **Game version** | 1.5.3 (DirectX 11 mode) |
| **Display** | “More Space” (1800 × 1169) – 1512 × 982 “Default” size also works |
| **Tools used** | `top`, `vm_stat`, `sysctl vm.swapusage`, `memory_pressure`, `ps -M`, `ioreg` (GPU stats) |

> **Note:** The same setup on an M4 Pro with 24 GB yields ~60 FPS on Medium; the 16 GB configuration is the “low‑memory” variant described here.

---  

## 3. Frame Rate & Quality Settings

| Mac Tier | Recommended Settings | Expected FPS |
|----------|----------------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Medium, 100 % render scale | ~60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Low / Very Low | 30–45 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** – no active cooling, severe throttling | — |

> **Tip:** The in‑game graphics settings are saved in `Software\\Gryphline\\Endfield` (registry‑style). Changing them after a game update will reset the renderer back to Vulkan/DX12 → white screen. Re‑select **DirectX 11** in the launcher dropdown or use `-force-d3d11` to keep the stable path.

---  

## 4. Thermal & CPU Behaviour

- **CPU:** The Unity main/render thread is **100 % saturated** on a single core (Rosetta 2 JIT overhead).  
- **Temperature:** Expect the chip to reach **≈90 °C** under sustained play on actively cooled machines (MacBook Pro, Mac Studio, Mac mini). This is normal; Apple Silicon can operate up to 100–105 °C before throttling.  
- **Swap pressure:** Performance is **CPU‑ and RAM‑bound**, not GPU‑bound. The game’s 5–6 GB of GPU allocations compete directly with the OS and other apps for the unified memory pool.  

> **Bottom line:** The bottleneck is **CPU single‑core strength** and **RAM bandwidth**, not the GPU.

---  

## 5. Bottleneck Summary

| Factor | Why it matters |
|--------|----------------|
| **Rosetta 2 JIT overhead** | Every x86_64 instruction block is translated to ARM64 at runtime; VMProtect’s NOP‑heavy code dramatically increases the number of unique blocks that must be JIT‑compiled. |
| **Unity IL2CPP single‑threaded render dispatch** | The main thread is extremely hot; it is the primary CPU consumer. |
| **Unified memory pressure** | 5–6 GB of GPU VRAM share the same physical RAM as the OS and other processes. On a 16 GB machine this leaves little headroom. |

---  

## 6. Tips to Improve Performance

- **Close heavy background apps** before launching (Chrome, Discord, Creative Cloud, AI assistants, etc.).  
- **Launch with DirectX 11** (`-force-d3d11` or “Launch with DirectX 11” in the Gryphline launcher). Vulkan is experimental and may add overhead.  
- **Set render scale to 70–80 %** or lower the resolution to 1080p if you see stutters.  
- **Enable MSync** in the bottle settings (already on by default).  
- **Adjust texture quality** – **Medium** is a good starting point; drop to **Low** if you experience freezes in large areas.  
- **Turn off Volumetric Fog / Volumetric Cloud** (set to *Very Low*).  
- **Use DLAA (DLSS‑style) for sharper image** if you need extra AA without extra frames.  
- **Keep “High Resolution Mode” off** – it quadruples pixel count and causes a white screen.  

---  

## 7. What Was Measured

| Session | CrossOver version | Graphics backend | Background apps | Endfield.exe memory (top) | GPU memory in use | GPU busy % | Swap used | Free memory | Outcome |
|---------|-------------------|------------------|-----------------|---------------------------|-------------------|------------|-----------|-------------|---------|
| **1** (D3DMetal 3.0, apps open) | 26.2.0 | D3DMetal 3.0 | Chrome 2.1 GB, Discord 0.4 GB, Creative Cloud 0.4 GB, WindowServer 1.2 GB | 8.9 GB | 5.4 GB | 56 % | 6.8 GB (1.1 M swap‑outs) | ~23 % free | **Stutter; froze** after teleporting to a large area |
| **2** (GPTK 4.0b2, apps closed) | 26.3.0 | D3DMetal 4.0b2 | Browsers/Chat closed | 7.7 GB → 11 GB (as areas loaded) | 5.3 → 6.2 GB | 54–66 % | 2.4 GB → 4.9 GB | 70 % → 20–30 % | **Seriously very playable**, no freeze |

*Other large memory users in session 1:* `PlatformProcess.exe` ≈ 1.4 GB, `Gryphline launcher` ≈ 1 GB, `Discord` ≈ 0.4 GB, `Creative Cloud` ≈ 0.4 GB.

---  

## 7.1 Memory‑Pressure Freeze (Detailed)

During session 1 the game **froze** while teleporting into a large area:

- **CPU:** One Unity thread at ~99–100 % (mostly kernel) with high context‑switch count – it was spinning on something that never arrived.  
- **GPU:** Memory in use collapsed from **5.4 GB → 0.4 GB**; GPU was mostly idle, no hang/restart in the system log.  
- **Disk:** Paging slowed to a few MB/s; the stall persisted even after swapping calmed down.  
- **Result:** The process never recovered. Force‑quit `Endfield.exe` (progress is saved server‑side), free memory, and relaunch.  

**Early warning:** watch for **swap climbing past ~6 GB** while **free memory is near zero**.

---  

## 7.2 Settings that Work on 16 GB

A proven playable configuration (session 2) was:

- **Graphics Quality:** *Very Low* (then customised)  
- **Resolution:** 1800 × 1169 fullscreen (or “Default” 1512 × 982 for less pixel count)  
- **FPS:** 120, **V‑Sync off**  
- **Global & Teammate Skill Effects:** *Low*  
- **Shadow Quality:** *Very Low*  
- **Texture Quality:** *Medium* (the main memory lever)  
- **Volumetric Fog:** *off*  
- **Volumetric Cloud:** *Very Low*  
- **Anisotropic:** ×4  
- **Ambient Occlusion:** *Very Low*  
- **Scene / Ambient Details & Vegetation Density:** *Low*  
- **Screen Space Reflections:** *off*  
- **Image Enhancement:** **DLAA** (native‑resolution AA) – looks sharpest; switch to Quality if needed.  
- **Sharpening:** 0.3–0.5 (helps with DLAA)  
- **Frame cap:** 120 (or 60 for steadier pacing)  
- **Device Load warning:** can be ignored – the game reports “Hardware overloaded” based on a spoofed NVIDIA adapter and a Rosetta‑bound main thread.  

**What each lever costs:**  

- **Texture Quality** – directly reduces unified‑memory pressure (textures live in the same pool).  
- **Shadows, Scene Details, Vegetation Density** – add draw calls, increasing main‑thread work.  
- **Resolution / AA** – GPU work; the GPU has headroom, so these are safe to adjust.  
- **DLSS / DLAA** – provides visual quality with minimal FPS impact on the Metal path.  

---  

## 7.3 Vulkan Renderer (Experimental)

- **CrossOver 26.2** ships **MoltenVK 1.2.10**; the game’s Vulkan renderer works but **fails after a swapchain recreation** (black screen).  
- **MoltenVK 1.4.2** (or the patched version from `patches/moltenvk`) fixes the black‑screen issue.  
- Launch with `GFXARGS=-force-vulkan` (or via the launcher’s “Launch with Vulkan” option).  

**Performance snapshot (16 GB M4, CrossOver 26.2, stock MoltenVK 1.4.2):**  

| Metric | Value |
|--------|-------|
| Endfield.exe memory | 7.9 → 8.4 GB |
| GPU memory in use | 1.1 → 3.1 GB |
| GPU busy | 26 % → 94 % |
| Swap used | 5.6 GB (flat) |
| Outcome | Smooth until an FPS change caused a black screen; with patched MoltenVK the experience is smoother than DX11. |

**Recommended Vulkan settings (stock 1.4.2):**  

- Graphics Quality *Custom*  
- Fullscreen 1800 × 1169  
- **FPS 60, V‑Sync off**  
- **Texture Quality *High*** (more VRAM, but still manageable)  
- **Volumetric Fog off, Volumetric Cloud *Very Low***  
- **Anisotropic ×1**  
- **Ambient Occlusion *Very Low***  
- **Scene / Ambient Details & Vegetation Density *Low***  
- **Chromatic Aberration off**  
- **Screen Space Reflections off**  
- **Image Enhancement: AMD FSR3 → Native AA** (FSR Frame Generation makes it slower)  

---  

## 8. Checking Your Own Machine

Run these commands in a terminal to get a quick health check:

```bash

# Swap usage (how much swap is actually being used)

sysctl vm.swapusage

# System‑wide free percentage (memory_pressure output)

memory_pressure | tail -1

# Top memory consumers (replace 10 with any number you like)

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilisation & memory (requires ioreg)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

**Interpretation guide**

- **Swap > 6 GB** + **free memory ≈ 0 %** → you are approaching the memory‑pressure freeze.  
- **GPU busy %** around 50–70 % is typical; > 90 % may indicate the game is CPU‑bound.  
- **Free memory** below 10 % on a 16 GB machine is a red flag – quit background apps before launching.  

---  

## 9. Summary

- **Endfield runs** on a 16 GB Mac, but **memory is the limiting factor**.  
- **CPU** (Rosetta 2 + Unity main thread) dominates performance; the GPU is under‑utilised.  
- **Quit background apps**, **use DirectX 11**, **set texture quality to Medium**, and **enable MSync** for the best experience.  
- **Monitor** swap usage and free memory; if swap climbs past ~6 GB with little free RAM, you’ll hit the memory‑pressure freeze.  
- **Vulkan** is experimental – upgrade to MoltenVK 1.4.2 (or the patched version) for a smoother experience, but DX11 remains the most reliable path.  

For deeper troubleshooting, see **[troubleshooting.md](troubleshooting.md)** and the **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** page for additional measured numbers and tips.  

---  

*Document version: 2026‑09‑23*   (last updated)
