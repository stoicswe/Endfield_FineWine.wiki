# Linux vs macOS Comparison

> **Project History · Endfield_FineWine**
>
> This page documents the log-sample comparison between Linux (where the dw-proton fix is known to work) and macOS (where the game was initially blocked by an earlier, macOS-specific fault). It explains why the dw-proton patches are **necessary-but-not-sufficient** for the macOS port.

---

## Overview

When researching how to bring *Arknights: Endfield* to macOS, the central question was: **does the Linux fix (dw-proton) address the macOS crash?** The answer is nuanced — the dw-proton patches span two distinct failure stages, and macOS was stuck on the earlier stage.

| Platform | Failure Stage | Failure Type | Fixed By |
|---|---|---|---|
| **Linux** (stock Wine) | Stage 2 — ACE init | Clean `unimplemented function ntoskrnl.exe.X` abort | dw-proton `b816be489` |
| **macOS** (stock CrossOver) | Stage 1 — Protector (`EndfieldBase.dll`) | `EXCEPTION_ACCESS_VIOLATION` → collided unwind → stack overflow | Rosetta NOP fix + int3 spoof |

**Bottom line:** The dw-proton patches are required for macOS too, but they are not sufficient — a macOS-specific stage-1 fault must be cleared first.

---

## The Two-Stage Model

Arknights: Endfield's launch sequence has two independent hurdle stages. The comparison below shows where each platform fails.

```bash
STAGE 1  — Protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES.  The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE.  Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow.  ← THE macOS BLOCKER (now SOLVED)
STAGE 2  — ACE init (ace-base.sys + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
           │          → THIS is what dw-proton b816be489 fixes.
           └─ macOS:  UNREACHED initially — but once stage 1 is cleared, the same
                      stage-2 patches are needed (and work).
```bash

### Why this matters for the port

The dw-proton patch set actually **spans both stages** — a distinction that took careful analysis to see:

- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll`** — this is a **stage-1 fix candidate** and became part of the macOS solution.
- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — needed once stage 1 is cleared.
- The **`NtDelayExecution` QPC patch** is a stage-2 timing fix.

---

## Linux Failure Signatures (What dw-proton Fixes)

These are the documented failures that prompted the dw-proton fix commit `b816be489`. All are **clean, single-thread aborts** that occur *after* the protector runs and *after* ACE loads.

| Source | Environment | Failure | Stage |
|---|---|---|---|
| **WineHQ bug 59411** | Ubuntu 25.04, wine-11.2-staging | `unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | late (ACE loaded) |
| **dwproton issue #30** | Endfield CN | `unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | late |
| **GE-Proton issue #433** | GE-Proton 10-29/10-30 | `unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**Key observation:** On Linux, the game gets *far*. WineHQ 59411's log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\Device\ACE-BASE"`), DXVK/Vulkan initializing on the GPU, and only *then* a clean Wine "unimplemented function … aborting" (a graceful missing-export relay abort → winedbg).

These are the failures dw-proton's commit `b816be489` fixes:
- Its ntoskrnl **em-backports include `PsGetProcessImageFileName`** (the exact 59411 blocker)
- Its int3 `KiUser*Dispatcher` spoof handles the tpshell Wine-detection stage

---

## macOS Failure Signature (The Original Blocker)

Captured 2026-07-14 on Apple M3, macOS 26.5.2, CrossOver 26.3.0 and 27.0 Preview. Full trace at `~/endfield-debug/20260714-152216/cxlog.txt`.

### What actually happens (direct `Endfield.exe` launch)

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

   | Class | Meaning | Hits |
   |---|---|---|
   | `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
   | `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
   | `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
   | `0x0c` | (debug/priority-related) | 350 |

3. Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault). `rip == 0x6CD268`.
4. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log).

### One-line trace excerpts

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```javascript

---

## Side-by-Side Comparison

| | Linux (what dw-proton fixes) | **Our macOS (CrossOver 26/27)** |
|---|---|---|
| **Where it dies** | **After** the protector runs and **after** ACE loads (`\Device\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | **Clean** `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005)** execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed in initial capture** — but NOT logged (needs `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A** — we die before any ntoskrnl call |
| **Public report of this signature?** | Yes (WineHQ 59411, dwproton #30, GE #433) | **No** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop in any public Linux report |

> ⚠️ **No public Linux/Proton report shows our macOS signature.** It is CrossOver/macOS-x86_64-specific.

---

## Why Does Stage 1 Pass on Linux but Fail on macOS?

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So "it got relocated" is **not** the differentiator — Linux relocates it too and the protector still runs.

The macOS-specific factors that break the protector's execute-fault/exception-trampoline scheme:

### 1. Rosetta 2 translation of the protector's exception-based / self-modifying code ⭐ [leading hypothesis]

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

**This was confirmed as the root cause:** Rosetta 2 raises an illegal-instruction fault on multi-byte `0F 1F` NOPs that VMProtect emits pervasively (23,227+ per launch). Wine's `segv_handler` had a CrossOver hack `handle_cet_nop` that skips CET-space `0F 1E` (RDSSP) NOPs — but it had **no case for `0F 1F`**. Each NOP fell through to `c000001d` (`EXCEPTION_ILLEGAL_INSTRUCTION`), which the protector's SEH handler mis-computed a recovery target from, eventually jumping to the invalid `0x6CD268`.

**The fix** (`patches/stage1-macos/`, applied to `dlls/ntdll/unix/signal_x86_64.c`): add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

### 2. Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals

The `collided unwind` loop is generic Wine ntdll unwind code (introduced in Wine 5.10). macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers. `[confidence: medium]`

### 3. Preferred-base contention specific to CrossOver's macOS address space

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc). If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. `[weaker — Linux relocates too]`

---

## The macOS Solution (Stage 1 — Now Solved)

The macOS stage-1 blocker was resolved with **two Rosetta 2 bug fixes** plus the **dw-proton int3 spoof**, all deployed via surgical module swap into CrossOver:

### Fix 1: Rosetta `0F 1F` NOP skip

In `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case), alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks:

```c
// Add a case for multi-byte NOPs (0F 1F) that Rosetta 2 wrongly faults on
case 0x1F: {
    // Decode the multi-byte NOP length (modrm + optional SIB + displacement)
    // and advance RIP past it — zero side effects
    ...
    break;
}
```text

### Fix 2: Rosetta privileged-instruction classification

ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH expects. Under Rosetta it arrives as an *invalid-opcode* fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE failed with driver-error-13.

**Fix:** On the Rosetta path, call Wine's existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux behavior).

### Fix 3: dw-proton int3 spoof (ported from Linux)

In `dlls/kernel32/module.c` `get_proc_address()`, when the process is `Endfield.exe` and it resolves **`KiUserApcDispatcher`** or **`KiUserCallbackDispatcher`**, return a naked 4×`int3` (`0xCC`) stub instead of Wine's real dispatcher:

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    // matches Endfield.exe or EM-Win64-Shipping.exe
    // or force-enabled with PROTON_ENABLE_INT3_HACK=1
    ...
}
// In get_proc_address():
if (needs_int3_hack() &&
    (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
{ FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```javascript

**Why this plausibly fixes the stage-1 fault:** Wine's dispatchers differ from Windows in both address and prologue bytes. tpshell reads them and computes a branch target from their contents/address — under Wine it derives a *wrong constant target* (the shape of `0x6CD268`). The int3 stub short-circuits that computation with a controlled breakpoint the protector expects to catch in its own SEH.

---

## What the dw-proton Patches Fix on macOS (Stage 2 — Once Stage 1 is Cleared)

Once stage 1 is cleared, the game proceeds to ACE init and the same stage-2 failures seen on Linux appear. The dw-proton patches handle these:

| Patch | File | Purpose |
|---|---|---|
| **int3 `KiUser*Dispatcher` spoof** | `dlls/kernel32/module.c` | Defeat ACE's dispatcher probe (also a stage-1 fix) |
| **17 `ntoskrnl.exe` em-backports** | `dlls/ntoskrnl.exe/ntoskrnl.c` | Implement/stub kernel functions ACE's driver calls |
| **`NtDelayExecution` QPC timing** | `dlls/ntdll/unix/sync.c` | Reimplement relative waits using high-resolution QPC spin loops |

Full patch-level inventory: [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md).

---

## Key Takeaways

1. **The dw-proton patches are necessary for macOS, but not sufficient.** They fix stage 2 (ACE init), but macOS was stuck on
