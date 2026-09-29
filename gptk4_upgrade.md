# GPTK4 Upgrade Guide

## Overview

Apple's **Game Porting Toolkit 4 (GPTK4)** provides the latest **D3DMetal 4** translator, which converts DirectX 12 directly to Metal 4 — Apple's newest graphics API. Upgrading from CrossOver's bundled D3DMetal 3.0 to GPTK4 can improve performance and enable advanced features like MetalFX frame generation and HDR.

> **Note:** GPTK4 is an **optional, advanced** upgrade. CrossOver 26.3's bundled D3DMetal 3.0 already runs Arknights: Endfield well. Only pursue this upgrade if you want the latest graphics features or are experiencing graphics issues.

## When to Upgrade

Consider upgrading to GPTK4 if you:
- Are running macOS 27 (beta) or later
- Want MetalFX frame generation (DLSS equivalent)
- Need DirectX 12 → Metal 4 translation
- Are experiencing graphics issues with the bundled D3DMetal 3.0

⚠️ **macOS Version Requirement:** GPTK4 requires macOS 27 (beta). On macOS 26, stay with CrossOver's bundled D3DMetal 3.0.

## Prerequisites

| Requirement | Details |
|---|---|
| **macOS** | 27 (beta) or newer |
| **CrossOver** | 26.3 (the patched version from this project) |
| **Apple Developer Account** | Free Apple Developer account has historically been sufficient |
| **Disk Space** | ~500 MB for GPTK4 files |
| **The Game** | Arknights: Endfield already installed and working |

## Step 1: Download GPTK4

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with your Apple ID (free Apple Developer account is sufficient)
3. In the Downloads list, search for "Game Porting Toolkit"
4. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
5. The DMG contains the D3DMetal redistributable in `redist/lib/external/`

## Step 2: Mount the DMG

```bash

# Mount the downloaded DMG (it appears under /Volumes/)

hdiutil attach ~/Downloads/Game_Porting_Toolkit_4.x.dmg

# Check the exact volume name

ls /Volumes/
```bash

## Step 3: Apply GPTK4 to Your Patched CrossOver

### Method A: Scripted (Recommended)

Point the swap script at the DMG's `redist/lib/external` directory:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

For convenience, copy the folder to your Downloads:

```bash
cp -R "/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ~/Downloads/GPTK_4/redist/lib/external
```bash

Then future rebuilds will automatically pick it up without the DMG mounted.

### Method B: Manual

Apply GPTK4 to your **patched** CrossOver copy (so you keep both the anti-cheat fixes and GPTK4):

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Backup existing D3DMetal libraries

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4 files

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd - >/dev/null

# Re-seal the bundle (editing the app broke its seal)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

### Method C: CXPatcher / Procyon

If you prefer GUI tools:

1. [CXPatcher](https://github.com/italomandara/CXPatcher) — drag CrossOver in, keep "Integrate D3DMetal (GPTK)" on, point it at your GPTK DMG
2. [Procyon](https://github.com/italomandara/Procyon) — successor to CXPatcher with GPTK4 support (use pre-release)

> **Important:** These tools patch graphics only. You still need this project's Wine-module swap for anti-cheat. Apply **both** to the same CrossOver copy:
> ```bash
> # Run swap-into-crossover.sh on the CXPatcher/Procyon output
> ./scripts/swap-into-crossover.sh
> ```

## Step 4: Configure the Game for DirectX 12

GPTK4's D3DMetal 4 translator is optimized for DirectX 12. Force the game into DX12 mode for full benefit:

### Via Gryphline Launcher

Open CrossOver → **Arknights Endfield** bottle → **GRYPHLINK** → use the dropdown next to Start button → **"Launch with DirectX 12"**

### Via Command Line

```bash
GFXARGS=-force-d3d12 ./scripts/launch-endfield.sh
```bash

> **Note:** If DirectX 12 mode shows a white screen, revert to DirectX 11. The game's DX12 shaders may not compile with CrossOver's bundled vkd3d. See [Troubleshooting](#troubleshooting).

## Step 5: Verify GPTK4 is Working

Check the game's graphics backend:

1. Launch the game
2. Open CrossOver's debug log:
   ```bash
   DEBUG=light ./scripts/launch-endfield.sh
```bash
3. Look for:
```bash
   set_graphics_backend using d3dmetal as the graphics backend
```text
4. In-game, check that DLSS (MetalFX) is available in the graphics settings

## Performance Expectations

With GPTK4 on macOS 27:
- **DirectX 12 → Metal 4** translation is faster than D3DMetal 3.0
- **MetalFX frame generation** (DLSS equivalent) is available
- **HDR** support on compatible displays
- Expect similar or slightly better frame rates than D3DMetal 3.0

> Reference: On an M4 Pro with 24 GB, the game runs at ~60 FPS on Medium settings with GPTK4 in DX11 mode. DX12 mode should perform similarly or better.

## Troubleshooting

### White/Blank Screen

- **Cause:** The game's DX12 shaders may not compile with CrossOver's vkd3d
- **Fix:** Revert to DirectX 11 mode (launcher dropdown → "Launch with DirectX 11")
- **Details:** [graphics-performance.md → Run Endfield in DirectX 11](graphics-performance.md#run-endfield-in-directx-11)

### "CrossOver_Endfield_Patch is damaged and can't be opened"

- **Cause:** Bundle signature is broken after GPTK4 installation
- **Fix:** Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
- **Details:** [troubleshooting.md → Setup & deployment](troubleshooting.md#setup--deployment)

### GPTK4 Requires macOS 27

- GPTK4 is macOS 27-era software
- On macOS 26, use CrossOver's bundled D3DMetal 3.0
- Downgrade path: `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with stock 3.0

### Game Runs but Graphics Look the Same

- GPTK4's main benefit is for DirectX 12 titles
- For Endfield in DX11 mode, the performance difference may be minimal
- The primary reason to upgrade is MetalFX frame generation

## Rollback

To revert to D3DMetal 3.0:

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

This rebuilds the patched app with CrossOver's stock D3DMetal 3.0.

## Related Documentation

- **[graphics-performance.md](graphics-performance.md)** — Graphics backends, DX11 rule, and GPTK4 details
- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** — Deep dive into graphics architecture
- **[installation.md](installation.md)** — Full setup guide
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Memory-constrained Macs

## Primary Sources

- Apple GPTK4 — <https://developer.apple.com/games/game-porting-toolkit/>
- GPTK4 coverage — <https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders>
- CrossOver 26 Advanced Settings — <https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26>
- CXPatcher — <https://github.com/italomandara/CXPatcher>
- Procyon — <https://github.com/italomandara/Procyon>
