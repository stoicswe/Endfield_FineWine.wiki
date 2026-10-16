# Requirements — Getting Started

## Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, based on patches from the `dw-proton` project.

> **⚠️ Important**: These patches are provided as-is. While they allow Endfield's anti-cheat to operate on macOS like it does on Windows, you take on the risks associated with using this tool.

## System Requirements

### Hardware

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series) - **Intel not supported** |
| **Memory** | 16 GB+ recommended (24 GB tested optimal) |
| **Storage** | ~5 GB for build tree + game installation |
| **Cooling** | Actively cooled Mac required (MacBook Air OFF-LIMITS) |

### Software

| Component | Version | Notes |
|-----------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | Installed | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |

## Prerequisites

### Before You Begin

1. **Licensed Game**: A licensed copy of Arknights: Endfield
2. **CrossOver License**: Valid CrossOver 26.3 license
3. **Apple Silicon Mac**: With Rosetta 2 installed and working
4. **Development Tools**: Xcode command line tools and Homebrew

### Quick Checklist

```bash

# Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Xcode command line tools

xcode-select --install
```bash

## Installation Requirements

### Required Components

| Component | Purpose | Where to Get |
|-----------|---------|-------------|
| **Endfield_FineWine Repository** | Source code and build scripts | GitHub clone |
| **CrossOver 26.3** | Wine-based compatibility layer | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Game Installation** | Arknights: Endfield files | Gryphline launcher within CrossOver bottle |
| **GPTK4 (Optional)** | Performance upgrade | Apple's Game Porting Toolkit 4 |

### Optional Components

- **GPTK4**: Apple's Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM)
- **Apple Silicon**: M4 Pro/Max/M3 Pro/Max recommended for optimal performance

## Build Requirements

### Build Environment

| Requirement | Details |
|-------------|---------|
| **Build Time** | ~10 minutes on 10-core M4, 1.5–2.5 hours cold on 3-vCPU CI runner |
| **Disk Space** | ~5 GB for build tree |
| **Architecture** | x86_64 (runs under Rosetta 2) |
| **Compiler** | Homebrew clang + mingw-w64 |

### Build Commands

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (one-shot: deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

## Dependencies

### Required Homebrew Packages

```bash
brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2
```bash

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Environment Variables

```bash

# Set PATH to prioritize Homebrew

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"

# Set deployment target

export MACOSX_DEPLOYMENT_TARGET=10.14

# Build directories

export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

## System Specifications

### Recommended Configuration

| Spec | Recommended | Notes |
|------|-------------|-------|
| **CPU** | M4 Pro / M4 Max / M3 Pro / M3 Max | 12-core CPU with P/E cores |
| **Memory** | 24 GB+ | 16 GB works but memory pressure increases |
| **macOS** | 27.0 / 26.5 | Latest stable releases |
| **CrossOver** | 26.3 | Must match build Wine ABI |

### Performance Expectations

- **120 FPS** on Max settings with DXMT + `-force-d3d11`
- **~8–12 GB RAM** usage with GPTK4
- **~90 °C thermals** under sustained play
- **CPU + RAM bound**, not GPU limited

## Additional Notes

### Graphics Backend Selection

- **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) with `-force-d3d11` recommended
- **D3DMetal** works but slower than DXMT
- **Vulkan** experimental, requires newer MoltenVK

### Anti-Cheat Compatibility

- This project **does NOT** bypass anti-cheat
- Adjusts CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted
- Compatible with dw-proton's ACE patches

### Legal and Licensing

- **Scripts & Documentation**: MIT License
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **CrossOver**: Proprietary, licensed from CodeWeavers
- **GPTK4**: Evaluation-only software from Apple (download separately)

## Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

- Ensure you're using CrossOver 26.3 specifically
- The swapped modules must match the build's Wine 11.0 ABI

### "CrossOver_Endfield_Patch is damaged and can't be opened"

- The patched bundle's signature seal is missing or broken
- Re-run `./scripts/swap-into-crossover.sh` to re-seal it
- If editing files manually: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### "ACE 'driver error 13' comes back"

- The patched `ntdll.so`/`ntoskrnl.exe` aren't loading
- Verify swap paths and that you launched the *patched* app

## Quick Start Summary

```bash

# 1. Clone and build

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app
```sql

## Further Reading

- [Installation Guide](docs/installation.md) - Detailed step-by-step setup
- [Technical Architecture](docs/technical.md) - Deep dive into how it works
- [Graphics Performance](docs/graphics-performance.md) - Backend selection and optimization
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions
- [Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md) - Memory-constrained system guidance

---

**Note**: This project requires a licensed copy of Arknights: Endfield and a licensed CrossOver installation. All compatibility work is for personal use with legally obtained software.
