# Requirements

This page outlines all the necessary requirements to successfully build, deploy, and run Arknights: Endfield on Apple Silicon Mac using the Endfield_FineWine patched CrossOver Wine solution.

## Overview

Endfield_FineWine requires specific hardware, software, and dependencies to function correctly. The solution consists of:
- A custom-patched Wine build (based on CrossOver 26.3 Wine 11.0)
- Deployment into a licensed CrossOver installation
- Creation of a Windows 11 64-bit bottle for the game
- Installation of the Gryphline launcher and game within that bottle

All components must meet specific version requirements for compatibility.

## Hardware Requirements

| Component | Requirement | Details |
|-----------|-------------|---------|
| **Mac** | Apple Silicon (M-series) | **Intel Macs are not supported** due to Rosetta 2 dependency and architecture-specific patches |
| **Processor** | M1, M2, M3, M4 series or better | Performance scales with CPU core count and generation |
| **Memory** | Minimum 8 GB RAM | 16 GB+ recommended for optimal experience; 24 GB+ for max settings |
| **Storage** | Minimum 5 GB free space | For build tree and dependencies; additional space needed for the game itself |
| **Cooling** | Active cooling required | **MacBook Air models are NOT supported** due to lack of active cooling leading to thermal throttling |

> [!WARNING]
> **MacBook Air is OFF-LIMITS** - These models lack active cooling and will experience severe thermal throttling under sustained workloads, making gameplay impossible.

## Software Requirements

| Component | Requirement | Details | Verification Command |
|-----------|-------------|---------|----------------------|
| **macOS** | 15 (Sequoia) or newer | Tested on 26.5 and 27.0; 15.0+ required for Rosetta 2 AVX/AVX2 support | `sw_vers -productVersion` |
| **Rosetta 2** | Required | Enables x86_64 Wine to run on Apple Silicon | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | Specific version required for ABI compatibility with patched modules | `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version` |
| **Xcode Command Line Tools** | Required | For build dependencies | `xcode-select --install` |
| **Homebrew** | Required | Package manager for dependencies | `/opt/homebrew/bin/brew --version` |
| **Arknights: Endfield** | Licensed copy | Must be obtained through official channels | N/A (user-provided) |

### Rosetta 2 Installation

Rosetta 2 is required to run the x86_64 Wine build on Apple Silicon:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Verify installation with:
```bash
pgrep oahd  # Should return a process ID if Rosetta 2 is installed
```bash

### CrossOver Requirements

- Must be version **26.3** specifically (not 26.2 or 26.4)
- Must be a **licensed** installation from [CodeWeavers](https://www.codeweavers.com/crossover)
- The patched Wine modules depend on CrossOver 26.3's Wine 11.0 ABI

Verify your CrossOver version:
```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should output: wine-11.0

```bash

### Development Tools

Install Xcode Command Line Tools:
```bash
xcode-select --install
```bash

Install Homebrew (if not already installed):
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Verify Homebrew is in your PATH (Apple Silicon):
```bash
/opt/homebrew/bin/brew --version

# Should output Homebrew version information

```bash

## Dependencies

The build process requires several Homebrew packages:

```bash

# Toolchain dependencies

brew install bison mingw-w64 meson pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2
```bash

> [!NOTE]
> Homebrew's `bison` must be version ≥ 3.0 and placed ahead of the system bison (version 2.3) on your PATH:
> ```bash
> which bison  # Should return /opt/homebrew/bin/bison, not /usr/bin/bison
> ```

## Optional but Recommended Components

| Component | Purpose | Details |
|-----------|---------|---------|
| **Game Porting Toolkit 4 (GPTK4)** | Performance enhancement | Provides ~120 FPS on max settings and ~50% RAM reduction; highly recommended for best experience |
| **Extra RAM** | Performance | 24 GB+ unified memory recommended for max settings without swap pressure |

### Installing GPTK4 (Optional but Recommended)

GPTK4 is not bundled due to licensing restrictions but can be integrated:

1. Download "Evaluation environment for Windows games 4.x" from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG
3. Apply during the CrossOver swap process:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```python
4. Or copy the contents to `~/Downloads/GPTK_4/redist/lib/external` for automatic detection

> [!IMPORTANT]
> GPTK4 requires macOS 27.0 or newer. On macOS 26.x, use the bundled D3DMetal 3.0 (no action needed).

## Disk Space and Time Estimates

| Component | Requirement | Details |
|-----------|-------------|---------|
| **Build Tree** | ~5 GB | Source code, dependencies, and intermediate build files |
| **Build Time** | 20-60 minutes | Varies by Mac model: ~10 min on 10-core M4, 1.5-2.5 hours on CI runner (3 vCPU) |
| **Game Installation** | Varies | Arknights: Endfield requires approximately 15-20 GB |
| **Bottle Size** | ~10-15 GB | CrossOver bottle with game installed |

## Verification Steps

After installing all requirements, verify your setup before proceeding:

### 1. Verify Rosetta 2

```bash
sysctl -n machdep.cpu.brand_string

# Should contain "VirtualApple" if running under Rosetta 2

```bash

### 2. Verify CrossOver Version

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should output: wine-11.0

```bash

### 3. Verify Homebrew and Dependencies

```bash

# Check bison version and location

which bison
bison --version

# Check other dependencies

brew list bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2
```bash

### 4. Verify Xcode CLI Tools

```bash
xcode-select -p

# Should return a valid path like /Library/Developer/CommandLineTools

```bash

## Related Documentation

- [Getting Started](../getting-started.md) - Overview of the Endfield_FineWine project
- [Installation Guide](installation.md) - Step-by-step build and deployment instructions
- [Performance Guide](performance.md) - Hardware specs, real-world performance data, and optimization tips
- [Technical Architecture](technical.md) - Deep dive into how the solution works under the hood
- [Troubleshooting Guide](troubleshooting.md) - Common issues and their solutions

## Next Steps

Once you've verified all requirements are met, proceed to the [Installation Guide](installation.md) to:
1. Clone the repository
2. Build the patched Wine
3. Deploy it into CrossOver
4. Create the game bottle
5. Install and launch Arknights: Endfield

> [!TIP]
> For the smoothest experience, close background applications (especially browsers, Discord, and creative software) before launching the game to minimize memory pressure and swap usage.
