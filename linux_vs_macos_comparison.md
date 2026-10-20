# Linux vs macOS Comparison

> **Section:** Project History  
> **Page:** `linux_vs_macos-comparison`  
> **Status:** Research record — documents the critical distinction between the Linux failure that dw-proton fixes and the earlier, macOS-specific failure that blocks Endfield on CrossOver.

---

## Overview

This page compares how **Arknights: Endfield** fails on Linux (where dw-proton patches make it launch) versus how it fails on macOS under CrossOver (where it does not). The central finding is that **dw-proton is necessary-but-not-sufficient**: the macOS blocker occurs *before* the ACE anti-cheat stage that dw-proton addresses, inside the VMProtect/TenProtect protector layer (`EndfieldBase.dll`).

Understanding this distinction is essential before porting any patches. The dw-proton fixes target **Stage 2** (ACE initialization), but macOS dies at **Stage 1** (protector self-check). Until Stage 1 is resolved, Stage 2 patches cannot be tested.

---

## The Log Samples That Prompted the Fix (Linux)

On Linux, public bug reports show Endfield progressing far enough to load ACE and initialize graphics before hitting a clean "unimplemented function" abort. These are the failures dw-proton's commit `b816be489` was designed to fix.

| Source | Environment | Failure | Stage |
|--------|-------------|---------|-------|
| **WineHQ bug 59411** (2026-02-14) | Ubuntu 25.04, wine-11.2-staging | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton issue #30** (Endfield CN) | Linux | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton issue #433** | Linux | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

### What the Linux logs show

In the WineHQ 59411 log, the game gets **far**:

1. ACE's kernel driver loads (`\\Device\\ACE-BASE` is created).
2. DXVK/Vulkan initializes on the GPU.
3. Only then does a **clean** Wine "unimplemented function … aborting" occur — a graceful missing-export relay abort that drops to winedbg.

These are exactly the failures dw-proton addresses:

- Its **ntoskrnl.exe em-backports** include `PsGetProcessImageFileName` (the exact 59411 blocker).
- Its **int3 `KiUser*Dispatcher` spoof** handles the tpshell Wine-detection stage.

> **Key takeaway:** On Linux, the protector runs and ACE loads. The failure is a missing kernel export late in initialization. On macOS, the game never reaches that point.

---

## Our macOS Failure: A Different, Earlier Fault

On macOS under CrossOver 26.x / 27.x, Endfield dies **before ACE loads at all** — inside `EndfieldBase.dll`, the VMProtect/TenProtect protector ("tpshell").

### Failure sequence (direct `Endfield.exe` launch)

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both reported as `native`).
2. **No ACE module ever loads** — `ACE-Base64.dll`, `ACE-Service64.exe`, and `ACE-BASE.sys` are absent from the trace.
3. `EndfieldBase.dll` runs heavy anti-debug / environment probing via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

   | Class | Meaning | Hits |
   |-------|---------|------|
   | `0x07` | ProcessDebugPort (anti-debug) | 21 |
   | `0x1a` | ProcessWow64Information (arch/env detection) | 71 |
   | `0x22` | ProcessExecuteFlags (DEP state) | 137 |
   | `0x0c` | Debug/priority-related | 350 |
   | `0x24`/`0x25` | ProcessCookie / image info | few |

4. Execution **jumps to an invalid address `0x6CD268`** and attempts to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read).
5. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**:
   - `unwind_exception_handler detected collided unwind`
   - Same handler re-invoked over and over
6. The loop runs **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
7. The process **relaunches** (a fresh `Endfield.exe` PID appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it is a handled-exception loop, not an unhandled crash).

### One-line trace excerpts

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```

### Side-by-side comparison

| | Linux (what dw-proton fixes) | macOS (CrossOver 26/27) |
|---|---|---|
| **Where it dies** | After the protector runs and after ACE loads (`\\Device\\ACE-BASE` created, DXVK up) | Before ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` execute-fault at constant `0x6CD268` → protector SEH re-enters itself → collided unwind ×273 → stack overflow |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | Not observed — but not logged (requires `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes (the whole failure) | Never emitted |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | N/A — dies before any ntoskrnl call |

> **No public Linux/Proton report shows the macOS signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is CrossOver/macOS-x86_64-specific.

---

## The Two-Stage Model

This is the key mental model for the project. Endfield's startup divides into two independent stages:

```mermaid
flowchart TD
    Start[Game Launch] --> Stage1["STAGE 1: Protector self-check<br/>tpshell / EndfieldBase.dll (VMProtect/TenProtect)"]
    
    Stage1 -->|Linux: PASSES| Stage2Linux["STAGE 2: ACE init<br/>ace-base.sys shim + KiUser* dispatcher detection + timing"]
    Stage1 -->|macOS: FAILS HERE| FailMac["macOS: Execute-fault at 0x6CD268<br/>Collided unwind → stack overflow<br/>Process relaunches → loop"]
    
    Stage2Linux -->|Stock Wine: fails on missing ntoskrnl export<br/>or KiUser detection / timing| LinuxFail["Linux: unimplemented function abort"]
    Stage2Linux -->|dw-proton patches applied| LinuxOK["Linux: launches successfully"]
    
    FailMac --> Blocked["macOS: Stage 2 unreachable<br/>dw-proton cannot help until Stage 1 clears"]
```

### Stage 1 — Protector self-check (tpshell / EndfieldBase.dll)

- VMProtect/TenProtect anti-tamper layer that runs **before** ACE.
- Deliberately triggers execute-faults and drives control flow through SEH/VEH handlers.
- **Linux:** PASSES. The relocated protector executes its exception-based control flow correctly and proceeds to ACE init.
- **macOS:** FAILS HERE. Execute-fault at `0x6CD268` → collided-unwind loop → stack overflow.

### Stage 2 — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)

- ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) via `ntoskrnl.exe` exports.
- **Linux:** Fails on stock Wine (missing ntoskrnl export / KiUser detection / timing). **This is what dw-proton commit `b816be489` fixes.**
- **macOS:** UNREACHED — the game never gets here.

### What this means for patch porting

The dw-proton set actually **spans both stages** — a distinction that took a second research pass to see:

| Patch component | Targets | Relevance to macOS |
|-----------------|---------|-------------------|
| **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) | tpshell = `EndfieldBase.dll` = Stage 1 protector | **Stage 1 fix candidate** — possibly *our* fix. See the Stage 1 protection fault doc. |
| **ntoskrnl.exe em-backports** | Stage 2 ACE kernel shim | Unreached until Stage 1 clears. |

So it is **no longer certain** that the macOS blocker is "novel and unsolved": it may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual. Applying the int3 spoof discriminates between these possibilities.

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; macOS `EndfieldBase.dll` lands at `0x6FFFEE950000`). **"It got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault / exception-trampoline scheme:

### Hypothesis 1: Rosetta 2 translation (leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta 2's x86_64→arm64 translation of self-modifying