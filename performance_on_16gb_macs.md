# Performance on 16 GB Macs

> **Target audience:** Apple Silicon Mac users with 16 GB of unified memory or less.
> **Related docs:** [Hardware Specs & Performance](performance.md) · [Graphics & Performance](graphics-performance.md) · [Troubleshooting](troubleshooting.md)

---

## Overview

Arknights: Endfield can run on a 16 GB Mac, but **memory — not the GPU — is the limiting factor**. Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB pool as the operating system, browsers, and everything else. A PC with 16 GB of system RAM *plus* an 8 GB graphics card has effectively half again as much.

This page covers:
- [What to expect on a 16 GB Mac](#what-to-expect)
- [Settings that work well](#recommended-settings)
- [The memory-pressure freeze](#the-memory-pressure-freeze)
- [Vulkan vs DirectX 11 on 16 GB](#vulkan-vs-directx-11)
- [Monitoring your own machine](#monitoring-your-machine)
- [Troubleshooting memory issues](#troubleshooting)

---

## What to Expect

| Mac Configuration | Expected Performance |
|---|---|
| **M4 (10-core), 16 GB** — the measured baseline below | Playable at Low/Medium settings, ~45–60 FPS |
| **M3 (8-core), 16 GB** | Similar to M4; GPU becomes a co-bottleneck above ~1440p |
| **M1/M2, 16 GB** | Low settings, ~45–60 FPS; cap frame rate at 60 |
| **MacBook Air (any chip)** | ❌ **OFF LIMITS** — no active cooling; thermal throttling makes it unplayable |

> **Actively cooled Mac required.** MacBook Airs have no fans. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling into heavy stuttering and freezes very quickly. Use a MacBook Pro, Mac Studio, or Mac mini.

### The Bottleneck

Gameplay performance on a 16 GB Mac is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; the game's VMProtect/TenProtect obfuscation dramatically increases the number of unique instruction blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

---

## Recommended Settings

The configuration below was tested and found playable on an M4 / 16 GB / macOS 27.0 setup. Use it as a starting point and adjust from there.

### Graphics Quality

| Setting | Value | Notes |
|---|---|---|
| **Graphics Quality** | *Very Low* (presets) | Start here; customize after |
| **Resolution** | 1800×1169 ("More Space") or 1512×982 (Default) | Default size uses ~30% fewer pixels and looks sharper |
| **FPS Cap** | 60 or 120 | 60 gives steadier pacing if it doesn't hold |
| **V-Sync** | Off | |

> **High Resolution Mode** (in CrossOver bottle settings) — **leave it OFF**. It renders a white screen and would quadruple the pixel count.

### Quality Toggles

| Setting | Value | Why |
|---|---|---|
| **Texture Quality** | *Medium* | Main *memory* lever — textures live in unified memory. Drop to Low if large areas hitch or freeze. |
| **Shadow Quality** | *Very Low* | Adds draw calls → main-thread work |
| **Volumetric Fog** | Off | Expensive GPU effect |
| **Volumetric Cloud** | *Very Low* | Expensive GPU effect |
| **Ambient Occlusion** | *Very Low* | |
| **Scene / Ambient Details** | *Low* | |
| **Vegetation Density** | *Low* | |
| **Screen Space Reflections** | Off | |
| **Global & Teammate Skill Effects** | *Low* | |
| **Anisotropic** | ×4 or ×1 | |
| **Chromatic Aberration** | Off | Deliberate colour-fringe blur — turning it off sharpens the image for free |
| **Contact Shadows** | On | |

### Upscaling & Reflex

| Setting | Value | Notes |
|---|---|---|
| **Image Enhancement** | **DLSS → DLAA** (sharpest) or **DLSS → Quality** | D3DMetal presents the GPU as an NVIDIA adapter; DLSS works through MetalFX |
| **Sharpening** | 0.3–0.5 | Helps with DLSS softness |
| **NVIDIA Reflex** | On | Reduces input latency |

> **On CrossOver 26.3's bundled DXMT 0.80:** DLSS turns the scene black (`NGX: missing evaluation parameter Color`). Use **TAAU** or **AMD FSR3** instead. See [DLSS compatibility](graphics-performance.md#dlss-under-dxmt-stock-and-patched-builds).

---

## The Memory-Pressure Freeze

This is the most serious failure mode on a 16 GB Mac. Know it and know what to do.

### Symptoms

- The picture **freezes completely** while **the sound keeps playing**
- Swap climbs to several GB with free memory near zero
- The game does not recover on its own

### What Happens

The Unity main/render thread sits at ~99–100% CPU, spinning on something that never arrives. GPU memory in use collapses (e.g. from 5.4 GB to 0.4 GB), the GPU goes mostly idle, and no GPU hang/restart occurs in the system log. Disk paging calms down but the stall persists.

### What To Do

1. **Force-quit** `Endfield.exe` (progress is saved server-side)
2. **Quit background apps** — browsers, chat clients, Creative Cloud, AI assistants
3. **Relaunch** the game

### Early Warning Signs

Watch for these while playing:
- Swap climbing past ~6 GB with free memory near zero
- `memory_pressure` reporting system-wide free percentage dropping below ~20%
- The in-game **"Device Load: Hardware overloaded"** warning (this one can be ignored — the game judges the spoofed NVIDIA adapter and a Rosetta-bound main thread)

---

## Vulkan vs DirectX 11 on 16 GB

Both renderers work on a 16 GB Mac, with different trade-offs. The measured comparison below is from an M4 / 16 GB / CrossOver 26.2 setup.

| Metric | Vulkan (stock MoltenVK 1.4.2) | DX11 (GPTK 4.0b2) |
|---|---|---|
| `Endfield.exe` memory | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 39–98% | 54–66% |
| Swap used | 5.6 GB, flat | 2.4 → 4.9 GB |
| Shader compilation | ~10 min first launch, ~3–4 min subsequent | Occasional stutters |
| DLSS | Not available | Available via MetalFX |
| Frame pacing | Smoother than DX11 | Good |

### Vulkan Settings That Played Best

Graphics Quality *Custom*; Fullscreen 1800×1169; **FPS 60, V-Sync off**; Global and Teammate Skill Effects *Low*; Shadow Quality *Very Low*; **Texture Quality *High***; Volumetric Fog off, Volumetric Cloud *Very Low*; Anisotropic ×1; Ambient Occlusion *Very Low*; Scene / Ambient Details and Vegetation Density *Low*; Chromatic Aberration off; Screen Space Reflections off; Image Enhancement **AMD FSR3 → Native AA**, Sharpening 0; Frame Generation off; Contact Shadows on.

> **FSR Frame Generation made it slower** on Vulkan. Don't enable it.

### ⚠️ Vulkan Caveats

- **Snowy Forest** can hang the GPU on stock MoltenVK, causing macOS to kill WindowServer and log you out. The [patched MoltenVK](graphics-performance.md#the-vulkan-renderer) bundled by the FineWine Patcher fixes this. With an older/stock MoltenVK, play that area in DirectX 11.
- After updating the patched MoltenVK, **delete the game's Vulkan pipeline cache** or bushes/grass may render as odd, stretched polygons:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

---

## Monitoring Your Own Machine

Use these commands to check whether your specific Mac is under pressure.

```bash

# Swap used (several GB = trouble)

sysctl vm.swapusage

# System-wide free percentage

memory_pressure | tail -1

# Biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU busy / VRAM in use

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# 5 seconds of call stacks — look for MTLCompiler / AGXMetal

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

### Metal Performance HUD

Enable Apple's real-time FPS, frame timing, and Metal memory overlay on screen:

- **Patcher app:** Tools → Metal HUD…
- **Script:** `METAL_HUD=1 ./scripts/create-bottle.sh` (or `UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh`)

Restart the bottle after toggling it on.

---

## Troubleshooting

### "The game freezes with sound still playing"

This is the [memory-pressure freeze](#the-memory-pressure-freeze) described above. Force-quit, close background apps, and relaunch. Lower **Texture Quality** first — it's the main memory lever.

### Swap climbing steadily during play

1. Close browsers, Discord, and other heavy background apps
2. Lower the in-game **Texture Quality**
3. Cap the frame rate at 60
4. Prefer the **DXMT** backend (`CX_GRAPHICS_BACKEND=dxmt`) — it uses roughly half the RAM of D3DMetal
5. On stock DXMT, use **TAAU** or **AMD FSR3** instead of DLSS

### "Device Load: Hardware overloaded" warning

This can be **ignored**. The game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread. It does not mean your machine is actually overloaded.

### Frequent shader compilation stutters

These are normal on first encounters with new effects or areas. They diminish over time as the shader cache warms up. On a memory-constrained machine, however, compressed/paged-out shader caches can make them come back. Ensure you have enough free RAM before a long session.

### Game exits with code 1067 / `ERROR_PROCESS_ABORTED`

This is the ACE-CORE kernel driver deliberately bug-checking its host process (`KeBugCheckEx 0x65636154` = "Tace"). It is **harmless for gameplay** — the user-mode ACE path runs in its own process and the game plays normally. See [the ACE-CORE regression docs](project-information/14-ace-core-regression.md) for details.

### Black window on direct launch

Direct launches (including `scripts/launch-endfield.sh`) are not a supported way to use FineWine, and on recent game builds they can stop at a black window. Start the game from the [Gryphline launcher](installation.md#5-run-the-game) instead.

---

## See Also

- [Hardware Specs & Performance](performance.md) — per-chip FPS targets, thermal behaviour, swap pressure
- [Graphics & Performance](graphics-performance.md) — backend selection, GPTK4, MoltenVK
- [Installation & Setup](installation.md) — building, deploying, bottle creation
- [Troubleshooting](troubleshooting.md) — common failures and fixes
- [14 — Performance on 16 GB Macs](project-information/14-performance-on-16gb-macs.md) — the full measured research log
