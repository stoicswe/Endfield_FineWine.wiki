# Linux vs macOS Comparison — Endfield_FineWine

> **Section:** Project History  
> **Status:** Research archive — documents the critical discovery that shaped the project's two-stage fix strategy.  
> **Related:** [12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md) · [13-working-solution.md](../project-information/13-working-solution.md) · [02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md)

---

## 1. Overview

This page compares how **Arknights: Endfield** fails on Linux (where dw-proton fixes exist) versus macOS under CrossOver (where the project began). It answers the central question that guided early research:

> *Was there a Linux log that prompted the dw-proton fix, and does that fix address our macOS crash?*

**Verdict:** The dw-proton patches are **necessary-but-not-sufficient** on macOS. The macOS blocker is an **earlier, macOS-specific failure** that no public Linux report shows and that dw-proton does not fix by itself.

---

## 2. The Two-Stage Failure Model

Endfield's startup can be divided into two independent stages. Understanding which stage fails on which platform is the key to the entire porting strategy.

```mermaid
flowchart TD
    Start["Game Launch"] --> Stage1["STAGE 1 — Protector self-check<br/>tpshell / EndfieldBase.dll<br/>(VMProtect / TenProtect)"]
    Stage1 -->|Linux: PASSES| Stage2["STAGE 2 — ACE init<br/>ace-base.sys shim + dispatcher detection<br/>+ timing checks"]
    Stage1 -->|macOS: FAILS HERE| DeadEnd["Stack overflow → process relaunch loop"]
    Stage2 -->|Linux: fails on stock Wine| DwProton["dw-proton b816be489 fixes this"]
    Stage2 -->|macOS: UNREACHED| Blocked["Never reached — stage 1 blocks first"]
```javascript

| | Linux (what dw-proton fixes) | macOS / CrossOver (our failure) |
|---|---|---|
| **Where it dies** | **After** the protector runs and **after** ACE loads (`\Device\ACE-BASE` created, DXVK/Vulkan up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (`c0000005`) execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `collided unwind` ×273 → `stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | Not observed (needs `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes — the whole failure | Never emitted |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | N/A — we die before any ntoskrnl call |

**No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

---

## 3. Linux Failure Samples That Prompted the dw-proton Fix

These are the real, documented Linux failures that dw-proton commit `b816be489` was written to address.

| Source | The Linux failure | Stage |
|---|---|---|
| **WineHQ bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

On Linux the game gets **far**: WineHQ 59411's log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\Device\ACE-BASE"`), DXVK/Vulkan initializing on the GPU, and only *then* a clean Wine "unimplemented function … aborting" (a graceful missing-export relay abort → winedbg).

These are the failures dw-proton's commit fixes:
- Its ntoskrnl **em-backports** include `PsGetProcessImageFileName` (the exact 59411 blocker).
- Its int3 `KiUser*Dispatcher` spoof handles the tpshell Wine-detection stage.

---

## 4. Stage 1 Deep Dive — The macOS-Specific Protector Fault

On macOS, execution never reaches ACE. The failure happens inside `EndfieldBase.dll`, the game's VMProtect/TenProtect "tpshell" anti-tamper layer.

### What the trace shows

From the decisive capture on Apple M3, macOS 26.5.2, CrossOver 26.3 / 27-Preview:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```text

### The failure sequence

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` runs heavy anti-debug / environment probing via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:
  - `0x07` — **ProcessDebugPort** (anti-debug) — 21 hits
  - `0x1a` — **ProcessWow64Information** (arch/env detection) — 71 hits
  - `0x22` — **ProcessExecuteFlags** (DEP state) — 137 hits
  - `0x0c` — (debug/priority-related) — 350 hits
3. Execution **jumps to an invalid address `0x6CD268`** and tries to execute it → `EXCEPTION_ACCESS_VIOLATION` (`c0000005`) with `info[0]=8` (an **execute**/DEP fault, not a data read).
4. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on one thread until `virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

### Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` not surviving Wine's exception-dispatch/unwind implementation. Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers; when Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops.

That is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches. So the macOS failure is **the same family** as the Linux one, and **user-space-addressable**.

---

## 5. Stage 2 Deep Dive — ACE Init (Unreached on macOS)

Stage 2 is what dw-proton actually fixes on Linux. It involves:

1. **ntoskrnl.exe em-backports** — implementing/stubbing kernel functions ACE's driver calls (e.g. `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, and ~a dozen more).
2. **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`) — returning a naked `int3` stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to defeat ACE's dispatcher-hook / environment probe.
3. **`NtDelayExecution` via QPC timing** (`ntdll.so`) — replacing relative waits with high-resolution QueryPerformanceCounter spin loops to avoid anti-cheat timeouts.

On macOS, **none of this is reached** because Stage 1 kills the process first. The dw-proton port is staged but blocked behind Stage 1.

---

## 6. Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault / exception-trampoline scheme:

### Hypothesis 1 — Rosetta 2 translation of self-modifying / exception-based code (leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2 — Wine-on-macOS exception delivery vs Linux signals (leading)

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### Hypothesis 3 — Address-space / preferred-base contention (weaker)

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc). If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. (Weaker because Linux relocates too.)

> These are deep, macOS-specific Wine/Rosetta issues. This is the frontier of the project and the hard part. It does *not* make the project impossible (it's a compatibility bug, not a kernel-anti-cheat wall), but it is unsolved and may be difficult.

---

## 7. What This Means for the Project Plan

The discovery reshaped the roadmap into two stages:

| Stage | Focus | Status | Depends On |
|---|---|---|---|
| **Stage 1** | `EndfieldBase.dll` `0x6CD268` protector fault | **Critical path** | Custom instrumented Wine + swap pipeline |
| **Stage 2** | dw-proton port (ntoskrnl backports, int3 spoof, QPC timing) | Deferred | Stage 1 cleared first |

**Immediate next actions:**
1. Build + swap a vanilla 64-bit CrossOver Wine to prove parity (milestone 4).
2. Run the Stage 1 experiments in [12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md).
3. Apply the int3 spoof to discriminate whether it's the missing tpshell patch or a genuinely macOS-specific residual.

**Honest expectation:** Stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments are (a) getting a custom Wine building and swapping cleanly, then (b) bisecting whether it's the exception-delivery path or Rosetta by testing targeted Wine exception/unwind changes.

---

## 8. Ruled Out / Not Our Bug

| Item | Why it's not the blocker |
|---|---|
| **Missing `ntoskrnl` export abort** | Never emitted on macOS — we die before any ntoskrnl call. |
| **Categorical ACE force-quit** | Milestone 1 evidence downgrades this risk. The actual failure is a user-space exception loop, not a kernel wall. |
| **`RyuConnor/Arknights_Endfield-Fix`** | Windows-side PowerShell workaround for a *different* null-pointer crash in the Qt launcher `PlatformProcess.exe`. Not our `EndfieldBase.dll` game-process fault. |
| **`msimg32.dll.AlphaBlend` abort** | Documented in GE-Proton #433 on Linux, but not observed in our macOS traces. May be co-occurring; see [01-ace-anticheat-and-endfield.md](../project-information/01-ace-anticheat-and-endfield.md). |

---

## 9. Practical Examples

### 9.1 Capturing the failure on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise. An exported `WINEDEBUG` never reaches Wine.

**Working capture method (baked into `scripts/01-capture-failure.sh`):**

```bash

# Full log: wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$T
