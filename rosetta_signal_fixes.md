# Rosetta Signal Fixes — How It Works

## Overview

The Rosetta Signal Fixes represent two critical discoveries in the Endfield_FineWine project that enable Arknights: Endfield to run on Apple Silicon macOS through CrossOver Wine. These fixes address fundamental incompatibilities between Rosetta 2's exception handling and the game's anti-cheat/protector systems.

**Key Insight:** The game fails with a "collided unwind" stack overflow before ACE even loads, making these fixes the *first* barrier to overcome.

## The Two Novel Rosetta 2 Bug Fixes

### Bug 1: Multi-byte NOP Fault Handling

**Problem:** VMProtect emits hundreds of thousands of multi-byte `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and resulting in an infinite SEH recursive fault loop.

**Root Cause:** VMProtect's exception handler jumps to `0x6CD268` (unmapped on macOS) expecting a valid instruction, but Rosetta 2 delivers an illegal instruction instead of the expected `EXCEPTION_PRIV_INSTRUCTION`.

**Solution:** In `dlls/ntdll/unix/signal_x86_64.c`, the `handle_cet_nop` function was extended to decode multi-byte NOP instruction lengths (mod/rm, SIB byte, and displacement) and advance RIP past the instruction.

**Impact:** VMProtect executes smoothly without crashing, allowing ACE to fully load.

### Bug 2: Privileged Instruction Classification

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with "driver error 13".

**Solution:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Impact:** ACE's anti-VM check passes completely, allowing the kernel driver to initialize properly.

## Implementation Details

### File Location

The fixes are implemented in:
```text
dlls/ntdll/unix/signal_x86_64.c
```text

### Code Changes

**For Bug 1 (NOP handling):**
```c
// Extended handle_cet_nop to handle 0F 1F multi-byte NOPs
case 0x1F:
{
    // Decode instruction length (mod/rm, SIB byte, displacement)
    // Advance RIP past the instruction
    RIP += decode_multi_byte_nop_length(instruction_bytes);
    return EXCEPTION_CONTINUE;
}
```text

**For Bug 2 (privileged instruction classification):**
```c
// Before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (is_privileged_instr(faulting_opcode)) {
    return EXCEPTION_PRIV_INSTRUCTION; // Match Linux behavior
}
```text

### Build Integration

These fixes are part of the larger Endfield_FineWine patch suite:

1. **Minimal Wine build:** Only three core modules are swapped into CrossOver:
  - `ntdll.so` (Rosetta fixes + NtDelayExecution QPC timing)
  - `kernel32.dll` (KiUser*Dispatcher int3 spoof)
  - `ntoskrnl.exe` (17 ACE kernel service stubs)

2. **Module swap:** The build scripts (`swap-into-crossover.sh`) replace these three modules in a CrossOver copy, preserving all other CodeWeavers components.

3. **Code signing:** The patched app is re-sealed with an ad-hoc signature to maintain integrity.

## Technical Architecture

### How It Fits Into the Endfield Solution

```text
Endfield.exe (Unity IL2CPP, 64-bit)
       │
       ▼
EndfieldBase.dll (VMProtect/TenProtect armor)
       │
       ├─ Rosetta Fix 1: 0F 1F multi-byte NOP skip
       │
       ├─ ACE Anti-Cheat (ACE-BASE.sys)
       │      ├─ Rosetta Fix 2: mov cr3 privileged instruction classification
       │      ├─ ntoskrnl.exe 17 backported functions
       │      └─ NtDelayExecution via QPC timing
       │
       └─ KiUser*Dispatcher int3 spoof (kernel32.dll)
```javascript

### Dependency Chain

1. **Rosetta 2 → x86_64 translation:** Every x86_64 instruction block is translated to ARM64 at runtime
2. **VMProtect → ACE:** The protector armor passes through to ACE anti-cheat
3. **ACE → Kernel:** ACE requires kernel services that Wine lacks
4. **Graphics:** DirectX 11 → D3DMetal → Metal Framework

## Testing and Verification

### Hardware Requirements

- **Apple Silicon:** M-series Mac (M1, M2, M3, M4 Pro)
- **macOS:** 15 (Sequoia) or newer
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver:** 26.3 (licensed)

### Build Process

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # swap modules + re-seal

# 3. Create the bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Verification Commands

```bash

# Verify the patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check for the three patched modules

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
```text

## Related Documentation

### Core Implementation Documentation

- **[13-working-solution.md](13-working-solution.md)** - The complete working solution with all patches
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** - Detailed analysis of the VMProtect fault
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** - The dw-proton ACE patches inventory
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** - Building CrossOver's Wine from source
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** - Swapping modules into CrossOver

### Graphics and Performance

- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** - Graphics backend overview
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** - Performance on 16 GB Macs
- **[graphics-performance.md](graphics-performance.md)** - Graphics & performance documentation

### Troubleshooting

- **[troubleshooting.md](troubleshooting.md)** - Common failures and fixes
- **[15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)** - Launcher crash investigation

## Integration with Other Components

### Anti-Cheat Suite

The Rosetta fixes are part of a larger anti-cheat compatibility suite:

1. **Stage 1:** VMProtect/TenProtect exception handling (Rosetta fixes)
2. **Stage 2:** ACE kernel driver compatibility (ntoskrnl.exe backports)
3. **Stage 3:** Graphics translation (D3DMetal/DXMT)

### Build Scripts

All build and deployment steps are automated:

- **`scripts/build-wine.sh`** - Complete Wine build process
- **`scripts/swap-into-crossover.sh`** - Module swap and code signing
- **`scripts/create-bottle.sh`** - Bottle creation and game installation

## Future Considerations

### Native ARM64 CrossOver

The Rosetta fixes are x86_64-specific (`#ifdef __x86_64__`). A future native ARM64 CrossOver build would need:

1. **New int3 spoof:** ARM64 equivalent of the KiUser*Dispatcher int3 spoof
2. **Updated ACE patches:** ARM64-specific kernel service stubs
3. **Rosetta-independent fixes:** The NOP and privileged instruction fixes would need to be reimplemented for ARM64

### Upstream Contributions

These fixes should be upstreamed to:

1. **CodeWeavers:** Report as Bug 45083 (Rosetta signal handling fixes)
2. **WineHQ:** Upstream the Rosetta fixes into Wine's x86_64 Unix signal handling
3. **ACE project:** Coordinate with ACE developers for kernel driver compatibility

## Summary

The Rosetta Signal Fixes are two critical discoveries that enable Endfield to run on Apple Silicon:

1. **Bug 1:** Skip multi-byte `0F 1F` NOP instructions that Rosetta 2 faults on
2. **Bug 2:** Correctly classify privileged instructions (`mov cr3`) under Rosetta 2

These fixes are part of a larger compatibility suite that includes:
- ACE anti-cheat patches (17 kernel functions, int3 spoof, QPC timing)
- Graphics translation (D3DMetal/DXMT)
- Module swapping into CrossOver

The fixes are minimal, focused, and solve the exact problems preventing the game from launching. They represent a significant engineering achievement in macOS compatibility for anti-cheat games.
