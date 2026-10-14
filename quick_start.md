# Quick Start Guide

Get **Arknights: Endfield** running on your Apple Silicon Mac in the shortest time possible. This guide covers the two supported paths: the **automated Patcher.app** (recommended for most users) and the **manual build** (for advanced users who want full control).

---

## 🎯 Choose Your Path

| Path | Best For | Time | Difficulty |
|------|----------|------|------------|
| **[Patcher.app](#method-1-patcherapp---recommended)** | Most users, first-time setup | 5–15 min | ⭐ Easy |
| **[Manual Build](#method-2-manual-build--installation)** | Developers, auditors, CI/CD | 20–60 min | ⭐⭐⭐ Advanced |

> **⚠️ Before you start:** This project patches CrossOver's Wine to work with Endfield's anti-cheat. You must **own a licensed copy of CrossOver 26.3** and the **game itself**. Running in an unsupported configuration may violate the game's Terms of Service — see the [README](../README.md#scope--ethics) for details.

---

## ✅ Prerequisites (Both Methods)

| Requirement | Details |
|-------------|---------|
| **Hardware** | Apple Silicon Mac (M1/M2/M3/M4 series) — **Intel Macs not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 26.5 & 27.0 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **Version 26.3 exactly** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Game** | Arknights: Endfield (installed via Gryphline launcher) |
| **GPTK 4** | **Highly recommended** — see [Graphics & Performance](graphics-performance.md#installing-gptk4-optional) |

> **MacBook Air users:** This workload requires active cooling. MacBook Airs will thermal-throttle severely. Use a MacBook Pro, Mac Studio, or Mac mini.

---

## 🚀 Method 1: Patcher.app — Recommended

The **FineWine Patcher.app** is a notarized macOS application that automates the entire process: it copies your CrossOver install, swaps in the patched Wine modules, optionally installs GPTK 4, and re-seals the bundle.

### Step 1: Download the Latest Release

1. Go to the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest `FineWine_Patcher.app.zip`
3. Unzip and place `FineWine Patcher.app` in your `/Applications` folder (or anywhere you prefer)

### Step 2: (Optional) Prepare GPTK 4 for Best Performance

> **GPTK 4 is highly recommended** — it delivers ~120 FPS at max settings and ~50% less RAM usage (8–12 GB vs 16 GB).

1. Download **"Evaluation environment for Windows games 4.x"** from [Apple Developer Downloads](https://developer.apple.com/download/all/?q=game%20porting%20toolkit) (free Apple ID required)
2. Mount the `.dmg` — it will appear under `/Volumes/`
3. Note the volume name (e.g., `Game Porting Toolkit 4.0`)

### Step 3: Run the Patcher

1. Launch **FineWine Patcher.app**
2. It will auto-detect `/Applications/CrossOver.app` (v26.3 required)
3. **Optional:** Click "Select GPTK DMG" and choose the mounted GPTK 4 volume
4. Click **Patch** — the app will:
  - Create a copy: `/Applications/CrossOver_Endfield_Patch.app`
  - Swap in the 3 patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
  - Install GPTK 4's D3DMetal (if selected)
  - Re-seal the bundle with an ad-hoc signature
5. Wait for "✅ Patching complete"

### Step 4: Create the Bottle & Install the Game

```bash

# The patcher creates a helper script — run it once:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxbottle --create --name "Arknights Endfield" --arch win64 --template win11
```javascript

Then install the game via the GUI:

1. Open **CrossOver_Endfield_Patch.app** (NOT the stock CrossOver)
2. Select bottle **"Arknights Endfield"**
3. Click **Install a Windows Application**
4. Choose **"GRYPHLINK"** (or browse to the downloaded `GRYPHLINK_<version>.exe`)
5. Complete the launcher install, log in, and let it download the game

### Step 5: Launch the Game

1. In **CrossOver_Endfield_Patch.app**, select the **Arknights Endfield** bottle
2. Double-click **GRYPHLINK**
3. In the launcher, click the **dropdown next to "Start" → "Launch with DirectX 11"**
  - This passes `-force-d3d11` (required — Vulkan/DX12 don't work well)
4. Log in and play!

> **⚠️ Do NOT enable NVIDIA DLSS** in-game — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

---

## 🔧 Method 2: Manual Build & Installation

For users who want to build from source, audit every step, or integrate into CI/CD.

### 1. Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 2. Build the Patched Wine (~20–60 min)

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

**Or step-by-step for debugging:**

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only configure under Rosetta
./scripts/build-wine.sh build      # Compile (make -j)
```bash

> **Note:** This builds a **minimal 64-bit-only Wine** — no `win32on64`, no custom Clang needed. Endfield is 64-bit only.

### 3. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
- Copies `/Applications/CrossOver.app` → `/Applications/CrossOver_Endfield_Patch.app`
- Swaps in the 3 patched modules
- Adds the required `LC_RPATH` to `ntdll.so` for D3DMetal loading
- Re-seals the bundle with ad-hoc signature
- Verifies the signature passes `codesign --verify --deep --strict`

**With GPTK 4 (recommended):**

```bash
GPTK_DIR="/Volumes/Game Porting Toolkit 4.0/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### 4. Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates a **Windows 11 64-bit** bottle named `"Arknights Endfield"` with:
- `CX_GRAPHICS_BACKEND=dxmt` (DXMT backend)
- `DXMT_ENABLE_NVEXT=1` (DLSS/MetalFX)
- `WINEMSYNC=1` (MSync)

### 5. Install the Gryphline Launcher

```bash

# Option A: Via CrossOver GUI (recommended)

open /Applications/CrossOver_Endfield_Patch.app

# → Select bottle → Install Application → GRYPHLINK installer

# Option B: Command line

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash

### 6. Launch the Game

```bash

# Easy launcher script (handles cleanup, args, logging)

./scripts/launch-endfield.sh

# Or direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## 🎮 First Launch Checklist

After launching, verify these settings in-game:

| Setting | Recommended Value | Why |
|---------|-------------------|-----|
| **Graphics API** | DirectX 11 (via launcher dropdown) | Vulkan/DX12 broken on CrossOver 26.3 |
| **Upscaling** | TAAU or AMD FSR3 | **DLSS causes black screen** |
| **Resolution** | 1080p or 70–80% render scale | Reduces VRAM pressure on unified memory |
| **V-Sync** | Off (with 120 FPS cap) | Smoother frame pacing |
| **High Resolution Mode** | **OFF** (bottle Advanced Settings) | Causes white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |

---

## 🐛 Common First-Run Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` (it re-seals) |
| **White/blank screen** | Game reset to Vulkan/DX12 after update | Use launcher's **"Launch with DirectX 11"** |
| **ACE "driver error 13"** | Patched modules not loading | Verify you launched **CrossOver_Endfield_Patch.app**, not stock CrossOver |
| **Game won't start from Spotlight/Launchpad** | Stub signatures invalid | Always start from **CrossOver_Endfield_Patch.app** window |
| **Freeze with sound on 16 GB Mac** | Memory pressure | Close browsers/Discord; see [16 GB Guide](14-performance-on-16gb-macs.md) |

> **Debug logging:** Run `DEBUG=light ./scripts/launch-endfield.sh` for Wine errors only, or `DEBUG=1` for full CrossOver log.

---

## 📚 Next Steps & Deeper Docs

| Topic | Document |
|-------|----------|
| Full installation details, manual steps, bottle config | [installation.md](installation.md) |
| Graphics backends (DXMT/D3DMetal/DXVK), GPTK 4 install | [graphics-performance.md](graphics-performance.md) |
| Troubleshooting common failures | [troubleshooting.md](troubleshooting.md) |
| Performance on 16 GB Macs, memory-pressure freeze | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Technical architecture (Rosetta fixes, ACE patches, DXMT) | [technical.md](technical.md) |
| All scripts reference | [scripts/README.md](../scripts/README.md) |

---

## 🆘 Need Help?

1. **Check [troubleshooting.md](troubleshooting.md)** — covers 90% of issues
2. **Capture a failure log:**
   ```bash
   ./scripts/01-capture-failure.sh

# Logs saved to ~/endfield-debug/<timestamp>/

```bash
3. **Open an issue** on GitHub with the log attached

---

## ⚡ TL;DR — One-Line Summary

```bash

# Fastest path (if you have CrossOver 26.3 installed):

# 1. Download FineWine Patcher.app from Releases

# 2. (Optional) Mount GPTK 4 DMG

# 3. Run Patcher → creates CrossOver_Endfield_Patch.app

# 4. Open it → create "Arknights Endfield" bottle → install GRYPHLINK

# 5. Launch via launcher's "Launch with DirectX 11"

# 6. Play at 120 FPS on M4 Pro (GPTK 4 + DXMT + -force-d3d11)

```text

---

*Last updated: 2026-09-23 | Tested on M4 Pro / macOS 27.0 / CrossOver 26.3*
