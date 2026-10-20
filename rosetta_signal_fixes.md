# Rosetta Signal Fixes — How It Works

## Overview

The Rosetta Signal Fixes represent two critical discoveries that enabled **Arknights: Endfield** to run on Apple Silicon macOS under CrossOver Wine. These fixes address fundamental incompatibilities between Rosetta 2's exception handling and the game's anti-cheat/protector systems.

## The Core Problem

Endfield relies on two distinct protection layers that interact with Wine\'s exception handling in ways Rosetta 2 mishandled:

1. **VMProtect/TenProtect "tpshell"** (`EndfieldBase.dll`) — Anti-tamper protection that emits multi-byte NOP instructions
2. **ACE Anti-Cheat** (`ACE-BASE.sys`) — Kernel driver that performs privileged instruction checks for anti-VM detection

Both systems depend on precise exception handling that Rosetta 2 incorrectly implemented, causing the game to crash before ACE even loaded.

## The Two Novel Discoveries

### 1. Multi-Byte NOP Exception Handling

**Problem:** VMProtect emits hundreds of thousands of `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions. Under Rosetta 2, certain forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine\'s SEH exception handling and causing infinite recursive faults.

**Technical Details:**
- **Instruction pattern:** `0F 1F` followed by ModR/M byte and optional displacement
- **Failure mode:** `EXCEPTION_ILLEGAL_INSTRUCTION` instead of proper instruction skip
- **Impact:** Stack overflow after ~273 nested exceptions, game relaunch loop

**Fix:** Enhanced `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c` to decode and skip multi-byte NOPs:

```c
// In handle_cet_nop() function
if (opcode == 0x0F) {
    uint8_t next_byte = fetch_instruction_byte(rip);
    if (next_byte == 0x1F) {
        // Decode multi-byte NOP length
        uint32_t nop_length = decode_nop_length(rip + 2);
        // Skip the entire NOP instruction
        RIP += nop_length;
        continue; // Skip to next instruction
    }
}
```text

**Result:** VMProtect executes smoothly without crashing, allowing ACE to load properly.

### 2. Privileged Instruction Classification

**Problem:** The ACE kernel driver reads `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with "driver error 13."

**Technical Details:**
- **Instruction:** `mov rbx, cr3` (privileged control register access)
- **Linux behavior:** `#GP` → `EXCEPTION_PRIV_INSTRUCTION` (ACE accepts)
- **Rosetta 2 behavior:** Invalid opcode → `EXCEPTION_ILLEGAL_INSTRUCTION` (ACE rejects)
- **Impact:** ACE initialization fails, game cannot launch

**Fix:** Enhanced `segv_handler` to inspect faulting opcodes and deliver correct exception types:

```c
// In segv_handler() function
if (is_privileged_instr(faulting_opcode)) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION, ...);
} else {
    // Default to EXCEPTION_ILLEGAL_INSTRUCTION
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, ...);
}
```text

**Result:** ACE's anti-VM check passes completely, matching Linux behavior.

## Implementation Details

### Source Files Modified

The fixes are implemented in `dlls/ntdll/unix/signal_x86_64.c` within the CrossOver Wine build:

```bash

# File: dlls/ntdll/unix/signal_x86_64.c

# Modified functions: segv_handler, handle_cet_nop

# Added: is_privileged_instr() helper

```javascript

### Build Integration

The fixes are applied as part of the FineWine patch set:

```bash

# In scripts/build-wine.sh

./scripts/build-wine.sh all  # Applies all patches including stage1-macos
```bash

### Module Swapping

The patched Wine modules are deployed into CrossOver:

```bash

# In scripts/swap-into-crossover.sh

./scripts/swap-into-crossover.sh  # Swaps ntdll.so, kernel32.dll, ntoskrnl.exe
```bash

## Technical Architecture

### Exception Handling Flow

```text
Endfield.exe
    ↓ (VMProtect emits 0F 1F NOPs)
EndfieldBase.dll
    ↓ (Rosetta raises EXC_BAD_INSTRUCTION)
segv_handler (Wine)
    ↓ (handle_cet_nop: skip NOP length)
RIP advanced past NOP
    ↓
ACE initialization proceeds
    ↓ (ACE reads CR3 via mov rbx, cr3)
segv_handler (Wine)
    ↓ (is_privileged_instr: true)
EXCEPTION_PRIV_INSTRUCTION delivered
    ↓
ACE anti-VM check passes
    ↓
Game launches successfully
```bash

### Code Signing and Deployment

The patched modules require proper code signing for macOS:

```bash

# Re-sign the outer bundle

codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app

# Verify signature

codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```text

## Impact and Significance

### For Endfield Specifically

- **Before:** Game crashed with stack overflow before ACE could load
- **After:** Game launches past ACE, reaches login screen
- **Performance:** No measurable impact on gameplay performance

### For the Broader Community

These fixes address **general CrossOver-on-Apple-Silicon bugs** that affect any VMProtect/TenProtect-protected game:

- **WineHQ Bug 45083:** Rosetta VMProtect problem (referenced throughout documentation)
- **General Rosetta 2 compatibility:** Improves exception handling for x86_64 Wine under Rosetta 2
- **Future-proofing:** Makes Endfield a reference implementation for other protected games

## Testing and Validation

### Test Environment

- **Hardware:** Apple M4 Pro (24 GB), macOS 27.0, CrossOver 26.3
- **Alternative:** Apple M3 (16 GB), macOS 26.5, CrossOver 26.2
- **Validation:** Game reaches login screen, ACE loads successfully

### Test Coverage

```bash

# Debug logging for verification

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh scripts/launch-endfield.sh

# Expected log output

# - No "EXCEPTION_ILLEGAL_INSTRUCTION" from EndfieldBase.dll

# - No "driver error 13" from ACE

# - "using d3dmetal as the graphics backend" (or DXMT)

```text

## Related Documentation

### Core Implementation

- **[13-working-solution.md](13-working-solution.md)** — Complete working solution documentation
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** — Detailed investigation of the protector fault
- **[10-milestone-1-results.md](10-milestone-1-results.md)** — Actual failure signature captured

### ACE Anti-Cheat

- **[01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md)** — ACE architecture and Endfield specifics
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** — dw-proton ACE patches inventory
- **[14-ace-core-regression.md](14-ace-core-regression.md)** — ACE-CORE regression fix

### CrossOver Architecture

- **[03-crossover-wine-architecture.md](03-crossover-wine-architecture.md)** — CrossOver Wine architecture
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** — Building CrossOver Wine from source
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** — Swapping modules into CrossOver

### Graphics and Performance

- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** — Graphics and GPTK overview
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Performance on 16 GB Macs
- **[graphics-performance.md](graphics-performance.md)** — Hardware specs & real-world performance

## Future Considerations

### Upstream Integration

These fixes should be upstreamed to CodeWeavers as they represent general Rosetta 2 compatibility issues:

- **Bug 45083:** "Rosetta VMProtect problem" reference
- **Impact:** Benefits all VMProtect/TenProtect-protected games on Apple Silicon
- **Maintenance:** Requires ongoing testing with new macOS versions

### Native ARM64 Transition

With CrossOver moving toward native ARM64 builds (macOS 28+), these x86_64-specific fixes may become less relevant:

- **Current:** DIY x86_64 Wine under Rosetta 2 (what this project builds)
- **Future:** Native arm64 CrossOver (may require different exception handling approaches)

## Conclusion

The Rosetta Signal Fixes represent a critical breakthrough that enabled Endfield to run on Apple Silicon. By addressing two fundamental Rosetta 2 exception handling bugs, the project:

1. **Solved the immediate blocker** (protector exception loop)
2. **Enabled ACE anti-cheat** (privileged instruction classification)
3. **Established a foundation** for other protected games
4. **Created a reference implementation** for macOS compatibility

These fixes are not Endfield-specific but represent general improvements to Wine\'s exception handling under Rosetta 2, making them valuable for the broader compatibility community.
