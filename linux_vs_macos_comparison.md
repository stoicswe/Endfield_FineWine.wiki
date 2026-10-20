# Linux vs macOS Comparison

**Section:** Project History  
**Project:** Endfield_FineWine  
**Status:** Research complete — implementation findings documented  
**Related:** [docs/10-milestone-1-results.md](../10-milestone-1-results.md), [docs/12-stage1-protector-fault.md](../12-stage1-protector-fault.md), [docs/02-dwproton-ace-patches.md](../02-dwproton-ace-patches.md)

---

## Overview

This page answers the central porting question for **Endfield_FineWine**:

> *Was there a Linux log sample that prompted the dw-proton fix, and does that fix address our macOS crash?*

**Verdict:** The dw-proton patches are **necessary-but-not-sufficient** for macOS. Our macOS blocker is an **earlier, macOS-specific failure** that no public Linux/Proton report shows, and that dw-proton does not fix.

This is a **Project History** record — it documents how the failure signatures were compared, why the Linux fix set was deemed insufficient on its own, and how the project pivoted to a two-stage model (Stage 1: protector fault; Stage 2: ACE init).

---

## 1. The Linux Failure Samples (What dw-proton Fixes)

On Linux, Endfield gets **far** into the launch sequence before failing. Public bug reports show ACE actually loading, graphics initializing, and only then a clean "unimplemented function" abort.

| Source | Date / Environment | The Linux Failure | Stage |
|--------|-------------------|-------------------|-------|
| **WineHQ bug 59411** | 2026-02-14, Ubuntu 25.04, wine-11.2-staging | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton issue #30** | Endfield CN | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton issue #433** | — | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**What these logs prove:**

- WineHQ 59411's log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\Device\ACE-BASE"`), DXVK/Vulkan initializing on the GPU, and *then* a clean Wine "unimplemented function … aborting" (a graceful missing-export relay abort → winedbg).
- These are exactly the failures dw-proton commit `b816be489` fixes: its **ntoskrnl em-backports** include `PsGetProcessImageFileName` (the exact 59411 blocker), and its **int3 `KiUser*Dispatcher` spoof** handles the tpshell Wine-detection stage.

---

## 2. Our macOS Failure Signature (What We Actually See)

Captured on Apple M3 / macOS 26.5.2 with CrossOver 26.3.0 and 27.0 Preview (see [docs/10-milestone-1-results.md](../10-milestone-1-results.md)):

| | Linux (dw-proton scope) | **macOS / CrossOver (our reality)** |
|---|---|---|
| **Where it dies** | **After** the protector runs and **after** ACE loads (`\Device\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell / VMProtect/TenProtect) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed** (needs `+relay`; may well happen — see [docs/12](../12-stage1-protector-fault.md)) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver / macOS x86_64-specific**.

---

## 3. Side-by-Side Comparison Table

| Dimension | Linux / Proton (dw-proton) | macOS / CrossOver (Endfield_FineWine) |
|-----------|---------------------------|---------------------------------------|
| **Wine base** | Proton / dw-proton Wine (x86_64 Linux) | CrossOver Wine 11.0 (x86_64 under Rosetta 2) |
| **Graphics** | DXVK / VKD3D over native Vulkan | D3DMetal / DXMT / DXVK+MoltenVK over Metal |
| **Sync** | esync / fsync (eventfd / futex) | MSync (kqueue / Mach semaphores) |
| **32-bit support** | Classic multilib / WoW64 | `win32on64` (being retired in CX 27) |
| **ACE driver** | `ACE-BASE.sys` shim via ntoskrnl backports | Same target, but never reached |
| **First failure** | Missing `ntoskrnl.exe` export (late) | `EndfieldBase.dll` protector loop (early) |
| **dw-proton fix applies?** | Yes — fixes the observed abort | **Partially** — int3 spoof is a Stage 1 candidate; ntoskrnl backports are Stage 2 (unreached) |
| **Blocker class** | Missing kernel API surface | Exception-dispatch / unwind loop in protector |

---

## 4. The Two-Stage Model (Key Mental Model)

The comparison revealed that Endfield's launch has two independent gates. dw-proton's patch set actually spans both, which was not obvious from early summaries.

```mermaid
flowchart TD
    Start[Game Launch] --> Stage1{"STAGE 1:\nProtector Self-Check\n(tpshell / EndfieldBase.dll)"}
    
    Stage1 -->|Linux: PASSES| Stage2Linux{"STAGE 2:\nACE Init\n(ace-base.sys + dispatcher + timing)"}
    Stage1 -->|macOS: FAILS HERE| FailMac[Execute-fault at 0x6CD268<br/>→ collided unwind ×273<br/>→ stack overflow<br/>← WE ARE STUCK HERE]
    
    Stage2Linux -->|Stock Wine: fails on missing ntoskrnl export<br/>→ dw-proton b816be489 fixes| SuccessLinux[Game launches on Linux]
    Stage2Linux -->|macOS: UNREACHED| FailMac2[Never gets here on macOS]
    
    subgraph dw-proton patches
        Int3["int3 KiUser*Dispatcher spoof\n(misc/0002+0003) — Stage 1 candidate"]
        Ntoskrnl["ntoskrnl.exe em-backports\n(17 functions) — Stage 2"]
        QPC["NtDelayExecution QPC timing\n(misc/0004) — Stage 2"]
    end
    
    Int3 --> Stage1
    Ntoskrnl --> Stage2Linux
    QPC --> Stage2Linux
```bash

**So:** the dw-proton set is **not** purely a Stage 2 fix. The int3 dispatcher spoof targets `tpshell` = `EndfieldBase.dll` = our Stage 1 protector. It is therefore a **Stage 1 fix candidate** — possibly *our* fix. The ntoskrnl backports target Stage 2 and remain unreached until Stage 1 clears.

---

## 5. Why Stage 1 Passes on Linux but Fails on macOS (Hypotheses)

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). **"It got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault / exception-trampoline scheme:

### Hypothesis 1: Rosetta 2 translation of self-modifying / exception-based code (Leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2: Wine-on-macOS exception delivery vs Linux signals (Leading)

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### Hypothesis 3: Preferred-base contention specific to CrossOver's macOS address space (Weaker)

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver. If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. (Linux also relocates, so this is weaker than H1/H2.)

> **Honest expectation:** Stage 1 may be harder than the entire dw-proton port. It is a compatibility bug, not a kernel-anti-cheat wall, but it is unsolved and may be difficult.

---

## 6. What This Means for the Porting Plan

| Item | Status | Implication |
|------|--------|-------------|
| **Stage 2 (dw-proton port)** | Staged but **blocked** behind Stage 1 | We still set up the build + patches now, because any Stage 1 fix also requires a rebuildable Wine. |
| **Stage 1 (protector fault)** | **Critical path** | Needs a custom Wine we can instrument and patch: test exception-handling behavior, image-base changes, and Rosetta interaction. |
| **Build requirement** | x86_64 Wine under Rosetta 2 | The int3 hack is `#ifdef __x86_64__` — only compiles into an x86_64 build. Native arm64 CrossOver would compile it out entirely. |

**Next decisive experiments** (see [docs/12-stage1-protector-fault.md](../12-stage1-protector-fault.md)):

1. **E1 — `+relay` trace (no build needed):** Confirm whether tpshell calls `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`, and capture the first collided unwind's handler `ControlPc` and the value it branches to.
2. **E2 — Build + apply the int3 spoof:** If Endfield runs past `0x6CD268`, the "macOS-specific" framing was largely an artifact; proceed to Stage 2. If it still loops, isolate the macOS residual for a CodeWeavers bug report.

---

## 7. Practical Example: Capturing the Failure Signature

CrossOver's `bin/wine` is a Perl wrapper that overwrites an exported `WINEDEBUG`. Use `CX_LOG` and `--debugmsg` instead:

```bash

# Full capture (recommended — baked into scripts/01-capture-failure.sh)

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt" \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"

# Lightweight: only the channels you ask for, on stderr

"/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" > wine.log 2>&1
```html

**What to look for in the log:**

```text

# The macOS signature (Stage 1 failure):

seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840

# The Linux signature (Stage 2 failure, NOT what we see on macOS):

wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

---

## 8. Troubleshooting Tips

| Symptom | Likely Cause | Action |
|---------|--------------|--------|
| Log shows `unimplemented function ntoskrnl.exe.*` | Stage 2 failure (Linux-style) | You've cleared Stage 1. Apply dw-proton ntoskrnl backports ([docs/02](../02-dwproton-ace-patches.md)). |
| Log shows `c0000005` at `0x6CD268` + `collided unwind` | Stage 1 failure (macOS-specific) | You are here. Run E1 (`+relay`) then E2 (int3 spoof build/test). |
| No `unimplemented function` abort at all | ACE force-quitting categorically | **Kill signal** — investigate whether ACE logged an environment verdict before continuing. |
| `GetProcAddress("KiUser*Dispatcher")` not seen in log | You didn't use `+relay` | Re-run with `--debugmsg +relay` (filter via `HKCU\Software\Wine\Debug\RelayInclude` if the log is too large). |

---

## 9. Ruled Out / Not Our Bug

- **`RyuConnor/Arknights
