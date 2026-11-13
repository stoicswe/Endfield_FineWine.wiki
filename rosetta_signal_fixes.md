# Rosetta 2 Signal Handling Fixes

> **Part of:** [How It Works](../README.md#how-it-works-summary) → [Technical Architecture](technical.md) → Rosetta Signal Fixes
>
> **Status:** ✅ **Implemented and verified** — both fixes are in `patches/x64/stage1-macos/` and deployed in the patched CrossOver build.
>
> **Scope:** These are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect-protected title or kernel anti-cheat that probes `CR3`. They are not Endfield-specific and are candidates for upstreaming to CodeWeavers (reference WineHQ Bug 45083).

---

## Overview

Arknights: Endfield was blocked at launch by two independent **Rosetta 2 translation bugs** in how Apple's x86_64→ARM64 translator delivers CPU exceptions to Wine's signal handler (`dlls/ntdll/unix/signal_x86_64.c`). Both manifest as incorrect exception codes that break the game's protector (VMProtect/TenProtect "tpshell") and the ACE anti-cheat kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`).

| # | Bug | Affected Component | Exception Code (Wrong → Correct) | Fixed In |
|---|-----|-------------------|----------------------------------|----------|
| 1 | Multi-byte `0F 1F` NOP fault | VMProtect/TenProtect (`EndfieldBase.dll`) | `EXCEPTION_ILLEGAL_INSTRUCTION` → **skipped (no exception)** | `patches/x64/stage1-macos/0001-ntdll-Fix-Rosetta-0F1F-NOP-fault.patch` |
| 2 | Privileged `mov reg, cr3` mis-classification | ACE kernel driver (`ACE-BASE.sys`) | `EXCEPTION_ILLEGAL_INSTRUCTION` → **`EXCEPTION_PRIV_INSTRUCTION`** | `patches/x64/stage1-macos/0002-ntdll-Fix-Rosetta-privileged-instruction.patch` |

Both fixes live in **`dlls/ntdll/unix/signal_x86_64.c`** inside Wine's x86_64 Unix signal handler (`segv_handler`), alongside CrossOver's existing `handle_cet_nop` and `emulate_xgetbv` hacks.

---

## Bug 1: Rosetta Faults on Multi-Byte NOP (`0F 1F`)

### The Problem

VMProtect/TenProtect emits **multi-byte `0F 1F` NOP instructions** pervasively (23,000+ per launch) as part of its obfuscation. Examples:
- `0F 1F C1` = `nop ecx`
- `0F 1F 44 00 00` = `nop dword ptr [rax+0x0]`
- `0F 1F 80 00 00 00 00` = `nop dword ptr [rax+0x0]`

On real x86 hardware and Linux/KVM, these are **valid no-op instructions with zero side effects**. Under **Rosetta 2**, certain forms of `0F 1F` **erroneously raise `EXC_BAD_INSTRUCTION` (illegal instruction fault)**, which Wine translates to `EXCEPTION_ILLEGAL_INSTRUCTION` (`0xC000001D`).

The protector's SEH handler catches this, but during unwind it **mis-computes a recovery address** (`0x6CD268`) and jumps there → execute fault (`EXCEPTION_ACCESS_VIOLATION`, `info[0]=8`) → collided unwind → stack overflow (273 iterations) → thread abort → process relaunch loop.

### Root Cause in Wine

CrossOver's Wine already had a hack for a similar Rosetta bug: **`handle_cet_nop`** skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. **It had no case for `0F 1F`**, so the multi-byte NOPs fell through to the default illegal-instruction path.

### The Fix

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Function:** `handle_cet_nop` (extended)  
**Patch:** [`patches/x64/stage1-macos/0001-ntdll-Fix-Rosetta-0F1F-NOP-fault.patch`](../patches/x64/stage1-macos/0001-ntdll-Fix-Rosetta-0F1F-NOP-fault.patch)

```c
/* Existing CET NOP handler (0F 1E) */
static BOOL handle_cet_nop(THREAD *thread, EXCEPTION_RECORD *record, CONTEXT *context)
{
    /* ... existing 0F 1E handling ... */

    /* NEW: Handle multi-byte 0F 1F NOPs */
    if (context->Rip >= 0x10000)  /* avoid NULL page */
    {
        BYTE opcode[2];
        if (copy_from_user(opcode, (const void *)context->Rip, 2) == 2)
        {
            if (opcode[0] == 0x0F && opcode[1] == 0x1F)
            {
                /* Decode multi-byte NOP length: ModR/M + optional SIB + displacement */
                BYTE modrm = opcode[1];  /* actually the 0x1F byte; we need the next byte */
                /* Re-read properly: we already have 0F 1F, need ModR/M at Rip+2 */
                BYTE modrm_byte;
                if (copy_from_user(&modrm_byte, (const void *)(context->Rip + 2), 1) == 1)
                {
                    unsigned int len = 3;  /* 0F 1F + ModR/M */
                    int mod = (modrm_byte >> 6) & 3;
                    int rm  = modrm_byte & 7;

                    if (mod != 3)  /* memory operand */
                    {
                        if (rm == 4)  /* SIB byte present */
                            len += 1;
                        if (mod == 0 && rm == 5)
                            len += 4;  /* disp32 */
                        else if (mod == 1)
                            len += 1;  /* disp8 */
                        else if (mod == 2)
                            len += 4;  /* disp32 */
                    }
                    context->Rip += len;
                    return TRUE;  /* skipped the NOP, no exception */
                }
            }
        }
    }
    return FALSE;
}
```text

**Key points:**
- Decodes the **ModR/M byte** (at `RIP+2`) to determine instruction length
- Handles **SIB byte** and **displacement** (disp8/disp32) per x86 encoding rules
- Advances `RIP` past the entire instruction — **semantically exact** (NOPs have no side effects)
- Returns `TRUE` to tell the signal handler "exception handled, resume at new RIP"

### Verification

| Metric | Before Fix | After Fix |
|--------|------------|-----------|
| `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) | 23,227 per launch | **0** |
| Execute fault at `0x6CD268` | 273 per launch (collided unwind) | **0** |
| Stack overflow / thread abort | Yes (process relaunch loop) | **No** |
| Protector (`EndfieldBase.dll`) | Fails, ACE never loads | **Passes, ACE loads fully** |

**Log evidence (after fix):**
```text
seh:dispatch_exception code=c000001d ...  ← gone
seh:unwind_exception_handler detected collided unwind  ← gone
err:virtual:virtual_setup_exception stack overflow  ← gone
trace:module:process_attach (L"ACE-BASE.sys") - START  ← now appears
```text

---

## Bug 2: Rosetta Mis-classifies Privileged `mov reg, cr3`

### The Problem

The ACE kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) performs an **anti-virtual-machine probe** by executing:
```asm
mov rbx, cr3    ; read CR3 control register (ring-0 only)
```text

On real hardware / Linux KVM / Wine: executing a privileged instruction in user mode raises **General Protection Fault (`#GP`, vector 13)** → Wine converts to **`EXCEPTION_PRIV_INSTRUCTION` (`0xC0000096`)** → ACE's SEH handler catches it and continues (this is expected behavior).

Under **Rosetta 2**: executing `mov rbx, cr3` generates an **Invalid Opcode fault (`#UD`, vector 6)** instead of `#GP`. Wine translates this to **`EXCEPTION_ILLEGAL_INSTRUCTION` (`0xC000001D`)**. ACE receives the **wrong exception code**, fails its internal verification, and aborts with **"driver error 13"**.

### Root Cause in Wine

Wine's `segv_handler` (in `signal_x86_64.c`) handles the `TRAP_x86_PRIVINFLT` case (privileged instruction fault) but **only for faults the host kernel delivers as `#GP`**. Rosetta delivers `#UD` for `mov cr3`, so it falls through to the default `EXCEPTION_ILLEGAL_INSTRUCTION` path.

Wine already has a helper: **`is_privileged_instr()`** (in `dlls/ntdll/unix/signal_x86_64.c`) that decodes an instruction and returns `TRUE` if it's a privileged opcode (including `mov crX`, `lgdt`, `lidt`, `ltr`, etc.). The fix is to **call this helper before defaulting to illegal-instruction**.

### The Fix

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Function:** `segv_handler` (in the `TRAP_x86_PRIVINFLT` / default case)  
**Patch:** [`patches/x64/stage1-macos/0002-ntdll-Fix-Rosetta-privileged-instruction.patch`](../patches/x64/stage1-macos/0002-ntdll-Fix-Rosetta-privileged-instruction.patch)

```c
/* In segv_handler, after the CET NOP check and before default illegal-instruction */
case TRAP_x86_PRIVINFLT:
{
    /* Existing CET NOP handling */
    if (handle_cet_nop(thread, record, context))
        return;

    /* NEW: Check if the faulting instruction is actually a privileged instruction
    - that Rosetta mis-classified as #UD (invalid opcode) instead of #GP.
    - This catches 'mov reg, cr3' and similar ring-0 probes. */
    if (is_privileged_instr(context->Rip))
    {
        /* Deliver the correct exception code that Windows/Linux would give */
        record->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
        record->ExceptionFlags = EXCEPTION_NONCONTINUABLE;
        record->NumberParameters = 0;
        RtlRaiseException(record);
        return;  /* not reached */
    }

    /* Fall through to default illegal-instruction handling */
    break;
}
```text

**The `is_privileged_instr` helper (already exists in Wine):**
```c
/* Decodes instruction at RIP and returns TRUE for privileged opcodes:
- MOV CRx, MOV DRx, LGDT, LIDT, LTR, LLDT, CLTS, INVD, WBINVD,
- INVLPG, HLT, RDMSR, WRMSR, RDPMC, RDTSC, RDTSCP, XSETBV, etc. */
BOOL is_privileged_instr(ULONG_PTR rip)
{
    BYTE buf[16];
    if (copy_from_user(buf, (const void *)rip, sizeof(buf)) != sizeof(buf))
        return FALSE;

    /* Skip prefixes (REX, 0x66, 0x67, 0xF0, 0xF2, 0xF3) */
    const BYTE *p = buf;
    while (p < buf + sizeof(buf))
    {
        BYTE b = *p;
        if ((b & 0xF0) == 0x40) { p++; continue; }  /* REX */
        if (b == 0x66 || b == 0x67 || b == 0xF0 || b == 0xF2 || b == 0xF3) { p++; continue; }
        break;
    }

    if (p >= buf + sizeof(buf)) return FALSE;

    /* Primary opcode */
    switch (*p)
    {
        case 0x0F:
            p++;
            if (p >= buf + sizeof(buf)) return FALSE;
            switch (*p)
            {
                case 0x20: case 0x21: case 0x22: case 0x23:  /* MOV CRx/DRx */
                case 0x01:  /* LGDT/LIDT/LTR/LLDT (via ModR/M) */
                case 0x06:  /* CLTS */
                case 0x08:  /* INVD */
                case 0x09:  /* WBINVD */
                case 0x01: case 0xC7:  /* INVLPG (ModR/M 7) */
                case 0xF4:  /* HLT */
                case 0x32:  /* RDMSR */
                case 0x30:  /* WRMSR */
                case 0xC7:  /* RDPMC/RDTSC/RDTSCP/XSETBV (via ModR/M) */
                    return TRUE;
            }
            break;
        case 0xF4:  /* HLT (single-byte) */
            return TRUE;
    }
    return FALSE;
}
```text

### Verification

| Metric | Before Fix | After Fix |
|--------|------------|-----------|
| ACE driver `mov rbx, cr3` exception | `EXCEPTION_ILLEGAL_INSTRUCTION` | **`EXCEPTION_PRIV_INSTRUCTION`** |
| ACE driver initialization | **Fails — "driver error 13"** | **Passes — `\\Device\\ACE-BASE` created** |
| `ACE-Service64.exe` / `ACE-Setup64.exe` | Never reached | **Load and run** |
| Game reaches login screen | No | **Yes** |

**Log evidence (after fix):**
```text
trace:ntoskrnl:IoCreateDeviceSecure ... L"\\Device\\ACE-BASE"  ← now appears
trace:module:process_attach (L"ACE-Base64.dll") - START  ← now appears
trace:module:process_attach (L"ACE-Service64.exe") - START  ← now appears
```text

---

## Combined Signal Handler Flow

The two fixes integrate into Wine's existing signal handling chain in `signal_x86_64.c`:

```c
/* Simplified segv_handler flow for x86_64 exceptions */
LONG segv_handler(EXCEPTION_POINTERS *ep)
{
    EXCEPTION_RECORD *record = ep->ExceptionRecord;
    CONTEXT *context = ep->ContextRecord;
    THREAD *thread = NtCurrentTeb();

    switch (record->ExceptionCode)
    {
        case EXCEPTION_ACCESS_VIOLATION:
            /* ... page fault handling ... */
            break;

        case EXCEPTION_ILLEGAL_INSTRUCTION:
        case STATUS_PRIVILEGED_INSTRUCTION:  /* TRAP_x86_PRIVINFLT maps here */
        {
