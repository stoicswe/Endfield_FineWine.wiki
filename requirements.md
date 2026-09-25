# System Requirements

This document outlines the complete system requirements and prerequisites for running Arknights: Endfield on Apple Silicon Macs using the Endfield_FineWine solution. Before beginning the installation process, please verify that your system meets all requirements listed below.

## Overview

Endfield_FineWine requires a specific combination of hardware, operating system, and software components to function correctly. The solution builds a patched version of Wine that runs under Rosetta 2 on Apple Silicon, swaps it into a licensed copy of CrossOver, and configures it to run Arknights: Endfield with the necessary anti-cheat and graphics compatibility fixes.

> **Important**: This solution does **not** include or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself. You must provide your own licensed copies of each component.

## Hardware Requirements

| Requirement | Specification | Details |
|-------------|---------------|---------|
| **Mac Model** | Apple Silicon (M-series) | Only M1, M2, M3, M4 series chips are supported. Intel-based Macs are **not supported** due to the reliance on Rosetta 2 for x86_64 translation. |
| **Memory** | Minimum 8 GB RAM | 16 GB or more recommended for optimal performance. Systems with 8 GB may experience significant performance limitations. |
| **Storage** | Minimum 5 GB free space | Required for the build tree and temporary files during installation. Additional space needed for the game installation (typically 10-15 GB). |
| **Cooling** | Active cooling required | **MacBook Air models are NOT supported** due to lack of active cooling. Sustained workloads will cause thermal throttling and poor performance. Use MacBook Pro, Mac mini, Mac Studio, or iMac for best results. |

> ⚠️ **Performance Note**: The solution is CPU and RAM bound, not GPU bound. Expect high CPU utilization (~100% of at least one core) and significant memory pressure during gameplay.

## Software Requirements

| Requirement | Specification | Installation Instructions |
|-------------|---------------|---------------------------|
| **macOS** | Version 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0. Earlier versions may work but are not officially supported. <br> **To check**:  Menu → About This Mac |
| **Rosetta 2** | Required | Enables translation of x86_64 code to ARM64. <br> **To install**: <br> ```bash<br> softwareupdate --install-rosetta --agree-to-license<br> ```<br> **To verify**: `pgrep oahd` should return a process ID |
| **CrossOver** | Version 26.3 (licensed) | Must be version 26.3 specifically for ABI compatibility with the patched Wine modules. <br> **To obtain**: Purchase and download from [CodeWeavers CrossOver](https://www.codeweavers.com/crossover) <br> **To verify**: Open CrossOver →  Menu → About CrossOver |
| **Xcode Command Line Tools** | Required | Provides essential development tools including clang, make, and git. <br> **To install**: <br> ```bash<br> xcode-select --install<br> ```<br> **To verify**: `xcode-select -p` should return a valid path |
| **Homebrew** | Required | Package manager for installing dependencies. <br> **To install**: <br> ```bash<br> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"<br> ```<br> **To verify**: `brew --version` should return a version number |
| **Arknights: Endfield** | Licensed copy | The game itself must be obtained through official channels. <br> **To obtain**: Purchase/download from [endfield.gryphline.com](https://endfield.gryphline.com) or authorized distributors |

## Required Dependencies

The following packages must be installed via Homebrew to build the patched Wine:

| Package | Purpose | Installation Command |
|---------|---------|----------------------|
| **bison** | Parser generator (version ≥ 3.0 required) | `brew install bison` |
| **mingw-w64** | Minimalist GNU for Windows (cross-compiler) | `brew install mingw-w64` |
| **meson** | Build system | `brew install meson` |
| **pkg-config** | Helper tool for compiling applications | `brew install pkg-config` |
| **flex** | Lexical analyzer generator | `brew install flex` |
| **freetype** | Font rendering library | `brew install freetype` |
| **gnutls** | Secure communications library | `brew install gnutls` |
| **molten-vk** | Vulkan-to-Metal translation layer | `brew install molten-vk` |
| **sdl2** | Simple DirectMedia Layer | `brew install sdl2` |

> **Important**: The system-provided bison (version 2.3) is too old. You **must** install bison via Homebrew and ensure it appears before `/usr/bin/bison` in your PATH. Verify with `which bison` - it should return a path under `/opt/homebrew/bin/bison`.

## Optional Components

| Component | Purpose | Installation Notes |
|-----------|---------|-------------------|
| **Apple Game Porting Toolkit 4 (GPTK4)** | Enhanced graphics performance via D3DMetal 4.0 | Download from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/) (requires Apple Developer account). See [graphics-performance.md](graphics-performance.md) for installation instructions. |
| **Additional build tools** | May improve build experience | `brew install wget git` (though git is typically included with Xcode CLT) |

## Disk Space and Time Requirements

| Activity | Space Required | Time Required |
|----------|----------------|---------------|
| **Source code repository** | ~100 MB | 5-10 minutes (depending on internet speed) |
| **Build dependencies** | ~1-2 GB | 10-20 minutes |
| **Wine source code** | ~150 MB | Included in fetch step |
| **Build tree** | ~3-5 GB | 20-60 minutes on M1/M2, 10-20 minutes on M3/M4 |
| **Patched CrossOver bundle** | ~500 MB | Negligible (copy operation) |
| **CrossOver bottle** | ~1-2 GB | 5-10 minutes |
| **Game installation** | ~10-15 GB | Varies (depends on internet speed) |
| **Total** | **~20-25 GB** | **~45-120 minutes** (first-time setup) |

> **Note**: Build times vary significantly based on your Mac's specifications:
> - M1/M2 (8-core): 30-45 minutes
> - M3/M4 (10-core): 20-30 minutes
> - M1/M2 Pro/Max (10-12 core): 15-25 minutes
> - M3/M4 Pro/Max (12-16 core): 10-20 minutes

## Verification Steps

Before proceeding with installation, verify that your system meets all requirements:

1. **Check Apple Silicon**:
   ```bash
   uname -m

# Should return: arm64

```bash

2. **Check macOS version**:
   ```bash
   sw_vers -productVersion

# Should return: 15.0 or higher

```bash

3. **Verify Rosetta 2 is installed**:
   ```bash
   pgrep oahd

# Should return a process ID (not empty)

```bash

4. **Check CrossOver version**:
   ```bash
   /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should return: wine-11.0 (or similar indicating Wine 11.0 base)

```bash

5. **Verify Homebrew and dependencies**:
   ```bash
   brew list bison mingw-w64 meson pkg-config flex freetype gnutls molten-vk sdl2

# All packages should be listed as installed

```bash

6. **Check bison version and path**:
   ```bash
   bison --version

# Should return: bison (GNU Bison) 3.x or higher
   
   which bison

# Should return: /opt/homebrew/bin/bison (not /usr/bin/bison)

```bash

## Troubleshooting Common Prerequisite Issues

| Issue | Solution |
|-------|----------|
| **"Your bison version is too old" error during build** | Ensure Homebrew's bison is installed and prioritized in PATH: <br> `echo 'export PATH="/opt/homebrew/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc` |
| **Rosetta 2 not installing** | Verify you have administrator privileges and try: <br> `softwareupdate --install-rosetta --agree-to-license --verbose` |
| **CrossOver version mismatch** | Download the exact version 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover/download) - do not use trial or beta versions |
| **"command not found: brew"** | Reinstall Homebrew or fix your PATH: <br> `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Insufficient disk space** | Clean up temporary files: <br> `brew cleanup` and remove large unused applications/files |

## Next Steps

Once you have verified that your system meets all requirements, proceed to the [Installation Guide](installation.md) for step-by-step instructions on building and deploying the patched Wine solution.

For additional information about performance expectations and optimization tips, refer to:
- [Performance Benchmarks](performance.md)
- [Graphics Performance Guide](graphics-performance.md)
- [16GB Mac Performance Tips](14-performance-on-16gb-macs.md)

> **Reminder**: This solution requires a legally obtained copy of Arknights: Endfield. The Endfield_FineWine project only provides compatibility patches and does not include or distribute the game itself. Running the game in an unsupported configuration may violate its Terms of Service - proceed at your own risk.
