# Quick Start Guide

Get **Arknights: Endfield** running on your Apple Silicon Mac in minutes. This guide covers the two installation paths: the **automated Patcher.app** (recommended for most users) and the **manual build** (for advanced users who want full control).

---

## 🎯 Choose Your Path

| Method | Best For | Time | Difficulty |
|--------|----------|------|------------|
| **[Patcher.app](#method-1-patcherapp---recommended)** | Most users, first-time setup | 5–10 min | ⭐ Easy |
| **[Manual Build](#method-2-manual-build---advanced)** | Developers, auditors, custom patches | 20–60 min | ⭐⭐⭐ Advanced |

---

## ✅ Prerequisites (Both Methods)

Before you begin, ensure you have:

| Requirement | Details |
|-------------|---------|
| **Hardware** | Apple Silicon Mac (M1/M2/M3/M4 series) — **Intel Macs not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 26.5, 27.0 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **Version 26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Game License** | Own Arknights: Endfield via Gryphline |
| **Disk Space** | ~5 GB for build artifacts (manual method only) |

> ⚠️ **MacBook Air is not recommended** — no active cooling leads to severe thermal throttling. Use MacBook Pro, Mac Studio, or Mac mini.

---

## 🚀 Method 1: Patcher.app — Recommended

The **FineWine Patcher.app** is a drag-and-drop GUI that handles everything: downloading the patched Wine, swapping it into CrossOver, code-signing, and creating a launchable app.

### Step 1: Download the Latest Release

1. Go to the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest **`FineWine Patcher.app.zip`**
3. Also download **`Arknights.Endfield.app.zip`** (the launcher alias)

### Step 2: Run the Patcher

```bash

# Unzip and launch

unzip "FineWine Patcher.app.zip"
open "FineWine Patcher.app"
```text

The Patcher will:
1. ✅ Detect your CrossOver 26.3 installation
2. ✅ Build/download the patched Wine modules
3. ✅ Create **`CrossOver_Endfield_Patch.app`** in `/Applications`
4. ✅ Create **`Arknights Endfield.app`** next to it (double-clickable launcher)
5. ✅ Optionally install **GPTK4/D3DMetal** if you mount the Apple DMG first

### Step 3: Install the Game

1. Double-click **`Arknights Endfield.app`** — this opens the **Gryphline launcher** via the direct Wine path (bypasses a QtWebEngine crash in the CrossOver GUI)
2. Log in and let the launcher download the game
3. In the launcher, click the dropdown next to **Start** → select **"Launch with DirectX 11"** (or the game will default to Vulkan/DX12 which don't work well)

> 💡 **Why the alias?** The Gryphline launcher's Chromium renderer crashes when started from CrossOver's **Start** button, but stays up via the direct `wine --cx-app` path. The alias uses this working path.

### Step 4: Play!

Once installed, you can:
- **Via launcher:** Use `Arknights Endfield.app` → "Launch with DirectX 11"
- **Direct launch (faster):** Run `./scripts/launch-endfield.sh` (skips launcher, adds `-force-d3d11`)

---

## 🔧 Method 2: Manual Build — Advanced

For users who want to audit every step, customize patches, or contribute.

### 1. Clone & Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

**Or step-by-step:**
```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build (under Rosetta)
./scripts/build-wine.sh build      # Compile (10–60 min depending on CPU)
```bash

### 2. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This:
- Copies `/Applications/CrossOver.app` → `/Applications/CrossOver_Endfield_Patch.app`
- Swaps in 3 patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- Injects `@loader_path/../../../lib64` rpath into `ntdll.so` (critical for D3DMetal)
- Re-seals the bundle with ad-hoc signature
- Creates `Arknights Endfield.app` launcher alias

> 💡 **Optional GPTK4:** Mount Apple's "Evaluation environment for Windows games" DMG first, then run:
> ```bash
> GPTK_DIR="/Volumes/<GPTK>/redist/lib/external" ./scripts/swap-into-crossover.sh
> ```

### 3. Create the Bottle & Install Game

```bash
./scripts/create-bottle.sh
```bash

Creates bottle **"Arknights Endfield"** (Windows 11 64-bit, D3DMetal + DLSS + MSync).

Then install the Gryphline launcher:
1. Download Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver_Endfield_Patch.app: **Bottle → Install Application** → select the `.exe`
3. Log in and download the game

### 4. Launch

```bash

# Via launcher alias (double-click or):

open /Applications/Arknights\ Endfield.app

# Or direct game launch (with -force-d3d11):

./scripts/launch-endfield.sh
```text

---

## 🎮 Graphics Settings Quick Reference

| Setting | Recommendation | Why |
|---------|---------------|-----|
| **Renderer** | **DirectX 11** (`-force-d3d11`) | Vulkan/DX12 fail or need newer MoltenVK |
| **Backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Best FPS, lowest RAM (8–12 GB vs 16 GB) |
| **Upscaling** | **TAAU** or **AMD FSR3** | Stock DXMT 0.80 has DLSS bug (black screen) |
| **MSync** | **Enabled** | Reduces stutter |
| **High Resolution Mode** | **OFF** | Causes white screen |

> 📖 **Full graphics guide:** [graphics-performance.md](graphics-performance.md)

---

## 🐛 Common Issues & Quick Fixes

| Problem | Solution |
|---------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 exactly |
| **"CrossOver_Endfield_Patch is damaged"** | Click **Cancel**, re-run `swap-into-crossover.sh` (re-seals bundle) |
| **Launcher opens then immediately closes** | Use `Arknights Endfield.app` alias, not CrossOver's Start button |
| **White/blank screen after game update** | Game reset to Vulkan/DX12 → use "Launch with DirectX 11" in launcher |
| **DLSS = black screen** | Use TAAU or FSR3 (stock DXMT bug); see [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds) |
| **Game freezes, sound continues (16 GB Mac)** | Memory pressure freeze — close background apps, see [16 GB guide](14-performance-on-16gb-macs.md) |
| **Two game instances running** | Quit both, start only one (they fight over files) |

> 📖 **Full troubleshooting:** [troubleshooting.md](troubleshooting.md)

---

## 📚 Next Steps & Deep Dives

| Topic | Document |
|-------|----------|
| **Full installation details** | [installation.md](installation.md) |
| **Graphics backends & GPTK4** | [graphics-performance.md](graphics-performance.md) |
| **Performance tuning (per chip)** | [performance.md](performance.md) |
| **16 GB Mac optimization** | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **Technical architecture** | [technical.md](technical.md) |
| **Debug logging** | [installation.md#debug-logging](installation.md#debug-logging) |
| **Mod injection (EFMI/XXMI)** | [mod-injection/README.md](../mod-injection/README.md) |

---

## ⚠️ Important Notes

- **This is compatibility work** — same category as Valve's Proton on Linux. No in-game advantage, no modified game logic, no DRM circumvention.
- **Running in unsupported config may violate ToS** — that risk is yours (see [LICENSE](../LICENSE)).
- **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
- **You must own** CrossOver, the game, and optionally GPTK4 — this project provides only patches and scripts.

---

## 🆘 Need Help?

1. Check [troubleshooting.md](troubleshooting.md) for common fixes
2. Capture a debug log: `DEBUG=1 ./scripts/launch-endfield.sh`
3. Open an issue on [GitHub](https://github.com/stoicswe/Endfield_FineWine/issues) with the log

---

*Last updated: 2026-09-23 | Tested on M4 Pro (24 GB), M3 (24 GB), M4 (16 GB) | CrossOver 26.3 | macOS 27.0*
