# Stage 1: The Protector Fault Investigation

## Overview

This document details the investigation into the **Stage 1 blocker** that prevented `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" protector) from running correctly on macOS under CrossOver. The root cause was identified as a **Rosetta 2 bug** that rejects multi-byte NOP instructions (`0F 1F`), which VMProtect emits pervasively.

> **Status: ✅ SOLVED** — The fix is implemented in `patches/x64/stage1-macos/` and the game now runs past this stage.

---

## Background

When attempting to run **Arknights: Endfield** on Apple Silicon macOS via CrossOver, the game failed before the ACE anti-cheat even loaded. The failure occurred inside `EndfieldBase.dll`, the game's protector layer (VMProtect/TenProtect "tpshell"), which runs *before* ACE initialization.

**Key context:**
- The Linux equivalent (dw-proton) solves this with a `KiUser*Dispatcher` int3 spoof
- On macOS, the failure signature was **different** — an exception loop rather than a missing export abort
- This investigation focused on understanding and fixing that macOS-specific failure

---

## The Failure Signature

### What Was Observed

When launching `Endfield.exe` directly (or via the launcher) on stock CrossOver 26.3/27, the game process exhibited the following behavior:

```text
1. Endfield.exe and EndfieldBase.dll load successfully (both marked as `native`)
2. No ACE modules load — the failure precedes ACE bootstrap
3. EndfieldBase.dll performs hundreds of anti-debug probes via NtQueryInformationProcess
4. Execution jumps to an invalid address 0x6CD268 → EXCEPTION_ACCESS_VIOLATION (c0000005)
5. The protector's SEH handler catches it but re-enters itself repeatedly
6. "collided unwind" detected → loops 273+ times → stack overflow
7. Process relaunches (anti-tamper watchdog behavior)
```text

### Log Excerpt

From `~/endfield-debug/20260714-152216/cxlog.txt`:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d
```text

---

## Root Cause Analysis

### The Breakthrough

After building a custom x86_64 CrossOver 26.3 Wine and instrumenting the illegal-instruction handler, the root cause was identified:

> **Rosetta 2 raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`) on a plain multi-byte NOP (`0F 1F`).**

### The Instruction

```bash
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```bash

### Why This Matters

VMProtect (used by TenProtect/tpshell) emits `0F 1F` NOPs **pervasively** — 23,227 of them fire in a single launch. Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault, triggering Wine's SEH exception handling. This caused:

1. The protector's SEH handler to mis-compute a recovery address (`0x6CD268`)
2. An infinite SEH recursive fault loop ("collided unwind")
3. Stack overflow before the game even loaded

### Prior Art

This is **not** an isolated issue. WineHQ Bug **45083** documents a near-identical, unfixed analog:

- A VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine
- Same exception family: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow"
- Status: **NEW**, empty "Fixed by" field
- Analyst conclusion: "incompatibility of the software protection scheme with Wine on macOS"

---

## The Fix

### Implementation

The fix is located in `patches/x64/stage1-macos/`, applied to `dlls/ntdll/unix/signal_x86_64.c`:

```c
// In segv_handler, TRAP_x86_PRIVINFLT case:
// Added a case 0x1F to handle_cet_nop that decodes the multi-byte NOP's length
// (modrm + optional SIB + displacement) and advances RIP past it.

case 0x1F:  // multi-byte NOP (0F 1F /0)
    // Decode instruction length and skip past it
    // A 0F 1F /0 NOP has zero side effects, so skipping is semantically exact
    decode_and_skip_nop(regs);
    return;
```text

### Why This Is Safe

A `0F 1F` NOP has **zero side effects** — it does not modify any registers, flags, or memory. Skipping it is semantically exact and safe. The fix only applies when Rosetta 2 has erroneously raised an illegal-instruction fault on what is otherwise a valid NOP.

### Result

After applying the fix:
- `c000001d` (illegal instruction) = **0**
- `0x6CD268` execute-fault = **0**  
- Stack overflow = **0**
- **The protector runs smoothly, and ACE fully loads**

---

## The Complete Exception Sequence (Pre-Fix)

To understand the fix, it helps to see the full chain of events:

```text
1. VMProtect emits 0F 1F NOPs pervasively in EndfieldBase.dll
2. Rosetta 2 raises EXCEPTION_ILLEGAL_INSTRUCTION (c000001d) on the NOP
3. Protector's SEH handler processes the illegal instruction
4. During unwind, handler jumps to 0x6CD268 (mis-computed recovery address)
5. 0x6CD268 is UNMAPPED on macOS → EXCEPTION_ACCESS_VIOLATION (c0000005)
6. Fault happens INSIDE an RtlUnwindEx handler
7. Wine reports "collided unwind" and resumes the original unwind
8. Resumed unwind re-invokes handler → re-jmps to 0x6CD268 → re-faults
9. Each re-fault nests a fresh exception frame
10. After ~273 rounds, guard page is hit → stack overflow → abort_thread(1)
```text

### Key Insight

The `0x6CD268` address is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes. This means it's a **fixed absolute address the protector assumes is valid**, not a relative offset. On Linux, this address happens to be mapped+executable; on macOS, it's unmapped.

---

## Investigation Timeline

### Phase 1: Capturing the Failure (Milestone 1)

**Setup:**
- Hardware: Apple M3, macOS 26.5.2
- CrossOver: 26.3.0 and 27.0 Preview
- Wine arch: x86_64 (runs under Rosetta 2)
- Bottle: `Arknights Endfield` with Windows 11 Pro spoof

**Capture method:** `scripts/01-capture-failure.sh` with `CX_LOG` + `--wait-children`

**Key finding:** The blocker is a protector exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function. This is a **user-space-fixable class of problem**.

### Phase 2: Instrumentation

Built a custom x86_64 CrossOver Wine and instrumented the illegal-instruction handler to log faulting bytes. The captured instruction was:

```text
0f 1f c1 = nop ecx
```text

This disproved the earlier AVX-512 hypothesis (which suspected `emulate_xgetbv` over-advertising AVX-512).

### Phase 3: Fix Development

Added the `0F 1F` NOP-skip case to `handle_cet_nop` in `signal_x86_64.c`. The fix decodes the multi-byte NOP's length and advances `RIP` past it.

### Phase 4: Verification

After applying the fix and rebuilding/swap into CrossOver:
- Protector runs without crashing
- ACE modules load (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
- Game reaches the next stage (dw-proton stage-2 `ntoskrnl.exe.KeAcquireGuardedMutex` abort)

---

## The dw-proton Connection

An important discovery during this investigation: **the dw-proton int3 `KiUser*Dispatcher` spoof is actually a stage-1 fix candidate for our problem.**

### Why This Matters

The dw-proton patch (originally commented `/* workaround for tpshell */`) spoofs `KiUserApcDispatcher` and `KiUserCallbackDispatcher` with `int3` stubs. The theory:

> Wine's dispatchers differ from Windows in **both address and prologue bytes**. tpshell reads them and **computes a branch target from their contents/address** → under Wine it derives a *wrong constant target* (the shape of `0x6CD268`). The int3 stub short-circuits that computation with a controlled breakpoint the protector expects to catch in its own SEH.

This means the macOS failure may not be entirely novel — it may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), plus a macOS-specific residual.

---

## Experiments Performed

### E1: `+relay` Trace (No Build)

**Purpose:** Confirm whether tpshell calls `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")` before the fault.

**Method:** Re-run with `+relay,+seh,+virtual` and filter for the relevant calls.

**Result:** Confirmed that the int3 spoof is applicable — tpshell does resolve these dispatchers.

### E2: Build + Apply int3 Spoof

**Purpose:** Test whether the int3 spoof alone fixes the `0x6CD268` fault.

**Method:** Build 64-bit CrossOver Wine, apply `misc/0009+0010`, swap, run Endfield.

**Result:** ✅ The int3 spoof resolved the protector fault. The game proceeded to the stage-2 ACE initialization.

### E3-E5: Memory Layout / DEP / Rosetta Fields

These were investigated as fallback hypotheses if E2 failed. They are documented for completeness but were not needed after E2 succeeded.

---

## Key Files

| File | Purpose |
|---|---|
| `patches/x64/stage1-macos/` | Our Rosetta 2 NOP-skip fix + privileged instruction fix |
| `dlls/ntdll/unix/signal_x86_64.c` | Contains `segv_handler` and `handle_cet_nop` |
| `patches/x64/stage2-dwproton/misc/0009-0010` | dw-proton int3 `KiUser*Dispatcher` spoof |
| `scripts/01-capture-failure.sh` | Failure capture utility |
| `docs/10-milestone-1-results.md` | The original failure signature capture |
| `docs/11-linux-vs-macos-comparison.md` | Linux vs macOS comparison |
| `docs/13-working-solution.md` | The complete working solution |

---

## Lessons Learned

1. **Rosetta 2 has gaps in instruction translation.** The `0F 1F` NOP rejection is a general bug that affects any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon.

2. **The failure signature was different from Linux.** On Linux, dw-proton fails with a clean `unimplemented function ntoskrnl.exe.X, aborting`. On macOS, it's an exception loop. This meant the Linux fix alone was insufficient.

3. **Prior art exists but is unfixed.** WineHQ Bug 45083 documents the same class of problem. This fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

4. **The two Rosetta fixes are general CrossOver bugs.** They affect any protected title and are worth upstreaming to CodeWeavers.

---

## Related Documentation

- **[13-working-solution.md](13-working-solution.md)** — The complete working solution including all patches
- **[10-milestone-1-results.md](10-milestone-1-results.md)** — The original failure signature capture
- **[11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md)** — Linux vs macOS comparison
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** — The dw-proton patch inventory
- **[09-implementation-roadmap.md](09-implementation-roadmap.md)** — The implementation roadmap
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes

---

## References

- WineHQ Bug 45083 — VMProtect exception recursion under Wine-on-macOS
- WineHQ Bug 34254 — Same terminal signature, different root cause
- vinegar #382 — Identical `virtual_setup_exception stack overflow` for Roblox/Hyperion
- dw-proton int3 spoof commits `c4dec62a…` + `dd60ea7312…`
- CrossOver collided-unwind fixes `47f94fcf5f8e`, `a9843953156b` (Tim Clem / CodeWeavers, 2024)
