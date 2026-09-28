# Linux vs macOS Comparison — Endfield_FineWine

> **Project History Document** — This analysis was performed during the research phase (2026-07-14) to understand why the dw-proton patches that work on Linux were insufficient on macOS. The findings directly shaped the two-stage implementation strategy documented in [12-stage1-protector-fault.md](12-stage1-protector-fault.md) and [13-working-solution.md](13-working-solution.md).

---

## Executive Summary

| Aspect | Linux (dw-proton) | macOS (CrossOver 26/27) |
|--------|-------------------|-------------------------|
| **Failure Stage** | Stage 2 — ACE initialization | **Stage 1 — Protector self-check** |
| **Failure Type** | Clean `unimplemented function` abort | `EXCEPTION_ACCESS_VIOLATION` → collided unwind → stack overflow |
| **ACE Loaded?** | Yes (`\\Device\\ACE-BASE` created) | **No** — dies before ACE loads |
| **Fix Status** | Solved by dw-proton commit `b816be489` | **Requires additional macOS-specific fixes** |

**Key Finding:** The dw-proton patches are **necessary but not sufficient** on macOS. The macOS blocker occurs *earlier* in the execution pipeline — inside the VMProtect/TenProtect protector (`EndfieldBase.dll`) — and is not present in any public Linux failure report.

---

## The Two-Stage Execution Model

```mermaid
flowchart TD
    Start[Game Launch] --> Stage1[Stage 1: Protector<br/>EndfieldBase.dll / tpshell]
    Stage1 -->|Linux: Passes| Stage2[Stage 2: ACE Init<br/>ace-base.sys shim]
    Stage1 -->|macOS: FAILS HERE| Crash[Execute fault at 0x6CD268<br/>Collided unwind loop<br/>Stack overflow]
    Stage2 -->|Linux: Fails on stock Wine| DWProton[dw-proton fixes:<br/>• ntoskrnl em-backports<br/>• KiUser*Dispatcher int3 spoof<br/>• NtDelayExecution QPC]
    Stage2 -->|macOS: UNREACHED| N/A
```bash

### Stage 1 — Protector Self-Check (tpshell / VMProtect)

- **Component:** `EndfieldBase.dll` (35 MB, 27 MB `.tvm0` VM section)
- **Behavior:** Deliberately triggers execute-faults, drives control flow through SEH/VEH handlers
- **Linux:** Relocated protector executes correctly → proceeds to ACE init
- **macOS:** Jumps to constant invalid address `0x6CD268` → execute fault → SEH handler re-enters itself → 273× collision → stack overflow

### Stage 2 — ACE Initialization

- **Components:** `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`
- **Linux Failure:** Missing `ntoskrnl.exe` exports (`PsGetProcessImageFileName`, `PsGetProcessExitStatus`), KiUser*Dispatcher detection, timing sensitivity
- **macOS Status:** **Never reached** — Stage 1 blocks execution entirely

---

## Log Sample Comparison

### Linux Failures (What dw-proton Fixes)

| Source | Failure Signature | Stage |
|--------|-------------------|-------|
| **WineHQ Bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded, `\\Device\\ACE-BASE` created, DXVK initialized) |
| **dwproton Issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton Issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**Critical Observation:** On Linux, the game gets **far** — ACE's kernel driver actually loads, DXVK/Vulkan initializes on the GPU, and only *then* does a clean Wine "unimplemented function … aborting" occur (graceful missing-export relay abort → winedbg).

### macOS Failure (Our Blockers)

```javascript
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```javascript

**Key Differences:**
| Factor | Linux | macOS |
|--------|-------|-------|
| **Failure Point** | After protector + after ACE loads | Inside protector, before ACE |
| **Exception Type** | Clean unimplemented function abort | `EXCEPTION_ACCESS_VIOLATION` (execute fault) |
| **Unwind Behavior** | Single unwind → winedbg | **Collided unwind loop** (273×) → stack overflow |
| **ntoskrnl Calls** | Reached (missing exports abort) | **Never emitted** |
| **KiUser*Dispatcher GetProcAddress** | Reached (int3 hack intercepts) | Not observed (needs `+relay` to confirm) |

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate `EndfieldBase.dll` into the `0x6FFFxxxx` region (Linux abort callers at `0x6FFFFFBFD887`; macOS at `0x6FFFEE950000`). **Relocation alone is not the differentiator.** The macOS-specific factors:

### Hypothesis 1: Rosetta 2 Translation of Exception-Based Code (Leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta 2's x86_64→arm64 translation of:
- Self-modifying code
- DEP/execute faults  
- Exception delivery

...may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2: Wine-on-macOS Exception Delivery (Leading)

The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog). macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### Hypothesis 3: Preferred-Base Contention (Weaker)

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc). If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it — but Linux relocates too, making this less likely.

---

## dw-proton Patch Coverage Analysis

The dw-proton fix commit `b816be489` ("4 misc patches imported from upstream wine") actually spans **both stages**:

| Patch | Target Stage | macOS Relevance |
|-------|--------------|-----------------|
| **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) | **Stage 1** (tpshell = `EndfieldBase.dll`) | **Potentially fixes our blocker** — tpshell hooks these dispatchers to detect debugger/environment; the int3 stub satisfies the hook |
| **`ntoskrnl.exe` em-backports** (17 functions) | Stage 2 (ACE kernel shim) | Required *after* Stage 1 clears |
| **`NtDelayExecution` QPC reimplementation** | Stage 2 (ACE timing checks) | Required *after* Stage 1 clears |
| **Wintrust bypass** (removed) | Stage 2 (detection evasion) | macOS-irrelevant (targeted `winex11.drv`) |

**Implication:** The int3 spoof is a **Stage 1 fix candidate** — it may resolve the macOS-specific protector fault. This is the #1 experiment in [12-stage1-protector-fault.md](12-stage1-protector-fault.md).

---

## Experimental Discrimination Plan

### Experiment E1: `+relay` Trace (No Build Required)

```bash

# Capture GetProcAddress calls for KiUser*Dispatcher

RELAY=1 WINEDEBUG=+seh,+virtual,+relay scripts/01-capture-failure.sh

# Filter for: GetProcAddress("KiUserApcDispatcher") / GetProcAddress("KiUserCallbackDispatcher")

```bash
**Goal:** Confirm whether tpshell resolves these dispatchers before the `0x6CD268` fault.

### Experiment E2: Apply int3 Spoof, Test (First Fix Experiment)

1. Build 64-bit CrossOver Wine ([scripts/build-wine.sh](../scripts/build-wine.sh))
2. Apply `patches/stage2-dwproton/misc/0009` + `0010` (int3 hack + gate)
3. Swap into CrossOver ([scripts/swap-into-crossover.sh](../scripts/swap-into-crossover.sh))
4. Run Endfield

**Outcomes:**
- **Runs past `0x6CD268`** → Root cause was dispatcher-readback branch; "macOS-specific" framing was largely artifact; proceed to Stage 2 (ntoskrnl/timing)
- **Still loops** → Isolated macOS residual to CrossOver's exception-delivery/memory-layout (clean bug report for CodeWeavers with Bug 45083 reference)

### Experiment E3: Memory Layout — Map `0x6CD268` (If E2 Fails)

Ensure the low page is mapped/executable under CrossOver as on Linux. Investigate CrossOver/Apple-Silicon low-address map vs Linux `wine-preloader` reservation.

---

## Prior Art: WineHQ Bug 45083

A near-exact, documented-but-unfixed analog exists:

- **Bug 45083** — VMProtect-3.x 64-bit app (MetaTrader 5) runs fine on Linux Wine but faults on macOS Wine with **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow"
- **Status:** NEW, empty "Fixed by" field
- **Analyst Conclusion:** *"incompatibility of the software protection scheme with Wine on macOS"*

This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly**. Our `0F 1F` NOP-skip fix (documented in [13-working-solution.md](13-working-solution.md)) is the first known resolution.

---

## Corrected Assumptions from Earlier Research

| Earlier Claim | Correction |
|---------------|------------|
| "On Linux the same protector runs fine" | **The Linux control was dw-proton (PATCHED), not vanilla.** Vanilla/GE-Proton without dw-proton tpshell hack *also* fails on Endfield (GE #433). |
| "No `KiUser*Dispatcher` GetProcAddress observed" | **Unverified** — runs used `+loaddll,+seh,+ntoskrnl`; `GetProcAddress` only appears under `+relay`. tpshell may well resolve them. |
| "Stage 1 is purely macOS-specific" | **Not yet proven** — may be the missing tpshell patch that vanilla Linux also needs. Applying int3 spoof discriminates. |

---

## Practical Log Capture on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise. An exported `WINEDEBUG` never reaches Wine.

**Working Methods (baked into `scripts/01-capture-failure.sh`):**

```bash

# Full log: wrapper's log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only requested channels on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends `--debugmsg` channels.

---

## Artifacts & Evidence

| Artifact | Location | Description |
|----------|----------|-------------|
| **Decisive Direct Launch** | `~/endfield-debug/20260714-152216/` | `cxlog.txt` (76,837 lines), `inventory.txt`, `macos-log.txt` |
| **Launcher Path Confirmation** | `~/endfield-debug/20260714-152928/` | 4 retries, 1092 `c0000005`, 261k lines — identical fault |
| **WineHQ Bug 59411** | [bugs.winehq.org/59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | Linux failure with attachment 80378 (full log) |
| **dwproton Issue #30** | [dawn.wine/dwproton#30](https://dawn.wine/dawn-winery/dwproton/issues/30) | Endfield CN failure log |

---

## Implications for Implementation

1. **Stage 2 (dw-proton port) is staged but blocked** behind Stage 1
2. **Stage 1 is the critical path** — needs custom Wine we can instrument and patch
3. **Next Decisive Steps:**
  - Milestone 4: Build + swap vanilla 64-bit CrossOver Wine, prove parity
  - Then: Stage 1 experiments in [12-stage1-protector-fault.md](12-stage1-protector-fault.md)
4. **Honest Expectation:** Stage 1 may be harder than the entire dw-proton port, but it's a compatibility bug (not a kernel-anti-cheat wall) — solvable with targeted Wine exception/unwind changes.

---

## Related Documentation

| Document | Purpose |
|----------|---------|
| [10-milestone-1-results.md](10-milestone-1-results.md) | Raw failure capture on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage 1 investigation, hypotheses, experiments |
| [13-working-solution.md](13-working-solution.md) | ✅ Final working solution (both stages solved) |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of dw-proton fix |
| [01-ace-anticheat-and
