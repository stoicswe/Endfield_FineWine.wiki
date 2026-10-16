# Rosetta 2 Signal Handling Fixes

## Overview

The Endfield_FineWine project includes two novel Rosetta 2 signal handling fixes that resolve critical compatibility issues preventing Arknights: Endfield from launching on Apple Silicon Macs. These fixes address specific bugs in how Apple's Rosetta 2 translation environment handles x86_64 exceptions when running under Wine.

These fixes are implemented in `dlls/ntdll/unix/signal_x86_64.c` within the Wine source code and are essential for bypassing the VMProtect/TenProtect ("tpshell") protector layer and allowing the ACE anti-cheat to initialize properly.

## The Two Rosetta 2 Bug Fixes

### Fix 1: Skipping Multi-Byte `0F 1F` NOP Exception Loops

#### Problem
VMProtect (used by Arknights: Endfield's protector layer) emits vast quantities of multi-byte `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`) as part of its obfuscation strategy. On standard x86 hardware, these are valid no-op instructions with zero side effects.

However, under Rosetta 2, certain forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`). When Wine's signal handler receives this fault, it triggers structured exception handling (SEH). The protector's SEH handler then attempts to recover execution, but due to the fault occurring during unwinding, it creates a collided unwind condition that leads to stack overflow before the game even loads.

#### Technical Details
- **Fault type**: `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d)
- **Instruction example**: `0F 1F C1` (nop ecx)
- **Root cause**: Rosetta 2 incorrectly translates certain `0F 1F` forms as invalid instructions
- **Effect**: Infinite SEH recursive fault loop → stack overflow

#### Solution
The fix modifies Wine's signal handler (`segv_handler` in `dlls/ntdll/unix/signal_x86_64.c`) to specifically detect `0x0F 0x1F` illegal instruction faults and:
1. Decode the instruction length using the ModR/M byte, SIB byte (if present), and displacement
2. Increment the instruction pointer (`RIP`) past the entire NOP instruction
3. Allow execution to continue normally

This approach is semantically exact and safe since NOP instructions have no side effects.

```c
/* In segv_handler, after checking for known exceptions */
if (exception_code == EXC_BAD_INSTRUCTION && 
    faulting_instruction[0] == 0x0F && 
    faulting_instruction[1] == 0x1F) {
    /* Decode NOP length and advance RIP */
    size_t nop_length = decode_nop_length(faulting_instruction);
    context->rip += nop_length;
    return EXCEPTION_CONTINUE_EXECUTION;
}
```

### Fix 2: Fixing Privileged `mov cr3` Opcode Classification

#### Problem
The ACE kernel driver (`ACE-BASE.sys`) contains an anti-virtual-machine probe that reads the `CR3` control register using instructions like `mov rbx, cr3`. On real x86 hardware or in environments like Linux KVM/Wine, executing this instruction in user space causes a General Protection Fault (`#GP`), which Wine correctly converts to `EXCEPTION_PRIV_INSTRUCTION`.

ACE's SEH handler expects this specific exception code and continues execution normally when it receives `EXCEPTION_PRIV_INSTRUCTION`.

However, under Rosetta 2, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translates this to `EXCEPTION_ILLEGAL_INSTRUCTION`, which ACE does not recognize as a privileged instruction violation. This causes ACE to fail internal verification and abort with "driver error 13".

#### Technical Details
- **Instruction**: `mov rbx, cr3` (or similar `mov reg, cr3` variants)
- **Expected fault on real hardware**: `#GP` → `EXCEPTION_PRIV_INSTRUCTION`
- **Actual fault under Rosetta 2**: Invalid opcode → `EXCEPTION_ILLEGAL_INSTRUCTION`
- **Effect**: ACE's anti-VM check fails → driver error 13 → initialization abort

#### Solution
The fix enhances Wine's signal handler to privileged instruction detection:
1. Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION` for unknown faults
2. Inspect the faulting opcode using Wine's existing `is_privileged_instr()`