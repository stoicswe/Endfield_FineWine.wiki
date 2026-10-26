# Stage 1 Protector Fault Investigation

> **Status: ✅ SOLVED (2026-07-14)** — The fault was fixed by the `0F 1F` NOP-skip in [`patches/stage1-macos/`](../patches/stage1-macos/); the outcome and final patch set are documented in [The Working Solution](13-working-solution.md). This page preserves the full investigation record.

---

## Overview

The **Stage 1 protector fault** was the critical macOS-specific blocker that had to be resolved before the dw-proton (Stage 2) anti-cheat patches could even be reached. The fault occurred in `EndfieldBase.dll` — the game's VMProtect/TenProtect "tpshell" anti-tamper layer — which executes **before** the ACE anti-cheat initializes.

| Aspect | Detail |
|--------|--------|
| **Component** | `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") |
| **Failure Type** | `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) → collided unwind loop → stack overflow |
| **Root Cause** | Rosetta 2 raises an illegal-instruction fault on multi-byte `0F 1F` NOPs |
| **Fix** | Decode and skip `0F 1F` NOPs in `dlls/ntdll/unix/signal_x86_64.c` |
| **Patch Location** | [`patches/stage1-macos/`](../patches/stage1-macos/) |

---

## The Fault Sequence

### Observed Behavior (Stock CrossOver 26.3/27, M3 macOS 26.5)

1. `Endfield.exe` and `EndfieldBase.dll` load successfully (both `native`)
2. **No ACE module loads** — the failure precedes ACE bootstrap entirely
3. `EndfieldBase.dll` runs heavy anti-debug/environment probing via `NtQueryInformationProcess`:
  - `ProcessDebugPort` (0x07): 21 hits
  - `ProcessWow64Information` (0x1a): 71 hits  
  - `ProcessExecuteFlags` (0x22): 137 hits
  - Other classes: 350+ hits
4. Execution jumps to **invalid address `0x6CD268`** → `EXCEPTION_ACCESS_VIOLATION` (c0000005) with `info[0]=8` (execute/DEP fault)
5. Protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but **re-enters itself repeatedly** under Wine's exception dispatch
6. Loop: **273× `c0000005`** → `virtual_setup_exception stack overflow` → thread death
7. Process **re-launches** (anti-tamper watchdog) → infinite loop

### Log Excerpt (from `scripts/01-capture-failure.sh`)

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

Instrumentation of the illegal-instruction handler revealed the faulting bytes:

```asm
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain multi-byte NOP.**

### Why Wine Didn't Handle It

Wine's `segv_handler` (in `dlls/ntdll/unix/signal_x86_64.c`) already has a CrossOver hack called `handle_cet_nop` that skips CET-space `0F 1E` (RDSSP) NOPs which Rosetta wrongly faults on. **However, it had no case for `0F 1F` (multi-byte NOPs).**

VMProtect emits `0F 1F` NOPs **pervasively** — 23,227 of them fired in a single launch — and each one Rosetta rejected, causing the SEH collision loop.

### The Fix

Add a `case 0x1F` to `handle_cet_nop` that:
1. Decodes the multi-byte NOP's length (modrm + optional SIB + displacement)
2. Advances `RIP` past the instruction

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

---

## The Patch

**File:** `dlls/ntdll/unix/signal_x86_64.c` (in `handle_cet_nop`, `TRAP_x86_PRIVINFLT` case)

```c
/* Existing CET NOP handling (0F 1E) */
case 0x1E:
    /* ... existing CET NOP decode ... */
    break;

/* NEW: Multi-byte NOP (0F 1F) handling */
case 0x1F:
    {
        /* Decode modrm byte to determine instruction length */
        uint8_t modrm = *(uint8_t *)(rip + 2);
        int len = 3;  /* 0F 1F + modrm */
        
        if ((modrm & 0xC0) != 0xC0) {  /* Not register-direct */
            if ((modrm & 0x07) == 0x04) {  /* SIB byte present */
                len++;
                uint8_t sib = *(uint8_t *)(rip + len - 1);
                if ((sib & 0x07) == 0x05 && (modrm & 0xC0) == 0x00) {
                    len += 4;  /* disp32 */
                }
            } else if ((modrm & 0xC0) == 0x00 && (modrm & 0x07) == 0x05) {
                len += 4;  /* disp32 */
            } else if ((modrm & 0xC0) == 0x40) {
                len += 1;  /* disp8 */
            } else if ((modrm & 0xC0) == 0x80) {
                len += 4;  /* disp32 */
            }
        }
        gregs[REG_RIP] += len;
        return TRUE;
    }
```text

**Result:** `c000001d` = 0, `0x6CD268` execute-fault = 0, stack overflow = 0. **The protector runs, and ACE fully loads** — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`).

---

## Investigation Timeline

### Phase 1: Initial Capture (2026-07-14)

- Built custom x86_64 CrossOver-26.3 Wine
- Reproduced fault with `scripts/01-capture-failure.sh`
- Instrumented illegal-instruction handler to log faulting bytes
- **Discovered:** First exception was `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) on `0F 1F C1`, not the execute-fault at `0x6CD268`

### Phase 2: Prior Art Hunt

- **WineHQ Bug 45083** — Near-exact analog: VMProtect 3.x app (MetaTrader 5) runs on Linux Wine but faults on macOS Wine with identical exception family (recursive `c0000005` + `RtlUnwindEx` + stack overflow). Status: **NEW**, unfixed.
- **Bug 34254** — Same terminal signature, different root cause.
- **vinegar #382** — Identical stack overflow kill for Roblox/Hyperion in same relocated range.
- **dawn issue #12** — VMProtect detects Wine-on-macOS as VM (CPUID/hypervisor-bit handling by Rosetta).

### Phase 3: Wine Source Analysis

- Confirmed collided-unwind loop and stack overflow are **portable C** — byte-identical on macOS and Linux
- Root cause: `0x6CD268` is **mapped+executable on Linux but unmapped on macOS**
- `info[0]=8` (execute-fault) survives only because DEP is ENABLED (protector's anti-debug enables it)
- On macOS, `ERROR_sig` (x86 page-fault error byte yielding bit `0x08`) is **synthesized by Rosetta 2**, not delivered by hardware

### Phase 4: Correction of Earlier Assumptions

- **AVX-512 hypothesis was wrong** — the instruction was a NOP, not AVX-512
- **Linux control was dw-proton (patched), not vanilla** — vanilla/GE-Proton without dw-proton tpshell hack also fails on Endfield
- **`GetProcAddress("KiUser*Dispatcher")` claim was unreliable** — never ran `+relay`; these calls only appear in relay logs

---

## Experiments That Led to the Fix

| Experiment | Purpose | Outcome |
|------------|---------|---------|
| **E1: `+relay` trace** (no build) | Check if tpshell calls `GetProcAddress("KiUser*Dispatcher")` | Deferred — root cause found via instrumentation first |
| **E2: Build + apply int3 spoof** | Test if dw-proton's int3 hack fixes `0x6CD268` | Superseded — NOP-skip was the actual fix |
| **E3: Memory layout — map `0x6CD268`** | Make the target address valid if E2 failed | Not needed |
| **E4: DEP / ProcessExecuteFlags** | Downgrade execute-fault to read-fault | Not needed |
| **E5: Rosetta synthesized fields** | Compare Rosetta vs Linux CONTEXT fields | Not needed |

The **instrumentation-first approach** (logging faulting bytes in `segv_handler`) was decisive — it revealed the `0F 1F` NOP immediately, bypassing months of speculation about AVX-512, relocation, or exception dispatch differences.

---

## Why This Matters Generally

This is a **Rosetta 2 NOP-handling gap** that affects **any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon** (cf. WineHQ Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [13-working-solution.md](13-working-solution.md) | Complete working solution with both Rosetta fixes and full patch set |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Why dw-proton patches are necessary-but-not-sufficient |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Stage 2: the dw-proton ACE patches (em-backports, int3 spoof, QPC timing) |
| [patches/stage1-macos/](../patches/stage1-macos/) | The actual patch files |
| [scripts/build-wine.sh](../scripts/build-wine.sh) | Build script that applies the patches |

---

## Technical Notes

### Wine Source Locations (CrossOver 26.3 / Wine 11.0)

| Component | File |
|-----------|------|
| Signal handler | `dlls/ntdll/unix/signal_x86_64.c` |
| CET NOP handler | `handle_cet_nop()` in same file |
| Collided unwind | `dlls/ntdll/signal_x86_64.c` → `unwind_exception_handler()` |
| Stack overflow | `dlls/ntdll/unix/virtual.c` → `virtual_setup_exception()` |
| SEH dispatch | `dlls/ntdll/unix/seh.c` → `call_seh_handlers()` |

### Key Constants

| Constant | Value | Meaning |
|----------|-------|---------|
| `0x6CD268` | Fixed absolute address | Protector's miscomputed recovery target (unmapped on macOS) |
| `0x0F 0x1F` | Multi-byte NOP prefix | Rosetta 2 incorrectly faults on this |
| `c000001d` | `EXCEPTION_ILLEGAL_INSTRUCTION` | First exception raised by Rosetta on NOP |
| `c0000005` | `EXCEPTION_ACCESS_VIOLATION` | Execute-fault at `0x6CD268` |
| `info[0]=8` | Execute/DEP fault | Only survives because DEP enabled via `ProcessExecuteFlags` |

---

## Verification

After applying the patch and rebuilding:

```bash

# Build patched Wine

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Test launch

./scripts/launch-endfield.sh
```text

**Expected result:** Game reaches login screen, ACE initializes fully, no `c000001d` or `c0000005` loops in logs.

---

## See Also

- [Project History Index](README.md) — All project history documents
- [The Working Solution](13-working-solution.md) — Complete end-to-end solution
- [ACE-CORE Regression](14-ace-core-regression.md) — Later regression and fix (Oct 2026)
- [Troubleshooting](troubleshooting.md) — Common issues and fixes
