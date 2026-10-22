# GPTK4 Upgrade Guide

## Table of Contents

1. [Overview](#overview)
2. [Why GPTK4?](#why-gptk4)
3. [Prerequisites](#prerequisites)
4. [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
  - [Method 2: Scripted Installation](#method-2-scripted-installation)
  - [Method 3: Manual Installation](#method-3-manual-installation)
  - [Method 4: CXPatcher / Procyon](#method-4-cxpatcher--procyon)
5. [Post-Installation Configuration](#post-configuration)
6. [Performance Expectations](#performance-expectations)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## Overview

**Apple's Game Porting Toolkit 4 (GPTK4)** is an optional but **highly recommended** upgrade that replaces CrossOver's bundled **D3DMetal 3.0** with **D3DMetal 4**, providing:

- **DirectX 12 → Metal 4** translation (Apple's newest graphics API)
- **MetalFX frame generation** support
- **HDR** output support
- Significantly improved shader compilation and resource management
- Measured gains: **~120 FPS** on max settings and **~50% RAM reduction** on the reference M4 Pro

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!WARNING]
> **GPTK4 is macOS 27-era software.** It requires macOS 27 (beta) or newer. On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version — no action needed.

---

## Why GPTK4?

| Aspect | Without GPTK4 (D3DMetal 3.0) | With GPTK4 (D3DMetal 4) |
|---|---|---|
| **Metal Version** | Metal 3 | Metal 4 |
| **DX12 Support** | Via vkd3d (white screen) | Direct DX12 → Metal 4 |
| **Frame Generation** | Not available | MetalFX frame generation |
| **HDR** | Not available | HDR output |
| **Performance (M4 Pro)** | ~60 FPS (D3DMetal fallback) | **~120 FPS** (DXMT + `-force-d3d11`) |
| **RAM Usage** | ~16 GB | **~8–12 GB** |
| **macOS Requirement** | macOS 15+ | macOS 27+ |

> **Note:** The performance gains documented above were achieved with the GPTK4 patch installed **in combination with** DXMT (`CX_GRAPHICS_BACKEND=dxmt`) and `-force-d3d11`. GPTK4 alone (with D3DMetal backend) provides the D3DMetal 3.0 → 4 upgrade; the dramatic FPS/RAM improvements come from the DXMT path.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **macOS** | 27 (beta) or newer — GPTK4 is macOS 27-era software |
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Patched CrossOver** | Must already have the FineWine anti-cheat patches applied |
| **GPTK4 DMG** | Downloaded from Apple (see below) |

### Downloading GPTK4

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with an Apple ID (a free Apple Developer account has historically been enough)
3. In the Downloads list, search for **"Game Porting Toolkit"**
4. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
5. Mount the `.dmg` (it appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name)

> The DMG holds the D3DMetal redistributable in `redist/lib/external/`. The patcher can also install GPTK4 if you mount the DMG first — it is **never bundled or redistributed**, only read from the copy you supply.

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

The easiest method for most users.

1. Open the **FineWine Patcher.app** (from the latest release on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases))
2. Select your CrossOver installation on the main page
3. Click **Automated Setup…**
4. When prompted, mount the *"Evaluation environment for Windows games …"* DMG
5. The patcher will detect the mounted DMG and offer to install **GPTK4 / D3DMetal 4** into the patched copy
6. Follow the on-screen prompts to complete the setup

The patcher replaces only `lib64/apple_gptk/external/` libraries — it is never bundled or redistributed, only reads from the DMG you supplied.

### Method 2: Scripted Installation

Use the `swap-into-crossover.sh` script with the `GPTK_DIR` environment variable pointing to the GPTK4 DMG's external libraries folder:

```bash

# Mount the GPTK4 DMG first, then:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or copy the folder to `~/Downloads/GPTK_4/redist/lib/external` — the script's default `GPTK_DIR` — and later rebuilds pick it up without the DMG:

```bash

# Copy the folder once:

cp -r "/Volumes/<GPTK volume>/redist/lib/external" ~/Downloads/GPTK_4/redist/lib/external

# Then rebuild (picks up the GPTK4 libraries automatically):

./scripts/swap-into-crossover.sh
```bash

The script rebuilds the patched app with D3DMetal replaced, Apple's signatures intact, and the bundle re-sealed.

### Method 3: Manual Installation

If you prefer to do it by hand (e.g. to understand or audit the process):

```bash

# Set these variables:

GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

# Navigate to the D3DMetal libraries directory:

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Move the existing D3DMetal libraries aside (keeping backups):

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4's libraries in:

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Navigate back and re-seal the bundle:

cd - >/dev/null

# Remove attributes that can interfere with code signing:

xattr -rd com.apple.FinderInfo "$APP"

# Re-sign the bundle ad-hoc (editing the app broke its seal):

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the signature:

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

> [!IMPORTANT]
> If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path, which builds a fresh copy.

#### Important Notes

- The folder is `apple_gptk`, with a trailing **k**.
- Only the `redist/lib/external/` libraries are needed — ignore the DMG's Homebrew/Wine path, which is for *standalone* GPTK.
- Don't copy the DMG's `redist/lib/wine/` DLLs either: CrossOver has its own D3DMetal glue in `apple_gptk/wine/` — with native `.so` halves — and Apple's standalone-Wine DLLs are not interchangeable with it.

### Method 4: CXPatcher / Procyon

If you prefer GUI tools:

1. [CXPatcher](https://github.com/italomandara/CXPatcher) drops a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically
  - Drag CrossOver in, keep "Integrate D3DMetal (GPTK)" on, point it at your GPTK dmg
2. Its author has moved **GPTK4** support to the successor **[Procyon](https://github.com/italomandara/Procyon)** — use Procyon's pre-release for GPTK4

> These tools patch **graphics only**; you still need this project's Wine-module swap for the anti-cheat, so apply **both** to the same CrossOver copy (e.g. run `swap-into-crossover.sh` on the CXPatcher/Procyon output).

---

## Post-Installation Configuration

### Verify GPTK4 is Active

After installation, verify the D3DMetal version in your bottle:

```bash

# Check the bottle's graphics backend

grep "CX_GRAPHICS_BACKEND" ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf
```bash

Expected output:
```bash
"CX_GRAPHICS_BACKEND" = "d3dmetal"
```bash

### Launch the Game

Once GPTK4 is installed and verified, launch the game:

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly with DX11:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Backend Selection

In CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

- **D3DMetal** — DirectX 11/12 → Metal, with DLSS upscaling served by MetalFX. GPTK4 updates this backend's D3DMetal payload.
- **DXMT** — DirectX 11 → Metal; supports DLSS upscaling through MetalFX when its NGX resource-parameter fix is present.
- **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback; extra hop, no DLSS).

Enable **MSync**. For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## Performance Expectations

### Reference Machine Results

| Metric | D3DMetal 3.0 (no GPTK4) | DXMT + GPTK4 |
|---|---|---|
| **Max Settings FPS** | Playable but lower | **~120 FPS** |
| **RAM Usage** | ~16 GB | **~8–12 GB** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS via MetalFX with NGX fix |
| **Mod Support** | ✅ | ✅ |

### 16 GB Mac Considerations

On 16 GB machines, GPTK4 + DXMT is particularly beneficial because:
- DXMT uses roughly **half the RAM** of the D3DMetal path
- This directly relieves the compressor/page-in pressure
- More headroom for the game's 5–6 GB GPU allocations

See [14 — Performance on 16 GB Macs](14-performance-on-16gb-macs.md) for detailed measurements and settings.

### M3 / 8-Core Macs

On base M3 chips, the GPU becomes a co-bottleneck above ~1440p. GPTK4 helps but you should also:
- Cap the frame rate to **60 FPS**
- Lower **Texture Quality** (the main memory lever)
- Set **Volumetric Fog and Volumetric Cloud** low or off
- Prefer the DXMT backend for memory headroom

See [performance.md](performance.md) for the full breakdown.

---

## Troubleshooting

### "GPTK4 wants macOS 27, but I'm on macOS 26"

- **Stay on the bundled D3DMetal 3.0.** GPTK4 in CrossOver 26.3 with macOS 26 is not supported.
- CrossOver 27 / Procyon may be the smoother route for macOS 26 users.

### "Operation not permitted" when modifying the app

- App Management protects apps that have been launched
- Use the scripted path (`swap-into-crossover.sh`), which builds a fresh copy
- Or quit the patched app completely before modifying it

### "Patched app verifies" fails after GPTK4 install

- Ensure you ran `xattr -rd com.apple.FinderInfo` before re-signing
- Ensure you used `--preserve-metadata=entitlements` with `codesign`
- Try the scripted path which handles all of this automatically

### Game runs but performance is worse than expected

- Verify you're using **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) with `-force-d3d11`, not D3DMetal
- On stock DXMT 0.80, use **TAAU** or **AMD FSR3** (DLSS has a known bug without the NGX fix)
- Close background applications (browsers, Discord, etc.)

### GPTK4 installed but D3DMetal version didn't change

- Verify the libraries were actually replaced (check file sizes/dates)
- Ensure the bundle was re-sealed after replacement
- Try the scripted path which handles the full rebuild

---

## Related Documentation

| Document | Description |
|---|---|
| [installation.md](installation.md) | Full installation and setup guide |
| [graphics-performance.md](graphics-performance.md) | Graphics backends and GPTK4 details |
| [performance.md](performance.md) | Hardware specs and real-world performance |
| [technical.md](technical.md) | Technical architecture deep dive |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Macs |
| [mod-injection/README.md](mod-injection/README.md) | Modding research (EFMI/XXMI) |

---

## Quick Reference

```bash

# Install GPTK4 via script (recommended):

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or with pre
