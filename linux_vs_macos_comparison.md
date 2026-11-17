# Linux vs macOS Comparison

## Overview

This document compares the failure signatures and execution behavior of **Arknights: Endfield** on Linux (where the dw-proton patches fix the game) versus macOS (where a different, earlier blocker exists). Understanding this divergence is critical to knowing which patches to port and what remains unsolved.

> **Key finding:** The dw-proton patches are **necessary-but-not-sufficient** for macOS. Our macOS blocker is an earlier, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.

---

## 1. The Linux Failure Signatures (What dw-proton Fixed)

On Linux, the game gets **far** before failing. Three documented failure signatures exist:

| Source | Failure | Stage |
|---|---|---|
| **WineHQ bug 59411** (2026-02-14) | `unimplemented function ntoskrnl.exe.PsGetProcessImageFileName` | Late (ACE loaded) |
| **dwproton issue #30** | `unimplemented function ntoskrnl.exe.PsGetProcessExitStatus` | Late |
| **GE-Proton issue #433** | `unimplemented function msimg32.dll.AlphaBlend` + ACE "driver error 13" | ACE init |

**Key observation:** On Linux, WineHQ 59411's log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\Device\ACE-BASE"`), DXVK/Vulkan initializing on the GPU, and *only then* a clean Wine "unimplemented function … aborting" — a graceful missing-export relay abort.

These are the failures dw-proton's commit `b816be489` fixes:
- Its ntoskrnl **em-backports include `PsGetProcessImageFileName`** (the exact 59411 blocker)
- Its int3 `KiUser*Dispatcher` spoof handles the tpshell Wine-detection stage

---

## 2. The macOS Failure: A Different, Earlier Fault

| Aspect | Linux (dw-proton fixes) | **macOS (CrossOver 26/27)** |
|---|---|---|
| Where it dies | **After** the protector runs and **after** ACE loads (`\Device\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| Failure type | **Clean** `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005)** execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| `KiUser*Dispatcher` GetProcAddress | Reached (that's what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen) |
| `unimplemented function` abort | Yes (the whole failure) | **Never emitted** |
| Missing ntoskrnl export | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**No public Linux/Proton report shows our macOS signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

---

## 3. The Two-Stage Model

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

### Critical Insight: dw-proton Spans Both Stages

The dw-proton patch set actually spans both stages — a distinction that took a second research pass to see:

- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our stage-1 protector**. It is therefore a **stage-1 fix *candidate*** — possibly *our* fix.
- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

So it is **no longer certain** our blocker is "novel and unsolved": it may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual (Bug 45083 class). Applying the int3 spoof discriminates — that's the plan in the [stage-1 protector fault docs](project-information/12-stage1-protector-fault.md).

---

## 4. Why Does Stage 1 Pass on Linux but Fail on macOS?

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

### Hypothesis 1: Rosetta 2 Translation

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not. `[leading hypothesis]`

### Hypothesis 2: Wine-on-macOS Exception Delivery

The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog); macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers. `[leading hypothesis]`

### Hypothesis 3: Preferred-Base Contention

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. `[weaker — Linux relocates too]`

---

## 5. Prior Art: A Known but Unfixed Analog

**Yes — a near-exact, documented-but-UNFIXED analog exists:**

- **WineHQ Bug 45083** — a VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." STATUS **NEW**, empty "Fixed by" field; analyst conclusion: *"incompatibility of the software protection scheme with Wine on macOS."*
- **Bug 34254** — same terminal signature, different (generic C++ EH) root cause.
- **vinegar #382** — identical `virtual_setup_exception stack overflow … 0x6ffff…` kill for Roblox/Hyperion (another protector) in the same relocated range. Unfixed.

**No public report shows our exact signature** (`0x6CD268` from `EndfieldBase.dll+0x4b02d0`) — but the mechanism is corroborated on all sides.

---

## 6. What This Means for the Plan

- **Stage 2 (dw-proton port) is staged but blocked** behind stage 1. We still set up the build + patches now, because any stage-1 fix also requires a rebuildable Wine.
- **Stage 1 becomes the critical path.** It needs a custom Wine we can instrument and patch: test exception-handling behavior, image-base changes, and Rosetta interaction.
- **Honest expectation:** stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments are (a) get a custom Wine building and swapping cleanly, then (b) bisect whether it's the exception-delivery path or Rosetta by testing targeted Wine exception/unwind changes.

---

## 7. Not Our Bug (Ruled Out)

`RyuConnor/Arknights_Endfield-Fix` (GitHub) is a **Windows-side PowerShell** workaround for a *different* access violation — a null-pointer crash in the Qt launcher `PlatformProcess.exe`, fixed with `QT_QUICK_BACKEND=d3d11`, plus ACE kernel-trace cleanup. It is **not** our `EndfieldBase.dll` game-process fault. (Noted in case the Qt backend variable ever becomes relevant to the launcher UI, but it does not address stage 1.)

---

## 8. Sources

- WineHQ bug 59411 (+ attachment 80378) — <https://bugs.winehq.org/show_bug.cgi?id=59411>
- dwproton issue #30 — <https://dawn.wine/dawn-winery/dwproton/issues/30>
- GE-Proton #433 — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- GamingOnLinux GE-Proton 10-31 — <https://www.gamingonlinux.com/2026/02/ge-proton-10-31-brings-fixes-for-arknights-endfield-duet-night-abyss-and-more/>
- Wine 5.10 "collided unwind" changelog — <https://www.winehq.org/announce/5.10>
- WineHQ Bug 45083 — <https://bugs.winehq.org/show_bug.cgi?id=45083>
- WineHQ Bug 34254 — <https://bugs.winehq.org/show_bug.cgi?id=34254>
- vinegar #382 — <https://github.com/vinegar-project/vinegar/issues/382>
- dawn issue #12 — <https://dawn.wine/dawn-winery/dwproton/issues/12>

---

## Related Documentation

| Document | What it covers |
|---|---|
| [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP). ✅ solved. |
| [13-working-solution.md](project-information/13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned after it worked. |
| [10-milestone-1-results.md](project-information/10-milestone-1-results.md) | The real failure signature captured on stock CrossOver (the stage-1 protector loop) — the observation everything else was gated on. |
| [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape. |
| [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md) | The ranked risk register and the contradictions between sources. |

---

## Conventions

- **Confidence** is tagged inline as `[confidence: high/medium/low]` on the claims where it matters.
- **⚠️ VERIFIER CAUTION** marks a place where the adversarial fact-check downgraded, corrected, or refuted the original research finding.
- **macOS-specific unknowns** are called out explicitly, because nearly all primary evidence is from **Linux/Proton**, and Linux→macOS portability was the central risk of the project.
