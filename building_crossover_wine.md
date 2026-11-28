# Building CrossOver Wine from Source

> **Engineering Reference** — This document covers the complete process of building CrossOver's Wine from source on Apple Silicon, including toolchain requirements, configuration flags, build procedures, and deployment into CrossOver.app.

---

## Overview

CrossOver's Wine is a fork of upstream Wine with CodeWeavers patches. Building it from source is necessary to apply the custom patches that enable Arknights: Endfield to run on macOS (Rosetta 2 signal fixes, ACE anti-cheat patches, etc.).

**Key Finding:** Arknights: Endfield is **64-bit only**, so we can build a **64-bit-only Wine** using the standard toolchain (Apple/Homebrew clang + mingw-w64), **sidestepping the need for CodeWeavers' patched `cx-llvm`** which is required for `win32on64` (32-bit support).

---

## Prerequisites

### Hardware & OS

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series) |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 26.5 & 27.0 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Xcode CLT** | `xcode-select --install` |

### Homebrew Dependencies

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional (pulled by workflow)

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

> ⚠️ **Critical:** Homebrew's `bison` (≥ 3.0) **must be first on PATH**, ahead of macOS's system bison (2.3). Configure dies with "Your bison version is too old" otherwise — often after a multi-hour build.
> ```bash
> export PATH="$(brew --prefix bison)/bin:$PATH"
> which bison  # Must NOT be /usr/bin/bison
> ```

---

## Source Acquisition

### CrossOver 26.3 Source (Recommended)

```bash

# Download (use browser — directory listing returns 403 to automated fetchers)

# https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz

# Or clone the community mirror

git clone https://github.com/Gcenx/winecx.git -b crossover-wine
cd winecx
```text

**Source Layout** (`crossover-sources-26.3.0.tar.gz` ~142 MB):
```yaml
sources/
├── android, cabextract, freetype, glib, gnutls, makedep
├── moltenvk, po4a, vkd3d, wine
└── (NO clang/llvm — removed after v20.0.1)
```bash

---

## Build Configuration

### Environment Setup

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC=clang
export CXX=clang++
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14  # Avoids "segment DLL" / linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 64-bit-only Build (Recommended for Endfield)

Since Endfield is 64-bit only, we build **without `win32on64`**:

```bash
mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"

CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
CROSSCFLAGS="-g -O2" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x

make -j$(sysctl -n hw.ncpu)
```python

### Build Under Rosetta 2 (Required)

The DIY FOSS build produces **x86_64 binaries that run under Rosetta 2** — this is intentional and required because the dw-proton int3 hack is `#ifdef __x86_64__`.

```bash

# Force x86_64 build environment

arch -x86_64 bash -c '
  export CC=clang
  export CXX=clang++

# ... configure & make as above

'
```bash

---

## Applying Patches

The FineWine patch set is applied to the Wine source tree before building:

```bash
cd <wine-source-root>

# Apply all patches (24 patches, verified to apply cleanly)

git apply ../patches/x64/stage1-macos/*.patch      # Rosetta 2 fixes
git apply ../patches/x64/stage2-dwproton/*.patch   # ACE anti-cheat patches
```javascript

### Patch Categories

| Patch Set | Location | Purpose |
|-----------|----------|---------|
| **Stage 1 (macOS)** | `patches/x64/stage1-macos/` | Two Rosetta 2 signal fixes: `0F 1F` NOP skip + `mov cr3` → `PRIV_INSTRUCTION` |
| **Stage 2 (dw-proton)** | `patches/x64/stage2-dwproton/` | ACE patches: int3 `KiUser*Dispatcher` spoof, `ntoskrnl.exe` em-backports (17 functions), `NtDelayExecution` QPC timing |

See [patches/README.md](../patches/README.md) for complete patch inventory and licensing.

---

## Build Output

### Key Artifacts

```text
build/wine-build64/
├── dlls/ntdll/ntdll.so                           # Rosetta fixes + QPC timing
├── dlls/kernel32/x86_64-windows/kernel32.dll     # int3 KiUser*Dispatcher spoof
├── dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe # 17 em-backports
└── (other Wine libraries)
```text

### Minimal Build

The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). This is fine because we **surgically swap only 3 core modules** into CrossOver, which already provides everything else (D3DMetal, MoltenVK, fonts, TLS, etc.).

---

## Deployment into CrossOver

### Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash
This script:
1. Copies `/Applications/CrossOver.app` to a staging folder
2. Swaps in the 3 patched modules
3. Adds required `LC_RPATH` to `ntdll.so` (`@loader_path/../../../lib64`)
4. Re-seals the bundle with ad-hoc signature
5. Verifies signature and moves to `/Applications/CrossOver_Endfield_Patch.app`

### Manual Deployment

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 1. Copy CrossOver (must be 26.3)

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Backup originals

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 3. Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 4. Fix ntdll.so rpath (critical for D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5. Re-seal outer bundle (preserves CodeWeavers signatures & entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> ⚠️ **Why re-seal instead of strip signature:** Stripping only works while the copy has no `com.apple.provenance` xattr. Once launched, macOS tags it and every binary gets SIGKILL (exit 137). Re-sealing the outer bundle ad-hoc works either way and preserves nested CodeWeavers signatures.

---

## Bundle Identifier Separation

To prevent macOS Launch Services from routing bottle launchers to the stock CrossOver:

```bash

# Change CFBundleIdentifier in Contents/Info.plist

# From: com.codeweavers.CrossOver

# To:   com.codeweavers.CrossOvEF  (25 chars, same byte length)

```text

The seed launcher templates (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`) are also patched to target the new bundle ID.

---

## Verification

### Check Patched Modules

```bash

# Verify ntdll.so has the rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# Verify all three modules are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### Test Launch

```bash

# Create bottle and install game (see installation.md)

./scripts/create-bottle.sh

# Then install Gryphline launcher into the bottle

# Launch from patched app

open /Applications/CrossOver_Endfield_Patch.app

# In CrossOver: select "Arknights Endfield" bottle → Start → "Launch with DirectX 11"

```bash

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| `bison` version too old | System bison (2.3) on PATH | `export PATH="$(brew --prefix bison)/bin:$PATH"` |
| `cx-llvm` not found | Removed from Homebrew tap | Use 64-bit-only build (standard clang) |
| `distversion.h` missing | Configure needs it | Create manually: `echo '#define WINE_VERSION "11.0"' > wine/include/distversion.h` |
| Bundle "damaged" on launch | Broken code signature | Re-seal with `codesign --force --sign - --preserve-metadata=entitlements` |
| D3DMetal not loading | `ntdll.so` missing `lib64` rpath | `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so` |
| White screen / error 1114 | Overwrote D3D DLLs with `apple_gptk` copies | Restore stock `d3d11/d3d12/dxgi.dll` from CrossOver.app |

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [installation.md](installation.md) | Full installation & setup guide |
| [patches/README.md](../patches/README.md) | Complete patch inventory & licensing |
| [scripts/README.md](../scripts/README.md) | Build/swap/bottle/launch scripts reference |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Deep dive on CrossOver patching & code-signing |
| [13-working-solution.md](13-working-solution.md) | Complete working solution overview |
| [technical.md](technical.md) | Technical architecture & under the hood |

---

## Appendix: Build Script Reference

The canonical build script is [`scripts/build-wine.sh`](../scripts/build-wine.sh):

```bash

# One-shot build

./scripts/build-wine.sh all

# Step by step

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # make -j
```yaml

---

## License & Attribution

- **Wine patches**: LGPL-2.1 (Wine portions), upstream Wine license
- **dw-proton patches**: LGPL-2.1 (ported from Dawn Winery / dw-proton)
- **Custom Rosetta fixes**: MIT (this repository)
- **CrossOver binaries**: Proprietary (CodeWeavers) — not redistributed, only patched in-place

See [patches/README.md](../patches/README.md) for detailed provenance of each patch.
