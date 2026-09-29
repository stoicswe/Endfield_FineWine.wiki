# Requirements

## Overview

This page outlines the system requirements and dependencies needed to run **Arknights: Endfield** on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine solution.

## Hardware Requirements

| Requirement | Details |
|-------------|---------|
| **Mac Computer** | Apple Silicon (M-series chip) |
| **Supported Models** | MacBook Pro (M1/M2/M3/M4), Mac Studio, Mac mini (M-series) |
| **Unsupported Models** | Intel-based Macs, MacBook Air (thermal limitations) |

> **⚠️ Important:** MacBook Air models are **not recommended** due to lack of active cooling, which leads to severe thermal throttling during gameplay.

## Software Requirements

### Operating System

| Requirement | Details |
|-------------|---------|
| **macOS Version** | macOS 15 (Sequoia) or newer<br>Tested on macOS 27.0 and macOS 26.5 |
| **Architecture** | Apple Silicon (arm64) |

### Rosetta 2

**Required:** Rosetta 2 translation layer must be installed.

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license
```bash

> **Note:** The patched Wine runs x86_64 code under Rosetta 2 translation to ARM64.

### CrossOver

| Requirement | Details |
|-------------|---------|
| **Version** | CrossOver **26.3** specifically |
| **License** | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Architecture** | x86_64 build (runs under Rosetta 2) |

> **⚠️ Version Critical:** The patched Wine modules must match CrossOver 26.3's Wine ABI. Using other versions may cause compatibility issues.

### Development Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Xcode Command Line Tools** | Build dependencies | `xcode-select --install` |
| **Homebrew** | Package management | [brew.sh](https://brew.sh) |

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### Game Requirements

| Requirement | Details |
|-------------|---------|
| **Game License** | Legally purchased copy of Arknights: Endfield |
| **Game Source** | Install via Gryphline launcher |
| **Disk Space** | ~5 GB for build tree + game installation |

## Optional Requirements

### Apple Game Porting Toolkit 4 (GPTK4)

**Purpose:** Provides D3DMetal 4 for optimal DirectX 12 performance.

| Requirement | Details |
|-------------|---------|
| **Download** | [Apple Developer Portal](https://developer.apple.com/games/game-porting-toolkit/) |
| **Installation** | Mount the DMG and use the evaluation environment |
| **Note** | Never bundled or redistributed; must be supplied by user |

> **Performance Tip:** While CrossOver 26.3 bundles D3DMetal 3.0, GPTK4 offers DirectX 12 → Metal 4 translation with improved performance and MetalFX frame generation support.

## System Resources

### Disk Space

| Component | Space Required |
|-----------|----------------|
| Build Tree | ~5 GB |
| Patched CrossOver | ~1 GB |
| Game Installation | Variable (depends on updates) |
| **Total Recommended** | 10+ GB free space |

### Build Time

| Configuration | Build Time |
|---------------|------------|
| M4 Pro (10-core) | ~10 minutes |
| M3/M4 (fewer cores) | 1.5-2.5 hours |
| CI Runner (3-vCPU) | ~2 hours (cold build) |

### Memory Requirements

| Mac Configuration | Recommended |
|-------------------|-------------|
| **M4 Pro/M3 Pro** | 24 GB+ RAM |
| **Base M1/M2/M3/M4** | 16 GB RAM (with performance tuning) |
| **Minimum** | 16 GB RAM |

> **⚠️ Memory Note:** Gameplay is CPU and RAM bound, not GPU. Unified memory means GPU allocations compete with system RAM. See [performance.md](performance.md) for 16 GB optimization tips.

## Dependency Summary Table

| Category | Requirement | Status |
|----------|-------------|--------|
| **Hardware** | Apple Silicon (M-series) | ✅ Required |
| **OS** | macOS 15+ | ✅ Required |
| **Translation** | Rosetta 2 | ✅ Required |
| **Wine** | CrossOver 26.3 | ✅ Required |
| **Build Tools** | Xcode CLT, Homebrew | ✅ Required |
| **Game** | Licensed Endfield | ✅ Required |
| **Optional** | GPTK4 | 🔄 Optional |

## Quick Verification Checklist

Before beginning installation, verify your system meets all requirements:

```bash

# Check macOS version

sw_vers

# Check chip architecture

uname -m

# Verify Rosetta 2 installation

/usr/bin/pgrep oahd >/dev/null 2>&1 && echo "Rosetta 2 installed" || echo "Rosetta 2 not installed"

# Check CrossOver version (if installed)

if [ -d "/Applications/CrossOver.app" ]; then
    /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
fi

# Check Homebrew installation

if command -v brew &> /dev/null; then
    echo "Homebrew installed"
else
    echo "Homebrew not installed"
fi
```bash

## Related Documentation

- [Installation Guide](installation.md) - Step-by-step installation process
- [Performance Guide](performance.md) - Hardware optimization and settings
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Deep dive into the solution

## Next Steps

Once you've verified your system meets all requirements:

1. Follow the [Installation Guide](installation.md) for detailed setup instructions
2. Review the [Performance Guide](performance.md) for optimal settings based on your hardware
3. Check the [Troubleshooting](troubleshooting.md) page if you encounter any issues

## Getting Help

If you're unsure whether your system meets these requirements or encounter issues during installation:

1. Review the [troubleshooting.md](troubleshooting.md) documentation
2. Capture debug logs using the provided scripts
3. Open an issue on the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine) with your system specifications and error logs
