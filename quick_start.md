# Quick Start Guide

Get **Arknights: Endfield** running on your Apple Silicon Mac in 4 steps.

---

## 🎯 What You'll Need

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M1/M2/M3/M4 series) — **Intel Macs not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 26.5 & 27.0 |
| **Rosetta 2** | Required — `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk/Time** | ~5 GB, ~20–60 min build |

> ⚠️ **MacBook Air is not recommended** — no active cooling causes severe thermal throttling. Use MacBook Pro, Mac Studio, or Mac mini.

---

## 🚀 Option A: Use the Patcher App (Easiest)

1. Download the latest **FineWine Patcher.app** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. (Optional) Mount Apple's *"Evaluation environment for Windows games …"* DMG first if you want GPTK4/D3DMetal 4
3. Run the patcher — it creates `/Applications/CrossOver_Endfield_Patch.app`
4. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver), create the bottle, install the game, and play

---

## 🛠️ Option B: Manual Build & Install

### 1. Clone & Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

**Or step-by-step:**

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build (under Rosetta)
./scripts/build-wine.sh build      # Compile (10–60 min depending on cores)
```bash

### 2. Deploy Into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This creates `/Applications/CrossOver_Endfield_Patch.app` with:
- Patched `ntdll.so` (Rosetta fixes + QPC timing)
- Patched `kernel32.dll` (KiUser*Dispatcher int3 spoof)
- Patched `ntoskrnl.exe` (17 kernel backports)
- Optional: GPTK4 D3DMetal if you set `GPTK_DIR`

### 3. Create the Game Bottle

```bash
./scripts/create-bottle.sh
```javascript

Creates **"Arknights Endfield"** bottle (Win11 64-bit, D3DMetal + DLSS + MSync).

Then install the **Gryphline launcher**:
- Download from [endfield.gryphline.com](https://endfield.gryphline.com)
- In CrossOver_Endfield_Patch.app → **Arknights Endfield** bottle → *Install Application into Bottle*
- Log in and let the launcher download the game

### 4. Launch the Game

**From the Gryphline launcher (recommended):**
1. Open **CrossOver_Endfield_Patch.app** (not stock CrossOver)
2. Select **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Click **dropdown next to Start → "Launch with DirectX 11"**

**Or direct launch:**
```bash
./scripts/launch-endfield.sh

# Or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## 🎮 Critical: Use DirectX 11

**Endfield defaults to Vulkan/DX12 — neither works well on CrossOver 26.3.**

| Renderer | Status |
|----------|--------|
| **DirectX 11** ✅ | Works via D3DMetal — use "Launch with DirectX 11" or `-force-d3d11` |
| DirectX 12 ❌ | `vkd3d` can't compile game's DXIL shaders → white screen |
| Vulkan ⚠️ | Experimental — needs newer MoltenVK, black screen on settings change |

> A game update can reset the renderer to Vulkan/DX12. If you get a white screen, re-select **DirectX 11** in the launcher.

---

## 🔧 Debug Logging

```bash

# Light (errors only — fine for playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full (heavy — for bug reports)

DEBUG=1 ./scripts/launch-endfield.sh
```html

Logs written to `~/endfield-debug/<timestamp>/`.

---

## 📚 Next Steps

| Topic | Document |
|-------|----------|
| Full requirements & manual deployment | [installation.md](installation.md) |
| Graphics backends, GPTK4, performance tuning | [graphics-performance.md](graphics-performance.md) |
| Common issues & fixes | [troubleshooting.md](troubleshooting.md) |
| 16 GB Mac performance guide | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Technical deep dive | [technical.md](technical.md) |

---

## ⚡ TL;DR Cheat Sheet

```bash

# 1. Prereqs

softwareupdate --install-rosetta --agree-to-license
xcode-select --install
brew install bison mingw-w64 meson pkg-config

# 2. Build

git clone <url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 3. Deploy

./scripts/swap-into-crossover.sh

# 4. Bottle + Game

./scripts/create-bottle.sh

# → Install Gryphline launcher via CrossOver GUI

# 5. Play

open /Applications/CrossOver_Endfield_Patch.app

# → Launch with DirectX 11

```text

---

## ❓ Quick FAQ

**Q: "CrossOver.app is version X, expected 26.3"**  
A: Install CrossOver 26.3 exactly — the patched modules must match the Wine ABI.

**Q: "CrossOver_Endfield_Patch is damaged"**  
A: Click **Cancel**, then re-run `./scripts/swap-into-crossover.sh` (it re-seals the bundle).

**Q: White/blank screen after game update**  
A: Game reset renderer to Vulkan/DX12. Use **Launch with DirectX 11** in the launcher dropdown.

**Q: Error 1114 / "unityplayer.dll missing or corrupt"**  
A: You likely overwrote D3D DLLs with GPTK copies. Restore stock CrossOver DLLs and launch via the Gryphline launcher.

**Q: Game freezes, sound keeps playing (16 GB Mac)**  
A: Memory pressure freeze. Quit background apps, force-quit game, relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## 📜 License & Ethics

- **Scripts & docs:** MIT
- **Patches:** LGPL-2.1-or-later (Wine's license)
- **This repo does NOT include:** CrossOver, Wine, GPTK, or the game — you provide your own licensed copies
- **No anti-cheat bypass** — patches adjust the environment so ACE runs unmodified
- **Running unsupported configs may violate ToS** — risk is yours

See [LICENSE](../LICENSE) and [README](../README.md#license) for details.

---

*Last updated: 2026-09-23 | Tested on M4 Pro (24 GB), M3, M4 (16 GB) | CrossOver 26.3 | macOS 27.0/26.5*
