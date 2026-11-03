# Building CrossOver Wine for Endfield_FineWine

## Overview

This documentation guides you through building a custom-patched CrossOver Wine on Apple Silicon macOS to run **Arknights: Endfield**. The process involves compiling Wine from source, applying compatibility patches, and deploying the result into a CrossOver application bundle.

> **⚠️ Important:** This is an advanced procedure requiring macOS terminal access, Xcode Command Line Tools, and Homebrew. The build takes 20–60 minutes depending on your Mac's CPU cores.

---

## 📋 Prerequisites

### Hardware & Software Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **Time** | Build ~10 min on 10-core M4, 1.5–2.5 h on 3-vCPU CI runner |

### Verified Build Environment

```bash

# Confirm your environment

sw_vers                # macOS version
uname -m               # Apple Silicon confirmation
softwareupdate --list-rosetta  # Rosetta status
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version  # Must be 26.3
```bash

---

## 🔨 Building the Patched Wine

### One-Shot Build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Single command: deps → fetch → patch → configure → build

./scripts/build-wine.sh all
```bash

### Step-by-Step Build (Recommended for Troubleshooting)

```bash

# 1. Install build dependencies

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...

# 2. Download CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch      # Downloads ~142 MB Wine source

# 3. Apply all 24 patches

./scripts/build-wine.sh apply      # git apply all patches (verified clean)

# 4. Configure (64-bit only, under Rosetta host)

./scripts/build-wine.sh configure  # `arch -x86_64` Rosetta host

# 5. Build Wine

./scripts/build-wine.sh build      # make -j (parallel jobs based on CPU cores)
```yaml

### Build Notes

- **No `cx-llvm` / `win32on64` needed:** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang.
- **Minimal build:** No bundled fonts/TLS/graphics libs. We swap only 3 core modules into CrossOver, which already provides everything else.
- **Patch set:** See [patches/README.md](../patches/README.md) for what each patch does.
- **Configure flags:** The build uses `./configure --enable-win64 --with-vulkan --disable-tests` with various `--without-*` flags to keep it minimal.

### Troubleshooting Build Issues

| Issue | Solution |
|---|---|
| `bison` version too old | `brew install bison` and ensure it's first on PATH (`which bison` must NOT be `/usr/bin/bison`) |
| `cx-llvm` unavailable | We build with stock Homebrew clang — no custom compiler needed for 64-bit-only Wine |
| Configure fails | Ensure `MACOSX_DEPLOYMENT_TARGET=10.14` is exported |
| `make -j` slow | Use `sysctl -n hw.ncpu` to set appropriate parallelism |

---

## 📦 Deploying into CrossOver

### Scripted Deployment (Recommended)

```bash

# Copy CrossOver, swap modules, re-sign, and deploy

./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
3. Optionally installs GPTK4/D3DMetal 4 if you mount Apple's DMG
4. Re-seals the bundle with an ad-hoc signature
5. Moves it to `/Applications/CrossOver_Endfield_Patch.app`

### Manual Deployment

If you prefer to do it by hand:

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

# ntdll.so needs CrossOver's lib64 rpath for cxcompatdb → D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Ad-hoc re-sign the outer bundle (keeps CodeWeavers nested signatures + entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```javascript

### Why Re-Seal Instead of Stripping the Seal?

A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed on launch. The verified recipe moves an old copy macOS won't let it delete to the Trash, then re-seals. See [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4) for details.

---

## 🎮 Creating the Bottle and Installing the Game

### Create the Bottle

```bash

# Create "Arknights Endfield" bottle with Windows 11 64-bit, D3DMetal + DLSS + MSync

./scripts/create-bottle.sh
```python

**Important:** The bottle must be created with the **patched** CrossOver app, not the stock one. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it.

### Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Or via CLI: `wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`
3. Keep the default install location
4. Log in and let the launcher download the game

### Alternative: Patcher App Automated Setup

The FineWine Patcher.app's **Automated Setup…** does the whole fresh install:
- Creates the patched copy
- Offers optional GPTK4 / D3DMetal 4 replacement
- Creates the bottle (name, backend, MSync and upscaler are editable)
- Starts the installer you downloaded

---

## 🚀 Running the Game

### Launch via Gryphline Launcher (Supported)

1. Open the launcher from the patched CrossOver's bottle page (**Start**)
2. Choose **Launch with DirectX 11** from the dropdown next to Start
3. This passes `-force-d3d11` flag — the supported way to run

### Direct Game Launch (Unsupported, Reference Only)

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" -force-d3d11
```bash

> **⚠️ Not supported:** Starting `Endfield.exe` directly, without the Gryphline launcher, can stop at a black window on recent game builds.

### Debug Logging

```bash

# Light: only Wine errors

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# With debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## 📊 Performance & Backend Selection

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **MSync** | Enabled (already configured by `create-bottle.sh`) |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |

### DLSS under DXMT: Stock and Patched Builds

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. DLSS causes black screen due to NGX resource-parameter bug.
- **DXMT with the NGX fix (3Shain/dxmt#235):** DLSS upscaling works through MetalFX. FineWine 1.2.3 alone does not install this fix.
- Enable DLSS in the bottle's **DLSS (MetalFX)** toggle and select DLSS in the game's graphics settings.

---

## 🔍 Troubleshooting Common Issues

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Patched bundle's signature seal is missing or broken.

**Fix:** Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE "driver error 13" Comes Back

**Cause:** Patched `ntdll.so`/`ntoskrnl.exe` aren't loading; you launched the stock app.

**Fix:** Verify the swap paths and that you launched the *patched* app.

### Clicking a Bottle's Program Opens the Stock CrossOver

**Cause:** CrossOver bakes the creating app's bundle identifier into every program stub it generates.

**Fix:** Quit both apps, delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**.

### White/Blank Screen After a Game Update

**Cause:** Game update reset renderer to DirectX 12, which doesn't work under CrossOver 26.3.

**Fix:** Run the game in DirectX 11 — start it with the launcher's **Launch with DirectX 11** (dropdown next to Start button), or launch Unity with `-force-d3d11`.

### Black Window When Starting `Endfield.exe` Directly

**Cause:** Direct launches are not a supported way to use FineWine.

**Fix:** Start the game from the Gryphline launcher instead.

---

## 📚 Related Documentation

| Document | What It Covers |
|---|---|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle creation, running, debug logging |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, D3DMetal/DXMT/DXVK, GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on 16 GB Macs, memory-pressure freeze |
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and lessons learned |
| [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building CrossOver's Wine from source |
| [05-swapping-into-crossover.md](project-information/05-s
