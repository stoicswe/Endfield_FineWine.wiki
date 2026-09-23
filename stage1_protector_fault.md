# Stage 1 Protector Fault - Project History

## Executive Summary

**⚠️ Historical Document - Solved**  
This page documents the initial stage of the Endfield FineWine project, which addressed a critical macOS-specific protector fault that prevented Arknights: Endfield from launching. The issue was a VMProtect/TenProtect exception-handling loop in `EndfieldBase.dll` that caused a stack overflow before ACE anti-cheat even loaded.

**Key Finding:** The fault was **not** a kernel-driver wall or missing ntoskrnl function, but a macOS-specific exception-dispatch loop that dw-proton patches alone could not fix.

## What is Stage 1 Protector Fault

### Overview

Stage 1 represents the initial macOS-specific blocker that had to be solved before any dw-proton patches could be effective. This fault occurred in the game's anti-tamper protection layer (`EndfieldBase.dll`) and manifested as a recursive exception handling loop.

### Technical Details

- **Fault Type:** `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault
- **Location:** Constant address `0x6CD268` inside `EndfieldBase.dll+0x4b02d0`
- **Mechanism:** Collided unwind loop → stack overflow → thread death → process restart
- **Impact:** Game launched but crashed before ACE anti-cheat could initialize

## Root Cause Analysis

### The Problem

The EndfieldBase.dll (TenProtect/VMProtect runtime) contains anti-debug and environment detection code that:
1. Probes process information via `NtQueryInformationProcess`
2. Jumps to a constant absolute address `0x6CD268` for exception handling
3. On macOS, this address is unmapped, causing an execute-fault
4. Wine's exception handling resumes the unwind, re-invoking the same handler
5. This creates an infinite loop until stack exhaustion

### Why Linux Works

On Linux Wine, the same address (`0x6CD268`) is mapped and executable, allowing the protector to function correctly and proceed to ACE initialization.

### macOS-Specific Factors

1. **Rosetta 2 Translation:** x86_64→arm64 translation affects exception delivery
2. **Address Space Layout:** Different relocation behavior for `EndfieldBase.dll`
3. **Exception Handling:** Mach exceptions vs. Linux signals
4. **DEP Enforcement:** ProcessExecuteFlags affects execute-fault handling

## Technical Details

### Exception Flow

```c
// In EndfieldBase.dll
jmp 0x6CD268  // Constant address (unmapped on macOS)

// Wine's exception handling
EXCEPTION_ACCESS_VIOLATION (c0000005)
  info[0] = 8  // Execute fault
  rip = 0x6CD268
  rsp = ...

// Unwind handler detects collision
unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 0x6FFFFC5102D0 ... returned 1

// Re-enters same handler → infinite loop
```text

### Key Observations

- **Fault Target:** Constant `0x6CD268` (not relative to module base)
- **Loop Count:** ~273 iterations before stack overflow
- **Thread Behavior:** Single thread at 99-100% CPU during loop
- **Process Impact:** Game process dies, then relaunches (anti-tamper watchdog)
- **ACE Status:** Never reached - fault occurs before ACE initialization

## Reproduction Steps

### Prerequisites

- macOS 15+ (Sequoia tested)
- Apple Silicon (M-series)
- CrossOver 26.2+ (x86_64 build under Rosetta 2)
- Licensed Arknights: Endfield game

### Method 1: Direct Launch

```bash

# Build custom Wine (see docs/installation.md)

./scripts/build-wine.sh all

# Swap into CrossOver

./scripts/swap-into-crossover.sh

# Launch Endfield directly

./scripts/launch-endfield.sh
```bash

### Method 2: Through Launcher

```bash

# Open CrossOver_Endfield_Patch.app

# Select "Arknights Endfield" bottle

# Double-click GRYPHLINK launcher

# Use "Launch with DirectX 11" dropdown

```bash

### Debug Capture

```bash

# Full debug log

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
./scripts/launch-endfield.sh

# Lightweight error log

./scripts/launch-endfield.sh DEBUG=light
```text

## Fix Implementation

### The Solution

The fix involved two key components:

#### 1. Rosetta 2 NOP Handling

**Problem:** Rosetta 2 raises illegal instruction faults on plain `0F 1F` NOPs
**Location:** `dlls/ntdll/unix/signal_x86_64.c`
**Fix:** Added `0F 1F` case to `handle_cet_nop` function

```c
// In signal_x86_64.c
case 0x1F: {
    // Decode multi-byte NOP and advance RIP
    uint8_t *ptr = (uint8_t *)ctx->rip;
    int len = decode_nop_length(ptr);
    ctx->rip += len;
    break;
}
```bash

#### 2. CrossOver Module Swap

**Problem:** Custom Wine needed to run under macOS
**Solution:** Build x86_64 Wine and swap into CrossOver

```bash

# Build patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh
```text

### Complete Patch Set

Applied to CrossOver 26.2's Wine 11.0:

| File | Purpose |
|------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | Rosetta NOP-skip + privileged instruction fix |
| `dlls/kernel32/module.c` | int3-stub KiUser*Dispatcher spoof |
| `dlls/ntdll/unix/sync.c` | NtDelayExecution QPC timing |
| `dlls/ntoskrnl.exe/*` | 17 ntoskrnl.exe em-backports |
| `dlls/win32u/vulkan.c` | Build fix for SONAME_LIBVULKAN |

## Testing and Validation

### Test Environment

- **Hardware:** Apple M3, 16GB unified memory
- **Software:** macOS 26.5.2, CrossOver 26.2.0
- **Game Version:** Endfield 1.5.3 (DirectX 11 mode)

### Validation Results

✅ **Protector Fault:** Fixed - no more `0x6CD268` loop  
✅ **ACE Anti-Cheat:** Fully passes - loads `ACE-Base64.dll`, `ACE-Service64.exe`  
✅ **Unity Engine:** Loads correctly - `unityplayer.dll`, `GameAssembly.dll`  
✅ **Graphics:** Renders via D3DMetal - login screen visible  
✅ **Gameplay:** Reaches account login screen  

### Performance Metrics

- **Memory Usage:** 8.9GB (with other apps open) → 7.7GB (clean)
- **GPU Utilization:** 56% (D3DMetal 3.0), 54-66% (GPTK 4.0b2)
- **Frame Rate:** ~100% CPU usage (Rosetta bottleneck)
- **Stability:** Playable on 16GB Macs with settings adjustments

## Troubleshooting

### Common Issues

#### 1. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Broken bundle signature after manual edits
**Solution:**
```bash

# Re-seal the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### 2. White/Blank Screen

**Cause:** Game defaults to Vulkan/DX12 (unsupported under CrossOver 26.2)
**Solution:** Force DirectX 11
- Use launcher's "Launch with DirectX 11" dropdown
- Or add `-force-d3d11` to launch command

#### 3. Error 1114 - unityplayer.dll missing or corrupt

**Cause:** Graphics DLL conflict
**Solution:** Restore default CrossOver graphics DLLs
```bash

# Restore from stock CrossOver

cp /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll \
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/
```text

#### 4. Memory-Pressure Freeze

**Cause:** Unified memory pressure on 16GB Macs
**Solution:**
- Close other applications before playing
- Lower in-game texture quality settings
- Monitor swap usage: `sysctl vm.swapusage`

### Debug Logging

```bash

# Full CrossOver log

CX_LOG="$HOME/endfield-debug/cxlog.txt" ./scripts/launch-endfield.sh

# Error-only log

./scripts/launch-endfield.sh DEBUG=light

# Check for specific errors

grep -i "error\|fault\|abort" "$HOME/endfield-debug/cxlog.txt"
```bash

## Related Documentation

### Core Implementation

- **[13-working-solution.md](13-working-solution.md)** - Complete working solution
- **[10-milestone-1-results.md](10-milestone-1-results.md)** - Real failure signature capture
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** - Detailed stage 1 analysis

### Build and Setup

- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** - Wine build instructions
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** - Module swap procedure
- **[docs/installation.md](docs/installation.md)** - Complete installation guide

### Graphics and Performance

- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** - Graphics backend details
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** - Performance measurements
- **[graphics-performance.md](graphics-performance.md)** - Graphics optimization guide

### Anti-Cheat and Compatibility

- **[01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md)** - ACE anti-cheat specifics
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** - dw-proton patch inventory
- **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** - Environment detection

## References

### Primary Sources

- **WineHQ Bug 45083** - VMProtect exception recursion on macOS
- **GE-Proton Issue #433** - Endfield launch blocker documentation
- **dw-proton b816be489** - Core anti-cheat patches
- **Etaash-mathamsetty/wine-ntoskrnl** - Kernel function implementations

### Technical Documentation

- **Apple Game Porting Toolkit** - D3DMetal graphics support
- **CodeWeavers CrossOver** - Commercial Wine distribution
- **WineHQ Bug 59411** - Original Endfield ntoskrnl failure

### Community Resources

- **AreWeAntiCheatYet #1905** - ACE compatibility tracking
- **GamingOnLinux** - Endfield on Linux coverage
- **PCGamingWiki** - Anti-cheat and game compatibility

---

**Status:** ✅ **SOLVED** - Endfield launches successfully on Apple Silicon macOS with patched CrossOver Wine, past VMProtect/TenProtect protector and ACE anti-cheat, to the login screen and gameplay.
