# Rosetta 2 Signal Handling Fixes

> **Section:** How It Works  
> **Page:** `rosetta_signal_fixes`  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** ✅ Implemented and verified

---

## Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The first two layers are blocked by **two novel Rosetta 2 bugs** in how Apple's Rosetta 2 translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware. These bugs live in Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`) and were fixed as part of the Endfield_FineWine patch set.

> **What these fixes do:** They make Wine's exception delivery under Rosetta 2 match the behavior of native x86 hardware and Linux, allowing the VMProtect protector and the ACE anti-cheat to initialize without crashing. They do **not** bypass anti-cheat; they adjust the CrossOver environment so Endfield's anti-cheat services can run uninterrupted.

---

## The Problem: Rosetta 2 and x86 Exception Handling

On Apple Silicon, CrossOver Wine runs as an **x86_64 build translated by Rosetta 2** (x86_64 → arm64). When an x86 instruction faults, Rosetta 2 synthesizes a Mach exception that Wine's Unix signal handler (`segv_handler`) must convert into a Windows Structured Exception Handling (SEH) exception code.

Rosetta 2's exception synthesis is not perfectly compatible with Windows semantics. Two specific mismatches prevent Endfield from launching:

| Bug | Instruction | Rosetta 2 Behavior | Expected (Windows/Linux) | Result in Endfield |
|-----|-------------|-------------------|-------------------------|-------------------|
| **Bug 1** | Multi-byte `0F 1F` NOP | `EXCEPTION_ILLEGAL_INSTRUCTION` | Valid NOP, no fault | Infinite SEH collided-unwind loop → stack overflow |
| **Bug 2** | `mov rbx, cr3` (privileged) | `EXCEPTION_ILLEGAL_INSTRUCTION` | `EXCEPTION_PRIV_INSTRUCTION` (#GP) | ACE anti-VM check fails → "driver error 13" |

Both fixes are **general CrossOver-on-Apple-Silicon bugs** — they affect any VMProtect/TenProtect-protected game or kernel-level anti-cheat title running under Rosetta 2 (cf. WineHQ Bug 45083). They are worth reporting to CodeWeavers for upstream inclusion.

---

## Fix 1: Multi-byte NOP (`0F 1F`) Illegal Instruction Faults

### Symptoms

VMProtect/TenProtect emits multi-byte `0F 1F` NOP instructions pervasively (100,000+ per launch). Examples:

| Bytes | Instruction | Meaning |
|-------|-------------|---------|
| `0F 1F 00` | `nop eax` | Multi-byte NOP |
| `0F 1F C1` | `nop ecx` | Multi-byte NOP |
| `0F 1F 40 00` | `nop [rax+0x00]` | Multi-byte NOP with displacement |

Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`).

Wine's SEH handler catches this as `EXCEPTION_ILLEGAL_INSTRUCTION` (`0xC000001D`). The protector's own SEH handler processes it and, during its unwind, jumps to an unmapped address (`0x6CD268`), triggering another execute-fault. Wine's unwind handler reports a **collided unwind** and resumes the original unwind, which re-invokes the same handler → re-jumps to the same unmapped address → re-faults.

Each re-fault nests a fresh exception frame. After ~273 iterations on Apple Silicon's 16 KB host pages, the guard page is hit:

```text
err:virtual:virtual_setup_exception stack overflow
abort_thread(1)
```text

The process then relaunches (anti-tamper watchdog / re-exec behavior), creating an infinite loop before the game even reaches the login screen.

### Root Cause

Wine's `segv_handler` (`TRAP_x86_PRIVINFLT` case) already contains a CrossOver hack called `handle_cet_nop` that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. However, it had **no case for `0F 1F`**, so these NOPs fell through to the illegal-instruction path.

### The Fix

Add a `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c` that:

1. Decodes the multi-byte NOP's length (ModR/M byte, optional SIB byte, and displacement)
2. Advances `RIP` past the instruction
3. Returns success so execution continues normally

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

```c
/* In handle_cet_nop(), within signal_x86_64.c */
case 0x1F: {
    /* Multi-byte NOP (0F 1F). Decode length and skip it. */
    int nop_len = decode_nop_length(faulting_rip);
    if (nop_len > 0) {
        context->uc_mcontext->__ss.__rip += nop_len;
        return TRUE;
    }
    break;
}
```html

### Result

- `c000001d` (illegal instruction) count drops to **0**
- `0x6CD268` execute-fault count drops to **0**
- Stack overflow count drops to **0**
- The protector runs, and ACE fully loads (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)

---

## Fix 2: Privileged Instruction Misclassification (`mov cr3`)

### Symptoms

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register as an anti-virtual-machine probe:

```asm
mov rbx, cr3    ; Read CR3 (ring-0 only instruction)
```html

On real x86 hardware or Linux KVM/Wine, executing this in user space causes a **General Protection Fault (`#GP`)**, which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues normally.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid opcode fault** instead of `#GP`. Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong exception code, fails internal verification, and aborts with:

> **driver error 13**

### Root Cause

In `segv_handler`, when an invalid opcode / privilege fault is received, Wine defaults to `EXCEPTION_ILLEGAL_INSTRUCTION` unless the instruction is explicitly recognized as privileged. Rosetta 2's translation of `mov reg, crX` does not produce the same fault class as native hardware, so Wine's classifier never sees it as privileged.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode using Wine's existing `is_privileged_instr()` helper. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

```c
/* In segv_handler(), TRAP_x86_PRIVINFLT case */
if (is_privileged_instr(faulting_opcode)) {
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
} else {
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```text

### Result

- ACE's anti-VM `CR3` read passes completely
- No more "driver error 13"
- ACE initialization proceeds to the next stage

---

## Implementation Details

### File Locations

| File | Component | Purpose |
|------|-----------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | Wine signal handler | Both Rosetta 2 fixes (`segv_handler`, `handle_cet_nop`) |
| `patches/x64/stage1-macos/` | Patch directory | The two Rosetta signal fixes |
| `patches/x64/stage2-dwproton/` | Patch directory | dw-proton ACE patches (companion to stage 1) |

### Patch Inventory

The complete patch set for the working solution consists of **8 files, ~394 lines**:

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — Endfield_FineWine** | `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | `int3`-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC timing |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `dlls/win32u/vulkan.c` | Build fix | `SONAME_LIBVULKAN` fallback |

### Debugging

The `signal_x86_64.c` patch contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line. It is harmless (fires 0× in production) and can be removed for release builds.

---

## How These Fixes Fit Into Endfield_FineWine

### Stage 1: The Protector Fault

Before any ACE code runs, `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" runtime) performs anti-debug and environment probing. The `0F 1F` NOP fault is the **first exception** in this sequence. Without Fix 1, the protector collides and overflows the stack before ACE ever loads.

> **Correction to earlier assumptions:** The `0x6CD268` execute-fault is not the root cause — it is the protector's mis-computed recovery from the illegal `0F 1F` NOP. Fixing the NOP skip eliminates the `0x6CD268` fault entirely.

### Stage 2: ACE Anti-Cheat Initialization

Once the protector passes, ACE loads and performs its own checks:

1. **`mov rbx, cr3` anti-VM probe** — Fixed by Fix 2 (delivers `EXCEPTION_PRIV_INSTRUCTION`)
2. **`KiUser*Dispatcher` hooking** — Fixed by dw-proton's `int3` stub spoof in `kernel32.dll`
3. **`ntoskrnl.exe` kernel API calls** — Fixed by dw-proton's 17 em-backports
4. **Timing-sensitive waits** — Fixed by dw-proton's `NtDelayExecution` QPC reimplementation

### Relationship to dw-proton

The Rosetta signal fixes are **stage 1** fixes. The dw-proton patches are **stage 2** fixes. Endfield never reaches
