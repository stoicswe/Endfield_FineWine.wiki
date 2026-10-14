# Building CrossOver Wine from Source

Building a custom-patched CrossOver Wine for Apple Silicon is the foundational engineering step in the Endfield_FineWine project. This document provides comprehensive instructions for building CrossOver's Wine from source, applying the Endfield patches, and preparing the build for deployment into a CrossOver copy.

## Overview

The Endfield_FineWine project requires a custom Wine build with specific patches that:

1. Fix **Rosetta 2 signal handling** for VMProtect/TenProtect protected code (`0F 1F` NOP skipping and privileged instruction classification)
2. Port **dw-proton anti-cheat patches** for ACE compatibility
3. Build a **64-bit-only Wine** (no `win32on64` needed — Endfield is 64-bit only)

The build produces an x86_64 Wine that runs under Rosetta 2 on Apple Silicon. This is intentional: the dw-proton int3 hack is guarded by `#ifdef __x86_64__` and only compiles into an x86_64 build.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~20–60 min on a 10-core M4; 1.5–2.5 h cold on slower machines |

---

## Step 1: Install Dependencies

### 1.1 Toolchain

```bash

# Xcode Command Line Tools (if not already installed)

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add Homebrew to PATH for this session

echo 'eval "$(/opt/homebrew/bin/brew shell bash)"' >> ~/.zshrc
source ~/.zshrc
```bash

### 1.2 Build Dependencies

```bash

# Core build tools

brew install bison meson pkg-config flex

# Cross-compilation tools

brew install mingw-w64

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional tools

brew install git make
```bash

> **⚠️ Critical: bison version.** Homebrew's bison must be ≥ 3.0 and ahead of macOS's system bison (2.3), otherwise configure fails with "Your bison version is too old." Verify:
> ```bash
> which bison        # Must NOT be /usr/bin/bison
> bison --version
> ```

### 1.3 Verify Toolchain

```bash

# Verify all tools are accessible

which bison meson pkg-config flex git make
which mingw-w64-x86_64-wine-pkg-config || which x86_64-w64-mingw32-pkg-config

# Verify clang

which clang
clang --version
```bash

---

## Step 2: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

The repository contains:
- `patches/` — Wine patches (LGPL-2.1-or-later)
- `scripts/` — Build, deploy, and launch scripts
- `docs/` — Engineering documentation
- `patcher-app/` — FineWine Patcher.app GUI (SwiftPM)

---

## Step 3: Build the Patched Wine

The build process is automated by `scripts/build-wine.sh`. This script handles the entire pipeline: dependencies → fetch source → apply patches → configure → build.

### 3.1 One-Shot Build

```bash
./scripts/build-wine.sh all
```bash

This runs all steps sequentially. Estimated time: 20–60 minutes on a fast M4, longer on fewer cores.

### 3.2 Step-by-Step Build

For debugging or auditing, run each step individually:

```bash

# Step 1: Install dependencies (Homebrew packages)

./scripts/build-wine.sh deps

# Step 2: Download CrossOver 26.3 Wine source (~142 MB) and git-init it

./scripts/build-wine.sh fetch

# Step 3: Apply all 24 patches

./scripts/build-wine.sh apply

# Step 4: Configure (64-bit-only, under arch -x86_64)

./scripts/build-wine.sh configure

# Step 5: Build

./scripts/build-wine.sh build
```yaml

### 3.3 Understanding the Build Process

#### Source Fetch

The script downloads the CrossOver 26.3 source tarball from CodeWeavers:
```text
https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz
```text

It extracts the `sources/wine` directory and initializes it as a git repository so patches can be applied with `git apply`.

#### Patch Application

The patch set consists of:

| Patch Family | Origin | Purpose |
|---|---|---|
| `stage1-macos/` | **Our fixes** | Rosetta 2 signal handling: `0F 1F` NOP skip + privileged instruction classification |
| `stage2-dwproton/` | dw-proton (Dawn Winery) | ACE anti-cheat: 17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC timing |

The patches are applied with `git apply` to ensure clean, auditable application.

#### Configuration

The build is configured as a **64-bit-only Wine** under Rosetta 2:

```bash
arch -x86_64 ./configure \
  --enable-win64 \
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
```python

**Key configuration decisions:**

- **`--enable-win64`**: Builds 64-bit Wine only. No `win32on64` needed since Endfield is 64-bit only.
- **`arch -x86_64`**: Forces x86_64 build under Rosetta 2. This is critical — the dw-proton int3 hack requires `#ifdef __x86_64__`.
- **Minimal build**: No bundled fonts, TLS, or graphics libraries. CrossOver provides these at runtime.
- **No `cx-llvm` / `win32on64`**: Sidesteps the unavailable CrossOver patched clang. Standard toolchain works for 64-bit-only builds.

#### Build

```bash
make -j$(sysctl -n hw.ncpu)
```javascript

The build produces the following key modules:

| Module | Path | Contains |
|---|---|---|
| `ntdll.so` | `dlls/ntdll/ntdll.so` | Rosetta 2 signal fixes, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `dlls/kernel32/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `dlls/ntoskrnl.exe/ntoskrnl.exe` | 17 backported NT kernel functions |

---

## Step 4: Understand the Build Output

After a successful build, the output tree is at `build/wine-build64/`. The key files for deployment are:

```text
build/wine-build64/
├── dlls/
│   ├── ntdll/
│   │   └── ntdll.so              ← Patched (Rosetta fixes + QPC timing)
│   ├── kernel32/
│   │   └── x86_64-windows/
│   │       └── kernel32.dll       ← Patched (int3 dispatcher spoof)
│   └── ntoskrnl.exe/
│       └── x86_64-windows/
│           └── ntoskrnl.exe       ← Patched (17 em-backports)
```text

These three modules are the only files that need to be swapped into CrossOver. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

---

## Step 5: Deploy into CrossOver

Once the build is complete, deploy the patched modules into a copy of CrossOver:

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules
3. Optionally installs GPTK4/D3DMetal if `GPTK_DIR` is set
4. Re-seals the bundle with an ad-hoc signature
5. Verifies the signature
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

### Manual Swap (for auditing)

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Move originals aside as backups

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of strip?** A bundle with a broken seal gets flagged as "damaged" by macOS and every binary inside is killed. The ad-hoc re-seal preserves CodeWeavers' nested signatures and the app's entitlements while allowing the swapped modules to load.

---

## Step 6: Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates a "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal graphics backend
- DLSS (MetalFX) enabled
- MSync enabled

Then install the Gryphline launcher into the bottle via CrossOver's GUI.

---

## Step 7: Launch the Game

```bash
./scripts/launch-endfield.sh
```bash

Or launch manually:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```python

---

## Build Architecture Diagram

```python
┌─────────────────────────────────────────────────────────────────┐
│                    Build Pipeline                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Fetch  ──→  Download CrossOver 26.3 source (~142 MB)       │
│                  Extract sources/wine, git init                │
│                                                                 │
│  2. Apply  ──→  git apply 24 patches                           │
│                  ├── stage1-macos/ (Rosetta 2 fixes)            │
│                  └── stage2-dwproton/ (ACE anti-cheat ports)    │
│                                                                 │
│  3. Configure  ──→  arch -x86_64 ./configure                   │
│                       --enable-win64                            │
│                       --disable-tests                           │
│                       --without-x (minimal)                     │
│                                                                 │
│  4. Build  ──→  make -j$(sysctl -n hw.ncpu)                   │
│                                                                 │
│  5. Output  ──→  build/wine-build64/dlls/                     │
│                   ├── ntdll/ntdll.so        (patched)          │
│                   ├── kernel32/kernel32.dll  (patched)         │
│                   └── ntoskrnl.exe/ntoskrnl.exe (patched)      │
│                                                                 │
│  6. Deploy  ──→  swap-into-crossover.sh                       │
│                   Copies 3 modules into CrossOver bundle        │
│                   Re-seals ad-hoc, verifies signature          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```python

---

## Key Technical Details

### Why x86_64 Under Rosetta 2?

The dw-proton int3 dispatcher spoof is guarded by `#ifdef __x86_64__`. It only compiles into an x86_64 Wine build. The build script uses `arch -x86_64` to force x86_64 compilation, which then runs under Rosetta 2 on Apple Silicon. This is the only configuration where the load-bearing ACE fix exists.

### Why 64-Bit-Only?

Arknights: Endfield is 64-bit only. The `win32on64` scheme (which requires CodeWeavers' patched clang/LLVM) exists only to run 32-bit guest code. By building a 64-bit-only Wine with the standard toolchain, we sidestep the unavailable `cx-llvm` bottleneck entirely.

### Why Minimal Build?

The build is intentionally minimal (no bundled fonts/TLS/graphics libraries). This is fine because we swap only 3 core modules into CrossOver, which already provides everything else. A minimal build also reduces compile time and avoids conflicts with CrossOver's proprietary components.

---

## Troubleshooting

### Build Failures

| Error | Cause | Fix |
|---|---|---|
| `Your bison version is too old` | System bison (2.3) on PATH | `brew install bison` and ensure it's first on PATH |
| `x86_64-w64-mingw32-pkg-config: command not found` | mingw-w64 not installed | `brew install mingw-w64` |
| `configure: error: ...` | Missing dependency | Check the specific error and `brew install` the missing library |
| Build fails with clang errors | Wrong compiler | Ensure `CC=clang` and `CXX=clang++` are set |

### Patch Application Failures

|
