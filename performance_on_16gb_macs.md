# Performance on 16 GB Macs

**Arknights: Endfield** runs on a 16 GB Apple Silicon Mac, but memory — not the GPU — is the limiting factor. This page explains what to expect, how to tune settings for a playable experience, and how to recognise and recover from the memory‑pressure freeze.

> **TL;DR**
> - **It runs.** On a base M1/M2/M3/M4 with 16 GB, use **Low / Very Low** settings and expect **30–45 FPS**.
> - **Quit all other apps** before launching — browsers, chat, and creative suites eat the same unified memory pool.
> - **The frame rate is CPU‑bound** (Unity main thread under Rosetta 2). The GPU usually sits at 55–65 % busy.
> - **If the game freezes with sound still playing**, you have hit the memory‑pressure freeze. Force‑quit, free memory, and relaunch.
> - **MacBook Air is OFF‑LIMITS** — no active cooling leads to severe thermal throttling.

---

## What was measured

Tested on a **MacBook Pro 14″, Apple M4 (10‑core), 16 GB unified memory, macOS 27.0, CrossOver 26.2.0**, with Endfield 1.5.3 in DirectX 11 mode, display at “More Space” (1800×1169). Two sessions were compared:

| Metric | Session 1 – D3DMetal 3.0, other apps open | Session 2 – GPTK 4.0b2, browsers/chat closed |
|--------|--------------------------------------------|---------------------------------------------|
| `Endfield.exe` memory (`top` MEM) | 8.9 GB | 7.7 → 11 GB |
| GPU memory in use (AGX “In use system memory”) | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (AGX “Device Utilization %”) | 56 % | 54–66 % |
| Swap used | 6.8 GB of 8 GB (compressor holding 8.9 GB in 4.8 GB) | 2.4 GB at launch → 4.9 GB |
| Free memory (`memory_pressure`) | ~23 % reported, ~80 MB truly free | 70 % at launch → 20–30 % in play |
| Busiest game threads (`ps -M`) | one at ~100 % | ~100 %, 27–36 %, 20–26 % |
| `kernel_task` (memory compressor) | 47 % CPU | not measured |
| Outcome | stutter; **froze** after teleporting into a large area | “seriously very playable”, no freeze |

Other large memory users in Session 1: Chrome ~2.1 GB, `PlatformProcess.exe` ~1.4 GB, WindowServer ~1.2 GB, Gryphline launcher ~1 GB, Discord and Creative Cloud ~0.4 GB each.

> **Note:** Several things changed between the sessions — the D3DMetal version, how much else was running, and later the in‑game settings — so the improvement cannot be pinned on GPTK 4 alone. More free memory at launch was certainly a large part of it.

---

## The memory‑pressure freeze

During Session 1, teleporting into a large area froze the picture while **the sound kept playing**. The machine looked like this during the freeze:

- One game thread (Unity main/render thread) at **~99–100 % CPU** for 5+ minutes, ~20 % in the kernel, with very high context‑switch and Mach‑call counts — spinning on something that never arrived.
- **GPU memory collapsed from 5.4 GB to 0.4 GB**, GPU mostly idle, no GPU hang/restart in the system log.
- No `Player.log` output after the new area’s assets finished loading.
- Disk paging had calmed down to a few MB/s — the stall persisted after the swapping did.

It never recovered. **Force‑quit `Endfield.exe`** (progress is saved server‑side), free memory, and relaunch.

**Early warning while playing:** swap climbing past ~6 GB with free memory near zero.

---

## Settings that work on 16 GB

A starting point that was very playable in Session 2 (GPTK 4.0b2, other apps closed):

| Category | Setting | Value |
|----------|---------|-------|
| General | Graphics Quality | *Very Low*, then customised |
| Display | Resolution | 1800×1169 fullscreen |
| Display | FPS | 120, V‑Sync off |
| Effects | Global and Teammate Skill Effects | *Low* |
| Shadows | Shadow Quality | *Very Low* |
| Textures | **Texture Quality** | **Medium** |
| Atmosphere | Volumetric Fog | off |
| Atmosphere | Volumetric Cloud | *Very Low* |
| Quality | Anisotropic | ×4 |
| Quality | Ambient Occlusion | *Very Low* |
| World | Scene / Ambient Details and Vegetation Density | *Low* |
| Reflections | Screen Space Reflections | off |
| Upscaling | Image Enhancement | **NVIDIA DLSS → DLAA**, Sharpening 0 |
| Latency | NVIDIA Reflex | on |
| Shadows | Contact Shadows | on |

### What each lever costs on a Mac

- **Texture Quality** is the main *memory* lever — textures live in unified memory. Low or Medium on 16 GB; drop it first if large areas hitch or freeze.
- **Shadows, Scene Details, Vegetation Density** add draw calls, i.e. work for the main thread that is already the bottleneck.
- **Resolution / anti‑aliasing** is GPU work, and the GPU has headroom. **DLSS works**: D3DMetal presents the GPU as an NVIDIA adapter and CrossOver serves DLSS with MetalFX (the log shows `redirect_nvngx_to_d3dmetal`). **DLAA** (native‑resolution AA) looked sharpest; switch to Quality if you need frames.
- **Chromatic Aberration** is a deliberate colour‑fringe blur — turning it off sharpens the image for free; a little **Sharpening** (0.3–0.5) helps with DLSS.
- **Frame cap:** 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn’t.
- The in‑game **“Device Load: Hardware overloaded”** warning can be ignored: the game is judging the spoofed NVIDIA adapter and a Rosetta‑bound main thread.

### Display resolution note

With **High Resolution Mode off** (white screen otherwise — [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2)), CrossOver renders at the “looks like” resolution. On a 14″ MacBook Pro:

- **Default** size (1512×982) maps 2:1 onto the Retina panel.
- **More Space** (1800×1169) is stretched 1.68× and looks soft.

Default is ~30 % fewer pixels and may feel sharper.

---

## Vulkan renderer (experimental)

On the same 16 GB M4 (CrossOver 26.2, stock MoltenVK 1.4.2), the Vulkan renderer felt smoother than DX11, with better frame pacing. The main thread is still at ~100 % under Rosetta, but the GPU is busier and uses about half the GPU memory.

| | Vulkan, CrossOver’s MoltenVK 1.2.10 | Vulkan, stock MoltenVK 1.4.2 | DX11, GPTK 4.0b2 (Session 2) |
|---|---|---|---|
| `Endfield.exe` memory | 7.9 → 8.4 GB | 8.7–9.0 GB | 7.7 → 11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3 → 6.2 GB |
| GPU busy | 26–94 % | 39–98 % | 54–66 % |
| Swap used | 5.6–5.8 GB, flat | 5.6 GB, flat | 2.4 → 4.9 GB |
| Outcome | smooth until an FPS change turned it black | smooth; FPS, V‑Sync and frame‑generation changes were fine | “seriously very playable” |

**Settings that played best under Vulkan (stock 1.4.2):**

Graphics Quality *Custom* · Fullscreen 1800×1169 · **FPS 60, V‑Sync off** · Global and Teammate Skill Effects *Low* · Shadow Quality *Very Low* · **Texture Quality *High*** · Volumetric Fog off, Volumetric Cloud *Very Low* · Anisotropic ×1 · Ambient Occlusion *Very Low* · Scene / Ambient Details and Vegetation Density *Low* · Chromatic Aberration off · Screen Space Reflections off · Image Enhancement **AMD FSR3 → Native AA**, Sharpening 0 · Frame Generation off · Contact Shadows on.

There is no DLSS under Vulkan, and FSR Frame Generation made it slower.

> **To use Vulkan:** launch with `GFXARGS=-force-vulkan ./scripts/launch-endfield.sh`.  
> CrossOver’s bundled MoltenVK (1.2.10) has a swapchain‑recreation bug that turns the window black after an FPS change. `swap-into-crossover.sh` downloads 1.4.1 by default; upgrade to 1.4.2 or later (see [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer)).

---

## Checking your own machine

Run these commands before and during a session to monitor memory pressure:

```bash

# swap used

sysctl vm.swapusage

# system-wide free percentage

memory_pressure | tail -1

# biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilisation and GPU memory (AGX)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Troubleshooting

### Game freezes with sound still playing

This is the memory‑pressure freeze described above. **Force‑quit `Endfield.exe`**, close browsers and other heavy apps, and relaunch. Lower **Texture Quality** first — it is the biggest memory lever.

### Swap climbs past 6 GB, free memory near zero

Quit background applications before launching. The game’s 5–6 GB of GPU allocations come out of the same 16 GB pool; every GB used by Chrome, Discord, or an AI assistant is a GB the game cannot have.

### Black screen after changing FPS or V‑Sync (Vulkan mode)

CrossOver’s bundled MoltenVK does not survive the game recreating its swapchain. Upgrade to MoltenVK 1.4.2+ or play in DirectX 11.

### “Device Load: Hardware overloaded” warning

Ignorable — the game is judging the spoofed NVIDIA adapter and a Rosetta‑bound main thread.

### White / blank screen after a game update

The update likely reset the renderer to Vulkan or DirectX 12. Re‑select **DirectX 11** in the launcher (dropdown next to Start → “Launch with DirectX 11”).

---

## Related documentation

- **[installation.md](installation.md)** — full setup, building the patched Wine, creating the bottle, and launching.
- **[graphics-performance.md](graphics-performance.md)** — backend selection (D3DMetal / DXMT / DXVK), the optional GPTK4 upgrade, and the experimental Vulkan renderer.
- **[troubleshooting.md](troubleshooting.md)** — common failures and fixes.
- **[performance.md](performance.md)** — hardware specs and real‑world performance on higher‑end Macs (M4 Pro, M3 Pro, 24 GB+).
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — the full engineering write‑up this page is based on.
