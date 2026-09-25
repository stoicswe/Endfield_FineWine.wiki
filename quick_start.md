# Quick Start — Endfield_FineWine Wiki

## Home Section

Welcome to the **Endfield_FineWine** wiki quick start guide. This page provides the fastest path to running **Arknights: Endfield** on your Apple Silicon Mac using a custom-patched CrossOver Wine. Follow the steps below to get the game running from a fresh system.

---

## 📋 Overview

This project provides a custom-patched CrossOver Wine build that enables Arknights: Endfield to run on macOS. The setup involves:

1. **Building a patched Wine** from source (or using the provided Patcher.app)
2. **Swapping patched modules** into a CrossOver copy
3. **Creating a Windows bottle** for the game
4. **Installing and launching** the game

> **⚠️ Important:** You must own a licensed copy of Arknights: Endfield and CrossOver. This project only provides compatibility patches — it does not include, redistribute, or bypass any licensed software.

---

## 🛠️ Prerequisites

### Hardware

- **Apple Silicon Mac** (M-series chip: M1, M2, M3, or M4)
- **macOS 15 (Sequoia) or newer** — tested on macOS 27.0 and 26.5
- **Active cooling required** — MacBook Air is not supported (thermal throttling)

### Software

- **CrossOver 26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Rosetta 2** — required for running x86_64 Wine under macOS
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- **Xcode Command Line Tools**
  ```bash
  xcode-select --install
```bash
- **Homebrew** — package manager for macOS
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### Disk & Time

- **~5 GB** free disk space for the build tree
- **~20–60 minutes** build time on a 10-core M4 Mac
- Licensed copy of **Arknights: Endfield**

---

## 🚀 Two Setup Paths

Choose your preferred method:

### **Method A: Using Patcher.app** *(Easier, recommended for most users)*

The `Patcher.app` (a SwiftPM-based GUI tool) automates the entire build, swap, and deployment process.

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Open Patcher.app** and follow the on-screen prompts.
3. The app will:
  - Build the patched Wine from source
  - Swap in the 3 core modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
  - Code-sign the patched CrossOver bundle
  - Create the game bottle and configure graphics settings
4. **Launch the game** from the patched CrossOver application.

### **Method B: Manual Build and Installation** *(Full control, for learning/troubleshooting)*

Use this method if you want to understand every step or if Patcher.app doesn't work with your setup.

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash

# One-step build (fetches, patches, configures, and builds)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Install build dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit Wine under Rosetta
./scripts-build-wine.sh build      # Compile with make -j
```bash

> **⚠️ Common issue:** Ensure `bison ≥ 3.0` is on your PATH before building:
> ```bash
> which bison          # Must NOT be /usr/bin/bison (v2.3)
> brew install bison   # If needed, then reorder PATH
> ```

#### Step 3: Deploy Patched Wine into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Or manual (auditable)

# 1. Copy CrossOver.app to a staging location

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Swap the 3 patched modules

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Add rpath for ntdll.so (enables D3DMetal backend)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the bundle (critical — prevents "damaged" error)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 4: Create the Bottle and Install the Game

```bash

# Create a Windows 11 64-bit bottle named "Arknights Endfield"

./scripts/create-bottle.sh

# Then install the Gryphline launcher:

# 1. Download the Windows launcher from endfield.gryphline.com

# 2. In CrossOver, select "Arknights Endfield" bottle → Install Application

# 3. Point to the downloaded .exe, keep default install location

# 4. Log in and let the launcher download the game

```javascript

#### Step 5: Run the Game

```bash

# Using the launch script (recommended — handles debug logging, graphics args)

./scripts/launch-endfield.sh

# Or manually from CrossOver GUI:

# 1. Open CrossOver_Endfield_Patch.app

# 2. Select "Arknights Endfield" bottle

# 3. Double-click GRYPHLINK (the launcher)

# 4. Use the dropdown next to "Start" → "Launch with DirectX 11"

# (the plain Start button uses Vulkan, which is experimental)

```text

---

## 📦 What the Patched Wine Includes

The build produces a **64-bit-only Wine** (x86_64, running under Rosetta 2) with these key modifications:

| Module | Purpose |
|---|---|
| `ntdll.so` | Rosetta 2 signal fixes: `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`; QPC timing for `NtDelayExecution` |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof (defeats ACE tpshell environment probe) |
| `ntoskrnl.exe` | 17 emulated kernel backports (ACE driver calls: `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, etc.) |

All other Wine modules (graphics, audio, window management) remain stock CodeWeavers binaries, which provide D3DMetal, MetalFX, and other macOS graphics infrastructure.

---

## 🎮 Launch Options & Graphics Backend

### 1. **Always use "Launch with DirectX 11"** — Endfield defaults to Vulkan/DX12, which fail under CrossOver 26.3 (white/blank screen). The Gryphline launcher's dropdown next to Start → "Launch with DirectX 11" passes `-force-d3d11`.

2. **Graphics backend selection** (in CrossOver Advanced Settings):
  - **D3DMetal** (recommended) — DirectX 11 → Metal, full DLSS/MetalFX support
  - **DXMT** — good for DX11, also supports DLSS toggle
  - **DXVK** — DX10/11 → Vulkan → MoltenVK (extra hop, no DLSS)
  - **Auto** — CrossOver chooses based on bottle config

3. **Enable DLSS (MetalFX) and MSync** in the bottle's Advanced Settings — these are set by `create-bottle.sh` but can be toggled later.

4. **If a game update resets the renderer** to Vulkan/DX12 → white screen returns. Re-select "Launch with DirectX 11" in the launcher.

---

## ⚠️ Common Quick-Start Pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| **"
**"CrossOver_Endfield_Patch is damaged and can't be opened"** | Bundle seal broken or quarantine xattr present | (especially `com.apple.provenance`) | Run: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then re-sign: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
|
|White/blank screen at launch| Game defaulting to Vulkan/DX12 instead of DX11| Use launcher's "Launch with DirectX 11" dropdown, or launch with `-force-d3d11` |
|
|ACE "driver error 13"| Patched modules not loaded or wrong CrossOver version| Ensure you're using the patched `CrossOver_Endfield_Patch.app`, not stock CrossOver. Verify swap was successful. |
|
|Black screen after FPS/V-Sync change (Vulkan mode)| MoltenVK swapchain recreation bug| Upgrade to MoltenVK 1.4.2 (scripts/package.sh), or play in DX (N/A) — 1 person1-1- (k) (-1-- (k) (for daughters) No change. | | 1-1. |. (for daughters)
