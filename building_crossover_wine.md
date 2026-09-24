Based on the existing project documentation, here is the comprehensive wiki documentation for the **building_crossover_wine** page in the Engineering Reference section.

---

# Building CrossOver's Wine from Source on Apple Silicon

> **Source area:** `build-from-source` (re-researched). Reliability: **high on mechanism, medium on exact v25 flags**. ⚠️ The exact flag strings below were reconstructed via a summarizing fetcher — **clone the repos and read `build_local.sh` + `.github/actions/configure_wine/action.yml` byte-for-byte before running.**

## Overview

This document describes how to build CrossOver's Wine from source on Apple Silicon. The resulting custom-patched Wine is the foundation for the Endfield_FineWine project, enabling Arknights: Endfield to run past its anti-cheat protections.

**Key architectural fact:** The DIY FOSS build produces **x86_64 (Intel) Wine binaries** that run under Rosetta 2 — it is **NOT** a native arm64 Wine. This is critical because the dw-proton int3 hack (`#ifdef __x86_64__`) only compiles into an x86_64 build.

## ⚡ Build-Viability Findings (Verified 2026-07-14)

These findings resolve earlier open questions and **change the recommended build path**:

1. **`cx-llvm` (the prebuilt patched CrossOver clang bottle) is GONE.** `brew tap gcenx/wine` now provides **only casks**, no `cx-llvm` formula. (Confirms GabLeRoux issue #51.)

2. **The CrossOver 26.3.0 source tarball does NOT bundle `clang`/`llvm`.** It's ~142 MB at `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz` and its `sources/` contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — **no `clang`, no `llvm`**.

3. **✅ We almost certainly don't need `win32on64` at all.** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, `EndfieldBase.dll` and all game DLLs at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), no custom compiler. **This is the recommended path.**

4. **Toolchain gaps on this machine:** system `bison` is 2.3 (need ≥3.0 → `brew install bison` and put it first on PATH); `mingw-w64` and `meson` are missing (`brew install mingw-w64 meson`). `pkg-config`, `git`, `make`, `flex` present.

5. Build target = **CrossOver 26.3 source** (the release whose `CrossOver.app` is installed; source is available).

## Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

## Source Download

- **Page:** <https://www.codeweavers.com/crossover/source> (⚠️ 403s to automated fetchers; use a browser)
- **Tarball pattern:** `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz`
- **Current line:** CrossOver 26 (Feb 2026) atop **Wine 11.0 + NTSync**

## Dependencies (Homebrew)

```bash

# toolchain

brew install bison flex mingw-w64 pkgconfig meson

# runtime libs

brew install freetype gnutls molten-vk sdl2

# DXVK (v21+): meson glslang

```bash

⚠️ **The #1 documented failure: `bison`.** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or configure dies with "Your bison version is too old" — often *after* a multi-hour build. Verify with `which bison` (must NOT be `/usr/bin/bison`).

## Environment Setup

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix clang)/bin/clang"      # or system clang
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14        # avoids "segment DLL" / linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

## Build Process

### Step 1: Fetch the Source

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
```bash

Or step by step:

```bash

# Download the tarball

curl -L -o crossover-sources-26.3.0.tar.gz \
  https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz

# Extract

tar xzf crossover-sources-26.3.0.tar.gz
cd crossover-sources-26.3.0/sources/wine
git init && git add -A && git commit -m "initial import" -m "CrossOver 26.3.0 Wine source"
```python

### Step 2: Apply Patches

```bash
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
```bash

The patch set and what each patch does: [patches/README.md](../patches/README.md).

### Step 3: Configure

```bash
mkdir -p "$BUILDROOT/wine-build64" && cd "$BUILDROOT/wine-build64"

# Run configure under Rosetta (x86_64 host)

arch -x86_64 "$SRC/configure" \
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
```yaml

**Key configure flags explained:**

| Flag | Purpose |
|---|---|
| `--enable-win64` | Build 64-bit-only Wine (no 32-bit support needed) |
| `--with-vulkan` | Enable Vulkan support (for MoltenVK path) |
| `--disable-tests` | Skip test suite (saves time) |
| `--without-x` | No X11 display server support (not needed on macOS) |

### Step 4: Build

```bash

# Build using all available cores

make -j$(sysctl -n hw.ncpu)
```bash

**Build time estimates:**
- 10-core M4: ~10 minutes
- 8-core M2: ~15-20 minutes
- 4-core M1: ~30-40 minutes
- CI runner (3 vCPU): 1.5–2.5 hours

## Output & Artifacts

The build produces the following patched modules in `$BUILDROOT/wine-build64/dlls/`:

| Module | Path | Contains |
|---|---|---|
| `ntdll.so` | `dlls/ntdll/ntdll.so` | The two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `dlls/kernel32/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports |

## Deployment into CrossOver

After building, deploy the patched modules into a copy of CrossOver:

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

**Manual swap** (for auditing purposes):

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## The `win32on64` Compiler Requirement (Legacy Path)

⚠️ **For historical context only** — the recommended path above skips `win32on64` entirely since Endfield is 64-bit only.

`win32on64` (32-bit Windows code inside a 64-bit x86_64 Mach-O) **requires CodeWeavers' patched clang/LLVM.** Stock Homebrew `llvm` will **not** correctly build `--enable-win32on64`. The `gcenx/wine/cx-llvm` Homebrew bottle is reported unavailable (GabLeRoux issue #51, May 2025).

## Two Canonical Recipes (Historical)

| | sarimarton gist | GabLeRoux cloud builder |
|---|---|---|
| Compiler source | builds CodeWeavers' **bundled** `clang/llvm` + `clang/clang` from the source tree (multi-hour) | installs prebuilt **`gcenx/wine/cx-llvm`** Homebrew bottle (skips LLVM compile) |
| Runs where | local (last validated on 2017 Intel MBP) | **GitHub Actions on `macos-latest`** |
| Status | **unmaintained** since Jan 2023 | version matrix tops out at **22.0.1 (2022)** — stale for CrossOver 25 |
| Output | `wine32on64` | `wine64` + `wine32on64` tarball artifacts |

⚠️ **Both are aging.** Reproducing against current CrossOver (25.x / Wine 10, or 26 / Wine 11) will require adapting these recipes.

## Troubleshooting

### `bison` version too old

**Symptom:** Configure fails with "Your bison version is too old" — often after a multi-hour build.

**Fix:** Install Homebrew's bison and ensure it's first on PATH:
```bash
brew install bison
which bison              # must NOT be /usr/bin/bison
bison --version          # must be ≥ 3.0
```bash

### `cx-llvm` unavailable

**Symptom:** `brew install gcenx/wine/cx-llvm` fails or installs only casks.

**Fix:** Since Endfield is 64-bit only, you don't need `win32on64` at all. Use the standard toolchain (system clang or Homebrew clang + `mingw-w64`) with `--enable-win64`.

### `distversion.h` missing

**Symptom:** Configure/make complains about a missing `wine/include/distversion.h`.

**Fix:** Create it by hand. Check the gist comments for the exact macro body. `[confidence: medium]`

### Build fails with "segment DLL" / linker errors

**Symptom:** Linker errors during the build.

**Fix:** Set `MACOSX_DEPLOYMENT_TARGET=10.14` in the environment before configuring.

### CrossOver version mismatch

**Symptom:** The swapped modules fail to load or the app crashes on launch.

**Fix:** Ensure your built Wine matches the CrossOver version installed. The swapped modules must match the build's Wine ABI. CrossOver **26.3** is the tested target.

## Open Questions

- ⚠️ Does the 64-bit-only build with stock clang actually configure and build cleanly against CrossOver 26.3's Wine source? This must be verified before the first build.
- Exact CrossOver 25/26 (Wine 10/11) configure flags — all captured flags are from the 19–22 era and may have been renamed/added (DXMT, vkd3d, MoltenVK).
- Whether the paid CrossOver vs. a FOSS build makes any difference for Endfield specifically.

## Primary Sources

- sarimarton gist (+ comments) — <https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647>
- GabLeRoux cloud builder — <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder> (read `build_local.sh` and `.github/actions/configure_wine/action.yml` directly)
- GabLeRoux issue #51 (cx-llvm unavailable) — <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues>
- Gcenx/wine-on-mac — <https://github.com/Gcenx/wine-on-mac>
- CrossOver 25 / Wine 10 (Phoronix) — <https://www.phoronix.com/news/CrossOver-25.0-Released>
- CodeWeavers ARM64 preview blog — <https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-c
