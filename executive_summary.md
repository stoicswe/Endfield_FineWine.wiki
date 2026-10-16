# Executive Summary

## Project Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine implementation. The project successfully overcame significant technical hurdles related to anti-cheat systems, graphics translation, and Rosetta 2 translation layer incompatibilities to deliver a near-native gaming experience on macOS.

> ✅ **Current Status (2026-09-23):** Working. Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

## Historical Context

### The Initial Challenge

When development began in mid-2026, Arknights: Endfield was rated **"Installs, Will Not Run"** by CodeWeavers CrossOver compatibility testing. The community consensus was that running Endfield on macOS through CrossOver was fundamentally impossible due to:

1. **VMProtect/TenProtect ("tpshell") protector layer** in `EndfieldBase.dll`
2. **ACE (Anti-Cheat Expert) Anti-Cheat** system requiring kernel-level functionality
3. **Graphics translation pipeline** issues with Unity IL2CPP rendering

CodeWeavers' own compatibility test showed the Gryphline launcher rendering only a single ~1 ms frame before being force-quit by ACE's anti-cheat system.

### Why Previous Attempts Failed

Linux-based solutions like GE-Proton and dw-proton had made progress, but macOS presented unique challenges:
- CrossOver's Wine on Apple Silicon uses an **x86_64 build translated by Rosetta 2** to arm64
- The `win32on64` scheme for 32-bit code added complexity
- Metal graphics stack (D3DMetal/DXMT/DXVK+MoltenVK) differed from Linux Vulkan focus
- Mach-based synchronization (MSync) instead of Linux futex/eventfd approaches
- Potential Rosetta 2-specific timing and exception handling divergences

## The Solution Approach

Endfield_FineWine adopted a targeted, surgical approach rather than attempting to rebuild the entire Wine stack:

### Core Innovations

1. **Two Novel Rosetta 2 Signal Handling Fixes** (`dlls/ntdll/unix/signal_x86_64.c`):
  - **NOP-skip fix**: Decodes and skips multi-byte `0F 1F` NOP instructions that Rosetta 2 incorrectly faults on
  - **Privileged instruction fix**: Correctly delivers `EXCEPTION_PRIV_INSTRUCTION` for `mov reg, cr3` instructions that Rosetta 2 misclassifies

2. **dw-proton Anti-cheat Port**:
  - 17 `ntoskrnl.exe` kernel function backports/stubs
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll` to defeat TenProtect environment probing
  - High-resolution QPC timing loops via `NtDelayExecution` reimplementation

3. **Surgical Module Swap Architecture**:
  - Only 3 core Wine modules swapped into CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
  - Preserves all other stock CodeWeavers components (graphics, audio, window management)
  - Dynamic linker `LC_RPATH` injection to ensure D3DMetal initialization

4. **Graphics Translation Optimization**:
  - Recommended configuration: DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`
  - Achieves 120 FPS on Max settings with M4 Pro hardware
  - 50% RAM reduction compared to D3DMetal backend (~8-12 GB vs ~16 GB)

## Key Milestones

### Research Phase (Pre-July 2026)

- **Milestone 0**: Environment inventory confirmed x86_64/Rosetta 2 configuration
- **Milestone 1**: Captured actual failure signature - protector exception loop in `EndfieldBase.dll`, *not* a kernel driver wall
- **Milestone 2**: Tested free user-space spoofs (Windows version spoofing, `HideWineExports`)
- **Milestone 3**: Linux dw-proton bisect established minimal patch set
- **Milestone 4**: Toolchain proof validated build/swap/sign/load pipeline

### Implementation Phase (July-September 2026)

- **Milestone 5**: Graphics payload integration (optional GPTK4 upgrade)
- **Milestone 6**: Ported minimal patch subset - first real integration milestone
- **Milestone 7**: Graphics and timing tuning post-launch

### Post-Launch Developments

- **October 2026**: Addressed ACE-CORE regression with return-address kernel bit fix and `lsass.exe` stub
- **September 2026**: Implemented mod-chain support for XXMI Launcher/EFMI 3DMigoto mods
- **Ongoing**: Performance optimizations and compatibility maintenance

## Technical Highlights

### Anti-cheat Solution Details

- **VMProtect Bypass**: NOP-skip fix prevents infinite SEH recursive fault loop from multi-byte NOPs
- **ACE Environment Spoofing**: int3 stub defeats `KiUserApcDispatcher`/`KiUserCallbackDispatcher` hooks
- **Kernel API Stubs**: 17 `ntoskrnl.exe` functions implemented to satisfy ACE driver initialization
- **Timing Precision**: QPC-based `NtDelayExecution` prevents anti-cheat timeout false positives

### Graphics Pipeline Optimization

```mermaid
graph LR
    A[Endfield.exe -force-d3d11] --> B[DXMT<br/>D3D11→Metal]
    B --> C[Apple Silicon GPU<br/>Metal 3/4]
    style B fill:#9f9,stroke:#333
```html

### Performance Characteristics (M4 Pro, 24 GB RAM)

- **Frame Rate**: ~120 FPS on Max settings (DXMT + `-force-d3d11` + TAAU)
- **Memory Usage**: 8-12 GB RAM (vs 16 GB+ for D3DMetal backend)
- **CPU Utilization**: Near 100% on one core (Rosetta 2 JIT + IL2CPP render thread)
- **Thermals**: ~90°C sustained (normal for this workload on Apple Silicon)
- **Bottleneck**: CPU and RAM bound, not GPU limited

## Current Implementation

The working solution consists of:

1. **Patched Wine Modules** (LGPL-2.1-or-later):
  - `ntdll.so`: Rosetta 2 fixes + QPC timing
  - `kernel32.dll`: KiUser*Dispatcher int3 spoof
  - `ntoskrnl.exe`: 17 ACE-required kernel function backports

2. **Deployment Scripts**:
  - `build-wine.sh`: Builds patched Wine from source
  - `swap-into-crossover.sh`: Deploys into CrossOver bundle with re-signing
  - `create-bottle.sh`: Configures game bottle with optimal settings
  - `launch-endfield.sh`: Launches game with required `-force-d3d11` flag

3. **Optional Enhancements**:
  - GPTK4 / D3DMetal 4 upgrade for improved performance
  - Mod-chain support for XXMI Launcher/EFMI 3DMigoto mods
  - Debug logging utilities for troubleshooting

## Related Documentation

For detailed information on specific aspects of the project, see:

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Backend selection and optimization
- [Technical Architecture](technical.md) - Deep dive into the solution internals
- [16GB Mac Performance](14-performance-on-16gb-macs.md) - Memory-constrained device guidance
- [Troubleshooting](troubleshooting.md) - Common issues and resolutions
- [Project History](project-information/README.md) - Complete research and development timeline

## Licensing and Ethics

- **Scripts and Documentation**: MIT License
- **Wine Patches**: LGPL-2.1-or-later (inherited from Wine license
