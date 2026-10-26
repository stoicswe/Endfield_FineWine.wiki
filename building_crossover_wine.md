# Building CrossOver Wine from Source for Endfield_FineWine

## Overview

This documentation provides comprehensive instructions for building CrossOver's Wine from source on Apple Silicon macOS, specifically for the Endfield_FineWine project. The built and patched Wine is then deployed into a custom CrossOver application bundle that enables Arknights: Endfield to run with its anti-cheat intact.

**Status (2026-09-23): ✅ Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB.

> **Important:** The DIY FOSS build produces **x86_64 (Intel) Wine binaries** that run under **Rosetta 2** — it is **not** a native arm64 Wine. This is the recommended and only viable build path for the current patch set.

---

## 📋 Prerequisites & Requirements

### Hardware

- **Apple Silicon Mac** (M1, M2, M3, or M4 series)
- **macOS 15 (Sequoia) or newer** — tested on macOS 27.0 / 26.5
- **Rosetta 2** must be installed: `softwareupdate --install-rosetta --agree-to-license`

### Software

- **CrossOver 26.3** licensed from CodeWeavers (the build target and swap target)
- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew** (`/opt/homebrew` on Apple Silicon)

### Dependencies (install via Homebrew)

```bash

# Core build tools

brew install bison flex mingw-w64 pkg-config git make

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional but recommended

brew install gphoto2 gst-plugins-base krb5 sane-backends
```yaml

> **⚠️ Critical:** Homebrew's `bison` must be **≥ 3.0** and **ahead of macOS's system bison (2.3)** on PATH, or configure dies with "Your bison version is too old" — often *after* a multi-hour build. Verify: `which bison` must **NOT** be `/usr/bin/bison`.

### Source Tarball

Download CrossOver 26.3 source from CodeWeavers:
- Page: <https://www.codeweavers.com/crossover/source>
- Tarball pattern: `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz`
- ⚠️ **403s to automated fetchers** — use a browser to download

---

## 🏗️ Build Process

### Step 1: Environment Setup

```bash

# Ensure Rosetta 2 is active

softwareupdate --install-rosetta --agree-to-license

# Install dependencies

brew install bison flex mingw-w64 pkg-config git make freetype gnutls molten-vk sdl2

# Verify bison is the Homebrew version (not system)

which bison  # should output /usr/local/bin/bison (not /usr/bin/bison)
```bash

### Step 2: Extract Source Tarball

```bash

# Create build directory

mkdir -p ~/Endfield_FineWine/build
cd ~/Endfield_FineWine/build

# Extract the CrossOver 26.3 source tarball

tar xzf /path/to/crossover-sources-26.3.0.tar.gz
cd crossover-sources-26.3.0
```bash

### Step 3: Configure and Build Wine 64-bit

The build uses the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), **not** `win32on64`/`cx-llvm`. Endfield is 64-bit only.

```bash

# Set up environment (from GabLeRoux build_local.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"  # or just `clang` if cx-llvm unavailable
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build/wine64"
export INSTALLROOT="$PWD/install"

# Configure 64-bit Wine (no win32on64 needed — Endfield is 64-bit only)

mkdir -p "$BUILDROOT" && cd "$BUILDROOT"

CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
/path/to/crossover-sources-26.3.0/configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x

# Build (parallelize with CPU cores)

make -j$(sysctl -n hw.ncpu)
```bash

**Build time:** ~20–60 min on a 10-core M4. First build may be longer.

### Step 4: Build 32-on-64 Support (if needed)

> **Note:** Endfield is 64-bit only, so `win32on64` is not strictly required. However, some CrossOver features may benefit from it.

```bash
mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"

CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
/path/to/crossover-sources-26.3.0/configure \
  --enable-win32on64 \
  --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
  --without-sane --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests

make -j$(sysctl -n hw.ncpu)
```bash

### Step 5: Post-Build

```bash

# Strip quarantine (if needed)

sudo xattr -r -d com.apple.quarantine <install-folder>

# Verify build

"$INSTALLROOT/bin/wine" --version  # should show Wine 11.0 (CrossOver 26.3 base)
"$INSTALLROOT/bin/wine64" --version
```bash

---

## 📦 Deployment into CrossOver

### Step 1: Copy CrossOver App

```bash

# Must use CrossOver 26.3 (matching the Wine build)

cp -a /Applications/CrossOver.app build/CrossOver_patched.app
```bash

### Step 2: Swap Patched Wine Modules

The build is minimal (no graphics libs), so we surgically swap only 3 core modules:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"  # or build/CrossOver_patched.app
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup originals and swap in patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath for cxcompatdb → D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Ad-hoc re-sign the swapped files

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Step 3: Re-seal the Bundle

```bash

# Remove quarantine and Finder info

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-sign the outer bundle (preserves CodeWeavers entitlements)

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify before first launch

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of stripping the seal:** A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed by macOS. The verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4) uses ad-hoc re-signing of the outer bundle only, keeping all nested CodeWeavers signatures intact.

### Step 4: Change Bundle Identifier (Critical)

```bash

# Change CFBundleIdentifier to isolate from stock CrossOver

/usr/libexec/plistbuddy -c "Set :CFBundleIdentifier com.codeweavers.CrossOvEF" "$APP/Contents/Info.plist"
```bash

> **Why:** CrossOver stamps every program launcher with the creating app's bundle identifier. A bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Changing this ensures bottle launchers always route to the patched app.

### Step 5: Seed Launcher Archives

The patched app needs modified `Menu Helper.cpbz2` and `Bottle Helper.cpbz2` to target the new bundle identifier. These are typically handled by the `scripts/swap-into-crossover.sh` script.

---

## 🚀 Creating the Bottle and Installing the Game

### Step 1: Create the Bottle

```bash

# Using the script (recommended)

./scripts/create-bottle.sh    # Creates "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Or manually with specific settings

UPDATE=1 ./scripts/create-bottle.sh  # Re-applies settings to existing bottle
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh  # Disable MSync if needed
METAL_HUD=1 ./scripts/create-bottle.sh  # Enable Metal Performance HUD overlay
```bash

> **⚠️ Order matters:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the creating app's bundle identifier, so a bottle or launcher made in the stock app keeps opening the stock app.

### Step 2: Install the Gryphline Launcher

```bash

# From CrossOver's bottle GUI:

# Arknights Endfield → Install Application into Bottle

# Download Windows launcher from: https://endfield.gryphline.com

# Keep default install location, log in, let launcher download the game

```javascript

### Step 3: Launch the Game

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Launch options:** Always use `-force-d3d11` (DirectX 11). The game defaults to DirectX 12, which does not initialize under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → white screen).

---

## 🔧 Graphics Backend Selection

### Recommended: DXMT + `-force-d3d11`

```bash

# Set bottle backend to DXMT

CX_GRAPHICS_BACKEND=dxmt

# Launch with DX11 flag

-force-d3d11
```json

**Why DXMT + `-force-d3d11` wins:**
1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal
2. **GPTK4 synergy:** GPTK4 patch improves Metal shader compilation, benefiting DXMT more than D3DMetal
3. **Mod compatibility:** EFMI's 3DMigoto `d3d11.dll` wrapper chains through DXMT's D3D11 implementation
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK)
5. **Dramatically lower memory usage:** ~8–12 GB RAM vs D3DMetal's ~16 GB (up to 50% reduction)

### Alternative: D3DMetal

```bash

# Set bottle backend to D3DMetal

CX_GRAPHICS_BACKEND=d3dmetal

# Can use -force-d3d11 or -force-metal

```text

**Note:** D3DMetal is the optional GPTK4 upgrade path. GPTK4 upgrades the separate D3DMetal backend from 3.0 → 4.0 (DirectX 12 → Metal 4, MetalFX frame-generation, HDR). It is **not** a DXMT dependency.

### DLSS/Upscaling

- **Stock CrossOver 26.3 / DXMT 0.80:** Use **TAAU** or **AMD FSR3**. DLSS is broken until the NGX resource-
