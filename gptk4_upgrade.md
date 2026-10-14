# GPTK4 Upgrade Guide

## Overview

The **Game Porting Toolkit 4 (GPTK4)** upgrade enhances the graphics pipeline for Arknights: Endfield on Apple Silicon macOS. This guide covers the optional GPTK4 installation, its performance implications, and how it interacts with the project's graphics backends (D3DMetal and DXMT).

> **⚠️ Important:** GPTK4 is **not** a dependency for DXMT. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only upgrades the separate D3DMetal backend path.

## What GPTK4 Provides

GPTK4 (Game Porting Toolkit 4) upgrades the bundled **D3DMetal 3.0 → 4.0**, enabling:

- **DirectX 12 → Metal 4** translation (vs. Metal 3 in GPTK3/D3DMetal 3.0)
- **MetalFX frame generation** for supported titles
- **HDR support** through Metal 4 features
- **Performance improvements**: ~120 FPS on Max settings with GPTK4 on M4 Pro (vs. lower FPS without)

> **16 GB Macs:** Memory is the limit, not the GPU. GPTK4 may reduce RAM pressure by ~50% compared to stock D3DMetal 3.0, but unified memory constraints still apply.

## Prerequisites

| Requirement | Details |
|---|---|
| **macOS** | 27 (beta) or newer recommended. On macOS 26, stay on bundled D3DMetal 3.0. |
| **CrossOver** | 26.3 specifically (modules must match Wine 11.0 ABI) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Apple ID** | Free Apple Developer account sufficient for GPTK4 download |
| **Game** | Licensed Arknights: Endfield installed via Gryphline launcher |
| **Disk space** | ~200 MB for D3DMetal.framework replacement |

## Download GPTK4

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with your Apple ID
3. Download **"Evaluation environment for Windows games 4.x"** (the DMG next to "Game Porting Toolkit 4.x")
4. The DMG contains `redist/lib/external/` with the D3DMetal redistributable

## Installation Methods

### Scripted (Recommended)

Point the swap script at the mounted GPTK4 volume's `redist/lib/external` directory. This rebuilds the patched CrossOver app with D3DMetal 4 installed, preserves Apple's signatures, and re-seals the bundle:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external"
./scripts/swap-into-crossover.sh
```bash

> **Alternative:** Copy the folder to `~/Downloads/GPTK_4/redist/lib/external` — the script's default `GPTK_DIR` — and later rebuilds pick it up without the DMG.

### Manual

Replace the two D3DMetal libraries (keep `-old` backups), then re-seal the bundle:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **If macOS refuses** ("Operation not permitted" — App Management protects launched apps), use the scripted path, which builds a fresh copy.

### CXPatcher / Procyon (Easier)

- [CXPatcher](https://github.com/italomandara/CXPatcher) drops a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically.
- Its successor **[Procyon](https://github.com/italomandara/Procyon)** supports GPTK4 — use Procyon's pre-release.
- These tools patch **graphics only**; you still need this project's Wine-module swap for the anti-cheat, so apply **both** to the same CrossOver copy (e.g. run `swap-into-crossover.sh` on the CXPatcher/Procyon output).

## Performance Notes

| Metric | D3DMetal 3.0 (stock) | D3DMetal 4.0 (GPTK4) |
|---|---|---|
| **Max Settings FPS** (M4 Pro) | ~80–90 FPS | **~120 FPS** |
| **RAM Usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **DLSS** | MetalFX spoof (works with GPTK4) | MetalFX frame generation |
| **Upscaling** | TAAU / FSR3 only (DXMT) | TAAU / FSR3 / DLSS (MetalFX) |

> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is **not loaded by DXMT**, so it should not be expected to change DXMT FPS or shader translation behaviour. Keep GPTK4 optional when using `CX_GRAPHICS_BACKEND=dxmt`.

## Backend Selection

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** for D3DMetal path |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |

> **Critical:** Do **NOT** enable NVIDIA DLSS in the in-game graphics settings when using DXMT — it causes a complete black screen. Use **TAAU** or **AMD FSR3** instead.

## Troubleshooting

### Common Issues

| Problem | Cause | Fix |
|---|---|---|
| **White/blank screen after game update** | Game reset renderer to Vulkan/DX12 | Re-select **DirectX 11** — use launcher's **Launch with DirectX 11** dropdown or `-force-d3d11` flag |
| **Black screen after FPS/V-Sync change (Vulkan)** | MoltenVK swapchain recreation bug | Upgrade to **MoltenVK 1.4.2** or play in **DirectX 11** |
| **Vulkan mode: GPU hang on Snowy Forest** | GPU hang causing macOS kill WindowServer | Use **DirectX 11** or ensure patched MoltenVK is installed |
| **Vulkan: bushes/grass render oddly** | Stale pipeline cache | Delete `…/vulkan_pso_cache.bin` and let game rebuild |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | Swapped graphics DLLs break `unityplayer.dll` init | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`; launch via Gryphline launcher |
| **High Resolution Mode white screen** | Quadruples pixel count | Leave **High Resolution Mode off** |
| **Black screen on later launches** | Registry data reset | Delete `HKCU\\Software\\Gryphline\\Endfield` and `…\\sdk_data\\…` via CrossOver → *Run Command* → `regedit`, then log in again |
| **Two copies of game running** | Direct `launch-endfield.sh` + launcher fight over files | Quit both and start one |
| **Freeze with sound still playing (16 GB Mac)** | Memory-pressure freeze | Force-quit, free memory, relaunch; watch swap climbing past ~6 GB |

### GPTK4-Specific Issues

| Problem | Cause | Fix |
|---|---|---|
| **GPTK4 not applying** | DMG not mounted or `GPTK_DIR` wrong | Verify DMG mount (`ls /Volumes/`) and re-run `swap-into-crossover.sh` |
| **Performance unchanged after GPTK4** | Using DXMT backend (GPTK4 only affects D3DMetal) | Ensure bottle backend is **D3DMetal**, not DXMT. Set `CX_GRAPHICS_BACKEND=d3dmetal` |
| **DLSS causes black screen** | DLSS requires real NVIDIA tensor cores | Use **TAAU** or **AMD FSR3** instead; DLSS only works with D3DMetal + GPTK4 |

## Step-by-Step: Upgrade to GPTK4

### Using the FineWine Patcher.app

1. Mount the GPTK4 DMG downloaded from Apple
2. Open **FineWine Patcher.app**
3. The optional **GPTK4 / D3DMetal** step will install it into the copy it creates
4. Only `lib64/apple_gptk/external/` is replaced — the DMG is never bundled or redistributed
5. Launch the game through `CrossOver_Endfield_Patch.app`

### Manual Shell Script Method

```bash

# 1. Ensure you're in the Endfield_FineWine directory

cd Endfield_FineWine

# 2. Point the swap script at your mounted GPTK4 volume

GPTK_DIR="/Volumes/GPTK_4_redist/lib/external"

# 3. Run the swap script (this also re-seals the bundle)

./scripts/swap-into-crossover.sh

# 4. Verify the patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "GPTK4 upgrade verified"
```bash

### Verify GPTK4 Installation

After upgrading, confirm D3DMetal 4 is active:

```bash

# Launch the game and check logs

DEBUG=1 ./scripts/launch-endfield.sh 2>&1 | grep -i "using d3dmetal"

# Or check the bottle configuration

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"

# Should show: "CX_GRAPHICS_BACKEND" = "d3dmetal"

```bash

## Related Documentation

- **[graphics-performance.md](graphics-performance.md)** — Full graphics backend comparison, upscaling options, and performance measurements
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Measured memory/CPU/GPU behaviour on 16 GB Macs, memory-pressure freeze, settings that play well
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes (damaged bundle, white screen, error 1114, etc.)
- **[installation.md](installation.md)** — Full requirements, building the patched Wine, deploying it into CrossOver, creating the bottle, installing the game, running it, debug logging
- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** — Technical architecture deep dive including backend comparison and GPTK4 integration
- **[project-information/00-EXECUTIVE-SUMMARY.md](project-information/00-EXECUTIVE-SUMMARY.md)** — Pre-work summary (historical document; engine is Unity IL2CPP, not Unreal Engine 5)

## Quick Reference Commands

```bash

# Check current backend

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf" | grep CX_GRAPHICS_BACKEND

# Set D3DMetal backend (required for GPTK4)

./scripts/create-bottle.sh  # with GUI: select D3DMetal, or CLI: BACKEND=d3dmetal

# Set GPTK4 (after swap-into-crossover.sh with GPTK_DIR)

# Already applied — verify with codesign --verify --deep --strict

# Launch with DirectX 11 + TAAU

./scripts/launch-endfield.sh  # or use Gryphline launcher → "Launch with DirectX 11"

# Upscaling: TAAU (recommended) or FSR3

# In-game settings: select TAAU or AMD FSR3 — do NOT enable NVIDIA DLSS

```sql
