# Building CrossOver Wine from Source

> **Engineering Reference** — Build a custom patched Wine from source for CrossOver 26.2 on Apple Silicon.
> This is the foundation for the Endfield FineWine patches.

## Overview

This guide covers building CrossOver's Wine from source on Apple Silicon. The resulting x86_64 Wine binaries run under Rosetta 2 and serve as the base for the Endfield-specific patches.

**Key facts:**
- Target: CrossOver 26.2 (Wine 11.0)
- Architecture: x86_64 under Rosetta 2 (not native arm64)
- Endfield is 64-bit only — no 32-bit support needed
- Build time: ~20–60 minutes
- Disk space: ~5 GB

## Prerequisites

| Requirement | Detail |
|-------------|--------|
| Mac | Apple Silicon (M-series) |
| macOS | 15 (Sequoia) or newer |
| Rosetta 2 | `softwareupdate --install-rosetta --agree-to-license` |
| CrossOver | 26.2 (licensed) |
| Xcode CLT | `xcode-select --install` |
| Homebrew | `/opt/homebrew` |

## Build Options

### Scripted (recommended)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps → fetch → patch → configure → build
```bash

### Manual (auditable)

Use this if you need to inspect or debug individual steps:

```bash
./scripts/build-wine.sh deps        # Homebrew dependencies
./scripts/build-wine.sh fetch       # download CrossOver 26.2 Wine source (~142 MB)
./scripts/build-wine.sh apply       # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure   # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build       # make -j
```bash

## Dependencies

```bash

# Toolchain

brew install bison flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2
```bash

### Critical: bison version

Homebrew's `bison` must be ≥ 3.0 and **ahead** of macOS's system bison (2.3) on PATH:

```bash
which bison

# Must NOT be /usr/bin/bison

# Should be /opt/homebrew/bin/bison

```yaml

If configure dies with "Your bison version is too old" after a multi-hour build, this is the cause.

## Source & Patches

The build fetches CrossOver 26.2's Wine source and applies the Endfield FineWine patches:

- **Source:** CrossOver 26.2.0 tarball (~142 MB) from CodeWeavers
- **Patches:** 24 patches in `patches/` — see [patches/README.md](../patches/README.md) for inventory

> ⚠️ The source tarball does not include clang/llvm — you do not need it for a 64-bit-only build.

## Build Process

### Environment setup

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Why no win32on64?

Arknights: Endfield is 64-bit only (`Endfield.exe` loads at `0x140000000`). A 64-bit-only Wine builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the unavailable patched CrossOver clang.

### Configure (64-bit only)

```bash
mkdir -p build/wine64 && cd build/wine64
CC=clang CXX=clang++ \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno
