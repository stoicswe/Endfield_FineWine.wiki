# Endfield_FineWine Installation Guide

> **Run Arknights: Endfield on Apple Silicon macOS** through a custom-patched CrossOver Wine. This guide covers building the patched Wine, deploying it into CrossOver, creating the game bottle, installing the game, and launching it.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Methods](#installation-methods)
   - [Method A: Using the Patcher.app (Recommended)](#method-a-using-the-patcherapp-recommended)
   - [Method B: Manual Build and Installation](#method-b-manual-build-and-installation)
4. [Verification](#verification)
5. [Troubleshooting](#troubleshooting)
6. [Related Documentation](#related-documentation)

---

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Hardware** | Apple Silicon (M-series) Mac — **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5 |
| **CrossOver** | **26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Disk Space** | ~5 GB for the build tree + CrossOver bottle space |
| **Build Time** | ~20–60 minutes on a multi-core M-series Mac |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling causes severe thermal throttling. Use a MacBook Pro, Mac Studio, or Mac mini.

---

## Prerequisites

### 1. Install Rosetta 2

The patched Wine is x86_64 and runs under Rosetta 2:

```bash
softwareupdate --install-rosetta --agree-to-license
```

### 2. Install Xcode Command Line Tools

```bash
xcode-select --install
```

### 3. Install Homebrew

If you don't have Homebrew installed:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 4. Install Build Dependencies

```bash
brew install bison mingw-w64 meson pkg-config git
```

> **Note:** Ensure Homebrew's `bison` is ahead of macOS's system `bison` (2.3) on your `PATH`. Verify with:
> ```bash
> which bison  # should NOT be /usr/bin/bison
> bison --version  # should be ≥ 3.0
> ```

---

## Installation Methods

### Method A: Using the Patcher.app (Recommended)

The easiest way to get started is using the prebuilt **FineWine Patcher.app**.

#### Steps:

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

2. **Download Apple's GPTK4 (optional but recommended):**
   - Visit [Apple Developer - Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/).
   - Download **"Evaluation environment for Windows games 4.x"**.
   - Mount the `.dmg` file.

3. **Run the Patcher:**
   - Open `FineWine Patcher.app`.
   - If you mounted the GPTK4 DMG, the patcher will detect it and offer to install D3DMetal.
   - Follow the on-screen prompts to:
     - Copy your licensed CrossOver 26.3.
     - Apply the patched Wine modules.
     - Optionally install GPTK4/D3DMetal.
     - Create the "Arknights Endfield" bottle.

4. **Install the game:**
   - Launch `CrossOver_Endfield_Patch.app`.
   - Install the Gryphline launcher into the "Arknights Endfield" bottle.
   - Log in and download the game.

5. **Launch the game:**
   - In the Gryphline launcher, use the **dropdown next to Start → "Launch with DirectX 11"**.
   - Or launch `Endfield.exe` directly with `-force-d3d11`.

---

### Method B: Manual Build and Installation

For full control and auditability, build the patched Wine from source.

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```

#### Step 2: Build the Patched Wine

```bash
./scripts/build-wine.sh all
```

This runs the full pipeline:
- `deps` — installs Homebrew dependencies
- `fetch` — downloads CrossOver 26.3 Wine source
- `apply` — applies all 24 patches
- `configure` — configures a 64-bit-only build under `arch -x86_64`
- `build` — compiles the patched Wine

**Or step by step:**

```bash
./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile
```

#### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```

This:
- Copies `/Applications/CrossOver.app` → `/Applications/CrossOver_Endfield_Patch.app`
- Swaps in the 3 patched modules
- Optionally installs GPTK4/D3DMetal if `GPTK_DIR` is set
- Re-seals the bundle with an ad-hoc signature

**To include GPTK4:**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```

#### Step 4: Create the Bottle

```bash
./scripts/create-bottle.sh
```

This creates the "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal + DLSS + MSync enabled

#### Step 5: Install the Game

1. Download the Windows Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. In CrossOver, select the "Arknights Endfield" bottle → **Install Application into Bottle**.
3. Install the launcher, log in, and download the game.

#### Step 6: Run the Game

```bash
open /Applications/CrossOver_Endfield_Patch.app
```

Then launch the game via the Gryphline launcher with **DirectX 11** mode:
- Use the **dropdown next to Start → "Launch with DirectX 11"**, or
- Launch `Endfield.exe` directly with `-force-d3d11`:

```bash
./scripts/launch-endfield.sh
```

---

## Verification

After installation, verify the setup:

### 1. Check the Patched App

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```

### 2. Check the Bottle Backend

```bash
grep "CX_GRAPHICS_BACKEND" "$HOME/Library/Application Support/Crossover/Bottles/Arknights Endfield/cxbottle.conf"
```

Should show: `"CX_GRAPHICS_BACKEND" = "d3dmetal"` (or `"dxmt"` if using DXMT).

### 3. Launch the Game

- The game should reach the **login screen** without crashing.
- If you see a white/blank screen, ensure you're running in **DirectX 11** mode (see [Troubleshooting](#troubleshooting)).

### 4. Debug Logging

To capture logs:

```bash
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only (cheap)
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log (heavy)
```

---

## Troubleshooting

### Common Issues

#### "CrossOver.app is version X, expected 26.3"

The swap requires a matching Wine ABI. Install **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).

#### "CrossOver_Endfield_Patch is damaged and can't be opened" / exit 137

The patched bundle's signature seal is broken. Click **Cancel** (not *Move to Trash*), then re-run:

```bash
./scripts/swap-into-crossover.sh
```

If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```

#### ACE "driver error 13" returns

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify:
- You launched the **patched** app (`CrossOver_Endfield_Patch.app`), not stock CrossOver.
- The swap completed successfully (check for the 3 patched modules in `lib/wine/`).

#### White / blank screen

The game shipped an update that reset its renderer to **Vulkan or DirectX 12**. **Fix: run in DirectX 11:**
- Use the launcher's **Launch with DirectX 11** (dropdown next to Start), or
- Launch with `-force-d3d11`:

```bash
./scripts/launch-endfield.sh
```

> Do **not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).

#### Black screen with NVIDIA DLSS enabled

**Do NOT enable NVIDIA DLSS** in the in-game graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

#### Start programs from the CrossOver window

Do **not** use the per-program app stubs CrossOver creates in `~/Applications/CrossOver/` (found by Spotlight/Launchpad). Their signatures don't verify. Start programs from the CrossOver window instead.

#### GRYPHLINK isn't listed in the bottle

The launcher's shortcuts weren't registered. Re-register them:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```

#### Freeze with sound still playing on a 16 GB Mac

This is the memory-pressure freeze. Force-quit, free memory, relaunch. See [14-performance-on-16gb-macs.md](project-information/14-performance-on-16gb-macs.md) for details.

#### Two copies of the game running

They fight over the same files. Quit both and start one.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Technical Architecture](project-information/technical.md) | Deep dive into the Rosetta 2 fixes, anti-cheat port, and graphics pipeline |
| [Performance Guide](project-information/performance.md) | Hardware specs, FPS targets, thermal behavior, and optimization tips |
| [Troubleshooting](project-information/troubleshooting.md) | Common failures and solutions |
| [16 GB Mac Performance](project-information/14-performance-on-16gb-macs.md) | Memory-constrained Mac behavior and settings |
| [Graphics & GPTK4](project-information/graphics-performance.md) | Backend selection, DX11/DXMT/D3DMetal, and GPTK4 upgrade |
| [Patches README](patches/README.md) | Wine patch inventory and licensing |
| [Scripts README](scripts/README.md) | All build/swap/bottle/launch scripts |
| [Patcher App README](patcher-app/README.md) | FineWine Patcher.app GUI documentation |

---

## License

- **Scripts and documentation:** [MIT](LICENSE)
- **Patches:** LGPL-2.1-or-later (modifications to Wine)
- **dw-proton patches:** Retain upstream authors' rights

See [LICENSE](LICENSE) for details.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** — foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer