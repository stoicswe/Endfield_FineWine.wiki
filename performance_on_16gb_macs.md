# Performance on 16 GB Macs — User Guide

> **📄 Page:** `performance_on_16gb_macs`  
> **📁 Section:** User Guide  
> **🎮 Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **🔗 Related:** [installation.md](installation.md), [graphics-performance.md](graphics-performance.md), [troubleshooting.md](troubleshooting.md), [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

## 📖 Overview

This guide provides practical, user-focused guidance for running **Arknights: Endfield** on Apple Silicon Macs with **16 GB of unified memory**. While the game is playable on 16 GB machines, memory is the primary bottleneck—not the GPU. This guide helps you optimize settings, recognize memory-pressure freezes, and get the best possible performance from your hardware.

> **⚠️ Key Takeaway:** On 16 GB Macs, **memory management** matters more than graphical fidelity. Quit background apps, use appropriate settings, and monitor swap usage for the smoothest experience.

---

## 🖥️ Hardware Reality Check

| Metric | What It Means for You |
|--------|----------------------|
| **Unified memory** | The game's 5–6 GB GPU allocations share the same 16 GB pool as macOS, your browser, Discord, etc. A PC with 16 GB RAM + 8 GB VRAM has ~50% more effective memory. |
| **Rosetta 2 overhead** | x86_64 Wine under Rosetta 2 consumes additional memory for translation tables. |
| **GPU utilization** | Expect 55–65% GPU busy on M4, even at "Low" settings. The CPU single-threaded render thread is the real bottleneck. |
| **Thermal behaviour** | Chip temperatures of ~90 °C are normal under sustained play on actively cooled machines (MacBook Pro, Mac Studio, Mac mini). MacBook Air is **not recommended**—no active cooling means severe thermal throttling. |

> **💡 Golden Rule:** Quit all unnecessary background applications before launching. Browsers, Discord, Creative Cloud, and AI assistants each consume 0.4–2 GB that the compressor must juggle.

---

## ⚙️ Recommended Settings for 16 GB Macs

### Starting Configuration (Very Playable)

| Setting | Recommended Value |
|---------|-------------------|
| **Graphics Quality** | **Very Low** → customize from there |
| **Resolution** | 1800×1169 fullscreen (or "More Space") |
| **FPS** | 120 ( uncapped) or 60 (capped for steadier pacing) |
| **V-Sync** | **Off** |
| **Global Effects** | Low |
| **Teammate Skill Effects** | Low |
| **Shadow Quality** | Very Low |
| **Texture Quality** | **Medium** (main memory lever) |
| **Volumetric Fog** | Off |
| **Volumetric Cloud** | Very Low |
| **Anisotropic Filtering** | ×4 |
| **Ambient Occlusion** | Very Low |
| **Scene/Ambient Details** | Low |
| **Vegetation Density** | Low |
| **Screen Space Reflections** | Off |
| **Image Enhancement** | DLAA (or FSR3 Native AA) |
| **Sharpening** | 0–0.3 |
| **Contact Shadows** | On |
| **Frame Cap** | 120 (if stable) or 60 (for consistency) |

### Memory-Specific Tips

| Lever | Cost | Recommendation |
|-------|------|----------------|
| **Texture Quality** | Memory | **Medium on 16 GB**; drop to Low if large areas hitch or freeze |
| **Shadows / Scene Details / Vegetation** | CPU draw calls | Lower these if the main thread is pegged at 100% |
| **Resolution / AA** | GPU | GPU has headroom—use DLSS/FSR for image quality, not resolution increases |
| **Volumetric Fog/Cloud** | GPU + memory | **Most expensive GPU effects**—set low/off if you experience hitches |
| **Render Scale** | GPU | 100% = native resolution. Lower to 70–80% if VRAM pressure builds |

> **🎯 Priority order:** Lower Texture Quality first → Lower Shadows/Details → Adjust Resolution/AA last.

---

## 🚨 Recognizing the Memory-Pressure Freeze

### What It Looks Like

During gameplay, you may encounter a freeze where:

- **Picture freezes** but **sound continues playing**
- One game thread (Unity main/render) hits **~99–100% CPU** for 5+ minutes
- **GPU memory collapses** from ~5.4 GB to ~0.4 GB; GPU becomes mostly idle
- No `Player.log` output after area teleport
- Disk paging calms to a few MB/s—but the stall **persists** after swapping stops

### Early Warning Signs

While playing, watch for:

```bash

# Check swap usage

sysctl vm.swapusage

# Check system-wide free memory percentage

memory_pressure | tail -1

# Check GPU status

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check per-game CPU

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"
```javascript

**🛑 If swap climbs past ~6 GB with free memory near zero:** Force-quit `Endfield.exe` (progress saves server-side), free memory, and relaunch.

### How to Recover

1. Force-quit `Endfield.exe` (Command+Option+Esc, or `kill` from Terminal)
2. Wait a few seconds for memory compressor to release pages
3. Relaunch the game from the Gryphline launcher
4. **Do not** immediately teleport to the same large area—let the game settle first

---

## 🛠️ Step-by-Step Performance Optimization

### Step 1: Baseline Assessment

Before making changes, capture your machine's baseline:

```bash

# Swap usage (GB)

sysctl vm.swapusage

# System free memory %

memory_pressure | tail -1

# Biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU status

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game per-thread CPU

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"
```bash

### Step 2: Quit Background Apps

Close everything you're not using:

- Chrome/Firefox tabs (especially with many open)
- Discord
- Creative Cloud
- AI/ML tools (LM Studio, Ollama, etc.)
- Apple Music, Podcasts
- System Monitor widgets

> **📉 Impact:** Each gigabyte quit frees up ~1 GB for the game's memory pool.

### Step 3: Launch with Optimal Settings

Use the Gryphline launcher with these settings:

1. Open the launcher from the patched CrossOver bottle
2. Click the **dropdown next to Start**
3. Select **"Launch with DirectX 11"** (passes `-force-d3d11`)
4. If the launcher doesn't stay open, use the direct `wine` path:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Step 4: In-Game Settings Tuning

After the game launches:

1. Open the in-game settings menu
2. Apply the **Very Low** quality preset
3. Adjust **Texture Quality** to **Medium** (or Low if hitching occurs)
4. Set **Resolution** to 1800×1169 or use the "More Space" fullscreen option
5. Enable **DLAA** under Image Enhancement (sharpest AA at native res)
6. Set **Sharpening** to 0.3–0.5 if using DLSS/FSR
7. Disable **Volumetric Fog** and set **Volumetric Cloud** to Very Low
8. Set **Shadow Quality** to Very Low
9. Set **Scene/Ambient Details** and **Vegetation Density** to Low
10. Disable **Screen Space Reflections**

### Step 5: Monitor During Play

Keep these commands handy during gameplay:

```bash

# If you feel stuttering, check:

sysctl vm.swapusage

# If game feels sluggish:

memory_pressure | tail -1

# If you see the freeze warning:

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-game CPU (look for ~100% on one core)

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"
```bash

### Step 6: Freeze Recovery (if it happens)

If the picture freezes while sound keeps playing:

1. **Force-quit** `Endfield.exe` immediately
2. Wait 5–10 seconds
3. **Relaunch** from the Gryphline launcher
4. **Do not** immediately re-teleport to the same area
5. If freezes persist, lower Texture Quality and reduce other memory-heavy settings

---

## 🔍 Diagnosing Your Specific Machine

Run these diagnostics to understand your machine's behavior:

```bash

# 1. Swap usage

sysctl vm.swapusage

# 2. System-wide free memory percentage

memory_pressure | tail -1

# 3. Biggest memory consumers

top -l 1 -o mem -n 10 -stats command,mem

# 4. GPU utilization and VRAM in use

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# 5. Per-game CPU threads

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"

# 6. Real-time Metal performance (if available)

# Enable Metal Performance HUD via:

# - Tools → Metal HUD… in the patcher app, OR

# - METAL_HUD=1 when running scripts/create-bottle.sh

```html

### Interpreting Results

| Observation | Likely Cause | Action |
|-------------|--------------|--------|
| **Swap > 6 GB, free memory < 10%** | Memory pressure | Quit background apps immediately |
| **GPU ~60% busy, CPU one core ~100%** | CPU-bound (Rosetta + Unity main thread) | Cap FPS at 60, lower shadows/details |
| **GPU memory drops to <1 GB during teleport** | Memory-pressure freeze | Force-quit, relaunch, avoid that area initially |
| **GPU ~95% busy at "Max" settings** | GPU-bound, but OK on 16 GB | Keep settings, cap FPS if needed |
| **Free memory ~200 MB, swap ~2 GB** | Marginal—monitor closely | Be ready to quit if stuttering starts |

---

## 📦 Related Documentation & Resources

| Document | What It Covers |
|----------|----------------|
| **[installation.md](installation.md)** | Full build/deploy instructions, requirements, bottle creation |
| **[graphics-performance.md](graphics-performance.md)** | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade, DLSS/FSR details
