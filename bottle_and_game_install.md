# Endfield_FineWine Installation Guide

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

# Endfield_FineWine — Arknights: Endfield on Apple Silicon

⚠️ These patches for Crossover are provided as-is. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on windows, it is your choice to use this tool and you therefore take on the risks associated with that.

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project aims to provide the necessary compatibility edits needed to bring Arknights: Endfiled to a near-native macOS gaming experience. Patches by the `DW-Proton` project have been used as the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS. This project does **NOT** bypass anticheat, but rather adjusts the crossover env to allow for Endfield's anticheat services to run uninterupted. Additiionally, we aim optimize the translated calls from DX11/Vulkan to Apple's **D3DMetal**.

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible; this repository is the first known working setup, plus the full engineering write-up of how it was found.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Hardware Specs & Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`** with **GPTK4 (highly recommended)**, ~8–12 GB RAM. ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

> [!IMPORTANT]
> **Apple Game Porting Toolkit v4 (GPTK4) is highly recommended.** The 120 FPS benchmark and ~50% RAM reduction (~8–12 GB) were achieved with the GPTK4 patch installed. Running without GPTK4 can cause severe stuttering, lower framerates, and shader translation bottlenecks.
>
> **⚠️ Do NOT enable NVIDIA DLSS** in the graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Quick Start

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

### Manual Build and Installation

#### Dependancies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# GPTK4 installed is highly recommended

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Do NOT use NVIDIA DLSS — use TAAU or FSR3.

```html

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Technical Architecture (Under The Hood)

Curious about how this works under the hood without cluttering up the setup guide? Read **[docs/technical.md](docs/technical.md)** for the full architectural deep dive, including:
- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops.
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics:** DXMT (`-force-d3d11`) → Metal pipeline delivering 120fps at max settings with ~50% less RAM than D3DMetal.
- Complete subsystem research and milestone reports in [docs/](docs/).

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** these are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer. Get CrossOver, GPTK and the game from their own sources, under their own licenses.

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

## Contributing / upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## System Requirements

### Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Processor** | Apple Silicon (M1 or newer) | M4 Pro / M3 Pro / M4 Max |
| **Memory** | 16 GB RAM | 24 GB RAM or more |
| **Storage** | 5 GB free disk space | SSD with ample free space |
| **Graphics** | Integrated Apple GPU | M4 Pro / M3 Pro or better |

> ⚠️ **Intel Macs are NOT supported.** Apple Silicon is required.

### Software Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **macOS** | 15.0 (Sequoia) | 27.0 (Tahoe) or newer |
| **Rosetta 2** | Required | Installed and active |
| **CrossOver** | 26.3 (licensed) | 26.3 or newer |
| **Xcode Command Line Tools** | Required | Latest version |
| **Homebrew** | Required | Latest version |

---

## Installation Methods

### Method 1: Using the Patcher App (Recommended for Most Users)

The easiest way to install Endfield_FineWine is using the pre-built patcher application.

#### Step 1: Download the Latest Release

1. Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest `FineWine_Patcher.zip`
3. Extract the archive to your `Downloads` folder

#### Step 2: Install Apple's GPTK4 (Optional but Recommended)

1. Download the **Evaluation environment for Windows games 4.x** DMG from [Apple Developer](https://developer.apple.com/downloads/)
2. Mount the DMG (it will appear in `/Volumes/`)
3. Keep the DMG mounted — the patcher will read from it

#### Step 3: Run the Patcher

```bash

# Navigate to your Downloads folder

cd ~/Downloads

# Extract and run the patcher

unzip FineWine_Patcher.zip
open FineWine_Patcher.app
```text

#### Step 4: Follow the Patcher GUI

1. The patcher will detect your installed CrossOver
2. If GPTK4 DMG is mounted, it will offer to install D3DMetal
3. Click "Patch" to create `CrossOver_Endfield_Patch.app`
4. Wait for the process to complete (~5-10 minutes)

### Method 2: Manual Build and Installation

For advanced users who want full control over the build process.

#### Step 1: Install Prerequisites

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license
```bash

#### Step 2: Install Build Dependencies

```bash

# Install required Homebrew packages

brew install bison flex pkg-config git make

# Install mingw-w64 for cross-compilation

brew install mingw-w64

# Install meson (build system)

brew install meson

# Install additional dependencies

brew install gnutls freetype sdl2
```bash

#### Step 3: Clone and Build

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine (this will take 10-60 minutes)

./scripts/build-wine.sh all
```bash

#### Step 4: Deploy into CrossOver

```bash

# Deploy the patched modules into a copy of CrossOver

./scripts/swap-into-crossover.sh

# This creates /Applications/CrossOver_Endfield_Patch.app

```bash

#### Step 5: Create the Game Bottle

```bash

# Create the "Arknights Endfield" bottle with optimized settings

./scripts/create-bottle.sh
```bash

#### Step 6: Install the Game

1. Open `CrossOver_Endfield_Patch.app` (NOT the stock CrossOver)
2. Select the "Arknights Endfield" bottle
3. Install the Gryphline launcher:
  - Download from [endfield.gryphline.com](https://endfield.gryphline.com)
  - Use CrossOver → "Install Application into Bottle"
  - Or run: `"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`
4. Log in and let the launcher download the game

#### Step 7: Launch the Game

```bash

# Option A: Use the launcher script

./scripts/launch-endfield.sh

# Option B: Launch directly with DirectX 11

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Platform-Specific Instructions

### macOS (Apple Silicon)

This project is **exclusively for Apple Silicon Macs**. Intel Macs are not supported.

#### Prerequisites Check

```bash

# Verify Apple Silicon

uname -m  # Should output: arm64

# Verify Rosetta 2 is installed

/usr/bin/pgrep otaroot >/dev/null 2>&1 && echo "Rosetta 2 is running" || echo "Rosetta 2 not detected"

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```html

#### macOS Security Settings

If you encounter "damaged app" errors:

1. Go to **System Settings → Privacy & Security**
2. Under "Security", find the warning about `CrossOver_Endfield_Patch.app`
3. Click **Open Anyway**
4. Or run: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`

### Windows

⚠️ **Endfield_FineWine does not support Windows.** This project is specifically designed for Apple Silicon macOS.

### Linux

⚠️ **Endfield_FineWine does not support Linux.** For Linux, use [dw-proton](https://dawn.wine/) directly.

---

## Dependency Installation

### Required Dependencies

| Dependency | Purpose | Installation |
|------------|---------|--------------|
| **Xcode CLT** | Compiler toolchain | `xcode-select --install` |
| **Homebrew** | Package manager | [brew.sh](https://brew.sh) |
| **Rosetta 2** | x86_64 translation | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver 26.3** | Wine environment | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **bison** | Parser generator | `brew install bison` |
| **flex** | Lexical analyzer | `brew install flex` |
| **pkg-config** | Package configuration | `brew install pkg-config` |
| **mingw-w64** | Cross-compiler | `brew install mingw-w64` |
| **meson** | Build system | `brew install meson` |
| **gnutls** | TLS library | `brew install gnutls` |
| **freetype** | Font rendering | `brew install freetype` |
| **sdl2** | Graphics library | `brew install sdl2` |

### Optional Dependencies

| Dependency | Purpose | Installation
