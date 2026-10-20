# GPTK4 Upgrade (Game Porting Toolkit 4)

> **Section:** User Guide · **Project:** Endfield_FineWine · **Status:** Optional, advanced upgrade

This page covers upgrading the D3DMetal graphics backend in your patched CrossOver copy to **Apple's Game Porting Toolkit 4 (GPTK4)**. GPTK4 replaces CrossOver 26.3's bundled D3DMetal 3.0 with D3DMetal 4, enabling DirectX 12 → Metal 4 translation, MetalFX frame generation, and HDR support for supported titles.

---

## Table of Contents

- [Overview](#overview)
- [What GPTK4 Changes](#what-gptk4-changes)
- [Prerequisites](#prerequisites)
- [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
  - [Method 2: `swap-into-crossover.sh` (Scripted)](#method-2-swap-into-crossoversh-scripted)
  - [Method 3: Manual Installation](#method-3-manual-installation)
- [Verification](#verification)
- [Performance Expectations](#performance-expectations)
- [Important Notes & Caveats](#important-notes--caveats)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

**GPTK4 (Game Porting Toolkit 4)** is Apple's evaluation environment for running Windows games on macOS. Its core graphics component, **D3DMetal 4**, translates Direct3D 11 and 12 calls directly to Metal, skipping the DXVK → MoltenVK hops used by other backends.

CrossOver 26.3 bundles **D3DMetal 3.0** (equivalent to GPTK 3.0). GPTK4 upgrades that payload to **D3DMetal 4.0**, which is newer, macOS 27-era software. This is an **optional, advanced** upgrade — the base game already runs well on D3DMetal 3.0 with DX11.

> [!IMPORTANT]
> **GPTK4 is not bundled or redistributed by this project.** Apple's GPTK is evaluation-only software. You must download it yourself from Apple's developer portal and point the tooling at your own copy. The patcher and scripts only *read* from the DMG you supply.

---

## What GPTK4 Changes

| Component | CrossOver 26.3 Stock | With GPTK4 Upgrade |
|---|---|---|
| D3DMetal version | 3.0 (GPTK 3.0) | 4.0 (GPTK 4.0) |
| DirectX 12 → Metal | Metal 3 | Metal 4 |
| MetalFX upscaling | Basic | Frame generation + HDR |
| macOS target | macOS 26 / 27 | macOS 27-era |

For **Arknights: Endfield** specifically:

- The game runs best in **DirectX 11 mode** (`-force-d3d11`), which uses the mature D3DMetal/DXMT path.
- GPTK4 improves the **separate D3DMetal backend**. It does **not** change DXMT rendering.
- The documented performance gains (~120 FPS, ~50% RAM reduction on the reference M4 Pro) were achieved with GPTK4 installed.

> [!TIP]
> **You may not need GPTK4.** If you are using **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) with `-force-d3d11`, GPTK4 is optional — DXMT has its own D3D11→Metal implementation and does not load D3DMetal. Keep GPTK4 optional when using DXMT.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **macOS** | 27 (Sequoia successor / beta) recommended for GPTK4. On macOS 26, stay on bundled D3DMetal 3.0. |
| **Hardware** | Apple Silicon (M-series). Intel is not supported. |
| **CrossOver** | 26.3, licensed, installed at `/Applications/CrossOver.app` |
| **Patched CrossOver** | `CrossOver_Endfield_Patch.app` already created via `scripts/swap-into-crossover.sh` |
| **GPTK4 DMG** | Downloaded from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/) |
| **Disk space** | ~1–2 GB additional for the GPTK payload inside the patched app |

### Downloading GPTK4 from Apple

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Sign in with an Apple ID (a free Apple Developer account has historically been sufficient).
3. Navigate to Downloads and search for **"Game Porting Toolkit"**.
4. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x").
5. Mount the `.dmg`. It appears under `/Volumes/`. Run `ls /Volumes/` to get the exact volume name.

The DMG contains the D3DMetal redistributable at:
```html
/Volumes/<GPTK volume>/redist/lib/external/
```html

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

The [FineWine Patcher.app](../patcher-app/README.md) provides a GUI for the GPTK4 upgrade:

1. Mount the GPTK4 DMG from Apple.
2. Open **FineWine Patcher.app**.
3. Select your patched CrossOver copy (`CrossOver_Endfield_Patch.app`).
4. Enable the optional **GPTK4 / D3DMetal** step.
5. Point it at the mounted DMG's `redist/lib/external/` folder (or copy that folder to `~/Downloads/GPTK_4/redist/lib/external/` first).
6. Apply the patch. The patcher replaces only `lib64/apple_gpt/external/` inside the patched app, re-seals the bundle, and verifies it.

> The GPTK4 payload is **never bundled or redistributed** — the app reads the DMG you supplied.

---

### Method 2: `swap-into-crossover.sh` (Scripted)

Point the swap script at the GPTK4 external folder. It rebuilds the patched app with D3DMetal replaced, preserves Apple's signatures, and re-seals the bundle:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

**Convenience tip:** Copy the folder once so later rebuilds don't require the DMG:

```bash
mkdir -p ~/Downloads/GPTK_4/redist/lib/external
ditto --noextattr --noqtn "/Volumes/<GPTK volume>/redist/lib/external/" ~/Downloads/GPTK_4/redist/lib/external/
GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script default `GPTK_DIR` is `~/Downloads/GPTK_4/redist/lib/external`, so subsequent runs pick it up automatically.

---

### Method 3: Manual Installation

Apply GPTK4 to your **patched** CrossOver copy so you keep both the anti-cheat fixes and GPTK4.

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"

# Back up the stock D3DMetal 3.0 libraries

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy in GPTK4's D3DMetal 4 libraries

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd - >/dev/null

# Re-seal the bundle (editing broke its code signature)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify before launching

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!WARNING]
> If macOS refuses to modify the app with "Operation not permitted" (App Management protects apps that have been launched), use the scripted path instead — it builds a fresh copy from the original `CrossOver.app`.

#### What gets replaced

Only these two libraries are swapped:

| File | Stock (CrossOver 26.3) | GPTK4 Replacement |
|---|---|---|
| `D3DMetal.framework` | D3DMetal 3.0 | D3DMetal 4.0 |
| `libd3dshared.dylib` | Bundled with D3DMetal 3.0 | Bundled with D3DMetal 4.0 |

> [!NOTE]
> The folder is `apple_gpt` (with a trailing **k**). Only `redist/lib/external/` is needed. Do **not** copy the DMG's `redist/lib/wine/` DLLs — CrossOver has its own D3DMetal glue in `apple_gpt/wine/` with native `.so` halves, and Apple's standalone-Wine DLLs are not interchangeable.

---

## Verification

After installation, verify the patched app still passes code-signing and that D3DMetal 4 is active:

```bash

# 1. Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 2. Check which D3DMetal version is inside

ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external/

# 3. Launch the game and check the log for the backend line

# Look for: "using d3dmetal as the graphics backend"

```text

Launch the game via `Arknights Endfield.app` or `scripts/launch-endfield.sh` and confirm it reaches the login screen without a white screen or error 1114.

---

## Performance Expectations

| Metric | D3DMetal 3.0 (Stock) | D3DMetal 4 (GPTK4) |
|---|---|---|
| **Reference M4 Pro, 24 GB RAM** | Playable, DX11 | ~120 FPS Max settings |
| **RAM usage** | ~16 GB (D3DMetal path) | ~8–12 GB (with DXMT + GPTK4 synergy) |
| **DX11 rendering** | ✅ Works | ✅ Works |
| **DX12 rendering** | ❌ White screen (vkd3d DXIL issue) | ⚠️ Metal 4 path (still experimental for Endfield) |
| **DLSS via MetalFX** | ✅ (D3DMetal) | ✅ (D3DMetal) |

> [!IMPORTANT]
> **GPTK4 upgrades the separate D3DMetal backend.** It is **not loaded by DXMT**, so it should not be expected to change DXMT FPS or shader translation behavior. If you are using `CX_GRAPHICS_BACKEND=dxmt` with `-force-d3d11`, GPTK4 is optional.

For full performance breakdowns, see:
- [Hardware Specs & Real-World Performance](../performance.md)
- [Graphics & Performance (D3DMetal, DX11, GPTK4)](graphics-performance.md)
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md)

---

## Important Notes & Caveats

### GPTK4 vs DXMT

These are **independent** graphics paths:

- **DXMT** (`-force-d3d11`): DirectX 11 → Metal via 3Shain/dxmt. Does **not** use D3DMetal or GPTK4.
- **D3DMetal** (GPTK4): DirectX 11/12 → Metal via Apple's framework. GPTK4 upgrades this path.

DLSS on DXMT depends on the **DXMT build** (the NGX resource-parameter fix in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)), **not** on GPTK4. CrossOver 26.3's bundled DXMT 0.80 has the black-screen bug; use TAAU or AMD FSR3 with that build regardless of GPTK4 status.

### macOS Version Requirements

| macOS Version | Recommendation |
|---|---|
| **macOS 27** | GPTK4 supported (Metal 4, D3DMetal 4) |
| **macOS 26** | Stay on bundled D3DMetal 3.0. GPTK4 is macOS 27-era software. |

CrossOver 26.3 with GPTK4 4.0b2 ("Evaluation environment for Windows games 4.0 beta 2") has been verified running Endfield in DX11 mode on an M4 / macOS 27.0. Keep the `-old` / `external.cxorig` backups and be ready to revert:

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

### Licensing

- **GPTK4** is Apple's evaluation-only software. Download it yourself; you may not redistribute it.
- This project **cannot bundle** GPTK4. The patcher and scripts only read from your mounted DMG.
- CrossOver, Wine, and the game remain under their own licenses — you bring your own licensed copies.

### CXPatcher / Procyon Alternative
