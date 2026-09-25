# Stage 1: The `EndfieldBase.dll` Protector Fault

> **Status: ✅ SOLVED** — This document preserves the complete investigation record. The fault was fixed by the `0F 1F` NOP-skip patch in [`patches/stage1-macos/`](../patches/stage1-macos/); the final outcome and complete patch set are documented in [13-working-solution.md](13-working-solution.md).

---

## Overview

The **Stage 1 protector fault** was the first and most critical blocker preventing Arknights: Endfield from launching on macOS through CrossOver Wine. This fault occurred in `EndfieldBase.dll` — the game's VMProtect/TenProtect "tpshell" anti-tamper layer — **before** the ACE anti-cheat even began to load.

### Key Facts

| Aspect | Details |
|--------|---------|
| **Component** | `EndfieldBase.dll` (VMProtect/TenProtect "tpshell" runtime) |
| **Failure Type** | `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) → SEH collided-unwind loop → stack overflow |
| **Root Cause** | Rosetta 2 incorrectly faults on multi-byte `0F 1F` NOP instructions |
| **Fix Location** | `dlls/ntdll/unix/signal_x86_64.c` — `handle_cet_nop` function |
| **Patch** | [`patches/stage1-macos/0001-ntdll-skip-0f1f-nop.patch`](../patches/stage1-macos/0001-ntdll-skip-0f1f-nop.patch) |
| **Impact** | General CrossOver-on-Apple-Silicon bug affecting any VMProtect/TenProtect title |

---

## The Fault Sequence

### Observed Behavior (Stock CrossOver 26.3/27)

```text
1. Endfield.exe and EndfieldBase.dll load successfully
2. EndfieldBase.dll runs anti-debug probes via NtQueryInformationProcess:
  - ProcessDebugPort (0x07): 21 hits
  - ProcessWow64Information (0x1a): 71 hits  
  - ProcessExecuteFlags (0x22): 137 hits
3. Execution jumps to invalid address 0x6CD268 → EXCEPTION_ACCESS_VIOLATION (c0000005)
4. Protector's SEH handler at EndfieldBase.dll+0x4b02d0 catches it
5. Under Wine's exception dispatch, handler re-enters itself repeatedly
6. Loop: 273× c0000005 → "detected collided unwind" → virtual_setup_exception stack overflow
7. Thread dies, process relaunches (anti-tamper watchdog), infinite loop
```text

### Critical Discovery: The Faulting Instruction

Instrumentation of the illegal-instruction handler revealed the **actual** faulting instruction:

```asm
0f 1f c1   =   nop ecx   ; multi-byte NOP, group 0F 1F /0
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.**

---

## Root Cause Analysis

### Why This Happens

1. **VMProtect emits `0F 1F` multi-byte NOPs pervasively** — 23,227+ per launch in `EndfieldBase.dll`'s `.tvm0` section
2. **CrossOver's `handle_cet_nop`** (in `signal_x86_64.c`) already handles CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on
3. **But it had NO case for `0F 1F`** — so these NOPs fell through to `EXCEPTION_ILLEGAL_INSTRUCTION`
4. The protector's SEH handler processes the exception, but during unwind computes a bad recovery address (`0x6CD268`)
5. This triggers a **collided unwind** loop (Wine faithfully resumes an unwind whose handler re-faults)
6. After ~273 iterations, the guard page is hit → stack overflow → thread abort

### Why It's macOS-Specific

| Platform | Behavior |
|----------|----------|
| **Linux (native x86_64)** | `0F 1F` NOPs execute natively — no fault, protector runs fine |
| **macOS (Rosetta 2)** | Rosetta translates x86_64→ARM64; certain `0F 1F` forms raise `EXC_BAD_INSTRUCTION` |
| **Windows (native)** | Executes normally — no exception |

This is a **Rosetta 2 translation bug**, not a Wine bug. Wine's collided-unwind logic is correct and portable.

---

## Prior Art & Corroboration

This exact failure class is documented but **never publicly fixed**:

| Reference | Description |
|-----------|-------------|
| **WineHQ Bug 45083** | VMProtect 3.x app (MetaTrader 5) runs on Linux Wine but faults on macOS Wine with identical signature: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow". Status: **NEW**, unfixed. |
| **WineHQ Bug 34254** | Same terminal signature, different (generic C++ EH) root cause. |
| **vinegar #382** | Identical `virtual_setup_exception stack overflow … 0x6ffff…` kill for Roblox/Hyperion protector. Unfixed. |
| **dawn issue #12** | "macOS is detected as Virtual Machine" — VMProtect detects Wine-on-macOS as VM via CPUID/hypervisor-bit handling by Rosetta. Adjacent issue. |

**No public report shows our exact signature** (`0x6CD268` from `EndfieldBase.dll+0x4b02d0`), but the mechanism is corroborated on all sides.

---

## The Fix

### Patch: `0001-ntdll-skip-0f1f-nop.patch`

Applied to `dlls/ntdll/unix/signal_x86_64.c` in the `handle_cet_nop` function:

```c
/* Existing CET NOP handling (0F 1E / RDSSP) */
case 0x1E:
    /* ... existing RDSSP skip logic ... */
    break;

/* NEW: Handle 0F 1F multi-byte NOPs */
case 0x1F:
    /* 0F 1F /0 — multi-byte NOP with ModR/M, optional SIB, optional displacement.
    - Zero side effects; safe to skip by advancing RIP past the instruction. */
    {
        unsigned char modrm = *(unsigned char *)(context->Rip + 2);
        unsigned int len = 3;  /* 0F 1F + ModR/M */
        if ((modrm & 0xC7) == 0x04) {  /* SIB present */
            unsigned char sib = *(unsigned char *)(context->Rip + 3);
            len++;
            if ((sib & 0x07) == 0x05 && (modrm & 0xC0) == 0x00) {
                /* disp32 */
                len += 4;
            }
        } else if ((modrm & 0xC0) == 0x00 && (modrm & 0x07) == 0x05) {
            /* disp32 without SIB */
            len += 4;
        } else if ((modrm & 0xC0) == 0x40) {
            /* disp8 */
            len += 1;
        } else if ((modrm & 0xC0) == 0x80) {
            /* disp32 */
            len += 4;
        }
        context->Rip += len;
        return TRUE;  /* Exception handled — resume at next instruction */
    }
```html

### Why This Is Safe

- `0F 1F /0` NOPs have **zero architectural side effects** — they only consume bytes
- Advancing `RIP` past the instruction is semantically identical to executing it
- The fix is **minimal, targeted, and upstreamable** — belongs in CrossOver's `handle_cet_nop` alongside the existing `0F 1E` case

---

## Investigation History

### Superseded Hypotheses (Kept for Record)

<details>
<summary><strong>AVX-512 / <code>emulate_xgetbv</code> Hypothesis (Incorrect)</strong></summary>

Early investigation suspected that CrossOver's `emulate_xgetbv` was over-advertising AVX-512 support (bit `0xE7` in `XCR0`) on macOS 15+, causing the protector to emit AVX-512 instructions that Rosetta rejects.

**Disproven by instruction-byte capture:** The faulting instruction was `0F 1F C1` (a NOP), not an AVX-512 opcode. The AVX-512 hypothesis was a red herring caused by the protector's anti-debug `ProcessExecuteFlags` probes coinciding with the NOP fault.
</details>

### Key Experiments

| Experiment | Purpose | Outcome |
|------------|---------|---------|
| **E1: `+relay` trace** | Check if tpshell calls `GetProcAddress("KiUser*Dispatcher")` | Deferred — fault occurs before this stage |
| **E2: Build + apply int3 spoof** | Test if dw-proton's tpshell workaround fixes `0x6CD268` | **Not needed** — root cause was NOP fault, not dispatcher hooking |
| **E3: Memory layout — map `0x6CD268`** | Make the bad target valid if int3 spoof failed | Not needed |
| **E4: DEP / ProcessExecuteFlags hook** | Downgrade execute-fault to read-fault | Not needed |
| **E5: Rosetta synthesized fields** | Compare `ERROR_sig`/CONTEXT to Windows | Not needed |

**The decisive experiment was simply instrumenting the illegal-instruction handler to log the faulting bytes** — which immediately revealed the `0F 1F` NOP.

---

## Resolution & Verification

### After Applying the Patch

| Metric | Before Fix | After Fix |
|--------|------------|-----------|
| `c000001d` (illegal instruction) | 23,227+ per launch | **0** |
| `0x6CD268` execute faults | 273 per launch | **0** |
| Stack overflow aborts | Every launch | **0** |
| ACE modules loaded | Never | ✅ `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys` |
| Game state | Infinite relaunch loop | **Reaches login screen** |

### Verification Commands

```bash

# Build with the patch applied

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Launch and verify no NOP faults in log

DEBUG=light ./scripts/launch-endfield.sh 2>&1 | grep -c "0F 1F"

# Should output: 0

```html

---

## Broader Impact

This fix resolves a **general CrossOver-on-Apple-Silicon compatibility bug** affecting any title protected by VMProtect/TenProtect that uses multi-byte `0F 1F` NOPs. It should be **upstreamed to CodeWeavers** (with WineHQ Bug 45083 as reference) to benefit the wider ecosystem.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [13-working-solution.md](13-working-solution.md) | Complete working solution: both Rosetta fixes, full patch set, deployment, graphics lessons |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The captured failure signature that gated all further work |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Why dw-proton patches are necessary-but-not-sufficient; the two-stage model |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Stage 2: the dw-proton ACE patches (ntoskrnl backports, int3 spoof, QPC timing) |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Wine/OS spoofing levers |
| [patches/stage1-macos/](../patches/stage1-macos/) | The actual patch files (LGPL-2.1-or-later) |

---

## Technical Details for Contributors

### Files Modified

```bash
dlls/ntdll/unix/signal_x86_64.c
  └── handle_cet_nop() — added case 0x1F for 0F 1F multi-byte NOP decode & skip
```bash

### Patch Application

```bash

# From repository root

git apply patches/stage1-macos/0001-ntdll-skip-0f1f-nop.patch
```bash

### Testing the Fix in Isolation

```bash

# Build just the ntdll module to test

cd build/wine-build64
make dlls/ntdll/ntdll.so -j$(sysctl -n hw.ncpu)

# Verify the patch compiled in

objdump -d dlls/ntdll/ntdll.so | grep -A20 "handle_cet_nop"

# Should show the new case 0x1F block

```text

---

## Lessons Learned

1. **Instrument early, hypothesize late** — The root cause was found in minutes by logging faulting bytes, after days of theoretical hypotheses
2. **Rosetta 2 has subtle instruction-semantics bugs** — Not just missing AVX-512, but basic NOP handling
3. **VMProtect/TenProtect is exceptionally NOP-dense** — 23k+ NOPs/launch makes this fault pervasive
4. **CrossOver's existing `handle_cet_nop` was 90% of the fix** — Only the `0F 1F` case was missing
5. **This class of bug is upstreamable** — Not game-specific; fixes a whole protector family on Apple Silicon

---

## Navigation

← **Previous:** [11 — Linux vs macOS Comparison](11-linux-vs-macos-comparison.md)  
→ **Next:** [13 — The Working Solution](13-working-solution.md)  
↑ **Index:** [Project History README](README.md#project-history--research-phase-archive)
