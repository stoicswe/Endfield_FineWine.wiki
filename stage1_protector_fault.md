# Stage 1: The `EndfieldBase.dll` Protector Fault

> **Status: ✅ SOLVED** — This document records the investigation that led to the fix. The working solution is deployed in the patched CrossOver build. For the deployed fix and reproduction steps, see [The Working Solution](13-working-solution.md).

---

## Overview

The **Stage 1 protector fault** was the first and most critical blocker preventing *Arknights: Endfield* from launching on macOS under CrossOver. It occurred inside the game's anti-tamper layer (`EndfieldBase.dll`, a VMProtect/TenProtect "tpshell" runtime) **before the ACE anti-cheat even loaded**.

This fault was **macOS-specific** — the same protector runs correctly on Linux under dw-proton — and manifested as an infinite exception-handling loop ending in stack overflow.

---

## The Failure Signature

### Observed Behavior (CrossOver 26.3 / 27 Preview, Apple M3, macOS 26.5)

| Step | What Happens |
|------|--------------|
| 1 | `Endfield.exe` and `EndfieldBase.dll` load successfully (both `native`) |
| 2 | `EndfieldBase.dll` runs heavy anti-debug/environment probing via `NtQueryInformationProcess` (hundreds of calls) |
| 3 | Execution jumps to **constant address `0x6CD268`** and attempts to execute it |
| 4 | `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (**execute/DEP fault**) |
| 5 | Protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but **re-enters itself repeatedly** |
| 6 | Log prints `unwind_exception_handler detected collided unwind` ~273 times |
| 7 | `err:virtual:virtual_setup_exception stack overflow` → thread dies |
| 8 | Process relaunches (watchdog) → loop repeats indefinitely |

### Key Log Excerpt

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

---

## Root Cause Analysis

### The Instruction That Triggered It

Instrumentation of the illegal-instruction handler revealed the **first exception** (before the `0x6CD268` execute-fault) was an **`EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)`** inside `EndfieldBase.dll`'s `.tvm0` section (VMProtect VM).

**The faulting instruction bytes:**
```asm
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

### Why Rosetta 2 Faults on a Plain NOP

- VMProtect emits **multi-byte `0F 1F` NOPs pervasively** (23,227 fired in one launch)
- Wine's `segv_handler` (`TRAP_x86_PRIVINFLT` case) already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on
- **But it had no case for `0F 1F`** — so the NOP fell through to `c000001d`
- The protector's SEH handler processed this illegal-instruction fault, miscomputed a recovery address (`0x6CD268`), and jumped there → collided unwind → stack overflow

### Why This Is macOS-Specific

| Factor | Linux (dw-proton) | macOS (CrossOver + Rosetta 2) |
|--------|-------------------|-------------------------------|
| `0F 1F` NOP execution | Native x86_64 — no fault | Rosetta 2 translation raises `EXC_BAD_INSTRUCTION` |
| Exception delivery | Linux signals | Mach exceptions → BSD signals (different path) |
| `handle_cet_nop` coverage | Not needed | Needed `0F 1F` case — **missing** |

This is a **Rosetta 2 bug** in how it delivers CPU exceptions for certain x86_64 instruction forms. It affects **any VMProtect/TenProtect-protected game** on Apple Silicon (cf. [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)).

---

## The Fix

### Patch: `patches/stage1-macos/0001-ntdll-Add-0F-1F-NOP-skip-to-handle_cet_nop.patch`

**File modified:** `dlls/ntdll/unix/signal_x86_64.c` (in `handle_cet_nop`)

**Change:** Add a `case 0x1F` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it.

```c
/* In handle_cet_nop, after the 0F 1E case: */
case 0x1F:  /* multi-byte NOP (0F 1F /0) */
{
    /* ModR/M byte is at RIP+2 */
    unsigned char modrm = *(unsigned char *)(context->Rip + 2);
    unsigned int len = 3;  /* 0F 1F + modrm */
    
    if ((modrm & 0xC7) == 0x00) {  /* /0 = NOP */
        /* SIB byte present if mod != 3 and r/m == 4 */
        if ((modrm & 0xC0) != 0xC0 && (modrm & 0x07) == 0x04) {
            len++;  /* SIB */
            unsigned char sib = *(unsigned char *)(context->Rip + len - 1);
            /* disp32 if base == 5 and mod == 0 */
            if ((sib & 0x07) == 0x05 && (modrm & 0xC0) == 0x00) len += 4;
        }
        /* disp8/32 from mod */
        else if ((modrm & 0xC0) == 0x40) len += 1;   /* disp8 */
        else if ((modrm & 0xC0) == 0x80) len += 4;   /* disp32 */
    }
    context->Rip += len;
    return TRUE;
}
```html

**Why this is safe:** A `0F 1F /0` NOP has **zero side effects** — it only consumes bytes. Skipping it is semantically exact.

### Result After Fix

| Metric | Before Fix | After Fix |
|--------|------------|-----------|
| `c000001d` (illegal instruction) | 23,227 per launch | **0** |
| `0x6CD268` execute faults | 273 per launch | **0** |
| Stack overflow crashes | Every launch | **0** |
| Protector execution | ❌ Loops forever | ✅ Completes |
| ACE loading | Never reached | ✅ `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` all load |

The game then proceeds to **Stage 2** (the `ntoskrnl.exe` unimplemented-function aborts that dw-proton fixes).

---

## Investigation Timeline

### Phase 1: Capture the Real Failure (Milestone 1)

- **Tool:** `scripts/01-capture-failure.sh` (uses `CX_LOG` + `--wait-children` + `--debugmsg`)
- **Finding:** Failure is in `EndfieldBase.dll`, not ACE; no `ntoskrnl` aborts observed
- **Document:** [10-milestone-1-results.md](10-milestone-1-results.md)

### Phase 2: Linux vs macOS Comparison

- **Finding:** Linux/dw-proton fails at **Stage 2** (missing `ntoskrnl` exports); macOS fails at **Stage 1** (protector fault)
- **Document:** [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md)

### Phase 3: Prior Art Hunt

- **WineHQ Bug 45083** — Near-exact analog: VMProtect 3.x app (MetaTrader 5) works on Linux Wine, faults on macOS Wine with identical `collided unwind` + `stack overflow` signature. Status: **NEW, unfixed**.
- **WineHQ Bug 34254** — Same terminal signature, different root cause.
- **vinegar #382** — Identical `virtual_setup_exception stack overflow` for Roblox/Hyperion.
- **Conclusion:** This is a **known class of macOS-specific Wine/VMProtect incompatibility**, never publicly solved.

### Phase 4: Hypothesis Testing

| Hypothesis | Test | Result |
|------------|------|--------|
| AVX-512 / `emulate_xgetbv` over-advertising | Instrument faulting bytes | ❌ Wrong — instruction was `0F 1F C1` (NOP) |
| Missing `KiUser*Dispatcher` int3 spoof | Check `+relay` for `GetProcAddress` | Unverified (needs `+relay`); but NOP fault precedes it |
| Rosetta faults on `0F 1F` NOP | Add `0F 1F` case to `handle_cet_nop` | ✅ **Confirmed — fixes the fault** |

---

## Related Patches & Files

| File | Purpose |
|------|---------|
| `patches/stage1-macos/0001-ntdll-Add-0F-1F-NOP-skip-to-handle_cet_nop.patch` | **The fix** — skip `0F 1F` NOPs in Rosetta signal handler |
| `dlls/ntdll/unix/signal_x86_64.c` | Location of `handle_cet_nop` and `segv_handler` |
| `patches/stage2-dwproton/` | Stage 2 patches (dw-proton backports) — applied **after** Stage 1 clears |

---

## Verification

### Build & Test Commands

```bash

# 1. Build patched Wine (includes Stage 1 fix)

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Launch and verify no protector loop

DEBUG=light ./scripts/launch-endfield.sh

# Should reach login screen without stack overflow

```text

### Expected Log Output (Success)

```text
set_graphics_backend using d3dmetal as the graphics backend

# ... normal initialization ...

# NO "detected collided unwind" or "stack overflow" messages

# Game reaches login screen

```text

---

## Upstreaming

Both Rosetta 2 signal-handling fixes (`0F 1F` NOP skip + privileged `mov cr3` classification) are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title. They should be reported to **CodeWeavers** with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference.

---

## See Also

| Document | Description |
|----------|-------------|
| [13-working-solution.md](13-working-solution.md) | Complete deployed solution with both Stage 1 and Stage 2 fixes |
| [10-milestone-1-results.md](10-milestone-1-results.md) | Original failure capture and analysis |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Why Linux and macOS failures differ |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Stage 2: the dw-proton patches for ACE/ntoskrnl |
| [patches/stage1-macos/](../patches/stage1-macos/) | The actual patch files |
| [scripts/build-wine.sh](../scripts/build-wine.sh) | Build script that applies all patches |

---

## Technical Deep Dive (For Contributors)

### Why the Collided Unwind Loop Occurs

1. Protector triggers illegal-instruction fault on `0F 1F` NOP
2. SEH handler at `EndfieldBase.dll+0x4b02d0` catches it
3. Handler **miscomputes recovery address as `0x6CD268`** (unmapped)
4. `jmp 0x6CD268` → execute fault (`c0000005`, `info[0]=8`)
5. Fault occurs **inside** the SEH handler → Wine's `unwind_exception_handler` detects **collided unwind**
6. Wine correctly **resumes the original unwind** (Windows-faithful)
7. Resumed unwind re-invokes the **same handler continuation** → re-jumps to `0x6CD268`
8. Each iteration nests a new exception frame → ~273 iterations → guard page hit → stack overflow

### Why `info[0]=8` (Execute Fault) Survives

- `segv_handler` downgrades execute faults to read faults **unless** `NtQueryInformationProcess(ProcessExecuteFlags)` reports DEP enabled
- The protector's own anti-debug **enables DEP** via `ProcessExecuteFlags` (class `0x22`, 137 hits)
- On macOS, `ERROR_sig` (x86 page-fault error code yielding bit `0x08`) is **synthesized by Rosetta 2**, not delivered by hardware — a key macOS/Linux divergence

### Why the Fix Is in `handle_cet_nop`

CrossOver already maintained `handle_cet_nop` to skip `0F 1E` (CET `RDSSP`/`ENDBR`) NOPs that Rosetta faults on. The `0F 1F` multi-byte NOP is the **exact same class of instruction** — a harmless NOP that Rosetta misclassifies. Extending the existing handler is the architecturally correct fix.

---

## Historical Notes

> **Superseded Hypothesis (AVX-512 / `emulate_xgetbv`)**  
> Early investigation suspected Rosetta's `emulate_xgetbv` over-advertised AVX-512 (`0xE7`), causing the protector to execute AVX-512 instructions that Rosetta rejects. **Disproven** by instruction-byte capture showing `0F 1F C1` (NOP). Kept here only as investigation record.

> **Correction: "Linux Runs Fine"**  
> Earlier notes claimed the protector runs fine on vanilla Linux Wine. **Correction:** The Linux control was **dw-proton (patched)**, not vanilla. Vanilla/GE-Proton without the dw-proton tpshell hack **also fails** on Endfield (GE #433). The Stage 1 fault may be partially addressed by the dw-proton int3 spoof — but the `0F 1F` NOP fault is a **separate, earlier** macOS-specific issue.

---

*Last updated: 2026-09-23 | Part of the Endfield_FineWine Project History*
