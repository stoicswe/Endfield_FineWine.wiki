# Endfield_FineWine Overview

Run **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine solution that bypasses VMProtect/TenProtect protection and ACE anti-cheat while providing near-native gaming performance via Apple's D3DMetal translation layer.

## What This Project Provides

This repository delivers:
- **Patched Wine modules** that resolve Rosetta 2 compatibility issues with VMProtect/TenProtect
- **ACE anti-cheat compatibility patches** ported from the dw-proton project
- **Deployment scripts** to integrate patches into CrossOver while maintaining code signing integrity
- **Bottle configuration** optimized for Endfield's rendering pipeline
- **Performance tuning guidance** for various Apple Silicon Mac models

> **Important**: This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself. You must provide your own licensed copies of each component.

## Key Features

✅ **VMProtect/TenProtect Bypass**: Resolves Rosetta 2 NOP fault handling and privileged instruction misclassification  
✅ **ACE Anti-Cheat Compatibility**: Implements 17 ntoskrnl.exe backports, KiUser*Dispatcher int3 spoof, and QPC timing fixes  
✅ **Graphics Optimization**: Direct DirectX 11 → Metal pipeline via D3DMetal with optional GPTK4 upgrade  
✅ **Performance Tuning**: Optimized for Apple Silicon with MSync and DLSS via MetalFX  
✅ **Safe Deployment**: Preserves CrossOver signatures and entitlements through proper re-signing  

## Quick Start

### Using the Patcher Application (Recommended)

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Mount Apple's Game Porting Toolkit 4 DMG (if available) for optimal performance
3. Run the FineWine Patcher.app
4. Launch the game using `CrossOver_Endfield_Patch.app` (not the stock CrossOver app)
5. In the Gryphline launcher, select "Launch with DirectX 11" from the dropdown next to Start

### Manual Installation

For advanced users who prefer command-line installation:

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the game bottle

./scripts/create-bottle.sh

# Launch the game

open /Applications/CrossOver_Endfield_Patch.app

# Then in launcher: dropdown next to Start → "Launch with DirectX 11"

```text

## Hardware Requirements & Performance

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series only; Intel not supported) |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0) |
| **CrossOver** | Version 26.3 (licensed) |
| **Additional** | Rosetta 2 (`softwareupdate --install-rosetta --agree-to-license`) |

### Performance Expectations

Tested on Apple **M4 Pro** (MacBook Pro 12-core, 24 GB RAM), macOS 27.0, CrossOver 26.3:
- **~60 FPS on Medium** at 100% render scale
- CPU and RAM bound (not GPU limited)
- Expect ~90°C thermals under sustained load
- **MacBook Air is NOT supported** (no active cooling)

See [performance.md](docs/performance.md) for detailed breakdowns across Apple Silicon chips.

## Technical Architecture

The solution addresses three critical barriers to running Endfield on macOS:

1. **VMProtect/TenProtect Protector Layer** (`EndfieldBase.dll`)
  - Fixed Rosetta 2 NOP fault handling (`0F 1F` multi-byte NOPs)
  - Corrected privileged instruction classification (`mov cr3`)

2. **ACE Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver)
  - 17 ntoskrnl.exe function backports
  - KiUser*Dispatcher int3 spoof to defeat dispatcher hooking
  - NtDelayExecution via QPC for timing-sensitive operations

3. **Graphics Translation Pipeline**
  - DirectX 11 → Apple D3DMetal (recommended path)
  - Optional GPTK4 upgrade for Metal 4 path
  - Experimental Vulkan via MoltenVK (requires newer version than stock CrossOver)

The patches are deployed surgically—only 3 core Wine modules are swapped into CrossOver:
- `ntdll.so` (Rosetta fixes + QPC timing)
- `kernel32.dll` (int3 dispatcher spoof)
- `ntoskrnl.exe` (ACE kernel function backports)

## Related Documentation

- [Installation Guide](docs/installation.md) - Complete setup instructions
- [Graphics Performance](docs/graphics-performance.md) - Backend selection and GPTK4 upgrade
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions
- [Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Technical Architecture](docs/technical.md) - Deep dive into the solution
- [Release Notes](.github/scripts/generate-release-notes.py) - Changelog and updates

## License

- **Scripts and documentation**: MIT License
- **Wine patches**: LGPL-2.1-or-later (inherited from Wine license)
- See [LICENSE](LICENSE) for full details

## Getting Help

If you encounter issues:
1. Check the [troubleshooting guide](docs/troubleshooting.md)
2. Capture debug logs using `DEBUG=light ./scripts/launch-endfield.sh`
3. Review [milestone 1 results](docs/10-milestone-1-results.md) for known failure signatures
4. Search existing issues or [open a new issue](https://github.com/stoicswe/Endfield_FineWine/issues)

> **Note**: Running the game in this unsupported configuration may violate its Terms of Service. Proceed at your own risk. This project provides compatibility work only—no game modification, DRM circumvention, or in-game advantages.
