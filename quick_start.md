# Quick Start

The **Quick Start** guide shows you how to get **Arknights: Endfield** running on an Apple Silicon macOS using the patched CrossOver Wine and the FineWine runtime. Follow the steps below to get the game up and running as quickly as possible.

---

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [System Requirements](#system-requirements)  
3. [Step‑by‑Step Installation](#step‑by‑step-installation)  
   1. [Install system dependencies](#install-system-dependencies)  
   2. [Clone the repository](#clone-the-repository)  
   3. [Build the patched Wine](#build-the-patched-wine)  
   4. [Deploy into CrossOver](#deploy-into-crossover)  
   5. [Create the bottle](#create-the-bottle)  
   6. [Install the game](#install-the-game)  
   7. [Run the game](#run-the-game)  
4. [Running the Game](#run-the-game)  
5. [Debugging & Logging](#debugging--logging)  
6. [Common Issues & Troubleshooting](#common-issues--troubleshooting)  
7. [Related Documentation](#related-documentation)  

---

## Prerequisites

| Item | Minimum Version | Notes |
|------|----------------|-------|
| **macOS** | 15 (Sequoia) or newer | Apple Silicon (M1/M2/M3/M4) required. |
| **CrossOver** | 26.3 (or newer) | Must be installed and licensed. |
| **Rosetta 2** | Installed | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | `/opt/homebrew` on Apple Silicon. |
| **Git** | Any recent version | For cloning the repo. |
| **Disk space** | ~10 GB free | Build artefacts and bottles can be large. |
| **Internet connection** | Required for downloading dependencies and the game launcher. |

> **Note:** The steps below assume you are using the **x86_64** version of CrossOver (the default). If you are using a native ARM64 CrossOver, see the *ARM64 notes* at the end of this page.

---

## System Requirements

| Resource | Recommended | Minimum |
|----------|-------------|---------|
| **CPU** | Apple M4 (or equivalent) | Apple M1 |
| **Memory** | 16 GB unified memory | 8 GB |
| **GPU** | Apple M4 Pro (12‑core) or better | Apple M1 |
| **Disk** | 15 GB free (SSD preferred) | 8 GB |
| **GPU memory** | 6 GB+ (Metal) | 4 GB |

> **Tip:** If you have a 16 GB machine, you’ll have more headroom for memory‑intensive settings (e.g., higher texture quality, larger render scale).

---

## Step‑by‑Step Installation

### 1. Install system dependencies

```bash

# Install Homebrew if you don’t have it yet

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required packages

brew install bison mingw-w64 mingw-w64-x86_64/meson pkg-config freetype gnutls sdl2
```bash

> **Why?**  
> *bison* ≥ 3.0 is required for the Wine build. `mingw-w64` provides the 64‑bit Windows toolchain, `meson` builds the Wine source, and `pkg-config` helps locate libraries.

---

### 2. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

> **Tip:** If you plan to contribute, fork the repo first and push to your fork.

---

### 3. Build the patched Wine

The repository ships a script that automates the whole build process.

```bash

# One‑shot build (recommended)

./scripts/build-wine.sh all
```bash

If you prefer a step‑by‑step approach:

```bash

# 3.1 Install dependencies (already done in step 1)

./scripts/build-wine.sh deps       # Homebrew packages
./scripts/build-wine.sh fetch      # download CrossOver 26.3 source
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under Rosetta 2
./scripts/build-wine.sh build      # compile the Wine binaries
```python

> **What the script does**  
> * `deps` – installs any missing Homebrew packages.  
> * `fetch` – downloads the CrossOver 26.3 source tarball (≈142 MB).  
> * `apply` – applies the 24 dw‑proton patches (int3 hack, ntoskrnl back‑ports, QPC fix, etc.).  
> * `configure` – sets up a 64‑bit‑only build under Rosetta 2.  
> * `build` – runs `make -j$(sysctl -n hw.ncpu)` to compile the Wine binaries.

> **Important:** The build must be performed on an **x86_64** machine (Rosetta 2). A native ARM64 build will not contain the required `#ifdef __x86_64__` guards for the int3 hack.

---

### 4. Deploy into CrossOver

The deployment script copies the patched Wine modules into a copy of the CrossOver app and re‑signs the bundle.

```bash

# Make sure you have a copy of CrossOver.app that you are allowed to modify

./scripts/swap-into-crossover.sh
```bash

The script performs the following actions:

1. **Copies** `CrossOver.app` → `CrossOver_Endfield_Patch.app` (preserves the original).  
2. **Swaps** the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into the new bundle.  
3. **Re‑signs** the bundle ad‑hoc (`codesign --force --sign -`).  
4. **Removes** the quarantine flag (`xattr -drs com.apple.quarantine`).  
5. **Verifies** the bundle (`codesign --verify --deep --strict`).  

> **Result:** You now have a patched CrossOver bundle that can run Endfield with the required anti‑cheat patches.

> **Tip:** If you ever need to revert, keep a backup of the original `CrossOver.app` before running the script.

---

### 5. Create the bottle

A *bottle* is a separate Wine prefix that holds the game’s files, registry, and runtime state.

```bash

# Create a new bottle named "Arknights Endfield"

./scripts/create-bottle.sh "Arknights Endfield"
```bash

The script:

- Creates `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/`.  
- Writes a default `cxbottle.conf` with the recommended graphics backend (`d3dmetal`) and DLSS settings.  
- Sets the default Windows version to **Windows 11 Pro** (required for the int3 hack).  

> **Tip:** You can edit the bottle’s settings later via the CrossOver GUI (Configuration → Advanced Settings).

---

### 6. Install the game

The game is installed via the **Gryphline launcher** that ships with the patched CrossOver.

1. Open the patched CrossOver (`CrossOver_Endfield_Patch.app`).  
2. In the bottle list, select **Arknights Endfield** → **Install Application into Bottle**.  
2. Download the Windows launcher from <https://endfield.gryphline.com> (or use the one bundled with the bottle).  
3. In CrossOver, click **Install Application into Bottle**, point to the downloaded `.exe`, and let the installer run.  
4. Log in to your Gryphline account when prompted. The launcher will download the game assets and create the necessary shortcuts.

> **Note:** The launcher’s Chromium/QtWebEngine renderer crashes under the GUI “Start” button. Use the **direct `wine` command** (see *Running the Game* section) to avoid this issue.

---

### 7. Run the game

#### Preferred method (launcher)

```bash

# Launch the game from the patched CrossOver GUI

# (the launcher window will appear briefly, then close)

# In the bottle’s page, click **Start** → choose **Launch with DirectX 11**.

```bash

If the launcher window closes immediately, use the **direct Wine command**:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Why this works:** The direct path bypasses the broken Chromium/QtWebEngine renderer that crashes when launched via the GUI.

#### Alternative: Direct launch (unsupported)

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Caution:** Direct launches may stop at a black screen on recent game builds; the launcher is the recommended method.

---

## Debugging & Logging

### Enable detailed logging

```bash

# Light debug (errors only)

WINEDEBUG=err+all ./scripts/launch-endfield.sh

# Full debug (all Wine channels)

WINEDEBUG=+all ./scripts/launch-endfield.sh
```bash

The script writes logs to `~/endfield-debug/<timestamp>/cxlog.txt`.  
You can also set the `CX_LOG` environment variable to control where the log goes:

```bash
export CX_LOG="$HOME/debug.log"
./scripts/launch-endfield.sh
```bash

### Common log locations

| Log file | Description |
|----------|-------------|
| `~/endfield-debug/<ts>/cxlog.txt` | Full CrossOver log (process, module, SEH, etc.). |
| `~/Library/Logs/DiagnosticReports/*.ips` | Crash reports generated by macOS. |
| `~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf` | Bottle configuration (backend, DLSS, MSync, etc.). |

---

## Common Issues & Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **CrossOver bundle “damaged and can’t be opened”** | Bundle seal broken after manual edits. | Re‑run `swap-into-crossover.sh` (it re‑signs and re‑quarantines). |
| **Game crashes immediately after launch** | Missing or mismatched `ntdll.so` / `kernel32.dll` modules. | Verify the three patched modules are present in `.../lib/wine/...` and that the bundle is re‑signed. |
| **White/blank screen after launch** | Game defaults to DirectX 12 (vkd3d) which fails under CrossOver 26.3. | In the launcher, select **Launch with DirectX 11** (or set `-force-d3d11` in the launch script). |
| **Launcher window disappears instantly** | Chromium/QtWebEngine renderer crash (known issue). | Use the direct `wine` command shown above, or start the game directly from the launcher’s **Start** button (if it appears). |
| **Performance is low (≤30 FPS)** | Memory pressure or high resolution. | Close background apps, lower render scale, enable DLSS/TAAU, or lower texture quality. |
| **Game freezes after a few minutes** | Memory leak in the emulator’s lookup tables. | Apply **FEX patch 0005** (commit 0005) and **FEX patch 0003** (writable/executable pages). Re‑run the game. |
| **`WINEDEBUG` output is empty** | You are launching via the GUI “Start” button. | Use the direct `wine` command shown above, or enable `CX_LOG` to capture logs. |

### ACE‑related errors

*If you see “driver error 13” or “unimplemented function … aborting”* – this indicates that the ACE anti‑cheat is still failing to load its kernel driver. The **stage‑1 Rosetta fixes** (NOP‑skip and privileged‑instruction fix) are required; make sure they are applied to the Wine build before deploying.

---

## ARM64 Notes (if you are using a native ARM64 CrossOver)

- The int3 hack (`#ifdef __x86_64__`) only compiles for x86_64 builds. A native ARM64 CrossOver will **not** contain the patch, so the game will still crash.  
- The recommended path is to run **CrossOver under Rosetta 2** (x86_64 build) – this is the only configuration that currently works.

---

## Related Documentation

| Topic | Link |
|-------|------|
| Full installation guide | [installation.md](installation.md) |
| Graphics back‑ends & performance tuning | [graphics-performance.md](graphics-performance.md) |
| Troubleshooting common failures | [troubleshooting.md](troubleshooting.md) |
| Performance on 16 GB Macs | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| ACE anti‑cheat details | [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) |
| NotProton / Steam integration | [notproton.md](notproton.md) |
| Launcher QtWebEngine crash | [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) |
| Rosetta 2 & Windows spoofing | [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) |
| Runtime format & capabilities | [finewine-runtime-format.md](finewine-runtime-format.md) |

---

## Quick Reference Cheat‑Sheet

```bash

# 1️⃣ Install dependencies

brew install bison mingw-w64 mingw-w64-x86_64/meson pkg-config freetype gnutls sdl2

# 2️⃣ Clone & build Wine

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all   # or the step‑by‑step version

# 3️⃣ Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# 4️⃣ Create bottle & install game

./scripts/create-bottle.sh "Arknights Endfield"

# (then use CrossOver GUI → Install Application into Bottle)

# 5️⃣ Run the game (preferred)

# - Open CrossOver → select bottle → Start → Launch with DirectX 11

# OR

# Direct launch (if GUI
