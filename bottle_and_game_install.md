# Endfield_FineWine — Installation Guide

**Arknights: Endfield on Apple Silicon macOS**

> [!WARNING]
> These patches for CrossOver are provided **as-is**. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).
>
> This project does **NOT** bypass anti-cheat, but rather adjusts the CrossOver environment to allow for Endfield's anti-cheat services to run uninterrupted. It is compatibility work — no in-game advantage, no modified game logic, no DRM circumvention.

---

## Table of Contents

- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Prerequisites](#prerequisites)
- [Installation Methods](#installation-methods)
  - [Method 1: FineWine Patcher.app (Recommended)](#method-1-finewine-patcherapp-recommended)
  - [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
- [Create the Bottle and Install the Game](#create-the-bottle-and-install-the-game)
- [Running the Game](#running-the-game)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

**Endfield_FineWine** provides the necessary compatibility edits needed to bring *Arknights: Endfield* to a near-native macOS gaming experience on Apple Silicon Macs. It consists of:

- **Patches** to CrossOver's (LGPL) Wine
- **Scripts** and **documentation** to build and deploy them
- A **GUI Patcher.app** for one-click deployment

This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

### What This Is

| Component | Description |
|---|---|
| **Patches** (`patches/`) | Modifications to Wine — **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project. |
| **Scripts** (`scripts/`) | Build, swap, bottle creation, and launch automation — [MIT](LICENSE) |
| **Documentation** (`docs/`) | Installation, technical, and troubleshooting guides — [MIT](LICENSE) |
| **Patcher.app** (`patcher-app/`) | GUI that mirrors the script's steps — bundles patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) |

### How It Works (Summary)

Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The solution combines two novel Rosetta 2 signal handling fixes, a port of the Linux dw-proton anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

---

## System Requirements

| Requirement | Minimum | Recommended | Notes |
|---|---|---|---|
| **Mac** | Apple Silicon (M-series) | M4 Pro (12-core, 24 GB) | **Intel is NOT supported** |
| **macOS** | 15 (Sequoia) | 27.0 (Tahoe) | Tested on 27.0 / 26.5 |
| **CrossOver** | 26.3 | 26.3 (licensed) | The swapped modules must match the build's Wine ABI |
| **Rosetta 2** | Required | Installed | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode CLT** | Required | Installed | `xcode-select --install` |
| **Homebrew** | Required | `/opt/homebrew` | Apple Silicon |
| **Disk Space** | ~5 GB | ~10 GB | Build tree + game + bottle |
| **Build Time** | ~2.5 h (3-vCPU CI) | ~10 min (10-core M4) | Cold build on fewer cores |

> [!IMPORTANT]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal-throttling into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

### Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3:

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + GPTK4 | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + GPTK4 | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

> [!NOTE]
> **Apple Game Porting Toolkit v4 (GPTK4) is highly recommended.** The 120 FPS benchmark and ~50% RAM reduction (~8–12 GB) were achieved with the GPTK4 patch installed. Running without GPTK4 can cause severe stuttering, lower framerates, and shader translation bottlenecks.

---

## Prerequisites

### 1. Install Rosetta 2

Rosetta 2 is required because the patched Wine is x86_64 and runs under translation on Apple Silicon:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Verify installation:

```bash
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Should report: Mach-O x86_64 (running under Rosetta 2)

```bash

### 2. Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

Verify:

```bash
xcode-select -p

# Should output: /Library/Developer/CommandLineTools

```bash

### 3. Install Homebrew (Apple Silicon)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Verify:

```bash
brew --version

# Should output: Homebrew X.Y.Z

which brew

# Should output: /opt/homebrew/bin/brew

```bash

### 4. Install Build Dependencies

```bash
brew install bison flex mingw-w64 meson pkg-config
```bash

> [!WARNING]
> **bison must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or configure dies with "Your bison version is too old". Verify with `which bison` — it must NOT be `/usr/bin/bison`.

### 5. Obtain Licensed Software

You must provide your own licensed copies of:

| Software | Source |
|---|---|
| **CrossOver 26.3** | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Arknights: Endfield** | [endfield.gryphline.com](https://endfield.gryphline.com) |
| **Apple Game Porting Toolkit 4** (optional, recommended) | [developer.apple.com/games/game-porting-toolkit/](https://developer.apple.com/games/game-porting-toolkit/) |

> [!NOTE]
> Apple's GPTK is **evaluation-only software** — download it yourself; you may not redistribute it. This repo cannot bundle it.

---

## Installation Methods

There are **two** installation methods available. This project is **not** distributed as a pip or conda package — it is a set of Wine patches and deployment scripts.

| Method | Best For | Time |
|---|---|---|
| **FineWine Patcher.app** | Most users — GUI, no developer tools needed | ~5 min |
| **Manual Build** | Auditing, customization, understanding the process | ~30–60 min |

---

### Method 1: FineWine Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

#### Steps

1. **Download the Patcher**
  - Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest `FineWine Patcher.app` release

2. **Install CrossOver 26.3**
  - Ensure you have a licensed CrossOver 26.3 installed at `/Applications/CrossOver.app`

3. **Run the Patcher**
   ```bash
   open "FineWine Patcher.app"
```bash
  - Follow the GUI prompts
  - The patcher will:
    - Copy CrossOver to `/Applications/CrossOver_Endfield_Patch.app`
    - Swap the 3 patched Wine modules
    - Re-seal the bundle with an ad-hoc signature
    - Verify the signature

4. **Optional: Install GPTK4**
  - Mount the *"Evaluation environment for Windows games 4.x"* DMG from Apple
  - In the patcher, enable the **GPTK4 / D3DMetal** optional step
  - The patcher reads the DMG you supplied (never redistributes it)

5. **Launch the Patched App**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash

---

### Method 2: Manual Build and Installation

For users who prefer a fully auditable, manual deployment.

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```python

#### Step 2: Build the Patched Wine

```bash
./scripts/build-wine.sh all
```python

This single command runs the full pipeline: deps → fetch source → apply patches → configure → build.

**Or run step-by-step** (useful if something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> [!NOTE]
> - **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang.
> - The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.

#### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**Manual deployment** (if you prefer to audit each step):

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are kept)

xattr -drs com.apple.quarantine "$APP"; xattr -
