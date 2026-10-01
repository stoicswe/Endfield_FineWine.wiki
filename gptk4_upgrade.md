# GPTK4 Upgrade Guide

> **Target audience:** Users of the Endfield_FineWine patched CrossOver who want to upgrade their graphics backend from the bundled D3DMetal 3.0 to Apple's Game Porting Toolkit 4 (GPTK4) for improved DirectX 12 → Metal 4 translation and MetalFX frame generation.
>
> **Status:** Optional, advanced upgrade. The game already runs well with the bundled D3DMetal 3.0 — this is for users who want the newest/fastest graphics path.

---

## Table of Contents

1. [What is GPTK4?](#what-is-gptk4)
2. [Why Upgrade?](#why-upgrade)
3. [Prerequisites](#prerequisites)
4. [Downloading GPTK4](#downloading-gptk4)
5. [Installation Methods](#installation-methods)
  - [Using the FineWine Patcher (Recommended)](#using-the-fine-wine-patcher)
  - [Using the Swap Script (Scripted)](#using-the-swap-script)
  - [Manual Installation](#manual-installation)
  - [Using CXPatcher / Procyon](#using-cxpatcher--procyon)
6. [Verifying the Upgrade](#verifying-the-upgrade)
7. [Performance Expectations](#performance-expectations)
8. [Known Issues & Caveats](#known-issues--caveats)
9. [Reverting to D3DMetal 3.0](#reverting-to-d3dmetal-30)
10. [Related Documentation](#related-documentation)

---

## What is GPTK4?

**GPTK4** is Apple's **Game Porting Toolkit 4**, released in June 2026. It provides a **D3DMetal 4** translator that converts **DirectX 12 → Metal 4** (Apple's newest graphics API), while DirectX 11 titles fall back to Metal 3.

| Component | CrossOver 26.3 (Bundled) | After GPTK4 Upgrade |
|---|---|---|
| D3DMetal version | **3.0** (= GPTK 3.0) | **4.0** (or 4.0b1/4.0b2 beta) |
| DirectX 12 → | Metal 3 | **Metal 4** |
| DirectX 11 → | Metal 3 | Metal 3 (unchanged) |
| MetalFX / DLSS | ✅ (spoofed as NVIDIA) | ✅ (with frame generation) |
| HDR | ❌ | ✅ |

> **Key insight:** CrossOver 26 (released February 2026) bundles D3DMetal **3.0**, which predates GPTK4 (released June 2026). The upgrade gives you access to Metal 4 for DirectX 12 workloads and MetalFX frame generation.

---

## Why Upgrade?

The bundled D3DMetal 3.0 already runs **Arknights: Endfield** well on the reference M4 Pro / macOS 27.0 setup. You should consider the GPTK4 upgrade if you want:

- **Better DirectX 12 performance** — if you run the game in DirectX 12 mode (experimental; see below)
- **MetalFX frame generation** — smoother gameplay on high-FPS targets
- **HDR output** — if you have an HDR-capable display
- **Future-proofing** — GPTK4 is the current Apple-maintained graphics path

> ⚠️ **For Endfield specifically, the recommended renderer is DirectX 11**, which uses the mature D3DMetal/DXMT path regardless of whether you're on D3DMetal 3.0 or 4.0. The GPTK4 upgrade primarily benefits DirectX 12 workloads.

---

## Prerequisites

Before upgrading, ensure you have:

| Requirement | Details |
|---|---|
| **macOS** | **27.0 (Sequoia 27.0 beta) or newer** for GPTK4. On macOS 26, stay on the bundled D3DMetal 3.0. |
| **CrossOver** | **26.3** specifically — the patched modules must match the build's Wine 11.0 ABI |
| **Endfield_FineWine** | Built and deployed per [installation.md](installation.md) |
| **Patched CrossOver copy** | `/Applications/CrossOver_Endfield_Patch.app` must exist |
| **Apple Developer Account** | A free Apple Developer account has historically been sufficient to download GPTK |
| **Disk space** | The GPTK DMG is ~1.5 GB; the D3DMetal redistributable extracted is ~134 MiB |
| **Apple Silicon** | M-series chip required. Intel Macs are not supported. |

> **Note:** The GPTK4 DMG is **evaluation-only software** — you must download it yourself from Apple. This project cannot bundle or redistribute it.

---

## Downloading GPTK4

1. Navigate to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with your Apple ID (a free Apple Developer account is sufficient)
3. In the Downloads list, search for **"Game Porting Toolkit"**
4. Download **"Evaluation environment for Windows games 4.x"** (the DMG holds the D3DMetal redistributable in `redist/lib/external/`)
5. Mount the `.dmg` (it appears under `/Volumes/...`; run `ls /Volumes/` to get its exact name)

> The file you want is **"Evaluation environment for Windows games 4.x"** — its DMG contains the D3DMetal redistributable in `redist/lib/external/`. Don't confuse it with the standalone "Game Porting Toolkit 4.x" DMG, which is a full Wine environment for development/testing.

---

## Installation Methods

### Using the FineWine Patcher (Recommended)

The [FineWine Patcher.app](../patcher-app/README.md) can handle the GPTK4 upgrade as part of its optional steps:

1. Mount the *"Evaluation environment for Windows games …"* DMG
2. Open the FineWine Patcher
3. Select your CrossOver copy
4. Enable the optional **"GPTK4 / D3DMetal"** step
5. The patcher installs GPTK4 into the copy it creates (only `lib64/apple_gptk/external/` is replaced)
6. The app reads the DMG you supplied — it is **never bundled or redistributed**

> The patcher handles the D3DMetal replacement, Apple's signatures, and bundle re-sealing automatically.

---

### Using the Swap Script (Scripted)

Point the swap script at the DMG's `redist/lib/external` directory and it rebuilds the patched app with D3DMetal replaced, Apple's signatures intact, and the bundle re-sealed:

```bash

# If the DMG is still mounted:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or copy the folder first (recommended — no need to keep the DMG mounted):

cp -r "/Volumes/<GPTK volume>/redist/lib/external" ~/Downloads/GPTK_4/redist/lib/external

# Then the script uses this default path automatically:

./scripts/swap-into-crossover.sh
```html

The script's default `GPTK_DIR` is `~/Downloads/GPTK_4/redist/lib/external`, so copying the folder there means later rebuilds pick it up without the DMG mounted.

---

### Manual Installation

If you prefer to do it by hand (e.g. to understand or audit the process):

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

# Navigate to the D3DMetal payload directory

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Back up the existing D3DMetal 3.0 libraries

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4's D3DMetal libraries in

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Go back to the app root

cd - >/dev/null

# Remove quarantine and FinderInfo xattrs

xattr -rd com.apple.FinderInfo "$APP"

# Re-seal the bundle — editing the app broke its signature

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the bundle is intact

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

#### Important Notes

- The folder is `apple_gptk` (with a trailing **k**). Only the `redist/lib/external/` libraries are needed — ignore the DMG's Homebrew/Wine path, which is for *standalone* GPTK.
- **Don't** copy the DMG's `redist/lib/wine/` DLLs — CrossOver has its own D3DMetal glue in `apple_gptk/wine/` with native `.so` halves, and Apple's standalone-Wine DLLs are not interchangeable with it.
- If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path, which builds a fresh copy.

---

### Using CXPatcher / Procyon

[CXPatcher](https://github.com/italomandara/CXPatcher) can drop a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically:

1. Drag CrossOver into CXPatcher
2. Keep **"Integrate D3DMetal (GPTK)"** enabled
3. Point it at your GPTK DMG
4. CXPatcher outputs a patched copy

> **Note:** CXPatcher's author has moved GPTK4 support to the successor tool **[Procyon](https://github.com/italomandara/Procyon)** — use Procyon's pre-release for GPTK4.

These tools patch **graphics only**. You still need this project's Wine-module swap for the anti-cheat, so apply **both** to the same CrossOver copy:

```bash

# Run the swap script on the CXPatcher/Procyon output

./scripts/swap-into-crossover.sh
```bash

---

## Verifying the Upgrade

After installation, verify GPTK4 is active:

### Check the D3DMetal Version

```bash

# Check the D3DMetal framework version in the patched app

ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/

# Or check the dylib version string

otool -V /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/libd3dshared.dylib
```text

### Check the Game's Graphics Backend

When launching the game, the CrossOver log should show:

```text
set_graphics_backend using d3dmetal as the graphics backend
```text

And with `--debugmsg +process` you can see the D3DMetal version being used.

### Verify in Game

1. Launch **Arknights: Endfield** through `CrossOver_Endfield_Patch.app`
2. Set the renderer to **DirectX 11** (via the Gryphline launcher's dropdown → "Launch with DirectX 11")
3. The game should render normally through D3DMetal → Metal

---

## Performance Expectations

| Scenario | D3DMetal 3.0 (Bundled) | D3DMetal 4.0 (GPTK4) |
|---|---|---|
| **DirectX 11** (recommended) | ✅ ~60 FPS on M4 Pro Medium | ✅ Similar (DX11 → Metal 3 on both) |
| **DirectX 12** | ❌ White screen (vkd3d can't compile DXIL) | ✅ Potentially functional (DX12 → Metal 4) |
| **Vulkan** | ⚠️ Experimental (needs MoltenVK 1.4.2+) | Unchanged (Vulkan → MoltenVK, not D3DMetal) |
| **MetalFX / DLSS** | ✅ (spoofed as NVIDIA) | ✅ With frame generation |
| **HDR** | ❌ | ✅ |

> **Measured result (2026-09-23, M4 / 16 GB / macOS 27.0):** Endfield in DX11 mode with GPTK 4.0b2 was described as "seriously very playable" with no memory-pressure freezes, compared to a session on D3DMetal 3.0 with other apps open that froze after teleporting into a large area. However, multiple variables changed between sessions (D3DMetal version, background apps, in-game settings), so the improvement can't be pinned solely on GPTK4.

### On 16 GB Macs

See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed measurements. The key finding: **memory is the limit, not the GPU**. GPTK4's D3DMetal 4.0 may use slightly different memory patterns, but the fundamental constraint is the 5–6 GB of GPU allocations sharing unified memory with the system.

---

## Known Issues & Caveats

### ⚠️ macOS Version Compatibility

- **GPTK4 requires macOS 27 (beta)** + Metal 4.
- **On macOS 26, stay on the bundled D3DMetal 3.0.** GPTK4 on macOS 26 may not function correctly.
- GPTK4 in **CrossOver 26.3**: D3DMetal **4.0b2** ("Evaluation environment for Windows games 4.0 beta 2") runs Endfield in DX11 mode on an M4 / macOS 27.0 (verified 2026-09-23; 4.0b1 was the original tested config).

### ⚠️ DirectX 12 Caveat

While GPTK4's D3DMetal 4.0 can translate DirectX 12 → Metal 4, **Endfield's DirectX 12 renderer is not the recommended path**. The game's DX12 shaders use features that may not fully translate. The recommended path remains **DirectX 11** (which uses Metal 3 on both D3DMetal 3.0 and 4.0).

### ⚠️ Not a Fix for Anti-Cheat

GPTK4 is a **graphics-only** upgrade. It does **not** affect the anti-cheat (ACE) compatibility — you still need the patched Wine modules from this project.

### ⚠️ Reverting

Keep the `-old` / `external.cxorig` backups and be ready to revert:

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

This rebuilds the patched app with the stock D3DMetal 3.0.

### ⚠️ CodeWeavers Future

CrossOver 27 / Procyon may be the smoother route for GPTK4 integration, as CodeWeavers may eventually bundle D3DMetal 4 natively. Check for updates before committing to a manual GPTK4 installation.

---

## Reverting to D3DMetal 3.0

If you encounter issues with GPTK4:

```bash

# Rebuild the patched app without GPTK (uses bundled D3DMetal 3.0)

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Or manually restore the backups

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external
mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib

# Re-seal

cd - >/dev/null
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```html

---

## Related Documentation

| Document | Description |
|---|---|
| [graphics-performance.md](graphics-performance.md) | Graphics backends, the DirectX-11 rule, and GPTK4 installation overview |
| [installation.md](installation.md) | Full installation and setup, including the swap script |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (white screen, error 1114, etc.) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured performance on memory-constrained Macs |
