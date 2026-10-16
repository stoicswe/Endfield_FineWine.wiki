# Swapping into CrossOver

**Engineering Reference – Endfield_FineWine**  

> **Purpose:** Replace CrossOver’s bundled Wine with a custom‑patched version so that *Arknights: Endfield* can run on Apple Silicon macOS. The process involves building a patched Wine, swapping the required modules into a copy of CrossOver, re‑signing the bundle, and creating a dedicated bottle for the game.  

---  

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [Step 1 – Build the patched Wine](#step-1-build-the-patched-wine)  
3. [Step 2 – Deploy the patched Wine into CrossOver](#step-2-deploy-the-patched-wine-into-crossover)  
4. [Step 3 – Create the bottle and install the game](#step-3-create-the-bottle-and-install-the-game)  
5. [Step 4 – Run the game](#step-4-run-the-game)  
6. [Verified recipe (2026‑09)](#verified-recipe-2026-09)  
7. [Detailed walk‑through](#detailed-walk-through)  
7.1. [Build the patched Wine](#build-the-patched-wine)  
7.2. [Deploy the patched Wine into CrossOver](#deploy-the-patched-wine-into-crossover)  
7.3. [Create the bottle and install the game](#create-the-bottle-and-install-the-game)  
7.4. [Run the game](#run-the-game)  
8. [Troubleshooting](#troubleshooting)  
9. [References](#references)  

---  

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | 27 (Sequoia) or newer; tested on 26.5. |
| **Hardware** | Apple Silicon (M‑series) – M4 Pro, M3, M2, etc. |
| **CrossOver** | **26.3** (or 27 Preview). A licensed copy must be installed. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) – `brew install bison mingw-w64 meson pkg-config` |
| **Git** | Any recent version |
| **Build tools** | `make`, `gcc`, `clang` (the patched clang from `gcenx/wine/cx-llvm` or bundled in the source tarball) |
| **Disk space** | ~5 GB for the build tree; additional space for the CrossOver copy and bottle. |
| **SIP** | System Integrity Protection must be **disabled** for the bundle’s code‑signing step (see § 2.2). |

> **Note:** The patched Wine is **x86_64** (Rosetta 2) – it runs under Rosetta 2 on Apple Silicon. Native arm64 CrossOver is not supported for this workflow.  

---  

## Step 1 – Build the patched Wine

The repository ships a helper script that automates the whole build:

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all          # 1. deps → 2. fetch → 3. apply patches → 4. configure → 5. build
```bash

### What the script does

| Step | Description |
|------|-------------|
| **deps** | Installs required Homebrew packages (`bison`, `mingw-w64`, `meson`, `pkg-config`, …). |
| **fetch** | Downloads the CrossOver 26.3 source tarball (`crossover-sources-26.3.0.tar.gz`) and extracts it. |
| **apply** | Applies the 24 patches (stage 1 + stage 2) that fix Rosetta 2 signal handling, privileged‑instruction classification, and the dw‑proton anti‑cheat back‑ports. |
| **configure** | Runs `./configure` with `--enable-win64 --with-vulkan --disable-tests` (the build is 64‑bit‑only). |
| **build** | Compiles `wine64` and `wine32on64` using the patched clang/LLVM. |

> **Tip:** The build can take 20 – 60 minutes on an M4 Pro (12‑core) – longer on machines with fewer cores.  

### Manual build (optional)

If you prefer a step‑by‑step approach:

```bash
./scripts/build-wine.sh deps          # install deps
./scripts/build-wine.sh fetch         # download CrossOver source
./scripts/build-wine.sh apply         # apply all patches
./scripts/build-wine.sh configure     # 64‑bit only, under arch -x86_64
./scripts/build-wine.sh build         # make -j$(sysctl -n hw.ncpu)
```bash

### 1.1 Dependencies

```bash
brew install bison mingw-w64 meson pkg-config

# optional, but recommended:

brew install gnutls freetype sdl2
```python

> **Important:** Homebrew’s `bison` must be **≥ 3.0** and must be first on `$PATH` (`which bison` should point to `/opt/homebrew/bin/bison`).  

---  

## Step 2 – Deploy the patched Wine into CrossOver

CrossOver ships a script that automates the entire deployment. Run:

```bash
./scripts/swap-into-crossover.sh
```bash

### What the script does (high‑level)

1. **Copies** the installed `CrossOver.app` to a staging folder (`CrossOver_patched.app`).  
2. **Swaps** the three patched modules into the bundle’s `lib/wine` directory:  
  - `x86_64-unix/ntdll.so` (Rosetta 2 signal‑handling fixes)  
  - `x86_64-windows/kernel32.dll` (int3‑stub for `KiUser*Dispatcher`)  
  - `x86_64-windows/ntoskrnl.exe` (em‑backports for ACE)  
3. **Adds an `LC_RPATH`** to `ntdll.so` so that `cxcompatdb.so` can locate `libgnutls.30.dylib` in `lib64/`.  
4. **Re‑signs** the entire bundle with an ad‑hoc signature (`codesign --force --sign -`).  
5. **Removes** the quarantine attribute (`xattr -drs com.apple.quarantine`).  
6. **Verifies** the bundle (`codesign --verify --deep --strict`).  

### 2.1 Why re‑signing is required

CrossOver’s bundle is notarized and signed. After the module swap the inner Mach‑O files lose their original signature, causing macOS to treat the app as “damaged” and kill every binary inside. Re‑signing restores the bundle’s integrity while preserving the original CodeWeavers entitlements.  

### 2.2 Code‑signing & SIP

```bash

# After the swap, re‑sign the outer bundle (ad‑hoc signature)

codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app

# Remove quarantine so macOS will allow execution

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
```html

> **SIP note:** SIP protects only Apple‑preinstalled apps. User‑installed apps like CrossOver are not subject to SIP’s filesystem protection, but the **code‑signature** itself must be valid (or ad‑hoc) for the bundle to launch.  

---  

## Step 3 – Create the bottle and install the game

### 3.1 Create the bottle

```bash
./scripts/create-bottle.sh            # creates a bottle named "Arknights Endfield"
```bash

The script:

- Sets the graphics backend (`CX_GRAPHICS_BACKEND=dxmt` by default).  
- Enables **MSync** (`WINEMSYNC=1`) and **DLSS** (`DXMT_ENABLE_NVEXT=1`).  
- Optionally disables MSync for problematic bottles (`MSYNC=0`).  

You can also create a bottle manually via the CrossOver GUI:

1. Open CrossOver → *Bottles* → **New Bottle** → *Windows 11 64‑bit*.  
2. Name it **Arknights Endfield**.  
3. In *Advanced Settings → Graphics* select **DXMT** (or **D3DMetal** if you prefer).  
4. Tick **MSync** and **DLSS** (if using a patched DXMT build).  

### 3.2 Install the Gryphline launcher

*Via GUI:*  

1. In CrossOver, select **Arknights Endfield** → **Install Application into Bottle**.  
2. Point to the downloaded Windows launcher (`GRYPHLINK_<ver>.exe`).  
3. Accept defaults; the launcher will download the game files.  

*Via CLI (optional):*  

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<ver>.exe
```bash

---  

## Step 4 – Run the game

### 4.1 Launch via the generated app

The installer creates a double‑clickable **`Arknights Endfield.app`** next to the patched CrossOver bundle. Double‑click it to:

- Open the Gryphline launcher (via the direct `wine --cx-app` path).  
- Install / update / launch the game.  

### 4.2 Direct launch (bypass the launcher)

If you prefer to start the game directly (once installed):

```bash
./scripts/launch-endfield.sh
```bash

The script:

- Starts `wineserver` in the bottle.  
- Launches `Endfield.exe` with `-force-d3d11`.  
- Optionally enables debug logging (`DEBUG=light` or `DEBUG=1`).  

### 4.3 Debug logging

```bash
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only (low overhead)
DEBUG=1 ./scripts/launch-endfield.sh      # Full CrossOver log (heavy)
```bash

Logs are written to `~/endfield-debug/<timestamp>/cxlog.txt`.  

---  

## Verified recipe (2026‑09)

```bash

# 1️⃣ Build the patched Wine

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all          # deps → fetch → apply → configure → build

# 2️⃣ Deploy the patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# 3️⃣ Create the bottle (adjust backend if needed)

./scripts/create-bottle.sh            # creates "Arknights Endfield" bottle

# 4️⃣ Install the launcher (GUI or CLI)

# – GUI: CrossOver → Arknights Endfield → Install Application into Bottle

# – CLI (optional):

# ./scripts/create-bottle.sh          # already done

# ./scripts/launch-endfield.sh        # optional helper script

# 5️⃣ Run the game

./scripts/launch-endfield.sh          # launches with -force-d3d11

# or simply double‑click Arknights Endfield.app

```html

---  

## Detailed walk‑through

### 5.1 Build the patched Wine

1. **Clone the repo** (replace `<your-fork-url>` with your fork or the official repo).  

   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
```bash

2. **Run the build script**  

   ```bash
   ./scripts/build-wine.sh all
```bash

   The script will:  

  - Install Homebrew dependencies (`bison`, `mingw-w64`, `meson`, …).  
  - Download the CrossOver 26.3 source tarball.  
  - Apply the 24 patches (stage 1 + stage 2).  
  - Configure with `--enable-win64 --with-vulkan --disable-tests`.  
  - Compile `wine64` (and `wine32on64` if you need 32‑bit support).  

3. **Verify the build**  

   ```bash
   file $(which wine64)   # should show "Mach-O 64-bit executable x86_64"
```bash

### 5.2 Deploy the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

The script performs the following actions (see `scripts/swap-into-crossover.sh` for the exact commands):

| Action | Command (simplified) | Purpose |
|--------|----------------------|---------|
| **Copy** | `cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app` | Preserve the original CrossOver. |
| **Swap modules** | `cp patched/ntdll.so "$CXR/lib/wine/x86_64-unix/ntdll.so"`<br>`cp patched/kernel32.dll "$CXR/lib/wine/x86_64-windows/kernel32.dll"`<br>`cp patched/ntoskrnl.exe "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"` | Replace the three core modules with the patched versions. |
| **Add rpath** | `install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"` | Ensure `cxcompatdb.so` can locate `libgnutls.30.dylib`. |
| **Re‑sign** | `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app` | Fix the broken bundle signature after module replacement. |
| **Remove quarantine** | `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` | macOS will no longer block the app. |
| **Verify** | `codesign --verify --deep --strict CrossOver_Endfield_Patch.app` | Ensure the bundle is cryptographically valid before first launch. |

#### Verified recipe (2026‑09)

```bash

# 1️⃣ Build patched Wine (already done in Step 1)

# 2️⃣ Deploy

./scripts/swap-into-crossover.sh

# 3️⃣ Verify the bundle

codesign --verify --deep --strict CrossOver_Endfield_Patch.app && echo "✅ Bundle verified"
```bash

---  

## Step 3 – Create the bottle and install the game

### 5.3.1 Create the bottle

```bash
./scripts/create-bottle.sh
```bash

The script:

- Detects the installed CrossOver version.  
- Sets `CX_GRAPHICS_BACKEND=dxmt` (you can change this in `cxbottle.conf` later).  
- Enables **MSync** (`WINEMSYNC=1`) and **DLSS** (`DXMT_ENABLE_NVEXT=1`).  
- Writes the bottle configuration to `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/`.  

If you need a different backend (e.g., D3DMetal), edit `cxbottle.conf` after creation:

```bash

# Example: switch to D3DMetal

sed -i '' 's/CX_GRAPHICS_BACKEND=dxmt/CX_GRAPHICS_BACKEND=d3dmetal/' \
  ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```sql

### 5.3.2 Install the Gryphline launcher

*GUI method* (recommended):  

1. In CrossOver, select **Arknights Endfield** → **Install Application into Bottle**.  
2. Choose the downloaded launcher executable (`GRYPHLINK_<ver>.exe`).  
3. Accept the default install path (`C:/Program Files/GRYPHLINK/games/Arknights Endfield/`).  

*CLI alternative* (if you prefer a scripted approach):

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<ver>.exe
```bash

---  

## Step 4 – Run the game

### 4.1 Preferred method – the generated app

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

The app:

- Launches the Gryphline launcher via the **direct Wine path** (`wine --cx-app`).  
- Bypasses the CrossOver GUI “Start” button that crashes the launcher’s Chromium renderer.  

### 4.3 Direct launch (once the game is installed)

```bash
./scripts/launch-endfield.sh
```python

The script:

```bash

# !/usr/bin/env bash

set -euo pipefail

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BOTTLE="Arknights Endfield"

# Clean any stray wineserver processes

"$CXR/bin/wineserver" -k

# Launch with DX11 forced

"$CXR/bin/wine" --bottle "$BOTTLE" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

> **Debugging tip:** set `DEBUG=light` for Wine errors only, or `DEBUG=1` for the full CrossOver log.  

---  

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **CrossOver_Endfield_Patch.app is “damaged and can’t be opened”** | Bundle signature is broken (missing after module swap). | Re‑run `swap-into-crossover.sh` (it re‑seals the bundle) or manually re‑sign: `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **Exit 137 / “code has no resources but signature indicates they must be present”** | The bundle’s inner binaries were not re‑signed after the swap. | Run the full re‑sign step again: `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **`ntdll.so` fails to load `cxcompatdb.so`** | Missing `@loader_path/../../../lib64` rpath on `ntdll.so`. | Ensure the `install_name_tool` step was executed (the script does it automatically). |
| **Game crashes immediately after launch** | Wrong graphics backend or missing `-force-d3d11`. | Verify `CX_GRAPHICS_BACKEND` in the bottle (`cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf`). Use the launcher’s **Launch with DirectX 11** option or pass `-force-d3d11`. |
| **White/blank screen after a game update** | Renderer reset to Vulkan/DX12. | Re‑select **DirectX 11** in the launcher (dropdown next to the Start button) or launch with `-force-d3d11`. |
| **Launcher crashes and leaves orphaned Wine processes** | The CrossOver GUI’s *Start* button uses the QtWebEngine renderer, which crashes on macOS 15+. | Use the **double‑clickable `Arknights Endfield.app`** (created by the installer) or run `./scripts/launch-endfield.sh`. |
| **`KeBugCheckEx 0x65636157` after a late‑2026 update** | New ACE‑CORE kernel driver (`ACE-CORE*.sys`) introduced a new bugcheck. | Apply the downstream patches from `mary-ext/crossover-wine-endfield` (stage 2) – they already contain the fix for the return‑address check and the `lsass.exe` stub. |

---  

## References

- **Installation & dependencies** – see [installation.md](installation.md).  
- **Building the patched Wine** – [04‑building‑crossover‑wine.md](04-building-crossover-wine.md).  
- **Swapping into CrossOver** – [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md).  
- **Full working solution** – [13‑working‑solution.md](13-working-solution.md).  
- **Graphics & GPTK** – [06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md).  
- **Troubleshooting** – [troubleshooting.md](troubleshooting.md).  

---  

*End of documentation.*
