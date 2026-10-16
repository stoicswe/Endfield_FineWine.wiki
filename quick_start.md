# Quick Start

*Home > Endfield_FineWine*  

This page shows how to get **Arknights: Endfield** running on an Apple Silicon Mac using a custom‑patched CrossOver Wine. Follow the steps in order; each builds on the previous one.

---  

## Overview

Arknights: Endfield is a Unity IL2CPP game that uses **ACE (Anti‑Cheat Expert)**.  
On macOS it cannot run with stock CrossOver because:

- The game’s anti‑tamper (`EndfieldBase.dll`) raises an illegal‑instruction fault on Rosetta 2.  
- ACE’s kernel driver (`ACE‑BASE.sys`) is not present in Wine, so the user‑mode anti‑cheat cannot initialise.  

The **Endfield_FineWine** project provides:

1. **Two Rosetta 2 signal‑handling fixes** that let the protector run.  
2. **Stage‑2 dw‑proton patches** that stub the missing `ntoskrnl.exe` kernel functions ACE needs.  
3. **A minimal, 64‑bit‑only Wine build** that can be swapped into a copy of CrossOver.  

All of this is done **without bundling CrossOver, Wine, Apple’s Game Porting Toolkit, or the game** – you supply your own licensed copies.

---  

## Prerequisites

| Item | Minimum version | Notes |
|------|----------------|-------|
| **Mac** | Apple Silicon (M1/M2/M3/M4) | Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0) | Rosetta 2 must be enabled. |
| **Rosetta 2** | Enabled (`softwareupdate --install-rosetta --agree-to-license`) | The patched Wine is x86_64 and runs under Rosetta. |
| **CrossOver** | **26.3** (exactly) | The swapped modules must match the Wine 11.0 ABI. |
| **Xcode Command‑Line Tools** | `xcode-select --install` | Provides `make`, `gcc`, `clang`, etc. |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) | Install `bison`, `mingw-w64`, `meson`, `pkg-config`, `git`, `flex`, etc. |
| **Disk space** | ~5 GB for the source tree + build artefacts | Build time ≈ 10 min on an M4, longer on fewer cores. |
| **The game** | Licensed copy of **Arknights: Endfield** | You must own the game; the project does not redistribute it. |

> **⚠️** A MacBook Air is **off‑limits** – it has no active cooling and will overheat quickly under Rosetta translation.

---  

## 1. Using the Patcher.app

The **Patcher.app** (found in the `patcher-app` folder) automates most of the work:

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
   The release also ships `Arknights.Endfield.app.zip` – a double‑clickable launcher alias that you can drop next to the patched app.

2. **Run the Patcher** (double‑click). It will:

  - Create a copy of your CrossOver installation (`CrossOver_Endfield_Patch.app`).  
  - Apply the two Rosetta 2 fixes and the dw‑proton anti‑cheat patches.  
  - Re‑sign the bundle and remove the quarantine attribute.  
  - Generate a double‑clickable **`Arknights Endfield.app`** launcher next to the patched CrossOver.

3. **Launch** `Arknights Endfield.app`. The installer creates the game’s bottle, installs the Gryphline launcher, and drops the game into the bottle.

> **Tip:** If you prefer a manual approach (see §2), skip the Patcher and follow the manual steps.

---  

## 2. Manual Build and Installation

### 2.1 Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2.2 Install dependencies

```bash

# Rosetta 2 (if not already enabled)

softwareupdate --install-rosetta --agree-to-license

# Homebrew packages

brew install bison mingw-w64 meson pkg-config git flex
```bash

### 2.3 Build the patched Wine

```bash

# One‑shot build (recommended)

./scripts/build-wine.sh all
```bash

If you want to see each step:

```bash
./scripts/build-wine.sh deps      # install Homebrew deps
./scripts/build-wine.sh fetch     # download CrossOver 26.3 source (~142 MB)
./scripts/build-wine.sh apply     # apply all 24 patches
./scripts/build-wine.sh configure # 64‑bit only, under arch -x86_64
./scripts/build-wine.sh build     # make -j (≈10 min on M4)
```bash

> **Note:** The build produces a **64‑bit‑only** Wine (`wine64`). No `win32on64` or custom clang is required – the game is 64‑bit only.

### 2.4 Deploy the patched Wine into CrossOver

The script `scripts/swap-into-crossover.sh` does everything automatically:

```bash
./scripts/swap-into-crossover.sh
```bash

What the script does (for reference):

| Step | Action |
|------|--------|
| 1 | Copy the original `CrossOver.app` to `CrossOver_Endfield_Patch.app`. |
| 2 | Replace `lib/wine/x86_64-unix/ntdll.so`, `lib/wine/x86_64-windows/kernel32.dll`, and `lib/wine/x86_64-windows/ntoskrnl.exe` with the patched binaries. |
| 3 | Re‑sign the outer bundle (`codesign --force --sign -`). |
| 4 | Remove the quarantine attribute (`xattr -drs com.apple.quarantine`). |
| 5 | Verify the bundle (`codesign --verify`). |

If you prefer a **manual** deployment, see §2.5 below.

### 2.5 Manual deployment (audit‑friendly)

```bash

# 1️⃣  Copy CrossOver (must be 26.3) so the original stays untouched

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2️⃣  Set variables

CXR="$APP/Contents/SharedSupport/CrossOver"   # CrossOver root inside the bundle
BUILD_ROOT="$(pwd)/build/wine-build64"          # where the patched Wine lives

# 3️⃣  Swap the three patched modules

for f in ntdll.so kernel32.dll ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
  cp "$BUILD_ROOT/dlls/ntdll/ntdll.so"                     "$CXR/lib/wine/x86_64-unix/ntdll.so"
  cp "$BUILD_ROOT/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
  cp "$BUILD_ROOT/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
done

# 4️⃣  Add the required rpath to ntdll.so (so cxcompatdb can find libgnutls)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5️⃣  Re‑sign the bundle (ad‑hoc signature is enough)

codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
echo "Patched bundle verified."
```bash

> **Why re‑sign?** macOS will refuse to launch a bundle whose inner executables lack a valid signature. Stripping the seal would cause every binary to be killed with exit 137.

### 2.6 Create the game bottle

```bash

# Create a bottle named "Arknights Endfield" (Windows 11 64‑bit)

./scripts/create-bottle.sh
```bash

The script:

- Sets the bottle name.  
- Configures the bottle for **D3DMetal** (the recommended backend).  
- Enables **MSync** and **DLSS** (via MetalFX) as required.  

If you later need to change the backend or disable MSync, you can re‑run the script with environment variables:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh   # disable MSync for this bottle
```bash

### 2.7 Run the game

**Option A – Launcher app (recommended)**  

Double‑click `Arknights Endfield.app` that the Patcher or installer created next to `CrossOver_Endfield_Patch.app`.  
It opens the Gryphline launcher via the **direct wine path**, bypassing the CrossOver GUI’s `Start` button (which crashes the launcher’s Chromium renderer).

**Option B – Direct launch (skip the launcher)**  

```bash

# Using the script (handles wineserver cleanup, debug logging, etc.)

./scripts/launch-endfield.sh
```bash

or invoke wine directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **Important:** Do **not** enable NVIDIA DLSS in the in‑game graphics settings – it will cause a black screen. Use **TAAU** or **AMD FSR3** for upscaling instead.

---  

## 3. Debug Logging

To capture a detailed log:

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

You can also pass `--debugmsg` to the `wine` binary directly:

```bash
"$CXR/bin/wine" --debugmsg err+all --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

Logs are written to `~/endfield-debug/<timestamp>/` and can be attached to bug reports.

---  

## 4. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **CrossOver_Endfield_Patch is damaged and can’t be opened** | Bundle seal broken (missing ad‑hoc signature) | Re‑run `./scripts/swap-into-crossover.sh` (it re‑signs) or manually run `codesign --force --sign - --preserve-metadata=entitlements <app>` |
| **Exit 137 / “killed”** | Bundle signature invalid or quarantine attribute still present | Remove quarantine: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then re‑sign |
| **ACE “driver error 13” returns** | Patched `ntoskrnl.exe` not loading or wrong bottle backend | Verify you launched the **patched** CrossOver (`CrossOver_Endfield_Patch.app`) and that the bottle’s `CX_GRAPHICS_BACKEND` is set to `d3dmetal` or `dxmt` |
| **Launcher window opens then closes instantly** | Chromium/QtWebEngine renderer crash under Wine (known issue) | Use the **direct wine path** launcher (`Arknights Endfield.app`) or start the game with `scripts/launch-endfield.sh` |
| **White / blank screen after a game update** | Game reverted to Vulkan/DX12 renderer | In the launcher, select **“Launch with DirectX 11”** (or start the game with `-force-d3d11`) |
| **Vulkan mode black screen after changing FPS or V‑Sync** | Swapchain recreation bug in bundled MoltenVK | Upgrade to MoltenVK 1.4.2 (the script does this automatically) or stay in DirectX 11 |
| **Game freezes with sound still playing** | Memory‑pressure freeze (CPU‑bound) | Quit other apps, free memory, then relaunch. See [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for details. |
| **`err:ntoskrnl:KeBugCheckEx 65636157 …`** | New ACE‑CORE driver bugcheck (fixed in downstream fork) | Ensure you have the latest `ace-core` patches (see [14‑ace-core-regression.md](14-ace-core-regression.md)) and that `lsass.exe` is running (the stub from `ace-core/0007`). |

### Common “damage” fixes

- **Bundle repeatedly reports “damaged”** → run `./scripts/swap-into-crossover.sh` again; it re‑seals the bundle.  
- **Binary killed with exit 137** → the bundle’s signature is broken; re‑sign as shown in §2.5.  

---  

## 5. See also

- **[installation.md](installation.md)** – full requirements, build steps, and manual deployment details.  
- **[graphics-performance.md](graphics-performance.md)** – recommended graphics backend, DXMT vs D3DMetal, and performance tips.  
- **[troubleshooting.md](troubleshooting.md)** – deeper guide to common failures and how to capture logs.  
- **[14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured behaviour on 16 GB Macs, memory‑pressure freeze, and optimal settings.  
- **[13‑working‑solution.md](13-working-solution.md)** – the complete story of how the protector fault was solved.  

---  

*End of Quick Start*
