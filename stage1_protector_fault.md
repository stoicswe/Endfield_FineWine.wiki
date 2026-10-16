# Stage 1 Protector Fault — Endfield_FineWine Wiki

## Project History: Stage 1 Protector Fault Investigation and Resolution

**Last updated:** 2026-09-23

---

### Overview

This document chronicles the investigation and resolution of the **Stage 1 Protector Fault** — the critical blocker that prevented Arknights: Endfield from launching on Apple Silicon macOS under CrossOver Wine. This fault existed in `EndfieldBase.dll` (Tencent TenProtect "tpshell" runtime, VMProtect-style anti-tamper) and was the first of two stages blocking the game, preceding the ACE anti-cheat layer.

**Status:** ✅ **Solved** (2026-07-14). The fault is fixed by the `0F 1F` NOP-skip in `patches/stage1-macos/`; the outcome and final patch set are documented in [13-working-solution.md](13-working-solution.md).

---

### 1. The Problem

#### 1.1 Symptom

When launching Arknights: Endfield via CrossOver on Apple Silicon macOS, the game process would crash inside `EndfieldBase.dll` with a repeated execute-fault pattern:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```bash

The game would loop **273×** `c0000005` (execute-access violation) on one thread until stack exhaustion, then relaunch — the anti-tamper watchdog/re-exec behavior.

#### 1.2 Context

- **Protector:** `EndfieldBase.dll` (Tencent TenProtect "tpshell" runtime, VMProtect-style anti-tamper; 35 MB image, 27 MB `.tvm0` VM section)
- **Platform:** Apple Silicon Mac (M3, macOS 26.5.2), CrossOver 26.3.0, Wine x86_64 under Rosetta 2
- **Failure point:** Before ACE loads — inside the protector's exception-based obfuscation
- **Expected behavior on Windows/Linux:** The protector executes its exception-based control flow correctly and proceeds to ACE initialization.

---

### 2. Investigation

#### 2.1 Capturing the Failure Signature

The milestone-1 capture (2026-07-14) used CrossOver's debug logging:

```bash

# Full log with CrossOver's wrapper channels + requested debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-launch.log
```bash

Key excerpts from `~/endfield-debug/20260714-152216/cxlog.txt` (76,837 lines):

```html
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```bash

#### 2.2 Two-Stage Model

The failure splits into two distinct stages:

```bash
STAGE 1 — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
  ├─ Linux:  PASSES. The relocated protector executes its exception-based
  │          control flow correctly and proceeds to ACE init.
  └─ macOS:  FAILS HERE. Execute-fault at 0x6CD268 → collided-unwind loop
            → stack overflow. ← WE ARE STUCK HERE. Not fixed by dw-proton.

STAGE 2 — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
  ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
  │          → THIS is what dw-proton b816be489 fixes.
  └─ macOS:  UNREACHED — we never get here.
```text

---

### 3. Root Cause Analysis

#### 3.1 The Faulting Instruction

Instrumentation captured the faulting bytes inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM):

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it has no case for `0F 1F`.** So our NOP fell through to `c000001d`.

VMProtect emits `0F 1F` NOPs pervasively (23,227 of them fire in one launch), and each one Rosetta rejects.

#### 3.2 The Collided-Unwind Loop

The exception sequence:

1. Before the `0x6CD268` execute-fault, the first exception is `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM).
2. The protector's SEH handler processes it and, during its unwind, jumps to `0x6CD268` → the collided-unwind loop → stack overflow.
3. `0x6CD268` is the protector's mis-computed recovery from an illegal instruction; the illegal instruction is the root cause.
4. On Linux, the `jmp` succeeds and control proceeds to ACE init; on macOS it re-faults forever.

#### 3.3 Prior Art

**WineHQ Bug 45083** — a VMProtect-3.x 64-bit app (MetaTrader 5) that **runs fine on Linux Wine but faults on macOS Wine** with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly** until this project.

---

### 4. The Fix

#### 4.1 The Patch

Added a `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it:

```c
/* New case for 0F 1F multi-byte NOP */
case 0x1
