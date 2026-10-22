# Rosetta Signal Fixes

> **Page:** How It Works → Rosetta Signal Fixes
> **Project:** Endfield_FineWine
> **Last Updated:** 2026-09-23

This page documents the two novel Rosetta 2 CPU bug fixes that form the foundation of the Endfield_FineWine compatibility layer. These fixes address fundamental issues in how Apple's Rosetta 2 translates x86_64 instructions on Apple Silicon, specifically in the context of VMProtect/TenProtect-protected games and the ACE anti-cheat system.

## 1. Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS through CrossOver Wine. The game uses VMProtect/TenProtect ("tpshell") for its protector layer and ACE Anti-Cheat Expert for anti-cheat. Both layers rely on specific x86_64 instruction behaviors that Rosetta 2 does not consistently emulate.

Two bugs in Rosetta 2's exception handling were identified and fixed in Wine's `dlls/ntdll/unix/signal_x86_64.c`:

| Bug | Symptom | Fix Location |
|-----|---------|--------------|
| **Multi-byte NOP (`0F 1F`) fault** | VMProtect emits hundreds of thousands of `0F 1F` NOPs; Rosetta 2 raises `EXCEPTION_ILLEGAL_INSTRUCTION`, causing infinite SEH recursive fault loops and stack overflow | `signal_x86_64.c` `handle_cet_nop` case `0x1F` |
| **Privileged `mov cr3` classification** | ACE kernel driver reads `mov rbx, cr3` as anti-VM probe. Under Rosetta, this generates invalid opcode instead of `#GP`, causing ACE to abort with "driver error 13" | `signal_x86_64.c` `segv_handler` privileged instruction check |

Both fixes are **general CrossOver-on-Apple-Silicon bugs** and are worth upstreaming to CodeWeavers (referenced as WineHQ Bug 45083).

## 2. Bug 1: Multi-byte NOP (`0F 1F`) Exception Faults

### Problem

VMProtect (used by Endfield's `EndfieldBase.dll` protector) emits multi-byte `0F 1F` NOP instructions pervasively—over 23,000 per launch. On native x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2 on Apple Silicon, however, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION` / `c000001d`), triggering Wine's SEH exception handling.

This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded, causing the process to crash after ~273 iterations with `virtual_setup_exception stack overflow`.

### Fix

When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction, effectively skipping the NOP.

**Code location:** `dlls/ntdll/unix/signal_x86_64.c`, added `case 0x1F` to `handle_cet_nop`:

```c
case 0x1F:
    /* Decode multi-byte 0F 1F NOP */
    /* modrm byte at (unsigned char*)insn + 1 */
    unsigned char modrm = insn[1];
    int len = 2; /* at minimum: 0F 1F c0 */
    unsigned char rm = modrm & 7;
    unsigned char reg = (modrm >> 3) & 7;
    unsigned char mod = (modrm >> 5) & 3;
    
    if (mod == 3) {
        /* rm is a register — two-register NOP, no memory operand */
        len = 2;
    } else {
        /* modrm specifies memory operand — may include SIB byte and displacement */
        if (modrm & 0x40) {
            /* SIB present */
            len = 3; /* 0F 1F + SIB */
            /* SIB byte at insn[2] */
            unsigned char sib = insn[2];
            /* scale-index- base — no special handling needed for length */
        } else {
            len = 2; /* no SIB, possible displacement */
            /* displacement at insn[3] if bit 0 of mod is set */
            if (mod != 0) len += (mod == 1 || mod == 2) ? 1 : 4;
        }
    }
    /* Advance RIP past the NOP */
    rip += len;
    break;
```text

**Result:** VMProtect executes smoothly without crashing. The protector runs, and ACE fully loads — `ACE-Base64.dll`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`).

### Why This Matters Generally

This is a Rosetta 2 NOP-handling gap that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

## 3. Bug 2: Privileged `mov cr3` Instruction Classification

### Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Code location:** `dlls/ntdll/unix/signal_x86_64.c`, modified `segv_handler` privileged instruction path:

```c
/* Check if the faulting instruction is privileged */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
    exception_record->ExceptionId = EXCEPTION_PRIV_INSTRUCTION;
    exception_record->ExceptionRecord = NULL;
    context_record->EFlags = original_eflags;
    /* Continue execution — ACE's SEH handler will catch this */
    return EXCEPTION_CONTINUE_EXECUTION;
}
/* Default: deliver EXCEPTION_ILLEGAL_INSTRUCTION */
exception_record->ExceptionId = EXCEPTION_ILLEGAL_INSTRUCTION;
```html

**Result:** ACE's anti-VM check passes completely. The game proceeds past the ACE initialization stage.

## 4. Integration with the Broader Architecture

The Rosetta signal fixes are part of a larger compatibility stack:

```javascript
Game (Endfield.exe)
  ├── VMProtect/TenProtect protector (EndfieldBase.dll)
  │   ├── Relies on Bug 1 fix: 0F 1F NOP skipping
  │   └── Relies on Bug 2 fix: mov cr3 → EXCEPTION_PRIV_INSTRUCTION
  ├── ACE Anti-Cheat (ACE-Base64.dll + ACE-Service64.exe + ACE-BASE.sys)
  │   ├── Uses int3-stub hack (KiUser*Dispatcher spoof)
  │   ├── Requires ntoskrnl.exe em-backports (17 kernel functions)
  │   └── Timing: NtDelayExecution via QPC spin loops
  └── Graphics (DXMT / D3DMetal / Vulkan via MoltenVK)
```javascript

The fixes enable the game to progress past the initial protector and ACE initialization stages, after which other patches (dw-proton stage-2) and graphics backend configuration become relevant.

## 5. Technical Details

### File: `dlls/ntdll/unix/signal_x86_64.c`

Both fixes reside in this single file, in the `segv_handler` function and the `handle_cet_nop` switch statement. The file is part of Wine's x86_64 Unix signal handler, which processes CPU exceptions translated by Rosetta 2.

**Key functions modified:**

- `handle_cet_nop`: Added case `0x1F` to decode and skip multi-byte `0F 1F` NOPs
- `segv_handler`: Added privileged instruction check using `is_privileged_instr()` before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`

**Build context:** These fixes are applied to CrossOver 26.3's Wine 11.0 source tree, built under `arch -x86_64` (Rosetta host) as a 64-bit-only Wine (Endfield is 64-bit only, so `win32on64`/`cx-llvm` are not needed).

### Patch Set

The Rosetta fixes are part of the stage-1 patch set (`patches/stage1-macos/`), applied alongside the dw-proton stage-2 patches (`patches/stage2-dwproton/`). The complete patch set consists of 8 files across ~394 lines:

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

## 6. Verification and Testing

### How to Verify the Fixes Are Active

After building and deploying the patched CrossOver:

1. Launch Endfield through `CrossOver_Endfield_Patch.app`
2. Observe that the game reaches the login screen (previously impossible)
3. Check for absence of:
  - Stack overflow loops from `0F 1F` NOPs
  - "driver error 13" ACE aborts
  - `KeBugCheckEx` entries related to missing ntoskrnl exports at init

### Capturing Debug Logs

To verify the fixes are working correctly:

```bash

# Light logging (Wine errors only — cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy — for troubleshooting)

DEBUG=1 ./scripts/launch-endfield.sh
```text

With `WINEDEBUG=+loaddll,+module,+seh,+process`, you should see:
- `ACE-Base64.dll` loading successfully
- `ACE-Service64.exe` starting
- `ACE-BASE.sys` registering `\\Device\\ACE-BASE`
- No `err:ntoskrnl:KeBugCheckEx` entries related to `mov cr3` or `0F 1F` NOPs

### Known Failure Modes (If Fixes Don't Apply)

If the Rosetta fixes are not active, you may observe:

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Game crashes immediately on launch | `0F 1F` NOP not skipped → stack overflow | Rebuild Wine with `signal_x86_64.c` patch |
| "driver error 13" on ACE init | `mov cr3` classified as illegal instruction | Rebuild Wine with privileged instruction fix |
| Game launches but ACE services fail | Other ACE-related patches missing | Apply dw-proton stage-2 patches |
| White screen / DX12 failure | Wrong graphics backend | Use `-force-d3d11` or DXMT backend |

## 7. Related Documentation

| Document | What It Covers |
|----------|---------------|
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Full investigation record of the `EndfieldBase.dll` protector fault, including the AVX-512 hypothesis (wrong) and the actual NOP fix |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver — the stage-1 protector loop |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux failure vs. our macOS failure: why the dw-proton fix addresses a different problem |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and every Wine-hiding / OS-spoofing lever |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape |
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned after it worked |
| [04-building-crossover-wine.md](04-building-crossover-w
