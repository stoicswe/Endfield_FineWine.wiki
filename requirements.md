# Requirements

This page details everything you need to get **Arknights: Endfield** running on an Apple Silicon Mac through a custom‑patched CrossOver Wine. Follow the steps in order; the “Quick Start” section uses the **Patcher.app** GUI, while the “Manual Build and Installation” section gives a fully auditable, script‑driven workflow.

---

## Overview

Arknights: Endfield is a Unity IL2CPP game that uses the **ACE (Anti‑Cheat Expert)** kernel driver. The only supported way to run it on macOS is to:

1. Build a **64‑bit‑only patched CrossOver Wine** (the “DIY FOSS” build) that runs under **Rosetta 2** on Apple Silicon.  
2. **Swap** the three core Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of the official CrossOver app.  
3. Create a **bottle** named *Arknights Endfield* with the proper graphics backend (`d3dmetal` or `dxmt`) and the required DLL overrides.  
4. Install the game via the **Gryphline launcher** (or launch directly with `-force-d3d11`).  

The “Getting Started” section below walks you through both the **quick‑start GUI** and the **manual, auditable build** process.

---

## Hardware & System Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series) – **Intel Macs are not supported**. |
| **macOS** | **15 (Sequoia) or newer** – tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required for the x86_64 Wine build; enable with `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (or 27‑Preview) – a licensed copy from <https://www.codeweavers.com/crossover>. |
| **Disk space** | ~5 GB for the build tree; the build itself takes ~10 min on an M4, longer on fewer cores. |
| **RAM** | 16 GB is the minimum; 24 GB or more gives comfortable headroom. |
| **Cooling** | An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required. MacBook Air is **off‑limits** (no active cooling). |

> **⚠️** The game’s RAM usage can climb to 11 GB+; ensure you have enough free memory before launching.

---

## Software Requirements

| Tool | Minimum version | How to obtain |
|------|----------------|---------------|
| **CrossOver** | 26.3 (or 27‑Preview) | Purchase from <https://www.codeweavers.com/crossover> or use a licensed trial. |
| **Homebrew** | latest | <https://brew.sh> (Apple Silicon: `/opt/homebrew`). |
| **Xcode Command Line Tools** | latest | `xcode-select --install`. |
| **Git** | any recent version | Pre‑installed on macOS; otherwise `brew install git`. |
| **Python 3** | 3.9+ | `brew install python`. |
| **Bash / Zsh** | default macOS shell | No extra steps needed. |
| **Optional – GPTK4** | Apple Game Porting Toolkit 4 (macOS 27) | Download from <https://developer.apple.com/games/game-porting-toolkit/> (requires Apple ID). Not bundled; you must supply the DMG yourself. |

---

## Quick Start (GUI)

> **Prerequisite:** You already have a **licensed CrossOver 26.3** installed and the **Patcher.app** (the latest release) downloaded from the project’s releases page.

1. **Open Patcher.app** → *Create Patched Copy…*  
  - The app will download the latest CrossOver source, apply all patches, and produce a new bundle named `CrossOver_Endfield_Patch.app`.  
  - A progress window shows the build steps; when finished you have a **self‑signed, ad‑hoc signed** CrossOver bundle that contains the patched Wine modules.

2. **Automated Setup…** (optional)  
  - Choose the CrossOver version you want to patch.  
  - The app can optionally install **Apple’s GPTK4 / D3DMetal 4** (you must mount the “Evaluation environment for Windows games …” DMG yourself).  
  - It creates a new bottle named **Arknights Endfield** with the following defaults:  
    - Windows 11 64‑bit  
    - Graphics backend: **D3DMetal** (or **DXMT** if you prefer)  
    - DLSS: **TAAU** (or **AMD FSR3** on stock DXMT)  
    - MSync: **enabled**  

3. **Create the bottle** (if you skipped the automated setup)  
   ```bash
   ./scripts/create-bottle.sh          # “Arknights Endfield” bottle
```bash
  - The script sets `CX_GRAPHICS_BACKEND=dxmt` (or `d3dmetal`) and configures the bottle for DLSS/FSR3 and MSync.  
  - You can override any setting via environment variables or by editing `cxbottle.conf` later.

4. **Install the game**  
  - Open the patched CrossOver → *Arknights Endfield* bottle → **Start** → **Install Application into Bottle**.  
  - Point the installer to the Gryphline Windows launcher you downloaded from <https://endfield.gryphline.com>.  
  - The launcher will download the game files into the bottle; once finished you can launch the game directly.

5. **Launch the game**  
  - Use `scripts/launch-endfield.sh` **or** the launcher’s **Start** button.  
  - The script adds `-force-d3d11` (or you can select “Launch with DirectX 11” in the launcher).  

> **⚠️** If the launcher window closes immediately, start the game via the direct wine path (see *Run the Game* section).

---

## Manual Build and Installation

> This section gives a **complete, reproducible** workflow that you can audit step‑by‑step. It is the same process the Patcher.app performs under the hood.

### 1. Dependencies

| Category | Packages (Homebrew) | Notes |
|--------|-------------------|---------|
| **Mac** | Apple Silicon (M‑series) | Rosetta 2 required. |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | Needed for the x86_64 Wine build. |
| **CrossOver** | 26.3 (licensed) | Must be installed before you can swap modules. |
| **Xcode CLT** | latest | `xcode-select --install`. |
| **Git** | any recent version | `brew install git` if missing. |
| **Bash / Zsh** | default | No extra setup. |
| **Python** | 3.9+ | `brew install python`. |
| **Bison** | ≥ 3.0 | `brew install bison` (must be first on `$PATH`). |
| **Mingw‑w64** | latest | `brew install mingw-w64`. |
| **Meson** | latest | `brew install meson`. |
| **Pkg‑config** | latest | `brew install pkg-config`. |
| **Flex** | latest | `brew install flex`. |
| **Bison** | ≥ 3.0 (already listed) | Required for the Wine build scripts. |
| **Optional – GPTK4** | Apple Game Porting Toolkit 4 | Download the DMG from Apple’s site; mount it and note the path to `redist/lib/external`. |

> **⚠️** The `win32on64` compiler is **not** needed – the game is 64‑bit only, so a standard 64‑bit Wine build suffices.

### 2. Cloning and Building Locally

```bash

# 1️⃣ Clone the repo (replace <your-fork-url> with your fork or the upstream)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2️⃣ Install build dependencies

brew install bison mingw-w64 meson pkg-config flex

# 3️⃣ Build the patched Wine (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all
```bash

**What the script does**

| Step | Command (inside `scripts/build-wine.sh`) | Purpose |
|------|------------------------------------------|---------|
| **deps** | `./scripts/build-wine.sh deps` | Installs Homebrew packages (bison, mingw‑w64, meson, …). |
| **fetch** | `./scripts/build-wine.sh fetch` | Downloads CrossOver 26.3 source (~142 MB) and initializes a git repo. |
| **apply** | `./scripts/build-wine.sh apply` | Applies all 24 patches (Rosetta‑2 fixes, dw‑proton backports, etc.). |
| **configure** | `./scripts/build-wine.sh configure` | Runs `./configure` with `--enable-win64` (64‑bit only) under `arch -x86_64`. |
| **build** | `./scripts/build-wine.sh build` | Compiles the patched Wine (≈10 min on an M4). |

> **Tip:** If you see “Your bison version is too old”, make sure the Homebrew `bison` (3.x) is first on your `$PATH` (`which bison` should point to `/opt/homebrew/bin/bison`).

### 3. Deploy into CrossOver (scripted – recommended)

```bash

# 1️⃣ Copy the official CrossOver.app into a staging folder

cp -a /Applications/CrossOver.app build/CrossOver_patched.app

# 2️⃣ Swap the three patched modules into the new bundle

./scripts/swap-into-crossover.sh
```text

**What the script does**

| Action | Explanation |
|--------|-------------|
| **Copy** | Makes a pristine copy of `CrossOver.app` so the original stays untouched. |
| **Module swap** | Replaces `lib/wine/x86_64-unix/ntdll.so`, `lib/wine/x86_64-windows/kernel32.dll`, and `lib/wine/x86_64-windows/ntoskrnl.exe` with the freshly built patched versions. |
| **RPATH fix** | Adds `@loader_path/../../../lib64` to `ntdll.so` so `cxcompatdb.so` can find its `libgnutls.30.dylib`. |
| **Re‑sign & reseal** | Uses `codesign --force --sign -` and removes quarantine attributes so macOS will allow the bundle to launch. |
| **Verification** | Runs `codesign --verify --deep --strict` and prints “patched app verifies”. |

> **⚠️** The script **must** be run **after** the Wine build (step 2) and **before** you create the bottle. It works on any macOS version that supports SIP (the default on macOS 15+).

### 4. Manual Deploy (if you prefer to do it yourself)

```bash

# 1️⃣ Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2️⃣ Define paths

CXR="$APP/Contents/SharedSupport/CrossOver"
BUILD_ROOT="$(pwd)/build/wine-build64"

# 3️⃣ Swap the three patched modules (backup originals)

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 4️⃣ Copy the new modules

cp "$BUILD_ROOT/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$BUILD_ROOT/dlls/kernel32/x86_64-windows/kernel32.dll"   "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$BUILD_ROOT/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 5️⃣ Fix the rpath on ntdll.so (required for cxcompatdb)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 6️⃣ Re‑sign the bundle (ad‑hoc signature)

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

> **Why re‑sign?** macOS treats any bundle whose inner Mach‑O files are unsigned as “damaged”. Stripping the quarantine xattr and re‑signing the outer bundle restores the seal without breaking the embedded CodeWeavers signatures.

---

## 5. Create the Bottle and Install the Game

### 5.1 Create the bottle (scripted)

```bash

# Create a bottle named "Arknights Endfield"

./scripts/create-bottle.sh
```bash

**What the script does**

| Setting | Value (default) | How to change |
|---------|----------------|---------------|
| **Bottle name
