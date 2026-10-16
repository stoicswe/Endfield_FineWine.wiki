# Linux vs macOS Comparison — Endfield_FineWine

> **Section:** Project History · **Page:** `linux_vs_macos_comparison`  
> **Status:** Research record — documents the decisive log comparison that shaped the porting strategy.  
> **Related:** [10-milestone-1-results.md](../project-information/10-milestone-1-results.md), [12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md), [13-working-solution.md](../project-information/13-working-solution.md)

---

## 1. Overview

This page documents the side-by-side comparison of **Arknights: Endfield** failures on Linux (Proton/dw-proton) versus macOS (CrossOver under Rosetta 2). It answers the central question that gated the entire project:

> *Does the Linux fix that makes Endfield launch on dw-proton also address the macOS crash, or is the macOS failure something earlier and different?*

**Short answer:** The dw-proton patches are **necessary-but-not-sufficient** on macOS. The macOS blocker is an **earlier, macOS-specific failure** inside `EndfieldBase.dll` (the VMProtect/TenProtect protector) that occurs **before ACE anti-cheat even loads**. No public Linux/Proton report shows this signature, and dw-proton does not fix it.

---

## 2. Executive Summary

| Aspect | Linux (dw-proton / Proton) | macOS (CrossOver 26 / 27 + Rosetta 2) |
|--------|---------------------------|---------------------------------------|
| **Where it dies** | After protector runs; after ACE loads (`\Device\ACE-BASE` created) | **Before ACE loads** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant `0x6CD268` → collided unwind → stack overflow |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (intercepted by int3 spoof) | Not observed (needs `+relay`; may happen — unverified) |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | N/A — dies before any ntoskrnl call |
| **Fixed by dw-proton?** | Yes | **No** — stage 1 must be cleared first |

**Bottom line:** The project forked into two stages:
1. **Stage 1 (critical path):** Fix the macOS-specific `EndfieldBase.dll` protector fault.
2. **Stage 2 (deferred):** Port the dw-proton ACE patches — only relevant after stage 1 clears.

---

## 3. The Two-Stage Execution Model

Endfield's startup under Wine can be modeled as two sequential stages. Understanding this split is essential because a fix for stage 2 does nothing if stage 1 never completes.

```mermaid
flowchart TD
    Start[Endfield.exe launch] --> Stage1["STAGE 1: Protector self-check<br/>EndfieldBase.dll / tpshell / VMProtect"]
    Stage1 -->|Linux: PASSES| Stage2["STAGE 2: ACE init<br/>ACE-BASE.sys shim + KiUser* detection + timing"]
    Stage1 -->|macOS: FAILS HERE| Crash1["Execute-fault 0x6CD268<br/>→ collided unwind ×273<br/>→ stack overflow"]
    Stage2 -->|Linux: fails on stock Wine| DwProton["dw-proton patches fix:<br/>ntoskrnl exports + int3 spoof + QPC timing"]
    Stage2 -->|macOS: UNREACHED| Never["Never reached on macOS<br/>until stage 1 clears"]
```bash

### Stage 1 — Protector Self-Check (`EndfieldBase.dll`)

The game's protected base DLL (`EndfieldBase.dll`, ~35 MB, VMProtect/TenProtect "tpshell") runs anti-debug and environment probes before ACE bootstrap:

- `NtQueryInformationProcess` with classes:
  - `0x07` — ProcessDebugPort (anti-debug)
  - `0x1a` — ProcessWow64Information (architecture/env detection)
  - `0x22` — ProcessExecuteFlags (DEP state)
- It then deliberately triggers execute-faults and drives control flow through its SEH/VEH handlers.

**On Linux:** The relocated protector executes its exception-based control flow correctly and proceeds to ACE init.

**On macOS:** Execution jumps to an unmapped constant address `0x6CD268`, triggering `c0000005` (execute/DEP fault). The protector's SEH handler re-enters itself repeatedly (`detected collided unwind`), nesting exception frames until `virtual_setup_exception stack overflow` kills the thread. The process then relaunches and loops.

### Stage 2 — ACE Initialization

Only reached if stage 1 passes. ACE (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`) initializes and:

- Loads its kernel driver shim (`\Device\ACE-BASE`)
- Resolves `KiUserApcDispatcher` / `KiUserCallbackDispatcher` via `GetProcAddress` (intercepted by dw-proton's int3 stub)
- Performs timing-sensitive waits (handled by dw-proton's `NtDelayExecution` QPC reimplementation)
- Calls `ntoskrnl.exe` exports that stock Wine lacks (handled by dw-proton's em-backports)

---

## 4. Linux Failure Analysis (What dw-proton Fixes)

On Linux, Endfield gets **far** into startup before failing. The following public reports document the Linux failure signature:

| Source | Date | Environment | Failure | Stage |
|--------|------|-------------|---------|-------|
| [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | 2026-02-14 | Ubuntu 25.04, wine-11.2-staging | `unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| [dwproton issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) | — | Endfield CN | `unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | — | GE-Proton | `unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

### Representative Linux Log Excerpt (WineHQ 59411)

```javascript
ntoskrnl:IoCreateDeviceSecure ... L"\Device\ACE-BASE"    ← ACE driver loaded
... DXVK/Vulkan initializing on GPU ...
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

**Key observation:** On Linux, ACE's kernel driver actually loads, DXVK/Vulkan initializes, and only *then* does a clean "unimplemented function" abort occur. This is exactly what dw-proton commit `b816be489` fixes:

- **ntoskrnl em-backports** — implement `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, and 15+ other kernel exports ACE's driver calls.
- **int3 `KiUser*Dispatcher` spoof** — defeats the tpshell dispatcher-hook / environment probe.
- **`NtDelayExecution` QPC reimplementation** — handles ACE's timing-sensitive relative waits.

---

## 5. macOS Failure Analysis (The Actual Blocker)

Captured on Apple M3, macOS 26.5.2, CrossOver 26.3.0 and 27.0 Preview. The Wine build is **x86_64 under Rosetta 2** — the exact configuration where dw-proton's `#ifdef __x86_64__` int3 hack compiles.

### Representative macOS Log Excerpt

```python
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```text

### What Happens, Step by Step

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`).
2. **No ACE module ever loads** — `ACE-Base64.dll`, `ACE-Service64.exe`, and `ACE-BASE.sys` are absent from the trace. The failure precedes ACE bootstrap entirely.
3. `EndfieldBase.dll` runs heavy anti-debug/environment probing via `NtQueryInformationProcess` (hundreds of calls).
4. Execution **jumps to invalid address `0x6CD268`** and attempts to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read).
5. The protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**.
6. The loop runs **273× `c0000005`** on one thread until `virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
7. The process **relaunches** (fresh `Endfield.exe` PID appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

### Launcher Path Confirmation

Running through `GRYPHLINK/Launcher.exe` and clicking **Launch** produces the **identical** `EndfieldBase.dll` loop — same execute-fault at constant `0x6CD268` → collided unwind → stack overflow — retried 4 times (1092 `c0000005`, 261k log lines). The launcher itself runs fine (full Qt5/Qt5WebEngine/CEF stack); only the **game child** crashes.

---

## 6. Side-by-Side Comparison Table

| Dimension | Linux (dw-proton) | macOS (CrossOver + Rosetta 2) |
|-----------|-------------------|-------------------------------|
| **Wine architecture** | x86_64 native | x86_64 under Rosetta 2 → arm64 |
| **Graphics** | DXVK / VKD3D over native Vulkan | D3DMetal / DXMT / DXVK+MoltenVK → Metal |
| **Sync** | esync/fsync (eventfd/futex) | MSync (kqueue/Mach semaphores) |
| **GUI driver** | `winex11.drv` / `winewayland.drv` | `winemac.drv` (Cocoa/Quartz/Metal) |
| **First failure** | Missing `ntoskrnl` export (late) | `EndfieldBase.dll` execute-fault (early) |
| **ACE driver loaded?** | Yes (`\Device\ACE-BASE`) | No |
| **`KiUser*Dispatcher` reached?** | Yes | Not observed |
| **Stack overflow loop?** | No | Yes (×273) |
| **Fixed by dw-proton?** | Yes | No — stage 1 must clear first |
| **Public prior art?** | WineHQ 59411, dwproton #30, GE #433 | WineHQ Bug 45083 (analogous, unfixed) |

---

## 7. Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate `EndfieldBase.dll` into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; macOS lands at `0x6FFFEE950000`). **"It got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault / exception-trampoline scheme:

### Hypothesis 1 — Rosetta 2 Translation of Self-Modifying / Exception-Based Code (Leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta 2's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2 — Wine-on-macOS Exception Delivery vs Linux Signals (Leading)

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### Hypothesis 3 — Preferred-Base Contention (Weaker)

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc). If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. However, Linux also relocates, so this is weaker.

---

## 8. What dw-proton Fixes vs. What It Doesn't

### dw-proton Patch Inventory Relevant to This Comparison

| Patch | Target | Fixes on Linux? | Fixes on macOS stage 1? |
|-------|--------|-----------------|-------------------------|
| int3 `KiUser*Dispatcher` spoof (`kernel32/module.c`) | tpshell dispatcher probe | Yes | **Candidate** — possibly the stage-1 fix |
| ntoskrnl em-backports (17 functions) | ACE kernel driver imports | Yes | No — unreached until stage 1 clears |
| `NtDelayExecution` QPC timing (`ntdll/sync.c`) | ACE timing checks | Yes | No — unreached until stage 1 clears |
| wintrust signature bypass (historical, removed) | `winex11`/`
