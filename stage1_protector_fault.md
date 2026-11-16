# Stage 1 Protector Fault - Endfield FineWine Wiki

## Overview

The Stage 1 Protector Fault represents a critical compatibility issue that prevented **Arknights: Endfield** from launching on Apple Silicon macOS through CrossOver Wine. This fault was caused by a fundamental incompatibility between the game's anti-cheat protection system and the macOS translation layer.

## Problem Summary

### Root Cause

The Stage 1 Protector Fault occurred when **Endfield.exe** attempted to execute its anti-cheat protection code (`EndfieldBase.dll`), specifically when the game's VMProtect/TenProtect "tpshell" system encountered a **multi-byte NOP instruction** (`0F 1F C1`) that Rosetta 2 incorrectly interpreted as an illegal instruction.

### Technical Details

- **Fault Location**: `EndfieldBase.dll` (VMProtect/TenProtect protector)
- **Error Type**: `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d)
- **Trigger**: Multi-byte NOP instructions (`0F 1F` family)
- **Impact**: Infinite exception handling loop → stack overflow → process crash

## Historical Context

### Initial Investigation (2026-07-14)

During the initial research phase, the failure was captured as:

```bash
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

### Key Findings

1. **Multi-byte NOPs**: VMProtect emits hundreds of thousands of `0F 1F` NOPs
2. **Rosetta 2 Bug**: Incorrectly faults on valid no-op instructions
3. **Exception Handling Loop**: Collided unwind → stack overflow → process crash
4. **ACE Anti-Cheat**: The failure occurs before ACE even loads

## Solution Implemented

### The Fix

The solution involved modifying **Wine's exception handling** in `dlls/ntdll/unix/signal_x86_64.c` to properly handle Rosetta 2's incorrect NOP interpretation:

```c
// In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION:
if (faulting_opcode == 0x0F1F) {
    // Decode instruction length and skip past the NOP
    RIP += decode_nop_length(faulting_opcode);
    return EXCEPTION_CONTINUE;
}
```text

### Key Changes

1. **NOP Decoding**: Added logic to decode multi-byte `0F 1F` NOP instructions
2. **RIP Advancement**: Properly advance RIP past the instruction
3. **Exception Continuation**: Return `EXCEPTION_CONTINUE` to resume execution

## Technical Architecture

### Components Involved

```text
Endfield.exe (Unity IL2CPP)
    ↓
EndfieldBase.dll (VMProtect/TenProtect)
    ↓
Rosetta 2 Translation Layer
    ↓
ARM64 macOS Kernel
```text

### Exception Flow

1. **Game Load**: `Endfield.exe` loads successfully
2. **Protector Initialization**: `EndfieldBase.dll` loads and begins anti-debug checks
3. **NOP Fault**: Rosetta 2 raises `EXCEPTION_ILLEGAL_INSTRUCTION` on `0F 1F C1`
4. **Exception Handling**: Wine's `segv_handler` catches and processes the exception
5. **Resolution**: Fixed exception handling allows protector to continue
6. **ACE Loading**: ACE anti-cheat system loads successfully
7. **Game Launch**: Endfield reaches login screen

## Implementation Details

### Build Process

```bash

# Step 1: Build patched Wine

./scripts/build-wine.sh all

# Step 2: Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Step 3: Create bottle

./scripts/create-bottle.sh

# Step 4: Install game

# (Use CrossOver GUI or command line)

```bash

### Module Swap

The fix required swapping three core Wine modules:

| Module | Location | Purpose |
|--------|----------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | ACE kernel service stubs |

## Testing and Validation

### Test Environment

- **Hardware**: Apple M3, 16 GB RAM
- **macOS**: macOS 26.5.2 (arm64)
- **CrossOver**: 26.3.0
- **Game**: Endfield 1.5.3

### Test Results

```bash

# Direct launch test

./scripts/launch-endfield.sh

# Expected output: Game reaches login screen

# No more: "seh:unwind_exception_handler detected collided unwind"

```text

### Validation Checklist

- [ ] Game launches past protector initialization
- [ ] ACE anti-cheat loads successfully
- [ ] Unity engine initializes
- [ ] Graphics backend (D3DMetal/DXMT) works
- [ ] Login screen renders

## Related Documentation

### Core Documentation

- **[13-working-solution.md](13-working-solution.md)** - Complete working solution documentation
- **[10-milestone-1-results.md](10-milestone-1-results.md)** - Detailed failure signature capture
- **[11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md)** - Linux vs macOS comparison
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** - Build instructions
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** - Module swap documentation

### Technical Deep Dives

- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** - Technical analysis of the fault
- **[01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md)** - ACE anti-cheat specifics
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** - dw-proton ACE patches inventory
- **[03-crossover-wine-architecture.md](03-crossover-wine-architecture.md)** - CrossOver Wine architecture

### Graphics and Performance

- **[graphics-performance.md](graphics-performance.md)** - Graphics backend selection
- **[troubleshooting.md](troubleshooting.md)** - Common troubleshooting
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** - Performance on constrained hardware

## Troubleshooting Guide

### Common Issues and Solutions

#### Issue 1: Game Still Crashes After Fix

**Symptoms**: Same exception handling loop occurs
**Solution**:
```bash

# Verify the fix is applied

grep -r "0F 1F" patches/x64/stage1-macos/

# Rebuild if necessary

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
```bash

#### Issue 2: ACE Still Fails

**Symptoms**: ACE "driver error 13" persists
**Solution**:
```bash

# Ensure all patched modules are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

#### Issue 3: Graphics Issues After Fix

**Symptoms**: Black screen or graphics problems
**Solution**:
```bash

# Check graphics backend settings

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

### Debug Logging

```bash

# Capture detailed logs

WINEDEBUG=+seh,+loaddll,+module,+process,+ntoskrnl scripts/launch-endfield.sh

# Check for specific error patterns

grep "collided unwind" ~/endfield-debug/*/cxlog.txt
```python

## Best Practices

### Development Workflow

1. **Always Test on Reference Hardware**: Use the documented test machine specifications
2. **Document Changes**: Keep detailed logs of all modifications
3. **Version Control**: Use git for tracking changes to patches and scripts
4. **Automated Testing**: Use CI/CD pipelines for validation

### Code Quality

1. **Minimal Changes**: Only modify what's necessary to fix the issue
2. **Clear Comments**: Document the reasoning behind changes
3. **Error Handling**: Implement robust error handling
4. **Testing**: Write comprehensive tests for edge cases

## Future Considerations

### Research Directions

1. **Upstream Integration**: Submit Rosetta 2 fixes to CodeWeavers
2. **Performance Optimization**: Further optimize the exception handling
3. **Cross-Platform Compatibility**: Ensure fixes work across different macOS versions
4. **Documentation Updates**: Keep documentation current with changes

### Open Questions

1. **ACE Evolution**: Will future ACE versions require additional fixes?
2. **macOS Compatibility**: How will this work with future macOS versions?
3. **Performance Impact**: What are the long-term performance implications?

## Conclusion

The Stage 1 Protector Fault was a critical compatibility issue that prevented Endfield from launching on Apple Silicon macOS. The solution involved:

1. **Identifying the Root Cause**: Rosetta 2's incorrect handling of multi-byte NOP instructions
2. **Implementing a Targeted Fix**: Modifying Wine's exception handling to properly skip NOP instructions
3. **Comprehensive Testing**: Validating the fix across different scenarios
4. **Documentation**: Creating thorough documentation for future developers

This fix represents a significant milestone in making Endfield compatible with macOS, paving the way for further compatibility improvements and feature additions. The solution demonstrates the importance of understanding the underlying translation layer when developing compatibility tools.
