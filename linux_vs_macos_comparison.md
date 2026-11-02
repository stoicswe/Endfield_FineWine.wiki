# Linux vs macOS Comparison — Endfield_FineWine

## Executive Summary

This document provides a comprehensive comparison of **Arknights: Endfield** compatibility between **Linux** (via dw-proton) and **macOS** (via Endfield_FineWine). While both platforms achieve similar end results, the technical approaches, challenges, and implementation details differ significantly due to platform-specific constraints and architectural differences.

**Key Finding:** Endfield_FineWine successfully brings the game to macOS, but through a fundamentally different engineering approach than dw-proton on Linux. The macOS solution requires custom Rosetta 2 fixes, surgical module swapping, and extensive graphics backend work that has no Linux equivalent.

---

## Technical Architecture Comparison

### Core Compatibility Approach

| Aspect | Linux (dw-proton) | macOS (Endfield_FineWine) |
|--------|-------------------|---------------------------|
| **Foundation** | Proton + dw-proton patches | CrossOver Wine + surgical module swap |
| **Anti-Cheat** | dw-proton ACE patches (stage 2) | Custom Rosetta fixes + ACE backports |
| **Graphics** | DXVK + MoltenVK (Vulkan path) | D3DMetal/DXMT + Metal framework |
| **Architecture** | Native x86_64 Wine | x86_64 Wine under Rosetta 2 |

### Anti-Cheat Implementation

#### Linux (dw-proton)

- **Approach**: Upstream Wine + dw-proton patches
- **Patches**: 4 misc patches from commit `b816be489`
- **Components**:
  - int3 dispatcher spoof (`KiUser*Dispatcher`)
  - ntoskrnl.exe em-backports (17 functions)
  - NtDelayExecution QPC timing
- **Result**: ACE loads successfully, game launches

#### macOS (Endfield_FineWine)

- **Stage 1**: Rosetta 2 signal handling fixes
  - `0F 1F` multi-byte NOP exception handling
  - Privileged `mov cr3` opcode classification
- **Stage 2**: ACE backports (same as Linux)
  - 17 ntoskrnl.exe kernel functions
  - KiUser*Dispatcher int3 spoof
  - NtDelayExecution QPC timing
- **Result**: ACE loads successfully, game launches

### Graphics Translation Pipeline

#### Linux Path

```python
Endfield.exe → DXVK → Vulkan → MoltenVK → Metal
```text

#### macOS Path

```text
Endfield.exe → D3DMetal/DXMT → Metal Framework → Apple Silicon GPU
```text

**Key Differences:**
- Linux uses Vulkan as the primary translation layer
- macOS uses D3DMetal (direct DX→Metal) or DXMT (DX11→Metal)
- macOS requires custom rpath injection for `cxcompatdb.so`
- macOS has extensive GPTK4/D3DMetal 4 support

---

## Performance Comparison

### Hardware Requirements

| Platform | Minimum Hardware | Recommended Hardware | Performance Notes |
|----------|------------------|---------------------|-------------------|
| **Linux** | x86_64 CPU, 16GB RAM | High-end CPU, 32GB+ RAM | CPU-bound, good FPS |
| **macOS** | Apple Silicon (M-series), 16GB RAM | M4 Pro/Max, 24GB+ RAM | CPU-bound, Rosetta overhead |

### Performance Characteristics

#### Linux (dw-proton)

- **FPS**: 60-120 FPS on high-end hardware
- **Memory**: 8-12 GB RAM usage
- **CPU**: Single-core bound, moderate translation overhead
- **Graphics**: Vulkan path, good compatibility

#### macOS (Endfield_FineWine)

- **FPS**: 120 FPS on M4 Pro (max settings, DXMT)
- **Memory**: 8-12 GB RAM usage (DXMT) vs 16+ GB (D3DMetal)
- **CPU**: Heavily Rosetta-bound, single-core maxed
- **Graphics**: DXMT preferred, D3DMetal slower but functional

### Bottleneck Analysis

| Bottleneck | Linux | macOS |
|------------|-------|-------|
| **Rosetta Translation** | N/A | Major bottleneck (100% single-core) |
| **Memory Pressure** | Moderate | Severe (unified memory) |
| **Graphics Translation** | Vulkan → Metal | DX11 → Metal (DXMT) or DX12 → Metal (D3DMetal) |
| **Anti-Cheat** | dw-proton patches | Custom Rosetta fixes + ACE backports |

---

## Setup and Installation Comparison

### Linux Setup (dw-proton)

#### Prerequisites

```bash

# Linux system requirements

sudo apt install wine64 protontricks lutris steam
```bash

#### Installation Steps

1. **Install dw-proton** via ProtonPlus or Lutris
2. **Create Proton prefix** for Endfield
3. **Install game** through Steam Play
4. **Apply dw-proton patches** (automatic via Proton)
5. **Launch with DirectX 11** (required for compatibility)

#### Configuration

```bash

# Environment variables

export PROTON_ENABLE_INT3_HACK=1
export WINEARCH=win64
export WINEPREFIX=~/.local/share/lutris/runners/wine/wine-pfx
```bash

### macOS Setup (Endfield_FineWine)

#### Prerequisites

```bash

# macOS system requirements

softwareupdate --install-rosetta --agree-to-license
brew install git cmake bison mingw-w64 pkg-config
```bash

#### Installation Steps

1. **Clone repository**
```bash
git clone <repo-url> Endfield_FineWine
cd Endfield_FineWine
```bash

2. **Build patched Wine**
```bash
./scripts/build-wine.sh all  # ~20-60 minutes
```bash

3. **Deploy into CrossOver**
```bash
./scripts/swap-into-crossover.sh
```bash

4. **Create bottle and install game**
```bash
./scripts/create-bottle.sh

# Install Gryphline launcher manually

```bash

5. **Run with DirectX 11**
```bash

# From launcher: "Launch with DirectX 11"

# Or via command line:

./scripts/launch-endfield.sh -force-d3d11
```bash

#### Configuration

```bash

# Environment variables

export CX_GRAPHICS_BACKEND=dxmt
export D3DM_MAX_FPS=60
export METAL_HUD=1
```text

---

## Troubleshooting Comparison

### Common Issues and Solutions

#### Linux Issues

| Problem | Solution |
|---------|----------|
| **White screen (DX12)** | Force DX11: `-force-d3d11` or `-force-vulkan` |
| **ACE failures** | Ensure dw-proton patches are applied |
| **Vulkan black screen** | Use DXMT or D3DMetal backend |
| **Mod loading issues** | Use `d3dcompiler_47=n,b` override |

#### macOS Issues

| Problem | Solution |
|---------|----------|
| **Black window on launch** | Verify patched app is used (`CrossOver_Endfield_Patch.app`) |
| **ACE "driver error 13"** | Check ntdll.so/ntoskrnl.exe modules are loaded |
| **Graphics rendering issues** | Use DXMT backend, avoid D3DMetal for modding |
| **Rosetta crashes** | Ensure Rosetta 2 signal fixes are applied |

### Error Message Comparison

#### Linux Error Patterns

```javascript
err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0
unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

#### macOS Error Patterns

```javascript
err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0
err:virtual:virtual_setup_exception stack overflow
```text

---

## Integration Comparison (NotProton)

### Linux Integration

- **Native support**: Endfield works through Steam Play automatically
- **No additional tools needed**: dw-proton patches are part of Proton
- **Automatic updates**: Proton updates include compatibility fixes

### macOS Integration

- **NotProton required**: Endfield_FineWine provides its own integration
- **Manual setup**: Requires building and deploying custom Wine
- **Custom launcher**: Uses Gryphline launcher with DirectX 11

### NotProton Implementation

#### Linux (Not needed)

```bash

# Not applicable - dw-proton is built into Proton

```bash

#### macOS (Endfield_FineWine)

```bash

# Register FineWine in NotProton

./scripts/notproton-register.sh

# Launch via Steam

# Select "CrossOver 26.3 - Endfield FineWine - Rosetta"

# Add launch options: -force-d3d11

```sql

---

## Technical Deep Dive

### Rosetta 2 Specific Challenges

#### Multi-byte NOP Faults

**Problem**: VMProtect emits `0F 1F` NOPs, Rosetta 2 faults on them
**Solution**: Decode and skip NOP instructions in `signal_x86_64.c`

#### Privileged Instruction Classification

**Problem**: `mov rbx, cr3` classified as invalid opcode under Rosetta
**Solution**: Check `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`

### Graphics Backend Selection

#### Backend Comparison Matrix

| Backend | Linux Performance | macOS Performance | Best Use Case |
|---------|-------------------|-------------------|---------------|
| **DXMT** | N/A | ⭐⭐⭐⭐⭐ (120 FPS) | Best performance, modding support |
| **D3DMetal** | N/A | ⭐⭐ (60 FPS) | Compatibility, no modding |
| **DXVK** | ⭐⭐⭐ (good) | ⚠️ (slower) | Fallback, Vulkan compatibility |
| **Vulkan** | ⭐⭐⭐ (good) | ⭐⭐⭐ (good) | System compatibility |

### Memory Management Comparison

#### Linux Memory Usage

- **DXMT**: 8-12 GB RAM
- **D3DMetal**: 16+ GB RAM
- **Vulkan**: 8-12 GB RAM

#### macOS Memory Usage

- **Unified memory pressure**: GPU allocations compete with system RAM
- **16 GB Macs**: Memory is the primary bottleneck
- **24 GB Macs**: Playable with proper settings

---

## Best Practices and Recommendations

### Linux Best Practices

1. **Use dw-proton**: It's the maintained solution for Linux
2. **Force DX11**: Endfield defaults to DX12 which doesn't work
3. **Keep updated**: Proton includes compatibility fixes
4. **Use Steam Play**: Native integration

### macOS Best Practices

1. **Use DXMT backend**: Best performance and modding support
2. **Close background apps**: Memory pressure is critical
3. **Use patched app**: Always launch from `CrossOver_Endfield_Patch.app`
4. **Enable MSync**: Improves timing stability
5. **Monitor temps**: Expect ~90°C on actively cooled Macs

### Modding Considerations

#### Linux Modding

- **Easier**: DXVK provides full D3D11 implementation
- **Tools**: XXMI/EFMI work out of the box
- **Performance**: Good modding support

#### macOS Modding

- **More complex**: Requires backend selection and load ordering
- **Tools**: XXMI/EFMI need `[System] proxy_d3d11` configuration
- **Performance**: DXMT recommended, D3DMetal has limitations

---

## Future Directions

### Linux Developments

- **Native arm64 support**: Future Wine versions may drop x86_64
- **Improved graphics**: Vulkan → Metal optimizations
- **Better ACE integration**: Ongoing Proton updates

### macOS Developments

- **Native arm64 CrossOver**: When available, may simplify architecture
- **GPTK4 integration**: Enhanced D3DMetal 4 support
- **Graphics improvements**: DXMT optimizations

---

## References and Resources

### Documentation

- [Endfield_FineWine Wiki](../README.md)
- [Installation Guide](../installation.md)
- [Graphics Performance](../graphics-performance.md)
- [Technical Architecture](../technical.md)
- [Troubleshooting](../troubleshooting.md)

### Community Resources

- [dw-proton Project](https://dawn.wine/)
- [GE-Proton GitHub](https://github.com/GloriousEggroll/proton-ge-custom)
- [WineHQ Bug Database](https://bugs.winehq.org/)
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)

### Support

- **GitHub Issues**: Report bugs and get help
- **Discord**: Community support
- **Steam Community**: User experiences and tips

---

## Conclusion

Both Linux and macOS provide viable paths to run **Arknights: Endfield**, but they require different engineering approaches:

- **Linux** benefits from the established Proton/dw-proton ecosystem with native x86_64 support
- **macOS** requires custom solutions for Rosetta 2 compatibility, graphics translation, and anti-cheat bypass

The macOS solution is more complex but achieves comparable results, with the added benefit of running on Apple Silicon hardware. For users who prefer the macOS environment, Endfield_FineWine provides a complete, working solution that continues to evolve with the platform.

**Recommendation**: Choose the platform that matches your hardware and preferences. Linux offers simpler setup, while macOS provides optimized performance on Apple Silicon with the added benefit of running within the macOS ecosystem.
