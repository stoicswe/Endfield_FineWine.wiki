Based on the project documentation provided, here is the comprehensive **gptk4_upgrade** page for the User Guide section of the Endfield_FineWine wiki.

---

# GPTK4 Upgrade Guide

**Apple Game Porting Toolkit v4 (GPTK4)** is an optional but highly recommended upgrade that dramatically improves rendering performance and memory efficiency for **Arknights: Endfield** on Apple Silicon Macs. This guide covers what GPTK4 is, why it matters, and how to install it.

> **Bottom line:** CrossOver 26.3 already bundles **D3DMetal 3.0** (equivalent to GPTK 3.0), and the game runs well with it. GPTK4 upgrades that to **D3DMetal 4** — delivering **~120 FPS at max settings** and **~50% less RAM usage** (~8–12 GB vs ~16 GB). If you have an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) and want the best experience, GPTK4 is worth the extra steps.

---

## Table of Contents

1. [What Is GPTK4?](#what-is-gptk4)
2. [Why Upgrade to GPTK4?](#why-upgrade-to-gptk4)
3. [Requirements & Prerequisites](#requirements--prerequisites)
4. [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
  - [Method 2: Scripted Installation](#method-2-scripted-installation)
  - [Method 3: Manual Installation](#method-3-manual-installation)
  - [Method 4: CXPatcher / Procyon](#method-4-cxpatcher--procyon)
5. [Verifying the Installation](#verifying-the-installation)
6. [Performance Expectations](#performance-expectations)
7. [Caveats & Limitations](#caveats--limitations)
8. [Troubleshooting](#troubleshooting)
9. [Reverting to D3DMetal 3.0](#reverting-to-d3dmetal-30)

---

## What Is GPTK4?

**GPTK4** (Game Porting Toolkit 4) is Apple's latest toolkit for bringing Windows games to macOS. It ships a **D3DMetal 4** redistributable that translates DirectX 12 → **Metal 4** (Apple's newest graphics API) directly, while DirectX 11 titles fall back to Metal 3.

| Component | CrossOver 26.3 (Stock) | With GPTK4 Upgrade |
|---|---|---|
| **D3DMetal version** | 3.0 (GPTK 3.0 era) | 4.0b2 (GPTK 4 era) |
| **DirectX 12 → Metal** | Metal 3 | **Metal 4** |
| **Max settings FPS (M4 Pro)** | ~60 FPS | **~120 FPS** |
| **RAM usage** | ~16 GB | **~8–12 GB** (~50% reduction) |
| **macOS requirement** | macOS 15+ | **macOS 27 (beta)** recommended |

> ⚠️ **GPTK4 is macOS 27-era software.** On **macOS 26**, stay with the bundled D3DMetal 3.0 — it is the matched version for that OS. GPTK4 on macOS 26 may cause instability.

---

## Why Upgrade to GPTK4?

### Performance Gains (Measured on M4 Pro, 24 GB, macOS 27.0)

| Metric | D3DMetal 3.0 (Stock) | D3DMetal 4 (GPTK4) |
|---|---|---|
| **RAM Usage** | ~16 GB | **~8–12 GB** |
| **Max Settings FPS** | Playable but lower | **~120 FPS** |
| **Memory-Pressure Freeze Risk** | Higher on 16 GB Macs | **Significantly reduced** |

### Key Benefits

1. **~50% RAM reduction** — makes the game viable on 16 GB Macs with headroom to spare
2. **Doubled framerate** — 120 FPS at max settings on M4 Pro/M3 Pro
3. **Metal 4 pipeline** — newer shader compilation and resource management
4. **Better for long sessions** — less thermal pressure from reduced memory compression overhead

> [!IMPORTANT]
> GPTK4 is **highly recommended** for the best experience, but it is **not required** to play the game. The stock D3DMetal 3.0 works well. If you are on macOS 26, or a MacBook Air (no active cooling), stay with the stock version.

---

## Requirements & Prerequisites

Before upgrading, confirm you have everything:

| Requirement | Details |
|---|---|
| **macOS** | **macOS 27 (beta)** recommended. On macOS 26, use stock D3DMetal 3.0. |
| **Mac** | Apple Silicon (M-series). Intel not supported. |
| **CrossOver** | **26.3** specifically, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Patched CrossOver app** | `/Applications/CrossOver_Endfield_Patch.app` must already exist (built via `./scripts/swap-into-crossover.sh`) |
| **GPTK4 DMG** | Downloaded from Apple — see below |
| **Disk space** | ~134 MB for the D3DMetal framework |

### Downloading GPTK4

> ⚠️ **Apple's GPTK is evaluation-only software — you must download it yourself.** This project cannot bundle or redistribute it.

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with an Apple ID (a free Apple Developer account is sufficient)
3. In the Downloads list, find **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
4. Download and mount the `.dmg`

The DMG's `redist/lib/external/` folder contains the D3DMetal redistributable you need.

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

The easiest method if you are using the GUI patcher.

1. Mount the **"Evaluation environment for Windows games …"** DMG
2. Open **FineWine Patcher.app**
3. Navigate to the **GPTK4 / D3DMetal** optional step
4. Point the patcher at the mounted DMG (or the `redist/lib/external` folder)
5. Apply — the patcher installs GPTK4 into your patched CrossOver copy, keeping the anti-cheat fixes intact and re-sealing the bundle

> The patcher only replaces `lib64/apple_gptk/external/` — it is never bundled or redistributed, only read from the copy you supply.

### Method 2: Scripted Installation

Use the `swap-into-crossover.sh` script with the `GPTK_DIR` environment variable.

**Step 1: Copy the GPTK4 folder (optional but convenient)**

```bash

# Mount the DMG first, then:

cp -R "/Volumes/<GPTK volume>/redist/lib/external" ~/Downloads/GPTK_4/redist/lib/external
```bash

**Step 2: Run the swap script with GPTK_DIR set**

```bash
GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

This script:
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in the 3 patched anti-cheat modules
- Replaces D3DMetal libraries with GPTK4's versions (from `GPTK_DIR`)
- Re-seals the bundle with an ad-hoc signature
- Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

> If the DMG is still mounted, you can point `GPTK_DIR` directly at the volume:
> ```bash
> GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
> ```

### Method 3: Manual Installation

If you prefer full control, here are the manual steps.

**Step 1: Copy CrossOver and swap modules**

Follow the [manual deployment instructions](installation.md#deploy-into-crossover--manual) to create `/Applications/CrossOver_Endfield_Patch.app` with the 3 patched modules swapped in.

**Step 2: Replace D3DMetal libraries with GPTK4**

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Back up the current D3DMetal 3.0 libraries

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4's D3DMetal 4 libraries in

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd - >/dev/null
```bash

**Step 3: Re-seal the bundle**

```bash

# Remove quarantine and Finder info xattrs

xattr -rd com.apple.FinderInfo "$APP"

# Re-sign ad-hoc, preserving entitlements

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the seal BEFORE first launch

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> ⚠️ **Do not skip re-sealing.** A bundle with a broken seal gets flagged as "damaged" and every binary inside is killed.

**Step 4: What was replaced**

| File | From | To |
|---|---|---|
| `D3DMetal.framework` | D3DMetal 3.0 | **D3DMetal 4** (GPTK4) |
| `libd3dshared.dylib` | 3.0 | **4.0** (GPTK4) |

The `apple_gptk/wine/` directory (CrossOver's own D3DMetal glue with native `.so` halves) is **not** touched — only the `external/` libraries are replaced.

### Method 4: CXPatcher / Procyon

If you use [CXPatcher](https://github.com/italomandara/CXPatcher) or its successor [Procyon](https://github.com/italomandara/Procyon), these tools can install GPTK4 automatically.

1. Use Procyon's pre-release for GPTK4 support
2. Drag your CrossOver copy in
3. Keep **"Integrate D3DMetal (GPTK)"** enabled
4. Point it at your GPTK4 DMG

> ⚠️ These tools patch **graphics only**. You still need this project's Wine-module swap for the anti-cheat, so apply **both** to the same CrossOver copy:
> ```bash
> # After using CXPatcher/Procyon, run the swap script on the output
> ./scripts/swap-into-crossover.sh
> ```

---

## Verifying the Installation

After installing GPTK4, verify it is working:

**1. Check the D3DMetal version in the log**

Run the game with debug logging enabled:

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

Look for the graphics backend line in the log:

```text
set_graphics_backend using d3dmetal as the graphics backend
```sql

**2. Check for Metal 4 indicators**

With GPTK4 installed, the game should use Metal 4 features. The log may show Metal 4-specific shader compilation paths.

**3. Launch the game**

- Open **`CrossOver_Endfield_Patch.app`** (not the stock CrossOver)
- Select the **Arknights Endfield** bottle
- Launch via the Gryphline launcher with **"Launch with DirectX 11"** (dropdown next to Start)
- The game should reach the login screen and render correctly

**4. Performance check**

On an M4 Pro with 24 GB, expect ~120 FPS at max settings with ~8–12 GB RAM usage. Monitor with:

```bash

# While the game is running, in another terminal:

sysctl vm.swapusage                                   # swap used
top -l 1 -o mem -n 10 -stats command,mem              # biggest memory users
```bash

---

## Performance Expectations

### Recommended Configuration with GPTK4

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **Mods (EFMI)** | ✅ Loads and works |

### FPS Targets by Mac Tier

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + GPTK4 | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + GPTK4 | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

> [!WARNING]
> **Do NOT enable NVIDIA DLSS** in the in-game graphics settings when using DXMT — it causes a complete black screen / broken 3D rendering. Use **TAAU** or **AMD FSR3** instead.

---

## Caveats & Limitations

### ⚠️ Important Warnings

1. **macOS 27 required.** GPTK4 is macOS 27-era software. On macOS 26, stay with the bundled D3DMetal 3.0. GPTK4 on macOS 26 may cause instability.

2. **Apple Silicon only.** Rosetta 2 required. Intel Macs not supported.

3. **GPTK4 is evaluation-only.** Download it yourself from Apple. This project cannot bundle or redistribute it.

4. **CrossOver version matters.** GPTK4 in CrossOver 26.3 uses D3DMetal **4.0b2** ("Evaluation environment for Windows games 4.0 beta 2"). CrossOver 27 / Procyon may be the smoother route for full GPTK4 support.

5. **Keep backups.** The `-old` / `external.cxorig` backups let you revert quickly:
   ```bash
   SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```javascript

6. **macOS App Management protection.** If macOS refuses to modify the app ("Operation not permitted"), use the scripted path which builds a fresh copy.

### What G
