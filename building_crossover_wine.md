# 04 — Building CrossOver’s Wine from source on Apple Silicon

> **Source area:** `build-from-source` (re‑researched).  
> **Reliability:** **high** on mechanism, **medium** on exact v25 flags.  
> **⚠️** The exact flag strings below were reconstructed via a summarising fetcher – **clone the repos and read `build_local.sh` + `.github/actions/configure_wine/action.yml` byte‑for‑byte before running.**  

---

## 📋 Overview

This document is the definitive guide to **building CrossOver’s Wine from source** on Apple Silicon (M‑series) macOS.  
It resolves the open questions that existed in earlier research:

- The `cx-llvm` (patched clang) bottle is **gone** – only casks are available.  
- The CrossOver 26.3 source tarball **does not bundle clang/llvm** – you must compile them yourself.  
- **64‑bit‑only** Wine is sufficient for Arknights: Endfield; the `win32on64` scheme is **not needed**.  

The guide is split into three logical parts:

1. **Prerequisites & environment setup** – what you need on your Mac.  
2. **Two canonical build recipes** – the community‑tested “sarimarton gist” and the “GabLeRoux cloud builder”.  
3. **Build order, output, de‑quarantine, and open questions** – step‑by‑step instructions, troubleshooting tips, and references.

---

## 📦 1. Prerequisites & environment setup

### 1.1. System requirements

| Item | Minimum | Recommended |
|------|---------|-------------|
| **Mac** | Apple Silicon (M1, M2, M3, M4, M5) | Apple Silicon (M3 or newer) |
| **macOS** | 14 (Sonoma) or later | 26.5 (the version used for the latest research) |
| **Xcode Command Line Tools** | `xcode-select --install` | latest Xcode CLT (21.x) |
| **Homebrew** | installed | up‑to‑date (`brew update && brew upgrade`) |
| **Homebrew tap** | `gcenx/wine` (for `cx-llvm`) | **not needed** – see note below |

> **⚠️** The `cx-llvm` Homebrew tap is **no longer available** (GabLeRoux issue #51, May 2025).  
> The recommended path is to **compile the bundled clang/LLVM** from the CrossOver source tarball (see §2).

### 1.2. Environment variables (the “sarimarton” recipe)

```bash

# -------------------------------------------------

# 1️⃣  Set up the PATH – put the custom clang first

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"

# 2️⃣  Point the compiler to the patched clang/llvm

export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"

# 3️⃣  Tell bison where its binary lives (must be ≥ 3.0)

export BISON="$(brew --prefix bison)/bin/bison"

# 4️⃣  Set the macOS deployment target – avoids linker errors

export MACOSX_DEPLOYMENT_TARGET=10.14

# 5️⃣  Define the build root and install root (adjust paths as you like)

export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# -------------------------------------------------

```bash

> **⚠️** The `BISON` variable **must point to a bison ≥ 3.0**. Verify with `which bison` – it must **not** be `/usr/bin/bison` (macOS 2.3).

---

## 📦 2. Two canonical build recipes

### 2.1. Recipe A – sarimarton gist (local, manual)

> **Status:** unmaintained since Jan 2023, but still works on current CrossOver 25/26.  

#### 2.1.1. Prerequisites (Homebrew)

```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
brew install freetype gnutls molten-vk sdl2

# optional (for other games)

brew install gphoto2 gst-plugins-base krb5 sane-backends

# CrossOver < 22 additionally:

brew install faudio little-cms2 libpng mpg123

# DXVK (v21+):

brew install meson glslang
```bash

### 2.1.2. Build order (two‑stage)

```bash

# -------------------------------------------------

# 1️⃣  Build the bundled clang/llvm (multi‑hour)

cd "$BUILDROOT/wine64"
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --without-quicktime --without-x

make -j$(sysctl -n hw.ncpu)

# -------------------------------------------------

# 2️⃣  Build the 32‑on‑64 tree against the 64‑bit tree

mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"
CC=clang CXX=clang++ <same CFLAGS/LDFLAGS> \
<src>/configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer \
  --without-gphoto --without-krb5 --without-sane \
  --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests

make -j$(sysctl -n hw.ncpu)

# -------------------------------------------------

```bash

> **⚠️** The `configure` step **does not** set `--prefix` or a `--host/--build` triple.  
> The output binaries land in `usr/local/bin/` inside the install/artifact tree.

### 2.2. Recipe B – GabLeRoux cloud builder (GitHub Actions)

> **Status:** version matrix tops out at **22.0.1 (2022)** – stale for CrossOver 25+.  
> **Not recommended** for new work; keep it only for historical reference.

---

## 📦 3. Output & de‑quarantine

### 3.1. What you get

- `wine64` – the 64‑bit Wine loader (the one you’ll actually run).  
- `wine32on64` – the 32‑bit‑on‑64 loader (only needed for 32‑bit guests).  
- All supporting libraries (`lib/wine/`, `lib64/wine/`, `apple_gpt/`, etc.) inside the **install** directory.  

### 3.2. De‑quarantine

```bash

# Strip the quarantine flag from the whole install tree

sudo xattr -r -d com.apple.quarantine "$INSTALLROOT"
```bash

> **⚠️** If you edited the bundle in place (e.g. copied binaries over a signed Mach‑O), macOS will **kill the process** with `exit 137` (Code Signature Invalid).  
> Use the **ad‑hoc re‑sign** recipe below instead of overwriting in place.

### 3.3. Ad‑hoc re‑signing (the safe way)

```bash

# 1️⃣  Verify the bundle’s current signature

codesign -dv --entitlements :- CrossOver_patched.app

# 2️⃣  Remove quarantine (if present)

xattr -drs com.apple.quarantine CrossOver_patched.app

# 3️⃣  Re‑sign the whole bundle ad‑hoc (required on Apple Silicon)

codesign --force --sign - --preserve-metadata=entitlements CrossOver_patched.app

# 4️⃣  Verify

codesign --verify --deep --strict CrossOver_patched.app
```html

> **⚠️** The `--deep` flag re‑signs *every* nested binary. If you only need to re‑sign the outer bundle, omit `--deep` and sign only the top‑level bundle.

---

## 📦 4. Open questions

| # | Question | Status |
|---|----------|--------|
| **Exact newest CrossOver source tarball filename/version** | ❓ (directory listing returns 403; tarball name changes per release) |
| **CrossOver 26.3 vs 27‑Preview base version** | ❓ (CrossOver 26.3 bundles Wine 11.0; 27‑Preview bundles Wine 11.17) |
| **`win32on64` requirement** | ✅ **Not needed** – Endfield is 64‑bit only; a 64‑bit‑only Wine build sidesteps the custom clang requirement. |
| **Exact `distversion.h` contents** | ❓ (not captured in primary sources) |
| **Effect of paid vs. FOSS CrossOver** | ❓ (no measurable difference for Endfield) |
| **Whether the bundled clang/LLVM in the v25/v26 tarball is still required** | ❓ (issue #51 suggests `cx-llvm` may be missing; you may need to compile clang/LLVM yourself) |

---

## 📚 5. Primary sources

| Source | What it covers |
|--------|--------------|
| **sarimarton gist** (+ comments) | Full local build recipe, toolchain notes, and troubleshooting tips. |
| **GabLeRoux cloud builder** | GitHub Actions workflow, version matrix, and the `build_local.sh` script. |
| **GabLeRoux issue #51** | Confirms `cx-llvm` is no longer available from the `gcenx/wine` tap. |
| **Gcenx/wine-on-mac** | Shows how CrossOver ARM builds are produced (native arm64, no Rosetta). |
| **CodeWeavers “What’s in and out for CrossOver 27”** | Announces the retirement of `win32on64` and 32‑bit bottles in CrossOver 27. |
| **CrossOver source tarball** | `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz` – the exact URL changes per release. |
| **Wine 11.0 release notes** | Confirms the base version for CrossOver 26.3 (Wine 11.0). |
| **GabLeRoux issue #51** | Confirms the `cx-llvm` bottle is unavailable; you must compile clang/LLVM yourself. |

---

## 📚 6. Summary – “What this means”

- **You can build a 64‑bit‑only Wine** (no `win32on64` needed) that runs under Rosetta 2 on Apple Silicon.  
- The **DIY FOSS build** produces exactly the same binaries that CrossOver ships (the `wine64`/`wine32on64` pair) – you are **not** creating a native‑arm64 Wine yet.  
- The **int3 hack** (`#ifdef __x86_64__`) **will compile** because the build is an x86_64‑under‑Rosetta Wine; a future native‑arm64 CrossOver will drop this guard.  
- The **two canonical recipes** give you two paths: a **local manual build** (sarimarton) or a **cloud‑based CI build** (GabLeRoux). Both are viable; choose the one that matches your workflow.  

With the environment variables set, the two‑stage build order, and the de‑quarantine steps above, you should be able to compile a clean CrossOver Wine that works with the patched CrossOver app and the Endfield game.

---

*End of documentation.*
