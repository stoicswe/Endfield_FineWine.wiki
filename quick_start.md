# Quick Start Guide

Get **Arknights: Endfield** running on your Apple Silicon Mac in the shortest time possible. This guide covers the two supported paths: the **FineWine Patcher.app** (recommended for most users) and the **manual build** (for advanced users who want full control).

---

## 🎯 Choose Your Path

| Method | Best For | Time | Requirements |
|--------|----------|------|--------------|
| **[FineWine Patcher.app](#method-1-finewine-patcherapp-recommended)** | Most users — no Terminal, no Xcode, no build | ~5 min | CrossOver 26.3 installed, macOS 15+ |
| **[Manual Build](#method-2-manual-build-advanced)** | Developers, auditors, CI/CD, custom patches | 20–60 min | Xcode CLT, Homebrew, 5 GB disk |

> **⚠️ Hardware requirement:** Apple Silicon (M-series) Mac with **active cooling** (MacBook Pro, Mac Studio, Mac mini). MacBook Air is **not supported** — sustained Rosetta 2 translation causes thermal throttling.

---

## Method 1: FineWine Patcher.app (Recommended)

The Patcher is a notarized macOS app that downloads the latest patched Wine modules, swaps them into a copy of your CrossOver install, optionally installs Apple's GPTK4/D3DMetal, and creates a double-clickable launcher.

### Prerequisites

1. **CrossOver 26.3** — licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)
2. **macOS 15 (Sequoia) or newer** — tested on 26.5 and 27.0
3. **Rosetta 2** — `softwareupdate --install-rosetta --agree-to-license`

### Step-by-Step

#### 1. Download the Patcher

Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and download the latest **`FineWine Patcher.app.zip`**. Unzip it (double-click).

#### 2. (Optional) Prepare GPTK4 for Best Performance

For the highest frame rates (120 FPS on M4 Pro), install Apple's **Game Porting Toolkit 4**:

1. Download **"Evaluation environment for Windows games 4.x"** from [Apple Developer Downloads](https://developer.apple.com/download/all/?q=game%20porting%20toolkit) (free Apple ID required).
2. Mount the `.dmg` — it will appear under `/Volumes/`.
3. The Patcher will detect it automatically, or you can point it at the `redist/lib/external` folder inside the mounted volume.

> **Note:** GPTK4 is **optional** when using the DXMT backend (`CX_GRAPHICS_BACKEND=dxmt`), which is the recommended path. GPTK4 only upgrades the separate D3DMetal backend.

#### 3. Run the Patcher

1. Open **`FineWine Patcher.app`** (right-click → Open if Gatekeeper complains).
2. Drag your **`CrossOver.app`** (from `/Applications`) into the drop zone.
3. If you mounted the GPTK4 DMG, the "GPTK4 / D3DMetal" checkbox will enable — check it.
4. Click **Patch**. The app will:
  - Copy CrossOver to a staging area
  - Swap in the 3 patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
  - Install GPTK4's D3DMetal (if selected)
  - Re-seal the bundle with an ad-hoc signature
  - Create **`CrossOver_Endfield_Patch.app`** in `/Applications`
  - Create **`Arknights Endfield.app`** next to it (double-clickable launcher)

#### 4. Create the Bottle & Install the Game

The Patcher can create the bottle for you, or you can run the script:

```bash

# From the repo root (if you cloned it) or use the Patcher's "Create Bottle" button

./scripts/create-bottle.sh
```bash

This creates a **Windows 11 64-bit** bottle named `"Arknights Endfield"` with:
- Graphics backend: **D3DMetal** (or DXMT if you prefer)
- DLSS (MetalFX): **Enabled**
- MSync: **Enabled**

Then install the game:
1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver_Endfield_Patch.app → **Arknights Endfield** bottle → **Install Application into Bottle**
3. Select the downloaded `GRYPHLINK_<version>.exe`
4. Log in and let the launcher download the game

#### 5. Play!

**Double-click `Arknights Endfield.app`** (in `/Applications` next to the patched CrossOver).

This launches the **Gryphline launcher** via the direct `wine --cx-app` path — the CrossOver GUI's *Start* button crashes the launcher's Chromium renderer ([details](project-information/15-launcher-qtwebengine-crash.md)).

> **To start the game directly** (bypassing the launcher, once installed):
> ```bash
> ./scripts/launch-endfield.sh
> ```
> This adds `-force-d3d11` and handles wineserver cleanup.

---

## Method 2: Manual Build (Advanced)

Build the patched Wine from source and deploy it yourself. Full auditable steps.

### Prerequisites

| Requirement | Command / Link |
|-------------|----------------|
| Apple Silicon Mac | M-series only |
| macOS 15+ | Sequoia or newer |
| Rosetta 2 | `softwareupdate --install-rosetta --agree-to-license` |
| CrossOver 26.3 | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Xcode Command Line Tools | `xcode-select --install` |
| Homebrew (Apple Silicon) | [brew.sh](https://brew.sh) |
| ~5 GB free disk | Build tree + artifacts |
| Licensed game copy | Via Gryphline launcher |

### 1. Clone & Build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

**Or step-by-step** (useful for debugging):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j (10–20 min on M4 Pro)
```bash

> **Why 64-bit only?** Endfield is 64-bit only — no `win32on64` / `cx-llvm` needed. This uses the standard toolchain (Apple clang + mingw-w64), sidestepping the unavailable patched CrossOver clang.

### 2. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This:
- Copies `/Applications/CrossOver.app` → `/Applications/CrossOver_Endfield_Patch.app`
- Swaps in the 3 patched modules
- Adds `@loader_path/../../../lib64` rpath to `ntdll.so` (critical for D3DMetal)
- Re-seals the bundle ad-hoc (preserves CodeWeavers entitlements)
- Creates `Arknights Endfield.app` launcher

**With GPTK4** (if you have the DMG mounted):
```bash
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### 3. Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

Creates `"Arknights Endfield"` bottle (Win11 64-bit, D3DMetal + DLSS + MSync).

**Re-apply to existing bottle** (e.g., after changing backend):
```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

**Disable MSync** (if launcher crashes with leftover processes):
```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### 4. Install the Game

```bash

# Download GRYPHLINK installer from endfield.gryphline.com first

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash

Or use the CrossOver GUI: **Arknights Endfield** bottle → **Install Application into Bottle**.

### 5. Launch

```bash

# Via the generated launcher app (opens Gryphline launcher)

open /Applications/Arknights\ Endfield.app

# Or direct game launch (with -force-d3d11)

./scripts/launch-endfield.sh
```text

---

## 🎮 Graphics Backend: Critical Setting

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan/DX12, which fail under CrossOver 26.3.

| Method | How to Enable DX11 |
|--------|-------------------|
| **Gryphline Launcher** | Dropdown next to **Start** → **Launch with DirectX 11** |
| **Direct Launch** | `./scripts/launch-endfield.sh` (adds `-force-d3d11` automatically) |
| **Manual wine** | Add `-force-d3d11` to the Endfield.exe command line |

> **⚠️ Do NOT enable NVIDIA DLSS** in-game — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.

### Recommended Backend: DXMT

```bash

# In bottle's cxbottle.conf or via CrossOver GUI → Advanced Settings → Graphics

CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1   # enables DLSS/MetalFX toggle in DXMT
```text

DXMT is a **direct D3D11→Metal** translator — thinner than D3DMetal, ~50% less RAM, 120 FPS on M4 Pro.

---

## 🔧 Debug Logging

When something goes wrong, capture a log:

```bash

# Light (errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom Wine channels (for bug reports)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+ntoskrnl,+module,+loaddll,+seh" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

Logs write to `~/endfield-debug/<timestamp>/cxlog.txt`.

---

## 📋 Quick Checklist

- [ ] CrossOver 26.3 installed and licensed
- [ ] Rosetta 2 installed
- [ ] Patcher run **or** manual build + swap complete
- [ ] `CrossOver_Endfield_Patch.app` in `/Applications` (verifies with `codesign --verify --deep --strict`)
- [ ] `Arknights Endfield.app` launcher created next to it
- [ ] Bottle `"Arknights Endfield"` created (Win11 64-bit)
- [ ] Gryphline launcher installed into the bottle
- [ ] Game downloaded via launcher
- [ ] **DX11 mode enabled** (launcher dropdown or `-force-d3d11`)
- [ ] Backend set to **DXMT** (or D3DMetal)
- [ ] **NVIDIA DLSS disabled** in-game (use TAAU/FSR3)
- [ ] Background apps closed (browser, Discord, etc.) — RAM is the bottleneck

---

## 🆘 Common First-Run Issues

| Symptom | Fix |
|---------|-----|
| `"CrossOver.app is version X, expected 26.3"` | Install CrossOver 26.3 exactly |
| `"CrossOver_Endfield_Patch is damaged"` | Click **Cancel**, re-run `swap-into-crossover.sh` (re-seals) |
| White/blank screen | Game reset to Vulkan/DX12 → enable **Launch with DirectX 11** |
| Launcher opens then closes | Use `Arknights Endfield.app` (direct wine path), not CrossOver's Start button |
| `ACE "driver error 13"` | Patched modules not loading → verify swap paths, launch patched app |
| `unityplayer.dll` error 1114 | Restored D3D DLLs overwritten → restore from stock CrossOver, don't swap `apple_gptk` DLLs manually |

Full troubleshooting: **[troubleshooting.md](troubleshooting.md)**

---

## 📚 Related Documentation

| Document | Purpose |
|----------|---------|
| [installation.md](installation.md) | Full requirements, manual deploy, bottle setup, launch options |
| [graphics-performance.md](graphics-performance.md) | Backend comparison, GPTK4, upscaling, VRAM tuning |
| [troubleshooting.md](troubleshooting.md) | All known failures and fixes |
| [performance.md](performance.md) | Per-chip FPS targets, thermals, 16 GB Mac guide |
| [technical.md](technical.md) | Architecture deep-dive: Rosetta fixes, ACE patches, module swap |
| [scripts/README.md](../scripts/README.md) | Every script reference (build, swap, bottle, launch, capture) |

---

## ⚖️ Legal & Ethics Reminder

> This project provides **compatibility patches** for CrossOver's Wine (LGPL-2.1-or-later). It does **not** contain or redistribute CrossOver, Wine, Apple's GPTK, or the game. You must own licensed copies of each.
>
> Running the game in an unsupported configuration may violate its Terms of Service — that risk is yours. See [LICENSE](../LICENSE) and the [README](../README.md#scope--ethics) for the full statement.

---

## 🎉 You're Ready

Once the launcher opens via `Arknights Endfield.app`, log in, let the game download, select **Launch with DirectX 11**, and enjoy Arknights: Endfield on your Mac!

**Questions?** Check [troubleshooting.md](troubleshooting.md) first, then open an issue with a capture from `scripts/01-capture-failure.sh`.
