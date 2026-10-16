# Running the Game

*Arknights: Endfield* can be run on Apple Silicon macOS using a **custom‑patched CrossOver Wine**.  
This guide explains how to obtain the required patches, build a patched Wine, deploy it into a copy of CrossOver, create the game bottle, and launch the game.  

---  

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [Quick Start (using the Patcher.app)](#quick-start)  
3. [Manual Build and Installation](#manual-build-and-installation)  
4. [Cloning and Building Locally](#cloning-and-building-locally)  
5. [Deploying the Patched Wine into CrossOver](#deploying-the-patched-wine-into-crossover)  
6. [Creating the Bottle and Installing the Game](#creating-the-bottle-and-installing-the-game)  
7. [Running the Game](#running-the-game)  
8. [Debug Logging](#debug-logging)  
9. [Troubleshooting](#troubleshooting)  
10. [See Also](#see-also)  

---  

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series) only. Intel Macs are not supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and macOS 26.5. |
| **Rosetta 2** | Required for the x86_64‑only Wine build. Install with:<br>`softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (the swapped modules must match the Wine 11.0 ABI). Install a licensed copy from <https://www.codeweavers.com/crossover>. |
| **Xcode Command‑Line Tools** | `xcode-select --install` |
| **Homebrew** | <https://brew.sh> (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree; the build takes ~10 min on an M4, longer on fewer cores. |
| **GPTK4 (optional but recommended)** | Apple’s Game Porting Toolkit 4 improves performance and reduces RAM usage. Install it after mounting the *“Evaluation environment for Windows games …”* DMG (see §5). |

> **⚠️ MacBook Air is OFF‑LIMITS** – it has no active cooling, so sustained CPU translation under Rosetta will quickly cause severe thermal throttling and stalls. Use an actively‑cooled Mac (MacBook Pro, Mac Studio, Mac mini, etc.).  

---  

## Quick Start (using the Patcher.app)

The **Patcher.app** (found in the latest release on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)) does the following automatically:

1. **Downloads** the latest patch set.  
2. **Installs** Apple’s GPTK4/D3DMetal (if you mount the *“Evaluation environment for Windows games …”* DMG).  
3. **Creates** a double‑clickable `Arknights Endfield.app` that launches the Gryphline launcher via the direct `wine --cx-app` path (the GUI “Start” button crashes the launcher’s Chromium renderer).  

### Steps

1. **Download** the latest release zip from the releases page and extract it.  
2. **Mount** the *“Evaluation environment for Windows games …”* DMG (found in the same release) if you want GPTK4.  
3. **Double‑click** `Patcher.app`.  
  - The app will ask whether to install GPTK4; answer **Yes** if you mounted the DMG.  
  - It will create a patched CrossOver bundle (`CrossOver_Endfield_Patch.app`) and a launcher alias (`Arknights Endfield.app`) next to it.  

> **Note:** The launcher alias opens the Gryphline launcher via the *direct* `wine --cx-app` path, which avoids the Chromium crash that occurs when the launcher is started from the CrossOver GUI’s **Start** button.  

### Running the game

- **Double‑click** `Arknights Endfield.app`.  
- The installer creates the game inside the patched CrossOver bottle and then opens the Gryphline launcher.  
- To start the game **directly** (bypassing the launcher) after it is installed, use the provided script:  

```bash
./scripts/launch-endfield.sh
```bash

---  

## Manual Build and Installation

If you prefer a manual approach (e.g., to audit the process), follow the steps below.

### 1. Install the required dependencies

```bash

# Rosetta 2 (required for the x86_64‑only Wine build)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command‑Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Core dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2
```bash

> **Tip:** Ensure the Homebrew `bison` version is ≥ 3.0 (`which bison`). Older versions cause the build to fail.

### 2. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 3. Build the patched Wine

The repository ships a helper script that automates the whole build:

```bash
./scripts/build-wine.sh all
```bash

The script performs the following steps (see [04‑building‑crossover‑wine.md](04-building-crossover-wine.md) for full details):

1. Installs missing Homebrew dependencies.  
2. Forces the build under Rosetta 2 (`arch -x86_64`).  
3. Downloads CrossOver 26.3 source (the release that matches your installed CrossOver).  
4. Applies all 24 patches (including the Rosetta‑specific fixes).  
5. Configures and builds a **64‑bit‑only** Wine binary.  

> **Result:** a minimal Wine build that contains only the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) and no graphics libraries.  

### 3. Deploy the patched Wine into CrossOver

The script `swap-into-crossover.sh` automates the deployment:

```bash
./scripts/swap-into-crossover.sh
```bash

What the script does:

1. Copies your installed `CrossOver.app` to a staging folder (`CrossOver_Endfield_Patch.app`).  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) in the CrossOver bundle’s `lib/wine/` directory.  
3. Re‑signs the bundle with an ad‑hoc signature (`codesign --force --sign -`).  
4. Removes the quarantine attribute (`xattr -drs com.apple.quarantine`).  
5. Verifies the bundle (`codesign --verify --deep --strict`).  

> **Important:** The script only works with **CrossOver 26.3** (the version that matches the Wine 11.0 ABI).  

---  

## Creating the Bottle and Installing the Game

### 1. Create a new bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a bottle named **`Arknights Endfield`** with the following settings:

- **Windows version:** Windows 11 64‑bit  
- **Graphics backend:** `d3dmetal` (the bundled D3DMetal)  
- **DLSS:** enabled (TAAU or FSR3)  
- **MSync:** enabled  

If you need to change any of these later, edit the bottle’s `cxbottle.conf` or run:

```bash
UPDATE=1 ./scripts/create-bottle.sh   # re‑apply the same settings to an existing bottle
```bash

### 2. Install the Gryphline launcher

1. Download the Windows launcher from <https://endfield.gryphline.com>.  
2. In CrossOver, select **Arknights Endfield → Install Application into Bottle** (or run the CLI):  

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

3. Log in to the launcher, let it download the game, and let it install the game files into the bottle (`drive_c/users/<user>/AppData/LocalLow/Gryphline/Endfield`).  

### 3. Verify the installation

- Open the bottle in CrossOver → **Advanced Settings → Graphics** → confirm the backend is `d3dmetal`.  
- In the game’s **Graphics** menu, ensure **DirectX 11** is selected (the default after installation).  

---  

## Running the Game

### 1. Launch via the Patcher.app (recommended)

- Double‑click `Arknights Endfield.app`.  
- The app opens the Gryphline launcher, which then starts the game.  

### 2. Launch directly (bypass the launcher)

After the game is installed, you can start it without the launcher:

```bash
./scripts/launch-endfield.sh
```bash

The script:

- Starts `wineserver` for the bottle.  
- Launches `Endfield.exe` with the `-force-d3d11` flag (forces DirectX 11).  
- Cleans up the wineserver after the game exits.  

### 3. Performance tips

| Tip | Why it helps |
|-----|--------------|
| **Close browsers, Discord, and other heavy apps** before launching. | Reduces swap pressure; the game is CPU‑ and RAM‑bound. |
| **Set in‑game resolution to 1080p** or lower the render scale to 70‑80 %. | Lowers GPU memory pressure (the game shares unified memory with the OS). |
| **Enable MSync** in the bottle settings (already on by default). | Prevents stutter caused by delayed memory synchronization. |
| **Use TAAU or AMD FSR3** if you are on the stock DXMT 0.80 build (DLSS is broken). | Avoids the “NGX: missing evaluation parameter Color” black‑screen bug. |
| **Keep the machine cool** – avoid MacBook Air or any passive‑cooling device. | Prevents thermal throttling that would otherwise limit FPS. |

---  

## Debug Logging

To capture a detailed log for troubleshooting:

```bash

# Light debug (CrossOver errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (very verbose)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

You can also pass `--debugmsg` directly to the `wine` binary:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 \
  --debugmsg err+all
```bash

Logs are written to `~/endfield-debug/<timestamp>/cxlog.txt`.  

---  

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **CrossOver.app is “damaged and can’t be opened”** | The bundle’s code signature is broken after the module swap. | Re‑run `./scripts/swap-into-crossover.sh` (it re‑signs the bundle). If you edited files manually, run `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **Game shows a white/blank screen** | Game defaults to Vulkan/DX12; CrossOver is using the wrong backend. | Ensure **DirectX 11** is selected in the launcher (dropdown next to **Start**) or launch with `-force-d3d11`. |
| **Game crashes immediately after the launcher opens** | The launcher’s Chromium renderer (`QtWebEngineProcess.exe`) crashes under Wine. | Use the **direct‑launch** method (`scripts/launch-endfield.sh`) or the double‑clickable `Arknights Endfield.app`. |
| **Game freezes with sound still playing** | Memory‑pressure freeze (swap > 6 GB, free memory ≈ 0). | Quit the game, free memory (e.g., close browsers), and relaunch. |
| **`err:ntoskrnl:KeBugCheckEx 65636157`** | The new ACE‑CORE driver (`ACE-CORE*.sys`) is calling `DriverInit` with a user‑space return address, causing a bugcheck. | Apply the **ACE‑CORE patches** from the downstream fork (`mary-ext/crossover-wine-endfield`) – see §14 of the technical docs. |
| **Game runs but the log shows `err:ntoskrnl:KeBugCheckEx 65636154` and services report `STOPPED`/`1067`** | The kernel component is not actually running (the watchdog aborts the host process). This is harmless for gameplay. | No action needed; just be aware that the ACE kernel driver is not active. |
| **Launcher opens inconsistently and then crashes** | Rosetta timing interaction with MSync under D3DMetal. | Force‑quit leftover Wine processes, then recreate the bottle with MSync disabled:<br>`MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | DLL‑init failure caused by swapping graphics DLLs or launching the game directly without the proper working directory. | Restore the stock `d3d11/d3d12/dxgi.dll` files from a clean CrossOver install and always launch via the Gryphline launcher (or the provided script). |
| **High‑Resolution Mode (Retina) shows a white screen** | The game’s “High Resolution Mode” is incompatible with the current D3DMetal implementation. | Keep **High Resolution Mode** **off** (the game will render at the “looks like” resolution). |
| **Vulkan mode black screen after FPS/V‑Sync change** | MoltenVK cannot survive a swapchain recreation. | Force the game to stay in DirectX 11, or upgrade to the patched MoltenVK 1.4.2 (the script `swap-into-crossover.sh` already uses it). |
| **Vulkan pipelines render as odd, stretched polygons after a MoltenVK update** | Stale Vulkan pipeline cache (`vulkan_pso_cache.bin`). | Delete the cache file and let the game rebuild it:<br>`rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` |
| **`err:ntoskrnl:KeBugCheckEx 65636154` with services `STOPPED`/`1067`** | The ACE‑CORE watchdog aborts the `winedevice` host process; the user‑mode ACE process stays alive, so the game runs fine. | No impact on gameplay; just a cosmetic kernel‑level issue. |

### Common “first‑time” errors

- **“CrossOver.app is damaged and can’t be opened”** – re‑run the swap script; it re‑signs the bundle.  
- **`0xe0000008` crash in the launcher** – a Chromium‑under‑Wine OOM; use the direct‑launch script or the `Arknights Endfield.app` alias.  
- **`WINEDEBUG` shows no output** – CrossOver’s wrapper overwrites `WINEDEBUG`; use `--debugmsg` instead of `WINEDEBUG`.  

---  

## See Also

- [Installation.md](installation.md) – full requirements, build steps, and detailed deployment.  
- [Graphics & Performance.md](graphics-performance.md) – backend selection, GPTK4, DXMT, and performance tuning.  
- [Troubleshooting.md](troubleshooting.md) – deeper diagnostics for common failures.  
- [14‑Performance‑on‑16 GB Macs.md](14-performance-on-16gb-macs.md) – measured numbers and settings for low‑memory Macs.  
- [13‑Working‑Solution.md](13-working-solution.md) – the final, verified solution that got the game to the login screen.  

---  

*End of documentation.*
