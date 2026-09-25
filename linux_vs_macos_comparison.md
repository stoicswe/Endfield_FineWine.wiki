# Linux vs macOS Comparison

> **Project History** — Researched 2026-07-14 from primary sources. This document answers the key question: *was there a log that prompted the dw-proton fix, and does that fix address our macOS crash?*

**Verdict:** The dw-proton patches are **NECESSARY-BUT-NOT-SUFFICIENT** — our macOS blocker is an earlier, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.

---

## Table of Contents

1. [The Linux Failure Signatures](#the-linux-failure-signatures)
2. [Our macOS Failure](#our-macos-failure)
3. [The Two-Stage Model](#the-two-stage-model)
4. [Why Does Stage 1 Pass on Linux but Fail on macOS?](#why-does-stage-1-pass-on-linux-but-fail-on-macOS)
5. [What This Means for the Plan](#what-this-means-for-the-plan)
6. [Not Our Bug (Ruled Out)](#not-our-bug-ruled-out)
7. [Primary Sources](#primary-sources)

---

## The Linux Failure Signatures

Yes — the log samples that prompted the dw-proton fix exist. Here are the three documented failures:

| Source | The Linux Failure | Stage |
|---|---|---|
| **WineHQ bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

### What Linux Achieves Before Failing

On Linux the game gets **far** before hitting the wall:

- WineHQ 59411's log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\Device\ACE-BASE"`)
- **DXVK/Vulkan initializing on the GPU**
- Only *then* a **clean** Wine "unimplemented function … aborting" — a graceful missing-export relay abort → winedbg

These are the failures dw-proton's commit `b816be489` fixes:
- Its ntoskrnl **em-backports include `PsGetProcessImageFileName`** (the exact 59411 blocker)
- Its int3 `KiUser*Dispatcher` spoof handles the tpshell Wine-detection stage

> 💡 **Key Insight:** On Linux, the protector (Stage 1) runs fine. The failure is always at Stage 2 (ACE init), and it's always a clean, fixable missing-export abort.

---

## Our macOS Failure

| | Linux (what dw-proton fixes) | **Our macOS (CrossOver 26/27)** |
|---|---|---|
| Where it dies | **After** the protector runs and **after** ACE loads (`\Device\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| Failure type | **Clean** `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| `KiUser*Dispatcher` GetProcAddress | Reached (that's what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen — see [Stage 1 Protector Fault](12-stage1-protector-fault.md)) |
| `unimplemented function` abort | Yes (the whole failure) | **Never emitted** |
| Missing ntoskrnl export | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

### The macOS Failure Sequence (Step by Step)

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap.

2. `EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

   | Class | Meaning | Hits |
   |---|---|---|
   | `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
   | `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
   | `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
   | `0x0c` | (debug/priority-related) | 350 |
   | `0x24`/`0x25` | ProcessCookie / image info | few |

3. Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.

4. The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.

5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.

6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

### One-Line Trace Excerpts

From `~/endfield-debug/20260714-152216/cxlog.txt`:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

### Key Observation: No Public Linux Report Shows Our Signature

- No `EndfieldBase.dll` jump to `0x6CD268`
- No `collided unwind`
- No `stack overflow` loop

It is **CrossOver/macOS-x86_64-specific**.

---

## The Two-Stage Model

The dw-proton set actually **spans both stages** — a distinction that took a second research pass to see:

```bash
STAGE 1  — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES.  The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE.  Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow.  ← WE ARE STUCK HERE. Not fixed by dw-proton.
STAGE 2  — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
           │          → THIS is what dw-proton b816be489 fixes.
           └─ macOS:  UNREACHED — we never get here.
```bash

### The Critical Insight

The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our stage-1 protector**. It is therefore a **stage-1 fix *candidate*** — possibly *our* fix.

> ⚠️ **However:** It is **no longer certain** our blocker is "novel and unsolved." It may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual (WineHQ Bug 45083 class).

Applying the int3 spoof **discriminates** between these two possibilities — that's the plan in [Stage 1 Protector Fault Investigation](12-stage1-protector-fault.md).

---

## Why Does Stage 1 Pass on Linux but Fail on macOS?

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

### 1. Rosetta 2 Translation of the Protector's Exception-Based / Self-Modifying Code

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

**[leading hypothesis]**

### 2. Wine-on-macOS Exception Delivery (Mach Exceptions / BSD Signals) vs Linux Signals

The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog). macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

**[leading hypothesis]**

### 3. Preferred-Base Contention Specific to CrossOver's macOS Address Space

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc). If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't.

**[weaker — Linux relocates too]**

### New Root-Cause Lead: Image Relocation / Load-Layout

- `EndfieldBase.dll` has **preferred base `0x180000000`** and **Wine relocates it** every run (`relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`). That region is contended — Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too (`-> 6fffff710000`).
- The fault target `0x6CD268` is **constant across all runs even though `EndfieldBase.dll`'s runtime base changes** (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). So `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed absolute address the protector assumes is valid**, and it's unmapped on Wine (the unwind shows `base 0 rip 6cd268` = no module). `Endfield.exe` itself loads at its preferred `0x140000000` (not relocated); `EndfieldBase.dll` does *not* get its preferred base.

**Hypothesis:** The VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation.

This reframes the fix hypothesis: the decisive experiment is now **Linux dw-proton bisect** — does the *same* `EndfieldBase.dll` fault at `0x6CD268` on working Linux, or sail past? If it sails past, diff Wine's relocation / address-space / exception-dispatch handling between the two to pinpoint the fix.

---

## What This Means for the Plan

### Stage 2 (dw-proton port) is Staged but Blocked

We still set up the build + patches now, because any stage-1 fix also requires a rebuildable Wine.

### Stage 1 Becomes the Critical Path

It needs a custom Wine we can instrument and patch: test exception-handling behavior, image-base changes, and Rosetta interaction.

### Honest Expectation

Stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments are:

1. **Get a custom Wine building and swapping cleanly** (milestone 4)
2. **Bisect whether it's the exception-delivery path or Rosetta** by testing targeted Wine exception/unwind changes

### Not Our Bug (Ruled Out)

`RyuConnor/Arknights_Endfield-Fix` (GitHub) is a **Windows-side PowerShell** workaround for a *different* access violation — a null-pointer crash in the Qt launcher `PlatformProcess.exe`, fixed with `QT_QUICK_BACKEND=d3d11`, plus ACE kernel-trace cleanup. It is **not** our `EndfieldBase.dll` game-process fault.

(Noted in case the Qt backend variable ever becomes relevant to the launcher UI, but it does not address stage 1.)

---

## Primary Sources

- WineHQ bug 59411 (+ attachment 80378) — <https://bugs.winehq.org/show_bug.cgi?id=59411>
- dwproton issue #30 — <https://dawn.wine/dawn-winery/dwproton/issues/30>
- GE-Proton #433 — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- GamingOnLinux GE-Proton 10-31 — <https://www.gamingonlinux.com/2026/02/ge-proton-10-31-brings-fixes-for-arknights-endfield-duet-night-abyss-and-more/>
- Wine 5.10 "collided unwind" changelog — <https://www.winehq.org/announce/5.10>
- TenProtect detection notes — <https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md>

---

## Related Documentation

| Document | What it covers |
|---|---|
| [Stage 1 Protector Fault Investigation](12-stage1-protector-fault.md) | The `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP). ✅ Solved. |
| [The Working Solution](13-working-solution.md) | ✅ Start here. The two Rosetta fixes,
