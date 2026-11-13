# Building Crossover Wine – Endfield FineWine

*Engineering Reference Section*

---

## Table of Contents

1. [Overview](#overview)  
2. [Why This Is Necessary](#why-this-is-necessary)  
3. [Project Scope & Ethics](#project-scope--ethics)  
4. [Hardware Requirements](#hardware-requirements)  
5. [Quick Start](#quick-start)  
6. [Step‑by‑Step Guide](#step-by-step-guide)  
  - [1. Using the Patcher App (Recommended)](https://github.com/stoicswe/Endfield_FineWine/releases)  
  - [2. Manual Build & Deployment](https://github.com/stoicswe/Endfield_FineWine)  
    - *Dependencies*  
    - *Cloning and Building Locally*  
    - *Swapping Modules Into CrossOver*  
    - *Creating the Bottle & Installing the Game*  
7. [Technical Architecture (Under the Hood)](#technical-architecture-under-the-hood)  
8. [Graphics Translation Pipeline](#graphics-translation-pipeline)  
9. [Optional GPTK4 / D3DMetal Upgrade]  
10. [Integration with NotProton & Steam Play](#integration-with-notproton--steam-play)  
11. [License](#license)  
12. [Troubleshooting Common Failures](#troubleshooting-common-failures)  
13. [References & Related Documentation](#references--related-documentation)  

---

## 1. Overview

Arknights: Endfield runs on Apple Silicon macOS under **CrossOver Wine**.  
Before launch, Endfield was rated *"Installs, Will Not Run"* because three layers blocked it:

| Layer | Component |
|---|---|
| 1. Protector | VMProtect/TenProtect (`EndfieldBase.dll`) |
| 2. Anti‑Cheat | ACE (Anti‑Cheat Expert) – `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` |
| 3. Rendering | Unity IL2CPP via DirectX 11 → Metal translation |

This repo provides **patches to CrossOver’s LGPL Wine**, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game – you bring your own licensed copies.

> ⚠️ These patches are provided as‑is. Running the game may violate its Terms of Service; take the risks yourself. See [LICENSE](LICENSE).

---

## 2. Why This Is Necessary

- **MacOS only:** CrossOver builds an x86_64 Wine process translated by **Rosetta 2** to ARM64.  
- **Two critical bugs** were discovered in `dlls/ntdll/unix/signal_x86_64.c`:  
  1. **Rosetta rejects plain NOP instructions** (`0F 1F`). VMProtect emits hundreds of thousands per launch; they cause an infinite SEH recursive fault loop before ACE even loads.  
  2. **Rosetta mis‑classifies privileged instructions** (`mov rbx, cr3`). ACE reads `mov cr3` as a probe and expects a `EXCEPTION_PRIV_INSTRUCTION`; instead it gets `EXCEPTION_ILLEGAL_INSTRUCTION`.  
- **Missing kernel exports** for the new `ACE-CORE*.sys` driver (see §14).  
- **No native arm64 Wine** yet – the current DIY build uses **x86_64 Wine under Rosetta 2**.

These issues are fixed by the **patched Wine modules** shipped in the FineWine project.

---

## 3. Project Scope & Ethics

- **Compatibility work only.** No modification of game logic or DRM circumvention.  
- You own the game; running it in an unsupported configuration may breach Endfield’s ToS – **your risk**.  
- Licensed copies of CrossOver, Wine, GPTK, and the game must come from their sources.  
- The source code of these tools is GNU GPL‑3.0-or-later; the `patches/` folder contains LGPL‑2.1‑or‑later Wine modifications owned by upstream authors.

[Full legal details](/patches/README.md)

---

## 4. Hardware Requirements

| Platform | Requirement | Notes |
|---|---|---|
| **CPU** | Apple M‑series (Intel not supported) | Tested on **M4 Pro** (12‑core), **M3** (8‑core), base M4 (16 GB). |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5 | Rosetta 2 required. |
| **RAM** | ~8–12 GB (fluctuates); 16 GB recommended for memory‑constrained machines. |
| **Disk** | ~5 GB for build tree; build takes ~10 min on 10‑core M4, longer on fewer cores (1.5–2.5 h cold CI run). |
| **Cooling** | Actively cooled Mac needed – MacBook Air has no fans and overheats. |

> 🔥 **⚠️ MacBook Air OFF‑LIMITS** – Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

---

## 5. Quick Start

![Build badge](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)  
![Nightly badge](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)  
![Wiki update badge](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)

Run the **latest release patcher** found on GitHub releases.

### Using the Patcher.app

1. **Create Patched Copy** → produces patched CrossOver on its own (progress window).  
2. **Automated Setup** → fresh install from selected CrossOver, optionally installs Apple’s GPTK4/D3DMetal, creates the bottle, and starts the installer.

> **Important:** Delete any program launchers created by the stock app (`~/Applications/CrossOver/…`) and recreate them from the patched copy.

See [docs/installation.md](docs/installation.md#5-run-the-game) for launch options.

---

## 6. Step‑by‑Step Guide

### 6.1 Using the Patcher App (Recommended)

#### Option A – GUI (FineWine Patcher.app)

- Download the latest **release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
- Open **FineWine Patcher.app** → select **Automated Setup…** → it creates `/Applications/CrossOver_Endfield_Patch.app`, offers optional GPTK4/D3DMetal, creates the “Arknights Endfield” bottle, and starts the installer.

#### Option B – Manual Build & Deployment

Follow the detailed manual steps below if you prefer a full audit trail.

---

### 6.2 Manual Build and Deployment

#### Dependencies

| Category | Required |
|---|---|
| **Mac** | Apple Silicon (M‑series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5 |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed from [CodeWeavers](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for build tree; build ~10 min on 10‑core M4, longer on fewer cores (1.5–2.5 h cold on 3‑vCPU CI runner) |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

# Or step by step (useful if something needs attention):

./scripts/build-wine.sh deps        # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

**Notes:**
- No `cx-llvm` / `win32on64` needed – Endfield is **64‑bit only**, so this builds a **64‑bit‑only Wine** with standard toolchain (sidesteps custom compiler).
- The build is intentionally minimal (no fonts/TLS/graphics libs). Only **three core modules** are swapped later.

#### Swapping Modules Into CrossOver

```bash
./scripts/swap-into-crossover.sh    # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app
```bash

This swaps the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into the target copy, adds `@loader_path/../../../lib64` rpath for `cxcompatdb.so`, re-seals the bundle, and verifies integrity.

#### Creating the Bottle & Installing the Game

```bash
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
UPDATE=1 ./scripts/create-bottle.sh # re-applies settings to an existing bottle
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh # disable MSync for a specific bottle
METAL_HUD=1 ./scripts/create-bottle.sh # enable Metal HUD overlay
```bash

Then install the **Gryphline launcher**:

- Download Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).  
- Use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or run the command line):

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is **not supported** and can stop at a black window on recent builds.

### 6.3 Manual Swap Instructions (for audit)

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver"

# Backup originals first

mv lib/wine/x86_64-unix/ntdll.so "$CXR/lib/wine/x86_64-unix/ntdll.so.cxorig"
mv lib/wine/x86_64-windows/kernel32.dll "$CXR/lib/wine/x86_64-windows/kernel32.dll.cxorig"
mv lib/wine/x86_64-windows/ntoskrnl.exe "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe.cxorig"

# Swap patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add @rpath for cxcompatdb.so (dxml dependency)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal outer bundle ad-hoc (nested CodeWeavers signatures kept)

xattr -drs com.apple.quarantine "$CXR"
xattr -rd com.apple.FinderInfo "$CXR"
codesign --force --sign - --preserve-metadata=entitlements "$CXR"
codesign --verify --deep --strict "$CXR" && echo "patched app verifies"
```bash

---

## 7. Technical Architecture (Under the Hood)

Curious how this works? Read **[docs/technical.md](docs/technical.md)** for the deep dive.

### Summary Flowchart

```python
Game (Endfield.exe)
 └─► Armor (VMProtect/TenProtect)
 └─► Rosetta 2 signal handling fixes (signal_x86_64.c)
 └─► ACE Anti‑Cheat (ACE-BASE.sys)
 └─► Kernel imports (17 ntoskrnl backports)
 └─► Graphics translation (DXMT / D3DMetal)
```python

### Two Novel Rosetta 2 Fixes (in `d
