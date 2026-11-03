# Stage 1: Protector Fault Investigation

> **Section:** Project History · **Status:** ✅ Solved · **Priority:** Critical Path · **Component:** `dlls/ntdll/unix/signal_x86_64.c`

The Stage 1 protector fault was the **macOS-specific blocker** that prevented Arknights: Endfield from launching under CrossOver on Apple Silicon. It occurred inside `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" anti-tamper runtime) **before** the ACE anti-cheat ever loaded. This page documents the investigation, root cause, fix, and verification of the Stage 1 fault.

---

## Table of Contents

1. [Overview](#overview)
2. [Symptoms](#symptoms)
3. [Root Cause](#root-cause)
4. [The Fix](#the-fix)
5. [Verification & Results](#verification--results)
6. [Related Patches & Files](#related-patches--files)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)
9. [References](#references)

---

## Overview

Arknights: Endfield uses a multi-layered protection stack:

1. **VMProtect / TenProtect ("tpshell")** — `EndfieldBase.dll` protector layer (Stage 1)
2. **ACE Anti-Cheat** — `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` driver (Stage 2)
3. **Graphics translation** — D3DMetal / DXMT / MoltenVK rendering pipeline

On macOS under CrossOver, the game failed at **Stage 1** — inside the protector's own exception-handling unwind loop — before ACE initialization could even begin. This was a **user-space-fixable compatibility bug**, not a kernel-driver wall.

The fix was a **novel Rosetta 2 signal-handling correction** in Wine's x86_64 Unix SEH handler, specifically for multi-byte `0F 1F` NOP instructions that Rosetta 2 incorrectly raises as illegal-instruction faults.

---

## Symptoms

### Direct `Endfield.exe` Launch

| Observation | Detail |
|-------------|--------|
| Failure point | Inside `EndfieldBase.dll`, before ACE loads |
| Exception | `EXCEPTION_ACCESS_VIOLATION (c0000005)` at `0x6CD268` |
| Fault type | Execute/DEP fault (`info[0]=8`) |
| Handler behavior | `EndfieldBase.dll+0x4b02d0` SEH handler re-enters itself |
| Wine log marker | `unwind_exception_handler detected collided unwind` |
| Terminal state | `virtual_setup_exception stack overflow` → thread abort |
| Process behavior | Relaunches (anti-tamper watchdog / re-exec), no `.ips` crash report |

### Launcher Path (`GRYPHLINK/Launcher.exe`)

| Observation | Detail |
|-------------|--------|
| Launcher UI | Runs fine (Qt5 / QtWebEngine / CEF stack loads) |
| Game child process | Dies in the **identical** `EndfieldBase.dll` loop |
| Fault address | Constant `0x6CD268` across all runs |
| Retry count | 4 stack overflows, 1,092 `c0000005` exceptions, ~261k log lines |
| ACE modules | **None loaded** — failure precedes ACE bootstrap |

### One-Line Trace Excerpt

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```text

---

## Root Cause

### The Exception Chain

Before the `0x6CD268` execute-fault, the **first exception** is an `EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)` inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM) section. The protector's SEH handler processes it and, during its unwind, jumps to `0x6CD268` — which is **unmapped on macOS** — triggering the collided-unwind loop and stack overflow.

### The Faulting Instruction

Instrumentation of the illegal-instruction handler captured the exact bytes:

```asm
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** VMProtect emits `0F 1F` NOPs pervasively — **23,227 of them fire in a single launch** — and Rosetta rejects each one.

### Why Wine Didn't Handle It

Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already contains a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. However, it had **no case for `0F 1F`**, so the NOP fell through to `c000001d`.

### The Collided-Unwind Loop

```text
jmp 0x6CD268 (unmapped) → c0000005 EXECUTE fault (info[0]=8)
  → the fault happens INSIDE an RtlUnwindEx handler
  → Wine's unwind_exception_handler reports it as a "collided unwind"
  → resumes the original unwind (correct, Windows-faithful behavior)
  → the resumed unwind re-invokes the handler continuation
  → re-jmps to the SAME 0x6CD268 → re-faults
  → each re-fault nests a fresh exception frame
  → after ~273 iterations the guard page is hit
  → virtual_setup_exception "stack overflow" → abort_thread(1)
```text

### Key Findings from Wine-Source Analysis

| Finding | Detail |
|---------|--------|
| Collided-unwind logic | Portable C — byte-identical on macOS and Linux; **Wine is not buggy here** |
| `0x6CD268` mapping | Mapped+executable on Linux, **unmapped on macOS** |
| `info[0]=8` survival | Only because DEP is **enabled** in the process |
| `ERROR_sig` synthesis | Synthesized by **Rosetta 2**, not delivered by hardware — a macOS/Linux divergence |
| Iteration count (~273) | Differs from Linux because Apple Silicon uses **16 KB host pages** vs Linux 4 KB |

---

## The Fix

### Patch Location

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Function:** `handle_cet_nop` (within `segv_handler`, `TRAP_x86_PRIVINFLT` case)  
**Patch set:** `patches/x64/stage1-macos/`

### Implementation

Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (ModR/M + optional SIB + displacement) and advances `RIP` past the instruction:

```c
/* Existing handle_cet_nop structure (simplified) */
switch (opcode_byte) {
    case 0x1E:  /* RDSSP / CET NOP — already handled */
        /* skip logic */
        break;
    case 0x1F:  /* NEW: multi-byte NOP (0F 1F /0) */
        /* Decode instruction length and advance RIP */
        rip += nop_instruction_length(rip);
        break;
    default:
        /* fall through to c000001d */
        break;
}
```text

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

### Patch Metadata

| Field | Value |
|-------|-------|
| Origin | **NEW — Endfield_FineWine project** |
| File | `patches/x64/stage1-macos/` |
| Lines changed | ~394 lines total across the stage-1 patch set |
| Debug line | Optional `CWC-ILLEGAL-INSTR` `ERR` line (fires 0×, harmless, remove for production) |

---

## Verification & Results

### Before the Fix

| Metric | Value |
|--------|-------|
| `c000001d` (illegal instruction) | >0 (thousands per launch) |
| `0x6CD268` execute-faults | 273 per thread |
| Stack overflows | 1 per thread |
| ACE modules loaded | **None** |
| Game state | Crash loop / relaunch loop |

### After the Fix

| Metric | Value |
|--------|-------|
| `c000001d` | **0** |
| `0x6CD268` faults | **0** |
| Stack overflows | **0** |
| ACE modules loaded | ✅ `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys` |
| Device registered | ✅ `\\Device\\ACE-BASE` |
| Game state | Reaches **Stage 2** (ACE init) |

### General Significance

This is a **Rosetta-2 NOP-handling gap** that affects **any VMProtect/TenProtect-protected game** under CrossOver on Apple Silicon (cf. [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside the existing `0F 1E` case.

---

## Related Patches & Files

### Stage 1 Patch Set (`patches/x64/stage1-macos/`)

| File | Purpose |
|------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |

### Stage 2 Patch Set (`patches/x64/stage2-dwproton/`)

Applied after Stage 1 clears:

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC timing |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback |

### Complete Patch Inventory

The full working solution uses **8 files, ~394 lines**:

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback |

---

## Troubleshooting

### Symptom: Game still crashes at `0x6CD268` after applying patches

**Possible causes:**

1. **Patched modules not loaded** — Verify you launched `CrossOver_Endfield_Patch.app`, not the stock `CrossOver.app`.
2. **Patch not applied to `signal_x86_64.c`** — Check `git apply` succeeded and the `case 0x1F` block exists in your build tree.
3. **Build artifact mismatch** — Rebuild with `./scripts/build-wine.sh build` and re-run `./scripts/swap-into-crossover.sh`.
4. **Bundle seal broken** — Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

**Verification command:**

```bash

# Check that patched ntdll.so is in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Verify bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "verified"
```python

### Symptom: `c000001d` exceptions persist but no stack overflow

This indicates the NOP-skip is partially working but another instruction class is still faulting. Enable verbose logging:

```bash
CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "+seh,+virtual,+relay" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```text

Grep the log for `EXCEPTION_ILLEGAL_INSTRUCTION` to identify remaining faulting opcodes.

### Symptom: ACE "driver error 13" after Stage 1 clears

This is a **Stage 2** issue, not Stage 1. It means the protector passed but the ACE kernel driver check failed. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and the [dw-proton ACE patches inventory](project-information/02-dwproton-ace-patches.md).

---

## Related Documentation

### Project History (this section)

| Document | Relevance |
|----------|--------
