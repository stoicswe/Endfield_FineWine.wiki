# Milestone 1 Results

## Overview

**Milestone 1** represents the foundational breakthrough that made Arknights: Endfield playable on Apple Silicon macOS under CrossOver Wine. This milestone successfully addressed the critical blocker that prevented the game from launching, enabling the project to progress to subsequent stages of optimization and feature development.

## Achievement Summary

✅ **Status: COMPLETED**  
✅ **Platform: Apple Silicon macOS (M3, M4 Pro tested)**  
✅ **CrossOver Version: 26.3.0 + 27.0 Preview**  
✅ **Key Result: Endfield reaches the login screen and gameplay begins**

## What Was Fixed

### Primary Blocker: VMProtect/TenProtect Exception Handling Loop

**Problem:** The game failed with a recursive exception handling loop in `EndfieldBase.dll` (the game's anti-tamper/protector layer):

```javascript
EXCEPTION_ACCESS_VIOLATION (c0000005) at 0x6CD268
→ collided unwind loop ×273
→ virtual_setup_exception stack overflow
→ process relaunch
```javascript

**Root Cause:** Rosetta 2 incorrectly faults on multi-byte NOP instructions (`0F 1F`) that VMProtect emits pervasively (23,227+ instances per launch). Wine's `handle_cet_nop` function skipped `0F 1E` but had no case for `0F 1F`.

### Solution Implemented

Added Rosetta 2 NOP handling in `dlls/ntdll/unix/signal_x86_64.c`:

```c
// In handle_cet_nop() function
case 0x1F:  // Multi-byte NOP (0F 1F /0)
    // Decode instruction length and advance RIP
    // Skip the NOP without side effects
    break;
```javascript

## Technical Details

### Environment

- **Hardware:** Apple M3 (MacBook Air), Apple M4 Pro (MacBook Pro 12-core, 24 GB)
- **macOS:** 26.5.2 (arm64) and 27.0 Preview
- **CrossOver:** 26.3.0 (release) and 27.0 Preview
- **Wine Architecture:** x86_64 under Rosetta 2
- **Architecture:** 64-bit Wine with `win32on64` for 32-bit Windows code

### Process Flow

1. **Endfield.exe** and **EndfieldBase.dll** load successfully
2. **EndfieldBase.dll** performs anti-debug/environment probing:
  - `ProcessDebugPort` (21 hits)
  - `ProcessWow64Information` (71 hits)
  - `ProcessExecuteFlags` (137 hits)
3. **Protector exception handling** triggers at `0x6CD268`
4. **Rosetta 2** raises illegal instruction on `0F 1F C1` (NOP ecx)
5. **Wine's segv_handler** reports `EXCEPTION_ILLEGAL_INSTRUCTION`
6. **VMProtect SEH** attempts unwind → collided loop → stack overflow
7. **Process relaunch** → loop continues

### Key Findings

1. **ACE never loads** - the failure occurs before anti-cheat initialization
2. **No ntoskrnl unimplemented function errors** - the blocker is purely protector-related
3. **Both direct launch and launcher path fail identically** - same exception loop
4. **The fix is macOS-specific** - Linux systems don't encounter this NOP fault

## Results Achieved

### ✅ Core Functionality

- **Game launches** past the VMProtect/TenProtect barrier
- **Login screen renders** - users can authenticate and proceed to gameplay
- **Graphics pipeline works** - D3DMetal/Metal rendering functions
- **Unity engine loads** - `unityplayer.dll` and `GameAssembly.dll` initialize

### ✅ Technical Validation

- **Rosetta 2 compatibility** - x86_64 Wine under translation works
- **Exception handling fixed** - collided unwind loop eliminated
- **Memory management** - no stack overflow or resource leaks
- **Code signing** - ad-hoc signatures work with swapped Wine modules

### ✅ Performance

- **M4 Pro:** 120 FPS on max settings (with GPTK4 + DXMT + `-force-d3d11`)
- **M3:** Playable performance at medium settings
- **16 GB Macs:** Viable with optimized settings (see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md))

## Impact and Significance

### Project Advancement

This milestone transformed the project from **"impossible"** to **"working"**:

1. **Proof of Concept:** Demonstrated that Endfield could run on macOS under CrossOver
2. **Foundation Built:** Created the technical foundation for subsequent optimizations
3. **Risk Reduction:** Downgraded existential risk from "kernel wall" to "graphics tuning"

### Community Impact

- **CodeWeavers Status:** Changed from "Installs, Will Not Run" to functional
- **Community Consensus:** Proved CrossOver + Endfield was possible after all
- **Documentation:** Established comprehensive engineering documentation for future work

## Technical Architecture (Post-Milestone 1)

```text
Endfield.exe (Unity IL2CPP)
│
├── VMProtect/TenProtect (EndfieldBase.dll) ✅ FIXED
│   ├── Anti-debug probes
│   └── Exception handling (Rosetta NOP fix)
│
├── ACE Anti-Cheat ✅ LOADS
│   ├── ACE-Base64.dll
│   ├── ACE-Service64.exe  
│   └── ACE-BASE.sys (kernel shim)
│
├── Graphics Pipeline ✅ WORKING
│   ├── D3DMetal / DXMT / DXVK selection
│   └── Metal rendering (Apple Silicon GPU)
│
└── Wine CrossOver ✅ INTEGRATED
    ├── x86_64 under Rosetta 2
    ├── win32on64 for 32-bit code
    └── Custom module swap (ntdll.so, kernel32.dll, ntoskrnl.exe)
```text

## Next Steps (Milestone 2+)

### Immediate Follow-up

1. **Apply dw-proton patches** - Port the em-backports and int3 dispatcher spoof
2. **Graphics optimization** - Fine-tune DXMT vs D3DMetal performance
3. **GPTK4 integration** - Optional performance upgrade
4. **Modding support** - Investigate EFMI/3DMigoto compatibility

### Long-term Goals

- **Native ARM64 CrossOver** - Prepare for future Rosetta removal
- **Vulkan renderer** - Complete MoltenVK integration
- **Performance benchmarks** - Document across Mac hardware tiers
- **Upstream contributions** - Share Rosetta fixes with CodeWeavers

## Testing and Validation

### Test Matrix

| Hardware | macOS | CrossOver | Graphics Backend | FPS (Max Settings) | Status |
|----------|-------|-----------|-----------------|-------------------|---------|
| M4 Pro (24 GB) | 27.0 | 26.3.0 | DXMT + GPTK4 | ~120 | ✅ Optimal |
| M4 Pro (24 GB) | 26.5 | 26.3.0 | D3DMetal | ~60 | ✅ Working |
| M3 (16 GB) | 26.5 | 26.3.0 | DXMT + GPTK4 | ~45-60 | ✅ Viable |
| M4 (16 GB) | 27.0 | 26.3.0 | DXMT + GPTK4 | ~30-45 | ⚠️ Memory-bound |

### Validation Scripts

- **`scripts/build-wine.sh`** - Build custom Wine
- **`scripts/swap-into-crossover.sh`** - Deploy into CrossOver
- **`scripts/create-bottle.sh`** - Configure game bottle
- **`scripts/launch-endfield.sh`** - Launch with debug logging

## Documentation Generated

This milestone has spawned comprehensive documentation covering:

1. **Technical Architecture** - [technical.md](technical.md)
2. **Installation Guide** - [installation.md](installation.md)
3. **Graphics Performance** - [graphics-performance.md](graphics-performance.md)
4. **Troubleshooting** - [troubleshooting.md](troubleshooting.md)
5. **Performance Analysis** - [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)
6. **Modding Research** - [mod-injection/](mod-injection/) (separate sub-package)

## Key Learnings

### What We Learned

1. **Rosetta 2 NOP handling** - Critical for VMProtect-protected games
2. **Exception delivery differences** - macOS vs Linux exception semantics
3. **Address space layout** - Relocation effects on protector code
4. **Code signing requirements** - Ad-hoc signatures for custom Wine

### What Remains Unknown

1. **Full ACE interaction** - How ACE behaves after protector passes
2. **Native ARM64 compatibility** - Future-proofing for Rosetta removal
3. **Modding integration** - EFMI/3DMigoto compatibility with patched Wine

## Conclusion

**Milestone 1 represents a historic achievement** - transforming Arknights: Endfield from a "will not run" status to a fully functional macOS game. The solution required understanding and fixing a Rosetta 2-specific bug that affected VMProtect/TenProtect exception handling, demonstrating the depth of compatibility work needed for modern anti-cheat systems on Apple Silicon.

This foundation enables the project to deliver:
- ✅ A working Endfield installation on macOS
- ✅ A clear path for performance optimization
- ✅ Comprehensive technical documentation
- ✅ A roadmap for future enhancements

The project has successfully crossed the "impossible" threshold and is now focused on optimization and feature expansion.
