# Endfield_FineWine — Installation Guide

> **What this is:** Patches to CrossOver's Wine plus scripts to build and deploy them so **Arknights: Endfield** runs on Apple Silicon macOS. This project does **not** contain CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you supply your own licensed copies.

> **Docker:** Not applicable — this is a macOS-native toolchain that builds against CrossOver's source tree and Apple's frameworks.

---

## 1. Installation Methods

| Method | When to use |
|---|---|
| **Patcher.app** (pre-built GUI) | Quickest path; no developer tools needed. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). |
| **Manual build from source** | You want to audit patches, use a different CrossOver patch level, or contribute. Requires Xcode CLT, Homebrew, and ~5 GB disk. |

> **Note:** This project is not distributed via pip, conda, or Homebrew taps. Those package managers are only used for build dependencies (bison, mingw-w64, meson, etc.).

---

## 2. System Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5. |
| **Rosetta 2** | Required (Wine is x86_64). `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (module ABI must match). Licensed from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB build tree; build ~10 min on a 10-core M4, longer on fewer cores. |
| **Game** | Licensed Arknights: Endfield installed via the Gryphline launcher into a CrossOver bottle. |

---

## 3. Prerequisites

### 3.1 Enable Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 3.2 Install Xcode Command Line Tools & Homebrew

```bash
xcode-select --install

# Then install Homebrew if you don't have it:

# /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

```bash

### 3.3 Install CrossOver 26.3

Download and install **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover). Verify the version:
```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

> ⚠️ **Do not use CrossOver 27 or other versions** — the patched modules must match the Wine 11.0 ABI in CrossOver 26.3.

---

## 4. Platform-Specific Instructions

**macOS (Apple Silicon only)** — the instructions below apply to all M-series Macs.

**macOS on Intel** — not supported.

**Linux / Windows** — not supported (this project targets CrossOver on Apple Silicon specifically).

---

## 5. Step-by-Step: Manual Build and Installation

### 5.1 Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### 5.2 Build the patched Wine

```bash

# One-shot: deps → fetch source → apply patches → configure → build

./scripts/build-wine.sh all
```bash

Or step-by-step (useful if a stage fails):
```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> **Note:** No `cx-llvm` / `win32on64` is needed — Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.

### 5.3 Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash
This copies `/Applications/CrossOver.app` into `/Applications/CrossOver_Endfield_Patch.app`, swaps the 3 patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`), and re-seals the bundle.

> **Manual alternative:** See [docs/installation.md](docs/installation.md) for the manual `ditto` + `install_name_tool` + `codesign` recipe if you prefer to audit each step.

### 5.4 Create the bottle and install the game

```bash
./scripts/create-bottle.sh   # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript
Then install the Gryphline launcher into the bottle:
- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
- Or run:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```python
Keep the default install location, log in, and let the launcher download the game.

### 5.5 Launch the game

**Important:** Run the game through **`CrossOver_Endfield_Patch.app`**, **not** the stock CrossOver app.

```bash
open /Applications/CrossOver_Endfield_Patch.app
```python

In the Gryphline launcher:
1. Select the **Arknights Endfield** bottle.
2. Double-click **GRYPHLINK**.
3. Use the **dropdown next to the Start button → "Launch with DirectX 11"**.
  - The plain **Start** button uses the game's default Vulkan renderer, which is experimental under CrossOver 26.3.

Or launch directly with `-force-d3d11`:
```bash
./scripts/launch-endfield.sh
```bash

---

## 6. Verification

After launch, confirm the game reached the login screen. To verify the graphics backend is correct, check the Wine log:
```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash
You should see `set_graphics_backend using d3dmetal as the graphics backend` in the output.

To verify the patched app signature is intact:
```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "OK"
```bash

---

## 7. Troubleshooting — Common Installation Issues

| Symptom | Cause / Fix |
|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | The bundle seal is broken. Re-run `./scripts/swap-into-crossover.sh`, or manually re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. Do not just delete the quarantine xattr — macOS will kill every binary inside. |
| **"CrossOver.app is version X, expected 26.3"** | The swap needs a matching Wine ABI. Install CrossOver 26.3. |
| **ACE "driver error 13" comes back** | The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify you launched the *patched* app, not stock CrossOver. |
| **White / blank screen** | Game updated and reset renderer to Vulkan/DX12. Launch with **DirectX 11** (dropdown next to Start button, or `-force-d3d11`). Do **not** overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` (error 1114). |
| **GRYPHLINK isn't listed in the bottle** | Shortcuts weren't registered. Re-register: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **Two copies of the game running** | They fight over files. Quit both and start one. |
| **Freeze with sound still playing on 16 GB Mac** | Memory-pressure freeze. Force-quit, free memory, relaunch. See [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md). |
| **Black screen on later launches** | Delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`) via CrossOver → *Run Command* → `regedit`, then log in again (resets in-game settings). |

For deeper issues, capture a failure log:
```bash
./scripts/01-capture-failure.sh
```bash
Then open an issue with the log attached.

---

## 8. Docker Installation

**Not applicable.** Endfield_FineWine builds against CrossOver's source tree and Apple's frameworks on macOS. There is no Docker path.

---

## 9. Related Documentation

- **[Full installation & setup](docs/installation.md)** — requirements, build steps, manual deploy, bottle setup, launch options, debug logging.
- **[Technical architecture](docs/technical.md)** — Rosetta 2 bug fixes, anti-cheat port, module swap architecture, graphics pipeline.
- **[Troubleshooting](docs/troubleshooting.md)** — common failures and log capture.
- **[Performance](docs/performance.md)** — per-chip FPS targets, thermal behaviour, 16 GB Mac tips.
- **[Working solution (post-fix)](docs/13-working-solution.md)** — the complete patch set and deployment recipe that reached the login screen.
- **[Scripts README](scripts/README.md)** — every script, including the failure-capture helper.
- **[Patcher.app README](patcher-app/README.md)** — GUI alternative to the manual swap.
- **[References](docs/references.md)** — consolidated source list.
