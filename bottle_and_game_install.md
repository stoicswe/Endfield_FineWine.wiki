# Endfield_FineWine Installation Documentation

**Arknights: Endfield** on Apple Silicon macOS – a custom‑patched CrossOver Wine setup.  
This guide walks you through every installation path, from the ready‑made GUI patcher to a full manual build. All commands are taken from the project’s own scripts and documentation (see the repo’s `docs/`, `scripts/`, and `patches/` folders).

---  

## 1. Overview

| What you get | A patched CrossOver 26.3 bundle that runs **Arknights: Endfield** past the VMProtect/TenProtect protector and the ACE anti‑cheat, rendering via Apple’s **D3DMetal**. |
|--------------|------------------------------------------------------------------------------------------------------------------------------------|
| What you **bring** | • A licensed copy of **Arknights: Endfield** (via the Gryphline launcher)  <br>• A licensed copy of **CrossOver** 26.3 (or newer) from CodeWeavers  <br>• macOS 15 (Sequoia) or newer, Apple Silicon (M‑series)  <br>• Rosetta 2 enabled |
| What this **does NOT** contain | CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself – you provide your own licensed copies. |

---  

## 2. System Requirements & Prerequisites

| Category | Minimum / Recommended |
|----------|------------------------|
| **Hardware** | Apple Silicon Mac (M‑series). *MacBook Air is off‑limits* (no active cooling; expect >90 °C). |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (the swapped modules must match the build’s Wine 11.0 ABI). Licensed copy from <https://www.codeweavers.com/crossover>. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon). Install `bison` (≥ 3.0), `mingw‑w64`, `meson`, `pkg-config`, `flex`, `git`, `make`. |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10‑core M4, 1.5–2.5 h on a 3‑vCPU CI runner. |
| **Game** | A legitimate copy of **Arknights: Endfield** (download from <https://endfield.gryphline.com>). |
| **Optional – GPTK4** | Apple’s Game Porting Toolkit 4 for D3DMetal 4 (see *Graphics‑performance.md*). Not bundled; you must supply the DMG. |

> **Note:** The project builds a **64‑bit‑only Wine** that runs under Rosetta 2. No 32‑bit support is needed because *Endfield* is 64‑bit only.

---  

## 3. Installation Methods

### 3.1 Using the **FineWine Patcher.app** (GUI, recommended for most users)

The pre‑built patcher automates the whole flow: build the patched Wine, swap modules into CrossOver, re‑sign the bundle, and create the bottle.

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. **Mount the “Evaluation environment for Windows games …” DMG** if you want GPTK4/D3DMetal 4 support (the app reads the DMG you supply – it never bundles or redistributes it).  
3. **Run `Endfield_FineWine_Patcher.app`**. It will:  
  - Fetch CrossOver 26.3 source (if not present).  
  - Build the patched Wine (deps → fetch → patch → configure → build).  
  - Deploy the 3 patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver.  
  - Re‑seal the bundle with an ad‑hoc signature and remove quarantine.  
  - Prompt you to create a bottle named **“Arknights Endfield”** (Windows 11 64‑bit, D3DMetal + DLSS + MSync).  
  - Launch the game via the Gryphline launcher, automatically selecting **“Launch with DirectX 11.”**  

> **Result:** You end up with `/Applications/CrossOver_Endfield_Patch.app`. Opening it and selecting the *Arknights Endfield* bottle starts the game past the login screen.

---

### 3.2 Manual Build and Installation (source – full control, audit‑able)

Follow these steps if you prefer to run every command yourself or to audit the build process.

#### 3.2.1 Prerequisites

```bash

# 1. Rosetta 2 (required for the x86_64 Wine we will build)

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add Homebrew to PATH (if not automatic)

export PATH="/opt/homebrew/bin:/opt/homebrew/sbin:$PATH"

# 4. Install build dependencies

brew install bison gnutls freetype mingw-w64 meson pkg-config flex git make

# Optional for GPTK4 later:

brew install --cask xquartz   # not needed for the core build but useful
```bash

#### 3.2.2 Clone the repository

```bash

# Replace <your-fork-url> with your GitHub fork or the upstream URL

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### 3.2.3 Build the patched Wine

The project provides a single‑shot script that does everything deps‑→‑fetch‑→‑patch‑→‑configure‑→‑build:

```bash
./scripts/build-wine.sh all
```bash

*If you want to run the steps individually (useful for debugging):*

```bash

# Install Homebrew deps first (see 3.2.1)

./scripts/build-wine.sh deps       # installs bison, mingw-w64, meson, etc.
./scripts/build-wine.sh fetch      # downloads CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # applies the 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64‑bit only, under `arch -x86_64` (Rosetta host)
./scripts-build-wine.sh build      # `make -j$(sysctl -n hw.ncpu)`
```python

> **Important:** The build produces an **x86_64 Wine** that runs under Rosetta 2. No `win32on64` is needed because *Endfield* is 64‑bit only.

#### 3.2.4 Deploy the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

What this script does (summarised):

1. Copies `/Applications/CrossOver.app` into a staging folder (must be **26.3**).  
2. Moves the original 3 Wine modules aside and replaces them with the patched ones:  
  - `lib/wine/x86_64-unix/ntdll.so` – Rosetta‑2 signal fixes + QPC timing  
  - `lib/wine/x86_64-windows/kernel32.dll` – `KiUser*Dispatcher` int3 spoof  
  - `lib/wine/x86_64-windows/ntoskrnl.exe` – 17 em‑backports for ACE  
3. Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so` so CrossOver’s `cxcompatdb.so` can load `libgnutls.30.dylib` (enables D3DMetal).  
4. Re‑signs the outer bundle ad‑hoc and verifies it before the first launch.  

After the script finishes you will have **`/Applications/CrossOver_Endfield_Patch.app`**.

#### 3.2.5 Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # creates "Arknights Endfield" bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)
```javascript

Then install the game via CrossOver’s GUI:

- Open **CrossOver_Endfield_Patch** → **Arknights Endfield** bottle → *Install Application into Bottle*.  
- Point it at the Windows installer (`GRYPHLINK_<ver>.exe`) downloaded from <https://endfield.gryphline.com>.  
- Keep the default install location, log in, and let the launcher download the game.

> **Alternative (command‑line):**  
> ```bash
> /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
>   --bottle "Arknights Endfield" --wait-children \
>   ~/Downloads/GRYPHLINK_<ver>.exe
> ```

#### 3.2.6 Launch the game

**Recommended – from the Gryphline launcher:**  

1. Open **`CrossOver_Endfield_Patch.app`** (not the stock CrossOver).  
2. Select the **Arknights Endfield** bottle.  
3. Double‑click **GRYPHLINK** (the launcher).  
4. In the dropdown next to the **Start** button, choose **“Launch with DirectX 11.”**  
   *This passes `-force-d3d11` and uses the mature D3DMetal path.*

**Or launch `Endfield.exe` directly:**  

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine yourself

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---  

## 4. Verification Steps

| Step | Command / Action | Expected result |
|------|------------------|-----------------|
| **4.1 Check the patched app verifies** | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` | Passes (no “damaged” dialog). |
| **4.2 Verify the bottle has the right backend** | `grep CX_GRAPHICS_BACKEND ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf` | Should contain `d3dmetal` (or `dxmt` if you prefer). |
| **4.3 Launch and check the login screen** | Open CrossOver_Endfield_Patch → Arknights Endfield → “Launch with DirectX 11”. | Game reaches the login screen; no “driver error 13”. |
| **4.4 Capture a debug log (optional)** | `DEBUG=light ./scripts/launch-endfield.sh` (light – Wine errors only) or `DEBUG=1 ./scripts/launch-endfield.sh` (full CrossOver log). | Log file appears in `~/endfield-debug/...`. Useful for troubleshooting. |
| **4.5 Confirm graphics backend is active** | In the game’s `Player.log` look for `set_graphics_backend using d3dmetal as the graphics backend`. | Confirms D3DMetal is being used. |

---  

## 5. Troubleshooting – Common Installation Issues

| Symptom | Likely cause | Fix (from docs) |
|---------|--------------|-----------------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken or quarantine xattr present. | Run `./scripts/swap-into-crossover.sh` again (it re‑seals). If you manually edited files, re‑sign: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **White/blank screen after a game update** | Game reset its renderer to Vulkan/DX12; CrossOver 26.3 can’t compile DX12 shaders. | In the Gryphline launcher dropdown, select **“Launch with DirectX 11”** (or launch with `-force-d3d11`). Do **not** overwrite `d3d11/d3d12/dxgi.dll` with Apple GPTK copies – that breaks `unityplayer.dll` init (error 1114). |
| **Vulkan mode goes black after changing FPS/V‑Sync** | CrossOver’s bundled MoltenVK (1.2.10) doesn’t survive swapchain recreation. | Upgrade to **MoltenVK 1.4.2** (the script `swap-into-crossover.sh` now installs it by default) or play in DirectX 11. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Swapped graphics DLLs or launching `Endfield.exe` directly without the launcher’s working directory. | Restore stock `d3d11/d3d12/dxgi.dll` from a fresh `CrossOver.app` and always launch via the Gryphline launcher (or use `launch-endfield.sh`). |
| **ACE “driver error 13”** | Patched `ntdll.so`/`ntoskrnl.exe` not loading; wrong CrossOver version. | Verify you are using the **patched** `CrossOver_Endfield_Patch.app`, not the stock one. Ensure you launched the *patched* app. |
| **Game freezes with sound still playing (16 GB Mac)** | Memory‑pressure freeze – swap usage > 6 GB. | Quit background apps (Chrome, Discord, Creative Cloud). Lower texture quality, enable **MSync** (already on), and keep render scale ≤ 100 %. |
| **High Resolution Mode gives a white screen** | Known issue #2 – disables pixel‑doubling but causes a white screen. | Keep **High Resolution Mode off** (default is fine). |
| **Two copies of the game running** (conflict over files) | One started directly, another from the launcher. | Quit both instances and start only one (via the launcher). |

*For a deeper list, see `troubles
