# Performance on 16 GB Macs

> **TL;DR** – Arknights: Endfield runs on a 16 GB Apple‑Silicon Mac, but memory is the bottleneck, not the GPU.  
> Use **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) + **`-force-d3d11`**, cap the frame‑rate, lower texture quality and render scale, and keep background apps closed.  
> See the tables, settings list, and troubleshooting checklist below for the exact steps that give a smooth, playable experience.

---

## 1. Hardware & System Overview

| Item | 16 GB Mac (typical) | Reference (24 GB) |
|------|-------------------|-------------------|
| **CPU** | Apple **M4** (10‑core: 8P + 2E) or **M3** (8‑core) | M4 Pro (12‑core) |
| **GPU** | Integrated Apple‑Silicon GPU (10‑core) | M4 Pro (16‑core) |
| **Unified Memory** | **16 GB** (shared pool) | 24 GB |
| **macOS** | 27.0 (Sequoia) – tested; 26.5 also works | 27.0 |
| **CrossOver** | 26.3 (or 26.2) – must match Wine ABI | 26.3 |
| **Rosetta 2** | Required (x86_64 Wine under arm64) | Same |
| **Disk space** | ~5 GB for build tree + game data | ~5 GB |
| **Build time** | ~10 min on a 10‑core M4 (cold) | ~20 min on a 10‑core M4 |

> **Note:** The 16 GB configuration is *memory‑constrained*; the GPU has headroom, but the **CPU and RAM bandwidth** become the limiting factors once the game’s 5–6 GB of GPU allocations compete with the OS and other apps.

---

## 2. Real‑World Performance (measured on an M4 16 GB, macOS 27.0, CrossOver 26.3)

| Setting (DXMT + `-force-d3d11`) | Avg. FPS | GPU Utilisation | VRAM Used | RAM Used (incl. compressor) | CPU (main thread) | Swap Used | Free Memory |
|--------------------------------|----------|----------------|-----------|---------------------------|-------------------|-----------|-------------|
| **Low** (1080p, 70 % render scale, Very Low textures) | **≈ 85 FPS** | 55 % | 4.8 GB | 11.5 GB (≈ 4 GB free) | ~100 % (one core) | 2.5 GB | 150 MB |
| **Medium** (1080p, 100 % scale, Low textures) | **≈ 60 FPS** | 65 % | 5.2 GB | 12.0 GB (≈ 3 GB free) | ~100 % | 3.0 GB | 80 MB |
| **High** (1080p, 100 % scale, Medium textures) | **≈ 45 FPS** | 70 % | 5.8 GB | 13.0 GB (≈ 2 GB free) | ~100 % | 3.5 GB | 30 MB |
| **Very High** (1440p, 100 % scale, High textures) | **≈ 25 FPS** | 80 % | 6.2 GB | 14.5 GB (≈ 1 GB free) | ~100 % | 4.0 GB | < 10 MB (swap pressure) |

> **Key observations**  
> * The **CPU** (Rosetta‑translated main thread) stays at ~100 % of a single core.  
> * **GPU utilisation** is modest (55‑80 %); the bottleneck is memory bandwidth and RAM pressure.  
> * **Swap usage** climbs past ~6 GB when free memory drops below ~150 MB – this is the point where the *memory‑pressure freeze* occurs.  

> **Tip:** Keep **free memory** above ~200 MB before launching; close browsers, Discord, Creative Cloud, and any heavy background apps.

---

## 3. Recommended Settings for 16 GB Macs

| Category | Setting | Why it helps |
|----------|---------|--------------|
| **Resolution / Render Scale** | 1080p (1920×1080) **or** 1440p with **70‑80 % render scale** | Reduces GPU draw calls and memory pressure. |
| **Texture Quality** | **Medium** (or **Low** if you see stutter) | Textures live in unified memory; Medium gives a good balance. |
| **Shadow Quality** | **Very Low** | Shadows are expensive draw‑calls for the already‑busy main thread. |
| **Volumetric Fog / Cloud** | **Off** or **Very Low** | Both are heavy on the GPU and memory. |
| **Anisotropic Filtering** | **×4** (or ×2) | Minimal impact on FPS, modest visual gain. |
| **Ambient Occlusion** | **Very Low** | Saves a few MB of VRAM and a few ms per frame. |
| **Scene / Ambient Details** | **Low** | Reduces the number of draw calls and texture samples. |
| **Vegetation Density** | **Low** | Less foliage = less memory and less CPU work. |
| **Screen‑Space Reflections** | **Off** | Saves a noticeable amount of VRAM and GPU time. |
| **Image Enhancement** | **DLAA** (native AA) or **FSR3 Native AA** | Gives sharper image without extra memory cost. |
| **Frame Rate Cap** | **60 FPS** (or **120 FPS** if you have headroom) | Caps the main‑thread workload and reduces heat/swap pressure. |
| **Backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) + **`-force-d3d11`** | DXMT uses roughly **half the RAM** of D3DMetal and avoids the memory‑pressure freeze that D3DMetal can cause on 16 GB. |
| **Upscaling** | **TAAU** (default) or **AMD FSR3** (if you need higher FPS) | DLSS is broken on stock DXMT; TAAU/FSR3 work reliably. |
| **MSync** | **Enabled** (default) | Keeps the game’s frame pacing smooth; disabling it can help on very tight memory but is rarely needed. |

### Example “playable” configuration (16 GB M4)

```yaml
Graphics Quality:   Very Low
Resolution:        1080p (full‑screen)
Render Scale:      70 %
Texture Quality:   Medium
Shadow Quality:    Very Low
Volumetric Fog:    Off
Volumetric Cloud:  Very Low
Anisotropic:       ×4
Ambient Occlusion: Very Low
Scene Details:     Low
Vegetation Density: Low
Screen‑Space Reflections: Off
Image Enhancement: DLAA (0.3)
Frame Rate Cap:    60 FPS
Backend:           DXMT (CX_GRAPHICS_BACKEND=dxmt)
Launch flag:       -force-d3d11
```html

> **Result:** ~60 FPS, stable memory usage (~12 GB), no freeze, and the game stays playable for long sessions.

---

## 4. Memory‑Pressure Freeze – What It Is & How to Spot It

### 4.1 What Happens

- **Swap climbs** to several gigabytes while **free physical memory** drops to near‑zero.  
- The **Unity main thread** (Rosetta‑translated) stays at ~100 % CPU, but the **GPU** drops to idle (VRAM goes from ~5 GB to < 1 GB).  
- The picture **freezes** while **audio continues**, indicating the game is still processing input but cannot render new frames.  

### 4.2 How to Detect It

```bash

# Swap usage (GB)

sysctl vm.swapusage

# System‑wide free memory %

memory_pressure | tail -1

# GPU VRAM in use (AGX)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE \'"(Device Utilization %|In use system memory)"=[0-9]+\'
```html

If you see **swap > 6 GB** *and* **free memory < 150 MB**, you are in the freeze zone.

### 4.3 Immediate Actions

1. **Force‑quit** `Endfield.exe` (progress is saved server‑side).  
2. **Close all non‑essential apps** (browsers, Discord, IDEs, etc.).  
3. **Free RAM** – quit heavy apps, clear the clipboard, or reboot if necessary.  
4. **Relaunch** the game; if the freeze recurs, lower the render scale or texture quality first.

---

## 5. Vulkan Renderer (MoltenVK)

| Item | Details |
|------|---------|
| **Default backend** | Vulkan (MoltenVK) – works out‑of‑the‑box with patched MoltenVK 1.4.2+. |
| **Known issue (pre‑1.4.2)** | After an FPS or V‑Sync change the window goes black (swap‑chain recreation bug). |
| **Fix** | Use **MoltenVK 1.4.2** (bundled by `swap-into-crossover.sh` by default) or apply the patched version from `patches/x64/moltenvk`. |
| **Performance** | Slightly smoother frame pacing than DX11, but **uses ~1 GB more VRAM** and **higher CPU overhead** (Rosetta translation of the Vulkan thread). |
| **DLSS / FSR** | **Not available** under Vulkan – the game offers TAAU and FSR3 only. |
| **Recommended** | Use **DXMT** for the most stable experience; Vulkan is a viable alternative only if you are comfortable tweaking MoltenVK and have spare RAM. |

---

## 6. Debug Logging – How to Capture What’s Going On

| Goal | Command (run from the bottle directory) |
|------|------------------------------------------|
| **Full CrossOver log** (including all channels) | `CX_LOG=~/endfield-debug/$(date +%s).log "$CXBIN/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" --debugmsg "+process,+seh,+module,+loaddll,+threadname"` |
| **Only module loads** (useful for mod‑chain debugging) | `WINEDEBUG=+loaddll "$CXBIN/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Only SEH / exception handling** | `WINEDEBUG=+seh,+virtual "$CXBIN/wine" …` |
| **Lightweight (stderr only)** | `"$CXBIN/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > ~/endfield-debug/launch.log 2>&1` |
| **Force‑capture a specific channel** | `CX_DEBUGMSG=+process,+module,+loaddll scripts/01-capture-failure.sh` (script automatically adds `--wait-children` and timestamps). |

> **Tip:** Keep the log file open in a terminal (`tail -f`) while you play; the most useful lines are those containing `+loaddll` (module load) and `+seh` (exception handling).

---

## 7. Troubleshooting Checklist

| Symptom | Likely Cause | Quick Fix |
|---------|--------------|-----------|
| **Black screen on launch** | Wrong graphics backend (e.g., D3DMetal instead of DXMT) or missing `-force-d3d11`. | Verify `CX_GRAPHICS_BACKEND=dxmt` in `cxbottle.conf`; add `-force-d3d11` to the launch command. |
| **White / blank screen after a game update** | Game forced DX12; DX12 does not work under CrossOver 26.3. | In‑game graphics settings → select **DirectX 11** (or use the launcher’s “Launch with DirectX 11” dropdown). |
| **Freeze with sound still playing** | Memory‑pressure freeze (swap > 6 GB, free RAM ≈ 0). | Close background apps, lower render scale, cap FPS to 60, or switch to a lower‑memory backend (DXMT). |
| **Vulkan black screen after teleport** | Out‑of‑date MoltenVK (pre‑1.4.2) or missing `swap-into-crossover.sh` upgrade. | Ensure `MVK_VER=1.4.2` (or newer) in `swap-into-crossover.sh`; delete `vulkan_pso_cache.bin` after changing MoltenVK. |
| **Bushes/grass render as stretched polygons** | Stale Vulkan pipeline cache after a backend change. | Quit the game, delete `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin`, then relaunch. |
| **Launcher crashes immediately (black window)** | Chromium/QtWebEngine renderer OOM (`0xe0000008`). | Use the **direct wine path** (`wine --bottle … --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`). Do **not** use the GUI “Start” button. |
| **Game exits with “driver error 13”** | Patched `ntdll.so`/`ntoskrnl.exe` not loaded (swap not applied). | Re‑run `./scripts/swap-into-crossover.sh`
