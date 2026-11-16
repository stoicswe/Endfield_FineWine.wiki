# Stage 1: Protector Fault (`EndfieldBase.dll`)

> **Status:** ✅ **Solved** — kept as the investigation record.  
> **Section:** Project History  
> **Related:** [Milestone 1 Results](../10-milestone-1-results.md) · [Working Solution](../13-working-solution.md) · [Stage 2: dw-proton ACE Patches](../02-dwproton-ace-patches.md)

---

## Overview

Stage 1 is the **first hard blocker** that prevents *Arknights: Endfield* from launching on macOS through CrossOver. Before the game ever reaches the ACE anti-cheat initialization (stage 2), it crashes inside `EndfieldBase.dll` — the VMProtect/TenProtect ("tpshell") protector layer that runs ahead of ACE.

This page documents:
1. The exact failure signature observed on stock CrossOver 26.3 / 27 Preview.
2. The root cause: Rosetta 2 raising an illegal-instruction fault on a plain multi-byte NOP (`0F 1F`).
3. The fix: decoding and skipping the NOP in Wine's signal handler.
4. Prior art, related issues, and the experiments that confirmed the mechanism.

> **Bottom line:** This is a **user-space-fixable compatibility bug**, not a kernel anti-cheat wall. It is squarely on the dw-proton path and was resolved with a ~10-line patch to `dlls/ntdll/unix/signal_x86_64.c`.

---

## Symptoms

### What the user sees

- The Gryphline launcher starts and appears to work.
- Clicking **Launch** starts `Endfield.exe`, which runs for a few seconds and then disappears.
- No Windows crash dialog appears; the process simply exits and may relaunch (anti-tamper watchdog behavior).
- No macOS `.ips` crash report is produced, because the exception is handled internally by the protector's SEH loop — it is not an unhandled crash.

### Log signature (decisive trace)

From `~/endfield-debug/20260714-152216/cxlog.txt`:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```

### Failure timeline

| Step | What happens |
|------|--------------|
| 1 | `Endfield.exe` and `EndfieldBase.dll` load normally. No ACE module loads yet. |
| 2 | `EndfieldBase.dll` runs anti-debug / environment probing via `NtQueryInformationProcess` (hundreds of calls: `ProcessDebugPort`, `ProcessWow64Information`, `ProcessExecuteFlags`, etc.). |
| 3 | Execution jumps to an invalid address `0x6CD268` and attempts to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (execute/DEP fault). |
| 4 | The protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** → `collided unwind`. |
| 5 | The loop runs ~273× until `stack overflow` → thread dies → process relaunches → loop repeats. |

---

## Root Cause Analysis

### The exception chain (corrected understanding)

The `0x6CD268` execute-fault is **not** the root cause — it is the protector's mis-computed recovery from an earlier exception. The actual sequence is:

1. **First exception:** `EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)` inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM section).
2. The protector's SEH handler processes it.
3. During its unwind, it jumps to `0x6CD268` → the collided-unwind loop → stack overflow.

So `0x6CD268` is a symptom; the illegal instruction is the disease.

### The faulting instruction

Instrumentation of the illegal-instruction handler captured the exact bytes:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** This is the core bug.

VMProtect emits `0F 1F` NOPs *pervasively* — 23,227 of them fire in a single launch. Each one Rosetta rejects, and each rejection feeds the protector's exception-based control flow.

### Why Wine's existing hack didn't catch it

Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already contains a CrossOver hack called `handle_cet_nop` that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. However, it had **no case for `0F 1F`**, so the NOP fell through to `c000001d`.

### The collided-unwind loop

```text
jmp 0x6CD268 (unmapped) → c0000005 EXECUTE fault (info[0]=8)
  → the fault happens INSIDE an RtlUnwindEx handler, so Wine's unwind_exception_handler
     reports it as a "collided unwind" and RESUMES the original unwind
  → the resumed unwind re-invokes the handler continuation → re-jmps to the SAME 0x6CD268 → re-faults
  → each re-fault nests a fresh exception frame → after ~273 the guard page is hit →
     virtual_setup_exception "stack overflow" → abort_thread(1) → game relaunches → loop
```

Key findings from Wine-source analysis:

- **The collided-unwind loop and stack overflow are portable C — byte-identical on macOS and Linux.** Wine is not buggy here; it faithfully resumes an unwind whose handler re-faults. The loop is a *symptom*, not the disease.
- **`0x6CD268` is mapped+executable on Linux but unmapped on macOS.** On Linux the `jmp` succeeds and control proceeds to ACE init; on macOS it re-faults forever.
- **`info[0]=8` (execute-fault) survives only because DEP is ENABLED** in the process. `segv_handler` downgrades an execute-fault to a read-fault unless `NtQueryInformationProcess(ProcessExecuteFlags)` reports DEP enabled — and the protector's own anti-debug enables it.
- The `~273` count differs from Linux partly because Apple Silicon uses **16 KB host pages** (fewer nested frames fit) vs Linux 4 KB.

### Why stage 1 passes on Linux but fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region, so relocation alone is not the differentiator. The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

| # | Hypothesis | Confidence |
|---|------------|------------|
| 1 | **Rosetta 2 translation** of the protector's exception-based / self-modifying code produces the bad `0x6CD268` target where native x86_64 Linux does not. | Leading |
| 2 | **Wine-on-macOS exception delivery** (Mach exceptions / BSD signals) vs Linux signals mishandles the protector's rapid re-fault. | Leading |
| 3 | **Preferred-base contention** specific to CrossOver's macOS address space. | Weaker (Linux relocates too) |

---

## The Fix

### Patch location

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Function:** `segv_handler` → `handle_cet_nop`  
**Patch set:** `patches/x64/stage1-macos/`

### Implementation

Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it.

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

```c
/* In handle_cet_nop(), inside the switch on the second opcode byte: */
case 0x1F:
    /* Multi-byte NOP (0F 1F). Rosetta 2 faults on these; skip them.
     * Decode length: modrm byte, optional SIB, optional displacement. */
    {
        BYTE modrm = *(BYTE *)(context->Eip + 1);
        int len = 2; /* 0F 1F */
        int mod = (modrm >> 6) & 3;
        int rm  = modrm & 7;

        len++; /* modrm */
        if (mod != 3 && rm == 4) len++; /* SIB present */
        if (mod == 0 && rm == 5) len += 4; /* disp32 */
        else if (mod == 1) len += 1;       /* disp8 */
        else if (mod == 2) len += 4;       /* disp32 */

        context->Eip += len;
        return EXCEPTION_CONTINUE_EXECUTION;
    }
```

### Verification results

| Metric | Before fix | After fix |
|--------|------------|-----------|
| `c000001d` (illegal instruction) | 23,227+ | **0** |
| `0x6CD268` execute-fault | Constant | **0** |
| Stack overflow | Yes | **0** |
| Protector runs | No | **Yes** |
| ACE loads | No | **Yes** (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys`) |

This achieves **exact parity with working Linux/dw-proton**. The game then proceeds to stage 2 (the `ntoskrnl.exe.KeAcquireGuardedMutex` abort fixed by dw-proton's em-backports).

### Why this matters generally

This is a Rosetta-2 NOP-handling gap that affects **any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon** (cf. WineHQ Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## Prior Art

| Report | Title | Relevance |
|--------|-------|-----------|
| [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) | VMProtect-3.x 64-bit app (MetaTrader 5) runs on Linux Wine but faults on macOS Wine | **Near-exact analog:** identical exception family (`c0000005` + `RtlUnwindEx` + stack overflow). Status: NEW, unfixed. Confirms this is a known macOS-specific class. |
| [WineHQ Bug 34254](https://bugs.winehq.org/show_bug.cgi?id=34254) | Same terminal signature | Different (generic C++ EH) root cause. |
| [vinegar #382](https://github.com/vinegar/vinegar/issues/382) | Roblox/Hyperion protector kill | Identical `virtual_setup_exception stack overflow … 0x6ffff…` in the same relocated range. Unfixed. |
| [dawn issue #12](https://dawn.wine/dawn-winery/dwproton/issues/12) | "macOS is detected as Virtual Machine" | VMProtect detects Wine-on-macOS as a VM where Linux doesn't. Adjacent. |

No public report shows the exact `0x6CD268` from `EndfieldBase.dll+0x4b02d0` signature, but the mechanism is corroborated on all sides.

---

## Related Fixes (Stage 2)

Once stage 1 is cleared, the game reaches the ACE initialization stage, which requires the dw-proton port:

| Component | Patch | Purpose |
|-----------|-------|---------|
| `kernel32.dll` | `KiUser*Dispatcher