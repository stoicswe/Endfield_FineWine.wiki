# gptk4_upgrade

## Table of Contents

- [Overview](#overview)
- [Why GPTK4?](#why-gptk4?)
- [Prerequisites](#prerequisites)
- [Upgrade Method A – Using the FineWine Patcher GUI (Recommended)](#upgrade-method-a--using-the-finewine-patcher-gui-recommended)
- [Upgrade Method B – Manual Swap & Re‑sign (CLI)](#upgrade-method-b--manual-swap--re-sign-cli)
- [Verification Steps](#verification-steps)
- [Troubleshooting Tips](#troubleshooting-tips)
- [Licensing & Ethical Notes](#licensing--ethical-notes)

---

## Overview

`gptk4_upgrade` covers the optional **installation and activation of Apple’s Game Porting Toolkit (GPTK) v4 (GPTK4)** inside the custom‑patched CrossOver Wine used by *Arknights: Endfield*.  

- **What it does**: Installs GPTK4 (and its D3DMetal 4 payload) into a copy of CrossOver so that the game runs with faster shader compilation, lower memory pressure (≈ 50 % less RAM than stock D3DMetal), and native MetalFX DLSS support.  
- **Is it mandatory?** No – Endfield launches fine with the standard D3DMetal 3.0 build. GPTK4 is **highly recommended** for optimal performance and future‑proofing.  
- **How is it done?** Two paths exist:  
  1. **GUI** – the *FineWine Patcher* app (`patcher-app/README.md`).  
  2. **CLI** – scripts (`swap-into-crossover.sh`, `create-bottle.sh`, etc.) for full control.  

Both methods require an **x86_64 Wine build translated by Rosetta 2** (the current DIY build produced by GabLeRoux). Native arm64 builds would lose the `#ifdef __x86_64__` int3 hack.

---

## Why GPTK4?

| Feature | Benefit |
|---|---|
| **DLSS via MetalFX** | Enables NVIDIA DLSS upscaling through MetalFX when the NGX resource‑parameter fix is applied. |
| **Memory reduction** | Uses ~8–12 GB RAM vs. ~16 GB for D3DMetal; up to **50 %** less RAM on 16 GB machines. |
| **Shader compilation** | Improves shader cache warm‑up; fewer stutters during first encounters. |
| **No impact on DXMT** | GPTK4 only replaces the separate D3DMetal backend; DXMT (`-force-d3d11`) stays unchanged. |

> ⚠️ **GPTK4 is NOT a DXMT dependency.** Keep it optional unless you want DLSS through MetalFX.

---

## Prerequisites

| Item | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M‑series). Intel not supported. | Tested on Apple **M4 Pro** (24 GB), **M3** (8 core), base M4/M1/M2. |
| **macOS** | 15 (Sequoia) or newer. Tested on 27.0 / 26.5. | Rosetta 2 required. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | Prevents x86_64→arm64 translation overhead. |
| **CrossOver** | **26.3** (licensed from CodeWeavers). | Obtain from [codeweavers.com/crossover](https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) | |
| **Disk / time** | ≈ 5 GB for build tree; ~10–60 min build on a 10‑core M4. | |
| **Apple’s GPTK4 DMG** | “Evaluation environment for Windows games 4.x” (downloaded from Apple’s Game Porting Toolkit site). | Holds `redist/lib/external/` with D3DMetal 4.0b3+ DLLs. |

---

## Upgrade Method A – Using the FineWine Patcher GUI (Recommended)

This method automates everything: builds the minimal Wine, swaps three core modules, re‑seals the bundle, and offers an optional GPTK4/D3DMetal4 installation.

### Step 1 – Locate GPTK4 DMG

1. Go to the official source: <https://developer.apple.com/games/game-porting-toolkit/>.
2. Click **“Downloads”** → search **“Game Porting Toolkit 4.x”**.
3. Find the file **“Evaluation environment for Windows games 4.x”** (next to “Game Porting Toolkit 4.x”).  
4. Run `ls /Volumes/` to see its mounted drive letter (e.g., `Z:`).

### Step 2 – Prepare the DMG

- Unmount the DMG (or simply copy its contents).
- Copy the whole `redist/lib` directory from the DMG to `~/Downloads/GPTK_4/redist/lib`.  
  *(The script defaults `GPTK_DIR` to this location.)*

### Step 3 – Deploy into CrossOver (scripted)

Run the automated setup:

```bash
cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver
./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies the original CrossOver app into a staging area.
2. Swaps in the three patched modules:  
  - `x86_64-unix/ntdll.so` (Rosetta signal fixes + QPC timing)  
  - `x86_64-windows/kernel32.dll` (int3 dispatcher spoof)  
  - `x86_64-windows/ntoskrnl.exe` (17 em‑backports)  
3. Adds `@loader_path/../../../lib64` rpath to `ntdll.so` via `install_name_tool`.  
4. Creates the bottle (`Arknights Endfield`, Win11 64‑bit, D3DMetal + DLSS + MSync) and starts the installer.  
5. Offers to install **Apple’s GPTK4 / D3DMetal** – point it at the DMG’s `redist/lib` if desired.

> **Tip:** For a GUI experience, open the *FineWine Patcher* app → **Automated Setup…** and choose the same options.

### Step 4 – Optional: Reinstall GPTK4/D3DMetal4

If you prefer to apply GPTK4 separately after the swap:

```bash
GPTK_DIR="/Volumes/<your-mounted-DMG>/redist/lib/external" \
APP="/Applications/CrossOver_Endfield_Patch.app" \
./scripts/swap-into-crossover.sh
```bash

*(Copy the DMG’s entire `redist/lib` to `~/Downloads/GPTK_4/redist/lib` before running.)*

### Step 5 – Update Bottle Settings (if changed)

After the swap, run:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

Set `D3DM_ENABLE_METALFX=1` (for DLSS) and enable **MSync**.  
To force DirectX 11 rendering, launch with `-force-d3d11`:

```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

---

## Upgrade Method B – Manual Swap & Re‑sign (CLI)

Useful when you want to audit every change or integrate GPTK4 without the GUI.

#### 1. Backup Original Files

```bash
cp -a "/Applications/CrossOver.app" "$BP/bak-CrossOver.app"
mkdir -p "$BP/build-wine-build64"
cp -a "/Applications/CrossOver.app" "$BP/$BP.bak"
```bash

#### 2. Clone & Build Minimal Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh deps      # Homebrew
