# Endfield_FineWine — Arknights: Endfield on Apple Silicon Mac

*(Custom‑Patched CrossOver Wine)*  

## Table of Contents

1. [Overview](#overview)  
2. [Why This Is Needed](#why-this-is-needed)  
3. [System Requirements](#system-requirements)  
4. [Quick Start](#quick-start)  
  - 4.1 [Using the Patcher App](#4-1-using-the-patcher-app)  
  - 4.2 [Manual Build & Installation](#4.2-manual-build--installation)  
5. [Building CrossOver Wine from Source](#building-crossover-wine-from-source)  
6. [Deploying into CrossOver](#deploying-into-crossover)  
7. [Creating the Bottle & Installing the Game](#creating-the-bottle--installing-the-game)  
8. [Running the Game](#running-the-game)  
9. [Graphics & Performance](#graphics--performance)  
10. [Technical Architecture (Under the Hood)](#technical-architecture-under-the-head)  
11. [License](#license)  
12. [Credits](#credits)  
13. [Related Documentation](#related-documentation)  

---

## 1. Overview

`Endfield_FineWine` brings **Arknights: Endfield** to a near‑native macOS gaming experience by applying a set of patches to **CrossOver’s Wine** (CodeWeavers’ fork of Wine). It resolves three layers that previously blocked the game:

| Layer | Problem |
|---|---|
| **VMProtect / TenProtect (“tpshell”) protector** (`EndfieldBase.dll`) | Anti‑tamper exception loop before ACE even loads. |
| **ACE Anti‑Cheat Expert** (`ACE-Base.sys`, `ACE-Service64.exe`, kernel driver) | Kernel‑driver incompatibility under Rosetta 2. |
| **Graphics translation pipeline** (Unity IL2CPP → Metal) | DX12/Vulkan mismatch on macOS. |

The solution combines **two novel Rosetta 2 CPU bug fixes**, a port of **dw‑proton** anti‑cheat patches, surgical module swaps, and careful graphics‑backend handling.  

> ⚠️ These patches are provided **as‑is**. You own the game; running it may violate its Terms of Service – take your own risks.

---

## 2. Why This Is Needed

- **MacOS is hard:** CrossOver Wine on Apple Silicon runs an **x86_64 process translated by Rosetta 2**.  
- **Anti‑cheat is a wall:** ACE requires kernel exports (`ntoskrnl.exe`) that stock Wine lacks.  
- **No native arm64 support yet:** CodeWeavers plans to retire Rosetta ahead of macOS 28 (2027).  
- **Goal:** Make `Arknights: Endfield` launch, pass ACE, render through Apple’s **D3DMetal**, and reach the login screen.

Full engineering write‑up:  
- `[docs/technical.md]` – architecture deep dive  
- `[13-working-solution.md]` – how it works (resolved)  
- `[01-ace-anticheat-and-endfield.md]`, `[02-dwproton-ace-patches.md]`, `[03-crossover-wine-architecture.md]`, etc.

---

## 3. System Requirements

| Component | Requirement |
|---|---|
| **Hardware** | Apple Silicon (M‑series). Intel Macs **unsupported**. |
| **macOS** | 15 (Sequoia) or newer. Tested on 27.0 / 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3** (licensed from [codeweavers.com](https://www.codeweavers.com/crossover)). |
| **Xcode** | CLT or Homebrew (`xcode-select --install`). |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon `/opt/homebrew`). |
| **Disk / Time** | ~5 GB for build tree; build ~10 min on a 10‑core M4. Longer on fewer cores. |
| **Optional** | Apple’s **Game Porting Toolkit 4 (GPTK4)** for better performance (~120 FPS, ~50% less RAM). Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). |

### Notes

- **MacBook Air is OFF‑LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU/RAM bound.  
- **Preferred machine:** Apple **M4 Pro** (24 GB unified memory, macOS 27.0, CrossOver 26.2/26.3).  
- **Build target = CrossOver 26.3 source** (the release whose `CrossOver.app` is installed; source available).  

---

## 4. Quick Start

### 4.1 Using the Patcher App

1. Go to the latest release on the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Open **`PatcherApp/README.md`** (GUI) or follow the scripted flow below.  

#### Scripted “Automated Setup…” (recommended)

```bash
./scripts/AutomatedSetup.sh   # or run inside the GUI
```bash
This:
- Creates the patched CrossOver copy (`CrossOver_Endfield_Patch.app`).
- Offers optional **GPTK4 / D3DMetal** replacement.
- Creates the **“Arknights Endfield”** bottle (Windows 11 64‑bit, D3DMetal + DLSS + MSync).
- Installs the **Gryphline launcher** (`GRYPHLINK_<version>.exe`) and starts the installer.

#### Manual Build & Install

See Section [4.2] for full commands.

---

## 5. Building CrossOver Wine from Source

(Useful if you want to understand the minimal build or adapt it.)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Dependencies

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# 2. Configure (64‑bit only, Rosetta host)

./scripts/configure_wine.sh \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb --without-v4l2 \
  --without-gsm --without-quicktime --without-x

# 3. Build wine64

make -j$(sysctl -n hw.ncpu)

# 4. Build wine32on64 (win32on64 needs patched clang/LLVM – see risk #3)

mkdir -p "$BUILDROOT/wine32on64"
cd "$BUILDROOT/wine32on64"

# … same config but --enable-win32on64 ...

make -j$(sysctl -n hw.ncpu)
```python

⚠️ **Important:** `cx-llvm` (prebuilt patched clang) is gone from homebrew tap (issue #51). Compile the bundled `clang/llvm` from the source tarball if needed.

---

## 6. Deploying into CrossOver

Two ways: **scripted** or **manual**.

### 6.1 Scripted (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash
Copies the patched modules into a staging folder, swaps them into `/Applications/CrossOver_Endfield_Patch.app`, re‑seals, verifies, and moves it to place.

### 6.2 Manual

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
BOTTLE="Arknights Endfield"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Move originals aside

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32
