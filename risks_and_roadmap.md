# Risks and Roadmap

## Overview

This document outlines the current challenges facing the Endfield_FineWine project and provides a structured roadmap for future development. It serves as a living document that helps prioritize work and manage expectations for contributors and users.

## Current Risks and Blockers

### Critical Risks

#### 1. ACE Anti-Cheat Compatibility
- **Status**: Partially resolved but with residual issues
- **Problem**: ACE-CORE driver still raises `KeBugCheckEx 0x65636154` ("Tace") from a background watchdog thread
- **Impact**: Kernel component is non-functional but gameplay remains unaffected
- **Evidence**: Game reaches login screen successfully, but ACE driver kills itself ~1 second after initialization
- **Open Questions**: What specific check triggers the "Tace" bug check? Is it a deliberate anti-emulator validation?

#### 2. Launcher QtWebEngine Crash
- **Status**: Unresolved
- **Problem**: Gryphline launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes when started from CrossOver's GUI
- **Impact**: Launcher cannot be used via CrossOver's bottle "Start" button
- **Root Cause**: Not a Wine-side crash; appears to be Chromium's internal OOM handling
- **Workaround**: Use direct `wine --cx-app` path instead of GUI launcher

#### 3. Graphics Backend Limitations
- **Status**: Partially functional
- **Problem**: D3DMetal backend has lower performance than DXMT; Vulkan works but has swapchain recreation bugs
- **Impact**: Performance varies significantly by backend choice
- **Evidence**: DXMT achieves ~120 FPS on M4 Pro, D3DMetal achieves ~60 FPS

### Medium-Term Risks

#### 4. Rosetta 2 Timing Sensitivity
- **Status**: Under investigation
- **Problem**: ACE timing checks may be sensitive to Rosetta 2 translation overhead
- **Impact**: Could cause intermittent ACE failures
- **Evidence**: `NtDelayExecution` QPC patch exists but effectiveness under Rosetta 2 is untested

#### 5. Native ARM64 Transition
- **Status**: Strategic concern
- **Problem**: Current fixes are x86_64-specific; future native ARM64 CrossOver builds would lose int3 hack
- **Impact**: Project viability on future macOS versions
- **Evidence**: `#ifdef __x86_64__` guards in dw-proton patches

#### 6. Code Signing and SIP Complications
- **Status**: Resolved for current build
- **Problem**: Custom CrossOver builds require proper code signing and quarantine handling
- **Impact**: Deployment complexity for end users
- **Evidence**: Verified re-signing process works for patched app

### Low-Term Risks

#### 7. Mod Loading Compatibility
- **Status**: Research phase
- **Problem**: 3DMigoto/EFMI mod injection may not work due to DLL load order issues
- **Impact**: Users cannot use character models and other mods
- **Evidence**: XXMI issue #51 shows "d3d11.dll is missing expected entry point" on macOS

## Implementation Roadmap

### Phase 1: Foundation (Completed)

#### ✅ Anti-Cheat Core
- **Rosetta 2 Bug Fixes**: Two signal handling fixes in `signal_x86_64.c`
  - NOP skip for multi-byte `0F 1F` instructions
  - Privileged instruction classification for `mov cr3`
- **ACE Kernel Backports**: 17 `ntoskrnl.exe` functions from dw-proton
- **Dispatcher Spoof**: `KiUser*Dispatcher` int3 hack in `kernel32.dll`
- **Timing Fix**: `NtDelayExecution` via QPC in `ntdll.so`

#### ✅ Build and Deployment Infrastructure
- Custom Wine build scripts (`scripts/build-wine.sh`)
- Module swap automation (`scripts/swap-into-crossover.sh`)
- Bottle creation and game installation (`scripts/create-bottle.sh`)
- Launcher script (`scripts/launch-endfield.sh`)

### Phase 2: Graphics and Performance (In Progress)

#### ✅ Graphics Backend Support
- D3DMetal with GPTK4 optional upgrade
- DXMT backend (recommended for performance)
- Vulkan support via patched MoltenVK
- DLSS/MetalFX integration

#### ✅ Performance Optimization
- Memory usage reduction (50% improvement with DXMT)
- Frame rate caps and quality settings
- 16 GB Mac support documentation
- Thermal management guidance

### Phase 3: Modding Support (Research Phase)

#### 🔄 Current Status: Investigation
- XXMI/EFMI mod loading compatibility
- DLL load order resolution
- Backend-specific hooking challenges

#### Planned Work
- Implement `[System] proxy_d3d11` chain support
- Add mod chain configuration to patcher tools
- Test with 3DMigoto/EFMI mod packs

### Phase 4: Future Enhancements (Planning)

#### 🚀 High-Priority Items

##### 1. ACE-CORE Full Integration
- Implement `ace-core/0003` (DriverInit return address fix)
- Add `ace-core/0007` (lsass.exe stub and startup)
- Complete remaining `ace-core` patches (0004-0018)
- Test on hardware to verify bug check elimination

##### 2. Native ARM64 Compatibility
- Port x86_64-specific fixes to ARM64
- Develop Rosetta-independent solutions
- Plan for CrossOver 27+ native builds

##### 3. Enhanced Mod Support
- Full EFMI/XXMI integration
- Backend-agnostic mod loading
- Performance profiling with mods active

#### 🔄 Medium-Priority Items

##### 1. Documentation and Testing
- Complete troubleshooting guide
- Add performance measurement tools
- Document known issues and workarounds

##### 2. Build System Improvements
- Better dependency management
- Cross-platform build scripts
- Automated testing integration

## Known Issues and Open Questions

### Critical Open Questions

#### 1. ACE-CORE "Tace" Bug Check
- **What triggers it?** Kernel-image integrity check, missing callback, or something else?
- **Can it be satisfied?** Current evidence suggests it's a deliberate watchdog timeout
- **Impact**: Kernel component non-functional but gameplay unaffected

#### 2. Mod Loading Architecture
- **Does XXMI's `[System] proxy_d3d11` work on macOS?** (Verify with experiment L3)
- **Which backend supports hooking?** DXMT appears most promising based on ReShade reports
- **Can we avoid injection race conditions?** External loader approach vs. timing mitigations

### Technical Debt

#### 1. Wine Version Compatibility
- Current build targets Wine 11.0 (CrossOver 26.3)
- Future compatibility with Wine 11.6+ features needed
- ARM64 transition planning required

#### 2. Documentation Gaps
- Some implementation details not fully documented
- User-facing guides need completion
- Technical architecture documentation incomplete

## Priority Matrix

| Priority | Item | Status | Estimated Effort | Dependencies |
|----------|------|--------|----------------|--------------|
| **P0** | ACE-CORE full integration | In progress | 2-3 weeks | Hardware testing |
| **P1** | Mod loading support | Research | 4-6 weeks | Backend selection |
| **P2** | ARM64 compatibility | Planning | 8-12 weeks | Native CrossOver build |
| **P3** | Performance optimization | Complete | 1-2 weeks | Existing work |
| **P4** | Documentation updates | In progress | 3-4 weeks | Existing work |

## Risk Mitigation Strategies

### 1. ACE-CORE Issues
- **Current**: Accept cosmetic kernel failure, gameplay unaffected
- **Future**: Complete patch set and hardware test
- **Contingency**: Document workaround for users

### 2. Mod Loading
- **Current**: Research and experiment phase
- **Future**: Implement chain support if needed
- **Contingency**: Provide clear workaround instructions

### 3. Platform Transition
- **Current**: Maintain x86_64 build for compatibility
- **Future**: Parallel ARM64 development
- **Contingency**: Version detection and feature gating

## Success Metrics

### Technical Success
- ✅ Game launches past ACE anti-cheat
- ✅ Graphics rendering works (DXMT preferred)
- ✅ Performance meets targets (120 FPS on M4 Pro)
- ✅ Memory usage within acceptable limits
- ✅ Mod loading works (when implemented)

### Community Success
- ✅ Clear documentation for users
- ✅ Working troubleshooting guides
- ✅ Active issue resolution process
- ✅ Community contribution guidelines

## Next Steps

### Immediate (Next 2 Weeks)
1. Complete ACE-CORE patch integration
2. Finalize mod chain implementation
3. Update documentation with current status
4. Test on additional hardware configurations

### Short-term (Next 1-2 Months)
1. ARM64 compatibility planning
2. Performance optimization documentation
3. User-facing troubleshooting guide completion
4. Community contribution process refinement

### Long-term (Next 3-6 Months)
1. Full mod loading support
2. Native ARM64 build support
3. Comprehensive testing suite
4. Documentation site generation

## Conclusion

The Endfield_FineWine project has successfully overcome the initial anti-cheat blocker and achieved playable performance on Apple Silicon. Current work focuses on enhancing the experience through mod support, ARM64 compatibility, and completing the ACE-CORE integration. The roadmap balances immediate user needs with long-term platform sustainability.

The project's strength lies in its pragmatic approach: solving the core problem (ACE compatibility) while maintaining compatibility with existing CrossOver infrastructure and providing clear paths for future enhancements.