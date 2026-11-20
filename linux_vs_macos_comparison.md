# Linux vs macOS: Failure Comparison

> **Project History — Research Phase**
> This page compares the failure signatures of *Arknights: Endfield* on Linux (Proton/dw-proton) and on macOS (CrossOver on Apple Silicon). It answers the central question that shaped the project's two-stage plan: **do the Linux fixes that make the game launch also fix the macOS crash?**

**Related pages:** [10 — Milestone 1 Results](10-milestone-1-results.md) · [12 — Stage 1 Protector Fault](12-stage1-protector-fault.md) · [13 — The Working Solution](13-working-solution.md) · [02 — dw-proton ACE Patches](02-dwproton-ace-patches.md) · [08 — Risks & Unknowns](08-risks-unknowns-open-questions.md)

---

## 1. Why This Comparison Matters

The project began with a simple observation: *Arknights: Endfield* runs on Linux under **dw-proton** (a Proton fork maintained by Dawn Winery), but fails on macOS under CrossOver. The obvious first hypothesis was that the same Wine patches would fix both platforms.

This page documents the research that tested that hypothesis — and the conclusion that **the macOS failure is an earlier, different fault** that the Linux patches do not address on their own.

| Question | Answer |
|---|---|
| Do Linux failure logs exist? | **Yes** — three primary sources, all showing the same class of failure. |
| Does the macOS failure match them? | **No** — it is an earlier fault, inside the game's protector, before ACE even loads. |
| Are the Linux patches necessary on macOS? | **Yes** — but not sufficient. They fix a *later* stage the macOS build never reaches until the earlier fault is cleared. |
| Is the macOS failure unsolvable? | **No** — it is a compatibility bug (Rosetta 2 exception handling), not a kernel-anti-cheat wall. It was eventually solved. |

---

## 2. The Linux Failure Logs (What Prompted the dw-proton Fix)

Three independent reports document the Linux failure. All three show the game getting **far** — past the protector, past ACE's driver load, into graphics initialization — before a clean Wine abort.

### 2.1 WineHQ Bug 59411 (2026-02-14)

Environment: Ubuntu 25.04, `wine-11.2-staging`.

```text
wine: Call from 00006FFFFFBFD887 to unimplemented function
      ntoskrnl.exe.PsGetProcessImageFileName, aborting
```

The attached log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"`), DXVK/Vulkan initializing on the GPU, and only *then* a clean "unimplemented function" abort.

### 2.2 dw-proton Issue #30 (Endfield CN)

```text
wine: Call from 00006FFFFFBFD917 to unimplemented function
      ntoskrnl.exe.PsGetProcessExitStatus, aborting
```

Same shape: a single missing `ntoskrnl.exe` export, hit late in ACE initialization.

### 2.3 GE-Proton Issue #433

```text
wine: Call from 00006FFFFFC0D1F7 to unimplemented function
      msimg32.dll.AlphaBlend, aborting
```

Plus an ACE dialog: `driver error code (13-131104-257)`. This is the report that identified the fix commit (`b816be489…`).

### 2.4 What These Logs Have in Common

| Characteristic | Linux (all three reports) |
|---|---|
| Where it dies | **After** the protector runs and **after** ACE loads |
| Failure type | **Clean** `unimplemented function …, aborting` |
| Thread behaviour | Single thread → winedbg, graceful |
| Missing export | A named `ntoskrnl.exe` (or `msimg32.dll`) function |
| Graphics state | DXVK/Vulkan already initialized |

These are exactly the failures dw-proton's patch set fixes:

- The **`ntoskrnl.exe` em-backports** implement `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, and ~15 other exports ACE calls.
- The **int3 `KiUser*Dispatcher` spoof** handles the tpshell Wine-detection stage.
- The **`NtDelayExecution` QPC patch** addresses ACE's timing sensitivity.

See [02 — dw-proton ACE Patches](02-dwproton-ace-patches.md) for the full patch inventory.

---

## 3. The macOS Failure (What We Actually See)

Captured on an Apple M3, macOS 26.5, CrossOver 26.3.0 and 27.0 Preview. Full details in [10 — Milestone 1 Results](10-milestone-1-results.md).

### 3.1 The Failure Sequence

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`).
2. **No ACE module ever loads** — the failure precedes ACE bootstrap entirely.
3. `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" protector) runs heavy anti-debug probing via `NtQueryInformationProcess`:

   | Class | Meaning | Hits |
   |---|---|---|
   | `0x07` | ProcessDebugPort (anti-debug) | 21 |
   | `0x1a` | ProcessWow64Information (arch/env detection) | 71 |
   | `0x22` | ProcessExecuteFlags (DEP state) | 137 |
   | `0x0c` | (debug/priority-related) | 350 |

4. Execution jumps to an invalid address `0x6CD268` and tries to execute it:

   ```text
   seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION)
       flags=0 addr=00000000006CD268
   dispatch_exception  info[0]=0000000000000008     # execute-access fault
   dispatch_exception  rip=00000000006cd268 rsp=...
   ```

5. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**:

   ```text
   seh:unwind_exception_handler detected collided unwind
   seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1
   ```

6. This loops **273× `c0000005`** on one thread until stack exhaustion:

   ```text
   err:virtual:virtual_setup_exception stack overflow 1984 bytes
       addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
   ```

7. The process then **relaunches** (anti-tamper watchdog / re-exec behaviour). No macOS `.ips` crash report is produced — it is a handled-exception loop, not an unhandled crash.

### 3.2 The Launcher Path Confirms It

Running through `GRYPHLINK/Launcher.exe` and clicking **Launch** produces the **identical** failure: same execute-fault at the constant address `0x6CD268`, same collided unwind, same stack overflow — retried 4 times (4 stack overflows, 1092 `c0000005`, 261k log lines).

The launcher itself runs fine (full Qt5 / Qt5WebEngine / CEF stack loads). Only the **game child** crashes. This matches CodeWeavers' own observation: "launcher frame renders, then the app is force-quit."

---

## 4. Side-by-Side Comparison

| | Linux (what dw-proton fixes) | **macOS (CrossOver 26/27)** |
|---|---|---|
| **Where it dies** | After the protector runs and after ACE loads (`\Device\ACE-BASE` created, DXVK up) | **Before ACE loads at all** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (c0000005) **execute-fault** at constant `0x6CD268` |
| **Exception behaviour** | Graceful abort | Protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that is what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |
| **Graphics state** | DXVK/Vulkan initialized | Never reached |

**No public Linux/Proton report shows the macOS signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no stack-overflow loop. It is **CrossOver/macOS-x86_64-specific**.

---

## 5. The Two-Stage Model

The comparison produced the mental model that drove the rest of the project:

```mermaid
flowchart TD
    subgraph Stage1["STAGE 1 — Protector self-check (tpshell / EndfieldBase.dll)"]
        L1["Linux: PASSES<br/>Protector executes its exception-based<br/>control flow correctly"]
        M1["macOS: FAILS HERE<br/>Execute-fault at 0x6CD268<br/>→ collided-unwind loop<br/>→ stack overflow"]
    end

    subgraph Stage2["STAGE 2 — ACE init (ace-base.sys shim + dispatcher detection + timing)"]
        L2["Linux: fails on stock Wine<br/>missing ntoskrnl export /<br/>KiUser detection / timing<br/>→ THIS is what dw-proton fixes"]
        M2["macOS: UNREACHED<br/>we never get here"]
    end

    L1 --> L2
    M1 -.->|blocked| M2

    style M1 fill:#f8d7da,stroke:#c0392b
    style L1 fill:#d4edda,stroke:#27ae60
    style L2 fill:#fff3cd,stroke:#f39c12
    style M2 fill:#e2e3e5,stroke:#6c757d
```

### 5.1 The Key Insight

The dw-proton patch set actually **spans both stages** — a distinction that took a second research pass to see:

- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = the stage-1 protector**. It is therefore a **stage-1 fix candidate** — possibly *the* macOS fix. See [12 — Stage 1 Protector Fault](12-stage1-protector-fault.md).
- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

So it was **no longer certain** that the macOS blocker was "novel and unsolved": it might be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual (WineHQ Bug 45083 class).

---

## 6. Why Does Stage 1 Pass on Linux but Fail on macOS?

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887`; macOS `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

### 6.1 Rosetta 2 Translation of Exception-Based Code (Leading Hypothesis)

VMProtect/tpshell deliberately triggers execute-faults and drives control flow through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### 6.2 Wine-on-macOS Exception Delivery (Leading Hypothesis)

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### 6.3 Preferred-Base Contention (Weaker)

`EndfieldBase.dll` has preferred base `0x180000000` and is never granted it under CrossOver. If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it — but Linux relocates too, so this is weaker.

> **Outcome:** These hypotheses were resolved by the stage-1 investigation. The actual root cause was simpler than any of them: **Rosetta 2 raises an illegal-instruction fault on a plain multi-byte NOP (`0F 1F`)** that VMProtect emits pervasively. The fix decodes the NOP length and skips it. See [12 — Stage 1 Protector Fault](12-stage1-protector-fault.md) and [13 — The Working Solution](13-working-solution.md).

---

## 7. What This Means for the Plan

### 7.1 Stage 2 Is Staged but Blocked

The dw-proton port is prepared (patches fetched, build scripts written) but **blocked behind stage 1**. The build + patch infrastructure is still set up now, because any stage-1 fix also requires a rebuildable Wine.

### 7.2 Stage 1 Becomes the Critical Path

Stage 1 needs a custom Wine we can instrument and patch: test exception-handling behaviour, image-base changes, and Rosetta interaction. See:

- [09 — Implementation Roadmap](09-implementation-roadmap.md) (restructured around the two stages)
- [12 — Stage 1 Protector Fault](12-stage1-protector-fault.md) (the investigation and fix)

### 7.3 Honest Expectation

Stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments were:

1. Get a custom Wine building and swapping cleanly (milestone 4).
2. Bisect whether it is the exception-delivery path or Rosetta by testing targeted Wine exception/unwind changes.

> **Historical note:** Stage 1 was solved on 2026-07-14 by instrumenting the illegal-instruction handler and capturing the faulting bytes. The instruction was `0f 1f c1` (`nop ecx`) — a plain NOP that Rosetta rejects. The fix is a `case 0x1F` in CrossOver's `handle_cet_nop`. See [13 — The Working Solution](13-working-solution.md).

---

## 8. Ruled Out: Not Our Bug

`RyuConnor/Arknights_Endfield-Fix` (GitHub) is a **Windows-side PowerShell** workaround for a *different* access violation — a null-pointer crash in the Qt launcher `PlatformProcess.exe`, fixed with `QT_QUICK_BACKEND=d3d11`, plus ACE kernel-trace cleanup.

It is **not** the `EndfieldBase.dll` game-process fault described here. It is noted only in case the Qt backend variable ever becomes relevant to the launcher UI — it does not address stage 1.

---

## 9. Practical Takeaways

### 9.1 For Anyone Debugging a Similar Failure

| Symptom | Likely cause | Where to look |
|---|---|---|
| `unimplemented function ntoskrnl.exe.X, aborting` | Missing kernel export |