# Running the Game

> **Endfield_FineWine** — Run **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine build. This page is the **Getting Started** entry point for actually launching and playing the game once your patched environment is ready.

If you have not yet built and deployed the patched Wine, start with **[Installation & setup](installation.md)**. This page assumes you have a working `/Applications/CrossOver_Endfield_Patch.app` and an `Arknights Endfield` bottle.

---

## 1. Overview

There are two supported ways to start the game:

| Method | What it opens | Best for |
|--------|---------------|----------|
| **`Arknights Endfield.app`** (double-clickable alias) | The **Gryphline launcher** (`Launcher.exe`) via the direct Wine path | Installing, updating, and launching through the official launcher |
| **`scripts/launch-endfield.sh`** | `Endfield.exe` directly with `-force-d3d11` | Skipping the launcher once the game is installed |

> **Do not** use the CrossOver GUI bottle **Start** button to launch the Gryphline launcher. The launcher's Chromium/QtWebEngine renderer crashes on that path ([docs/15](project-information/15-launcher-qtwebengine-crash.md)). Use the double-clickable alias or the direct launch script instead.

---

## 2. Prerequisites

Before running, confirm the following:

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Patched app** | `/Applications/CrossOver_Endfield_Patch.app` (built via `scripts/swap-into-crossover.sh`) |
| **Bottle** | `Arknights Endfield` (Windows 11 64-bit, created via `scripts/create-bottle.sh`) |
| **Game** | Licensed Arknights: Endfield, installed via the Gryphline launcher into the bottle |

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling. Sustained Rosetta 2 translation causes severe thermal throttling, stuttering, and freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

---

## 3. Method 1 — Using the Patcher App (Recommended)

The easiest path is the **FineWine Patcher.app**, available from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### What ships in releases

Releases (and nightlies) include:

1. **The patcher** — builds and deploys the patched Wine modules into a copy of CrossOver.
2. **`Arknights.Endfield.app.zip`** — a double-clickable launcher alias. Drop it next to the patched app (`/Applications` by default) and double-click to open the Gryphline launcher.

### Optional: GPTK4 / D3DMetal

The patcher can install Apple's **Game Porting Toolkit 4 (GPTK4)** D3DMetal libraries if you mount the *"Evaluation environment for Windows games …"* DMG first. GPTK4 is **never bundled or redistributed** — the patcher only reads from the DMG you supply.

- **DXMT path:** GPTK4 is **not required**. DXMT has its own D3D11→Metal implementation.
- **D3DMetal path:** GPTK4 upgrades the separate D3DMetal backend (DirectX 12 → Metal 4).

### Steps

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Extract `FineWine Patcher.app` and `Arknights.Endfield.app.zip`.
3. Place `Arknights Endfield.app` next to `/Applications/CrossOver_Endfield_Patch.app`.
4. Double-click **`FineWine Patcher.app`** to build/deploy (or skip if already deployed).
5. Double-click **`Arknights Endfield.app`** to open the Gryphline launcher.
6. Log in, install/update the game, and click **Launch with DirectX 11** (dropdown next to Start).

---

## 4. Method 2 — Manual Build and Installation

If you prefer full control (or are contributing), use the shell scripts.

### Step 1 — Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One-shot: deps → fetch → apply patches → configure → build (~20–60 min)

./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

### Step 2 — Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This:
- Copies `/Applications/CrossOver.app` to a staging folder
- Swaps in the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- Optionally installs GPTK4 D3DMetal if `GPTK_DIR` is set
- Re-seals the bundle with an ad-hoc signature
- Outputs `/Applications/CrossOver_Endfield_Patch.app`
- Creates the double-clickable **`Arknights Endfield.app`** beside it

### Step 3 — Create the bottle and install the game

```bash
./scripts/create-bottle.sh
```bash

This creates the `Arknights Endfield` bottle (Win11 64-bit, D3DMetal + DLSS + MSync).

Then install the Gryphline launcher:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. In CrossOver: **Arknights Endfield** → *Install Application into Bottle*.
3. Or via CLI:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
4. Log in and let the launcher download the game.

Full details: **[Installation & setup](installation.md)**.

---

## 5. Launching the Game

### Option A — Via the Gryphline launcher (recommended for first run)

Double-click **`Arknights Endfield.app`** (created next to the patched app by the installer/Patcher).

This opens `Launcher.exe` through the **direct** `wine --cx-app` path, which keeps the Chromium renderer alive. From the launcher:

1. Log in to your Gryphline account.
2. Install or update Arknights: Endfield.
3. Click the dropdown next to **Start** and select **Launch with DirectX 11** (passes `-force-d3d11`).
4. Click **Start**.

> **Why the direct path?** The CrossOver GUI's bottle **Start** button crashes the launcher's QtWebEngine renderer. The direct path avoids this entirely ([docs/15](project-information/15-launcher-qtwebengine-crash.md)).

### Option B — Direct game launch (skip the launcher)

Once the game is installed, you can bypass the launcher entirely:

```bash

# Recommended wrapper script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# With light debug logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# With full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

Or invoke Wine directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Re-pointing the alias to the game

To make `Arknights Endfield.app` launch `Endfield.exe` directly instead of the launcher:

```bash
./scripts/make-launcher-app.sh \
  --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  --gfxargs "-force-d3d11"
```bash

---

## 6. Graphics Configuration

Endfield defaults to **Vulkan/DirectX 12**, which do not render correctly under CrossOver 26.3. You **must** run in **DirectX 11**.

### Required settings

| Setting | Value | Notes |
|---------|-------|-------|
| Game renderer | **DirectX 11** | Use launcher dropdown **Launch with DirectX 11**, or `-force-d3d11` |
| CrossOver backend | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Recommended; thinnest D3D11→Metal translation |
| Upscaling | **TAAU** or **AMD FSR3** | On stock DXMT 0.80 (CrossOver 26.3) |
| Upscaling | **DLSS via MetalFX** | Only with DXMT NGX fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) |
| MSync | **Enabled** | Set by `create-bottle.sh` |
| High Resolution Mode | **Off** | Causes white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |

### Backend comparison

| Backend | Flag | 3D Rendering | Performance | Notes |
|---------|------|--------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full | ⭐ Best | **Recommended.** ~120 FPS on M4 Pro Max settings |
| **D3DMetal** | `-force-metal` | ✅ Full | 🔶 Slower | Works, but lower FPS than DXMT |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader stutter; EFMI mods fail |
| **DirectX 12** | N/A | ❌ Broken | N/A | `Cannot load DXIL conversion library` — white screen |

### GPTK4 (optional)

GPTK4 upgrades the separate D3DMetal backend from 3.0 → 4. It is **not loaded by DXMT**, so it does not change DXMT FPS or shader behavior.

To install manually:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

Full details: **[Graphics & performance](graphics-performance.md)**.

---

## 7. Performance Expectations

Tested on an Apple **M4 Pro** (MacBook Pro, 12-core, 24 GB), macOS 27.0, CrossOver 26.3:

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ Not recommended | — |

### Important performance notes

- **CPU + RAM bound, not GPU.** Rosetta 2 JIT translation and Unity IL2CPP single-threaded render dispatch peg at least one core at ~100%.
- **Temperatures:** Expect ~90 °C on actively cooled machines under sustained play. This is normal for Apple Silicon.
- **Swap pressure:** 5–6 GB GPU VRAM competes with system RAM in unified memory. Quit browsers, Discord, and other heavy apps before launching.
- **MacBook Air:** No active cooling → severe thermal throttling. **Do not use.**

Full breakdown: **[Hardware Specs & Real-World Performance](performance.md)** and **[16 GB Mac measurements](14-performance-on-16gb-macs.md)**.

---

## 8. Troubleshooting (Quick Reference)

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| *"CrossOver_Endfield_Patch is damaged"* / exit 137 | Broken bundle code signature | Re-run `./
