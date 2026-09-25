# Building CrossOver Wine from Source

## Overview

This document provides comprehensive instructions for building CrossOver's Wine from source on Apple Silicon. This custom build is essential for applying the patches that enable **Arknights: Endfield** to run on macOS, including:

- **Rosetta 2 signal handling fixes** (stage 1 patches)
- **dw-proton anti-cheat ports** (stage 2 patches)
- **Dynamic linker corrections** for D3DMetal integration

The build process produces a minimal 64-bit-only Wine that will be swapped into a copy of CrossOver.

---

## Prerequisites

### Hardware & Software Requirements

| Requirement | Version/Details |
|-------------|----------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

### Required Tools

```bash

# Toolchain

brew install bison flex mingw-w64 pkg-config meson

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# For MoltenVK building (optional)

brew install cmake
```text

⚠️ **Critical:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` (must NOT be `/usr/bin/bison`).

---

## Environment Setup

### 1. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2. Set Up Build Environment

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 3. Verify Toolchain

```bash

# Check compiler

which clang
which clang++

# Check bison version

$bison --version | head -1

# Verify we're building under Rosetta (x86_64)

arch

# Should show: i386 (when run under arch -x86_64)

```bash

---

## The Build Process

The project provides a unified build script that handles the entire process:

```bash
./scripts/build-wine.sh all
```bash

This single command executes: **deps → fetch → apply → configure → build**

### Step-by-Step Build

For debugging or customizing the process, run each stage separately:

#### 1. Install Dependencies

```bash
./scripts/build-wine.sh deps
```bash

This installs all required Homebrew packages and verifies the toolchain.

#### 2. Fetch Wine Source

```bash
./scripts/build-wine.sh fetch
```bash

Downloads CrossOver 26.3 Wine source (~142 MB) and initializes it as a git repository in `build/wine-src`.

#### 3. Apply Patches

```bash
./scripts/build-wine.sh apply
```bash

Applies all 24 patches from the `patches/` directory:
- **Stage 1 (macOS Rosetta fixes):** `stage1-macos/` — 2 novel signal handling fixes
- **Stage 2 (dw-proton ACE patches):** `stage2-dwproton/` — 22 patches including ntoskrnl backports

#### 4. Configure the Build

```bash
./scripts/build-wine.sh configure
```bash

Configures a 64-bit-only build under `arch -x86_64` (Rosetta host). Key configuration:
- `--enable-win64` — 64-bit only (no win32on64 needed for Endfield)
- Standard toolchain (Apple/Homebrew clang + mingw-w64)
- No bundled fonts/TLS/graphics libs (minimal build)

#### 5. Build Wine

```bash
./scripts/build-wine.sh build
```bash

Compiles the patched Wine using `make -j$(sysctl -n hw.ncpu)`.

---

## Build Configuration Details

### Why 64-bit-Only?

Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, and all game DLLs at 64-bit addresses. A 64-bit-only Wine build:

- Sidesteps the now-unavailable `cx-llvm`/`win32on64` compiler requirement
- Uses the standard toolchain (Apple/Homebrew clang + `mingw-w64`)
- Builds faster and with fewer dependencies
- The dw-proton int3 hack (`#ifdef __x86_64__`) compiles in successfully

### Key Configure Flags

The build uses these essential flags:

```javascript
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
--enable-win64 --with-vulkan --disable-tests \
--without-alsa --without-capi --without-dbus --without-inotify \
--without-oss --without-pulse --without-udev --without-usb \
--without-v4l2 --without-gsm --without-quicktime --without-x
```json

---

## The Patch Set

### Stage 1: macOS Rosetta Fixes

**Location:** `patches/stage1-macos/`

**File:** `dlls/ntdll/unix/signal_x86_64.c`

Two novel fixes for Rosetta 2 translation bugs:

#### Fix 1: Multi-byte NOP Handling (`0F 1F`)

VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch). Rosetta 2 raises an illegal-instruction fault on them. The fix decodes the NOP length and advances RIP past it:

```c
// In handle_cet_nop(), add case for 0x1F:
case 0x1F:
{
    // Decode multi-byte NOP length (modrm + optional SIB + displacement)
    // Advance RIP past the instruction
    // NOP has zero side effects, so skipping is semantically exact
}
```text

#### Fix 2: Privileged Instruction Classification

ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it arrives as an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. The fix:

```c
// In segv_handler(), before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION:
if (is_privileged_instr()) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION (matching Linux behavior)
}
```text

### Stage 2: dw-proton ACE Patches

**Location:** `patches/stage2-dwproton/`

22 patches ported from the dw-proton project:

| Patch | File | Purpose |
|-------|------|---------|
| int3 spoof | `dlls/kernel32/module.c` | Returns `int3` stub for `KiUser*Dispatcher` |
| QPC timing | `dlls/ntdll/unix/sync.c` | `NtDelayExecution` via high-resolution QPC |
| 17 ntoskrnl backports | `dlls/ntoskrnl.exe/` | Implement/stub kernel functions ACE calls |
| Vulkan build fix | `dlls/win32u/vulkan.c` | `SONAME_LIBVULKAN` fallback for minimal build |

---

## Output & Verification

### Build Output

The patched Wine binaries land in `build/wine-build64/`:

```text
build/wine-build64/
├── dlls/
│   ├── ntdll/ntdll.so           # Rosetta fixes + QPC timing
│   ├── kernel32/kernel32.dll    # int3 dispatcher spoof
│   └── ntoskrnl.exe/ntoskrnl.exe # 17 ntoskrnl backports
```bash

### Verify the Build

```bash

# Check that the build produced expected files

ls -la build/wine-build64/dlls/ntdll/ntdll.so
ls -la build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe

# Verify architecture (should be x86_64)

file build/wine-build64/dlls/ntdll/ntdll.so
```text

---

## Deploying into CrossOver

After building, deploy the patched modules into a copy of CrossOver:

### Scripted Deployment (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` to a staging folder
2. Swaps in the 3 patched modules
3. Optionally integrates GPTK4's D3DMetal if `GPTK_DIR` is set
4. Re-seals the bundle with an ad-hoc signature
5. Verifies the signature
6. Moves it to `/Applications/CrossOver_Endfield_Patch.app`

### Manual Deployment

```bash

# Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add CrossOver's lib64 rpath to ntdll.so (critical for D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

---

## Troubleshooting

### Build Failures

| Error | Solution |
|-------|----------|
| **"Your bison version is too old"** | Ensure Homebrew's bison (≥3.0) is first on PATH: `which bison` must NOT show `/usr/bin/bison` |
| **Missing `mingw-w64`** | `brew install mingw-w64` |
| **Missing `meson`** | `brew install meson` |
| **`distversion.h` missing** | Create `wine/include/distversion.h` by hand (see [build-local.sh](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) for exact macro body) |
| **Configure fails on macOS 27** | Verify `MACOSX_DEPLOYMENT_TARGET=10.14` is set; newer macOS may require additional flags |

### Swap Failures

| Error | Solution |
|-------|----------|
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle |
| **"Library not loaded: @rpath/libgnutls.30.dylib"** | The `install_name_tool -add_rpath` step was missed; re-swap with the script |
| **ACE "driver error 13"** | Verify you launched the *patched* app, not stock CrossOver; verify swap paths |

### Post-Build Issues

| Error | Solution |
|-------|----------|
| **White/blank screen** | Game updated its renderer to Vulkan/DX12; use "Launch with DirectX 11" in the Gryphline launcher |
| **Error 1114 (`unityplayer.dll`)** | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`; don't overwrite with GPTK copies |
| **High CPU / thermals** | Expected on MacBook Air (no active cooling); use MacBook Pro or Mac Studio |

---

## Build Automation (CI)

The project includes GitHub Actions workflows for automated builds:

- **`build.yml`** — Main build workflow
- **`nightly.yml`** — Nightly builds with latest patches
- **`update-wiki.yml`** — Auto-generates wiki documentation

See [`.github/workflows/`](../.github/workflows) for configuration details.

---

## Next Steps

After building and deploying:

1. **Create the bottle:** `./scripts/create-bottle.sh`
2. **Install the game:** Use CrossOver's GUI to install the Gryphline launcher
3. **Launch:** `open /Applications/CrossOver_Endfield_Patch.app`
4. **Set renderer:** Use "Launch with DirectX 11" in the launcher

### Related Documentation

- [Installation Guide](installation.md) — Full setup including bottle creation and game installation
- [Technical Architecture](technical.md) — Deep dive into the Rosetta fixes and anti-cheat patches
- [Graphics & Performance](graphics-performance.md) — Backend selection and GPTK4 integration
- [Troubleshooting](troubleshooting.md) — Common failures and fixes
- [Patches Reference](patches/README.md) — Complete patch inventory and licensing

---

> **Note:** The build process requires a licensed copy of CrossOver 26.3 and Apple's Game Porting Toolkit (optional). This project does not redistribute these components.
