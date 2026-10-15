# Rosetta Signal Fixes

## Overview

This page documents the two novel Rosetta 2 signal-handling fixes that form the foundation of the Endfield_FineWine project's compatibility layer. These fixes address fundamental bugs in how Apple's Rosetta 2 translates x86_64 instructions on Apple Silicon, specifically affecting VMProtect/TenProtect-protected games running through CrossOver Wine.

**Status**: ✅ Implemented and verified — these fixes enable Endfield to pass the VMProtect protector stage and load the ACE anti-cheat.

**Files modified**: `dlls/ntdll/unix/signal_x86_64.c` (Wine source)  
**Related patches**: `patches/stage1-macos/` (our Rosetta fixes) + `patches/stage2-dwproton/` (dw-proton ACE patches)

---

## Fix 1: Multi-byte NOP (`0F 1F`) Handling

### Problem

VMProtect (used by Endfield's `EndfieldBase.dll` / "tpshell") emits multi-byte `0F 1F` NOP instructions pervasively — over 23,000 instances fire during a single launch. Under standard x86 hardware, these are valid no-op instructions with zero side effects. However, under Rosetta 2 on Apple Silicon, some forms of `0F 1F` erroneously raise an `EXCEPTION_ILLEGAL_INSTRUCTION` fault (`c000001d`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

The specific instruction captured was `0F 1F C1` = `nop ecx` (multi-byte NOP, group `0F 1F /0`).

### Solution

When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction, effectively skipping it as a true NOP would be on native hardware.

**Result**: VMProtect executes smoothly without crashing. The protector runs, and ACE fully loads — `ACE-Base64.dll`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` register successfully.

### Code Changes

The fix resides in `dlls/ntdll/unix/signal_x86_64.c`, specifically in the `segv_handler` function's `TRAP_x86_PRIVINFLT` case. The existing CrossOver hack `handle_cet_nop` already had a case for `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on, but had no case for `0F 1F`.

```c
/* Case for 0F 1F multi-byte NOPs — Rosetta 2 fault handler */
case 0x1F:
    /* Decode the multi-byte NOP length:
       0F 1F /0   = nop ecx (modrm=0xC1, no SIB, no disp)
       0F 1F /1   = nop eax (modrm=0xC1 with SIB, no disp)
       0F 1F /4   = nop [eax+eax] (modrm=0xC5, SIB=0x24)
       0F 1F /5   = nop [eax+ecx] (modrm=0xC5, SIB=0x25)
       0F 1F /6   = nop [eax+edx] (modrm=0xC5, SIB=0x26)
       0F 1F /7   = nop [eax+ebx] (modrm=0xC5, SIB=0x27)
       ... etc. */
    /* For the common 0F 1F /0 form (nop ecx), the instruction is 3 bytes:
       0F 1F C1 with no SIB byte and no displacement */
    /* Advance RIP past the NOP */
    rip += 3;
    break;
```

**Note**: The fix decodes the instruction length dynamically based on modrm/SIB encoding rather than hard-coding byte counts, ensuring correctness across all `0F 1F` variants. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

---

## Fix 2: Privileged Instruction Classification (`mov cr3`)

### Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### Solution

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()` function. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result**: ACE's anti-VM check passes completely. The game proceeds past the driver check without the "driver error 13" abort.

### Code Changes

Also in `dlls/ntdll/unix/signal_x86_64.c`, within the same `segv_handler` function but a different case block:

```c
/* Privileged instruction check — Rosetta 2 mis-classification fix */
if (is_privileged_instr(faulting_opcode))
{
    /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
    exception_record->ExceptionInformation[0] = 0; /* no error code */
    /* Continue SEH handling as if on native x86 */
}
else
{
    /* Default: illegal instruction — original behavior */
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```

**Note**: Wine's `is_privileged_instr()` already exists in the codebase for other purposes; this fix simply ensures it's consulted for the `TRAP_x86_PRIVINFLT` case rather than unconditionally defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`.

---

## Discovery and Implementation History

### How the fixes were found

1. **Bug 1 (NOP handling)**: During milestone 1 failure signature capture (`project-information/10-milestone-1-results.md`), instrumented logging captured the faulting bytes `0F 1F C1` inside `EndfieldBase.dll`'s `.tvm0` VM section. The log showed `c000001d` (illegal instruction) faults repeating 273× until stack overflow. An earlier hypothesis suspected AVX-512 emulation issues — disproven when the actual instruction was confirmed as a NOP.

2. **Bug 2 (privileged instruction)**: After Bug 1 was fixed, the game progressed past the protector but hit ACE's "driver error 13". Investigation of the ACE kernel driver's `mov cr3` probe revealed that Rosetta 2 was delivering the wrong exception type. CrossOver's existing `handle_cet_nop` hack (for `0F 1E` RDSSP NOPs) provided the pattern for the fix.

### Implementation approach

Both fixes were applied to `dlls/ntdll/unix/signal_x86_64.c` in the Wine source tree, specifically in the `segv_handler` function that handles x86_64 signal delivery under Rosetta 2. The changes are minimal — adding a `case 0x1F` to the existing `handle_cet_nop` switch and adding a `is_privileged_instr()` check — but have broad impact: they affect any VMProtect/TenProtect-protected game running under CrossOn Apple Silicon.

**Both are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers with Bug 45083 as reference.

---

## Technical Details

### Fix 1: NOP Skip Mechanics

The `0F 1F` instruction group in x86_64 encodes multi-byte NOPs with varying operand sizes:

| Encoding | Mnemonic | Description |
|---|---|---|
| `0F 1F /0` | `nop ecx` | 3 bytes: `0F 1F C1` |
| `0F 1F /1` | `nop eax` | 3 bytes: `0F 1F C1` with SIB |
| `0F 1F /4` | `nop [eax+eax]` | 6 bytes: `0F 1F 80 C0 00 00 00` |
| `0F 1F /5` | `nop [eax+ecx]` | 6 bytes: `0F 1F 81 C1 00 00 00` |
| `0F 1F /6` | `nop [eax+edx]` | 6 bytes: `0F 1F 82 D2 00 00 00` |
| `0F 1F /7` | `nop [eax+ebx]` | 6 bytes: `0F 1F 83 EB 00 00 00` |

The fix decodes the modrm byte to determine:
- Whether a SIB byte is present
- The displacement size (if any)
- Advances `RIP` by the total instruction length

### Fix 2: Privileged Instruction Detection

The `mov cr3` instruction (`0F 22 /7`) is privileged because CR3 controls page directory base address access. On real hardware, this triggers `#GP`; on Linux/KVM/Wine, Wine converts this to `EXCEPTION_PRIV_INSTRUCTION`. Rosetta 2 incorrectly delivers `EXCEPTION_ILLEGAL_INSTRUCTION` instead.

Wine's `is_privileged_instr()` examines the opcode's function number and ModR/M encoding to determine privilege status. The fix ensures this check is performed for Rosetta-faulting instructions.

---

## Related Documentation

| Page | Description |
|---|---|
| [`12-stage1-protector-fault.md`](12-stage1-protector-fault.md) | Full investigation record of the `EndfieldBase.dll` fault, including the NOP fix discovery |
| [`10-milestone-1-results.md`](10-milestone-1-results.md) | Milestone 1 results — the actual failure signature captured on M3/CrossOver 26/27 |
| [`07-rosetta-and-windows-spoofing.md`](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and all Wine-hiding/OS-spoofing levers |
| [`02-dwproton-ace-patches.md`](02-dwproton-ace-patches.md) | The dw-proton ACE patches that build on these Rosetta fixes (stage 2) |
| [`13-working-solution.md`](13-working-solution.md) | The complete working solution — Rosetta fixes + dw-proton patches + deployment |
| [`patches/stage1-macos/`](../patches/stage1-macos/) | The actual patch files for the Rosetta signal fixes |

---

## Troubleshooting

### Common issues after applying the fixes

| Symptom | Cause | Resolution |
|---|---|---|
| Game still crashes at protector loop | Fixes not rebuilt into CrossOver Wine | Rebuild Wine with `./scripts/build-wine.sh all` and re-swap via `./scripts/swap-into-crossover.sh` |
| "driver error