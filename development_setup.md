# Endfield_FineWine – Development Documentation

*Arknights: Endfield* runs on Apple Silicon macOS under a custom‑patched CrossOver Wine.  
This repository contains the **patches**, **scripts**, **build system**, and **documentation** that make the game launchable on macOS.

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
3. [Project Structure & Architecture](#project-structure--architecture)  
4. [Coding Standards & Guidelines](#coding-standards--guidelines)  
5. [Build & Installation](#build--installation)  
6. [Testing Procedures](#testing-procedures)  
7. [CI/CD Pipeline](#cicd-pipeline)  
8. [Contribution Guidelines](#contribution-guidelines)  
9. [Debugging & Troubleshooting](#debugging--troubleshooting)  
10. [Build & Release Processes](#build--release-processes)  
11. [Code Review Procedures](#code-review-procedures)  
12. [Links to Development Tools](#links-to-development-tools)  
13. [Appendices](#appendices)  

---  

## 1. Overview

Arknights: Endfield is a Unity IL2CPP game that uses **ACE (Anti‑Cheat Expert)** and a VMProtect/TenProtect “tpshell” protector.  
On macOS it cannot run directly because:

- The **VMProtect/TenProtect protector** (`EndfieldBase.dll`) raises illegal‑instruction faults that Rosetta 2 cannot handle.  
- The **ACE kernel driver** (`ACE‑BASE.sys`) is unavailable in Wine.  

The solution is a **two‑stage** approach:

1. **Stage 1 – Rosetta 2 bug fixes** in Wine’s signal handling (`signal_x86_64.c`) to correctly skip multi‑byte NOPs and classify privileged instructions.  
2. **Stage 2 – dw‑proton patches** (int3‑stub, ntoskrnl em‑backports, QPC timing) that let the protected game pass ACE checks.

After these fixes the game launches, passes ACE, and renders through Apple’s **D3DMetal** (via DXMT or the bundled D3DMetal) into a playable state.

---  

## 2. Development Environment Setup

### 2.1 Prerequisites

| Tool | Minimum version | Install command |
|------|----------------|-----------------|
| **Homebrew** | 4.x | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Xcode Command Line Tools** | 15.x | `xcode-select --install` |
| **Git** | latest | pre‑installed with Xcode |
| **Bison** | ≥ 3.0 | `brew install bison` |
| **Mingw‑w64** | latest | `brew install mingw-w64` |
| **Meson** | latest | `brew install meson` |
| **Clang/LLVM** | 15.x (or the patched `cx-llvm` bottle – see §2.2) | `brew install clang` |
| **Python 3** | 3.11+ | `brew install python` |
| **Wine (optional for testing)** | 11.0+ | `brew install --cask wine-stable` (only for debugging) |
| **CrossOver** | 26.3 (or 27‑Preview) | download from <https://www.codeweavers.com/crossover> (licensed) |
| **Apple Silicon** | M‑series (M1/M2/M3/M4) | macOS 15 (Sequoia) or newer recommended |

### 2.2 Toolchain for Building Patched Wine

The **DIY FOSS build** produces an **x86_64** Wine binary that runs under **Rosetta 2** on Apple Silicon.  
The recommended recipe (sarimarton gist) is:

```bash

# 1️⃣ Install dependencies (see table above)

brew install bison mingw-w64 meson clang freetype gnutls molten-vk sdl2

# 2️⃣ Clone the CrossOver source (matching the installed version)

git clone https://github.com/Gcenx/winecx.git
cd winecx
git checkout crossover-wine   # branch that builds 64‑bit only

# 3️⃣ Ensure a recent bison is on PATH

export PATH="$(brew --prefix bison)/bin:$PATH"

# 4️⃣ Build the 64‑bit tree (no win32on64 needed for Endfield)

mkdir -p build/wine64 && cd build/wine64
CC=clang CXX=clang++ CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# 5️⃣ (Optional) Build the 32‑on‑64 tree if you need it for other games

mkdir -p build/wine32on64 && cd build/wine32on64
CC=clang CXX=clang++ CFLAGS="-g -O2" LDFLAGS="-Wl,-headerpad_max_install_names" \
../configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto \
  --without-krb5 --without-sane --without-vulkan --disable-vulkan_1 \
  --disable-winedbg --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```python

> **Important:** The build forces an **x86_64** Wine (`arch -x86_64 bash`) because the dw‑proton int3 hack is guarded by `#ifdef __x86_64__`. A native arm64 build would not compile the hack.

### 2.3 CrossOver Bundle Preparation

CrossOver’s bundle lives at:

```text
/Applications/CrossOver.app/
└─ Contents/
   └─ SharedSupport/
      └─ CrossOver/
         ├─ bin/                # wine64, wineserver, wineloader, wineloader‑preloader
         └─ lib/wine/           # 64‑bit PE + .so libraries (ntdll, kernel32, …)
         └─ lib64/              # apple_gptk payload (D3DMetal), MoltenVK, etc.
```bash

You **must not** modify the original bundle. Instead:

1. **Create a copy**  

   ```bash
   cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Swap the patched Wine binaries** (see §5).  

3. **Re‑sign and de‑quarantine** the new bundle (see §5).  

---  

## 3. Project Structure & Architecture

```yaml
Endfield_FineWine/
│
├─ patches/                     # Wine patches (stage1‑macos, stage2‑dwproton)
│   ├─ stage1-macos/            # Rosetta 2 NOP & privileged‑instruction fixes
│   └─ stage2-dwproton/           # dw‑proton ACE patches (int3, ntoskrnl backports, QPC)
│
├─ scripts/                     # All helper scripts
│   ├─ build-wine.sh            # deps → fetch → configure → build
│   ├─ swap-into-crossover.sh     # copy, replace, sign, seal
│   ├─ create-bottle.sh         # bottle creation (DXMT/D3DMetal)
│   ├─ launch-endfield.sh       # run with -force-d3d11, debug logging
│   └─ 01-capture-failure.sh    # capture logs for failure analysis
│
├─ patches/                     # (same as above, duplicated for convenience)
│
├─ docs/                        # Markdown documentation (this file)
│   ├─ 01-ace-anticheat-and-endfield.md
│   ├─ 02-dwproton-ace-patches.md
│   ├─ 03-crossover-wine-architecture.md
│   ├─ 04-building-crossover-wine.md
│   ├─ 05-swapping-into-crossover.md
│   ├─ 06-graphics-and-gptk.md
│   ├─ 07-rosetta-and-windows-spoofing.md
│   ├─ 08-risks-unknowns-open-questions.md
│   ├─ 09-implementation-roadmap.md
│   ├─ 08-risks-unknowns-open-questions.md
│   └─ 14-performance-on-16gb-macs.md
│
├─ patches/                     # (symlink to docs/patches for easy access)
│
└─ README.md                    # Quick‑start overview (already in repo)
```python

### 3.1 Key Files

| File | Purpose |
|------|---------|
| `scripts/build-wine.sh` | Full build pipeline (deps → fetch → configure → build). |
| `scripts/swap-into-crossover.sh` | Copies CrossOver, swaps the three patched modules, re‑signs, and creates the launcher alias. |
| `scripts/create-bottle.sh` | Generates a bottle (`Arknights Endfield`) with the correct graphics backend (`dxmt` or `d3dmetal`). |
| `scripts/launch-endfield.sh` | Starts the game with `-force-d3d11` and optional debug flags. |
| `patches/stage1-macos/` | Implements the two Rosetta 2 fixes (NOP‑skip, privileged‑instruction classification). |
| `patches/stage2-dwproton/` | dw‑proton ACE patches (int3‑stub, ntoskrnl em‑backports, QPC timing). |
| `patches/README.md` | Inventory of all patches, source references, and licensing notes. |

---  

## 4. Coding Standards & Guidelines

| Area | Guideline |
|------|-----------|
| **Naming** | Use `snake_case` for scripts, `PascalCase` for Swift classes, `camelCase` for C/C++ functions. Prefix private symbols with `_`. |
| **Comments** | Keep comments **short**, **focused**, and **inline** where the intent is not obvious. Use `//` for C/C++ and `//` for Swift. |
| **Error handling** | In Bash scripts, use `set -euo pipefail`. In C/C++/Swift, return error codes or use `Result`/`throw`. |
| **Logging** | Use `WINEDEBUG=+loaddll,+module,+ntoskrnl,+seh,+process` for detailed tracing. For script output, prefix with `[INFO]`, `[WARN]`, `[ERROR]`. |
| **Version control** | Commit **small, logical changes** (≤ 100 LOC). Reference the relevant issue or design doc in the commit message. |
| **Formatting** | Run `clang-format` (LLVM style) on C/C++/C# files; `black` for Python; `swiftformat` for Swift. |
| **Documentation** | Every public function must have a Doxygen/inline comment. Keep `README.md` up‑to‑date. |
| **Security** | Never commit signed binaries or private keys. All binaries must be built from source and signed with an ad‑hoc signature (`codesign --force --sign -`). |
| **Licensing** | All scripts and patches are MIT‑licensed. The patched Wine modules inherit Wine’s LGPL‑2.1‑or‑later license. |

---  

## 5. Build & Installation

### 5.1 Build the Patched Wine

```bash

# From the repository root

./scripts/build-wine.sh all
```bash

The script performs:

1. **Dependency installation** (`bison`, `mingw-w64`, `meson`, …).  
2. **Fetching** the CrossOver 26.3 source tarball.  
3. **Applying** all patches (`git apply`).  
4. **Configuring** with the appropriate flags (64‑bit only).  
5. **Compiling** (`make -j$(nproc)`).  

The output is a **stand‑alone `wine64` binary** plus the required `.so` libraries in `build/wine64/`.

### 5.2 Swapping the Patched Wine into CrossOver

```bash

# 1️⃣ Make a copy of the original CrossOver bundle

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Run the swap script (adjust paths if needed)

./scripts/swap-into-crossover.sh \
  --app /Applications/CrossOver_Endfield_Patch.app \
  --bottle "Arknights Endfield" \
  --backend dxmt          # or d3dmetal, depending on desired graphics path
```text

The script:

- Copies the original bundle to a new location.  
- Replaces `x86_64-unix/ntdll.so`, `x86_64-windows/kernel32.dll`, and `x86_64-windows/ntoskrnl.exe`.  
- Re‑applies the ad‑hoc code signature to the outer bundle (`codesign --force --sign -`).  
- Removes the quarantine attribute (`xattr -drs com.apple.quarantine`).  

### 5.3 Create the Bottle

```bash
./scripts/create-bottle.sh \
  --bottle "Arknights Endfield" \
  --backend dxmt          # or d3dmetal, see §6 for details
```bash

The script writes `cxbottle.conf` with the selected backend and sets `CX_GRAPHICS_BACKEND` accordingly.

### 5.4 Install the Game

1. Launch **CrossOver_Endfield_Patch.app** (the patched bundle).  
2. In the bottle UI, click **Install Application into Bottle** → select the downloaded **Arknights Endfield** installer.  
3. The launcher will download the game, install it into the bottle, and create the `Arknights Endfield.app` alias next to the patched CrossOver bundle.  

### 5.4.1 Direct Game Launch (optional)

If you prefer to bypass the launcher:

```bash
./scripts/launch-endfield.sh \
  --gfxargs "-force-d3d11" \
  --debugmsg "err+all"
```bash

The script handles `wineserver` cleanup, sets the graphics backend, and optionally enables full debug logging.

---  

## 6. Testing Procedures

### 6.1 Unit & Integration Tests

- **Script tests** – `./scripts/*.sh` are executed with `set -e` and `set -u`.  
- **Wine unit tests** – run `wine64` with `--test` flags provided by the CrossOver source (not part of this repo).  

### 6.2 Manual Functional Tests

| Test | Expected outcome | How to verify |
|------|------------------|---------------|
| **Protector fault (Stage 1)** | No stack‑overflow loop; game reaches ACE init. | Run `WINEDEBUG=+loaddll,+seh,+ntoskrnl ./scripts/launch-endfield.sh` and watch for `c0000005` → `collided unwind` → `stack overflow`. |
| **ACE driver load** | `ACE‑BASE.sys` loads, no “driver error 13”. | Look for `ACE‑BASE.sys` in `winedevice.exe` logs; verify `ACE‑Service64.exe` starts. |
| **Graphics backend** | Game renders at 120 FPS on Max settings (DXMT + `-force-d3d11`). | Use `top`, `vm_stat`, `ioreg` to monitor GPU utilisation and memory usage. |
| **Memory‑constrained Mac (16 GB)** | Game stays playable with Low/Medium settings; no permanent freeze. | Run on an M4 with 16 GB, monitor `swapusage` and `memory_pressure`. |
| **Launcher crash<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>: 0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000/<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>- :1x_16-1_1/- -w1-wine 1,-1:1--w1-S--6 -  _ack-1,- ,<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>--w1-w1-w1-1-field-1,-w1-1-51-6_2,---Sw-field-Endfield",1,---1,,,,,,,,. :1x1(-1,_wine - _wine--1, ,:1,-1:-3,-1_l1x1- -1, -: -,"1-: -:-x-`, _ 1,,,,, are of the of ,,,, are the, -: `ww --<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>- the_ 1-1-64_64-Sx- winew---1,1-1-64_64--1/-1-'1---w-161-/-w- 1-x_1, -1:- -- 1,,,,, are of the the, _-1,`  - - 16-  tsp 1, -  nts - , _-  - 1,),,,. of the-- 8-- ,,,, are of the , the, _wine--1,,,,,,: -:-_, 1,:-:  -  -  - 1_6w--:  `: _ 1 x1--  _, les  _ -  ACE--   _, 0x  -    t, - 1 de' -  stage--- , ):` of the   _  _` 1x  _,    `\n``` (  'est  ` 1x_`, .` - of the`, .e 1`\`"  ( the is - `wine````` is the  txt ``` (the-mode- ))) | 0x  ,,," 0x       d3d      d 1  ,  ` the  _  `       'th,  `  n  t     t-  `    _ de    ros  de    6,  n  `,,,,.,,,,,, ( 0x       nts 1x   1," 0x        (, are not only one of<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>- the_ 1x_6d11-/X-wine-wine--w1-13w--1 11 11-stage-  `- 1-1 1-,  , ,,. 16月,, _8_-  ,-, 0x_6_/6 - ,,. 0x  ', 2026,  - 0x_级 ,-, 0x_64- _, 0x_, + 1,  3<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>_16_-1x_6__1x_6_ x6---64_68) (  :xx--1F/1F16" (   the game-  `(13_nt? ,"wine"" (19:)
