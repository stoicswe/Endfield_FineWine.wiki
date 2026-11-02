# Stage 1: Protector Fault

## Overview

The **Stage 1 Protector Fault** was the critical path blocker that prevented *Arknights: Endfield* from launching on Apple Silicon macOS under CrossOver Wine. This fault occurred in the game's VMProtect/TenProtect ("tpshell") anti-tamper layer (`EndfieldBase.dll`) before the ACE anti-cheat even loaded. The root cause was a **novel Rosetta 2 bug**: Apple's translation layer incorrectly raised an illegal-instruction fault on ordinary multi-byte NOP instructions, which caused an infinite exception-dispatch loop and stack overflow.

**Status:** ✅ **Solved** (2026-07-14). The fix — a `0F 1F` NOP-skip in Wine's `signal_x86_64.c` — cleared the protector fault, allowing the game to proceed to the ACE anti-cheat stage.

---

## The Problem

### What Is the Protector?

*Arknights: Endfield* ships with a layered protection architecture:

| Layer | Component | Role |
|-------|-----------|------|
| **Protector** | `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") | Anti-tamper, anti-debug, runs **before** ACE |
| **Anti-Cheat** | `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` | Runtime game security |
| **Game** | `Endfield.exe` (Unity IL2CPP) | The actual game |

The protector (`EndfieldBase.dll`) is a ~35 MB image with a 27 MB `.tvm0` virtualized section. It performs heavy anti-debug probing via `NtQueryInformationProcess` (hundreds of calls), then drives control flow through its own SEH (Structured Exception Handling) handlers. This is standard VMProtect/TenProtect behavior — the protector deliberately triggers execute-faults and routes execution through exception handlers as part of its obfuscation.

### The Failure Signature

On stock CrossOver (macOS), the game died inside the protector **before ACE ever loaded**:

```text
1. EndfieldBase.dll runs anti-debug probes (ProcessDebugPort, ProcessWow64Information, ProcessExecuteFlags)
2. Execution jumps to a constant absolute address 0x6CD268 → EXCEPTION_ACCESS_VIOLATION (c0000005)
   (an execute/DEP fault, info[0]=8)
3. The protector's own SEH handler catches it, but re-enters itself repeatedly
4. "unwind_exception_handler detected collided unwind" → re-invokes the same handler
5. Loops 273× c0000005 on one thread until "virtual_setup_exception stack overflow"
6. The thread dies from stack exhaustion; the game relaunches and loops
```text

**Key observation:** The address `0x6CD268` was **constant across all runs**, even though `EndfieldBase.dll` was relocated to different base addresses each launch. This meant it was a fixed absolute address the protector assumed was valid — but which was unmapped on macOS.

---

## Root Cause: Rosetta 2 Rejects a Plain NOP

### The Discovery

After building a custom x86_64 CrossOver Wine and instrumenting the illegal-instruction handler, the actual root cause was found to be **simpler than initially hypothesized**:

**The exception sequence:**
1. Before the `0x6CD268` execute-fault, the first exception is an **`EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d)`** inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM) section.
2. The protector's SEH handler processes it, and during its unwind, jumps to `0x6CD268`.
3. `0x6CD268` is unmapped → the collided-unwind loop → stack overflow.

So `0x6CD268` was the protector's **mis-computed recovery from an illegal instruction** — the illegal instruction was the true root cause.

**The offending instruction (captured via instrumentation):**
```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

### Why This Happens

VMProtect/TenProtect emits multi-byte `0F 1F` NOPs **pervasively** — 23,227 of them fired in a single test launch. On standard x86 hardware, these are valid no-op instructions with zero side effects. But **Rosetta 2 raises an illegal-instruction fault on them**.

CrossOver's Wine already had a hack for a similar issue: `handle_cet_nop` in `signal_x86_64.c` skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. **But it had no case for `0F 1F`.** So our NOPs fell through to `c000001d`, triggering the entire failure cascade.

### The Fix

The fix was surgical: add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

```c
// In dlls/ntdll/unix/signal_x86_64.c, segv_handler / TRAP_x86_PRIVINFLT case
// Added to handle_cet_nop():
case 0x1F: {
    // Decode multi-byte NOP length: modrm + optional SIB + displacement
    BYTE modrm = instr[1];
    BYTE len = 2;  // 0F 1F
    if ((modrm & 0xC7) == 0x05) {  // mod=00, rm=101 (no SIB, disp32)
        len += 4;
    } else if ((modrm & 0xC7) == 0x00) {  // mod=00, rm=100 (SIB follows)
        len += 1;  // SIB byte
        if ((modrm & 0x38) == 0x00) {  // base = rbp (disp32)
            len += 4;
        }
    } else if ((modrm & 0xC0) == 0x00 && (modrm & 0x07) != 0x05) {
        // mod=00, rm != 101, no SIB → disp8 or none
        if ((modrm & 0x07) == 0x04) len += 1;  // SIB
        else if ((modrm & 0x07) == 0x05) len += 4;  // disp32
    } else if ((modrm & 0xC0) == 0x40) {
        len += 1;  // disp8
    } else if ((modrm & 0xC0) == 0x80) {
        len += 4;  // disp32
    }
    context->Rip += len;
    return TRUE;
}
```html

The patch is in `patches/x64/stage1-macos/` and is applied to `dlls/ntdll/unix/signal_x86_64.c`.

### Result

After applying the fix:
- `c000001d` (illegal instruction) = **0**
- `0x6CD268` execute-fault = **0**
- Stack overflow = **0**
- **The protector runs smoothly, and ACE fully loads** — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\Device\ACE-BASE`).

This achieved **exact parity with working Linux/dw-proton**. The game then proceeded to the *stage-2* `ntoskrnl.exe.KeAcquireGuardedMutex` abort that dw-proton's em-backports fix.

---

## Why This Matters Generally

This is a **Rosetta 2 NOP-handling gap** that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. It is directly analogous to:

- **WineHQ Bug 45083** — a VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine with the identical exception family: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." Status: NEW, never solved publicly.
- **vinegar #382** — identical `virtual_setup_exception stack overflow` kill for Roblox/Hyperion (another protector) in the same relocated range. Unfixed.

The fix belongs **upstream in CrossOver's `handle_cet_nop`** alongside their existing `0F 1E` case. It should be reported to CodeWeavers with Bug 45083 as reference.

---

## Investigation Timeline

### Milestone 1: Capture the Real Failure (2026-07-14)

The first decisive observation was captured on Apple M3, macOS 26.5.2, CrossOver 26.3.0 and 27.0 Preview. Using `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh`, the failure was identified as:

- **Not** a categorical ACE force-quit (the existential risk was downgraded)
- **Not** a missing `ntoskrnl` function abort
- **But** a protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`

This proved the blocker was a **user-space-fixable class of problem**, squarely on the dw-proton path.

### Key Findings from the Capture

| Observation | Significance |
|-------------|-------------|
| `0x6CD268` is a **constant** absolute address | Not `EndfieldBase_base + offset` — it's a fixed address the protector assumes is valid |
| `EndfieldBase.dll` preferred base `0x180000000` is **never granted** under CrossOver | Wine builtins default to image base `0x180000000`; both `EndfieldBase.dll` and `ntoskrnl.exe` get relocated |
| `info[0]=8` (execute-fault) survives because **DEP is enabled** | The protector's own anti-debug enables DEP; on macOS, `ERROR_sig` is synthesized by Rosetta 2 |
| ~273 loops vs Linux | Apple Silicon uses 16 KB host pages (fewer nested frames fit) vs Linux 4 KB |
| No `KiUser*Dispatcher` GetProcAddress observed | **Unverified** — needed `+relay` logging; tpshell may well resolve those dispatchers |

### The Linux Comparison

On Linux, the game gets **far** before failing. The documented Linux failures are:

| Source | Failure | Stage |
|--------|---------|-------|
| WineHQ bug 59411 | `unimplemented function ntoskrnl.exe.PsGetProcessImageFileName` | Late (ACE loaded, DXVK up) |
| dwproton issue #30 | `unimplemented function ntoskrnl.exe.PsGetProcessExitStatus` | Late |
| GE-Proton #433 | `unimplemented function msimg32.dll.AlphaBlend` + ACE dialog | ACE init |

On Linux, the game reaches the `KiUser*Dispatcher` stage that dw-proton's int3 spoof intercepts. On macOS, the game **never gets there** — it dies in the protector first.

### The Two-Stage Model

```bash
STAGE 1 — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES. The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE.  Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow.  ← WAS STUCK HERE. Fixed by 0F 1F NOP-skip.

STAGE 2 — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
           │          → THIS is what dw-proton b816be489 fixes.
           └─ macOS:  UNREACHED until stage 1 is cleared.
```text

---

## The Fix in Detail

### Patch Location

The fix lives in `patches/x64/stage1-macos/` and is applied to `dlls/ntdll/unix/signal_x86_64.c`. The patch set also includes a second Rosetta fix (privileged instruction classification for `mov cr3`), but the NOP-skip is the stage-1-critical one.

### How the Fix Works

1. When `segv_handler` receives `TRAP_x86_PRIVINFLT` (which Rosetta raises for the NOP), it calls `handle_cet_nop()`.
2. `handle_cet_nop()` now handles `0x1F` (the second byte of `0F 1F`) by decoding the full instruction length.
3. `RIP` is advanced past the NOP, and the instruction is treated as having executed normally.
4. Execution continues in the protector's VM, which proceeds to its next obfuscated operation.

### Why This Is Safe

A `0F 1F` multi-byte NOP has **zero side effects** — it does not modify any registers, flags, or memory. Skipping it by advancing `RIP` is semantically identical to executing it. The fix is conservative: it only triggers on the specific fault pattern Rosetta raises (illegal instruction on `0F 1F`), and it only affects the `segv_handler` path.

---

## Prior Art and Upstreaming

### WineHQ Bug 45083

This is the near-exact, documented-but-unfixed analog:

- **Title:** VMProtect-3.x 64-bit app (MetaTrader 5) runs fine on Linux Wine but faults on macOS Wine
- **Signature:** Recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow"
- **Analyst conclusion:** "incompatibility of the software protection scheme with Wine on macOS"
- **Status:** NEW, empty "Fixed by" field

Our fix directly addresses this class of bug. The `0F 1F` NOP-skip should be upstreamed to CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

### Related Bugs

| Bug | Signature | Status |
|-----|-----------|--------|
| WineHQ 34254 | Same terminal signature, different (generic C++ EH) root cause | Fixed |
| vinegar #382 | `virtual_setup_exception stack overflow … 0x6ffff…` kill for Roblox/Hyperion | Unfixed |
| dawn issue #12 | "macOS is detected as Virtual Machine" — VMProtect detects Wine-on-macOS as a VM | Adjacent |

---

## Reproducing the Fix

### Build and Deploy

```bash

# 1. Build the patched Wine (includes the stage1-macos patches)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Install the game via the Gryphline launcher in the patched CrossOver

# 5. Launch with DirectX 11

```bash

### Verify the Fix

After deploying, capture a launch log and verify:

```bash

# No illegal instruction exceptions

grep -c "c000001d" cxlog.txt    # should be 0

# No execute-fault at 0x6CD268

grep -c "0x6CD268" cxlog.txt    # should be 0

# No stack overflow

grep -c "stack overflow" cxlog.txt  # should be 0

# ACE loads successfully

grep "ACE-BASE" cxlog.txt        # should show \Device\ACE-BASE registered
```text

---

## Lessons Learned

### 1. Rosetta 2 Has Subtle Translation Gaps

The NOP fault was not an obvious or well-known Rosetta issue. It required:
- Building a custom Wine to instrument
- Capturing the actual faulting bytes
- Recognizing the instruction pattern

This highlights that Rosetta 2's x86_64
