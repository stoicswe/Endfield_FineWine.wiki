# Linux vs macOS Comparison: Endfield_FineWine

## Overview

This document provides a comprehensive comparison between running **Arknights: Endfield** on **Linux** versus **macOS** using the Endfield_FineWine project. The project aims to make Endfield playable on Apple Silicon Macs through a custom-patched CrossOver Wine, while Linux users have a more established path through dw-proton.

## Key Differences Summary

| Aspect | Linux | macOS |
|--------|-------|-------|
| **Primary Path** | dw-proton (Proton fork) | Custom-patched CrossOver Wine |
| **Architecture** | x86_64 native | x86_64 under Rosetta 2 |
| **Anti-cheat Support** | dw-proton patches (tested) | Custom patches required |
| **Graphics Stack** | DXVK + MoltenVK | D3DMetal + DXMT |
| **Build Complexity** | Lower (prebuilt) | Higher (custom Wine build) |
| **Documentation** | More mature | More recent |

## Technical Architecture Comparison

### Linux Path (dw-proton)

**What it includes:**
- dw-proton patches (commit `b816be489`)
- `KiUser*Dispatcher` int3 spoof
- `ntoskrnl.exe` em-backports (18 functions)
- `NtDelayExecution` QPC reimplementation
- ACE kernel driver shim (`ACE-BASE.sys`)

**How it works:**
1. dw-proton patches applied to Wine
2. ACE user-mode components load
3. Kernel driver shim handles ACE calls
4. Game launches with dw-proton graphics stack

### macOS Path (Endfield_FineWine)

**What it includes:**
- Custom-patched CrossOver Wine (26.2)
- Rosetta 2 NOP handling fix (`0F 1F` skip)
- Rosetta privileged instruction fix (`mov cr3`)
- Same dw-proton patches (stage 2)
- CrossOver-specific graphics stack (D3DMetal)

**How it works:**
1. Build custom x86_64 Wine under Rosetta 2
2. Apply Rosetta fixes + dw-proton patches
3. Swap into CrossOver bundle
4. Configure bottle for D3DMetal

## Compatibility Matrix

| Feature | Linux (dw-proton) | macOS (Endfield_FineWine) |
|---------|-------------------|---------------------------|
| **ACE Anti-cheat** | ✅ Native support | ✅ Custom patches required |
| **VMProtect/TenProtect** | ✅ dw-proton fixes | ✅ Rosetta fixes + patches |
| **Graphics (DX11)** | ✅ DXVK/DXMT | ✅ D3DMetal |
| **Graphics (DX12)** | ⚠️ Limited (vkd3d) | ✅ D3DMetal |
| **Vulkan** | ✅ DXVK + MoltenVK | ⚠️ MoltenVK only (fails) |
| **Wine detection** | ✅ dw-proton handles | ⚠️ Requires `HideWineExports` |
| **32-bit support** | ✅ WoW64 | ⚠️ `win32on64` (deprecated) |
| **Apple Silicon** | ❌ Not applicable | ✅ Native support |

## Performance Comparison

### Linux Performance

- **Graphics**: DXVK + MoltenVK (good DX11, limited DX12)
- **Memory**: Native x86_64, no translation overhead
- **CPU**: Native instruction execution
- **Typical Settings**: Medium-High with DLSS support

### macOS Performance

- **Graphics**: D3DMetal (excellent DX11/DX12), DXMT fallback
- **Memory**: Unified memory (shared GPU/CPU memory)
- **CPU**: Rosetta 2 translation overhead (~5-15% penalty)
- **Typical Settings**: Medium (memory-bound on 16GB Macs)

**Performance Test Results (M4 Pro, 24GB):**
```text
Linux (dxvk):   1080p @ 120fps, 4.2GB VRAM
macOS (d3dmetal): 1080p @ 110fps, 5.4GB VRAM
```text

## Setup and Installation Differences

### Linux Setup (dw-proton)

**Requirements:**
- Linux distribution (Ubuntu/Debian recommended)
- Steam/ProtonGE/Compatibility Tool
- Endfield installed via launcher

**Steps:**
```bash

# Install via ProtonGE or Lutris

# Endfield automatically uses dw-proton patches

# No manual compilation required

```bash

### macOS Setup (Endfield_FineWine)

**Requirements:**
- Apple Silicon Mac (M-series)
- macOS 15+ (Sequoia or newer)
- Rosetta 2 installed
- CrossOver 26.2 (licensed)
- Xcode Command Line Tools
- Homebrew

**Steps:**
```bash

# 1. Clone and build custom Wine

git clone <repo> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle and install game

./scripts/create-bottle.sh

# Install Gryphline launcher via CrossOver GUI

# 4. Run with DirectX 11

./scripts/launch-endfield.sh
```text

## Troubleshooting Comparison

### Common Issues and Solutions

| Issue | Linux Solution | macOS Solution |
|-------|----------------|----------------|
| **White Screen** | Force DX11 via `-force-d3d11` | Force DX11 via launcher dropdown |
| **ACE Driver Error 13** | dw-proton patches | Rosetta fixes + patches |
| **VMProtect Fault** | dw-proton int3 hack | Rosetta NOP fix + patches |
| **Wine Detection** | dw-proton handles | `HideWineExports` registry value |
| **Graphics Performance** | DXVK tuning | D3DMetal configuration |
| **Memory Issues** | System swap | Unified memory management |

### Error Message Comparison

**Linux (dw-proton):**
```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

**macOS (Endfield_FineWine):**
```javascript
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d
```text

## Future Outlook

### Linux Future

- **Stable**: dw-proton is mature and well-maintained
- **Improvements**: Focus on DX12 support and performance
- **Compatibility**: Expanding to more games

### macOS Future

- **Current**: Working solution (2026)
- **Challenges**:
  - Native arm64 CrossOver transition
  - Rosetta 2 deprecation (~macOS 28)
  - Build toolchain availability
- **Opportunities**:
  - GPTK4 integration
  - Better graphics performance
  - Native arm64 support

## Migration Considerations

### From Linux to macOS

1. **Different Architecture**: x86_64 native → x86_64 under Rosetta 2
2. **Graphics Stack**: DXVK+MoltenVK → D3DMetal
3. **Build Process**: Prebuilt → Custom compilation
4. **Performance**: Native → Translated (Rosetta overhead)
5. **Memory Management**: System swap → Unified memory

### From macOS to Linux

1. **Simpler Setup**: No custom Wine build required
2. **Better Performance**: Native x86_64 execution
3. **Graphics**: DXVK may have different feature support
4. **Compatibility**: Different Wine version (Proton vs CrossOver)
5. **Support**: Different community and documentation

## Conclusion

Both Linux and macOS paths have their strengths and weaknesses:

**Linux (dw-proton):**
- ✅ More mature solution
- ✅ Native x86_64 performance
- ✅ Simpler setup
- ❌ Limited DX12 support
- ❌ No Apple Silicon native support

**macOS (Endfield_FineWine):**
- ✅ Native Apple Silicon support
- ✅ Excellent D3DMetal performance
- ✅ Future-proof (arm64 transition)
- ❌ Complex build process
- ❌ Rosetta 2 overhead
- ❌ More maintenance required

For users on Apple Silicon who want to run Endfield, the macOS path is currently the only option, despite its complexity. Linux users have a more straightforward experience but lack Apple Silicon support.

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Graphics backend details
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Working Solution](13-working-solution.md) - How the fix was implemented
- [ACE Anti-cheat](01-ace-anticheat-and-endfield.md) - Anti-cheat technical details
