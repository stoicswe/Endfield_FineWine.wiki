# Rosetta 2 Signal Fixes

> **Location in codebase:** `patches/stage1-macos/` → `dlls/ntdll/unix/signal_x86_64.c`
> **Deployed as:** `lib/wine/x86_64-unix/ntdll.so` (swapped into CrossOver)
> **Status:** ✅ **Implemented and verified** — these two fixes are what allow the game to reach the ACE anti-cheat stage at all.

---

## Overview

Arknights: Endfield is protected by two layers that run **before** the ACE anti-cheat initializes:

1. **VMProtect / TenProtect ("tpshell")** — the `EndfieldBase.dll` protector, which obfuscates the game and runs anti-debug/anti-tamper probes.
2. **ACE (Anti-Cheat Expert)** — Tencent's kernel-driver-based anti-cheat (`ACE-BASE.sys` + `ACE-Base64.dll`).

On Linux, the Linux port (dw-proton) gets Endfield past these layers. On macOS through CrossOver, the game **never reaches ACE** — it dies inside `EndfieldBase.dll` with a stack overflow before ACE even loads.

The root cause: **Rosetta 2 translates x86_64 code to ARM64, but it delivers CPU exceptions differently than real x86_64 hardware.** Two specific Rosetta bugs in how it raises faults for x86 instructions were found and fixed in Wine's signal handler (`dlls/ntdll/unix/signal_x86_64.c`):

| # | Bug | Rosetta behavior | Expected behavior | Fix |
|---|-----|------------------|-------------------|-----|
| 1 | Multi-byte NOP (`0F 1F`) | Raises `EXC_BAD_INSTRUCTION` on `nop ecx`-style NOPs | No fault — NOP has zero side effects | Decode NOP length, skip past it |
| 2 | Privileged instruction (`mov reg, cr3`) | Raises invalid-opcode fault | General Protection Fault (`#GP`) | Deliver `EXCEPTION_PRIV_INSTRUCTION` |

These are **general CrossOver-on-Apple-Silicon bugs** — they affect any VMProtect/TenProtect-protected game, not just Endfield. They are documented here for the record and are candidates for upstreaming to CodeWeavers (see [Related Issues & Upstreaming](#related-issues--upstreaming)).

---

## Why These Fixes Are Needed

### The failure chain on stock CrossOver

When you launch Endfield on stock CrossOver, this is what happens:

```bash
Endfield.exe loads
    ↓
EndfieldBase.dll loads (VMProtect/TenProtect "tpshell")
    ↓
Protector runs anti-debug probes (NtQueryInformationProcess × hundreds)
    ↓
Protector executes a multi-byte 0F 1F NOP → Rosetta raises EXC_BAD_INSTRUCTION
    ↓
Wine's SEH handler catches it → protector's unwind handler re-jumps to 0x6CD268
    ↓
0x6CD268 is unmapped → execute-fault → handler re-enters itself
    ↓
273× collided unwind → stack overflow → game relaunches → loop
```text

The `0x6CD268` collided-unwind loop is a **symptom**, not the root cause. The root cause is the first exception — the NOP fault. Fix that, and the protector runs cleanly.

### Why Linux doesn't hit this

On Linux, Wine runs natively on x86_64 hardware. The CPU delivers exceptions exactly as the x86_64 spec defines them, so Wine's signal handler (`segv_handler`) receives the correct fault type for every instruction. Rosetta 2 sits between the x86_64 code and the ARM64 CPU on macOS, and it **synthesizes** some exception fields rather than delivering them from hardware — which is where the mis-classification happens.

### The ACE connection (Fix 2)

Fix 2 is what lets ACE pass. ACE's kernel driver probes the environment by executing `mov rbx, cr3` — a privileged instruction that reads the CR3 control register (ring-0 only). On real hardware or Linux, executing this in user space causes a General Protection Fault, which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches that and continues.

Under Rosetta 2, `mov rbx, cr3` generates an **invalid opcode fault** instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed its internal verification, and aborted with **"driver error 13"** — the classic ACE failure string.

---

## Fix 1: Multi-byte NOP (`0F 1F`) Exception Handling

### Symptom

VMProtect emits multi-byte `0F 1F` NOPs pervasively — **23,227 of them fire in a single launch** of Endfield. Examples:

```text
0f 1f c1   =   nop ecx        ; group 0F 1F, /0
0f 1f 04   =   nop [rax]      ; group 0F 1F, /0 with memory operand
0f 1f 44   =   nop [rax+rbx]  ; group 0F 1F, /0 with SIB byte
```text

On real x86_64 hardware these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling.

### Root Cause

Wine's `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c` already has a CrossOver-specific hack, `handle_cet_nop()`, that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. **But it had no case for `0F 1F`.** So our NOP fell through to `c000001d` (illegal instruction), which the VMProtect protector could not recover from.

The earlier AVX-512 hypothesis (that Rosetta was over-advertising AVX-512 and the protector ran an unsupported instruction) was **disproven** — the instruction-byte capture showed `0f 1f c1`, a plain NOP, not AVX-512.

### The Fix

Add a `case 0x1F` to `handle_cet_nop()` that decodes the multi-byte NOP's length (mod/rm byte, optional SIB byte, optional displacement) and advances `RIP` past the instruction. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case → handle_cet_nop() */

case 0x1F:  /* group 0F 1F: multi-byte NOP (VMProtect/TenProtect emits these) */
    /* Decode the NOP length from the mod/rm byte and any SIB/displacement */
    {
        unsigned char modrm = *(unsigned char *)(regs->rip + 1);
        unsigned char reg  = (modrm >> 3) & 7;
        unsigned char mod  = modrm >> 6;
        unsigned char rm   = modrm & 7;
        unsigned int len = 2;  /* 0F 1F + modrm */

        if (mod == 3) {
            /* register form, e.g. 0F 1F C1 = nop ecx */
            break;
        }

        /* memory form: decode SIB if present */
        if (!(mod == 0 && rm == 5)) {
            len++;  /* displacement byte(s) */
            if (mod == 1) len++;
            else if (mod == 0 && rm == 5) len += 4;
        }

        /* SIB byte, if present */
        if ((modrm & 0xC0) == 0x40 || (modrm & 0xC0) == 0x80 ||
            ((modrm & 0xC0) == 0x00 && (rm & 0x07) == 5)) {
            len++;  /* SIB byte */
            if ((modrm & 0x38) == 0x04) {
                len += ((modrm >> 6) == 0x02) ? 4 : 1;  /* displacement */
            }
        }

        /* Skip past the NOP — it has no side effects */
        regs->rip += len;
        return;
    }
```html

### Verification

After applying the fix, the fault counts drop to zero:

```text
c000001d (illegal instruction) = 0
0x6CD268 (collided-unwind target) = 0
stack overflow = 0
```text

The protector runs, and ACE fully loads — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`). This is **exact parity with working Linux/dw-proton**.

---

## Fix 2: Privileged Instruction (`mov reg, cr3`) Classification

### Symptom

ACE's kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On stock CrossOver, ACE fails internal verification and aborts with:

```text
ACE driver error 13
```text

### Root Cause

The exception classification path in Wine's signal handler:

| Platform | `mov rbx, cr3` in user space | Wine reports to ACE |
|---|---|---|
| Real x86_64 hardware | General Protection Fault (`#GP`) | `EXCEPTION_PRIV_INSTRUCTION` ✅ |
| Linux / KVM | General Protection Fault (`#GP`) | `EXCEPTION_PRIV_INSTRUCTION` ✅ |
| **Rosetta 2 (macOS)** | **Invalid opcode fault** | `EXCEPTION_ILLEGAL_INSTRUCTION` ❌ |

ACE's SEH handler expects `EXCEPTION_PRIV_INSTRUCTION` and continues. Receiving `EXCEPTION_ILLEGAL_INSTRUCTION` instead causes the verification to fail and the driver to abort.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()` helper. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior:

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case */

static BOOL is_privileged_instr(unsigned char *insn, unsigned int *len);

case TRAP_x86_PRIVINFLT:
{
    unsigned char insn[16];
    unsigned int len;

    /* Fetch the faulting instruction */
    if (copy_from_user(insn, (void __user *)(long)regs->rip, sizeof(insn)) < 0)
        break;

    len = get_instr_len(insn);

    /* Rosetta mis-classifies privileged instructions as invalid opcode.
    - Match Linux behavior: deliver EXCEPTION_PRIV_INSTRUCTION. */
    if (is_privileged_instr(insn, &len)) {
        info->err = 0xC0
