# Source References

This document provides comprehensive references to the source code, patches, and technical resources that form the foundation of the Endfield_FineWine project. It serves as a central repository of information about the various components, their origins, and how they interrelate.

## Overview

The Endfield_FineWine project is a complex compatibility layer that enables Arknights: Endfield to run on Apple Silicon macOS through CrossOver Wine. It combines multiple technical innovations, patches, and build systems to achieve this goal.

## Primary Source Repositories

### Main Project Repository

- **Repository**: Endfield_FineWine
- **Purpose**: Core project containing build scripts, documentation, and integration tools
- **Key Components**:
  - `scripts/` - Build and deployment automation
  - `docs/` - Comprehensive technical documentation
  - `patches/` - Wine compatibility patches
  - `patcher-app/` - GUI patcher application

### Upstream Dependencies

#### Wine

- **Repository**: WineHQ/wine
- **Version**: 11.0 (matching CrossOver 26.3)
- **Purpose**: Foundation for CrossOver compatibility layer
- **Key Features**:
  - x86_64 architecture support
  - Win32-on-64 compatibility layer
  - Native macOS integration through CrossOver

#### CrossOver

- **Repository**: CodeWeavers/crossover
- **Version**: 26.3 (required for compatibility)
- **Purpose**: Commercial Wine distribution with macOS-specific enhancements
- **Key Features**:
  - Native macOS GUI integration
  - Graphics backend management (D3DMetal, DXMT, DXVK)
  - MSync synchronization layer
  - Application packaging and code signing

#### dw-proton (Dawn Winery)

- **Repository**: dawn-wine/dawn-winery/wine-dwproton
- **Version**: 11.0-7 (matching Wine 11.0)
- **Purpose**: Anti-cheat compatibility patches for Linux Proton
- **Key Components**:
  - `dlls/kernel32/module.c` - int3 dispatcher spoof
  - `dlls/ntdll/unix/sync.c` - QPC timing patch
  - `dlls/ntoskrnl.exe/` - 17 kernel function backports

#### Apple Game Porting Toolkit (GPTK)

- **Repository**: Apple Game Porting Toolkit
- **Version**: v4 (highly recommended)
- **Purpose**: DirectX-to-Metal translation layer
- **Key Features**:
  - D3DMetal 4.0 support
  - MetalFX frame generation
  - Native Apple Silicon optimization

## Patch Repository Structure

### Stage 1 Patches (macOS-specific fixes)

```text
patches/
├── stage1-macos/
│   └── signal_x86_64.c
│       └── handle_cet_nop() extension for 0F 1F NOP skipping
└── stage2-dwproton/
    ├── dlls/kernel32/module.c
    ├── dlls/ntdll/unix/sync.c
    └── dlls/ntoskrnl.exe/
        ├── ntoskrnl.c
        ├── .spec
        └── _private.h
```text

### Patch Origins and Licensing

- **Stage 1**: Original fixes for Rosetta 2 NOP and privileged instruction handling
- **Stage 2**: Ported from dw-proton (Dawn Winery), LGPL-2.1-or-later
- **Attribution**: dw-proton retains upstream authors' rights

## Build System Components

### Build Scripts

- **`scripts/build-wine.sh`** - Main build automation
  - Dependencies installation
  - Wine source fetching
  - Patch application
  - Configuration and compilation
- **`scripts/swap-into-crossover.sh`** - Deployment into CrossOver
  - Module swapping (ntdll.so, kernel32.dll, ntoskrnl.exe)
  - Code signing and verification
  - Bundle identifier management
- **`scripts/create-bottle.sh`** - Bottle configuration
  - Windows 11 64-bit bottle creation
  - Graphics backend settings
  - MSync and DLSS configuration

### Build Dependencies

```bash

# System dependencies

xcode-select --install          # Xcode Command Line Tools
brew install ...                # Homebrew packages

# Project-specific dependencies

./scripts/build-wine.sh deps    # Install build dependencies
./scripts/build-wine.sh all     # Full build process
```text

## Documentation Structure

### Core Documentation

- **`README.md`** - Quick start and overview
- **`docs/`** - Comprehensive technical documentation
  - `installation.md` - Setup and deployment
  - `technical.md` - Architecture and implementation details
  - `graphics-performance.md` - Graphics backend comparison
  - `troubleshooting.md` - Common issues and solutions
  - Performance analysis on various hardware configurations

### Mod Injection Research

- **`mod-injection/`** - Research into XXMI/EFMI mod loading
  - `01-xxmi-efmi-mod-loading.md` - XXMI Launcher and EFMI architecture
  - `02-wine-dll-loading-and-mod-dlls.md` - Wine DLL loading mechanics
  - `03-crossover-backend-landscape.md` - CrossOver graphics backends
  - `04-dwproton-and-related-patches.md` - dw-proton patch analysis
  - `06-experiment-plan.md` - Experimental methodology
  - `07-load-ordering-and-chaining.md` - DLL loading order and chaining
  - `08-patcher-integration-plan.md` - Integration plan for mod chain support
  - `README.md` - Overview of mod injection research

## Technical Architecture References

### Rosetta 2 Bug Fixes

- **Problem 1**: Rosetta faults on multi-byte `0F 1F` NOP instructions
- **Problem 2**: Rosetta misclassifies privileged `mov cr3` instruction
- **Location**: `dlls/ntdll/unix/signal_x86_64.c`
- **Impact**: VMProtect/TenProtect protector layer compatibility

### Anti-Cheat Compatibility

- **ACE Components**: `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`
- **Key Patches**:
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - `NtDelayExecution` QPC timing in `ntdll.so`
  - 17 `ntoskrnl.exe` kernel function backports

### Graphics Translation Pipeline

- **Recommended Configuration**: DXMT + `-force-d3d11` + GPTK4
- **Performance**: ~120 FPS on M4 Pro, 50% RAM reduction
- **Backend Hierarchy**:
  1. DXMT (preferred) - DirectX 11 → Metal
  2. D3DMetal (fallback) - DirectX → Metal
  3. DXVK (experimental) - DirectX → Vulkan → MoltenVK

## Integration and Deployment

### Patcher Application

- **`patcher-app/`** - GUI equivalent of shell scripts
- **`PatcherEngine.swift`** - Core patching logic
- **`ContentView.swift`** - User interface
- **SwiftPM** - Dependency management

### Build Verification

```bash

# Verify patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check module integrity

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A5 LC_RPATH
```yaml

## Research Methodology

### Experiment Framework

- **Stage A**: Base injection verification
- **Stage B**: DLL override configuration
- **Stage C**: Backend selection
- **Stage D**: Advanced configuration options
- **Stage L**: Load ordering experiments

### Documentation Conventions

- **Confidence Levels**: `[confidence: high/medium/low]`
- **⚠️ VERIFIER CAUTION**: Marks corrected or refuted findings
- **macOS-specific notes**: Clearly distinguished from Linux evidence
- **Primary sources**: Links to original repositories and documentation

## Key Technical Insights

### Architecture Decisions

1. **Minimal Wine Build**: Only 3 core modules swapped to reduce risk
2. **Rosetta 2 Compatibility**: x86_64 Wine build under Rosetta translation
3. **Graphics Backend Strategy**: DXMT preferred for mod compatibility
4. **Licensing Compliance**: No redistribution of proprietary components

### Performance Considerations

- **CPU Bound**: Rosetta 2 translation overhead dominates
- **Memory Efficiency**: DXMT uses ~8-12 GB vs D3DMetal's ~16 GB
- **Thermal Management**: Active cooling required (MacBook Air not supported)

## Future Directions

### Research Areas

1. **Native ARM64 CrossOver**: Future-proofing for when Rosetta is deprecated
2. **Enhanced Mod Integration**: Full EFMI/XXMI compatibility
3. **Performance Optimization**: Further reductions in memory usage and CPU overhead
4. **Upstream Contributions**: Rosetta 2 bug fixes to CodeWeavers

### Community Resources

- **Discord**: Community support and troubleshooting
- **GitHub Issues**: Bug reports and feature requests
- **Documentation Wiki**: Community-contributed guides and tutorials

## Conclusion

The Endfield_FineWine project represents a significant achievement in macOS compatibility engineering. By combining novel Rosetta 2 bug fixes, anti-cheat compatibility patches, and optimized graphics translation, it enables a modern Windows game to run on Apple Silicon with near-native performance. The project's open documentation and modular architecture make it a valuable reference for similar compatibility work.
