# Building CrossOver Wine from Source on Apple Silicon

> **Engineering Reference** — This document provides the complete technical procedure for building a custom CrossOver Wine from source on Apple Silicon macOS. This is a prerequisite for deploying the Endfield_FineWine patches.

---

## Overview

Building CrossOver's Wine from source allows us to apply the custom patches required for **Arknights: Endfield** to run on macOS (Rosetta 2 signal fixes, ACE anti-cheat kernel stubs, and dispatcher spoofing). The build produces **x86_64 Wine binaries** that run under **Rosetta 2** — this is **not** a native arm64 Wine build.

### Critical Findings (Verified 2026-07-14)

| Finding | Impact |
|---------|--------|
| **`cx-llvm` (patched Clang) is unavailable** from `gcenx/wine` Homebrew tap (GabLeRoux issue #51) | Must compile bundled Clang/LLVM from source tarball or use stock toolchain for 64-bit-only build |
| **CrossOver 26.3 source tarball (~142 MB) does NOT bundle `clang`/`llvm`** | Cannot build `win32on64` compiler from this tarball |
| **Endfield is 64-bit only** (loads at `0x140000000`) | **We don't need `win32on64`** — a 64-bit-only Wine builds with standard toolchain (Apple/Homebrew Clang + `mingw-w64`) |
| **DIY FOSS build = x86_64 under Rosetta 2** | The `#ifdef __x86_64__` int3 hack compiles in; native arm64 CrossOver is a separate CodeWeavers effort |

> **Recommended Path:** Build **64-bit-only Wine** with the **standard toolchain** — sidesteps the `cx-llvm` blocker entirely.

---

## Requirements

### Hardware & OS

- **Apple Silicon Mac** (M-series); Intel not supported
- **macOS 15 (Sequoia) or newer** — tested on macOS 27.0 and 26.5
- **Rosetta 2** installed: `softwareupdate --install-rosetta --agree-to-license`

### Software Dependencies (Homebrew)

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional (for full feature parity)

brew install gphoto2 gst-plugins-base krb5 sane-backends

# CrossOver < 22 additionally: faudio little-cms2 libpng mpg123

# DXVK (v21+): meson glslang

```html

> ⚠️ **Critical:** Homebrew's `bison` **must be ≥ 3.0 and first on PATH** (macOS system bison is 2.3). Verify with `which bison` — must **NOT** be `/usr/bin/bison`.

### CrossOver

- **CrossOver 26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover)
- Source tarball must match installed CrossOver's Wine base (Wine 11.0 for 26.3)

### Disk Space & Time

- **~5 GB** for build tree
- **~20–60 minutes** on M4 Pro (10-core); longer on fewer cores (1.5–2.5 h cold on 3-vCPU CI runner)

---

## Source Download

### Official Source

- **Page:** <https://www.codeweavers.com/crossover/source> (⚠️ 403 to automated fetchers — use browser)
- **Tarball Pattern:** `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz`
- **Current Target:** `crossover-sources-26.3.0.tar.gz` (Wine 11.0 + NTSync)

### Contents (Verified)

The 26.3.0 tarball's `sources/` contains:
```text
android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine
```bash
**Notably absent:** `clang`, `llvm` — confirming `win32on64` cannot be built from this tarball.

---

## Build Environment Setup

### Environment Variables

```bash
export PATH="/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin"
export CC="clang"
export CXX="clang++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14   # avoids "segment DLL" / linker errors
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Rosetta Host Build

The build **must run under `arch -x86_64`** (Rosetta) to produce x86_64 binaries:
```bash

# All configure/make commands should be prefixed with:

arch -x86_64 ./configure ...
arch -x86_64 make -j$(sysctl -n hw.ncpu)
```bash

---

## Build Process

### Step 1: Extract Source

```bash
tar -xzf crossover-sources-26.3.0.tar.gz
cd crossover-sources-26.3.0/sources/wine
git init && git add -A && git commit -m "CrossOver 26.3.0 Wine source"
```bash

### Step 2: Apply Patches

Apply all FineWine patches (24 patches, verified to apply cleanly):
```bash

# From repository root

./scripts/build-wine.sh apply

# Or manually:

git apply ../../patches/x64/stage1-macos/*.patch
git apply ../../patches/x64/stage2-dwproton/*.patch
```bash

### Step 3: Configure (64-bit Only)

```bash
mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"

arch -x86_64 ../../sources/wine/configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --without-quicktime --without-x
```bash

**Key Flags:**
- `--enable-win64` — 64-bit only (no `win32on64`)
- `--with-vulkan` — enables Vulkan support (MoltenVK)
- Disabled: audio backends, X11, capture devices — minimal build

### Step 4: Build

```bash
arch -x86_64 make -j$(sysctl -n hw.ncpu)
```bash

**Expected Output:**
- `dlls/ntdll/ntdll.so` (Unix-side .so)
- `dlls/kernel32/x86_64-windows/kernel32.dll` (PE DLL)
- `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` (PE EXE)
- Plus many other modules (we only swap 3 core modules)

### Step 5: Verify Build

```bash

# Check key patched modules exist

ls -la dlls/ntdll/ntdll.so
ls -la dlls/kernel32/x86_64-windows/kernel32.dll
ls -la dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe

# Quick sanity check

file dlls/ntdll/ntdll.so

# Should show: Mach-O 64-bit dynamically linked shared library x86_64

```bash

---

## Output Structure

The build produces a minimal Wine tree under `$BUILDROOT/wine64/`:
```bash
build/wine64/
├── dlls/
│   ├── ntdll/ntdll.so                    ← Patched: Rosetta fixes + QPC timing
│   ├── kernel32/x86_64-windows/kernel32.dll  ← Patched: int3 dispatcher spoof
│   └── ntoskrnl.exe/x86_64-windows/ntoskrnl.exe  ← Patched: 17 kernel stubs
└── ... (other modules — not swapped)
```html

> **Note:** This build intentionally **excludes** fonts, TLS, graphics libraries, etc. We surgically swap only the 3 patched modules into CrossOver, which provides everything else.

---

## Deployment into CrossOver

After building, deploy the patched modules into a copy of CrossOver:

### Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash
This creates `/Applications/CrossOver_Endfield_Patch.app` with:
- 3 patched modules swapped in
- `@loader_path/../../../lib64` rpath added to `ntdll.so`
- Bundle re-signed ad-hoc with entitlements preserved
- Signature verified

### Manual Deployment

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine64"

# Backup originals

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Critical: ntdll.so needs CrossOver's lib64 rpath for cxcompatdb → gnutls → D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal outer bundle (preserves CodeWeavers signatures + entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

---

## Verification

### 1. Bundle Verification

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Must pass before first launch

```bash

### 2. Module Verification

```bash

# Check rpath on ntdll.so

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# Should show @loader_path/../../../lib64

# Verify patched modules are x86_64

file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```javascript

### 3. Functional Test

```bash

# Test with a trivial app first

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine64 notepad
```bash

---

## Troubleshooting

### Build Failures

| Error | Cause | Fix |
|-------|-------|-----|
| `Your bison version is too old` | System bison (2.3) on PATH | `brew install bison` + ensure `/opt/homebrew/bin` first in PATH |
| `clang: error: unknown argument: '-fcommon'` | Older configure flags | Remove `-fcommon` from CFLAGS/CROSSCFLAGS |
| `wine/include/distversion.h` missing | Build system expects generated file | Create manually or run `make` in source dir first |
| `ld: library not found for -lgnutls` | Missing runtime libs | `brew install gnutls` + check `PKG_CONFIG_PATH` |

### Deployment Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| `"CrossOver_Endfield_Patch is damaged"` | Broken bundle seal | Re-run `swap-into-crossover.sh` (re-seals correctly) |
| `wineserver` exits 137 (SIGKILL) | `com.apple.provenance` xattr on bundle | Build in `$TMPDIR`, `mv` into place, re-seal before first launch |
| `cxcompatdb.so` fails to load | Missing `lib64` rpath on `ntdll.so` | `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so` |
| D3DMetal not initializing | `cxcompatdb.so` can't find `libgnutls.30.dylib` | Same as above — rpath fix enables backend selection |

### Architecture Mismatches

- **Error:** `Bad CPU type in executable` — Build ran natively (arm64) instead of under `arch -x86_64`
- **Fix:** Ensure all `configure`/`make` commands use `arch -x86_64`

---

## Patch Inventory (What We Build)

| Module | Patches Applied | Purpose |
|--------|----------------|---------|
| `ntdll.so` | `stage1-macos/0001`, `stage1-macos/0002`, `stage2-dwproton/misc/0004` | Rosetta NOP skip, privileged instruction fix, QPC timing |
| `kernel32.dll` | `stage2-dwproton/misc/0002`, `stage2-dwproton/misc/0003` | `KiUser*Dispatcher` int3 spoof + process gate |
| `ntoskrnl.exe` | `stage2-dwproton/em-backports/0001–0018` | 17 kernel function stubs/implementations |

Full patch details: [patches/README.md](../patches/README.md)

---

## Related Documentation

| Document | Purpose |
|----------|---------|
| [installation.md](installation.md) | Full end-to-end setup (build → deploy → bottle → game) |
| [scripts/README.md](../scripts/README.md) | All build/deploy scripts with options |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Deep dive on module swap, code-signing, SIP |
| [13-working-solution.md](13-working-solution.md) | Complete working solution overview |
| [patches/README.md](../patches/README.md) | Patch inventory, licensing, provenance |

---

## Advanced: Customizing the Build

### Enable Additional Features

```bash

# Add to configure flags:

--with-vkd3d              # D3D12→Vulkan (requires vkd3d source)
--with-dxmt               # DXMT backend (requires dxmt source)
--enable-winevulkan       # Wine's Vulkan loader
```bash

### Debug Build

```bash
CFLAGS="-g -O0" CXXFLAGS="-g -O0" \
arch -x86_64 ../../sources/wine/configure --enable-debug ...
```bash

### Cross-Compilation Notes

- This build **cross-compiles** x86_64 PE modules on arm64 host via Rosetta
- `mingw-w64` provides the Windows cross-compiler toolchain
