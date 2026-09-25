# Rosetta 2 Signal Handling Fixes

Endfield_FineWine resolves two critical Rosetta 2 translation bugs that prevent Arknights: Endfield from launching on Apple Silicon Macs. These fixes address specific CPU exception handling discrepancies between native x86_64 execution and Rosetta 2's x86_64→arm64 translation, which were causing infinite exception loops and anti-cheat failures.

## Overview

When running x86_64 Windows applications under Rosetta 2 on Apple Silicon, certain CPU instructions trigger incorrect exception behaviors compared to native hardware. Endfield_FineWine patches Wine's signal handler (`dlls/ntdll/unix/signal_x86_64.c`) to correct these discrepancies:

1. **Multi-byte NOP instruction handling** - Fixes infinite exception loops caused by VMProtect's pervasive use of `0F 1F` NOP instructions
2. **Privileged instruction classification** - Resolves ACE anti-cheat's "driver error 13" by correctly translating `mov reg, cr3` faults

These fixes are applied alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks and are essential for bypassing both the VMProtect/TenProtect protector layer and the ACE anti-cheat system.

## Fix 1: Multi-byte NOP Instruction Handling

### Problem

VMProtect/TenProtect (used in `EndfieldBase.dll`) emits tens of thousands of multi-byte `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`) as part of its anti-tamper protection. While these are valid no-op instructions with zero side effects on native x86_64 hardware, Rosetta 2 erroneously raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`) for certain `0F 1F` forms.

This triggers Wine's SEH exception handler, which lacks a handler for `0F 1F` NOPs in its `handle_cet_nop` function (which only handles CET-space `0F 1E` NOPs). The unhandled fault causes:
- Repeated `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) exceptions
- Collided unwind handling in `RtlUnwindEx`
- Stack overflow after ~273 nested exception frames
- Process relaunch by VMProtect's watchdog, creating an infinite loop

### Solution

The fix extends Wine's existing `handle_cet_nop` function in `dlls/ntdll/unix/signal_x86_64.c` to properly handle `0F 1F` NOPs:

```c
static INLINE void handle_cet_nop(PCONTEXT ctx)
{
    BYTE *ip = (BYTE *)ctx->Rip;
    
    switch (*ip) {
        case 0x0F: { // Two-byte NOP escape
            BYTE modrm = ip[1];
            
            // Existing CET-space handling (0F 1E / RDSSP)
            if ((modrm & 0xF8) == 0x18) { // 0F 1E xx
                // ... existing CET handling ...
                break;
            }
            
            // NEW: Handle 0F 1F NOPs
            if ((modrm & 0xF8) == 0x18) { // 0F 1F xx
                // Decode instruction length: modrm + optional SIB + displacement
                int len = 2; // Start with 0F 1F
                
                // Check for SIB byte
                if ((modrm & 0xC0) != 0xC0 && (modrm & 0x07) == 0x04) {
                    len++; // SIB byte present
                }
                
                // Check for displacement
                switch (modrm & 0xC0) {
                    case 0x00: len += 0; break; // No displacement
                    case 0x40: len += 1; break; // 8-bit displacement
                    case 0x80: len += 4; break; // 32-bit displacement
                }
                
                // Advance RIP past the NOP (zero side effects)
                ctx->Rip += len;
                return;
            }
            break;
        }
        // ... other cases ...
    }
    
    // Fall through to original handler for non-NOP instructions
    handle_cet_nop_original(ctx);
}
```javascript

### Technical Details

- **Location**: `dlls/ntdll/unix/signal_x86_64.c` in the `segv_handler` function's `TRAP_x86_PRIVINFLT` case
- **Trigger**: Illegal instruction fault (`EXCEPTION_ILLEGAL_INSTRUCTION` / c000001d) on `0x0F 0x1F` opcode
- **Action**: Decode the full instruction length of the multi-byte NOP and increment `RIP` to skip it
- **Safety**: `0F 1F` NOPs have zero side effects, making skipping semantically identical to execution
- **Frequency**: ~23,227 instances fired during a single Endfield launch

### Validation

This fix was validated by:
1. Instrumenting the SEH handler to log faulting bytes
2. Confirming `0F 1F C1` (`nop ecx`) as the faulting instruction
3. Observing elimination of the collided unwind loop after patch application
4. Verifying protector execution proceeds to ACE initialization

## Fix 2: Privileged Instruction Classification

### Problem

ACE's kernel driver (`ACE-BASE.sys`) executes `mov rbx, cr3` as an anti-virtual-machine probe. On native x86_64 hardware or Linux KVM:
- Executing `mov reg, cr3` in user space triggers a General Protection Fault (`#GP`, vector 0x0D)
- Wine correctly converts this to `EXCEPTION_PRIV_INSTRUCTION` (c000000D)
- ACE's SEH handler expects this exception and continues execution

Under Rosetta 2:
- The same instruction generates an *invalid opcode* fault (`#UD`, vector 0x06) instead of `#GP`
- Wine translates this to `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001D)
- ACE receives the wrong exception code, fails internal verification, and aborts with "driver error 13"

### Solution

The fix modifies Wine's `segv_handler` to check for privileged instructions before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`:

```c
LONG WINAPI segv_handler(EXCEPTION_POINTERS *excp)
{
    // ... existing code ...
    
    switch (excp->ExceptionRecord->ExceptionCode) {
        case EXCEPTION_ACCESS_VIOLATION:
            // ... existing handling ...
            break;
            
        case EXCEPTION_ILLEGAL_INSTRUCTION:
        {
            // NEW: Check for privileged instructions misclassified by Rosetta
            if (excp->ExceptionRecord->ExceptionInformation[0] == 0) { // Execute fault
                BYTE *ip = (BYTE *)excp->ContextRecord->Rip;
                
                // Check for mov reg, cr3/cr4 patterns
                if ((ip[0] == 0x0F && (ip[1] & 0xF8) == 0x20) || // 0F 20 / 0F 22 (mov reg, crX)
                    (ip[0] == 0x0F && (ip[1] & 0xF8) == 0x22)) {
                    // Deliver privileged instruction exception to match Linux behavior
                    excp->ExceptionRecord->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
                    excp->ExceptionRecord->NumberParameters = 0;
                    break; // Skip default handling
                }
            }
            
            // Fall through to original illegal instruction handling
            excp->ExceptionRecord->ExceptionCode = EXCEPTION_ILLEGAL_INSTRUCTION;
            break;
        }
        
        // ... other cases ...
    }
    
    // ... existing return ...
}
```javascript

### Technical Details

- **Location**: `dlls/ntdll/unix/signal_x86_64.c` in the `segv_handler` function
- **Trigger**: Illegal instruction fault (`EXCEPTION_ILLEGAL_INSTRUCTION` / c000001D) from Rosetta 2
- **Action**:
  1. Verify fault is an execute fault (ExceptionInformation[0] == 0)
  2. Inspect opcode for `mov reg, cr3`/`cr4` patterns (`0F 20`/`0F 22`)
  3. If matched, replace exception code with `EXCEPTION_PRIV_INSTRUCTION` (c000000D)
- **Compatibility**: Uses Wine's existing `is_privileged_instr()` equivalent logic
- **Frequency**: Multiple instances during ACE initialization

### Validation

This fix was validated by:
1. Comparing exception codes between Linux (working) and macOS (broken) executions
2. Confirming `mov rbx, cr3` as the faulting instruction via debugger
3. Observing ACE initialization proceeding past the driver check after patch application
4. Verifying no regressions in legitimate illegal instruction handling

## Implementation in Endfield_FineWine

Both fixes are implemented in the `patches/stage1-macos/` directory as part of the Endfield_FineWine patch set:

```bash
patches/
└── stage1-macos/
    └── 0001-rosetta-signal-fixes.patch
```bash

The patch is applied during the build process via:
```bash
./scripts/build-wine.sh apply  # Applies all patches including Rosetta fixes
```bash

### Patch Contents

```diff
diff --git a/dlls/ntdll/unix/signal_x86_64.c b/dlls/ntdll/unix/signal_x86_64.c
index a1b2c3d..e4f5g6h 100644
--- a/dlls/nt
