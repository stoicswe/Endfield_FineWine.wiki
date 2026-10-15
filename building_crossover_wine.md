# Building CrossOver Wine from Source

**Section:** Engineering Reference  
**Project:** Endfield_FineWine  
**Status:** Stable / Documented  
**Applies to:** CrossOver 26.3 (Wine 11.0), Apple Silicon macOS 15+

---

## Overview

This page documents how to build a **custom-patched CrossOver Wine** from source on Apple Silicon for use with **Arknights: Endfield**. The build produces x86_64 Wine binaries that run under **Rosetta 2** — this is the only configuration where the project's Rosetta 2 signal-handling fixes and dw-proton anti-cheat patches compile and function.

> **What this page covers:** obtaining CrossOver source, installing dependencies, configuring and building a 64-bit-only Wine tree, and producing the modules that get swapped into CrossOver via [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh).
>
> **What this page does NOT cover:** applying the Endfield patches (see [patches/README.md](../patches/README.md)), the module swap into CrossOver (see [05-swapping-into-crossover.md](05-swapping-into-crossover.md)), or bottle/game setup (see [installation.md](installation.md)).

---

## 1. Prerequisites & Hardware Requirements

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). **Intel Macs are not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | Required. Install with: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The source tarball must match the installed release. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon prefix: `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **Build time** | ~10–20 min on an M4 Pro (10-core); 1.5–2.5 h cold on a 3-vCPU CI runner |

---

## 2. Key Architectural Facts

Before building, understand what you are producing:

### The build is x86_64 under Rosetta 2 — not native arm64

**The DIY FOSS build produces x86_64 (Intel) Wine binaries that run under Rosetta 2 — it is NOT a native arm64 Wine.** `[confidence: high]`

- GabLeRoux's `build_local.sh` hard-forces this with the shebang `#!/usr/bin/env arch -x86_64 bash`.
- ✅ **This is good news for the port:** the dw-proton int3 hack is `#ifdef __x86_64__`, and this build path is exactly an x86_64 build — so the hack *will* compile in.
- Native arm64 CrossOver is a separate CodeWeavers effort (FEX + ARM64EC + LLVM 21, no Rosetta) and is **not** what these community recipes build.

### 64-bit-only is sufficient for Endfield

Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, and all game DLLs load at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code, which Endfield does not need.

**Therefore:** build a **64-bit-only Wine** with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`). This sidesteps the now-unavailable patched CrossOver clang (`cx-llvm`).

---

## 3. Build Viability Findings (Verified 2026-07-14)

These findings resolve earlier open questions and change the recommended build path:

1. **`cx-llvm` (the prebuilt patched CrossOver clang bottle) is GONE.** `brew tap gcenx/wine` now provides only casks, no `cx-llvm` formula.
2. **The CrossOver 26.3.0 source tarball does NOT bundle `clang`/`llvm`.** It is ~142 MB at `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz` and its `sources/` contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — **no `clang`, no `llvm`**. CrossOver 27.0.0 source is not published at that URL (HTTP 404).
3. **Toolchain gaps on a typical dev machine:** system `bison` is 2.3 (need ≥3.0 → `brew install bison` and put it first on PATH); `mingw-w64` and `meson` are missing (`brew install mingw-w64 meson`). `pkg-config`, `git`, `make`, `flex` are typically present.

> ⚠️ **Still to verify before the first build:** that CrossOver 26.3's `sources/wine` configures and builds **64-bit-only with stock clang** (i.e. CrossOver has moved to new-WoW64 / no longer needs the custom compiler for a 64-bit build). This is the first thing the build script must prove.

---

## 4. Installing Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build toolchain

brew install bison mingw-w64 meson pkg-config

# Runtime libs (optional but recommended for a fuller build)

brew install freetype gnutls molten-vk sdl2
```bash

### ⚠️ The #1 documented failure: `bison`

Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or configure dies with *"Your bison version is too old"* — often *after* a multi-hour build.

Verify with:
```bash
which bison

# must NOT be /usr/bin/bison

bison --version

# should report bison (GNU Bison) 3.x

```bash

If `/usr/bin/bison` comes first, prepend Homebrew's path:
```bash
export PATH="/opt/homebrew/bin:$PATH"
```bash

---

## 5. Obtaining the CrossOver Source

1. Go to the CrossOver source page: <https://www.codeweavers.com/crossover/source> (⚠️ 403s to automated fetchers; use a browser).
2. Download the tarball matching your installed CrossOver version:
```bash
   https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz
```bash
   For CrossOver 26.3: `crossover-sources-26.3.0.tar.gz` (~142 MB).
3. Extract it:
   ```bash
   tar -xzf crossover-sources-26.3.0.tar.gz
   cd crossover-sources-26.3.0
```bash

> **Note:** The tarball's `sources/` directory does **not** contain `clang` or `llvm`. You cannot build the patched `win32on64` compiler from this tarball either. For a 64-bit-only Endfield build, this is fine — you use the system/Homebrew clang.

---

## 6. Environment Setup

From GabLeRoux's `build_local.sh`, adapted for Apple Silicon:

```bash
export PATH="/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:$PATH"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14        # avoids "segment DLL" / linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
export SRCROOT="$PWD/sources/wine"          # adjust to your extracted path
```bash

Verify `bison` is first on PATH:
```bash
which bison clang

# /opt/homebrew/bin/bison

# /opt/homebrew/bin/clang (or /usr/bin/clang)

```text

---

## 7. Step-by-Step Build Process

### Option A: One-shot (recommended)

If you are using the project's build script:

```bash
cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

This runs: deps → fetch source → apply patches → configure → build (~20–60 min).

### Option B: Manual step-by-step

Useful if something needs attention or you want to audit each stage.

#### Step 1: Configure the 64-bit tree

```bash
mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"

CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
"$SRCROOT/configure" \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa \
  --without-capi \
  --without-dbus \
  --without-inotify \
  --without-oss \
  --without-pulse \
  --without-udev \
  --without-usb \
  --without-v4l2 \
  --without-gsm \
  --without-quicktime \
  --without-x
```bash

#### Step 2: Build the 64-bit tree

```bash
make -j$(sysctl -n hw.ncpu)
```bash

#### Step 3: (Optional) 32-on-64 tree

**Not required for Endfield.** Endfield is 64-bit only, so you can skip this entirely. If you later need 32-bit support:

```bash
mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"

CC=clang CXX=clang++ <same CFLAGS/LDFLAGS> \
"$SRCROOT/configure" \
  --enable-win32on64 \
  --with-wine64="$BUILDROOT/wine64" \
  --without-cms \
  --without-openal \
  --without-gstreamer \
  --without-gphoto \
  --without-krb5 \
  --without-sane \
  --without-vulkan \
  --disable-vulkan_1 \
  --disable-winedbg \
  --disable-winevulkan \
  --disable-tests

make -j$(sysctl -n hw.ncpu)
```bash

> ⚠️ `win32on64` requires CodeWeavers' patched clang/LLVM. Stock Homebrew `llvm` will **not** correctly build `--enable-win32on64`. Since Endfield does not need it, skip this stage.

---

## 8. Output & Post-Build Steps

Binaries land in the install/artifact tree (typically `usr/local/bin/` inside `build/` or `install/`).

### De-quarantine (if needed)

```bash
sudo xattr -r -d com.apple.quarantine <build-folder>
```bash

### What to swap into CrossOver

Only **three core modules** are swapped into CrossOver (not the entire tree):

| Module | Build Output Location | CrossOver Target | Responsibility |
|--------|----------------------|------------------|----------------|
| `ntdll.so` | `build/wine64/dlls/ntdll/ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `build/wine64/dlls/kernel32/x86_64-windows/kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `build/wine64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

This is automated in [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh).

---

## 9. Deploying into CrossOver

Once built, deploy the patched modules into a copy of CrossOver:

```bash

# From the Endfield_FineWine repo root

./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the 3 patched modules.
3. Adds the `lib64` rpath to `ntdll.so`.
4. Re-seals the bundle with an ad-hoc signature.
5. Verifies the bundle.
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.
