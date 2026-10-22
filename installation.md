# Endfield_FineWine Installation Documentation

## Overview

Endfield_FineWine provides patches and tooling to run **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine. This is **not** a standard application install—it patches CrossOver's Wine engine to bypass compatibility barriers (VMProtect/TenProtect protector, ACE anti-cheat, graphics translation).

> **⚠️ Important**: This project modifies CrossOver's Wine components. You must own a licensed copy of CrossOver 26.3, the game (via Gryphline launcher), and optionally Apple's Game Porting Toolkit 4. This does not circumvent DRM or anti-cheat—it makes the existing anti-cheat work under Wine.

---

## System Requirements

| Requirement | Specification |
|-------------|---------------|
| **Hardware** | Apple Silicon (M-series) Mac — **Intel Macs not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3 exactly** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~20–60 min on M4 Pro; 1.5–2.5 h on 3-vCPU CI |
| **GPTK 4** (recommended) | Apple's Game Porting Toolkit 4 for best performance |

> **⚠️ MacBook Air is NOT supported** — no active cooling causes severe thermal throttling.

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended — GUI)

The easiest way: a macOS app that handles patching, optional GPTK4 install, bottle creation, and game installation.

#### Download

Get the latest `FineWine Patcher.app` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

#### Steps

1. **Open `FineWine Patcher.app`** — grant permissions if prompted.

2. **Select your CrossOver 26.3** — the app detects `/Applications/CrossOver.app` automatically.

3. **Choose installation mode**:
  - **Create Patched Copy…** — builds `CrossOver_Endfield_Patch.app` only (with progress window).
  - **Automated Setup…** — **recommended for fresh installs**: creates patched copy, optionally installs GPTK4, creates bottle, launches Gryphline installer.

4. **Optional: Install GPTK 4 / D3DMetal 4** (highly recommended for 120 FPS, 50% less RAM)
  - Download "Evaluation environment for Windows games 4.x" from [Apple Developer](https://developer.apple.com/download/all/?q=game%20porting%20toolkit) (free Apple ID required).
  - Mount the DMG — the patcher detects it automatically, or you can point it manually.
  - The patcher **never bundles or redistributes GPTK** — it only reads from your mounted DMG.

5. **Download the Gryphline launcher** from [endfield.gryphline.com](https://endfield.gryphline.com) when prompted.

6. **Review bottle settings** (Windows 11 64-bit, D3DMetal + DLSS + MSync by default) — adjust if needed.

7. **Click Continue** — the patcher creates the bottle in the patched app and starts the Gryphline installer.

8. **Install the game** through the Gryphline launcher (log in, let it download Endfield).

9. **Play** — use `scripts/launch-endfield.sh` or the direct wine command (see [Running the Game](#running-the-game)).

> **Critical**: The patched app gets a unique bundle ID (`com.codeweavers.CrossOvEF`). Bottles/launchers created **before** patching stay bound to the stock CrossOver. If you installed the launcher before patching, delete `~/Applications/CrossOver/…` stubs and re-create from the patched app.

---

### Method 2: Manual Build & Deploy (Full Control)

For users who want to audit every step or integrate into CI.

#### 1. Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2. Install Build Dependencies

```bash

# Required Homebrew packages

brew install bison mingw-w64 meson pkg-config git make flex

# Ensure bison 3.0+ is first on PATH (macOS ships 2.3)

echo 'export PATH="$(brew --prefix bison)/bin:$PATH"' >> ~/.zprofile
source ~/.zprofile
```bash

#### 3. Build the Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step for debugging:

./scripts/build-wine.sh deps       # Install Homebrew deps
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # Compile (make -j)
```bash

**Notes**:
- Builds **64-bit-only Wine** — Endfield is 64-bit; no `win32on64`/custom Clang needed.
- Uses standard toolchain (Apple/Homebrew Clang + `mingw-w64`).
- Output: `build/wine-build64/` with patched `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`.

#### 4. Deploy into CrossOver

```bash

# Scripted (recommended) — creates CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# With GPTK4 (mount GPTK DMG first):

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

**What the script does**:
1. Copies `/Applications/CrossOver.app` → staging area
2. Swaps 3 patched modules:
  - `lib/wine/x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `lib/wine/x86_64-windows/kernel32.dll` (KiUser*Dispatcher int3 spoof)
  - `lib/wine/x86_64-windows/ntoskrnl.exe` (17 kernel backports)
3. Adds `@loader_path/../../../lib64` rpath to `ntdll.so` (critical for D3DMetal)
4. Re-seals bundle with ad-hoc signature, verifies, moves to `/Applications/CrossOver_Endfield_Patch.app`

#### Manual Deploy (Audit Every Step)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 1. Copy CrossOver 26.3 (keep original intact)

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Backup & swap modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix ntdll.so rpath (enables cxcompatdb.so → D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal outer bundle (CRITICAL — prevents "damaged app" errors)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

> **Why re-seal, not strip?** Stripping the signature fails on macOS 27+ if the copy has a `com.apple.provenance` xattr (Gatekeeper kills all binaries). Re-sealing preserves CodeWeavers' nested signatures and entitlements.

#### 5. Create Bottle & Install Game

```bash

# Creates "Arknights Endfield" bottle: Win11 64-bit, D3DMetal + DLSS + MSync

./scripts/create-bottle.sh
```javascript

Then install the Gryphline launcher:
- Open `CrossOver_Endfield_Patch.app`
- Select **Arknights Endfield** bottle → **Install Application into Bottle**
- Choose downloaded `GRYPHLINK_<version>.exe`
- Keep default install location, log in, let launcher download the game.

> **Alternative**: `UPDATE=1 ./scripts/create-bottle.sh` re-applies settings to existing bottle.

---

## Running the Game

The Gryphline launcher is only needed for install/update. Launch the game directly:

### Via Helper Script (Recommended)

```bash

# Normal launch (DX11 via DXMT, handles wineserver cleanup)

./scripts/launch-endfield.sh

# With debug logging (Wine errors only — safe for gameplay)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Direct Wine Command

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Launch Gryphline Launcher (for updates)

```bash

# Direct wine path (GUI Start button crashes due to QtWebEngine — see troubleshooting)

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Graphics Configuration

### Recommended: DXMT + DirectX 11

| Setting | Value |
|---------|-------|
| CrossOver Backend | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| Launch Flag | `-force-d3d11` (or launcher's "Launch with DirectX 11") |
| Upscaling | **TAAU** or **AMD FSR3** (stock DXMT 0.80); DLSS via MetalFX needs [DXMT NGX fix](https://github.com/3Shain/dxmt/pull/235) |
| MSync | **Enabled** |

### Backend Selection

In CrossOver → **Arknights Endfield** → **Advanced Settings → Graphics**:

| Backend | Use Case |
|---------|----------|
| **DXMT** | **Recommended** — DirectX 11 → Metal, best FPS, lowest RAM (~8–12 GB) |
| **D3DMetal** | Fallback — DirectX 11/12 → Metal, higher RAM (~16 GB), slower |
| **DXVK** | Not recommended — extra Vulkan hop, no DLSS, EFMI mods fail |

> **GPTK4 is optional for DXMT** — it upgrades the separate D3DMetal backend only. DXMT has its own D3D11→Metal implementation.

### Installing GPTK 4 Manually (If Not Using Patcher)

```bash

# 1. Mount GPTK 4 DMG (from Apple Developer)

# 2. Apply to patched CrossOver copy:

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or manual:

GPTK_VOL="/Volumes/<GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

---

## Verification Steps

### 1. Verify Patched App Signature

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Should output: "valid on disk" / "satisfies its Designated Requirement"

```bash

### 2. Verify Patched Modules Load

```bash

# Check ntdll.so has the lib64 rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# Should show: @loader_path/../../../lib64

```bash

### 3. Test Bottle Launch

```bash

# Should open winecfg in the patched bottle

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" winecfg
```bash

### 4. Verify Game Launch

Run `./scripts/launch-endfield.sh` — you should reach the **Endfield login screen** (not the launcher).

### 5. Check Graphics Backend in Log

```bash
DEBUG=light ./scripts/launch-endfield.sh 2>&1 | grep "graphics backend"

# Should show: "using dxmt as the graphics backend" (or d3dmetal)

```bash

---

## Troubleshooting

### Common Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Wine ABI mismatch | Install CrossOver 26.3 exactly |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` (re-seals) |
| **Launcher opens stock CrossOver** | Bundle ID baked into stubs | Delete `~/Applications/CrossOver/…` stubs; re-create from patched app |
| **White/blank screen** | Game reset to DirectX 12 | Use launcher's **"Launch with DirectX 11"** or `-force-d3d11` |
| **DLSS → black screen** | DXMT 0.80 NGX bug | Use **TAAU** or **AMD FSR3**; wait for DXMT fix |
| **ACE "driver error 13"** | Patched modules not loading | Verify swap paths; launch patched app, not stock |
| **Game freezes, sound plays** | Memory pressure (16 GB Macs) | Close apps; lower Texture Quality; see [16 GB guide](docs/14-performance-on-16gb-macs.md) |
| **Vulkan: black after FPS change** | MoltenVK swapchain bug | Use patched MoltenVK (bundled in
