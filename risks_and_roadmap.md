# Risks and Roadmap

## Overview

This document outlines the key risks, challenges, and planned milestones for the Endfield_FineWine project. It serves as a strategic guide for understanding the technical hurdles ahead and the approach to overcome them.

## Key Risks

### 1. ACE Anti-Cheat Compatibility
**Risk Level: High**

The ACE (Anti-Cheat Expert) system is the primary technical challenge. While Linux solutions exist through dw-proton, macOS presents unique obstacles:

- **Rosetta 2 Translation Layer**: The x86_64-to-arm64 translation may introduce timing discrepancies or exception handling differences
- **Kernel Driver Simulation**: ACE requires Windows kernel APIs that must be emulated through Wine patches
- **Environment Detection**: ACE actively probes for virtualized or modified environments

**Mitigation**: The project implements two novel Rosetta 2 signal handling fixes and ports dw-proton's kernel API backports specifically for Apple Silicon compatibility.

### 2. Graphics Performance and Compatibility
**Risk Level: Medium-High**

Endfield's default Vulkan renderer has compatibility issues with CrossOver's MoltenVK implementation:

- **Shader Compilation**: DX12 → vkd3d path fails due to DXIL shader compilation errors
- **Swapchain Recreation**: Vulkan mode can black out after FPS/V-Sync changes
- **Memory Pressure**: Unified memory architecture creates RAM constraints on 16GB systems

**Mitigation**: DirectX 11 forced mode with DXMT backend provides stable rendering path with ~50% RAM reduction compared to D3DMetal.

### 3. Build System and Toolchain Dependencies
**Risk Level: Medium**

Building custom Wine requires specific toolchain versions:

- **cx-llvm Unavailability**: The patched CrossOver clang/LLVM bottle is no longer available
- **CrossOver ABI Matching**: Patches must match exact Wine 11.0 ABI of CrossOver 26.3
- **Code Signing Requirements**: Modified binaries require proper re-signing on macOS

**Mitigation**: 64-bit-only Wine build using standard Apple/Homebrew toolchain sidesteps cx-llvm dependency while maintaining compatibility.

### 4. Future Platform Evolution
**Risk Level: Medium**

Apple's platform roadmap threatens long-term viability:

- **Native arm64 Transition**: CrossOver 27 moves to native ARM64, eliminating Rosetta 2 where the int3 hack compiles
- **32-bit Bottle Deprecation**: win32on64 architecture being phased out
- **macOS 28+**: Potential removal of Rosetta 2 entirely

**Mitigation**: Current solution targets x86_64-under-Rosetta configuration; native ARM64 port would require alternative anti-cheat bypass approaches.

## Technical Roadmap

### Phase 1: Foundation (Completed)
- ✅ Custom Wine build infrastructure established
- ✅ Rosetta 2 signal handling fixes implemented
- ✅ dw-proton anti-cheat patches ported
- ✅ CrossOver module swapping mechanism validated

### Phase 2: Core Functionality (Completed)
- ✅ ACE anti-cheat fully bypassed
- ✅ VMProtect/TenProtect protector compatibility restored
- ✅ DirectX 11 rendering path stabilized
- ✅ Game launches to login screen successfully

### Phase 3: Optimization and Polish
- [ ] Performance tuning for 16GB memory configurations
- [ ] Vulkan renderer stability improvements
- [ ] Mod injection support (EFMI/3DMigoto integration)
- [ ] Automated deployment packaging

### Phase 4: Future Compatibility
- [ ] Native ARM64 CrossOver adaptation strategy
- [ ] CrossOver 27+ compatibility validation
- [ ] Alternative anti-cheat approaches for post-Rosetta era

## Implementation Timeline

### Short Term (Next 3 Months)
1. **Mod Support Integration**
   - Implement EFMI mod chain support in patcher tools
   - Validate DirectX 11 proxy loading with 3DMigoto
   - Test with popular cosmetic mods

2. **Performance Optimization**
   - Memory usage profiling on 16GB systems
   - Thermal management recommendations
   - Frame pacing improvements

### Medium Term (3-6 Months)
1. **Vulkan Renderer Stabilization**
   - Patched MoltenVK integration
   - Pipeline cache management automation
   - Swapchain recreation bug fixes

2. **User Experience Improvements**
   - One-click patcher application
   - Automatic GPTK4 integration
   - Comprehensive troubleshooting wizard

### Long Term (6+ Months)
1. **Platform Evolution Readiness**
   - Native ARM64 compatibility research
   - CrossOver 27+ migration path
   - Alternative anti-cheat strategies

## Known Limitations

### Hardware Constraints
- **MacBook Air Incompatible**: No active cooling leads to severe thermal throttling
- **16GB RAM Limitation**: Requires careful memory management and low settings
- **CPU-Bound Performance**: Rosetta 2 translation overhead limits frame rates

### Software Constraints
- **DirectX 11 Required**: Vulkan/DX12 renderers have compatibility issues
- **No NVIDIA DLSS**: Causes black screen under DXMT; use TAAU or FSR3 instead
- **High Resolution Mode Off**: Causes white screen rendering issues

## Success Metrics

| Metric | Target | Current Status |
|--------|--------|----------------|
| Game Launch Success Rate | 100% | ✅ Achieved |
| Login Screen Reach | 100% | ✅ Achieved |
| Average FPS (M4 Pro) | 120 FPS | ✅ Achieved |
| RAM Usage (M4 Pro) | 8-12 GB | ✅ Achieved |
| 16GB Mac Playability | Low-Medium Settings | ✅ Achieved |

## Contributing Factors

### Positive Indicators
- Strong community interest and testing feedback
- Proven Linux compatibility through dw-proton
- Active CodeWeavers relationship for future support
- Apple's continued investment in game porting technology

### Risk Amplifiers
- Anti-cheat updates could break compatibility
- Apple's platform changes may obsolete current approach
- Memory constraints limit high-end gaming experience
- Mod support adds complexity to compatibility layer

## Next Steps

1. **Immediate**: Complete EFMI mod injection integration
2. **Short-term**: Optimize performance on memory-constrained systems
3. **Medium-term**: Develop automated deployment solution
4. **Long-term**: Plan for native ARM64 transition

For detailed technical information, refer to:
- [Installation Guide](installation.md)
- [Performance Documentation](performance.md)
- [Technical Architecture](technical.md)
- [Troubleshooting Guide](troubleshooting.md)