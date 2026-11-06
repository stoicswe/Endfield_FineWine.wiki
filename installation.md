# Endfield_FineWine Installation Documentation

## Project Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables Arknights: Endfield to run on Apple Silicon macOS. This documentation covers the complete installation process, from building the patched Wine to deploying it and running the game.

> ⚠️ **Important:** This project does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must bring your own licensed copies of each.

---

## System Requirements

### Hardware

- **Apple Silicon Mac** (M-series chips: M1, M2, M3, M4)
- **Intel-based Macs are not supported**

### macOS

- **macOS 15 (Sequoia) or newer** recommended
- Tested on macOS 27.0 and macOS 26.5

### CrossOver

- **CrossOver 26.3 specifically** (licensed from CodeWeavers)
- The swapped modules must match the build's Wine 11.0 ABI

### Rosetta 2

- **Required** — the patched Wine is x86_64 and runs under Rosetta 2
- Install via: `softwareupdate --install-rosetta --agree-to-license`

### Homebrew

- **Required** for build dependencies
- Install from: [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`)

### Disk Space

- **~5 GB** for the build tree
- Build time: ~20–60 minutes on a 10-core M4

### The Game

- A licensed copy of **Arknights: Endfield**
- Installed via the Gryphline launcher into a CrossOver bottle

### GPTK4 (Highly Recommended)

- Apple's Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM)
- See [technical.md](technical.md) for details

---

## Installation Methods

### Method 1: Automated Setup (Recommended)

The **FineWine Patcher.app** provides a graphical interface for the entire installation process.

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Run **Automated Setup…** which will:
  - Create a patched CrossOver copy
  - Optionally install Apple's GPTK4 / D3DMetal 4
  - Ask you to download the Gryphline installer
  - Create the bottle in the patched app
  - Start the installer

3. Start the game from the Gryphline launcher with **Launch with DirectX 11**

### Method 2: Manual Build and Installation

For full control and auditability, follow these steps:

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

#### Step 2: Install Dependencies

```bash

# Xcode CLT

xcode-select --install

# Homebrew packages

brew install bison gnutls mingw-w64 meson pkg-config flex

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison
```bash

#### Step 3: Build the Patched Wine

**One-shot build:**
```bash
./scripts/build-wine.sh all
```bash

**Step-by-step build:**
```bash
./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

#### Step 4: Deploy into CrossOver

**Scripted (recommended):**
```bash
./scripts/swap-into-crossover.sh
```bash
This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the bundle, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

**Manual:**
```bash

# Copy CrossOver (must be 26.3)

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

# Add rpath for D3DMetal initialization

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 5: Create the Bottle and Install the Game

```bash

# Create the bottle with the patched app (after patching)

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Install the Gryphline launcher

# 1. Download Windows launcher from endfield.gryphline.com

# 2. Use CrossOver → Arknights Endfield → Install Application into Bottle

# (or use wine command: wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe)

# 3. Keep default install location, log in, and let the launcher download the game

```javascript

#### Step 6: Run the Game

**From the Gryphline launcher:**
1. Open the launcher from the patched CrossOver's bottle page (Start)
2. Choose **Launch with DirectX 11** from the dropdown next to Start

**Direct launch (unsupported, for reference only):**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Dependency Installation

### Homebrew Packages (macOS)

```bash

# Core build dependencies

brew install bison        # Must be ≥ 3.0
brew install gnutls       # Required for cxcompatdb
brew install mingw-w64     # Windows headers/libraries
brew install meson        # Build system
brew install pkg-config   # Package configuration
brew install flex         # Lexical analyzer

# Runtime dependencies (may already be installed)

brew install freetype
brew install sdl2
```bash

### Verification

After building, verify the patched Wine:

```bash

# Check Wine version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify patched modules are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Should show ntdll.so, kernel32.dll, ntoskrnl.exe

# Check bundle identifier

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleIdentifier

# Should show com.codeweavers.CrossOvEF

```text

---

## Platform-Specific Instructions

### macOS (Apple Silicon)

This is the primary supported platform. Follow the manual build steps above, ensuring:

1. **Rosetta 2 is installed** before building
2. **Build under `arch -x86_64`** (the configure step uses this shebang)
3. **CrossOver 26.3** is the installed base version
4. **The patched app has `com.codeweavers.CrossOvEF`** as its bundle identifier

### Windows

Not supported — Endfield_FineWine is designed specifically for Apple Silicon macOS with CrossOver Wine.

### Linux

Not applicable — this project targets macOS CrossOver Wine. Linux users should use dw-proton or GE-Proton directly.

---

## Troubleshooting Common Installation Issues

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Missing or broken code signature seal.

**Fix:** Re-run the swap script, which re-seals the bundle. If you edited files manually:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### "CrossOver.app is version X, expected 26.3"

**Cause:** CrossOver version mismatch — the swap needs a matching Wine ABI.

**Fix:** Install CrossOver 26.3 from CodeWeavers.

### ACE "driver error 13" comes back

**Cause:** Patched ntdll.so/ntoskrnl.exe aren't loading; launched from stock CrossOver app.

**Fix:** Always launch from `/Applications/CrossOver_Endfield_Patch.app`, not the stock CrossOver.

### Clicking a bottle's program opens the *stock* CrossOver

**Cause:** CrossOver stamps launchers with the creating app's bundle identifier.

**Fix:** Delete stock launchers from `~/Applications/CrossOver/` and re-create from `CrossOver_Endfield_Patch.app`.

### Black screen or game crashes on start

**Fixes:**
1. Verify launch options contain `-force-d3d11` (DirectX 12 is not supported)
2. Check debug log: `~/Library/Application Support/Steam/steamapps/compatdata/<AppID>/finewine-run.log`
3. Kill leftover wineserver processes:
   ```bash
   pkill -9 wineserver || true
   pkill -9 Endfield.exe || true
```bash
4. Verify patched app has all 3 modules

### Game runs but log shows `err:ntoskrnl:KeBugCheckEx 65636154`

**Note:** This is harmless for gameplay — ACE-CORE arms its process/thread/image callbacks and a background watchdog waits 1s, then bug-checks `ExitProcess()`-ing its `winedevice` host. The game plays normally.

### Launcher opens and then immediately closes

**Cause:** Gryphline launcher's Chromium/QtWebEngine renderer crashes on GUI path.

**Workaround:** Launch through the direct `wine` command instead of the GUI's Start button:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### White/blank screen after game update

**Cause:** Game update resets renderer to DirectX 12, which fails under CrossOver 26.3.

**Fix:** Re-select DirectX 11 — use the launcher's **Launch with DirectX 11** dropdown, or launch with `-force-d3d11`.

### DLSS turns scene black (DXMT 0.80 stock build)

**Cause:** DXMT 0.80 has an NGX resource-parameter bug.

**Fix:** Use **TAAU** or **AMD FSR3** with stock DXMT 0.80. For DLSS, a fix is proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).

---

## Verification Steps

After completing installation, verify the setup:

1. **Launch the game** from the Gryphline launcher with "Launch with DirectX 11"
2. **Check the graphics backend** — should show `using d3dmetal as the graphics backend` in logs
3. **Verify ACE anti-cheat passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` should load
4. **Check memory usage** — should be ~8–12 GB RAM on M4 Pro, ~16 GB on M4 with 16 GB unified memory
5. **Frame rate** — expect ~120 FPS on Max settings with DXMT + `-force-d3d11` + TAAU on M4 Pro

---

## Related Documentation

- [installation.md](installation.md) — Full requirements, building, deploying, bottle creation, running, debug logging
- [graphics-performance.md](graphics-performance.md) — Backend selection, GPTK4 upgrade, performance data
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — Memory-constrained Mac behavior
- [13-working
