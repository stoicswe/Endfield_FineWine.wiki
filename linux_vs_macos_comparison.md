# Linux vs macOS Comparison — Endfield_FineWine

> **Section:** Project History  
> **Page:** `linux_vs_macos_comparison`  
> **Status:** Historical record — documents the decisive research finding that shaped the project's implementation path.  
> **Related:** [10-milestone-1-results.md](10-milestone-1-results.md), [12-stage1-protector-fault.md](12-stage1-protector-fault.md), [13-working-solution.md](13-working-solution.md)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Key Finding: Necessary but Not Sufficient](#key-finding-necessary-but-not-sufficient)
3. [Architecture Comparison: Linux vs macOS](#architecture-comparison-linux-vs-macos)
4. [Failure Signature Comparison](#failure-signature-comparison)
5. [The Two-Stage Model](#the-two-stage-model)
6. [Why Stage 1 Passes on Linux but Fails on macOS](#why-stage-1-passes-on-linux-but-fails-on-macos)
7. [Practical Log Capture Examples](#practical-log-capture-examples)
8. [Impact on the Project Roadmap](#impact-on-the-project-roadmap)
9. [Troubleshooting & Common Pitfalls](#troubleshooting--common-pitfalls)
10. [Related Documentation](#related-documentation)
11. [Conclusion](#conclusion)

---

## Executive Summary

This page documents the critical comparison between how **Arknights: Endfield** fails on Linux (where the dw-proton patches fix it) versus how it fails on macOS under CrossOver (where those same patches do not apply cleanly). The research established that:

- **On Linux**, the game gets **past** the VMProtect/TenProtect protector and **past** ACE initialization, only to abort later on a clean `unimplemented function ntoskrnl.exe.<name>` error. The dw-proton patches fix these late-stage failures.
- **On macOS**, the game dies **much earlier** — inside `EndfieldBase.dll` (the tpshell protector) — before ACE ever loads. The failure is an exception-dispatch loop (`c0000005` → collided unwind → stack overflow), not a missing-function abort.

**Bottom line:** The dw-proton patch set is **necessary but not sufficient** for macOS. The macOS blocker is an earlier, platform-specific failure that no public Linux report documents and that dw-proton does not fix. This finding restructured the entire project: Stage 1 (the protector fault) became the critical path, and Stage 2 (the dw-proton port) was deferred until Stage 1 clears.

---

## Key Finding: Necessary but Not Sufficient

| Question | Answer |
|----------|--------|
| Do the dw-proton patches fix Endfield on Linux? | **Yes** — commit `b816be489` resolves the late-stage ACE/ntoskrnl aborts. |
| Do those same patches fix Endfield on macOS? | **No** — they never get a chance to run because the game crashes earlier. |
| Is the macOS failure documented in any public Linux/Proton report? | **No** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop appears in Linux logs. |
| What is the macOS-specific blocker? | An **execute-fault at constant address `0x6CD268`** inside `EndfieldBase.dll`'s SEH unwind handler, causing a recursive collided-unwind loop and stack overflow. |

This means the project cannot simply "port the Linux fix and ship it." The macOS implementation must first solve the protector fault, then apply the dw-proton backports for the ACE stage that follows.

---

## Architecture Comparison: Linux vs macOS

The table below summarizes the architectural differences that determine where and how each platform fails.

| Component | Linux (Proton / dw-proton) | macOS (CrossOver + FineWine) |
|-----------|---------------------------|------------------------------|
| **Wine build** | x86_64 native | x86_64 under **Rosetta 2** (translated to arm64) |
| **32-bit support** | Classic multilib / WoW64 | `win32on64` (macOS-specific, custom Clang required) |
| **Graphics stack** | DXVK / VKD3D → native Vulkan | D3DMetal / DXMT / DXVK + MoltenVK → Metal |
| **Synchronization** | esync / fsync (eventfd / futex) | **MSync** (kqueue / Mach semaphores) |
| **GUI driver** | `winex11.drv` / `winewayland.drv` | `winemac.drv` (Cocoa / Quartz / Metal) |
| **ACE kernel driver** | `ACE-BASE.sys` (user-mode-capable path) | Same driver, but never reached on macOS |
| **Failure stage** | **Stage 2** — after ACE loads | **Stage 1** — inside the protector, before ACE |
| **dw-proton applicability** | Directly applicable | Blocked by Stage 1; must be deferred |

### Why the Architecture Matters

The dw-proton int3 dispatcher spoof is guarded by `#ifdef __x86_64__`. On Linux x86_64, it compiles and runs natively. On macOS, CrossOver's Wine is also x86_64 (translated by Rosetta 2), so the guard is satisfied — **but** the game never reaches the code that needs it because Stage 1 kills the process first.

---

## Failure Signature Comparison

The following table contrasts the actual observed failures from primary sources.

| | **Linux** (what dw-proton fixes) | **macOS** (CrossOver 26 / 27) |
|---|---|---|
| **Where it dies** | **After** the protector runs and **after** ACE loads (`\\Device\\ACE-BASE` created, graphics initialized) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (`c0000005`) execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed** (needs `+relay`; may well happen — see [12-stage1-protector-fault.md](12-stage1-protector-fault.md)) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A** — dies before any ntoskrnl call |
| **ACE driver loaded?** | Yes | No |

### Representative Log Excerpts

**Linux (WineHQ bug 59411):**
```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript
This is a graceful, single-thread abort that dw-proton's em-backports resolve.

**macOS (milestone 1 capture):**
```javascript
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```text

---

## The Two-Stage Model

This is the key mental model for understanding the project's implementation order.

```mermaid
flowchart TD
    Start["Game Launch"] --> Stage1{"STAGE 1:\nProtector Self-Check\n(tpshell / EndfieldBase.dll)"}
    Stage1 -->|Linux: PASSES| Stage2["STAGE 2:\nACE Init\n(ace-base.sys shim + dispatcher detection + timing)"]
    Stage1 -->|macOS: FAILS HERE| Fail1["Execute-fault at 0x6CD268\n→ collided-unwind loop\n→ stack overflow\n← WE ARE STUCK HERE"]
    Stage2 -->|Linux: fails on stock Wine| DwProton["dw-proton b816be489 fixes:\n- int3 KiUser*Dispatcher spoof\n- ntoskrnl em-backports\n- NtDelayExecution QPC timing"]
    Stage2 -->|macOS: UNREACHED| Fail2["Never reached on macOS\nuntil Stage 1 clears"]
    
    style Fail1 fill:#ffcccc,stroke:#ff0000
    style Fail2 fill:#fff3cd,stroke:#ff9800
    style DwProton fill:#ccffcc,stroke:#28a745
```bash

### Stage 1 — Protector Self-Check

The VMProtect/TenProtect "tpshell" runtime in `EndfieldBase.dll` runs anti-debug probes (`NtQueryInformationProcess` with classes `0x07`, `0x1a`, `0x22`, `0x0c`), then jumps to a constant absolute address `0x6CD268` from inside its own SEH unwind handler.

- **On Linux:** The address is mapped and executable; control proceeds to ACE init.
- **On macOS:** The address is unmapped; the protector's handler re-faults, Wine reports a collided unwind, and the loop nests until stack overflow.

### Stage 2 — ACE Initialization

Once the protector passes, ACE loads its kernel driver shim and user-mode components. This is where dw-proton's patches apply:

1. **int3-stub `GetProcAddress` hack** — returns a naked `int3` stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`, defeating ACE's dispatcher-hook environment probe.
2. **`ntoskrnl.exe` em-backports** — implements/stubs kernel functions ACE calls (e.g. `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `MmGetPhysicalMemoryRanges`).
3. **`NtDelayExecution` QPC reimplementation** — timing-sensitive relative waits computed via `NtQueryPerformanceCounter`.

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region, so "it got relocated" is **not** the differentiator. The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

### Hypothesis 1: Rosetta 2 Translation of Exception-Based Code (Leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH/VEH handlers. Rosetta 2's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2: Wine-on-macOS Exception Delivery (Leading)

The `collided unwind` loop is portable C in Wine's ntdll, but macOS delivers exceptions through Mach exceptions / BSD signals via `winemac`, whereas Linux uses standard signals. The protector's rapid re-fault pattern may be mishandled on macOS where Linux recovers.

### Hypothesis 3: Address-Space Layout Differences (Weaker)

`EndfieldBase.dll` has preferred base `0x180000000` and is relocated under CrossOver. If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. However, Linux also relocates the DLL, making this less likely to be the sole cause.

> **Important:** None of these hypotheses are proven. The decisive experiment is to build a custom, instrumentable Wine and test whether the dw-proton int3 spoof (or a relocation/exception-delivery fix) clears the fault. See [12-stage1-protector-fault.md](12-stage1-protector-fault.md) for the experiment plan.

---

## Practical Log Capture Examples

CrossOver's `bin/wine` is a Perl wrapper that manages `WINEDEBUG` itself. An exported `WINEDEBUG` variable is **overwritten** by the wrapper, which is why naive redirects capture almost nothing. Use the methods below.

### Method 1: Full Capture with `CX_LOG` (Recommended)

```bash

# Set up output directory

OUTDIR="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$OUTDIR"

# Full log: CrossOver's default channels + your requested channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg "+seh,+virtual,+process,+module,+loaddll" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends your `--debugmsg` channels. `--wait-children` keeps the wrapper attached until the game's children exit.

### Method 2: Lightweight Stderr Capture

```bash
"/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > "$OUTDIR/wine.log" 2>&1
```bash

### Method 3: Capturing the macOS Side

```bash

# Watch Wine/Endfield/ACE processes in real time

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info \
  > "$OUTDIR/macos-log.txt" &
```javascript

### What to Look For in the Log

| Signal | Meaning | Action |
|--------|---------|--------|
| `c0000005` at `0x6CD268` | Stage 1 protector fault | Apply int3 spoof / investigate Rosetta exception handling |
| `detected collided unwind` | Handler re-entering itself | Confirms Stage 1 loop |
| `stack overflow` | Guard page hit | Process will abort and relaunch |
| `unimplemented function ntoskrnl.exe.*` | Stage 2 missing export | Apply dw-proton em-backports |
| `GetProcAddress("KiUserApcDispatcher")` | t
