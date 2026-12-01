# Rosetta 2 Signal Handling Fixes

> **Section:** How It Works · **Page:** `rosetta_signal_fixes` · **Project:** Endfield_FineWine
>
> **Status:** ✅ Implemented and verified. These two fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler) and correct bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on Apple Silicon hardware.

---

## Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The Rosetta 2 signal handling fixes clear **stage 1** (the protector) and **stage 2** (the ACE driver probe). Without them, the game crashes before ACE even loads:

- **Bug 1** (the `0F 1F` NOP fault) lets VMProtect/TenProtect execute without triggering an infinite SEH collision loop and stack overflow.
- **Bug 2** (the `mov reg, cr3` privilege misclassification) lets ACE's anti-VM check pass, eliminating "driver error 13".

Both fixes are **general CrossOver-on-Apple-Silicon bugs** — they affect any VMProtect/TenProtect- or kernel-anti-cheat-protected title under Wine on Apple Silicon (cf. WineHQ Bug 45083) and are worth reporting to CodeWeavers.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    RosettaFix2 --> ACEok["ACE initializes; driver-error-13 gone"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```html

---

## Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

### The problem

VMProtect emits multi-byte `0F 1F` NOPs pervasively — over **23,000 instances fire during a single Endfield launch**. Examples:

| Bytes | Instruction | Meaning |
|-------|-------------|---------|
| `0F 1F C1` | `nop ecx` | Multi-byte NOP, group `0F 1F` /0 |
| `0F 1F 00` | `nop dword ptr [eax]` | Multi-byte NOP with memory operand |

On real x86 hardware these are valid no-op instructions with zero side effects. Under Rosetta 2, however, some forms of `0F 1F` **erroneously raise an illegal-instruction fault** (`EXC_BAD_INSTRUCTION`). Wine's signal handler (`segv_handler`, `TRAP_x86_PRIVINFLT` case) receives this and converts it to `EXCEPTION_ILLEGAL_INSTRUCTION` (`0xC000001D`).

CrossOver's `handle_cet_nop` already skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on — **but it had no case for `0F 1F`**. The unhandled NOP fell through to the illegal-instruction path.

### The failure cascade

The protector's SEH handler catches the fault and, during its unwind, jumps to a computed address (`0x6CD268` in the captured trace). Because the fault happened inside an `RtlUnwindEx` handler, Wine reports a **collided unwind** and resumes the original unwind — which re-invokes the same handler, which re-jumps to the same unmapped address, which re-faults:

```text
EXCEPTION_ILLEGAL_INSTRUCTION (c000001d) on 0F 1F NOP
  → protector SEH handler at EndfieldBase.dll+0x4b02d0 catches it
  → handler unwinds and jumps to 0x6CD268 (unmapped)
  → collided unwind detected; unwind resumes
  → handler re-enters itself → re-jumps to 0x6CD268 → re-faults
  → ~273 nested exception frames → guard page hit
  → virtual_setup_exception "stack overflow" → thread dies
  → process relaunches → infinite loop
```text

The game never reaches ACE initialization. This is the **stage-1 blocker** captured in [Milestone 1](10-milestone-1-results.md).

### The fix

In `dlls/ntdll/unix/signal_x86_64.c`, add a `case 0x1F` to `handle_cet_nop` that:

1. Decodes the multi-byte NOP's length (ModR/M byte, optional SIB byte, and displacement).
2. Increments `RIP` past the instruction.
3. Returns `EXCEPTION_CONTINUE_EXECUTION` so execution resumes after the NOP.

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

```c
/* In handle_cet_nop, inside segv_handler (TRAP_x86_PRIVINFLT): */
case 0x1F:
    /* Multi-byte NOP (0F 1F ...). Rosetta 2 faults on these;
    - decode the length and skip past it. */
    rip += decode_nop_length((const uint8_t *)faulting_rip);
    return EXCEPTION_CONTINUE_EXECUTION;
```javascript

**Result:** `c000001d` faults drop to zero, `0x6CD268` is never reached, the stack overflow disappears, and the protector runs to completion. ACE loads fully (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` registering `\\Device\\ACE-BASE`).

---

## Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

### The problem

ACE's kernel driver (`ACE-BASE.sys`) reads the `CR3` control register as an anti-virtual-machine probe:

```asm
mov rbx, cr3    ; read CR3 (ring-0 only)
```text

On real x86 hardware, or under Linux KVM/Wine, executing this in user mode causes a **General Protection Fault** (`#GP`). Wine converts `#GP` to `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH handler catches and continues from.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid-opcode fault** instead of `#GP`. Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong exception code, fails its internal verification, and aborts with **"driver error 13"**.

### The fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux/Windows behavior:

```c
/* In segv_handler, before the illegal-instruction default: */
if (is_privileged_instr(faulting_opcode))
    return deliver_exception(EXCEPTION_PRIV_INSTRUCTION, ...);
```text

**Result:** ACE's anti-VM check passes completely. The `mov cr3` probe returns the expected privilege exception, ACE continues initialization, and "driver error 13" is eliminated.

---

## Where the fixes live

| File | Location | Contents |
|------|----------|----------|
| `signal_x86_64.c` | `dlls/ntdll/unix/signal_x86_64.c` | `segv_handler`, `handle_cet_nop` — both Rosetta fixes |
| `module.c` | `dlls/kernel32/module.c` | `KiUser*Dispatcher` int3 spoof (dw-proton stage 2, separate) |
| `sync.c` | `dlls/ntdll/unix/sync.c` | `NtDelayExecution` QPC timing (dw-proton stage 2, separate) |
| `ntoskrnl.c` / `.spec` | `dlls/ntoskrnl.exe/` | 17 em-backports (dw-proton stage 2, separate) |

The two Rosetta fixes are in **`patches/x64/stage1-macos/`** and are applied to CrossOver 26.3's Wine 11.0 source tree via `scripts/build-wine.sh`.

---

## How they fit into the two-stage model

Endfield's failure has two stages, and the Rosetta signal fixes address **both**:

| Stage | Component | What happens without the fix | What the fix does |
|-------|-----------|------------------------------|-------------------|
| **Stage 1** | `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") | `0F 1F` NOPs fault → collided unwind → stack overflow → game relaunches forever | **Bug 1 fix:** skip `0F 1F` NOPs; protector runs cleanly |
| **Stage 2** | ACE (`ACE-BASE.sys` driver probe) | `mov cr3` faults as illegal instruction → wrong exception code → "driver error 13" | **Bug 2 fix:** deliver `EXCEPTION_PRIV_INSTRUCTION`; ACE passes its anti-VM check |

> **Note:** The dw-proton patches (int3 dispatcher spoof, `NtDelayExecution` QPC, `ntoskrnl` em-backports) are **stage 2** fixes that handle ACE's deeper initialization checks. They are documented separately in [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) and [13-working-solution.md](13-working-solution.md). The Rosetta signal fixes are what make it possible to *reach* that stage.

---

## Technical implementation details

### Signal handler flow

Wine's x86_64 Unix signal handler (`segv_handler` in `signal_x86_64.c`) receives Mach exceptions from the kernel, translates them into Windows structured exception handling (SEH) codes, and dispatches them through `RtlDispatchException`. The Rosetta fixes intervene at the translation step:

```text
Mach exception (EXC_BAD_INSTRUCTION)
  → segv_handler (TRAP_x86_PRIVINFLT)
    → handle_cet_nop: is it 0F 1E or 0F 1F?  ← BUG 1 FIX HERE
      → yes: decode length, advance RIP, continue execution
    → is_privileged_instr(opcode)?          ← BUG 2 FIX HERE
      → yes: deliver EXCEPTION_PRIV_INSTRUCTION
    → default: EXCEPTION_ILLEGAL_INSTRUCTION
  → RtlDispatchException → SEH handler chain
```text

### Why this is macOS-specific

On Linux x86_64, the kernel delivers `#GP` for `mov cr3` in user mode and does not fault on `0F 1F` NOPs. Wine's signal handler on Linux never encounters these cases. Rosetta 2's x86_64→arm64 translation layer introduces the divergence:

- **`0F 1F`**: Rosetta's translator rejects certain multi-byte NOP encodings that real hardware accepts.
- **`mov reg, cr3`**: Rosetta raises an invalid-opcode fault instead of the architectural `#GP`.

This is why the bug does not appear in Linux/Proton reports and why it is specific to CrossOver on Apple Silicon.

---

## Verification and testing

### What was verified

The fixes were validated on the reference hardware:

| Test | Result |
|------|--------|
| Direct `Endfield.exe` launch | No more `c000001d` execute-fault at `0x6CD268`; no collided unwind; no stack overflow |
| Launcher path (`GRYPHLINK/Launcher.exe` → Launch) | Game process no longer dies in the `EndfieldBase.dll` loop; reaches ACE initialization |
| ACE module loading | `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`, `ACE-BASE.sys` all load; `\\Device\\ACE-BASE` registered |
| Driver-error-13 | Eliminated |
| Login screen | Renders; game playable to account login |

### Capturing the failure (for regression testing)

If you need to reproduce or verify the absence of the fault:

```bash

# Full capture with CrossOver's logging
