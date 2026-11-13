# Endfield_FineWine — Requirements

## Overview

This document outlines the complete requirements needed to set up and run **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine compatibility layer. These requirements cover hardware, software, dependencies, and prerequisites for both the automated patcher and manual build approaches.

---

## System Requirements

### Minimum Hardware Specifications

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **CPU** | Apple Silicon (M-series) | M1/M2/M3/M4; Intel not supported |
| **RAM** | 16 GB minimum | 24 GB+ recommended for optimal performance |
| **Storage** | 5 GB free space | For build tree and temporary files |
| **Graphics** | Apple Silicon GPU with Metal support | Integrated unified memory |

> **⚠️ Important:** MacBook Air models are **OFF-LIMITS** due to thermal constraints. Use actively cooled MacBook Pro, Mac Studio, or Mac mini.

### Thermal Considerations

- **Expected temperatures:** ~90°C under sustained load (normal for Apple Silicon)
- **Cooling requirement:** Actively cooled machines only
- **Performance impact:** CPU and RAM bound, not GPU-limited

---

## Operating System Requirements

### macOS Version

- **Minimum:** macOS 15 (Sequoia) or newer
- **Tested versions:** macOS 26.5, macOS 27.0
- **Rosetta 2:** Required and must be installed and active

### Rosetta 2 Installation

```bash

# Install Rosetta 2 if not already present

softwareupdate --install-rosetta --agree-to-license
```bash

---

## Software Requirements

### CrossOver

| Version | Source | Notes |
|---------|--------|-------|
| **26.3** | Licensed from [codeweavers.com](https://www.codeweavers.com/crossover) | Specific version required for module compatibility |
| **26.2** | Also tested | Alternative version |

> **⚠️ Critical:** CrossOver 26.3 is required. Earlier/later versions may have incompatible Wine ABIs.

### Development Tools

#### Xcode Command Line Tools

```bash

# Install Xcode command line tools

xcode-select --install
```bash

#### Homebrew (Recommended)

```bash

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

#### Required Homebrew Packages

```bash

# Core build dependencies

brew install bison git make pkg-config flex

# Cross-compilation and Wine dependencies

brew install mingw-w64 meson

# Optional: For specific builds

brew install llvm@15  # Alternative to bundled clang
```python

> **⚠️ Note:** System `bison` (version 2.3) is too old. Ensure Homebrew's `bison` appears first in PATH.

### Python (for Patcher)

```bash

# Python 3.8+ (usually pre-installed on macOS)

python3 --version
```python

---

## Project Dependencies

### Git and Repository Setup

```bash

# Clone the Endfield_FineWine repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Build Scripts Dependencies

The project includes comprehensive build scripts that handle dependency management automatically. Ensure you have:

- **Bash 4+** (for script execution)
- **Internet connectivity** (for downloading dependencies)
- **Sufficient disk space** (~5 GB for build tree)

---

## Detailed Build Requirements

### For Automated Patcher Approach

#### Prerequisites

```bash

# All requirements from above sections

# Plus: Latest release patcher from GitHub

```html

#### Quick Start Order (Critical)

> **🔥 ORDER MATTERS:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**.

1. **Patch CrossOver** using the latest release patcher
2. **Create bottle** using the patched CrossOver
3. **Install game** from the patched app's bottle

### For Manual Build Approach

#### Build Environment Setup

```bash

# Navigate to project root

cd Endfield_FineWine

# Build dependencies (one-shot)

./scripts/build-wine.sh all

# Or step-by-step

./scripts/build-wine.sh deps     # Install Homebrew packages
./scripts/build-wine.sh fetch    # Download CrossOver Wine source
./scripts/build-wine.sh apply    # Apply patches
./scripts/build-wine.sh configure # Configure Wine
./scripts/build-wine.sh build    # Build Wine
```bash

#### Deployment Requirements

```bash

# Deploy into CrossOver copy

./scripts/swap-into-crossover.sh

# Create the bottle

./scripts/create-bottle.sh

# Install the game (requires manual download of Gryphline launcher)

```text

---

## Game Requirements

### Licensed Game

- **Arknights: Endfield** (Windows version)
- Must be installed via the Gryphline launcher into a CrossOver bottle
- The project does **not** include or redistribute the game

### Additional Game Files

- **Gryphline launcher** (`GRYPHLINK_<version>.exe`)
- **Game installation** from launcher
- **Login credentials** for online features

---

## Optional Components

### GPTK4 (Highly Recommended)

Apple's Game Porting Toolkit 4 for enhanced performance:
```bash

# Download GPTK4 DMG from Apple Developer

# Mount DMG and run patcher with GPTK4 option

```text

### DXMT NGX Fix

For DLSS support with CrossOver 26.3's bundled DXMT 0.80:
- Use **TAAU** or **AMD FSR3** with stock DXMT
- Install the NGX resource-parameter fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) for DLSS support

### MoltenVK Patched Build

```bash

# Build patched MoltenVK for Vulkan renderer

./scripts/build-moltenvk.sh
```bash

---

## Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you have CrossOver 26.3 installed. Earlier/later versions will cause ABI mismatches.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle with proper code signing.

### "ACE 'driver error 13' comes back"

**Solution:** Verify you're launching the **patched** CrossOver app (`CrossOver_Endfield_Patch.app`), not the stock one.

### "Launcher crashes immediately"

**Solution:** Use the direct `wine --cx-app` path instead of the GUI launcher. See [installation.md](installation.md#5-run-the-game) for details.

### "Black window on startup"

**Solution:** Ensure you're using DirectX 11 (`-force-d3d11`) or Vulkan renderer. Check graphics backend settings in the bottle.

---

## Performance Recommendations

### For 16 GB Macs

- **Close background applications** before launching
- **Use DXMT backend** for ~50% less RAM usage
- **Set in-game resolution** to 1080p or use 70-80% render scale
- **Disable heavy graphics effects** (volumetric fog, high texture quality)

### For Optimal Performance

```bash

# Recommended bottle configuration

MSYNC=1          # Enable MSync
BACKEND=dxmt     # Use DXMT backend
UPDATE=1         # Update bottle settings
```yaml

---

## Related Documentation

### Core Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Backend selection and optimization
- [Technical Architecture](technical.md) - Deep dive into the compatibility layer
- [Troubleshooting](troubleshooting.md) - Common issues and solutions

### Build and Deployment

- [Building CrossOver Wine](04-building-crossover-wine.md) - Detailed build instructions
- [Swapping Modules into CrossOver](05-swapping-into-crossover.md) - Module deployment guide
- [Graphics and GPTK Overview](06-graphics-and-gptk.md) - Graphics backend details

### Performance and Optimization

- [Hardware Specs & Real-World Performance](performance.md) - Performance benchmarks
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained optimization

---

## Quick Reference Commands

### Essential Commands

```bash

# Clone and build

git clone <repo> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# Deploy and create bottle

./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Run the game

./scripts/launch-endfield.sh
```bash

### Debug Commands

```bash

# Capture debug logs

CX_LOG=1 ./scripts/launch-endfield.sh

# Check system compatibility

softwareupdate --install-rosetta --agree-to-license
```html

---

## Support and Community

### Community Resources

- **GitHub Issues:** [Endfield_FineWine Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **YouTube Channel:** [Endfield FineWine](https://www.youtube.com/watch?v=baokvOArBKc)

### Getting Help

1. **Check the documentation** first - most issues have solutions in the troubleshooting guide
2. **Reproduce with debug logging** - use `CX_LOG=1` and `--debugmsg err+all` for detailed logs
3. **Search existing issues** - your problem may already have been solved
4. **Open a new issue** with:
  - macOS version and CrossOver version
  - Complete debug logs
  - Steps to reproduce

---

## License and Legal Notes

- **Original project tooling, scripts, documentation:** GNU GPL-3.0-or-later
- **Patches (`patches/`):** LGPL-2.1-or-later (modifications to Wine)
- **This repo's source:** Does not include Wine, CrossOver, Apple's GPTK, or the game
- **Risk:** Running the game in an unsupported configuration may violate its Terms of Service

---

## Summary

This requirements document provides comprehensive coverage for setting up Endfield_FineWine on Apple Silicon macOS. The key takeaways are:

1. **Order matters:** Patch CrossOver first, then create bottle from patched app
2. **Version specificity:** CrossOver 26.3 is required for module compatibility
3. **Hardware constraints:** Actively cooled Apple Silicon required, MacBook Air not recommended
4. **Performance considerations:** DXMT offers best memory efficiency, GPTK4 recommended for performance
5. **Troubleshooting focus:** Most issues have clear solutions documented

Follow the quick start guide for the easiest path, or use the manual build approach for maximum control and auditing.
