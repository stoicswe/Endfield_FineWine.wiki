# Building CrossOver Wine from Source

> **Section:** Engineering Reference  
> **Page:** `building_crossover_wine`  
> **Project:** FineWine  
> **Status:** Active documentation  
> **Related scripts:** `scripts/build-wine.sh`, `scripts/swap-into-crossover.sh`

This page documents how to build CrossOver's Wine from source on Apple Silicon, with a focus on the configuration used by the FineWine project to run Arknights: Endfield and other Windows games on macOS.

---

## Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Important Findings Before You Start](#important-findings-before-you-start)
- [Step 1 — Get the CrossOver Source](#step-1---get-the-crossover-source)
- [Step 2 — Install Build Dependencies](#step-2---install-build-dependencies)
- [Step 3 — Configure the Build Environment](#step-3---configure-the-build-environment)
- [Step 4 — Build Wine](#step-4---build-wine)
- [Step 5 — Deploy into CrossOver](#step-5---deploy-into-crossover)
- [Recommended: 64-bit-Only Build](#recommended-64-bit-only-build)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [Primary Sources](#primary-sources)

---

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution built on a fork of upstream Wine. Its Wine portions are governed by **LGPL-2.1**, which is why CodeWeavers publishes the source. The project maintains its own patches on top of upstream Wine, including macOS-specific innovations such as `win32on64`, Rosetta 2 integration, and MSync.

FineWine builds a **minimal, 64-bit-only Wine** from CrossOver 26.3 source, then swaps only the patched modules into a copy of CrossOver. This avoids rebuilding the entire CrossOver application (which bundles proprietary components, custom Clang builds, and graphics runtimes).

> [!NOTE]
> The DIY FOSS build produces **x86_64 (Intel) Wine binaries that run under Rosetta 2** — it is **not** a native arm64 Wine. This is important because the dw-proton int3 hack used by FineWine is guarded by `#ifdef __x86_64__` and only compiles into an x86_64 build.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series). Intel Macs are not supported by this build path. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **CrossOver** | Licensed CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). The source must match the installed release. |
| **Disk space** | Approximately 5 GB for the build tree. |
| **Time** | About 10 minutes on an M4 Pro with 10 cores; longer on smaller machines. |

---

## Important Findings Before You Start

These findings were verified on an Apple M3 with macOS 26.5 and directly shape the recommended build path:

1. **`cx-llvm` is no longer available.** `brew tap gcenx/wine` now provides only casks, no `cx-llvm` formula. You cannot install the prebuilt patched CrossOver clang from Homebrew.

2. **The CrossOver 26.3.0 source tarball does not bundle `clang`/`llvm`.** The tarball (~142 MB) contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — but no `clang` or `llvm`. You cannot build the patched `win32on64` compiler from this tarball alone.

3. **You almost certainly do not need `win32on64`.** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, and all game DLLs load at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code. A **64-bit-only Wine** builds with the standard toolchain (Apple/Homebrew clang + `mingw-w64`), no custom compiler required.

4. **Toolchain gaps on a fresh Mac:** system `bison` is 2.3 (need ≥3.0); `mingw-w64` and `meson` are missing. Install them via Homebrew before building.

5. **Build target:** CrossOver 26.3 source. The game fails identically on 26.3 and 27-Preview, so 26.3 is a suitable build and swap target.

---

## Step 1 — Get the CrossOver Source

CrossOver source tarballs are published by CodeWeavers:

```bash
https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz
```bash

For CrossOver 26.3:

```bash

# Download the source (use a browser if the directory listing returns 403)

curl -LO https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz

# Verify the SHA-256 if a checksum is published for this release

shasum -a 256 crossover-sources-26.3.0.tar.gz

# Extract

tar -xzf crossover-sources-26.3.0.tar.gz
cd crossover-sources-26.3.0
```html

> [!TIP]
> The directory listing at `media.codeweavers.com/pub/crossover/source/` returns HTTP 403 to automated fetchers. Use a browser to discover the exact newest filename if 26.3.0 is unavailable.

A Git mirror is also available at [`github.com/tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine), and the community build fork is [`Gcenx/winecx`](https://github.com/Gcenx/winecx) (branch `crossover-wine`).

---

## Step 2 — Install Build Dependencies

Install the required Homebrew packages:

```bash

# Core toolchain

brew install bison mingw-w64 pkgconf ccache

# Runtime libraries (optional but recommended)

brew install freetype gnutls molten-vk sdl2

# Verify bison version (system bison is 2.3; you need ≥3.0)

which bison
bison --version
```bash

> [!WARNING]
> **The #1 documented build failure: `bison` version.** Homebrew's `bison` must be ≥ 3.0 and must appear **before** macOS's system `bison` (2.3) on `PATH`. If it does not, `configure` fails with "Your bison version is too old" — often after a multi-hour build. Verify with `which bison` (it must NOT be `/usr/bin/bison`).

If you need the full 32-on-64 build (`win32on64`), you additionally need CodeWeavers' patched clang/LLVM:

```bash

# This is no longer available as a Homebrew formula (see GabLeRoux issue #51)

# You must compile clang/llvm from the CrossOver source tarball yourself.

```yaml

For the **64-bit-only build** (recommended for Endfield), the standard Homebrew toolchain is sufficient.

---

## Step 3 — Configure the Build Environment

Set up environment variables before building:

```bash
export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
export MACOSX_DEPLOYMENT_TARGET=10.14
export CC=clang
export CXX=clang++
export CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format"
export CXXFLAGS="$CFLAGS"
export LDFLAGS="-Wl,-headerpad_max_install_names"
export BISON="$(brew --prefix bison)/bin/bison"
```javascript

Create the build directories:

```bash
mkdir -p "$BUILDROOT/wine64"
```bash

---

## Step 4 — Build Wine

### Option A: The FineWine Recommended Path (64-bit-only)

FineWine uses `scripts/build-wine.sh` for a streamlined, 64-bit-only build:

```bash

# From the FineWine repository root

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # Download CrossOver 26.3.0 source (~150 MB), verify SHA-256, git-init it
./scripts/build-wine.sh apply      # git apply the 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure (clang -arch x86_64; probes run under Rosetta)
./scripts/build-wine.sh build      # make -j, only the modules that get swapped (FULL=1 builds the whole tree)
```yaml

Patches are applied in this order:
1. `stage2-dwproton/em-backports` (17 patches)
2. `misc` (4 patches)
3. `ace-core` (20 patches)
4. `stage1-macos` (12 patches)

Each step's full output goes to `build/<step>.log`.

Environment overrides: `CX_VER` (default `26.3.0`), `BUILD_DIR` (default `./build`), `JOBS` (default: all cores), `CX_SHA256` (checksum for a `CX_VER` with no pinned checksum).

### Option B: Manual Two-Stage Build (Full CrossOver Wine)

If you need the complete CrossOver Wine tree including 32-on-64 support:

#### Stage 1 — Build the 64-bit tree

```bash
cd "$BUILDROOT/wine64"

CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x

make -j$(sysctl -n hw.ncpu)
```bash

#### Stage 2 — Build the 32-on-64 tree (optional)

```bash
mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"

CC=clang CXX=clang++ <same CFLAGS/LDFLAGS> \
<src>/configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
  --without-sane --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests

make -j$(sysctl -n hw.ncpu)
```bash

> [!NOTE]
> The `configure_wine` composite action does **not** set `--prefix` or a `--host`/`--build` triple. Pre-22 builds appended `-fcommon` to `CROSSCFLAGS`/`CFLAGS` and used `--without-vkd3d` in the 32on64 tree.

#### Output location

Binaries land in `usr/local/bin/` (`wine64`, `wine32on64`) inside the install/artifact tree.

---

## Step 5 — Deploy into CrossOver

Once Wine is built, you must swap the patched modules into a copy of CrossOver. This is automated by:

```bash
./scripts/swap-into-crossover.sh
```bash

The script:
1. Copies `/Applications/CrossOver.app` into a staging folder (the original is never touched).
2. Swaps in the patched Wine modules, keeping originals as `.cxorig`.
3. Adds the `lib64` rpath to `ntdll.so` (needed for D3DMetal).
4. Optionally installs GPTK4's D3DMetal if `GPTK_DIR` is set.
5. Installs MoltenVK 1.4.2 from KhronosGroup's release.
6. Changes the bundle identifier to `com.codeweavers.CrossOvEF` and patches launcher helper templates.
7. Re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

For the manual deployment procedure, see [05 — Swapping modules into CrossOver](05-swapping-into-crossover.md) and [installation.md](../installation.md#3
