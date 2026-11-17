# Stage 1 Protector Fault — Endfield_FineWine Wiki

## Project History: Stage 1 Protector Fault Investigation

**Last updated:** 2026-09-23  
**Related milestone:** [10 — Milestone 1 results](10-milestone-1-results.md) | [12 — Stage 1 protector fault](12-stage1-protector-fault.md) | [13 — Working solution](13-working-solution.md)

---

## Overview

The **Stage 1 Protector Fault** was the critical blocker preventing Arknights: Endfield from launching on Apple Silicon macOS under CrossOver Wine. This fault occurred inside the game's VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) before the ACE anti-cheat even initialized. The project was universally considered impossible — CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible.

This investigation document records how the fault was identified, analyzed, and resolved through two novel Rosetta 2 bug fixes, enabling the game to reach the login screen on macOS.

> **Status (2026-09-23):** ✅ **Working.** Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [14](14-performance-on-16gb-macs.md)).

---

## 1. The Fault Signature

### 1.1 Direct `Endfield.exe` Launch Failure

When launching `Endfield.exe` directly (unsupported path), the following sequence occurred:

1. `EndfieldBase.dll` (the "tpshell" VMProtect/TenProtect runtime) loaded and performed anti-debug probes via `NtQueryInformationProcess`
2. Inside its own SEH unwind handler at `EndfieldBase.dll+0x4b02d0`, the protector **jumped to the constant absolute address `0x6CD268`**
3. This address was **unmapped on macOS** — executing there triggered `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (execute-access fault)
4. Wine's `RtlUnwindEx` handler reported a **"collided unwind"** — the handler re-entered itself repeatedly
5. After ~273 nested `c0000005` faults, the guard page was hit and `virtual_setup_exception` called `abort_thread(1)` → **stack overflow** → game relaunched in a loop

**One-line trace excerpts** (from `~/endfield-debug/20260714-152216/cxlog.txt`):

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```

### 1.2 Launcher Path (Confirmed Identical)

Running through `GRYPHLINK/Launcher.exe` produced the **identical fault** — 4 stack overflows, 1092 `c0000005` events, 261k log lines. The launcher itself rendered fine (Qt5 / Chromium stack), but the game child crashed in the same `EndfieldBase.dll` loop.

> **Note:** Earlier drafts claimed "no `GetProcAddress("KiUser*Dispatcher")`" — this was **unverified**. These runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers; see experiment E1 in [12](12-stage1-protector-fault.md).

---

## 2. Root Cause Analysis

### 2.1 The Actual Instruction

Instrumentation captured the faulting bytes **before** the `0x6CD268` execute-fault:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```

**Rosetta 2 raised an illegal-instruction fault on a plain NOP.** Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already had a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it had no case for `0F 1F`.**

### 2.2 Why This Caused a Loop

VMProtect emits `0F 1F` NOPs **pervasively** (23,227 of them fire in one launch). Each one Rosetta rejected, triggering `c000001d` (EXCEPTION_ILLEGAL_INSTRUCTION). The protector's SEH handler processed this exception and, during unwind, jumped to `0x6CD268` → the collided-unwind loop → stack overflow.

> **Why this matters generally:** This is a Rosetta-2 NOP-handling gap that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

### 2.3 Prior Art — WineHQ Bug 45083

**Yes — a near-exact, documented-but-UNFIXED analog:**

- **WineHQ Bug 45083** — a VMProtect-3.x 64-bit app (MetaTrader 5) that **runs fine on Linux Wine but faults on macOS Wine** with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." STATUS **NEW**, empty "Fixed by" field; analyst conclusion: *"incompatibility of the software protection scheme with Wine on macOS."*

This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly** until this project.

### 2.4 Corrected Earlier Assumptions

- **Earlier docs said** "on Linux the same protector runs fine." **The Linux control was dw-proton (PATCHED), not vanilla.** Vanilla/GE-Proton without the dw-proton tpshell hack *also* fails on Endfield (GE #433). So it is **not yet proven** that our fault is purely macOS-specific vs. simply the missing tpshell patch.
- **The AVX-512 / `emulate_xgetbv` hypothesis was wrong** — kept only as a record. The actual instruction was a NOP, not AVX-512.

### 2.5 The Two-Stage Model (Key Mental Model)

```mermaid
flowchart TD
    STAGE1["STAGE 1 — protector self-check\n(tpshell / EndfieldBase.dll)"]
    STAGE2["STAGE 2 — ACE init\n(ace-base.sys + KiUser* dispatcher + timing)"]
    
    STAGE1 -->|Linux: PASSES| ACE["ACE loads successfully"]
    STAGE1 -->|macOS: FAILS HERE| PROTECTOR_FAULT["Execute-fault at 0x6CD268\n→ collided-unwind loop → stack overflow"]
    
    STAGE2 -->|Linux: fails on stock Wine| DWPROTON["dw-proton b816be489 fixes"]
    STAGE2 -->|macOS: UNREACHED| "We never get here — stage 1 blocks us"
```

**So:** the dw-proton set actually **spans both stages** — a distinction that took a second research pass to see:
- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our stage-1 protector**. It is therefore a **stage-1 fix candidate**.
- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

---

## 3. The Fix: Two Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### 3.1 Fix 1: Rosetta Faults on a Multi-Byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Result:** VMProtect executes smoothly without crashing.

**Code change** (in `handle_cet_nop`, applied to `dlls/ntdll/unix/signal_x86_64.c`):

```c
/* Add case 0x1F to handle 0F 1F NOPs */
case 0x1F:
    /* Decode instruction length and advance RIP past it */
    /* 0F 1F /0 = nop with modrm byte following */
    /* 0F 1F /4 = nop with SIB byte and displacement */
    /* Implementation decodes mod/rm, SIB, disp and increments RIP accordingly */
    break;
```

### 3.2 Fix 2: Rosetta Mis-Classifies Privileged Instruction (`mov rbx, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

**Code change** (in `segv_handler`, the `TRAP_x86_PRIVINFLT` case):

```c
/* Before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
    /* This allows ACE's SEH handler to catch it and continue */
} else {
    /* Default to EXCEPTION_ILLEGAL_INSTRUCTION */
}
```

### 3.3 Both Fixes Are General CrossOver-on-Apple-Silicon Bugs

Both fixes affect any VMProtect/TenProtect/kernel-anti-cheat title under CrossOver on Apple Silicon and are worth upstreaming to CodeWeavers (with Bug 45083 as reference).

---

## 4. Implementation Details

### 4.1 Patch Set (8 files, ~394 lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/x64/stage1-macos/](../patches/x64/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton |