# Rosetta 2 Signal Handling Fixes

> **Part of:** [How It Works](../README.md) · **Project:** Endfield_FineWine · **Status:** ✅ Implemented and verified
>
> This page documents the two novel Rosetta 2 CPU bug fixes that allow Arknights: Endfield's VMProtect/TenProtect protector and ACE anti-cheat to run under CrossOver on Apple Silicon. Both fixes live in Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`) and are general CrossOver-on-Apple-Silicon bugs — they affect any VMProtect/TenProtect-protected title, not just Endfield.

---

## 1. Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The Rosetta 2 signal handling fixes clear **layer 1** and unblock **layer 2**. Without them, the game never reaches ACE initialization — it crashes inside the protector before the anti-cheat even loads.

| Fix | Location | What it fixes | Blocks |
|-----|----------|---------------|--------|
| **NOP-skip** | `signal_x86_64.c` → `handle_cet_nop` | Rosetta 2 faults on multi-byte `0F 1F` NOPs emitted by VMProtect | Protector crash / stack overflow |
| **Privileged-instruction classification** | `signal_x86_64.c` → `segv_handler` | Rosetta 2 reports `mov cr3` as illegal instruction instead of general-protection fault | ACE "driver error 13" |

Both patches are in [`patches/stage1-macos/`](../patches/stage1-macos/) and are **LGPL-2.1-or-later** (Wine license).

---

## 2. Why Rosetta 2 Needs These Fixes

On Apple Silicon, CrossOver's Wine is an **x86_64 build translated by Rosetta 2** to ARM64. Rosetta translates x86_64 instructions at runtime and raises CPU exceptions (faults) when it encounters instructions it cannot handle correctly. Wine's signal handler (`segv_handler`) converts Mach exceptions into Windows structured exception handling (SEH) codes so Windows applications can catch and recover from them.

Rosetta 2's exception delivery differs from native x86_64 hardware and from Linux/KVM in two ways that break Endfield:

1. It raises **illegal-instruction faults** on valid multi-byte NOP instructions (`0F 1F`).
2. It reports **privileged instructions** (`mov reg, cr3`) as invalid opcodes instead of general-protection faults (`#GP`).

Wine's stock signal handler does not account for either quirk, so the protector and the anti-cheat receive the wrong exception codes and abort.

---

## 3. Bug 1: Multi-byte NOP (`0F 1F`) Faults

### Symptoms

VMProtect/TenProtect emits multi-byte `0F 1F` NOPs pervasively — over **23,000 times in a single launch** — as padding and alignment filler inside `EndfieldBase.dll`. Examples:

| Bytes | Instruction | Meaning |
|-------|-------------|---------|
| `0F 1F C1` | `nop ecx` | Multi-byte NOP, ModR/M byte follows |
| `0F 1F 00` | `nop [rax]` | Multi-byte NOP with displacement |

On real x86_64 CPUs these are valid no-ops with zero side effects. Under Rosetta 2, some forms erroneously raise an **illegal-instruction fault** (`EXC_BAD_INSTRUCTION` → `STATUS_ILLEGAL_INSTRUCTION` / `0xC000001D`).

Wine's `segv_handler` already contains a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on — but it had **no case for `0F 1F`**. The fault fell through to the default illegal-instruction path, triggering Wine's SEH machinery. Because the protector's own SEH handler then re-entered itself during unwind, the result was a **collided-unwind loop** → stack overflow → thread death → process relaunch → infinite loop.

### The Fix

In `dlls/ntdll/unix/signal_x86_64.c`, inside `handle_cet_nop`, a `case 0x1F` branch was added. When an illegal-instruction fault is received on `0x0F 0x1F`, the handler:

1. Decodes the instruction length (ModR/M byte, optional SIB byte, optional displacement).
2. Advances the guest `RIP` past the NOP instruction.
3. Returns success so execution continues as if the NOP had run.

Because a `0F 1F` NOP has **zero side effects**, skipping it is semantically exact and safe.

> **Result:** `c000001D` faults drop to zero, the `0x6CD268` execute-fault loop disappears, and the protector runs to completion. ACE fully loads (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys`).

### Code Context

```c
/* In dlls/ntdll/unix/signal_x86_64.c — handle_cet_nop() */
/* Existing case: 0F 1E (RDSSP) NOPs that Rosetta faults on */
/* New case: 0F 1F multi-byte NOPs */
case 0x1F:
    /* Decode NOP length: modrm + optional SIB + displacement */
    /* Advance RIP past the instruction */
    break;
```

---

## 4. Bug 2: Privileged-Instruction Misclassification (`mov cr3`)

### Symptoms

ACE's kernel driver (`ACE-BASE.sys`) reads the `CR3` control register as an anti-virtual-machine probe:

```asm
mov rbx, cr3    ; ring-0 only instruction
```

On real x86 hardware or Linux/KVM, executing this in user space causes a **General Protection Fault** (`#GP`). Wine converts `#GP` to `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH handler expects and catches — initialization continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid-opcode fault** instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, the handler now inspects the faulting opcode with Wine's existing `is_privileged_instr()` helper. If the instruction is privileged, it delivers `EXCEPTION_PRIV_INSTRUCTION`, matching Linux behavior.

> **Result:** ACE's anti-VM check passes completely. The `mov cr3` probe returns the expected privilege exception, and ACE initialization proceeds.

### Code Context

```c
/* In dlls/ntdll/unix/signal_x86_64.c — segv_handler() */
/* TRAP_x86_PRIVINFLT case */
/* Before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION: */
if (is_privileged_instr(faulting_opcode))
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION, ...);
else
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, ...);
```

---

## 5. Implementation Details

### File and Function

| Item | Value |
|------|-------|
| **File** | `dlls/ntdll/unix/signal_x86_64.c` |
| **Primary function** | `segv_handler` |
| **Secondary function** | `handle_cet_nop` |
| **Case handled** | `TRAP_x86_PRIVINFLT` (privileged instruction fault) |
| **Patch set** | `patches/stage1-macos/` |

### Relationship to Existing Code

The fixes sit alongside CrossOver's existing exception-handling hacks:

- `handle_cet_nop` — already skips `0F 1E` (RDSSP) NOPs; extended with `0F 1F` support.
- `emulate_xgetbv` — unrelated AVX-512 workaround (investigated during Stage 1, ultimately **not** the root cause).
- `is_privileged_instr()` — existing Wine helper used to classify privileged opcodes.

### Patch Contents

The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line. It is harmless (fires 0 times in production) and can be removed for release builds.

---

## 6. How the Fixes Fit the Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| Fix1["Rosetta Fix 1: Decode & skip NOP faults"]
    Fix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| Fix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Fix2 --> Ntoskrnl["ntoskrnl.exe 17 backported functions (dw-proton stage 2)"]