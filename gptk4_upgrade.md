# GPTK4 Upgrade Guide

> **Overall reliability: high.** This guide covers using Apple's Game Porting Toolkit 4 (GPTK4) with the Endfield_FineWine project to improve graphics performance. GPTK4 upgrades the bundled D3DMetal from version 3.0 to 4.0, enabling DirectX 12 → Metal 4 translation, DLSS via MetalFX frame generation, and HDR support.

> **⚠️ GPTK is evaluation-only software** — you must download it from Apple's developer site. This repo cannot bundle or redistribute GPTK4. See [License](#license) for full terms.

---

## Overview

GPTK4 (released **June 2026**) is the major update to Apple's Game Porting Toolkit. Key improvements over the bundled D3DMetal 3.0:

| Feature | D3DMetal 3.0 (CrossOver 26) | D3DMetal 4.0 (GPTK4) |
|---|---|---|
| **DX12 → Metal** | Metal 3 | **Metal 4** |
| **Frame generation** | Not supported | **MetalFX frame generation** (DLSS equivalent) |
| **HDR support** | Limited | **Full HDR** |
| **Performance** | Good for DX11 | **Better for DX12** (lower CPU overhead) |
| **Availability** | Shipped with CrossOver 26 | **Manual integration required** |

> **Note:** GPTK4 is **optional** — CrossOver 26.3 already works well with D3DMetal 3.0 for Endfield. Upgrade only if you want DX12 path, DLSS, or HDR.

---

## When to Upgrade

| Scenario | Recommendation |
|---|---|
| **DX11 only, satisfied with performance** | Stay on D3DMetal 3.0 — no change needed |
| **Want DX12 path with DLSS** | Upgrade to GPTK4 — enables `CX_GRAPHICS_BACKEND=d3dmetal` with DLSS |
| **HDR content** | Upgrade to GPTK4 — D3DMetal 4 adds HDR support |
| **macOS 26 (Tahoe)** | Stay on D3DMetal 3.0 — GPTK4 requires macOS 27 (beta) |

---

## Getting GPTK4

### 1. Download from Apple Developer Site

1. Visit: <https://developer.apple.com/games/game-porting-toolkit/>
2. Sign in with your Apple ID (free Developer account historically sufficient)
3. Navigate to **Downloads** and search for **"Game Porting Toolkit 4.x"**
4. Download **"Evaluation environment for Windows games 4.x"** — the DMG contains:
  - `redist/lib/external/` — the D3DMetal 4.0 libraries (`D3DMetal.framework`, `libd3dshared.dylib`)
  - `redist/lib/wine/` — standalone Wine DLLs (do **not** use these; CrossOver has its own glue)
  - `redist/lib/` — other dependencies

> ⚠️ **Do not** download the Homebrew/Wine path from the DMG — those are for standalone Wine, not CrossOver integration.

### 2. Mount the DMG

```bash

# After downloading, mount the disk image

hdiutil mount /path/to/GPTK_4_dmg

# Verify contents

ls /Volumes/

# You should see something like "Evaluation environment for Windows games 4.x"

```text

---

## Applying GPTK4 to Your Patched CrossOver

### Scripted Method (Recommended)

The `swap-into-crossover.sh` script can automatically integrate GPTK4:

```bash

# Point the script at the mounted GPTK4 DMG's redist/lib/external folder

GPTK_DIR="/Volumes/Evaluation\ environment\ for\ Windows\ games\ 4.x/redist/lib/external"
./scripts/swap-into-crossover.sh
```html

**What this does:**
1. Copies `D3DMetal.framework` and `libd3dshared.dylib` from GPTK4 into your patched CrossOver
2. Re-signs the bundle with Apple-valid signatures
3. Preserves the anti-cheat modules and other patched components
4. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`

> **Tip:** Copy the GPTK4 folder to `~/Downloads/GPTK_4/redist/lib/external` first, then reference that path — the script's default `GPTK_DIR`, so you can re-run without the DMG mounted.

### Manual Method

If you prefer manual control or the script doesn't work with your setup:

```bash

# 1. Mount
