# Stage 1: The `EndfieldBase.dll` Protector Fault

> **Status: ✅ SOLVED (2026-07-14)** — The fault was fixed by the `0F 1F` NOP-skip patch in [`patches/stage1-macos/`](../patches/stage1-macos/). The final working solution is documented in [13-working-solution.md](13-working-solution.md).

---

## Overview

This document records the investigation into the **Stage 1 blocker** — a macOS-specific failure in the `EndfieldBase.dll` protector (VMProtect/TenProtect "tpshell") that occurred **before** the ACE anti-cheat even loaded. This was the critical path that had to be solved before the dw-proton patches (Stage 2) could take effect.

**Key Finding:** Rosetta 2 incorrectly raises an illegal-instruction fault (`EXCEPTION_ILLEGAL_INSTRUCTION`, `0xC000001D`) on valid multi-byte `0F 1F` NOP instructions emitted pervasively by VMProtect. Wine's existing `handle_cet_nop` handler only covered `0F 1E` (CET/RDSSP) NOPs, leaving `0F 1F` unhandled.

---

## The Failure Signature

### Observed Behavior (Stock CrossOver 26.3/27, M3/M4, macOS 26.5/27)

```text
1. Endfield.exe and EndfieldBase.dll load successfully (both native)
2. EndfieldBase.dll runs heavy anti-debug/environment probing via NtQueryInformationProcess:
  - ProcessDebugPort (0x07): 21 hits
  - ProcessWow64Information (0x1A): 71 hits  
  - ProcessExecuteFlags (0x22): 137 hits (DEP state)
3. Execution jumps to constant address 0x6CD268 → EXCEPTION_ACCESS_VIOLATION (0xC0000005)
  - info[0] = 8 (execute/DEP fault, not data read)
  - rip = 0x6CD268 (unmapped)
4. Protector's SEH handler at EndfieldBase.dll+0x4B02D0 catches it
5. Wine's unwind_exception_handler detects "collided unwind" → re-invokes same handler
6. Loop repeats ~273× until: err:virtual:virtual_setup_exception stack overflow
7. Thread dies → process relaunches (anti-tamper watchdog) → infinite loop
```text

### Log Excerpt (from `~/endfield-debug/20260714-152216/cxlog.txt`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```text

---

## Root Cause Analysis

### The Faulting Instruction

Instrumentation of the illegal-instruction handler captured the actual bytes at the first exception:

```text
0F 1F C1   =   NOP ECX   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises `EXCEPTION_ILLEGAL_INSTRUCTION` on a plain NOP.**

### Why This Happens

| Component | Behavior |
|-----------|----------|
| **VMProtect/TenProtect** | Emits `0F 1F` multi-byte NOPs pervasively (23,227+ per launch) as padding/alignment |
| **Real x86 Hardware** | Executes `0F 1F` as true NOPs — zero side effects, zero faults |
| **Linux Wine** | No fault — instruction executes normally |
| **Rosetta 2 (macOS)** | **Incorrectly faults** on some `0F 1F` forms, delivering `EXC_BAD_INSTRUCTION` → Wine translates to `EXCEPTION_ILLEGAL_INSTRUCTION` |
| **Wine's `handle_cet_nop`** | Only handles `0F 1E` (CET `RDSSP`/`ENDBR`) — **no case for `0F 1F`** |

The protector's SEH handler processes the illegal-instruction exception, but during unwind computes a bad recovery address (`0x6CD268`), triggering the collided-unwind loop.

---

## The Fix

### Patch: `patches/stage1-macos/0001-ntdll-Add-0F-1F-NOP-skip-to-handle_cet_nop.patch`

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Function:** `handle_cet_nop` (inside `segv_handler`, `TRAP_x86_PRIVINFLT` case)

```c
/* Existing CET NOP handling (0F 1E) */
case 0x1E:
    /* ... decode and skip CET NOPs ... */
    break;

/* NEW: Handle 0F 1F multi-byte NOPs */
case 0x1F:
    /* 0F 1F /0 — multi-byte NOP with ModR/M, optional SIB, optional displacement */
    /* ModR/M byte is at rip+2 */
    modrm = *(const uint8_t *)(context->Rip + 2);
    if ((modrm & 0xC0) == 0x00) {        /* mod == 00 */
        if ((modrm & 0x07) == 0x04) {    /* r/m == 4 → SIB present */
            sib = *(const uint8_t *)(context->Rip + 3);
            if ((sib & 0x07) == 0x05) {  /* base == 5 → disp32 */
                context->Rip += 7;       /* 0F 1F + modrm + sib + disp32 */
            } else {
                context->Rip += 4;       /* 0F 1F + modrm + sib */
            }
        } else {
            context->Rip += 3;           /* 0F 1F + modrm (no SIB, no disp) */
        }
    } else if ((modrm & 0xC0) == 0x40) { /* mod == 01 → disp8 */
        context->Rip += 4;
    } else if ((modrm & 0xC0) == 0x80) { /* mod == 10 → disp32 */
        context->Rip += 7;
    } else {                             /* mod == 11 (register) — no disp */
        context->Rip += 3;
    }
    return TRUE;  /* Instruction skipped, resume execution */
```html

**Why this is safe:** `0F 1F` NOPs have **zero architectural side effects** — they consume no registers, modify no flags, and touch no memory. Skipping them is semantically identical to executing them.

### Result

| Metric | Before Fix | After Fix |
|--------|------------|-----------|
| `EXCEPTION_ILLEGAL_INSTRUCTION` (0xC000001D) | 23,227+ per launch | **0** |
| Execute fault at `0x6CD268` | 273× per launch | **0** |
| Collided unwind / stack overflow | Every launch | **0** |
| ACE modules loaded | Never | ✅ `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` |
| Game reaches login | ❌ | ✅ |

---

## Prior Art & Corroboration

This is a **known class of VMProtect-on-Wine-macOS failures**, previously unsolved:

| Reference | Description |
|-----------|-------------|
| **WineHQ Bug 45083** | VMProtect 3.x 64-bit app (MetaTrader 5) runs on Linux Wine but faults on macOS Wine with identical signature: recursive `0xC0000005` + `RtlUnwindEx` + `virtual_setup_exception stack overflow`. Status: **NEW**, unfixed. Analyst conclusion: *"incompatibility of the software protection scheme with Wine on macOS."* |
| **WineHQ Bug 34254** | Same terminal signature, different root cause (generic C++ EH). |
| **vinegar#382** | Identical `virtual_setup_exception stack overflow` at `0x6FFFF...` for Roblox/Hyperion protector. Unfixed. |
| **dawn issue #12** | "macOS is detected as Virtual Machine" — VMProtect detects Wine-on-macOS as VM via CPUID/hypervisor-bit handling by Rosetta. Adjacent issue. |

**Our contribution:** First public identification of the **exact instruction** (`0F 1F` NOP) and a **working patch** that skips it.

---

## Why This Is macOS-Specific

| Factor | Linux (dw-proton) | macOS (CrossOver) |
|--------|-------------------|-------------------|
| **CPU Execution** | Native x86_64 | Rosetta 2 x86_64→ARM64 translation |
| **Exception Delivery** | Linux signals (`SIGILL`, `SIGSEGV`) | Mach exceptions → BSD signals (Rosetta-synthesized) |
| **`0F 1F` NOP Handling** | Executes correctly | **Faults on some forms** |
| **Page Size** | 4 KB | **16 KB** (affects stack overflow frame count) |
| **DEP/Execute Faults** | Hardware-delivered | **Rosetta-synthesized `ERROR_SIG`** |

The collided-unwind logic in Wine (`dlls/ntdll/signal_x86_64.c`, `dlls/ntdll/unix/virtual.c`) is **portable C and byte-identical** on both platforms. Wine correctly resumes an unwind whose handler re-faults — the bug is that Rosetta **creates the initial fault** on a valid instruction.

---

## Investigation Timeline

### Hypotheses Tested (and Rejected)

| Hypothesis | Test | Result |
|------------|------|--------|
| AVX-512 / `emulate_xgetbv` over-advertising | Captured faulting instruction bytes | ❌ Instruction was `0F 1F C1` (NOP), not AVX-512 |
| Missing `KiUser*Dispatcher` GetProcAddress | `+relay` trace needed (not yet run) | ⚠️ Unverified — but fault occurs **before** ACE loads |
| Preferred base contention (`0x180000000`) | Linux also relocates protector to `0x6FFF...` | ❌ Linux succeeds despite relocation |
| Generic Wine exception bug | WineHQ 45083 shows same class, but **Linux works** | ❌ Wine logic is correct; Rosetta delivers wrong exception |

### Decisive Experiment

**E1 — Instrumented illegal-instruction handler** (no build required, just patched `ntdll.so`):
- Added logging to `segv_handler` `TRAP_x86_PRIVINFLT` case to dump `RIP` and instruction bytes
- First exception: `0F 1F C1` at `EndfieldBase.dll` `.tvm0` section
- Confirmed: **Rosetta faults on NOP**, not on privileged instruction or AVX-512

---

## Relationship to Stage 2 (dw-proton Patches)

The dw-proton fix commit `b816be489` ("4 misc patches imported from upstream wine") spans **both stages**:

| Patch | Target Stage | Status for macOS |
|-------|--------------|------------------|
| **int3 `KiUser*Dispatcher` spoof** (`kernel32/module.c`) | **Stage 1** (tpshell/protector) | ✅ **Candidate fix for us** — tpshell reads dispatchers to compute branch targets |
| `ntoskrnl.exe` em-backports (17 functions) | Stage 2 (ACE kernel shim) | ⏳ Needed **after** Stage 1 clears |
| `NtDelayExecution` QPC timing (`ntdll/unix/sync.c`) | Stage 2 (ACE timing checks) | ⏳ Needed **after** Stage 1 clears |
| Wintrust bypass (removed) | Detection evasion | ❌ macOS-irrelevant (targets `winex11.drv`) |

**Critical insight:** The int3 spoof was originally commented `/* workaround for tpshell */` — it targets the **same protector** that fails on macOS. Applying it may resolve Stage 1 *in addition to* the NOP fix, or the NOP fix alone may suffice. Both are now in the patch set.

---

## Files Changed

| File | Purpose |
|------|---------|
| `patches/stage1-macos/0001-ntdll-Add-0F-1F-NOP-skip-to-handle_cet_nop.patch` | **Primary fix** — skip `0F 1F` NOPs in signal handler |
| `patches/stage2-dwproton/misc/0009-kernel32-int3-stub-for-KiUserApcDispatcher.patch` | dw-proton int3 spoof (tpshell workaround) |
| `patches/stage2-dwproton/misc/0010-kernel32-gate-int3-hack-to-Endfield-processes.patch` | Process-name gate for int3 hack |
| `patches/stage2-dwproton/ntoskrnl/` (17 patches) | Kernel function backports for ACE |
| `patches/stage2-dwproton/ntdll/0004-ntdll-NtDelayExecution-QPC-timing.patch` | Timing-sensitive wait implementation |

---

## Verification Steps

After applying patches and rebuilding:

```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Launch with debug logging to verify NOP faults are gone

DEBUG=light ./scripts/launch-endfield.sh 2>&1 | grep -i "illegal\|0f 1f\|nop"

# Expected: ZERO "illegal instruction" or "0f 1f" messages

# Game should reach login screen

```text

### Success Indicators

- ✅ No `EXCEPTION_ILLEGAL_INSTRUCTION` in logs
- ✅ No `collided unwind` / `stack overflow` from `EndfieldBase.dll`
- ✅ `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` load (check `+loaddll`)
- ✅ `using d3dmetal as the graphics backend` appears
- ✅ Login screen renders

---

## Upstreaming

This fix addresses a **general CrossOver-on-Apple-Silicon bug** affecting any VMProtect/TenProtect-protected title. It should be reported to **CodeWeavers** with reference to **WineHQ Bug 45083**.

The patch belongs in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case — a 20-line addition that closes a Rosetta 2 compatibility gap.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [13-working-solution.md](13-working-solution.md) | Complete working solution with all patches and deployment |
| [10-milestone
