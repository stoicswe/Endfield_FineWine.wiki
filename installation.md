# Endfield_FineWine — Installation & Setup Documentation

**Arknights: Endfield** on Apple Silicon macOS via a custom-patched CrossOver Wine.

> **⚠️ Important:** This project provides patches to CrossOver's Wine, scripts, and documentation to enable the game. You must supply your own licensed copies of CrossOver, the game, and (optionally) Apple's Game Porting Toolkit. This documentation assumes you have a basic familiarity with the command line and macOS.

---

## 1. Overview

Endfield_FineWine combines **two Rosetta 2 signal-handling fixes**, a port of the `dw-proton` anti-cheat patches, and surgical module swaps into CrossOver to bring **Arknights: Endfield** to near-native macOS performance. The solution works by:

- Fixing Rosetta 2's handling of multi-byte `0F 1F` NOPs and privileged `mov cr3` instructions in `EndfieldBase.dll` and the ACE kernel driver.
- Porting 17 `ntoskrnl.exe` em-backports and the `KiUser*Dispatcher` int3 spoof from the `dw-proton` project.
- Swapping three core Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver.
- Applying an `LC_RPATH` correction so D3DMetal/DXMT initializes correctly.

> **Scope:** Compatibility work only — no in-game advantage, no modified game logic, no DRM circumvention. Running in an unsupported configuration may violate the game's Terms of Service.

---

## 2. System Requirements & Prerequisites

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **Hardware** | Apple Silicon Mac (M1/M2/M3/M4) | MacBook Pro M4 Pro / M4 Max (12‑core / 24 GB+) |
| **macOS** | 15 (Sequoia) or newer | 27.0 (or 26.5) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) | — |
| **CrossOver** | Licensed 26.3 (from codeweavers.com) | 26.3 |
| **Xcode CLT** | `xcode-select --install` | — |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) | — |
| **Disk / time** | ~5 GB for build tree | ~5 GB, build ~10 min on 10‑core M4 |
| **The game** | Licensed Arknights: Endfield (Gryphline) | — |
| **GPTK4** *(optional but highly recommended)* | — | Apple Game Porting Toolkit 4 for 120 FPS, ~50 % RAM reduction |

> **⚠️ MacBook Air is OFF‑LIMITS** — no active cooling; sustained Rosetta translation generates intense heat (≈90 °C) and thermal throttling.

---

## 3. Installation Methods

### 3.1 Using the FineWine Patcher.app (Recommended)

The Patcher provides a GUI that automates the entire flow: build patched Wine, deploy into CrossOver, create the bottle, and install the game.

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Open `FineWine Patcher.app`** and follow the on‑screen steps:
  - **Create Patched Copy…** produces a patched CrossOver with the necessary Wine modules.
  - **Automated Setup…** does a fresh install: creates the patched copy, optionally installs Apple's GPTK4 / D3DMetal 4 (you mount the *"Evaluation environment for Windows games …"* DMG), asks you to download the Gryphline installer, reviews bottle settings (Windows 11 64‑bit, D3DMetal, MetalFX/DLSS, MSync), creates the bottle, and starts the installer.
3. **Launch the game** from the Gryphline launcher, choosing **Launch with DirectX 11** from the dropdown next to **Start**.

> The patcher can also install GPTK4 if you mount the Apple DMG first — it is never bundled or redistributed.

### 3.2 Manual Build & Installation (Full Control)

> This method is for users who prefer to audit every step or customize the deployment.

#### 3.2.1 Install Dependencies

```bash

# Rosetta 2 (required for x86_64 Wine under Apple Silicon)

softwareupdate --install-rosetta --agree-to-license

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config flex
brew install freetype gnutls molten-vk sdl2
```bash

#### 3.2.2 Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### 3.2.3 Build the Patched Wine

```bash

# One‑shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step‑by‑step (useful for troubleshooting)

./scripts/build-wine.sh deps       # Homebrew deps
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

> **Notes:**
> - No `cx-llvm` / `win32on64` needed — Endfield is 64‑bit only, so this builds a 64‑bit‑only Wine with the standard toolchain.
> - The build is intentionally minimal (no bundled fonts/TLS/graphics libs). Only 3 core modules are swapped later.

#### 3.2.4 Deploy Patched Modules into CrossOver

```bash

# Scripted (recommended) — creates /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# Manual (audit‑friendly)

# 1. Copy CrossOver so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Swap the 3 patched modules (move originals aside as backups)

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Add rpath for ntdll.so (required for D3DMetal/DXMT)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re‑seal the bundle (ad‑hoc signature; keeps CodeWeavers signatures intact)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### 3.2.5 Create the Bottle & Install the Game

```bash

# Create the bottle (Windows 11 64‑bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh    # "Arknights Endfield": Win11 64‑bit, D3DMetal + DLSS + MSync

# Then install the Gryphline launcher into the bottle via CrossOver GUI:

# CrossOver → Arknights Endfield → Install Application into Bottle

# (or use the CLI: wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe)

# Log in, let the launcher download the game.

```javascript

> **⚠️ Order matters:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher. Stock CrossOver stamps launchers with its own bundle identifier; a bottle made in the stock app keeps opening the stock app. Delete any stock launchers (`~/Applications/CrossOver/…`) and re‑create from the patched copy.

#### 3.2.6 Run the Game

- **Primary method:** Open the Gryphline launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11** from the dropdown next to **Start**.
- **Direct launch (unsupported, reference only):**

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is **not supported** and can stop at a black window on recent game builds.

---

## 4. Dependency Installation Details

| Dependency | Install Command | Purpose |
|------------|----------------|---------|
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | Enables x86_64 → arm64 translation for the patched Wine. |
| **Homebrew** | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` | Package manager for build tools. |
| **bison** | `brew install bison` (≥ 3.0 required; system bison is 2.3) | Needed for `configure` of Wine source. |
| **mingw-w64** | `brew install mingw-w64` | Cross‑compiler for Windows‑ish DLLs (used by Wine). |
| **meson** | `brew install meson` | Build system for some Wine components. |
| **pkg-config** | `brew install pkg-config` | Library detection during Wine build. |
| **flex** | `brew install flex` | Required by Wine's `lex` files. |
| **freetype** | `brew install freetype` | Font rendering for Wine. |
| **gnutls** | `brew install gnutls` | TLS library used by Wine. |
| **molten-vk** | `brew install molten-vk` | Vulkan‑on‑Metal layer (bundled by CrossOver). |
| **sdl2** *(optional)* | `brew install sdl2` | Used by some Wine test suites. |

> **Verify:** `which bison` must **not** return `/usr/bin/bison` (the system one). If it does, `export PATH="$(brew --prefix bison)/bin:$PATH"` before running `./scripts/build-wine.sh`.

---

## 5. Verification Steps

After installation, confirm the following:

1. **Patched app launches** — open `/Applications/CrossOver_Endfield_Patch.app`. It should not report “damaged” and should show the CrossOver logo.
2. **Bottle exists** — in CrossOver, under **Bottles**, you should see **Arknights Endfield** (Windows 11 64‑bit).
3. **Graphics backend is set** — bottle → Advanced Settings → Graphics should show `D3DMetal` (or `DXMT` if you chose that path).
4. **MSync is enabled** — bottle → Advanced Settings → MSync should be **on** (default).
5. **Game launches** — from the Gryphline launcher, choose **Launch with DirectX 11**. The game should reach the login screen.
6. **Debug log (optional):** Run with `DEBUG=light ./scripts/launch-endfield.sh` to capture only Wine errors (lightweight enough to leave on while playing).

> If the game stops at a black window, see the **Troubleshooting** section below.

---

## 6. Troubleshooting — Common Installation Issues

| Issue | Likely Cause | Fix |
|-------|--------------|-----|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Bundle seal broken or quarantine xattr present. | Run: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **Game opens stock CrossOver instead of patched** | Bottle/launcher created in stock CrossOver. | Delete stock launchers (`~/Applications/CrossOver/…`), re‑create bottle and launcher from `CrossOver_Endfield_Patch.app`. |
| **Black screen on launch
