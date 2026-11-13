# Running the Game

> **Getting Started Guide: How to launch, configure, and play Arknights: Endfield on Apple Silicon Mac.**

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Launching the Game](#launching-the-game)
3. [Graphics Backend Selection](#graphics-backend-selection)
4. [In-Game Settings & Performance](#in-game-settings--performance)
5. [Launch Options & Environment Variables](#launch-options--environment-variables)
6. [Performance Expectations by Hardware](#performance-expectations-by-hardware)
7. [Troubleshooting Launch Issues](#troubleshooting-launch-issues)
8. [Related Documentation](#related-documentation)

---

## Prerequisites

Before running the game, ensure you have completed the [installation setup](installation.md):

- ✅ **Patched CrossOver** deployed (`/Applications/CrossOver_Endfield_Patch.app`)
- ✅ **Bottle created** — `Arknights Endfield` (Windows 11 64-bit)
- ✅ **Game installed** via the Gryphline launcher
- ✅ **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)
- ✅ **macOS** 15 (Sequoia) or newer

---

## Launching the Game

### Method 1: Via the Gryphline Launcher (Recommended)

The **Gryphline launcher** is the supported method for running the game. It handles updates, working directory setup, and session management.

1. Open **`/Applications/CrossOver_Endfield_Patch.app`**
2. Navigate to the **Arknights Endfield** bottle
3. Click **Start** (or select the launcher from the bottle's program list)
4. Log in to your Gryphline account
5. In the launcher, select **Launch with DirectX 11** from the dropdown next to the Start button
6. Click **Start** to launch the game

> **Why DirectX 11?** The game defaults to DirectX 12 or Vulkan. DirectX 12 does not work under CrossOver 26.3 (`vkd3d` cannot compile the game's DXIL shaders → white screen). DirectX 11 uses the mature D3DMetal/DXMT translation path and is the most-tested configuration.

### Method 2: Direct Launch (Unsupported)

> ⚠️ **Not supported:** starting `Endfield.exe` directly is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only.

```bash

# Using the launch script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Method 3: Via Steam with NotProton

If you prefer to run the game through Steam, see the [NotProton Integration guide](notproton.md) for setup instructions. This exposes the FineWine-patched CrossOver as a dedicated Steam Play compatibility tool.

---

## Graphics Backend Selection

CrossOver 26.3 supports multiple graphics backends. Your choice affects performance, memory usage, and mod compatibility.

### Backend Comparison

| Backend | Flag | Rendering | Performance | Memory | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ **Best** | ~8–12 GB | **Recommended.** Fast, direct D3D11→Metal |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | 🔶 Slower | ~16 GB | Works but lower FPS than DXMT |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ | — | Black/grey screen — 3D requires the flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | — | Shader compilation stutter; mod injection fails |
| **Vulkan** | `-force-vulkan` | ✅ Full 3D | 🔶 OK | ~8–9 GB | Via MoltenVK; no DLSS; see below |
| **DirectX 12** | N/A | ❌ Broken | ❌ | — | `Cannot load DXIL conversion library` → white screen |

### Setting the Backend

Configure the backend in the bottle's **Advanced Settings → Graphics**:

1. Open **CrossOver_Endfield_Patch.app**
2. Select the **Arknights Endfield** bottle
3. Go to **Advanced Settings → Graphics**
4. Choose your backend from the dropdown:
  - **D3DMetal** — DirectX 11/12 → Metal, with DLSS via MetalFX
  - **DXMT** — DirectX 11 → Metal (recommended)
  - **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback)
5. Enable **MSync** (already configured by `create-bottle.sh`)
6. For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal, or **DLSS (DXMT)** with a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds)

Alternatively, set these in `cxbottle.conf`:

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"WINEMSYNC" = "1"
"DXMT_ENABLE_NVEXT" = "1"
```bash

### The Vulkan Renderer

The game's **Vulkan** renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The patched app bundles a patched MoltenVK 1.4.2, so Vulkan works out of the box.

To launch with Vulkan:

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

> **Note:** On a 16 GB M4, Vulkan used about half the GPU memory of DX11 and felt smoother in frame pacing. However, there is no DLSS under Vulkan — the game offers TAAU and AMD FSR3 instead.

### DLSS Under DXMT

DXMT's `nvngx.dll` implements DLSS upscaling through **MetalFX Temporal**. However:

- **Stock CrossOver 26.3 / DXMT 0.80:** Use **TAAU** or **AMD FSR3**. DLSS produces a black screen due to an NGX resource-parameter bug.
- **DXMT with the [NGX fix](https://github.com/3Shain/dxmt/pull/235):** DLSS upscaling works through MetalFX. Enable `DXMT_ENABLE_NVEXT=1` and select DLSS in the game's graphics settings.

FineWine 1.2.3 alone does **not** ship the DXMT fix.

---

## In-Game Settings & Performance

### Recommended Settings (M4 Pro / 24 GB+)

| Setting | Value |
|---|---|
| **Renderer** | DirectX 11 (via launcher dropdown) |
| **Graphics Quality** | Custom → Max Settings |
| **Resolution** | Native (2560×1600 on 14" MBP) |
| **FPS Cap** | 120 (or 60 for steadier pacing) |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT); DLSS with fixed DXMT |
| **Volumetric Fog/Cloud** | High (GPU has headroom) |
| **Texture Quality** | High |

### Settings for 16 GB Macs

A tested starting point that was "seriously very playable":

| Setting | Value |
|---|---|
| **Graphics Quality** | Very Low, then customised |
| **Resolution** | 1800×1169 fullscreen |
| **FPS** | 120, V-Sync off |
| **Global/Teammate Skill Effects** | Low |
| **Shadow Quality** | Very Low |
| **Texture Quality** | Medium |
| **Volumetric Fog** | Off |
| **Volumetric Cloud** | Very Low |
| **Anisotropic** | ×4 |
| **Ambient Occlusion** | Very Low |
| **Scene/Ambient Details, Vegetation Density** | Low |
| **Screen Space Reflections** | Off |
| **Image Enhancement** | DLSS → DLAA, Sharpening 0 |
| **NVIDIA Reflex** | On |
| **Contact Shadows** | On |

> **Texture Quality** is the main *memory* lever — textures live in unified memory. Drop it first if large areas hitch or freeze on 16 GB machines.

### Settings for Base M1/M2/M3/M4 (16 GB)

| Setting | Value |
|---|---|
| **Graphics Quality** | Medium / Low |
| **Resolution** | 1080p-class or 70–80% render scale |
| **FPS Cap** | 60 |
| **Upscaling** | TAAU or AMD FSR3 |

### Important Notes

- **Cap the frame rate** — the Unity main thread under Rosetta is the bottleneck, not the GPU. A 60 FPS cap gives steadier pacing.
- **Close background apps** — browsers, Discord, chat apps. Every gigabyte another app holds is a gigabyte the memory compressor has to juggle.
- **The "Device Load: Hardware overloaded" warning can be ignored** — the game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread.
- **Chromatic Aberration** is a deliberate colour-fringe blur — turning it off sharpens the image for free.
- **High Resolution Mode** (bottle's Advanced Settings) renders a white screen — leave it off.

---

## Launch Options & Environment Variables

### Game Launch Arguments

These are passed to `Endfield.exe`:

| Argument | Effect |
|---|---|
| `-force-d3d11` | Force DirectX 11 renderer (recommended) |
| `-force-vulkan` | Force Vulkan renderer |
| `-force-d3d12` | Force DirectX 12 (broken under CrossOver) |

### CrossOver Environment Variables

Set these in the bottle's `cxbottle.conf` `[EnvironmentVariables]` section:

| Variable | Values | Purpose |
|---|---|---|
| `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk` | Graphics backend selection |
| `WINEMSYNC` | `0` or `1` | Enable MSync (Mach semaphore synchronization) |
| `DXMT_ENABLE_NVEXT` | `0` or `1` | Enable DLSS/MetalFX under DXMT |
| `D3DM_ENABLE_METALFX` | `0` or `1` | Enable DLSS/MetalFX under D3DMetal |
| `ROSETTA_ADVERTISE_AVX` | `1` (default) | Advertise AVX2 to the game |
| `FEX_HIDEHYPERVISORBIT` | `1` | Hide hypervisor bit (ARM bottles only) |
| `METAL_HUD` | `1` | Enable Metal Performance HUD overlay |

### Debug Logging

To capture a debug log:

```bash

# Lightweight (errors only — cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

Or via the `wine` command directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Note:** CrossOver's `bin/wine` is a Perl wrapper that overwrites `WINEDEBUG`. Use `--debugmsg` or `CX_LOG` instead of exporting `WINEDEBUG`.

---

## Performance Expectations by Hardware

### M4 Pro / M3 Pro / M4 Max (24 GB+)

| Configuration | Expected FPS |
|---|---|
| Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| Medium, D3DMetal fallback | ~60 FPS |

### Base M1/M2/M3/M4 (16 GB)

| Configuration | Expected FPS |
|---|---|
| Medium/Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |

### M3 (8-core, 24 GB)

| Metric | Value |
|---|---|
| GPU Utilisation | 67–99% |
| Game CPU | 265–352% |
| Physical Footprint | ~11.8 GB |
| Free Memory | ~32–151 MB |

### ⚠️ MacBook Air — OFF LIMITS

MacBook Air has **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.**

### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime
2. **Unity IL2CPP single-threaded render dispatch** — the main render thread is extremely hot
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes with system RAM

---

## Troubleshooting Launch Issues

### White / Blank Screen (Common After Game Updates)

The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3.

**Fix:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button)
- Or launch with `-force-d3d11`

### DXMT: DLSS Turns Scene Black

CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Fix:** Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) can run DLSS upscaling through MetalFX.

### Game Runs But Log Shows `KeBugCheckEx 65636154`

**Harmless for gameplay.** `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 s for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The user-mode ACE process is separate and stays connected, so the game plays normally.

### Black Window When Starting `Endfield.exe` Directly

Direct launches (including `scripts/launch-endfield.sh`) are not a supported way to use FineWine, and on recent game builds they can stop here. Start the game from the Gryphline launcher instead.

### Two Copies of the Game Running

An unsupported direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files. Quit both and start one.

### Freeze with Sound Still Playing (16 GB Mac)

The **memory-pressure freeze** described in [14 — Performance on 16 GB Macs](14-performance-on-16gb-macs.md). Force-quit, free memory, relaunch.

### `unityplayer.dll` "Missing or Corrupt" (Error 1114)

A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode

The bottle's Advanced Settings **High Resolution Mode** renders a white screen — leave it off.

### Vulkan Mode: Bushes/Grass Render as Odd Polygons

The game's Vulkan pipeline cache is stale. Delete it manually:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected.

### ACE "Driver Error 13" Comes Back

The patched `ntdll.so`/`ntoskrnl.exe` aren
