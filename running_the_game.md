# Running the Game

This page describes how to get **Arknights: Endfield** running on an Apple Silicon Mac using a custom‑patched CrossOver Wine build. It covers everything from prerequisites and building the patched Wine to creating the bottle, installing the game, and launching it. Follow the steps in order; each milestone is a gate that must pass before moving on.

---

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [Build the Patched Wine](#build-the-patched-wine)  
3. [Deploy the Patched Wine into CrossOver](#deploy-the-patched-wine-into-crossover)  
4. [Create the Bottle](#create-the-bottle)  
5. [Install the Game](#install-the-game)  
6. [Launch Options](#launch-options)  
7. [Debug Logging](#debug-logging)  
8. [Troubleshooting](#troubleshooting)  
9. [Performance on 16 GB Macs](#performance-on-16gb-macs)  
10. [Known Issues & Work‑arounds](#known-issues--work‑arounds)  
11. [References](#references)  

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M1, M2, M3, M4, M5, etc.). Intel Macs are **not supported**. |
| **macOS** | macOS 15 (Sequoia) or newer is recommended; tested on macOS 27.0 and macOS 26.5. |
| **Rosetta 2** | Required for the x86_64 Wine build. Install with: <br>`softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (the version used for the patched Wine). A licensed copy from <https://www.codeweavers.com/crossover>. |
| **Xcode Command Line Tools** | Install with: <br>`xcode-select --install` |
| **Homebrew** | Apple Silicon Homebrew (`/opt/homebrew`). Install with: <br>`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Additional Homebrew Packages** | ```bash\nbrew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig\nbrew install freetype gnutls molten-vk sdl2\n``` |
| **Disk Space / Time** | ~5 GB for the build tree; the build takes ~20–60 minutes on an M4 Pro. |
| **GPTK4 (optional but recommended)** | Apple’s Game Porting Toolkit 4 for best performance (120 FPS, ~50 % less RAM). See the [GPTK4 installation guide](#gptk4-optional) for details. |

> **⚠️ MacBook Air is OFF‑LIMITS** – it has no active cooling fans, so sustained CPU translation under Rosetta will cause severe thermal throttling and frequent stalls. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini, etc.).

---

## Build the Patched Wine

The patched Wine is built from the **CrossOver 26.3** source tree. Follow the steps below; each command is idempotent and can be re‑run safely.

### 1. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 2. Install build dependencies

```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
brew install freetype gnutls molten-vk sdl2
```bash

> **Note:** `bison` must be **≥ 3.0** and must be first on `$PATH`. Verify with `which bison` (it should point to the Homebrew version, not `/usr/bin/bison`).

### 3. Build the Wine binaries

```bash

# Build 64‑bit Wine (the one we will use)

./scripts/build-wine.sh wine64
```bash

The script will:

1. Set up the environment (`CC`, `CXX`, `BISON`, `MACOSX_DEPLOYMENT_TARGET`, etc.).
2. Configure and compile `wine64` under Rosetta 2 (x86_64 → arm64 translation).
3. Produce the `wine64` binary in `build/wine64/wine64`.

> **⚠️** If you see a “bison version too old” error, make sure you are using the Homebrew `bison` (`/opt/homebrew/bin/bison`) and not the system version.

### 3.1 (Optional) Build the 32‑bit‑on‑64 Wine

If you ever need a 32‑bit bottle, run:

```bash
./scripts/build-wine.sh wine32on64
```bash

> **Note:** The 32‑bit build is only needed for legacy games; Endfield is 64‑bit only.

---

## Deploy the Patched Wine into CrossOver

The patched Wine must be placed into a copy of the **CrossOver 26.3** application bundle. The easiest way is to use the provided script.

### 1. Create a patched CrossOver bundle

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

- Copies `/Applications/CrossOver.app` → `CrossOver_Endfield_Patch.app`.
- Swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into the new bundle.
- Re‑signs the bundle and removes the quarantine flag so macOS will allow it to run.

> **⚠️** The script must be run **after** you have built the patched Wine (step 3). It will fail if the CrossOver version does not match the Wine ABI (e.g., using a 26.2 build with a 26.3 script).

### 1.1 Verify the deployment

```bash
codesign -dv --entitlements :- CrossOver_Endfield_Patch.app
spctl -a -vv CrossOver_Endfield_Patch.app
xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
```bash

If the bundle verifies and shows no quarantine flag, you are ready to create a bottle.

---

## Create the Bottle

The bottle is the isolated Wine prefix that will host the game.

### 1. Create the bottle with the scripted helper

```bash
./scripts/create-bottle.sh
```bash

The script:

- Creates a new bottle named **Arknights Endfield** (you can rename it if you wish).
- Sets the default graphics backend to **DXMT** (DirectX 11 → Metal) and enables **MSync**.
- Configures the bottle for **Windows 11 Pro** (the default CrossOver spoof) and enables **DXMT** support.

> **Tip:** If you want to experiment with a different backend, edit `cxbottle.conf` after creation (see the *Bottle Configuration* section in the troubleshooting guide).

### 1.1 Verify the bottle settings

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

You should see something like:

```ini
"CX_GRAPHICS_BACKEND" = "dxmt"
"WINEMSYNC" = "0"
"CX_ACTIVE_GRAPHICS_BACKEND" = "d3dmetal"
```text

---

## Install the Game

The game is installed via the **Gryphline launcher** (`Launcher.exe`). The launcher itself is a Qt/Chromium UI that runs under Wine; the actual game binary (`Endfield.exe`) is launched from within the bottle.

### 1. Launch the launcher (direct Wine path)

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  --wait-children
```javascript

> **Why this works:** The launcher’s Chromium renderer runs fine via the direct `wine` command, avoiding the black‑margin crash that occurs when launched through the CrossOver GUI “Start” button.

### 1.2 Install the game

1. In the launcher, click **Install** → **Arknights Endfield**.
2. Log in with your Gryphline account, let the launcher download the game files, and wait for the installation to finish.
3. The launcher will automatically create the necessary shortcuts inside the bottle.

> **Note:** The launcher’s Chromium renderer may crash on the first launch (see the *Launcher crash* section below). If it does, close the window, then re‑run the direct `wine` command above; the game will start normally.

### 1.3 Verify the game runs

After installation, launch the game from the launcher (choose **Launch with DirectX 11**). The game should reach the login screen and be playable.

---

## Launch Options

| Option | Description | Recommended for Endfield |
|--------|-------------|--------------------------|
| `-force-d3d11` | Forces the Unity engine to use DirectX 11 (the only renderer that works reliably with the patched Wine). | **Always use this** (or select “Launch with DirectX 11” in the launcher). |
| `-force-vulkan` | Forces Vulkan rendering (via MoltenVK). Works but can be unstable on some bottles. | Use only if you have a patched MoltenVK 1.4.2 and the DXMT backend is disabled. |
| `GFXARGS` environment variable | Allows you to pass arbitrary Wine arguments (e.g., `-force-d3d11`). | Set `GFXARGS="-force-d3d11"` if you need to override the default. |
| `DXMT_ENABLE_NVEXT=1` | Enables DLSS upscaling via MetalFX (requires the DXMT NGX fix). | Use only with a DXMT build that includes the fix (see *DXMT & DLSS* below). |

### 1.3 Direct launch (unsupported)

The script `scripts/launch-endfield.sh` launches the game directly with `-force-d3d11`. This is **not a supported method** and can stop at a black screen on recent game builds. Use it only for debugging.

---

## Debug Logging

Capturing logs is essential for troubleshooting. The recommended approach is to use the **CX_LOG** environment variable together with the `--debugmsg` flag.

### 1. Full log (recommended)

```bash
CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+seh,+loaddll,+module,+process,+ntoskrnl,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > "$CX_LOG" 2>&1
```bash

- `+seh` – shows Structured Exception Handling (the crash loop).  
- `+loaddll` – shows every DLL load (including the patched modules).  
- `+module` – shows module unloads.  
- `+process` – shows process creation/termination.  
- `+ntoskrnl` – shows ntoskrnl‑related messages (useful for ACE‑CORE issues).  
- `+relay` – shows Wine relayed messages (useful for inter‑process communication).

### 1.1 Lightweight log (stderr only)

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > ~/endfield-debug/light.log 2>&1
```bash

Use this for quick checks; it captures only the `err+all` channel (errors and warnings).

---

## Troubleshooting

### 1. Launcher crashes immediately (black margin)

**Symptom:** The Gryphline launcher window opens, shows a black square, then disappears.

**Root cause:** The launcher’s Chromium renderer (`QtWebEngineProcess.exe`) crashes due to a missing shared‑memory allocation (`0xe0000008`). This is a known Wine‑Chromium incompatibility on macOS.

**Work‑around:** Launch the game **directly** via the `wine` command (see §6) instead of using the CrossOver GUI “Start” button. The direct path bypasses the problematic UI path.

### 2. Game starts but immediately exits with a white/blank screen

**Possible causes:**

| Cause | How to verify | Fix |
|-------|---------------|-----|
| **Wrong graphics backend** (e.g., DX12 instead of DX11) | Check `cxbottle.conf` for `CX_GRAPHICS_BACKEND`. | Set `CX_GRAPHICS_BACKEND=dxmt` (DXMT) or `d3dmetal` (D3DMetal). |
| **Missing DXMT NGX fix** (DLSS black screen) | Look for `NGX: missing evaluation parameter Color` in `cxlog.txt`. | Use a DXMT build that includes the fix from <https://github.com/3Shain/dxmt/pull/235> or use TAAU/FSR3 instead. |
| **DLL mismatch (D3DMetal 4.0b3 vs 3.0)** | Search for `d3d11.dll` hash in `cxlog.txt`. | Re‑install the matching D3DMetal version (GPTK 4.0b1 or 4.0b2) via the Patcher app. |
| **Missing `cxcompatdb.so` rpath** | Look for `error loading cxcompatdb.so` in the log. | Run `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` and re‑sign the bundle (see §5). |

### 3. “EndfieldBase.dll” protector loop (stage 1)

**Symptom:** The game crashes with repeated `c0000005` (execute‑fault) messages, a “collided unwind” warning, and a stack overflow after ~273 iterations.

**Root cause:** The VMProtect/TenProtect protector (`EndfieldBase.dll`) emits multi‑byte NOPs (`0F 1F`) that Rosetta 2 rejects as illegal instructions. The protector’s SEH handler re‑enters itself, causing a stack overflow.

**Fix (already applied):** The patch in `patches/x64/stage1-macos/0009` adds a `case 0x1F` to `handle_cet_nop` that decodes the NOP length and skips it. This resolves the loop and lets ACE load.

### 4. ACE‑CORE regression (Oct 2026)

**Symptom:** After a late‑2026 game update, the game aborts with `KeBugCheckEx 0x65636157` (the “Wace” bugcheck) and the ACE service stops.

**Root cause:** The new **ACE‑CORE** driver (`ACE-CORE*.sys`) validates the kernel image’s return address on `DriverEntry`. If the return address is not a kernel address, ACE aborts.

**Fix (port already applied):**  
- `patches/x64/stage2-dwproton/ace-core/0004` – sets bits 48‑63 of the return address.  
- `patches/x64/stage2-dwproton/ace-core/0007` – adds a stub `lsass.exe` that ACE checks for before `DriverEntry`.

After applying these patches and rebuilding the Wine bottle, the game launches normally.

### 4. Launcher black margin (stage
