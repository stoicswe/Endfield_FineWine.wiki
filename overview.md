# Endfield_FineWine — Arknights: Endfield on Apple Silicon

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project solves the fundamental compatibility challenges that prevented the game from launching under macOS, allowing players to enjoy the game on their Apple Silicon devices.

### Why This Project Exists

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS by CodeWeavers. The game uses **ACE (Anti-Cheat Expert)** anti-cheat, which requires specific kernel driver functionality and environment detection that standard Wine cannot provide. This project bridges the gap between Windows and macOS compatibility layers.

## Key Features

### ✅ **What Works**

- **ACE Anti-Cheat**: Full compatibility with ACE-Base64.dll, ACE-Service64.exe, and ACE-CORE*.sys kernel driver
- **VMProtect/TenProtect**: Protector armor (`EndfieldBase.dll`) runs smoothly
- **Graphics**: Near-native performance through D3DMetal, DXMT, or DXVK backends
- **Gameplay**: Full game access to login screen and beyond
- **Performance**: Up to **120 FPS** on Max settings with optimal configurations

### ⚙️ **Technical Approach**

- **Two novel Rosetta 2 bug fixes** for signal handling
- **Port of dw-proton anti-cheat patches** from Linux
- **Surgical module replacement** (only 3 Wine modules swapped)
- **Custom-patched CrossOver Wine** with minimal build footprint
- **Optional GPTK4 integration** for enhanced graphics performance

## System Requirements

### Minimum Hardware

- **Apple Silicon Mac** (M-series, not Intel)
- **24 GB Unified Memory** recommended (playable on 16 GB with settings adjustments)
- **Actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini - MacBook Air is OFF-LIMITS)

### Software Requirements

- **macOS 15 (Sequoia)** or newer (tested on 27.0)
- **CrossOver 26.3** (licensed from codeweavers.com)
- **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)
- **Xcode Command Line Tools** and **Homebrew**
- **Arknights: Endfield** game (licensed)

## Performance Characteristics

### Frame Rate Targets

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core) | Custom quality, 1080p-class | ~45-60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium/Low, DXMT + `-force-d3d11` | ~45-60 FPS |

### Memory Usage

- **DXMT**: ~8-12 GB RAM (50% reduction vs D3DMetal)
- **D3DMetal**: ~16 GB RAM (with GPTK4: ~50% less)
- **Vulkan**: ~5-6 GB GPU memory (half of DX11 path)

### Bottlenecks

- **CPU and RAM bound**, not GPU
- Rosetta 2 JIT translation overhead
- Unity IL2CPP single-threaded render dispatch
- Unified memory pressure (5-6 GB GPU allocations compete with system RAM)

## Quick Start Guide

### Prerequisites

1. Install Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`
2. Install Xcode Command Line Tools: `xcode-select --install`
3. Install Homebrew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
4. Obtain licensed CrossOver 26.3 from CodeWeavers

### Build and Install

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (20-60 minutes)

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the bottle

./scripts/create-bottle.sh

# Install the game via the launcher

# (Follow the GUI instructions or use wine to install GRYPHLINK launcher)

```bash

### Launch Options

```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Graphics Backend Options

### Recommended Configuration (October 2026)

- **Backend**: DXMT (`CX_GRAPHICS_BACKEND=dxmt`)
- **Launch Flag**: `-force-d3d11`
- **GPTK Patch**: v4 (highly recommended)
- **Upscaling**: TAAU or AMD FSR3 (DLSS requires NGX fix)

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but slower |
| **Vulkan** | `-force-vulkan` | ✅ Full 3D | ❌ Fails | 🔴 Slow | Heavy shader compilation |

## Mod Support (EFMI)

The project supports **XXMI Launcher / EFMI mod loading** through the `[System] proxy_d3d11` chain option. This allows 3DMigoto mods to work with CrossOver's graphics backends.

### Mod Chain Setup

1. Install XXMI Launcher into the bottle
2. Install EFMI from the launcher
3. Apply the mod chain using the patcher tools
4. Launch via XXMI with `-force-d3d11`

**Note**: The launcher itself has a known QtWebEngine renderer crash. Use the direct wine path for launcher operations.

## Documentation Structure

This wiki is organized into several key sections:

### Core Documentation

- **[installation.md](installation.md)**: Complete setup guide
- **[graphics-performance.md](graphics-performance.md)**: Graphics backends and optimization
- **[troubleshooting.md](troubleshooting.md)**: Common issues and solutions
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)**: Performance on memory-constrained systems

### Technical Architecture

- **[technical.md](technical.md)**: Deep dive into the compatibility architecture
- **[01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md)**: ACE anti-cheat specifics
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)**: dw-proton patch inventory
- **[03-crossover-wine-architecture.md](03-crossover-wine-architecture.md)**: CrossOver Wine architecture
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)**: Building CrossOver from source
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)**: Module swapping into CrossOver
- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)**: Graphics and GPTK overview
- **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)**: Rosetta 2 detection and spoofing

### Project Information

- **[13-working-solution.md](13-working-solution.md)**: The working solution (milestone 2 & 3)
- **[10-milestone-1-results.md](10-milestone-1-results.md)**: Milestone 1 diagnostic results
- **[14-ace-core-regression.md](14-ace-core-regression.md)**: ACE-CORE regression fix (Oct 2026)
- **[15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)**: Launcher crash investigation
- **[08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)**: Risk register and open questions
- **[09-implementation-roadmap.md](09-implementation-roadmap.md)**: Implementation roadmap (historical)

### Mod Injection Research

- **[mod-injection/README.md](mod-injection/README.md)**: XXMI Launcher / EFMI mod loading research
- **[mod-injection/01-xxmi-efmi-mod-loading.md](mod-injection/01-xxmi-efmi-mod-loading.md)**: How XXMI Launcher / EFMI loads mods
- **[mod-injection/02-wine-dll-loading-and-mod-dlls.md](mod-injection/02-wine-dll-loading-and-mod-dlls.md)**: Wine DLL loading and mod DLLs
- **[mod-injection/03-crossover-backend-landscape.md](mod-injection/03-crossover-backend-landscape.md)**: CrossOver's D3D11 backends
- **[mod-injection/04-dwproton-and-related-patches.md](mod-injection/04-dwproton-and-related-patches.md)**: dw-proton patches and what it doesn't have
- **[mod-injection/05-known-issues-and-references.md](mod-injection/05-known-issues-and-references.md)**: Known issues and references
- **[mod-injection/06-experiment-plan.md](mod-injection/06-experiment-plan.md)**: Experiment plan (documentation only)
- **[mod-injection/07-load-ordering-and-chaining.md](mod-injection/07-load-ordering-and-chaining.md)**: Load ordering and chaining
- **[mod-injection/08-patcher-integration-plan.md](mod-injection/08-patcher-integration-plan.md)**: Integration plan for mod-chain support
- **[mod-injection/15-launcher-qtwebengine-crash.md](mod-injection/15-launcher-qtwebengine-crash.md)**: Launcher crash investigation

## License

### Project License

- **Original project tooling, scripts, documentation, and patcher UI**: [GNU GPL-3.0-or-later](LICENSE)
- **Patches (`patches/`)**: Modifications to Wine, therefore **LGPL-2.1-or-later** (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights

### Software Dependencies

- **CrossOver**: Licensed from CodeWeavers (not included)
- **Apple GPTK**: Evaluation-only software (download from Apple)
- **Game**: Licensed copy of Arknights: Endfield (not included)

## Credits

### Primary Contributors

- **dw-proton / Dawn Winery**: Linux ACE/Endfield patches that formed the basis for this port
- **CodeWeavers CrossOver**: Foundation this project builds upon
- **Apple Game Porting Toolkit**: D3DMetal graphics support
- **Khronos Group MoltenVK**: Vulkan-on-Metal layer (Apache-2.0)
- **WineHQ Bug 45083 reporters**: Prior art that framed the Rosetta VMProtect problem

### Key Contributors

- **stoicswe**: Project maintainer and primary developer
- **mary-ext**: Downstream fork maintainer (solved ACE-CORE regression)
- **dw-proton maintainers**: ACE patch authors
- **Community contributors**: Testing, documentation, and feature requests

## Getting Help

### Community Resources

- **GitHub Issues**: Report bugs and ask questions
- **Documentation**: Comprehensive guides in this wiki
- **Discord/Slack**: Community channels (check README for links)

### Troubleshooting Tips

1. **Fresh installs**: Always patch CrossOver first, then create the bottle
2. **Launcher crashes**: Use direct wine path instead of GUI Start button
3. **White screens**: Ensure game runs in DirectX 11 mode (`-force-d3d11`)
4. **Performance issues**: Close background applications, adjust graphics settings
5. **Mod loading**: Verify the mod chain is applied correctly

## Future Development

### Known Limitations

- **MacBook Air**: Not recommended due to thermal constraints
- **16 GB Macs**: Memory pressure can cause freezes (see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md))
- **Native arm64 CrossOver**: Current fix relies on x86_64 under Rosetta 2

### Development Priorities

1. Upstream the Rosetta 2 signal handling fixes to CodeWeavers
2. Continue ACE-CORE regression fixes
3. Improve graphics performance on constrained systems
4. Enhance mod loading infrastructure
5. Support for newer macOS versions

## Conclusion

Endfield_FineWine successfully brings Arknights: Endfield to Apple Silicon macOS by combining novel Rosetta 2 bug fixes, ported anti-cheat patches, and surgical module replacement. The project maintains compatibility with the original game's anti-cheat while providing near-native performance on supported hardware.

The solution is **cosmetic and compatibility-focused** — it does not modify game logic, grant in-game advantages, or circumvent DRM. Players who choose to use this setup accept the risks associated with running games in unsupported configurations.

**Ready to get started?** Begin with the [installation guide](installation.md) and follow the quick start instructions above.
