# Executive Summary

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project provides the necessary compatibility modifications to bring the game to a near-native macOS gaming experience.

## What This Project Provides

- **Patched Wine modules** that enable the Endfield anti-cheat (ACE) to operate on macOS
- **Build scripts** and **documentation** for creating and deploying the patched environment
- **Automated setup tools** for simplified installation

> **Important**: This project does NOT bypass anti-cheat or provide any in-game advantage. It adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.

## Key Technical Achievements

### Anti-Cheat Compatibility

- Successfully patched CrossOver's Wine to pass ACE (Anti-Cheat Expert) validation
- Implemented Rosetta 2 CPU bug fixes for proper exception handling
- Ported dw-proton anti-cheat patches for kernel API compatibility

### Graphics Performance

- Optimized DirectX 11 to Metal translation via D3DMetal and DXMT
- Achieves **120 FPS on Max settings** on M4 Pro hardware
- Supports DLSS, TAAU, and AMD FSR3 upscaling options

## Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series) - Intel not supported |
| **macOS** | 15 (Sequoia) or newer |
| **CrossOver** | Version 26.3 (licensed) |
| **Rosetta 2** | Required for x86_64 translation |

⚠️ **MacBook Air is OFF-LIMITS** due to lack of active cooling.

## Quick Start

### Using the Patcher.app

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Use **Automated Setup** for complete installation
3. Follow on-screen prompts to install Apple's GPTK4 (optional but recommended)

### Manual Installation

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create the game bottle

./scripts/create-bottle.sh
```yaml

## Performance Results

**Tested Configuration:**
- Apple M4 Pro (MacBook Pro, 12-core CPU)
- 24 GB Unified Memory
- macOS 27.0
- CrossOver 26.2/26.3

**Results:**
- **120 FPS** on Max settings using DXMT + `-force-d3d11`
- ~8-12 GB RAM usage
- ~90°C thermal temperatures under load

## Technical Architecture

The solution combines three key innovations:

1. **Rosetta 2 Signal Handling Fixes** - Resolves CPU exception translation issues
2. **dw-proton Anti-Cheat Port** - Implements 17 kernel API backports for ACE compatibility
3. **Surgical Module Replacement** - Swaps only 3 core Wine modules into CrossOver

For detailed technical information, see:
- [Technical Documentation](docs/technical.md)
- [Installation Guide](docs/installation.md)
- [Performance Analysis](docs/performance.md)

## License

- **Scripts and documentation**: GNU GPL-3.0-or-later
- **Patches**: LGPL-2.1-or-later (modifications to Wine)
- **No redistribution** of CrossOver, Wine, Apple's GPTK, or the game

## Getting Help

- **Documentation**: [docs/](docs/)
- **Troubleshooting**: [troubleshooting.md](troubleshooting.md)
- **Issues**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Project Website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)

## Contributing

Contributions are welcome for:
- Build and deployment script improvements
- Testing on different Mac hardware configurations
- Documentation enhancements

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

*This project represents the first known working setup for running Arknights: Endfield on macOS, along with comprehensive engineering documentation of the solution.*
