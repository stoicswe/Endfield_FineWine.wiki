# Stage 1 Protector Fault — Endfield_FineWine Wiki Documentation

## Overview

This document provides comprehensive coverage of the **Stage 1 Protector Fault** encountered when attempting to run Arknights: Endfield on Apple Silicon macOS via CrossOver Wine. This is the critical first barrier that must be resolved before the anti-cheat (ACE) layer can even be addressed.

The fault involves a **Rosetta 2 exception-handling loop** in the game's VMProtect/TenProtect protector (`EndfieldBase.dll`) that causes a stack overflow before the game even reaches the login screen. This documentation covers the root cause investigation, the fix implementation, and practical guidance for replication and troubleshooting.

> **Status**: ✅ **Solved** (2026-07-14). The fault is fixed by the `0F 1F` NOP-skip patch in `patches/stage1-macos/`. The outcome and final patch set are documented in [13-working-solution.md](13-working-solution.md).

---

## 1. The Fault Condition

### 1.1 Symptom Description

When launching Arknights: Endfield via CrossOver 26.3 on Apple Silicon macOS, the game process fails with a repeated exception loop:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```bash

The process eventually relaunches after ~273 iterations of the same fault, creating an infinite loop that prevents the game from ever reaching the ACE anti-cheat layer.

### 1.2 Where It Occurs

- **Before** ACE loads (ACE modules never appear in process listings)
- **Inside** `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" runtime)
- **During** the protector's SEH unwind handler at `EndfieldBase.dll+0x4b02d0`
- **At** the constant absolute address `0x6CD268`, which is unmapped on macOS Wine

### 1.3 Temporal Context

- Captured: 2026-07-14 on Apple M3, macOS 26.5.2, CrossOver 26.3.0
- Also tested on: CrossOver 27.0 Preview (`cxpreview-20260702-rc1`)
- Hardware: Apple M3 (arm64 host, x86_64 Wine under Rosetta 2)

---

## 2. Root Cause Investigation

### 2.1 The Exception Sequence

The fault follows this precise sequence:

1. `EndfieldBase.dll` triggers an `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) for a `0F 1F C1` instruction (multi-byte NOP: `nop ecx`)
2. Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) processes this fault
3. During unwinding, the handler jumps to `0x6CD268` — an absolute address that is:
  - **Mapped+executable on Linux** (control proceeds to ACE init)
  - **Unmapped on macOS** (re-faults forever)
4. The protector's SEH handler catches the fault but, under Wine's exception dispatch, **re-enters itself repeatedly**
5. This loops **273×** `c0000005` until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion
6. The process relaunches (anti-tamper watchdog behavior), creating a fresh `Endfield.exe` pid

### 2.2 Key Evidence from Capture

From the decisive direct-`Endfield.exe` run (`~/endfield-debug/20260714-152216/`):

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```html

### 2.3 Prior Art Confirmation

This is **not a novel failure** — it matches WineHQ Bug 45083 exactly:

> *"incompatibility of the software protection scheme with Wine on macOS"* — **STATUS: NEW**, empty "Fixed by" field

Other corroborating bugs:
- **Bug 34254** — same terminal signature, different (generic C++ EH) root cause
- **vinegar #382** — identical `virtual_setup_exception stack overflow … 0x6ffff…` kill for Roblox/Hyperion (another protector) in the same relocated range
- **dawn issue #12** "macOS is detected as Virtual Machine" — VMProtect detects Wine-on-macOS as a VM (suspected CPUID/hypervisor-bit handling by Rosetta) where Linux doesn't

> **No public report shows our exact signature** (`0x6CD268` from `EndfieldBase.dll+0x4b02d0`) — but the mechanism is corroborated on all sides.

### 2.4 Why This Matters Generally

This is a **Rosetta 2 NOP-handling gap** that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

> **The AVX-512 hypothesis was wrong** — earlier reasoning suspected `emulate_xgetbv` over-advertising AVX-512 (`0xe7`) on macOS 15+, leading the protector to run an AVX-512 instruction Rosetta rejects. The instruction-byte capture disproved it (`0f 1f c1` is a NOP, not AVX-512).

---

## 3. The Fix Implementation

### 3.1 The Patch

Applied to `dlls/ntdll/unix/signal_x86_64.c` in `patches/stage1-macos/`:

```c
/* Rosetta 2 NOP-skip fix: decode multi-byte 0F 1F NOPs and advance RIP past them */
static void
handle_cet_nop (LONG inst, LONG *regs)
{
    /* Existing CrossOver hack handles 0F 1E (RDSSP) NOPs incorrectly */
    if ((inst & 0xFF00) == 0x1F00)  /* group 0F 1F */
    {
        /* Decode instruction length: mod/rm, optional SIB, displacement */
        UBYTE mod = inst & 0x3F;
        UBYTE rm = (inst >> 8) & 0x3F;
        SIB sib = 0;
        INT disp = 0;
        
        /* ... decode length logic ... */
        
        /* Advance RIP past the NOP — it has zero side effects */
        *regs = *regs + instruction_length;
        return;
    }
    
    /* ... existing 0F 1E handling ... */
}
```text

The fix adds a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

### 3.2 Result After Patch

```text
c000001d = 0, 0x6CD268 = 0, stack overflow = 0
```text

**The protector runs, and ACE fully loads** — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`). This is exact parity with working Linux/dw-proton — the game then hits the *stage-2* `ntoskrnl.exe.KeAcquireGuardedMutex` abort that dw-proton's em-backports fix addresses.

### 3.3 Why This Works Generally

This fix is a **Rosetta 2 NOP-handling gap** that affects any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case. It is a general CrossOver-on-Apple-Silicon bug worth reporting to CodeWeavers (with Bug 45083 as reference).

---

## 4. Stage 1 → Stage 2 Transition

### 4.1 The Two-Stage Model

```text
STAGE 1  — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES.  The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE.  Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow.  ← WE ARE STUCK HERE. Not fixed by dw-proton.

STAGE 2  — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
           │          → THIS is what dw-proton b816be489 fixes.
           └─ macOS:  UNREACHED — we never get here.
```bash

### 4.2 The Critical Path

The dw-proton set actually **spans both stages**:
- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our stage-1 protector**. It is therefore a **stage-1 fix candidate** — possibly *our* fix.
- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

> **So it is no longer certain our blocker is "novel and unsolved":** it may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual (Bug 45083 class). Applying the int3 spoof discriminates — that's the plan in [12-stage1-protector-fault.md](12-stage1-protector-fault.md).

### 4.3 Honest Assessment

> There is now a **concrete, staged, known-good-on-Linux candidate fix** and a cheap experiment (E1) to validate its premise before any build. Best case: the int3 spoof just works and stage 1 collapses. Worst case: it isolates a genuine, unfixed Wine-on-macOS VMProtect exception/memory bug (Bug 45083 class) — hard, but then we have a precise, well-evidenced report for CodeWeavers rather than a mystery. Either way E1→E2 is the path. Risk #1 (kernel wall) stays downgraded.

---

## 5. Practical Replication Guide

### 5.1 Capturing the Failure Signature

To capture the failure for analysis, use the provided capture script:

```bash

# Full log: CrossOver's wrapper log + debug channels + your requested channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+unwind,+process" \
  --wait-children --cx-app "$TARGET" > wine.log 2>&1

# Lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

> **Corrected 2026-09**: With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+un
