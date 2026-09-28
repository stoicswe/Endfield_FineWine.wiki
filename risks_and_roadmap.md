# Risks and Roadmap

## Overview

This document provides a comprehensive analysis of the risks, uncertainties, and implementation roadmap for the Endfield_FineWine project. It serves as a strategic guide for understanding the challenges ahead and the planned approach to overcome them.

## Risk Analysis

### Critical Risks (High Priority)

#### 1. ACE Anti-Cheat Compatibility
**Risk Level: High**

The ACE (Anti-Cheat Expert) anti-cheat system presents the most significant challenge. While Linux solutions exist through dw-proton patches, macOS presents unique obstacles:

- **Rosetta 2 Environment Detection**: ACE may detect the Apple Silicon translation layer through CPUID signatures (`VirtualApple`) and missing AVX-512 support
- **Kernel Driver Requirements**: ACE typically requires Windows kernel drivers that cannot be loaded under Wine
- **Timing Sensitivity**: ACE performs precise timing checks that may fail under Rosetta 2 translation

**Mitigation Strategy**: 
- Implement dw-proton patches for ntoskrnl.exe backports
- Apply int3 dispatcher spoofing to bypass environment detection
- Use QPC-based timing mechanisms for relative waits

#### 2. CrossOver Wine Architecture Limitations
**Risk Level: Medium-High**

CrossOver's Wine on Apple Silicon runs as x86_64 under Rosetta 2, which creates several challenges:

- The critical int3 spoof patch is guarded by `#ifdef __x86_64__`, meaning it won't compile in native arm64 builds
- CrossOver is moving toward native arm64 architecture, potentially making this solution obsolete
- Build toolchain dependencies (cx-llvm) may become unavailable

**Mitigation Strategy**:
- Target x86_64 CrossOver builds while they're available
- Monitor CrossOver's architectural roadmap for native arm64 support
- Maintain compatibility with current CrossOver 26.3.x versions

#### 3. Graphics Translation Pipeline
**Risk Level: Medium**

Endfield's default Vulkan/DX12 renderers have compatibility issues:

- DX12 → vkd3d fails to compile DXIL/SM6 shaders
- Vulkan requires newer MoltenVK than CrossOver ships
- D3DMetal integration requires careful module swapping

**Mitigation Strategy**:
- Force DirectX 11 mode using `-force-d3d11` launch parameter
- Integrate GPTK4/D3DMetal 4.0 for optimal performance
- Provide patched MoltenVK for experimental Vulkan support

### Medium Priority Risks

#### 4. Build Toolchain Availability
**Risk Level: Medium**

The custom clang/LLVM toolchain required for win32on64 support may become unavailable:

- `gcenx/wine/cx-llvm` Homebrew bottle is reported as unavailable
- CrossOver source tarballs may have removed bundled clang/LLVM sources
- Building from source requires significant time and expertise

**Mitigation Strategy**:
- Verify cx-llvm availability before starting builds
- Document alternative build methods using standard toolchains
- Consider 64-bit-only builds to avoid win32on64 complexity

#### 5. Code Signing and SIP Compliance
**Risk Level: Medium**

Modifying CrossOver's Wine modules requires careful handling of macOS security features:

- Bundle signature invalidation after binary modifications
- Library validation preventing unsigned dylibs from loading
- Quarantine attributes blocking execution of modified apps

**Mitigation Strategy**:
- Implement proper code signing workflows
- Strip and re-seal bundle signatures correctly
- Test on multiple macOS versions for compatibility

#### 6. Performance Constraints
**Risk Level: Medium**

Apple Silicon performance characteristics present challenges:

- CPU-bound workload under Rosetta 2 translation
- Unified memory pressure on 16GB systems
- Thermal throttling on MacBook Air models

**Mitigation Strategy**:
- Optimize graphics settings for memory-constrained systems
- Provide detailed performance tuning guidance
- Recommend actively cooled Mac models for sustained gameplay

## Implementation Roadmap

### Phase 1: Foundation and Validation (Completed)

#### Milestone 0: Environment Inventory
✅ **Status: Complete**
- Verified Apple M3 hardware with macOS 26.5
- Confirmed CrossOver 26.3 with x86_64 Wine under Rosetta 2
- Established baseline toolchain requirements

#### Milestone 1: Failure Signature Capture
✅ **Status: Complete**
- Identified the actual failure: `EndfieldBase.dll` protector fault at `0x6CD268`
- Discovered collided unwind loop causing stack overflow
- Confirmed failure occurs before ACE initialization

### Phase 2: Core Development (In Progress)

#### Milestone 2: Free User-Space Spoofs
**Status: Optional (Environment already spoofed)**
- Windows version already set to Windows 11 Pro
- HideWineExports testing available but not critical
- Low priority due to existing configuration

#### Milestone 3: Linux Baseline Verification
**Status: Deferred**
- Would require Linux VM or physical machine
- Provides baseline for patch effectiveness
- Can be performed by community contributors

#### Milestone 4: Build Pipeline Validation
**Status: In Progress**
- Building custom CrossOver Wine from source
- Validating toolchain availability (cx-llvm or bundled clang)
- Testing module swap and code signing workflows

#### Milestone 5: Graphics Integration
**Status: Planned**
- Optional GPTK4/D3DMetal 4.0 integration
- MoltenVK upgrade for Vulkan support
- Performance optimization tuning

### Phase 3: Integration and Testing

#### Milestone 6: Patch Integration
**Status: Pending Milestone 4 Completion**
- Apply dw-proton patches to custom Wine build
- Integrate Rosetta 2 signal handling fixes
- Test ACE bypass functionality
- Validate ntoskrnl.exe backports

#### Milestone 7: Performance Tuning
**Status: Pending Milestone 6**
- Optimize DirectX 11 rendering path
- Fine-tune timing-sensitive operations
- Memory management for 16GB systems
- Thermal performance optimization

## Technical Dependencies

### Required Components
1. **CrossOver 26.3** (licensed installation)
2. **Apple Silicon Mac** (M1/M2/M3/M4 series)
3. **macOS 15+ Sequoia** (tested on 26.5/27.0)
4. **Rosetta 2** (required for x86_64 translation)
5. **Xcode Command Line Tools**
6. **Homebrew package manager**

### Optional Enhancements
1. **Apple GPTK 4** (for D3DMetal 4.0)
2. **Patched MoltenVK** (for Vulkan renderer)
3. **CXPatcher/Procyon** (for graphics payload integration)

## Risk Mitigation Timeline

| Quarter | Focus Area | Key Deliverables |
|---------|------------|------------------|
| Q3 2026 | Foundation | Build pipeline, toolchain validation |
| Q4 2026 | Core Patches | ACE bypass, ntoskrnl integration |
| Q1 2027 | Graphics | D3DMetal optimization, Vulkan support |
| Q2 2027 | Performance | Memory optimization, thermal management |

## Contingency Plans

### If cx-llvm Becomes Unavailable
1. Attempt to compile bundled clang/LLVM from CrossOver source tarball
2. Evaluate 64-bit-only Wine build to bypass win32on64 requirements
3. Explore alternative build environments (GitHub Actions)

### If Native arm64 CrossOver Arrives
1. Assess feasibility of porting int3 spoof to ARM64
2. Investigate alternative anti-cheat bypass methods
3. Consider maintaining x86_64 CrossOver fork

### If ACE Force-Quits Categorically
1. Document specific failure signatures for community analysis
2. Explore alternative game launch methods
3. Investigate compatibility with different ACE versions

## Success Criteria

### Minimum Viable Product
- ✅ Endfield launches and reaches login screen
- ✅ ACE anti-cheat passes without force-quits
- ✅ DirectX 11 rendering functional
- ✅ Stable performance on M3/M4 hardware

### Enhanced Goals
- Vulkan renderer support with patched MoltenVK
- GPTK4/D3DMetal 4.0 integration for optimal performance
- 16GB Mac compatibility with optimized settings
- Community-contributed build automation

## Monitoring and Updates

This roadmap will be updated based on:
- Progress through each milestone
- Changes in CrossOver's architectural direction
- Community contributions and feedback
- Apple's macOS and hardware evolution

For the latest status and technical details, refer to:
- [Milestone 1 Results](10-milestone-1-results.md) - Actual failure signature
- [Working Solution](13-working-solution.md) - Implemented fixes
- [Technical Documentation](technical.md) - Deep dive into solutions
- [Installation Guide](installation.md) - User setup instructions