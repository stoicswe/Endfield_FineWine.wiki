# linux_vs_macos_comparison

## Overview

This document provides a comprehensive comparison of the failure signatures and root causes encountered when running **Arknights: Endfield** on Linux (via dw-proton/Proton) versus macOS (via CrossOver Wine). It documents the key differences between the two platforms, the evolution of the fix strategy, and the implications for the project roadmap.

The comparison is essential for understanding why the project took a two-stage approach and why macOS-specific fixes were needed beyond the Linux dw-proton patches.

---

## Linux Failure Signatures

### Documented Failures That Prompted the dw-proton Fix

The Linux dw-proton patches were developed in response to specific failure signatures observed in the wild. These are the failures that the dw-proton commit `b816be489` addressed:

| Source | Failure Signature | Stage |
|--------|------------------|-------|
| **WineHQ bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**Key observation:** On Linux, the game gets "far" — WineHQ 59411's log shows ACE's kernel driver actually loading (`\\Device\\ACE-BASE`), DXVK/Vulkan initializing on the GPU, and *then* a clean Wine "unimplemented function … aborting" (a graceful missing-export relay abort → winedbg). These are the failures dw-proton's 4 misc patches fix:

1. **int3-stub hack** — intercepting `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` and returning a naked `int3` (`0xCC`) stub instead of the real address
2. **ntoskrnl.exe em-backports** — implementing/stubbing the kernel functions ACE calls (e.g., `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, guarded mutex primitives, etc.)
3. **NtDelayExecution via QPC** — reimplementing relative waits using `QueryPerformanceCounter` + busy-select for timing-sensitive applications
4. **Wintrust signature-check bypass** (since removed from the tree, macOS-irrelevant)

### No Public Linux Report Shows Our Signature

> **Verdict:** No public Linux/Proton report shows the `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

---

## macOS Failure Signatures

### The macOS Failure Is a *Different, Earlier* Fault

| | Linux (what dw-proton fixes) | **Our macOS (CrossOver 26/27)** |
|---|---|---|
| **Where it dies** | **After** the protector runs and **after** ACE loads (`\\Device\\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | **Clean** `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed** — but NOT logged (needs `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

### The Two-Stage Model (The Key Mental Model)

```mermaid
flowchart TD
    STAGE1["STAGE 1 — protector self-check (tpshell / EndfieldBase.dll)"]
    STAGE2["STAGE 2 — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)"]
    
    STAGE1 -->|Linux: PASSES| STAGE2
    STAGE1 -->|macOS: FAILS HERE| STOP
    
    style STAGE1 fill:#ffdddd,stroke:#ff0000
    style STAGE2 fill:#ddffdd,stroke:#00aa00
```

**So:** The dw-proton set actually **spans both stages** — a distinction that took a second research pass to see:

- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our stage-1 protector**. It is therefore a **stage-1 fix candidate** — possibly *our* fix.
- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

### Leading Hypotheses for the macOS-Specific Failure

1. **Rosetta 2 translation of the protector's exception-based / self-modifying code.** VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not. *[leading hypothesis]*

2. **Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals.** The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog); macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers. *[leading hypothesis]*

3. **Preferred-base contention specific to CrossOver's macOS address space.** `EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. *[weaker — Linux relocates too]*

**Net:** These are deep, macOS-specific Wine/Rosetta issues. The project is **not impossible** (it's a compatibility bug, not a kernel-anti-cheat wall — risk #1 stays downgraded), but it is unsolved and may be difficult.

---

## Implications for the Project

### The Two-Stage Roadmap

The project forked into two stages after milestone 1:

- **STAGE 1 — the `EndfieldBase.dll` `0x6CD268` protector fault (CRITICAL PATH, unsolved).** macOS-specific; not fixed by dw-proton. Investigation + experiments: [docs/12](12-stage1-protector-fault.md). Everything below (milestone 4 build platform) exists to enable this.

- **STAGE 2 — the dw-proton port (deferred).** Milestones 3/6 apply the staged patches ([patches/stage2-dwproton/](../patches/)) — but only *after* stage 1 is cleared, since we never reach the ACE stage today.

### Honest Assessment

> **Theoretically possible but not yet proven viable.** Milestones 1–3 are cheap and decisive; do not compile anything until they've said "the blocker is a fixable missing-function abort, and the minimal patch set is X." If milestone 1 shows a categorical ACE force-quit, stop.

### Kill Criteria

- If step 1 shows ACE force-quitting categorically with no fixable abort → **STOP**
- If step 3 shows the fix depends on the `#ifdef __x86_64__` int3 hack *and* your only viable CrossOver base is native-arm64 → project is likely a dead end

---

## Related Documentation

| Doc | What it covers |
|-----|----------------|
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver (the stage-1 protector loop) — the observation everything else was gated on. |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | This document — the Linux-vs-macOS comparison. |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP). ✅ solved. |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape. |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever. |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | The ranked risk register and the contradictions between sources (top risks since resolved). |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The ordered, de-risking milestone plan with concrete commands (milestones 0–1 done; see 10/13 for the rest). |

---

## Experiments and Next Steps

### Key Experiments to Run (Cheap First)

| Exp | Description | Decision Point |
|-----|-------------|----------------|
| **E1** — `+relay` trace, NO build (cheap, decisive for the fix hypothesis). | Re-run with `+relay,+seh,+virtual` to confirm whether tpshell calls `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`, and capture the **first** collided unwind's handler `ControlPc` and the value it branches to (is `0x6CD268` computed from the dispatcher readback?). | Tells us *before building anything* whether the int3 spoof is even applicable. |
| **E2** — Build + apply the int3 spoof, test. | Build 64-bit CrossOver Wine, apply `misc/0009+0010`, swap, run Endfield. **If it runs past `0x6CD268`** → root cause was the dispatcher-readback branch; proceed to **stage 2**. **If it still loops** → we've isolated the macOS residual to CrossOver's exception-delivery/memory-layout — clean bug report for CodeWeavers. | Discriminates between "int3 spoof fixes it" vs "macOS-specific residual". |
| **E3** — Memory-layout: make `0x6CD268` valid (if E2 still loops). | Ensure that low page is mapped/executable under CrossOver as it is on Linux. Likely tied to CrossOver/Apple-Silicon lacking the Linux `wine-preloader` low-memory reservation. | Tests whether the target address itself is the issue. |
| **E4** — DEP / ProcessExecuteFlags (cheap, complementary). | Patch/hook `NtQueryInformationProcess(ProcessExecuteFlags)` so the execute-fault is reported as a read fault, and see if that matches Linux and dodges the fatal path. | Tests whether DEP reporting is