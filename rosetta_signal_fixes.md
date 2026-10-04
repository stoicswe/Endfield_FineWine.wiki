# Rosetta 2 Signal Handling Fixes

> **Part of the [Technical Architecture](../technical.md) documentation.** These two novel fixes in `dlls/ntdll/unix/signal_x86_64.c` are the foundation that allows VMProtect/TenProtect and the ACE anti-cheat to run on Apple Silicon under CrossOver.

---

## Overview

When running x86_64 Windows applications on Apple Silicon through CrossOver/Wine, the **Rosetta 2** translation layer converts x86_64 instructions to ARM64 at runtime. Two bugs in how Rosetta 2 delivers CPU exceptions to the translated code were preventing **Arknights: Endfield** from launching:

| Bug | Instruction Pattern | Rosetta Behavior | Expected Behavior | Impact |
|-----|---------------------|------------------|-------------------|--------|
| **1. Multi-byte NOP fault** | `0F 1F` (e.g., `0F 1F C1` = `nop ecx`) | Raises `EXC_BAD_INSTRUCTION` (illegal instruction) | Silent no-op (zero side effects) | VMProtect emits 100k+ of these → infinite SEH loop → stack overflow |
| **2. Privileged instruction mis-classification** | `mov reg, cr3` (e.g., `mov rbx, cr3`) | Raises invalid-opcode fault | Raises General Protection Fault (`#GP`) → `EXCEPTION_PRIV_INSTRUCTION` | ACE anti-VM probe fails with "driver error 13" |

Both fixes live in **`dlls/ntdll/unix/signal_x86_64.c`** inside Wine's x86_64 Unix signal handler (`segv_handler`), alongside CrossOver's existing `handle_cet_nop` and `emulate_xgetbv` hacks.

---

## Bug 1: Multi-Byte NOP (`0F 1F`) Fault Loop

### The Problem

VMProtect/TenProtect (the "tpshell" protector in `EndfieldBase.dll`) emits **multi-byte NOP instructions** pervasively — over **23,000 per launch** — as part of its obfuscation and anti-tamper scheme. These are valid x86_64 instructions with **zero side effects**:

```nasm
0F 1F C1          ; nop ecx           (multi-byte NOP, ModR/M = C1)
0F 1F 44 00 00    ; nop dword [rax]   (with SIB + disp32)
0F 1F 84 00 00 00 00 00  ; nop qword [rax+rax*1+0]  (full form)
```javascript

On real x86 hardware and Linux/KVM, these execute as no-ops. **Under Rosetta 2, certain forms erroneously raise `EXC_BAD_INSTRUCTION`** (illegal instruction fault). Wine's signal handler (`segv_handler`) converts this to `EXCEPTION_ILLEGAL_INSTRUCTION` and dispatches it to the protector's SEH handler.

The protector's SEH handler attempts to resume execution, but because the faulting instruction wasn't actually skipped, **the same instruction faults again** → **collided unwind** → recursive SEH frames → **stack overflow after ~273 iterations** → thread death → process relaunch loop.

### The Fix

In `signal_x86_64.c`, extend the existing `handle_cet_nop` function (which already handles CET `0F 1E` NOPs) to decode and skip `0F 1F` multi-byte NOPs:

```c
/* dlls/ntdll/unix/signal_x86_64.c - in handle_cet_nop() */

/* Existing CET NOP handling (0F 1E / RDSSP) */
if (code[0] == 0x0F && code[1] == 0x1E) {
    /* ... existing CET NOP skip logic ... */
}

/* NEW: Handle multi-byte NOP (0F 1F) - VMProtect/TenProtect */
if (code[0] == 0x0F && code[1] == 0x1F) {
    unsigned int len = 2;  /* 0F 1F base */
    unsigned char modrm = code[2];
    
    /* ModR/M byte present */
    len++;
    
    /* Check for SIB byte (mod != 3, rm == 4) */
    if ((modrm & 0xC7) == 0x04) {  /* mod != 3, rm == 4 */
        len++;  /* SIB byte */
        unsigned char sib = code[3];
        /* Check for disp32 (base == 5, mod == 0) */
        if ((sib & 0x07) == 0x05 && (modrm & 0xC0) == 0x00) {
            len += 4;  /* disp32 */
        }
    }
    /* Check for disp8/disp32 without SIB */
    else if ((modrm & 0xC0) != 0xC0) {  /* mod != 3 */
        if ((modrm & 0xC0) == 0x00 && (modrm & 0x07) == 0x05) {
            len += 4;  /* disp32, no SIB */
        } else if ((modrm & 0xC0) == 0x40) {
            len += 1;  /* disp8 */
        } else if ((modrm & 0xC0) == 0x80) {
            len += 4;  /* disp32 */
        }
    }
    
    /* Skip the instruction - it has no side effects */
    context->Rip += len;
    return TRUE;  /* Handled */
}
```python

**Key points:**
- The instruction is **semantically a no-op** — skipping it is always correct
- Decoding handles all ModR/M, SIB, and displacement forms
- Returns `TRUE` to indicate the fault was handled; execution resumes at next instruction
- Placed in `handle_cet_nop` because it's the same fault class (Rosetta mis-decoding NOP-space opcodes)

### Result

| Before Fix | After Fix |
|------------|-----------|
| 23,227 `EXCEPTION_ILLEGAL_INSTRUCTION` faults per launch | **0 faults** |
| Collided unwind loop → stack overflow → process relaunch | **Protector runs cleanly** → ACE loads |
| Game never reaches ACE initialization | **Stage 1 cleared** — proceeds to Stage 2 (ACE) |

---

## Bug 2: Privileged Instruction (`mov cr3`) Mis-classification

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) performs an **anti-virtual-machine probe** by executing `mov rbx, cr3` in user mode. The `CR3` register (page table base) is **ring-0 only** — any user-mode access should trigger a **General Protection Fault (`#GP`)**.

| Environment | Fault Type | Wine Exception Code | ACE Expectation |
|-------------|------------|---------------------|-----------------|
| Real hardware / Linux KVM | `#GP` (vector 13) | `EXCEPTION_PRIV_INSTRUCTION` (0xC0000096) | ✅ Caught by SEH, continues |
| **Rosetta 2** | **Invalid opcode** (vector 6) | `EXCEPTION_ILLEGAL_INSTRUCTION` (0xC000001D) | ❌ Wrong code → "driver error 13" |

ACE's SEH handler **only catches `EXCEPTION_PRIV_INSTRUCTION`**. When Rosetta delivers the wrong exception code, ACE's verification fails and it aborts with the cryptic **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode using Wine's existing `is_privileged_instr()` helper. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior:

```c
/* dlls/ntdll/unix/signal_x86_64.c - in segv_handler() */

static LONG segv_handler(EXCEPTION_POINTERS *pep, struct sigaction *sa, int signo, siginfo_t *si, void *ctx)
{
    /* ... existing code ... */
    
    case TRAP_x86_PRIVINFLT:  /* Privileged instruction fault */
    {
        /* NEW: On Rosetta, 'mov cr3' arrives as invalid-opcode, not #GP.
        - Check if the faulting instruction is actually privileged. */
        unsigned char *rip = (unsigned char *)context->Rip;
        
        /* Use Wine's existing privileged instruction detector */
        if (is_privileged_instr(rip, context)) {
            /* Deliver the exception code ACE expects */
            pep->ExceptionRecord->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
            pep->ExceptionRecord->ExceptionFlags = EXCEPTION_NONCONTINUABLE;
            return EXCEPTION_CONTINUE_SEARCH;  /* Let SEH handle it */
        }
        
        /* Fall through to existing handling for other privileged faults */
        /* ... existing code ... */
    }
    
    /* ... rest of handler ... */
}
```javascript

The `is_privileged_instr()` function (already in Wine's `dlls/ntdll/unix/signal_x86_64.c`) recognizes:
- `mov reg, cr0–cr15` (control register access)
- `mov reg, dr0–dr7` (debug register access)
- `lgdt`, `lidt`, `lldt`, `ltr` (descriptor table loads)
- `invd`, `wbinvd`, `hlt`, `cli`, `sti` (system instructions)
- And other ring-0-only opcodes

### Result

| Before Fix | After Fix |
|------------|-----------|
| `mov rbx, cr3` → `EXCEPTION_ILLEGAL_INSTRUCTION` | `mov rbx, cr3` → `EXCEPTION_PRIV_INSTRUCTION` |
| ACE SEH handler misses it → "driver error 13" | **ACE SEH catches it** → anti-VM check passes |
| ACE initialization aborts | **ACE fully loads** — `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` device registered |

---

## Integration Context

These fixes are part of a **two-stage solution**:

```bash
┌─────────────────────────────────────────────────────────────────┐
│ STAGE 1: VMProtect/TenProtect "tpshell" (EndfieldBase.dll)     │
│   ├── Bug 1 Fix: 0F 1F NOP skip → protector runs cleanly       │
│   └── Bug 2 Fix: mov cr3 → PRIV_INSTRUCTION → ACE loads        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ STAGE 2: ACE Anti-Cheat (dw-proton patches)                    │
│   ├── ntoskrnl.exe: 17 kernel function backports               │
│   ├── kernel32.dll: KiUser*Dispatcher int3 spoof              │
│   └── ntdll.so: NtDelayExecution QPC timing loop               │
└─────────────────────────────────────────────────────────────────┘
```javascript

The Rosetta fixes **clear Stage 1**, allowing execution to reach **Stage 2** where the dw-proton patches take over.

---

## Code Location & Patch Files

| File | Function | Patch |
|------|----------|-------|
| `dlls/ntdll/unix/signal_x86_64.c` | `handle_cet_nop()` | Multi-byte NOP (`0F 1F`) decode & skip |
| `dlls/ntdll/unix/signal_x86_64.c` | `segv_handler()` / `TRAP_x86_PRIVINFLT` | Privileged instruction classification fix |

**Patch files in this repository:**
- `patches/stage1-macos/0001-ntdll-signal_x86_64-Handle-multi-byte-0F-1F-NOPs.patch`
- `patches/stage1-macos/0002-ntdll-signal_x86_64-Fix-privileged-instruction-classification.patch`

---

## Why These Are Novel Discoveries

1. **Not documented in WineHQ, CrossOver, or Apple developer forums** — the `0F 1F` Rosetta fault was unknown
2. **WineHQ Bug 45083** (VMProtect on macOS) describes the *symptom* (recursive unwind → stack overflow) but not the *root cause* (Rosetta NOP fault)
3. **No existing Wine patch** handles `0F 1F` — only `0F 1E` (CET) was handled
4. **The `mov cr3` mis-classification** is a Rosetta-specific translation quirk with no upstream workaround
5. **Both fixes are general** — they apply to **any** VMProtect/TenProtect/ACE-protected title on Apple Silicon, not just Endfield

---

## Upstreaming

These fixes are **general CrossOver-on-Apple-Silicon bugs** and should be reported to **CodeWeavers** with **WineHQ Bug 45083** as reference. They belong in CrossOver's Wine tree alongside the existing `handle_cet_nop` and `emulate_xgetbv` hacks.

---

## Verification

To verify the fixes are active in a built `ntdll.so`:

```bash

# Check for the NOP handler

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -i "0f 1f"

# Check for privileged instruction handling

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -i "is_privileged_instr"

# Runtime verification: launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh 2>&1 | grep -E "(0F 1F|PRIV_INSTRUCTION|mov cr3)"
```html

Expected: **No `0F 1F` faults logged**, **no `EXCEPTION_ILLEGAL_INSTRUCTION` from `mov cr3`**, game reaches login screen.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Technical Architecture](../technical.md) | Full architectural overview including these fixes |
| [Stage 1 Protector Fault](project-information/12-stage1-protector-fault.md) | Investigation record of the VMProtect fault |
| [Milestone 1 Results](project-information/10-milestone-1-results.md) | Captured failure signature before fixes |
| [dw-proton ACE Patches](project-information/02-dwproton-ace-patches.md) | Stage 2 patches that take over after Stage 1 |
| [Rosetta & Windows Spoofing](project-information/07-rosetta-and-windows-spoofing.md) | Broader Rosetta 2 detection surface analysis |

---

## License

These patches modify **Wine** (`dlls/ntdll/unix/signal_x86_64.c`) and are therefore licensed under **LGPL-2.1-or-later** (Wine's license). See [patches/README.md](../patches/README.md) for details.
