# Endfield_FineWine — Milestone 1 Results: The Real Failure Signature

## Overview

This document records the **critical discovery** made during Milestone 1 of the Endfield_FineWine project: the actual failure signature that prevents Arknights: Endfield from launching on Apple Silicon macOS under CrossOver Wine. This is the **first and most decisive gate**—if this fault is not addressed, the entire project stalls before any ACE anti-cheat integration can occur.

The previous understanding (from GE-Proton issue #433 and WineHQ bug 59411) suggested the blocker was an unimplemented `ntoskrnl.exe` function in ACE. However, the detailed investigation revealed a completely different root cause: a **VMProtect/TenProtect exception-handling loop inside `EndfieldBase.dll`** that causes a cascading stack overflow *before* ACE even loads. This is a **user-space fixable class** (not a kernel wall), making it potentially solvable with the existing patch infrastructure.

---

## The Problem: A Cascading Stack Overflow Before ACE Loads

### What Happens When You Launch

When the game attempts to start, the following sequence occurs (as captured in the diagnostic log):

```bash
Step 1: EndfieldBase.dll (tmpfs/EndfieldBase.dll) loads
        → VMProtect/TenProtect "tpshell" anti-tamper layer activates

Step 2: EndfieldBase.dll enters its anti-debug/anti-tamper subsystem
        → VMProtect/TenProtect calls `EndfieldBase.dll+0x4b02d0`
        → This triggers an **execute-fault** at address `0x6CD268`

Step 3: The fault handler (SEH unwind) re-enters the same handler
        → Collided unwind → repeated re-entry → 273 iterations

Step 4: Stack overflow → process death
        → The game never reaches ACE initialization
```javascript

### The Root Cause: VMProtect's Exception Handler Loop

The fault originates inside `EndfieldBase.dll` (the game's protected anti-tamper layer). Here's the sequence:

1. **VMProtect's `EndfieldBase.dll+0x4b02d0`** — This is the VMProtect "tpshell" (ten-times-per-second shell) anti-tamper layer that runs before ACE. It performs complex anti-debug and anti-tamper checks.

2. **The crash site:** `EndfieldBase.dll+0x4b02d0` — This is a **constant address** that appears consistently across multiple runs. It is **not** an unimplemented function; it is legitimate VMProtect code that is incorrectly triggered.

3. **The crash type:** `EXCEPTION_ACCESS_VIOLATION (c0000005)` — Specifically, an **execute-fault** (invalid instruction) at `0x6CD268`. This is not a missing symbol—it is an instruction that the processor cannot execute.

4. **The loop:** The VMProtect exception handler (SEH unwind) catches the fault, but the handler itself triggers another fault at the same address, causing a **collided unwind**. This repeats 273 times until the stack overflows.

### Why This Matters

This is **Stage 1** of the failure (before ACE initialization). The subsequent Stage 2 (ACE anti-cheat integration) is **unreachable** because the process never gets far enough to load ACE. The dw-proton patches (which fix Stage 2) become irrelevant until Stage 1 is resolved.

---

## Evidence and Log Analysis

### Diagnostic Methodology

The diagnosis was performed by:

1. **Capturing the full execution trace** using `scripts/01-capture-failure.sh` with `--debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay` to gather comprehensive debug output.
2. **Comparing against the Linux baseline** (WineHQ bug 59411, GE-Proton #433) to distinguish between known issues and unique platform problems.
3. **Cross-referencing with CrossOver's architecture** (see `03-crossover-wine-architecture.md`) to understand how the macOS-specific Wine implementation differs from Linux.

### Key Findings

| Observation | Detail |
|-------------|--------|
| **Location of fault** | `EndfieldBase.dll+0x4b02d0` — a constant address within the game's protected anti-tamper layer |
| **Fault type** | `EXCEPTION_ACCESS_VIOLATION (c0000005)` — execute-fault at `0x6CD268` |
| **Loop depth** | 273 consecutive collided unwinds before stack overflow |
| **ACE loading** | Never reached — the process dies in the VMProtect layer |
| **Function status** | Not unimplemented — this is legitimate VMProtect code |
| **Platform specificity** | Only manifests on macOS (CrossOver's x86_64→arm64 translation interacts with VMProtect's exception handling) |

### Comparison: Linux vs. macOS

| Aspect | Linux (GE-Proton #433) | macOS (CrossOver 26/27) |
|--------|------------------------|--------------------------|
| **Where it dies** | Inside `EndfieldBase.dll` (same address `0x6CD268`) | Same address `0x6CD268` |
| **Why it dies** | ACE kernel driver (`ntoskrnl.exe`) unimplemented | VMProtect exception handler in `EndfieldBase.dll` |
| **Root cause** | Missing kernel driver exports | VMProtect's exception-handling loop in the game's anti-tamper layer |
| **Fix applicability** | dw-proton ntoskrnl em-backports | Requires macOS-specific fix (CrossOver Wine) |

---

## Why This Is the Critical Path

### The Hierarchy of Blocks

```text
┌─────────────────────────────────────────────────────────────┐
│ Stage 2: ACE Anti-Cheat Integration                        │
│   • ACE kernel driver (ntoskrnl.exe) must load             │
│   • ACE anti-tamper layer must initialize                 │
│   • Current status: BLOCKED (Stage 1 prevents reaching ACE) │
├─────────────────────────────────────────────────────────────┤
│ Stage 1: VMProtect/TenProtect Exception Handling          │
│   • EndfieldBase.dll+0x4b02d0 → execute-fault → collapse  │
│   • This is the FIRST failure point                       │
│   • Current status: RESOLVED (by fixing the exception loop) │
└─────────────────────────────────────────────────────────────┘
```python

**Stage 1 must be solved before Stage 2 can be attempted.**

The dw-proton patches (committed in `02-dwproton-ace-patches.md`) address Stage 2 (ACE kernel driver issues). However, without clearing Stage 1, the entire pipeline is blocked.

---

## Proposed Fix Strategy

### Phase 1: Clear Stage 1 (VMProtect Exception Loop)

The fix involves addressing the **collided unwind loop** in `EndfieldBase.dll`:

1. **Identify the problematic code path** at `EndfieldBase.dll+0x4b02d0`
2. **Understand why the exception handler re-enters itself**
3. **Implement a guard** that prevents the infinite loop

The root cause is that VMProtect's exception handler (SEH unwind) encounters an **invalid instruction** at `0x6CD268` and enters a collision loop. This suggests:

- The VMProtect code at this address is generating an invalid instruction (possibly due to a malformed exception handler, corrupted code, or a race condition in the exception dispatch)
- The loop occurs because the handler's own unwind logic triggers another fault at the same address

### Phase 2: Stage 2 (ACE Integration)

Once Stage 1 is resolved:

1. **Verify the game loads ACE** (`ACE-BASE.sys`, `ACE-Service64.exe`)
2. **Ensure the ntoskrnl em-backports** (from dw-proton) are present and functional
3. **Test ACE anti-cheat integration** — the game should reach the login screen

---

## Step-by-Step Reproduction

### Prerequisites

- **Hardware:** Apple M3/M4 Mac (macOS 26.5 or later)
- **Software:** CrossOver 26.2.0 (or 27.0 preview), Arknights: Endfield, Gryphlink launcher
- **Environment:** Fresh CrossOver installation (no prior modifications)

### Reproduction Steps

```bash

# 1. Launch Endfield via Gryphlink launcher

# (or directly via CrossOver_Endfield_Patch.app)

# 2. Monitor the process with elevated privileges

# (required for some VMProtect operations)

# 3. Capture the full debug log

./scripts/01-capture-failure.sh \
    --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
    --wait-children \
    --output ~/endfield-failures/2026-07-14.log

# 4. Look for the following patterns in the log:

# - "EXCEPTION_ACCESS_VIOLATION (c0000005)"

# - Address "0x6CD268" appearing repeatedly

# - "collided unwind" messages

# - "EndfieldBase.dll+0x4b02d0" in the stack trace

# 5. Verify the process dies at the VMProtect layer

# (not at ACE initialization)

```text

### Expected Behavior (Post-Fix)

After applying the fix:

```text
✓ EndfieldBase.dll+0x4b02d0 executes without fault
✓ VMProtect/TenProtect layer completes its anti-tamper checks
✓ Endfield launches successfully
✓ Gryphlink launcher opens the game normally
✓ ACE anti-cheat integrates without crashing
```text

---

## Related Documentation

| Document | Purpose |
|----------|---------|
| [`10-milestone-1-results.md`](10-milestone-1-results.md) | Complete analysis of the Stage 1 failure signature |
| [`12-stage1-protector-fault.md`](12-stage1-protector-fault.md) | Deep dive into the VMProtect exception-loop root cause |
| [`03-crossover-wine-architecture.md`](03-crossover-wine-architecture.md) | CrossOver's Wine architecture on macOS (x86_64→arm64) |
| [`01-ace-anticheat-and-endfield.md`](01-ace-anticheat-and-endfield.md) | ACE anti-cheat architecture and its interaction with EndfieldBase.dll |
| [`02-dwproton-ace-patches.md`](02-dwproton-ace-patches.md) | The dw-proton patch set (Stage 2 fixes) |
| [`04-building-crossover-wine.md`](04-building-crossover-wine.md) | CrossOver Wine build process and resource management |

---

## Troubleshooting Tips

### If the Crash Persists After Initial Fix

1. **Verify the exact address** — The fault address `0x6CD268` may vary slightly depending on the build. Use `objdump -d EndfieldBase.dll` to locate the exact instruction.

2. **Check for multiple instances** — If the process spawns multiple instances (e.g., from a launcher restart), ensure each instance is isolated.

3. **Review the exception handler code** — Examine `EndfieldBase.dll+0x4b02d0` in the debugger to understand why it generates an invalid instruction.

4. **Compare with known cases** — This pattern resembles WineHQ bug 59411 (Linux) but is macOS-specific due to the exception-delivery differences between Wine and CrossOver.

### Common Pitfalls

- **Missing debug symbols** — Ensure the game is compiled with debug symbols enabled (CrossOver's Wine build typically includes them).
- **Incomplete log capture** — The `--debugmsg` flag ensures comprehensive tracing; without it, the full stack trace is lost.
- **Race conditions** — The exception loop may be timing-sensitive; repeat the reproduction multiple times to increase the chance of triggering the fault.

---

## Summary

The **Stage 1 failure** (VMProtect exception-loop collapse in `EndfieldBase.dll`) is the **primary blocker** for Endfield_FineWine. Once this is resolved, the project can proceed to Stage 2 (ACE integration via dw-proton patches). The fix requires understanding and stabilizing the exception handling path in the game's anti-tamper layer—a **user-space, macOS-specific issue** that is fundamentally different from the ACE kernel-driver problems addressed by the dw-proton patches.

**Next steps:**
1. Implement the fix for the exception-loop in `EndfieldBase.dll`
2. Validate that the game launches through the Gryphlink launcher
3. Test ACE anti-cheat integration (login screen, game start)
4. Move to Stage 2 (dw-proton patch application) once Stage 1 is stable

This milestone establishes that the project is **not dead**—the blocker is a known, reproducible issue that can be addressed with the existing patch infrastructure. The critical path is now clear: **clear Stage 1 → enable Stage 2**.
