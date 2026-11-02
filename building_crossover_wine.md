# Building CrossOver Wine from Source

> **Engineering Reference** — This document details the complete process for building a custom-patched CrossOver Wine from source, tailored for running Arknights: Endfield on Apple Silicon. This is the foundation that enables the anti-cheat compatibility patches to function.

---

## Overview

The Endfield_FineWine project builds a **minimal 64-bit-only Wine** from CrossOver's Wine 11.0 source tree, applies compatibility patches, and surgically swaps only three core modules into a licensed CrossOver 26.3 installation. This approach avoids the complexity of building the full CrossOver bundle (which requires proprietary components and a patched Clang/LLVM for `win32on64` 32-bit support) while delivering the exact runtime fixes Endfield needs.

### Why Build from Source?

| Reason | Explanation |
|--------|-------------|
| **Anti-cheat patches require Wine source modifications** | The Rosetta 2 signal fixes (`signal_x86_64.c`), `ntoskrnl.exe` backports, and `KiUser*Dispatcher` spoof must be compiled into Wine's core modules |
| **CrossOver 26.3 bundles Wine 11.0** | Our patches target this specific ABI; binary compatibility requires matching the source |
| **64-bit-only build avoids `win32on64` complexity** | Endfield is a pure 64-bit application — no 32-bit thunks, no custom Clang needed |
| **Surgical module swap** | Only `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` are replaced; CrossOver provides all graphics, audio, and system libraries |

---

## Prerequisites

### Hardware & OS Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~10 min on 10-core M4; 1.5–2.5 h cold on 3-vCPU CI runner |

### Homebrew Dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but build needs headers)

brew install freetype gnutls molten-vk sdl2

# Optional but recommended for full feature parity

brew install gphoto2 gst-plugins-base krb5 sane-backends
```yaml

> **Critical:** Homebrew's `bison` (≥3.0) **must** be first on `PATH` — macOS ships 2.3 at `/usr/bin/bison` which will cause configure to fail *after* a long build. Verify with `which bison` → must show `/opt/homebrew/bin/bison`.

---

## Build Process

### 1. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```python

### 2. One-Command Build (Recommended)

```bash
./scripts/build-wine.sh all
```python

This runs the complete pipeline:
1. **deps** — Installs/verifies Homebrew dependencies
2. **fetch** — Downloads CrossOver 26.3 Wine source (~142 MB), initializes git repo
3. **apply** — Applies all 24 patches (verified clean apply)
4. **configure** — Configures 64-bit-only build under `arch -x86_64` (Rosetta host)
5. **build** — Compiles with `make -j$(sysctl -n hw.ncpu)`

### 3. Step-by-Step Build (For Debugging)

```bash

# 1. Install/verify dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# 3. Apply all patches

./scripts/build-wine.sh apply

# 4. Configure (runs under arch -x86_64 for Rosetta x86_64 target)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```javascript

### 4. Build Output

| Artifact | Location | Purpose |
|----------|----------|---------|
| `ntdll.so` | `build/wine-build64/dlls/ntdll/ntdll.so` | Rosetta signal fixes + QPC timing |
| `kernel32.dll` | `build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | 17 kernel function backports |
| Build logs | `build/*.log` | Full output per step (always written) |

---

## Build Architecture Details

### 64-bit-Only Configuration

The build explicitly targets **x86_64 only** — no `win32on64`, no 32-bit support:

```bash

# Configure flags (from scripts/build-wine.sh)

CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../wine-src/configure \
  --enable-win64 \
  --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --without-quicktime --without-x \
  --with-vulkan
```json

**Why this works for Endfield:**
- `Endfield.exe` loads at `0x140000000` (64-bit)
- `EndfieldBase.dll` and all game DLLs are 64-bit
- No 32-bit components = no `win32on64` = no patched Clang needed

### Rosetta 2 Host Build

The entire build runs under `arch -x86_64` because:
- CrossOver's Wine on Apple Silicon is **x86_64 translated by Rosetta 2**
- The `#ifdef __x86_64__` guards in dw-proton patches (int3 spoof) **only compile in x86_64 builds**
- Native arm64 Wine would exclude the critical int3 dispatcher spoof

```bash

# The build script wraps configure/make with:

arch -x86_64 ./configure ...
arch -x86_64 make -j$(sysctl -n hw.ncpu)
```bash

### Minimal Build Philosophy

| Included | Excluded (provided by CrossOver at runtime) |
|----------|---------------------------------------------|
| Core ntdll/kernel32/ntoskrnl | All graphics backends (D3DMetal, DXMT, DXVK, MoltenVK) |
| Essential Unix libraries | Fonts, TLS, GStreamer, CUPS, SANE |
| Patched modules only | `wineboot`, `winecfg`, `wineserver` (but we do build wineserver for ACE-CORE fixes) |

---

## Patch Application

The `apply` step applies patches in this order (from `patches/README.md`):

### Stage 1: macOS-Specific Rosetta Fixes (`patches/x64/stage1-macos/`)

| Patch | File | Purpose |
|-------|------|---------|
| `0001` | `dlls/ntdll/unix/signal_x86_64.c` | Skip `0F 1F` multi-byte NOP faults (VMProtect) |
| `0002` | `dlls/ntdll/unix/signal_x86_64.c` | Fix `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` (ACE anti-VM) |
| `0003` | `dlls/ntdll/unix/sync.c` | `NtDelayExecution` via QPC busy-wait (timing) |

### Stage 2: dw-proton Anti-Cheat Port (`patches/x64/stage2-dwproton/`)

| Category | Patches | Purpose |
|----------|---------|---------|
| `em-backports/` (18) | `ntoskrnl.exe` | 17 kernel functions + `create_process_object` fix |
| `misc/` (12) | `kernel32.dll`, `ntdll`, `wintrust` | int3 spoof, gate, QPC, WDF stubs, timing hacks |
| `ace-core/` (14) | `ntoskrnl.exe`, `lsass.exe`, `wineboot` | ACE-CORE driver entry fixes, `lsass.exe` stub, MDL fixes |

### Build Fixes

| Patch | File | Purpose |
|-------|------|---------|
| `0001` | `dlls/win32u/vulkan.c` | `SONAME_LIBVULKAN` fallback for minimal build |

---

## Build Script Internals

### `scripts/build-wine.sh` — Main Orchestrator

```bash

# !/usr/bin/env bash

# Usage: ./scripts/build-wine.sh [deps|fetch|apply|configure|build|all]

set -euo pipefail

STEP="${1:-all}"
SRC_DIR="build/wine-src"
BUILD_DIR="build/wine-build64"
PATCH_DIR="patches"

# UI: Live dashboard with progress bars, step checklist, scrolling log tail

# CI/NO_UI=1: Plain log output

# Full logs always written to build/<step>.log

```yaml

**Key behaviors:**
- **Live terminal dashboard** — step checklist, progress bars, scrolling tail of current step's log
- **CI-friendly** — set `NO_UI=1` for plain log output
- **Always logs** — full output to `build/deps.log`, `build/fetch.log`, `build/apply.log`, `build/configure.log`, `build/build.log`
- **Git-managed source** — `fetch` initializes a git repo in `build/wine-src` so `apply` uses `git apply` (clean, reversible)

### `scripts/build-moltenvk.sh` — Optional MoltenVK Build

```bash

# Requires full Xcode (not just CLT)

./scripts/build-moltenvk.sh

# Then package and apply:

./scripts/package.sh
./scripts/apply-modules.sh
```python

Builds the patched MoltenVK from `patches/x64/moltenvk/` (ported from mary-ext's fork) fixing:
- GPU hang on swapchain recreation (Snowy Forest logout)
- TAAU/FSR3 artifacts near Recycling Stations
- Stutter until pipeline cache warms

---

## Common Build Issues & Fixes

### 1. `bison` Version Too Old

**Symptom:** `configure: error: Your bison version is too old` (after long wait)

**Fix:**
```bash
brew install bison
export PATH="$(brew --prefix bison)/bin:$PATH"

# Verify:

which bison  # Must be /opt/homebrew/bin/bison
bison --version  # Must be ≥3.0
```bash

### 2. Missing `mingw-w64` or `meson`

**Symptom:** `configure: error: mingw-w64 not found` or `meson: command not found`

**Fix:**
```bash
brew install mingw-w64 meson
```bash

### 3. `distversion.h` Missing

**Symptom:** Build fails with missing `wine/include/distversion.h`

**Fix:** Create manually (exact content varies by Wine version):
```bash
mkdir -p build/wine-build64/include
cat > build/wine-build64/include/distversion.h <<'EOF'

# define WINE_VERSION "11.0"

# define WINE_VERSION_STRING "wine-11.0 (Endfield_FineWine)"

EOF
```bash

### 4. Rosetta/Architecture Errors

**Symptom:** `arch: posix_spawnp: /usr/bin/clang: Bad CPU type in executable`

**Fix:** Ensure Xcode CLT installed and Rosetta 2 active:
```bash
xcode-select --install
softwareupdate --install-rosetta --agree-to-license
```bash

### 5. Patch Apply Failures

**Symptom:** `git apply` fails with conflicts

**Fix:** Check patch order and source version match:
```bash
cd build/wine-src
git status  # Should be clean
git log --oneline -1  # Verify commit matches CrossOver 26.3 Wine 11.0

# Patches are tested against this exact version

```bash

---

## Verification

After `build` completes, verify the patched modules exist and are x86_64:

```bash

# Check architecture

file build/wine-build64/dlls/ntdll/ntdll.so

# → Mach-O 64-bit dynamically linked shared library x86_64

file build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll

# → PE32+ executable (DLL) x86-64

file build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe

# → PE32+ executable (DLL) x86-64

# Quick symbol check for key patches

nm build/wine-build64/dlls/ntdll/ntdll.so | grep -E 'handle_cet_nop|is_privileged_instr'
nm build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll | grep int3_stub
nm build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe | grep -E 'KeAcquireGuardedMutex|PsGetProcessSessionId'
```text

---

## Next Steps

After successful build, proceed to **deployment**:

1. **[Deploy into CrossOver](deployment.md)** — Swap modules into a copy of CrossOver 26.3
2. **[Create the Bottle](installation.md#4-create-the-bottle-and-install-the-game)** — Windows 11 64-bit, D3DMetal + DLSS + MSync
3. **[Install the Game](installation.md#5-run-the-game)** — Via Gryphline launcher in the patched CrossOver

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Deployment Guide](deployment.md) | Swapping modules into CrossOver, code-signing, bundle sealing |
| [Installation Guide](installation.md) | Full end-to-end setup from build to gameplay |
| [Technical Architecture](technical.md) | Deep dive: Rosetta fixes, anti-cheat patches, graphics pipeline |
| [Patch Inventory](../patches/README.md) | Complete patch catalog with licensing |
| [Scripts Reference](../scripts/README.md) | All build/deploy/launch scripts documented |
| [Milestone 1 Results](../project-information/10-milestone-1-results.md) | The failure signature that drove this build |
| [Stage 1 Protector Fault](../project-information/12-stage1-protector-fault.md) | Root cause analysis of the VMProtect/Rosetta NOP fault |

---

## License Note

The **build scripts, tooling, and documentation** are **GPL-3.0-or-later**. The **patches** modify Wine and remain **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the
