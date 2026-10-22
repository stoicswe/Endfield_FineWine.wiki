# Endfield_FineWine Installation Documentation

## Overview

**Endfield_FineWine** is a compatibility layer that enables running *Arknights: Endfield* on Apple Silicon macOS through a custom-patched CrossOver Wine. This documentation provides comprehensive installation instructions, system requirements, and troubleshooting guidance.

> **⚠️ Important:** This is **not** a pip/conda installable package. The project involves building patched Wine from source, deploying modules into CrossOver, and creating game bottles. See the [Project Information](#project-information) section for details.

---

## Project Information

| Field | Details |
|------|---------|
| **Name** | Endfield_FineWine |
| **Description** | Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). |
| **Dependencies** | [] (see System Requirements) |
| **README Content** | See [README.md](README.md) for full project overview |

### Key Features

- Runs Arknights: Endfield on Apple Silicon Macs through patched CrossOver Wine
- Patches VMProtect/TenProtect protector layer (`EndfieldBase.dll`)
- Ports dw-proton anti-cheat patches for ACE (Anti-Cheat Expert)
- Enables DirectX 11 rendering via DXMT or D3DMetal backends
- Optional Game Porting Toolkit 4 (GPTK4) integration for improved performance

---

## System Requirements

### Hardware

- **Mac:** Apple Silicon (M-series). Intel-based Macs are **not supported**.
- **macOS:** 15 (Sequoia) or newer recommended; tested on macOS 27.0 and macOS 26.5.
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)

### Software

| Requirement | Version | Notes |
|------------|---------|-------|
| **CrossOver** | **26.3** specifically | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match Wine 11.0 ABI. |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | Licensed Arknights: Endfield | Installed via Gryphline launcher into CrossOver bottle |

### Disk & Time

- **Disk:** ~5 GB for the build tree
- **Build time:** ~20–60 minutes depending on CPU cores

> **⚠️ MacBook Air is OFF-LIMITS** — no active cooling fans; sustained Rosetta translation generates intense heat.

---

## Installation Methods

### Method 1: Using the Patcher.app (Recommended)

The FineWine Patcher provides a graphical interface for building and deploying the patched CrossOver.

```bash

# 1. Download the Patcher

# 2. Open CrossOver_Endfield_Patch.app

# 3. Choose "Automated Setup…" which will:

# - Create the patched CrossOver copy

# - Optionally install Apple's GPTK4 / D3DMetal 4

# - Ask you to download the Gryphline installer

# - Create the bottle with proper settings

# - Start the installer

```text

**Manual Patcher Steps:**
1. Mount the *"Evaluation environment for Windows games …"* DMG if you want GPTK4
2. Use **Create Patched Copy…** to produce patched CrossOver
3. Use **Automated Setup…** for fresh install or **Manual Build and Installation** below

### Method 2: Manual Build and Installation

Follow these steps for a complete, auditable deployment.

#### 1. Build the Patched Wine

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, etc.
./scripts-build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts-build-wine.sh apply      # Git apply all 24 patches
./scripts-build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts-build-wine.sh build      # make -j
```yaml

**Build Notes:**
- No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only
- Build is intentionally minimal (no bundled fonts/TLS/graphics libs)
- Only 3 core modules will be swapped into CrossOver
- Patch set details: [patches/README.md](../patches/README.md)

#### 2. Deploy into CrossOver

**Scripted (Recommended):**
```bash
./scripts/swap-into-crossover.sh
```bash
This copies `/Applications/CrossOver.app` into a staging folder, swaps in patched modules, re-seals the bundle, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

**Manual:**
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

# Re-seal the outer bundle and verify

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### 3. Create the Bottle and Install the Game

```bash

# Create the bottle with the patched app (after patching)

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Then install the Gryphline launcher into it:

# - Download the Windows launcher from endfield.gryphline.com

# - Use CrossOver → Arknights Endfield → Install Application into Bottle

# (or: /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe)

# - Keep default install location, log in, and let the launcher download the game

```javascript

> **⚠️ Critical:** CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it. Delete any stock CrossOver launchers from `~/Applications/CrossOver/…` and re-create from the patched app.

#### 4. Run the Game

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**To install or update the game:** Open the Gryphline launcher from the patched CrossOver's bottle page (**Start**). If its window closes immediately, start it through the direct wine path:

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Dependency Installation

### Homebrew Packages

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison
```text

### CrossOver License

Purchase and install a licensed copy of CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). The installation will place the app at `/Applications/CrossOver.app`.

---

## Platform-Specific Instructions

### macOS (Apple Silicon)

This is the primary supported platform. Follow the manual or patcher methods above.

**Key macOS-specific notes:**
- Rosetta 2 is required for x86_64 Wine under arm64 macOS
- `arch -x86_64` must be used when configuring Wine
- Code-signing and quarantine removal are critical steps
- GPTK4/D3DMetal 4 is optional but highly recommended for performance

### Linux (Not Primary Target)

The project's primary focus is macOS, but the Wine build may work on Linux. The dw-proton patches originated on Linux, and some components (ntoskrnl em-backports, int3 hacks) are shared.

> **Note:** Linux setup is not covered in detail here; the project documentation focuses on the macOS workflow.

---

## Verification Steps

After installation, verify the game runs correctly:

```bash

# Launch the game

./scripts/launch-endfield.sh

# Expected: Game reaches login screen, renders through D3DMetal/DXMT

# Check for:

# - No "CrossOver_Endfield_Patch is damaged" error

# - Game launches past the ACE anti-cheat checks

# - Graphics render (DX11 mode with -force-d3d11)

# - FPS counter visible (use GFXARGS=-force-d3d11 for DXMT)

```text

**Success Indicators:**
- Game launches and reaches the login screen
- ACE anti-cheat passes (no driver-error-13)
- Unity engine initializes (`unityplayer.dll`, `GameAssembly.dll`)
- Graphics render through D3DMetal or DXMT backend
- Login screen is visible and interactable

---

## Troubleshooting

### Common Issues

| Issue | Resolution |
|------|-----------|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle. If you edited files manually, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13"** | Verify the patched `ntdll.so`/`ntoskrnl.exe` are loading; ensure you launched the *patched* app, not stock CrossOver |
| **Clicking bottle program opens stock CrossOver** | Delete stock app launchers from `~/Applications/CrossOver/…`, then create bottle and install launcher **from `CrossOver_Endfield_Patch.app`** |
| **White/blank screen after game update** | Game reset renderer to DirectX 12. **Fix:** Run in DirectX 11 — use launcher's "Launch with DirectX 11" dropdown or `-force-d3d11` flag |
| **Game runs but launcher crashes (QtWebEngine)** | Use direct wine path: `"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Black screen with DLSS on DXMT 0.80** | CrossOver 26.3's bundled DXMT 0.80 has NGX resource-parameter bug. Use **TAAU** or **AMD FSR3** with that build. DLSS works only with DXMT NGX fix (see [technical.md](technical.md#dlss-under-dxmt-stock-and-patched-builds)) |
| **Memory-pressure freeze on 16 GB Mac** | Quit other apps before playing. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for details. If swap climbs past ~6 GB with free memory near zero, force-quit and relaunch |

### Debug Logging

```bash

# Light log (Wine errors only - safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine call with debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "$TARGET"
```bash

---

## Related Documentation

- **[installation.md](installation.md)** — Full requirements, building patched Wine, deploying, bottle creation, running, debug logging
- **[graphics-performance.md](graphics-performance.md)** — Graphics backends (D3DMetal/D
