# Running the Game

Complete guide to launching and playing **Arknights: Endfield** on Apple Silicon macOS with the FineWine-patched CrossOver.

---

## Overview

After completing the [installation](installation.md), you'll run the game through the **Gryphline launcher** — this is the only supported launch method. The launcher handles game updates, authentication, and passes the required `-force-d3d11` flag to the game executable.

> **⚠️ Important:** Starting `Endfield.exe` directly (via `scripts/launch-endfield.sh` or manual `wine` commands) is **not supported** and can stop at a black window on recent game builds. Always use the Gryphline launcher.

---

## Supported Launch Method: Gryphline Launcher

### 1. Open the Patched CrossOver App

Launch the patched CrossOver, **not** the stock one:

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

### 2. Select the Bottle

In CrossOver's bottle list, choose **Arknights Endfield**.

### 3. Start the Launcher

Click the **Start** button (▶️) next to **GRYPHLINK** / **Launcher.exe** in the bottle's program list.

> **If the launcher window opens then immediately closes:** This is a known Chromium/QtWebEngine renderer crash on the GUI Start path. Use the direct command-line launch instead (see [Workaround: Direct Launcher Launch](#workaround-direct-launcher-launch) below).

### 4. Select "Launch with DirectX 11"

Once the Gryphline launcher window appears:

1. Click the **dropdown arrow (▼)** next to the large **Start** button
2. Select **Launch with DirectX 11**

![Launch with DirectX 11](../docs/screenshot_2026.09.28.png)

This passes `-force-d3d11` to the game, selecting the DirectX 11 renderer which translates via **DXMT** (or D3DMetal) to Apple's Metal API.

### 5. Log In and Play

- Sign in with your Gryphline/Hypergryph account
- Let the launcher download/update the game if needed
- Click **Start** (now showing "Launch with DirectX 11") to enter the game

---

## Workaround: Direct Launcher Launch

If the launcher crashes immediately when started from CrossOver's GUI (a QtWebEngine/Chromium issue unrelated to ACE), launch it from Terminal:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

This bypasses the CrossOver GUI's `cxmenu` path and keeps the launcher's Chromium renderer alive. Once the launcher window is up, use **Launch with DirectX 11** as normal.

> **Details:** [Launcher QtWebEngine Crash](project-information/15-launcher-qtwebengine-crash.md) — the crash is `0xe0000008` in `QtWebEngineProcess.exe` compositor threads; no Wine syscall fails, so it's not patchable from our side.

---

## Graphics Backend & Renderer Selection

### Recommended: DXMT + DirectX 11 (Best Performance)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Game Renderer** | DirectX 11 (`-force-d3d11` via launcher) |
| **Upscaling** | TAAU or AMD FSR3 (DLSS broken on stock DXMT 0.80) |

This is the **default configuration** set by `scripts/create-bottle.sh` and the Patcher's Automated Setup.

> **Why DXMT?** DirectX 11 → Metal translation is thinner than D3DMetal's path, uses ~50% less RAM (8–12 GB vs 16 GB), and provides stable frame pacing. See [Technical Architecture → Graphics Pipeline](technical.md#graphics-translation-pipeline).

### Alternative: D3DMetal + DirectX 11

If DXMT has issues, switch the bottle backend:

```bash

# Via script (updates cxbottle.conf)

BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

Or in CrossOver GUI: **Bottle → Advanced Settings → Graphics → D3DMetal**.

| Backend | Pros | Cons |
|---------|------|------|
| **DXMT** | Best FPS, lowest RAM, stable pacing | Stock 0.80: DLSS broken (use TAAU/FSR3) |
| **D3DMetal** | DLSS via MetalFX works | Higher RAM (~16 GB), lower FPS |
| **DXVK** | Vulkan path | Slow shader compilation, no DLSS, EFMI mods fail |
| **Vulkan (MoltenVK)** | ~Half GPU memory vs DX11 | No DLSS, GPU hang in Snowy Forest (fixed in patched MoltenVK) |

### Switching to Vulkan Renderer (Advanced)

The game's native Vulkan renderer works through the **patched MoltenVK** bundled in the FineWine Patcher (1.4.2+). Not recommended for general play.

```bash

# Direct launch only (unsupported)

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```python

**Requirements:**
- Patched MoltenVK (bundled in Patcher 1.1.0+, or build via `scripts/build-moltenvk.sh`)
- Delete `vulkan_pso_cache.bin` after any MoltenVK update (see [Troubleshooting → Vulkan Pipeline Cache](troubleshooting.md#vulkan-pipeline-cache))
- Use TAAU or AMD FSR3 (no DLSS under Vulkan)

---

## In-Game Graphics Settings (Recommended)

### For M4 Pro / M3 Pro / M4 Max (24 GB+)

| Setting | Value |
|---------|-------|
| **Graphics Quality** | Custom |
| **Resolution** | Native (e.g., 2560×1600) or 1080p |
| **FPS Cap** | 120 (or 60 for steadier pacing) |
| **V-Sync** | Off |
| **Upscaler** | TAAU (stock DXMT) / DLSS (with NGX fix) |
| **Texture Quality** | High |
| **Volumetric Fog / Cloud** | Low / Off |
| **Shadow Quality** | Medium |
| **Anisotropic Filtering** | ×4 |
| **Ambient Occlusion** | Low |
| **Screen Space Reflections** | Off |
| **NVIDIA Reflex** | On |
| **DLSS Mode** | DLAA (native AA) or Quality |

### For 16 GB Macs (M1/M2/M3/M4 Base)

Memory is the bottleneck. See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) for full details.

| Setting | Value |
|---------|-------|
| **Graphics Quality** | Very Low → Custom |
| **Texture Quality** | **Medium** (main memory lever) |
| **Resolution** | 1080p or 70–80% render scale |
| **Volumetric Fog / Cloud** | Off / Very Low |
| **Shadows / Vegetation / Scene Details** | Low / Very Low |
| **Upscaler** | TAAU or FSR3 Native AA |
| **FPS Cap** | 60 (reduces memory pressure) |
| **Background Apps** | **Quit all** (browsers, Discord, etc.) |

> **⚠️ MacBook Air (any chip): NOT RECOMMENDED** — no active cooling → severe thermal throttling → unplayable stutter/freezes.

---

## Launch Options Reference

### Gryphline Launcher (Supported)

| Option | How to Set |
|--------|------------|
| `-force-d3d11` | Dropdown → **Launch with DirectX 11** |
| `-force-vulkan` | Not available in launcher UI |

### Direct Launch (Unsupported — Reference Only)

```bash

# DirectX 11 (DXMT backend)

./scripts/launch-endfield.sh

# DirectX 11 with custom args

GFXARGS="-force-d3d11 -screen-fullscreen 1" ./scripts/launch-endfield.sh

# Vulkan (patched MoltenVK required)

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh

# Debug logging (light)

DEBUG=light ./scripts/launch-endfield.sh

# Debug logging (full CrossOver log — heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```text

### Steam + NotProton

If using [NotProton integration](notproton.md), set in Steam **Properties → General → Launch Options**:

```text
-force-d3d11
```css

---

## Performance Monitoring

### Metal Performance HUD (Real-time FPS, GPU, Memory)

Enable via the Patcher app: **Tools → Metal HUD…** → choose overlay style.

Or via script:

```bash
METAL_HUD=1 ./scripts/create-bottle.sh

# Or update existing bottle:

METAL_HUD=1 UPDATE=1 ./scripts/create-bottle.sh
```bash

Restart the bottle after toggling. The HUD shows FPS, frame time, GPU utilization, and Metal memory usage in-game.

### Command-Line Monitoring

```bash

# Swap usage

sysctl vm.swapusage

# System memory pressure

memory_pressure | tail -1

# Top memory consumers

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization & VRAM

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game thread CPU usage

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# 5-second call stack sample (look for MTLCompiler / AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

---

## Common Runtime Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| **White/blank screen** | Game reset to DirectX 12 after update | Use **Launch with DirectX 11** in launcher |
| **Black screen with DLSS on** | DXMT 0.80 NGX bug | Use **TAAU** or **AMD FSR3**; DLSS needs [NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) |
| **Launcher opens then closes** | QtWebEngine renderer crash | Use [direct launcher launch](#workaround-direct-launcher-launch) |
| **Freeze with sound playing (16 GB)** | Memory pressure freeze | Force-quit, close apps, relaunch; see [16 GB guide](14-performance-on-16gb-macs.md#the-memory-pressure-freeze) |
| **Vulkan: logged out in Snowy Forest** | GPU hang → WindowServer kill | Use patched MoltenVK (Patcher 1.1.0+) or play area in DX11 |
| **Vulkan: stretched bushes/grass** | Stale `vulkan_pso_cache.bin` | Delete cache, let game rebuild |
| **Two game instances running** | Launcher + direct launch both active | Quit both, start one via launcher |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle) |

Full troubleshooting: [troubleshooting.md](troubleshooting.md)

---

## Modding (EFMI / XXMI Launcher)

Character mods via **EFMI** (XXMI Launcher) work on the DX11 path with proper DLL chaining.

### Quick Setup

1. Install XXMI Launcher + EFMI package into the bottle
2. Apply the mod chain (points EFMI's `d3d11.dll` → CrossOver's backend `d3d11.dll`):

```bash

# Via script (optional step 7)

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh

# Or via Patcher app: "Mod chain (EFMI)" group box → Apply

```json

3. Launch game via XXMI Launcher (it passes `-force-d3d11` automatically)
4. Verify in `EFMI/d3d11_log.txt`: `Proxy loading active, Forcing load_library_redirect=0`

### Requirements

- **DXMT backend** (structurally matches Linux/Proton where EFMI is proven)
- `d3dcompiler_47=native,builtin` override (fixes flat-mesh bug)
- Delete `nvapi64.dll` from EFMI folder (XXMI 2.x does this automatically)

Details: [Mod Injection Research → Load Ordering](mod-injection/07-load-ordering-and-chaining.md) | [Patcher Integration](mod-injection/08-patcher-integration-plan.md)

---

## Updating the Game

1. Open Gryphline launcher (via patched CrossOver or direct command)
2. Launcher checks for updates automatically
3. Download/update if prompted
4. **After any game update:** Verify renderer is still **DirectX 11** (updates can reset to DX12 → white screen)

---

## Updating FineWine / CrossOver

### FineWine Patches (New Release)

1. Download new `FineWine Patcher.app` from [Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Run **Create Patched Copy…** (select your current CrossOver 26.3)
3. If using GPTK4: mount Apple's GPTK DMG and select it in the patcher
4. Replace `/Applications/CrossOver_Endfield_Patch.app` with the new output
5. **Delete old launchers** from `~/Applications/CrossOver/` (they point to stock CrossOver)
6. Launch game from new patched app

### CrossOver Version Upgrade

FineWine patches are **tied to CrossOver 26.3 (Wine 11.0 ABI)**. Upgrading CrossOver requires a new FineWine release targeting that version.

---

## Quick Reference Card

| Task | Command / Action |
|------|------------------|
| **Start game (normal)** | Open `CrossOver_Endfield_Patch.app` → Bottle → Start GRYPHLINK → **Launch with DirectX 11** |
| **Start launcher (if GUI crashes)** | `CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"; "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Switch to DXMT backend** | `BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh` |
| **Switch to D3DMetal backend** | `BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |
| **Enable Metal HUD** | `METAL_HUD=1 UPDATE=1 ./scripts/create-bottle.sh` |
| **Disable MSync (launcher crashes)** | `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |
| **Apply EFMI mod chain** | `MOD_CHAIN=1 ./scripts/swap-into-crossover.sh` |
| **Capture debug log** | `DEBUG=light ./scripts/launch-endfield.sh` (unsupported direct launch) |
| **Capture failure log** | `./scripts/01-capture-failure.sh` |

---

## Related Documentation

| Topic | Document |
|-------|----------|
| Full installation guide | [installation.md](installation.md) |
| Graphics backends & GPTK4 | [graphics-performance.md](graphics-performance.md) |
| Performance on 16 GB Macs | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Troubleshooting | [troubleshooting.md](troubleshooting.md) |
| Technical architecture | [technical.md](technical.md) |
| Steam +
