# Requirements — Getting Started

This page outlines all the requirements needed to get **Arknights: Endfield** running on Apple Silicon macOS using the Endfield_FineWine patched CrossOver build. Follow the [installation.md](installation.md) guide for step-by-step deployment.

## 🖥️ Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | M1, M2, M3, M4, or later. **Intel-based Macs are not supported.** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and macOS 26.5. Earlier versions may have compatibility issues. |
| **RAM** | 16 GB minimum (24 GB recommended) | Unified memory architecture; game GPU allocations share pool with system RAM. MacBook Air is **off-limits** (no active cooling; expect ~90 °C thermals). |
| **GPU** | Apple Silicon GPU (integrated) | Performance varies by chip: M4 Pro targets ~120 FPS on Max settings; base M-series chips see ~45–60 FPS. |
| **Storage** | ~5 GB for build tree | Build artifacts and Wine source tree. Additional space needed for CrossOver bottle and game files. |

> **⚠️ MacBook Air Warning**: MacBook Air models have **no active cooling fans**. Sustained Rosetta 2 translation under CrossOver generates intense heat, causing severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

## 💻 Software Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **macOS Version** | 15 (Sequoia) or newer | Tested on 27.0 and 26.5. |
| **Rosetta 2** | Required | Install via: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically | A licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped Wine modules must match Wine 11.0 ABI. |
| **Xcode Command Line Tools** | `xcode-select --install` | Required for build dependencies (bison, mingw-w64, etc.). |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) | Provides bison, mingw-w64, meson, pkg-config, and other build tools. |
| **The Game** | Licensed Arknights: Endfield | Installed via the Gryphline launcher into a CrossOver bottle. |
| **Apple Game Porting Toolkit 4 (GPTK4)** | **Highly recommended** (optional) | Upgrades D3DMetal 3.0 → 4.0 for ~120 FPS and ~50% RAM reduction. See [graphics-performance.md](graphics-performance.md). |

## 📦 Build & Deployment Dependencies

### Build Dependencies (Homebrew)

```bash

# Toolchain

brew install bison flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional: DXVK support (for Vulkan backend)

brew install meson glslang
```bash

### Build Environment

- **`arch -x86_64 bash`**: All builds run x86_64 Wine under Rosetta 2 (not native arm64).
- **No `cx-llvm`**: The prebuilt patched clang bottle is unavailable (GabLeRoux issue #51). You must either compile bundled clang/LLVM from the CrossOver source tarball or use the DIY FOSS build path.
- **`win32on64` not needed**: Endfield is 64-bit only; a 64-bit-only Wine builds with the standard toolchain.

### Disk & Time

- **~5 GB** for the build tree
- **Build time**: ~20–60 minutes on a 10-core M4; 1.5–2.5 hours on fewer cores (cold CI runner: ~3 vCPU)
- **Full deployment**: Scripts automate the patch swap, bottle creation, and game installation

## 🔐 Licensing & Ethics

| Item | Status | Notes |
|------|--------|-------|
| **CrossOver** | Licensed required | Brought from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Arknights: Endfield** | Licensed required | Purchase from [endfield.gryphline.com](https://endfield.gryphline.com) or the Gryphline launcher. |
| **Apple Game Porting Toolkit 4** | Evaluation-only | Download from [developer.apple.com/games/game-porting-toolkit/](https://developer.apple.com/games/game-porting-toolkit/). Sign in with Apple ID. **Never redistributed** by this project. |
| **Patches & Scripts** | GNU GPL-3.0-or-later | Original project tooling, scripts, and documentation are GPL-3.0-or-later. See [LICENSE](LICENSE). |
| **Wine patches (dw-proton)** | LGPL-2.1-or-later | Remain under Wine's license; cannot be relicensed by this project. |
| **Ethics** | Compatibility work only | No in-game advantage, no modified game logic, no DRM circumvention. Owning the game is required. Risk of ToS violation exists; see [LICENSE](LICENSE). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. |

## 🛠️ Step-by-Step Prerequisites

### 1. Environment Setup

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Homebrew (if not already)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison flex mingw-w64 pkg-config freetype gnutls molten-vk sdl2

# Install Xcode CLT

xcode-select --install
```yaml

### 2. CrossOver Installation

- Purchase and install **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).
- **Do not launch** the stock CrossOver app yet — the patcher will create a patched copy.

### 3. Game Acquisition

- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
- Log in with your Gryphline account and let the launcher download the game.
- **Keep the launcher handy** — it's needed for installation and updates.

### 4. Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew deps
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

### 5. Deploy into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Or manual (auditable)

# Copy CrossOver, swap 3 modules, re-seal bundle

```bash

### 6. Create Bottle & Install Game

```bash

# Create bottle with patched app

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Install Gryphline launcher into bottle

# Use CrossOver → Arknights Endfield → Install Application into Bottle

# Or via CLI:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

### 7. Run the Game

- Open the patched CrossOver app: `open /Applications/CrossOver_Endfield_Patch.app`
- From the bottle page, choose **Launch with DirectX 11** (dropdown next to Start).
- Or via direct `wine` command (see [installation.md](installation.md#5-run-the-game)).

## 🔍 Troubleshooting Checklist

| Issue | Quick Fix |
|-------|-----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 exactly. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle. |
| **"ACE "driver error 13""** | Verify you launched the *patched* app, not stock CrossOver. |
| **"Clicking bottle launcher opens stock CrossOver"** | Delete stock launchers from `~/Applications/CrossOver/` and re-create from patched app. |
| **"Black screen on start"** | Ensure `-force-d3d11` launch flag is set (via launcher dropdown or `scripts/launch-endfield.sh`). |
| **"DLSS turns scene black"** | Use **TAAU** or **AMD FSR3** on stock DXMT 0.80. DLSS requires the NGX resource-parameter fix. |
| **"Game freezes with sound still playing (16 GB Mac)"** | This is the memory-pressure freeze. Force-quit, free memory, and relaunch. |
| **"Launcher crashes immediately (QtWebEngine)"** | Use direct `wine` path: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of GUI Start button. |

## 📚 Related Documentation

- [installation.md](installation.md) — Full build, deploy, and launch guide
- [graphics-performance.md](graphics-performance.md) — Backend selection, GPTK4 upgrade, DLSS/FSR3
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — Memory-constrained Mac behavior
- [13-working-solution.md](13-working-solution.md) — The complete engineering write-up
- [project-information/references.md](project-information/references.md) — Consolidated source list

## 🆘 Need Help?

- Open an issue on the [Endfield_FineWine GitHub](https://github.com/stoicswe/Endfield_FineWine).
- Check the [CodeWeavers CrossOver compatibility page](https://www.codeweavers.com/compatibility/crossover/arknights-endfield).
- Refer to the [Apple Game Porting Toolkit documentation](https://developer.apple.com/games/game-porting-toolkit/).
- For modding research, see [mod-injection/README.md](../mod-injection/README.md).
