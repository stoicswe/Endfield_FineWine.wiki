# Building CrossOver Wine from Source

**Section:** Engineering Reference  
**Project:** FineWine — Gaming Compatibility on Apple Silicon (ARM)  
**Page:** `building_crossover_wine`

---

## Overview

This page documents how to build CrossOver's Wine from source on Apple Silicon. It covers the build-viability findings, toolchain requirements, step-by-step build instructions, and deployment considerations for the FineWine project.

FineWine runs Windows games on Apple Silicon Macs. The project contains two sub-projects:

- **[FineWine (standalone)](../README.md#finewine-standalone)** — a standalone menu bar app with its own Wine runtime. No CrossOver or Rosetta 2 required.
- **[FineWine Patcher](../README.md#finewine-patcher)** — patches a licensed copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS.

This page focuses on **building the Wine components** that feed into the FineWine Patcher path (and, where relevant, the standalone runtime).

> [!NOTE]
> Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, and all game DLLs load at 64-bit addresses. A **64-bit-only Wine** is sufficient and avoids the need for CodeWeavers' patched `win32on64` compiler toolchain.

---

## Build-Viability Findings

Verified 2026-07-14 on an Apple M3, macOS 26.5, with Homebrew and Xcode Command Line Tools.

| Finding | Detail |
|---|---|
| `cx-llvm` is gone | `brew tap gcenx/wine` now provides only casks, no `cx-llvm` formula. |
| CrossOver 26.3 source has no clang/llvm | The ~142 MB tarball at `media.codeweavers.com` contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — **no `clang` or `llvm`**. |
| 64-bit-only is enough | Endfield is 64-bit only, so a standard toolchain (Apple/Homebrew clang + `mingw-w64`) builds a 64-bit Wine without the custom `win32on64` compiler. |
| Toolchain gaps | System `bison` is 2.3 (need ≥3.0); `mingw-w64` and `meson` are missing. `pkg-config`, `git`, `make`, `flex` are present. |
| Build target | CrossOver 26.3 source — the release whose `CrossOver.app` is installed. |

> [!TIP]
> The DIY FOSS build produces **x86_64 (Intel) Wine binaries that run under Rosetta 2** — not a native arm64 Wine. This is good news for the port: the dw-proton int3 hack is `#ifdef __x86_64__`, so it compiles in this build path.

---

## Prerequisites

Before building, install the following on your Apple Silicon Mac:

### Required Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### Homebrew Dependencies

```bash

# Toolchain

brew install bison mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional workflow dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

> [!WARNING]
> **Bison version is critical.** Homebrew's `bison` must be **≥ 3.0** and must come **before** macOS's system `bison` (2.3) on `PATH`. Configure fails with "Your bison version is too old" — often after a multi-hour build — if this is wrong. Verify with:
> ```bash
> which bison   # must NOT be /usr/bin/bison
> ```

---

## Source Download

CrossOver source tarballs are published by CodeWeavers:

- Page: <https://www.codeweavers.com/crossover/source>
- Tarball pattern: `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz`
- Current line: **CrossOver 26** (Feb 2026) atop **Wine 11.0 + NTSync**

> [!NOTE]
> The source directory listing at `media.codeweavers.com/pub/crossover/source/` returns HTTP 403 to automated fetches. Use a browser to discover the exact newest filename.

For FineWine, target **CrossOver 26.3** — the release whose `CrossOver.app` is installed. The game fails identically on 26.3 and 27-Preview, so 26.3 is a fine build/swap target.

---

## Build Environment

Set up the environment as documented in GabLeRoux's `build_local.sh`:

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"   # if cx-llvm is available
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14            # avoids "segment DLL" / linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

> [!CAUTION]
> `cx-llvm` is no longer available from the `gcenx/wine` tap (GabLeRoux issue #51, May 2025). If you cannot install it, you must compile the bundled `clang/llvm` from the CrossOver source tarball yourself — a multi-hour process.

---

## Step-by-Step Build Instructions

### Step 1: Extract the Source

```bash
tar -xzf crossover-sources-26.3.0.tar.gz
cd crossover-sources-26.3.0
```javascript

### Step 2: Build the 64-bit Tree

```bash
mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"

CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x

make -j$(sysctl -n hw.ncpu)
```bash

### Step 3: Build the 32-on-64 Tree (Optional)

Only needed if you require 32-bit Windows program support. Endfield does not.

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
> Pre-22 builds appended `-fcommon` to `CROSSCFLAGS`/`CFLAGS` and used `--without-vkd3d` in the 32on64 tree. The `configure_wine` composite action does **not** set `--prefix` or a `--host`/`--build` triple.

### Step 4: Verify Output

Binaries land in `usr/local/bin/` (`wine64`, `wine32on64`) inside the install/artifact tree.

```bash

# Check architecture

file "$INSTALLROOT/usr/local/bin/wine64"
file "$INSTALLROOT/usr/local/bin/wineserver"

# Version

"$INSTALLROOT/usr/local/bin/wine64" --version
```bash

### Step 5: De-quarantine

```bash
sudo xattr -r -d com.apple.quarantine "$INSTALLROOT"
```python

---

## Important Architectural Notes

### The `win32on64` Compiler Requirement

`win32on64` (32-bit Windows code inside a 64-bit x86_64 Mach-O) **requires CodeWeavers' patched clang/LLVM.** Stock Homebrew `llvm` will **not** correctly build `--enable-win32on64`.

You get the patched compiler by either:
1. `brew install gcenx/wine/cx-llvm` (fast, but currently unavailable — see issue #51), **or**
2. Compiling the `clang/llvm` + `clang/clang` directories inside the CrossOver source tarball (slow, but self-contained and version-matched).

### DIY FOSS Build vs. Native arm64

| Aspect | DIY FOSS Build | Native arm64 CrossOver |
|---|---|---|
| Architecture | x86_64 under Rosetta 2 | Native ARM64 |
| dw-proton int3 hack | ✅ Compiles (`#ifdef __x86_64__`) | ❌ Compiles out entirely |
| Toolchain | Standard clang + mingw-w64 | CodeWeavers' patched clang/LLVM |
| Status | Recommended for today | Future-facing (CrossOver 27+) |

The platform is trending toward native arm64 exactly where the `#ifdef __x86_64__` int3 hack would vanish. Pin to an x86_64 CrossOver base for now.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Your bison version is too old` | System bison 2.3 is first on PATH | Put Homebrew bison first: `export PATH="$(brew --prefix bison)/bin:$PATH"` |
| `cx-llvm` not found | Removed from `gcenx/wine` tap | Compile bundled clang/llvm from source tarball, or use standard clang for 64-bit-only build |
| `distversion.h` missing | Configure expects generated header | Create it by hand (check gist comments for exact macro body) |
| `wine32on64` build fails | Stock clang can't emit thunk code | Use CodeWeavers' patched clang/LLVM, or skip 32-on-64 (not needed for Endfield) |
| Binaries killed at exec | Quarantine attribute | Run `xattr -drs com.apple.quarantine` on the install tree |

---

## Related Documentation

| Topic | Document |
|---|---|
| FineWine project overview | [README](../README.md) |
| FineWine Patcher | [patcher-app/README.md](../patcher-app/README.md) |
| Swapping Wine into CrossOver | [05-swapping-into-crossover.md](05-swapping-into-crossover.md) |
| dw-proton ACE patches | [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) |
| CrossOver Wine architecture | [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) |
| Installation & setup | [installation.md](../installation.md) |
| Patches reference | [patches/README.md](../patches/README.md) |
| Scripts reference | [scripts/README.md](../scripts/README.md) |
| Engineering notes index | [project-information/README.md](project-information/README.md) |

---

## Primary Sources

- sarimarton compile gist — <https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647>
- GabLeRoux cloud builder — <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder>
- GabLeRoux issue #51 (cx-llvm unavailable) — <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues>
- Gcenx/wine-on-mac — <https://github.com/Gcenx/wine-on-mac>
- MacPorts wine-crossover — <https://ports.macports.org/port/wine-crossover/>
- CrossOver 25 / Wine 10 (Phoronix) — <https://www.phoronix.com/news/CrossOver-25.0-Released>
- CodeWeavers ARM64 preview blog — <https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview>
- CrossOver source — <https://www.codeweavers.com/crossover/source>

---

## Open Questions

- Does `gcenx/wine/cx-llvm` still install, or must you now compile bundled clang/LLVM from the v25/v26 tarball? (issue #51)
- Exact CrossOver 25/26 (Wine 10/11) configure flags — all captured flags are from the 19–22 era and may have been renamed/added (DXMT, vkd3d, MoltenVK).
- Verbatim `distversion.h` contents.
- Whether the paid CrossOver vs. a FOSS build makes any difference for Endfield specifically.

---

> [!TIP]
> **Don't want developer tools?** The [FineWine Patcher.app](../patcher-app/README.md) does the build and deploy steps from a GUI with pre-built modules. Its **Automated Setup…** button covers the whole fresh install for Arknights: Endfield.
