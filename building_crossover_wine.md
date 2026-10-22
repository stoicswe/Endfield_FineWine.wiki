# Building CrossOver Wine from Source

> **Engineering Reference** — Complete guide to building CrossOver's Wine on Apple Silicon for the Endfield_FineWine project.

---

## Overview

This document covers the complete process of building CrossOver's Wine from source on Apple Silicon (M-series) Macs. The build produces **x86_64 Wine binaries that run under Rosetta 2** — this is intentional and required for the Endfield_FineWine patches (the critical `int3` dispatcher spoof is guarded by `#ifdef __x86_64__`).

> **Key Insight:** Arknights: Endfield is **64-bit only**. This means we **do not need `win32on64`** (the 32-bit-on-64-bit scheme that requires CodeWeavers' patched Clang). A **64-bit-only Wine builds with the standard toolchain** (Apple/Homebrew Clang + `mingw-w64`), completely sidestepping the `cx-llvm` availability issue.

---

## Prerequisites

### Hardware & OS Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~20–60 min on M4 Pro (10-core); 1.5–2.5 h cold on 3-vCPU CI runner |

### Required Software

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional but recommended:

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

> ⚠️ **Critical: bison version** — Homebrew's `bison` (≥3.0) **must be ahead of macOS's system bison (2.3) on PATH**, or configure fails with "Your bison version is too old" — often *after* a multi-hour build.
> ```bash
> # Verify
> which bison
> # Must NOT be /usr/bin/bison
> bison --version
> # Must show 3.x or higher
> ```

---

## Source Acquisition

### CrossOver Source Tarball

CrossOver publishes Wine source tarballs matching each release:

```bash

# CrossOver 26.3 (Wine 11.0) — current target

VERSION="26.3.0"
curl -L -o crossover-sources-${VERSION}.tar.gz \
  "https://media.codeweavers.com/pub/crossover/source/crossover-sources-${VERSION}.tar.gz"

# Extract

tar -xzf crossover-sources-${VERSION}.tar.gz

# Creates: crossover-sources-${VERSION}/sources/wine/

```bash

> **Note:** The source directory listing at `https://media.codeweavers.com/pub/crossover/source/` returns HTTP 403 to automated fetchers. Use a browser to verify the exact filename if the pattern above fails.

### Alternative: Gcenx/winecx Git Mirror

```bash

# Community-maintained fork tracking CrossOver releases

git clone https://github.com/Gcenx/winecx.git -b crossover-wine
cd winecx

# Check out the tag matching your CrossOver version

git checkout crossover-26.3.0  # or similar tag
```bash

---

## Build Configuration

### Environment Setup

```bash

# Force x86_64 build under Rosetta 2 (required for int3 hack)

export ARCH_FLAGS="-arch x86_64"
export CC="clang ${ARCH_FLAGS}"
export CXX="clang++ ${ARCH_FLAGS}"

# Ensure Homebrew bison is first on PATH

export PATH="$(brew --prefix bison)/bin:${PATH}"

# Deployment target (avoids "segment DLL" / linker errors)

export MACOSX_DEPLOYMENT_TARGET=10.14

# Build directories

export BUILDROOT="${PWD}/build"
export SRCDIR="${PWD}/crossover-sources-26.3.0/sources/wine"  # or winecx source dir
mkdir -p "${BUILDROOT}/wine64"
```bash

### Configure Flags (64-bit Only)

```bash
cd "${BUILDROOT}/wine64"

"${SRCDIR}/configure" \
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
  --without-x \
  CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
  CXXFLAGS="-g -O2" \
  LDFLAGS="-Wl,-headerpad_max_install_names" \
  CROSSCFLAGS="-g -O2"
```python

> **Why no `--enable-win32on64`?** Endfield is 64-bit only. The `win32on64` scheme exists solely for 32-bit Windows apps and requires CodeWeavers' patched Clang. Skipping it means:
> - Standard Apple/Homebrew Clang works perfectly
> - No `cx-llvm` dependency
> - Faster, simpler build
> - The `int3` hack still compiles (it's `#ifdef __x86_64__`)

---

## Building

### Compile

```bash

# Use all available cores

make -j$(sysctl -n hw.ncpu)

# On M4 Pro (12-core): ~20 min

# On M3 (8-core): ~35 min

# On CI (3 vCPU): ~1.5–2.5 h cold

```bash

### Verify Build Output

```bash

# Key binaries produced

ls -la "${BUILDROOT}/wine64/"*.exe "${BUILDROOT}/wine64/"*.dll 2>/dev/null | head -20

# Critical modules for Endfield_FineWine:

# - dlls/ntdll/ntdll.so

# - dlls/kernel32/x86_64-windows/kernel32.dll

# - dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe

```bash

---

## Applying Endfield_FineWine Patches

The patches are applied **before** building. The repository provides a scripted approach:

```bash

# From the Endfield_FineWine repo root

cd /path/to/Endfield_FineWine

# One-shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # Git-apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```python

### Patch Categories

| Patch Set | Location | Purpose |
|-----------|----------|---------|
| **Stage 1 (macOS)** | `patches/stage1-macos/` | Two Rosetta 2 signal-handling fixes in `signal_x86_64.c` |
| **Stage 2 (dw-proton)** | `patches/stage2-dwproton/` | 17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC timing |
| **ACE-CORE** | `patches/stage2-dwproton/ace-core/` | 7 new `ntoskrnl.exe` imports + `lsass.exe` stub for late-2026 driver |

See [patches/README.md](../patches/README.md) for the complete patch inventory and licensing (LGPL-2.1-or-later).

---

## Post-Build: Deploying into CrossOver

The built Wine is **minimal** (no graphics, fonts, TLS). We **surgically swap only 3 core modules** into a copy of CrossOver, which provides everything else (D3DMetal, MoltenVK, fonts, etc.).

### Automated Deployment (Recommended)

```bash

# From Endfield_FineWine repo root

./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` → staging area
2. Swaps in the 3 patched modules (+ GPTK4 D3DMetal if `GPTK_DIR` is set)
3. Injects `@loader_path/../../../lib64` rpath into `ntdll.so` (critical for `cxcompatdb.so` → D3DMetal)
4. Re-seals the bundle with ad-hoc signature
5. Verifies the signature
6. Moves to `/Applications/CrossOver_Endfield_Patch.app`

### Manual Deployment (For Auditing)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="${APP}/Contents/SharedSupport/CrossOver"
B="${PWD}/build/wine-build64"  # Your build output directory

# 1. Copy CrossOver (must be 26.3)

ditto --noextattr --noqtn /Applications/CrossOver.app "${APP}"

# 2. Backup and swap the 3 modules

for f in \
  x86_64-unix/ntdll.so \
  x86_64-windows/kernel32.dll \
  x86_64-windows/ntoskrnl.exe; do
  mv "${CXR}/lib/wine/${f}" "${CXR}/lib/wine/${f}.cxorig"
done

cp "${B}/dlls/ntdll/ntdll.so"                           "${CXR}/lib/wine/x86_64-unix/ntdll.so"
cp "${B}/dlls/kernel32/x86_64-windows/kernel32.dll"     "${CXR}/lib/wine/x86_64-windows/kernel32.dll"
cp "${B}/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "${CXR}/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. CRITICAL: Add lib64 rpath to ntdll.so (enables cxcompatdb.so → D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "${CXR}/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "${CXR}/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the outer bundle (preserves CodeWeavers signatures & entitlements)

xattr -drs com.apple.quarantine "${APP}"
xattr -rd com.apple.FinderInfo "${APP}"
codesign --force --sign - --preserve-metadata=entitlements "${APP}"
codesign --verify --deep --strict "${APP}" && echo "✅ Patched app verifies"
```bash

> **Why re-seal instead of strip?** Stripping the signature (`rm -rf Contents/_CodeSignature`) works only while the copy has no `com.apple.provenance` xattr. Once macOS attaches provenance (e.g., from a downloaded/copied bundle), a stripped bundle gets **SIGKILL on every binary** (exit 137) and shows "damaged and can't be opened". Re-sealing ad-hoc with `--preserve-metadata=entitlements` works reliably.

---

## Module Map: What Gets Swapped

| Patched Module | Location in CrossOver | Contains |
|----------------|----------------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 NOP-skip (`0F 1F`), privileged-instruction fix (`mov cr3`), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUserApcDispatcher` / `KiUserCallbackDispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (guarded mutex, process/thread metadata, bugcheck callbacks, memory tracking) |

All other libraries (graphics, audio, window management, fonts, TLS) remain **stock CodeWeavers binaries**.

---

## Verification

### Quick Smoke Test

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Test wine binary loads

"${CXR}/bin/wine" --version

# Should show: wine-11.0 (or similar)

# Test ntdll.so loads with rpath

DYLD_PRINT_LIBRARIES=1 "${CXR}/bin/wine" --version 2>&1 | grep -E "ntdll|libgnutls"

# Should show ntdll.so loading and finding libgnulib via @loader_path/../../../lib64

```bash

### Full Integration Test

Proceed to [Installation & Setup](installation.md#4-create-the-bottle-and-install-the-game) to create the bottle and test Endfield.

---

## Troubleshooting

### Build Failures

| Error | Cause | Fix |
|-------|-------|-----|
| `Your bison version is too old` | System bison (2.3) ahead of Homebrew bison | `export PATH="$(brew --prefix bison)/bin:${PATH}"` and re-run configure |
| `clang: error: unknown argument: '-fcommon'` | Old flag in CFLAGS | Remove `-fcommon` from CFLAGS/CROSSCFLAGS |
| `wine/include/distversion.h` missing | Generated file not created | Create manually or run `make -C "${SRCDIR}" distversion.h` first |
| `ld: framework not found CoreFoundation` | SDK path issue | Ensure `xcode-select -p` points to valid Xcode/CLT |

### Deployment Failures

| Symptom | Cause | Fix |
|---------|-------|-----|
| `"CrossOver_Endfield_Patch is damaged"` on launch | Broken bundle seal / provenance xattr | Re-run `swap-into-crossover.sh` (it stages in `$TMPDIR` then moves, avoiding provenance) |
| `wineserver` exits 137 immediately | Stripped signature on provenance-tagged bundle | Use re-seal method (ad-hoc with `--preserve-metadata=entitlements`), not strip |
| `cxcompatdb.so` fails to load (`libgnutls.30.dylib` not found) | Missing rpath on `ntdll.so` | `install_name_tool -add_rpath "@loader_path/../../../lib64" .../ntdll.so` |
| `D3DMetal` not applied (falls back to wined3d) | `cxcompatdb.so` couldn't load | Same as above — rpath fix on `ntdll.so` |

### CrossOver Version Mismatch

```text
CrossOver.app is version X, expected 26.3
```text

The swapped modules must match the Wine ABI of the CrossOver install. **Install CrossOver 26.3 exactly** from [codeweavers.com](https://www.codeweavers.com/crossover).

---

## Advanced: GPTK4 / D3DMetal 4 Integration (Optional)

CrossOver 26.3 bundles **D3DMetal 3.0**. Apple's **Game Porting Toolkit 4** provides **D3DMetal 4.
