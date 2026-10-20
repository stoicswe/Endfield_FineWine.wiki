# Endfield_FineWine — Installation Documentation

**Arknights: Endfield on Apple Silicon macOS via a custom-patched CrossOver Wine**

> ⚠️ **Important:** These patches are provided as-is. Using this tool is your choice, and you take on the risks associated with running the game's anti-cheat on macOS. This project does **not** bypass anti-cheat; it adjusts the CrossOver environment so Endfield's anti-cheat services can run uninterrupted. Running the game in an unsupported configuration may violate its Terms of Service. See the [LICENSE](LICENSE) for details.

---

## 1. Overview

Endfield_FineWine is a set of **patches to CrossOver's Wine** (LGPL), plus **scripts and documentation** to build and deploy them. It allows **Arknights: Endfield** to run on Apple Silicon Macs by fixing:

- Two novel Rosetta 2 signal-handling bugs (multi-byte `0F 1F` NOP faults and privileged `mov cr3` classification)
- A port of the Linux dw-proton anti-cheat patches (17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC timing)
- Surgical module replacement into CrossOver (only 3 Wine modules are swapped)

### What this project does NOT contain or redistribute

- CrossOver (you bring your own licensed copy)
- Wine source/binaries (built locally from CrossOver source)
- Apple's Game Porting Toolkit (GPTK) / D3DMetal
- The Arknights: Endfield game itself

---

## 2. Supported Platform

| Platform | Supported? | Notes |
|----------|-----------|-------|
| **macOS Apple Silicon (M-series)** | ✅ Yes | Required |
| macOS Intel | ❌ No | Not supported |
| Windows | ❌ No | Not applicable |
| Linux | ❌ No | Not applicable |

**Tested on:** Apple M4 Pro (macOS 27.0, CrossOver 26.2/26.3), M3 (macOS 26.5), and base M4 with 16 GB RAM.

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** It has no active cooling. Sustained Rosetta 2 translation causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## 3. System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series) |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **Build time** | ~10–60 min (depends on CPU cores; 1.5–2.5 h cold on CI runners) |
| **The game** | Licensed Arknights: Endfield, installed via the Gryphline launcher |

---

## 4. Installation Methods

Endfield_FineWine is **not** a pip, conda, or Docker package. It is a source-based project for macOS that builds patched Wine modules and deploys them into a copy of CrossOver.

| Method | Best for | Difficulty |
|--------|----------|------------|
| **Release Patcher** (recommended) | Most users; fastest setup | Easy |
| **Manual Source Build** | Developers, auditors, custom forks | Advanced |

> [!NOTE]
> `pip`, `conda`, and `docker` installation methods are **not applicable** to this project. There are no Python packages, Conda recipes, or Dockerfiles. Installation is performed via `git clone` and shell scripts on macOS.

---

## 5. Method A — Release Patcher (Recommended)

The easiest path is to use the pre-built patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### 5.1 Download the release

1. Go to the [Endfield_FineWine releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the latest **`FineWine Patcher.app`** (or the latest release asset).
3. Releases and nightlies also ship **`Arknights.Endfield.app.zip`** — the double-clickable launcher alias. Extract it and drop it next to the patched app.

### 5.2 Run the patcher

1. Double-click **`FineWine Patcher.app`**.
2. Follow the on-screen prompts to:
  - Select your CrossOver 26.3 installation
  - Apply the patched Wine modules
  - Optionally install Apple's GPTK4 / D3DMetal (you must mount the *"Evaluation environment for Windows games …"* DMG yourself; the patcher reads it but never bundles or redistributes it)
3. The patcher creates a double-clickable **`Arknights Endfield.app`** next to the patched CrossOver.

### 5.3 Launch

- Double-click **`Arknights Endfield.app`** to open the Gryphline launcher through the direct Wine path.
- Install, update, and start the game from the launcher.
- To start the game directly (once installed), use `scripts/launch-endfield.sh`.

---

## 6. Method B — Manual Source Build

Use this method if you want to audit the patches, build from a fork, or customize the deployment.

### 6.1 Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 6.2 Install system prerequisites

```bash

# 1. Install Rosetta 2 (required for x86_64 Wine under Apple Silicon)

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Install build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config
```python

> [!IMPORTANT]
> Homebrew's `bison` must be **version 3.0 or newer** and must appear **before** macOS's system `bison` (2.3) on your `PATH`. Verify with:
> ```bash
> which bison   # must NOT be /usr/bin/bison
> bison --version   # must be ≥ 3.0
> ```

### 6.3 Build the patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

Or step-by-step if something needs attention:

```bash
./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> [!NOTE]
> No `cx-llvm` or `win32on64` is needed. Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.

### 6.4 Deploy into CrossOver

#### Scripted deployment (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
3. Optionally applies GPTK4's D3DMetal if `GPTK_DIR` is set
4. Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`
5. Re-seals the bundle with an ad-hoc signature
6. Verifies the bundle
7. Moves it to `/Applications/CrossOver_Endfield_Patch.app`
8. Creates a double-clickable **`Arknights Endfield.app`** beside it

#### Manual deployment

If you prefer to audit each step:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle and verify BEFORE first launch

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!WARNING]
> Do not launch the patched bundle before it passes `codesign --verify --deep --strict`. A broken seal causes macOS to flag the app as "damaged" and SIGKILL every binary inside it.

### 6.5 Create the bottle and install the game

```bash

# Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh
```bash

Then install the Gryphline launcher:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Open **CrossOver_Endfield_Patch.app** → **Arknights Endfield** → *Install Application into Bottle*
3. Or from the command line:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
4. Keep the default install location, log in, and let the launcher download the game.

> [!TIP]
> `UPDATE=1 ./scripts/create-bottle.sh` re-applies settings to an existing bottle. If the launcher crashes under Rosetta with leftover Wine processes, use:
> ```bash
> MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
> ```

### 6.6 Launch the game

**Option 1 — Double-click the launcher alias (recommended)**

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

Or double-click **`Arknights Endfield.app`** (created next to the patched app). This opens the Gryphline launcher via the direct Wine path.

> [!NOTE]
