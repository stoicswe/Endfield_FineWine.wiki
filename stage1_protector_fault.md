# Stage 1: The Protector Fault

## Overview

The **stage1_protector_fault** was the first critical blocker preventing **Arknights: Endfield** from launching on Apple Silicon macOS under CrossOver Wine. This page documents the investigation, root cause analysis, and the eventual fix — one of the two novel Rosetta 2 bug discoveries that made the entire project possible.

> **Status: ✅ SOLVED** — The fault is fixed by the `0F 1F` NOP-skip patch in [`patches/x64/stage1-macos/`](../patches/x64/stage1-macos/). The outcome and final patch set are documented in [13 — The Working Solution](13-working-solution.md).

---

## 1. The Problem

### What is the "protector"?

Before the game can even reach the **ACE anti-cheat** stage, it must pass through **VMProtect / TenProtect** ("tpshell") — an anti-tamper protector embedded in `EndfieldBase.dll`. This protector:

- Runs **before** ACE loads
- Emits hundreds of thousands of multi-byte NOP instructions
- Uses exception-based obfuscation (deliberately triggering execute-faults and driving control flow through SEH handlers)
- Performs anti-debug probes via `NtQueryInformationProcess`

### The failure signature

On stock CrossOver for macOS, the game never reached the login screen. The captured failure showed:

```bash
EndfieldBase.dll (tpshell)
  → anti-debug probes (NtQueryInformationProcess × hundreds)
  → jumps to unmapped address 0x6CD268
  → EXCEPTION_ACCESS_VIOLATION (c0000005) execute-fault
  → protector's SEH handler re-enters itself
  → "detected collided unwind" loop
  → stack overflow after ~273 iterations
  → game relaunches (watchdog re-exec)
```python

**Key observation:** This was **not** a kernel-driver wall and **not** a missing `ntoskrnl` function. It was a user-space-fixable class of problem — but it was **macOS-specific**. The same protector ran fine on Linux under dw-proton.

---

## 2. The Investigation

### Milestone 1: Capturing the real failure

The first decisive step was capturing the actual failure signature on real hardware (Apple M3, macOS 26.5, CrossOver 26.3.0). Full details: [10 — Milestone 1 Results](10-milestone-1-results.md).

The capture revealed:

| Observation | Significance |
|---|---|
| `EndfieldBase.dll` loads and relocates fine | Not a load failure |
| No ACE module ever loads | Failure precedes ACE bootstrap |
| Execute-fault at **constant** address `0x6CD268` | Not dependent on relocation |
| `c0000005` repeated 273× on one thread | Recursive exception loop |
| `virtual_setup_exception stack overflow` | Thread dies from stack exhaustion |
| Process then relaunches | Watchdog re-exec behavior |

### Key insight: `0x6CD268` is constant

Even though `EndfieldBase.dll`'s runtime base changed across runs (`0x6FFFFC060000` → `0x6FFFEE950000`), the fault target `0x6CD268` remained **constant**. This meant it was a **fixed absolute address** the protector assumed was valid — and it was unmapped on macOS.

---

## 3. Root Cause Discovery

### The breakthrough

After building a custom x86_64 CrossOver-26.3 Wine and instrumenting the illegal-instruction handler, the actual root cause was discovered. **It was simpler than initially hypothesized.**

### The exception sequence (before the fix)

Before the `0x6CD268` execute-fault, the **first** exception is an `EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)` inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM) section:

```text
0f 1f c1  =  nop ecx  (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** The protector's SEH handler processes it, and during its unwind, jumps to `0x6CD268` → the collided-unwind loop → stack overflow.

### Why this happens

Wine's `segv_handler` (`dlls/ntdll/unix/signal_x86_64.c`) already had a CrossOver hack called `handle_cet_nop` that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on — **but it had no case for `0F 1F`.**

VMProtect emits `0F 1F` NOPs pervasively (23,227 of them fire in a single launch), and each one Rosetta rejects → `c000001d` → protector mis-computes recovery → `0x6CD268` → loop.

### Prior art

This is a **known class** of problem. **WineHQ Bug 45083** documents a near-exact, still-unfixed analog: a VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine with the identical exception family (recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow"). Status: NEW, no fix.

---

## 4. The Fix

### The patch

The fix lives in [`patches/x64/stage1-macos/`](../patches/x64/stage1-macos/), applied to `dlls/ntdll/unix/signal_x86_64.c`:

```c
// Added to handle_cet_nop: a case for 0x1F
case 0x1F:
    // Decode the multi-byte NOP's length (modrm + optional SIB + displacement)
    // and advance RIP past it
    decode_0f_1f_nop_length_and_skip();
    return TRUE;
```text

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

### Result

| Metric | Before | After |
|---|---|---|
| `c000001d` (illegal instruction) | Fires 23,227× | **0** |
| `0x6CD268` execute-fault | Fires 273× per launch | **0** |
| Stack overflow | Every launch | **0** |
| ACE modules loaded | Never | ✅ `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys` |

**The protector runs, and ACE fully loads** — achieving exact parity with working Linux/dw-proton. The game then hits the *stage-2* `ntoskrnl.exe.KeAcquireGuardedMutex` abort that dw-proton's em-backports fix.

### Why this matters generally

This is a **Rosetta-2 NOP-handling gap** that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## 5. The Superseded Hypothesis (for the record)

> **AVX-512 / `emulate_xgetbv` hypothesis — WRONG.**  
> Earlier reasoning suspected `emulate_xgetbv` over-advertising AVX-512 (`0xe7`) on macOS 15+, leading the protector to run an AVX-512 instruction Rosetta rejects. The instruction-byte capture disproved it (`0f 1f c1` is a NOP, not AVX-512).

---

## 6. The Complete Exception Flow (Fully Understood)

```text
Inside EndfieldBase.dll's .tvm0 VM:
  │
  ├─ 0F 1F C1 (nop ecx) executed
  │   └─ Rosetta 2 raises EXCEPTION_ILLEGAL_INSTRUCTION ← ROOT CAUSE
  │
  ├─ Protector's SEH handler processes it
  │   └─ During unwind, computes recovery target = 0x6CD268
  │      └─ jmp 0x6CD268 (unmapped on macOS)
  │         └─ EXCEPTION_ACCESS_VIOLATION (c0000005, info[0]=8)
  │            └─ Inside RtlUnwindEx handler → "collided unwind"
  │               └─ Resumes original unwind → re-jmps to 0x6CD268
  │                  └─ Re-faults → nests a fresh exception frame
  │                     └─ After ~273 rounds → stack overflow → abort_thread(1)
  │                        └─ Game relaunches → loop
```text

### Why `0x6CD268` is unmapped on macOS but not Linux

- Both platforms relocate the protector into the `0x6FFFxxxx` region
- On Linux, the `jmp` succeeds and control proceeds to ACE init
- On macOS, `0x6CD268` is unmapped → re-faults forever
- Apple Silicon uses **16 KB host pages** (fewer nested frames fit) vs Linux 4 KB — partly why the count differs

### DEP dependency

`info[0]=8` (execute-fault) survives only because DEP is **enabled** in the process. `segv_handler` downgrades an execute-fault to a read-fault *unless* `NtQueryInformationProcess(ProcessExecuteFlags)` reports DEP enabled — and the protector's own anti-debug enables it.

---

## 7. Experiments That Confirmed the Fix

### E1 — `+relay` trace (cheap, decisive)

Re-run with `+relay,+seh,+virtual` to confirm whether tpshell calls `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`, and capture the first collided unwind's handler `ControlPc` and the value it branches to.

### E2 — Build + apply the fix, test

Build 64-bit CrossOver Wine, apply the NOP-skip patch, swap, run Endfield.

| Outcome | Meaning |
|---|---|
| Runs past `0x6CD268` | Root cause was the NOP fault; proceed to stage 2 |
| Still loops | Isolates a genuine, unfixed Wine-on-macOS VMProtect exception/memory bug (Bug 45083 class) |

### E3 — Memory layout (fallback)

If E2 still loops: ensure the low page is mapped/executable under CrossOver as it is on Linux. Likely tied to CrossOver/Apple-Silicon lacking the Linux `wine-preloader` low-memory reservation.

### E4 — DEP / ProcessExecuteFlags (complementary)

Patch/hook `NtQueryInformationProcess(ProcessExecuteFlags)` so the execute-fault is reported as a read fault, matching Linux behavior.

---

## 8. Key Files

| File | Purpose |
|---|---|
| `patches/x64/stage1-macos/` | The Rosetta 2 NOP-skip fix + privileged-instruction fix |
| `dlls/ntdll/unix/signal_x86_64.c` | Where `segv_handler` and `handle_cct_nop` live |
| `scripts/01-capture-failure.sh` | Failure capture tooling |
| `project-information/10-milestone-1-results.md` | The original failure capture |
| `project-information/11-linux-vs-macos-comparison.md` | Linux vs macOS comparison |
| `project-information/13-working-solution.md` | The complete working solution |

---

## 9. Related Documentation

| Doc | What it covers |
|---|---|
| [10 — Milestone 1 Results](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [11 — Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) | Why dw-proton patches were necessary-but-not-sufficient |
| [13 — The Working Solution](13-working-solution.md) | ✅ Start here — the complete solution |
| [02 — dw-proton ACE Patches](02-dwproton-ace-patches.md) | The stage-2 patches that follow stage 1 |
| [09 — Implementation Roadmap](09-implementation-roadmap.md) | The de-risking plan |
| [08 — Risks & Unknowns](08-risks-unknowns-open-questions.md) | The risk register |

---

## 10. Sources

- **WineHQ Bug 45083** — VMProtect-3.x 64-bit app (MetaTrader 5): identical exception family on macOS, unfixed. <https://bugs.winehq.org/show_bug.cgi?id=45083>
- **WineHQ Bug 34254** — Same terminal signature, different root cause
- **vinegar #382** — Identical `virtual_setup_exception stack overflow` for Roblox/Hyperion
- **dw-proton int3 spoof commits** — `c4dec62a…` + `dd60ea7312…` (staged in `patches/`)
- **Wine source** — `dlls/ntdll/signal_x86_64.c`, `dlls/ntdll/unix/virtual.c`
- **CrossOver collided-unwind fixes** — `47f94fcf5f8e`, `a9843953156b` (Tim Clem / CodeWeavers, 2024)
