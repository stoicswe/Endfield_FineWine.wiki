# Stage 1: Protector Fault (EndfieldBase.dll)

> **Project:** Endfield_FineWine  
> **Section:** Project History  
> **Status:** ✅ Solved  
> **Severity:** Critical path blocker — the game could not launch at all until this was fixed  
> **Related:** [Stage 2: dw-proton ACE port](../project-information/02-dwproton-ace-patches.md) · [Working Solution (Milestone 2 & 3)](../project-information/13-working-solution.md) · [Milestone 1 Results](../project-information/10-milestone-1-results.md)

---

## 1. Overview

Stage 1 is the first and most fundamental blocker in getting **Arknights: Endfield** to run on Apple Silicon macOS under CrossOver Wine. Before the game could even reach the ACE anti-cheat initialization (Stage 2), it crashed inside its own protector layer — **VMProtect/TenProtect ("tpshell")** embedded in `EndfieldBase.dll`.

CodeWeavers rated Endfield *"Installs, Will Not Run"*, and the community consensus was that CrossOver + Endfield was impossible. Stage 1 proved otherwise: the failure was a **user-space exception-handling loop** in Wine's Rosetta 2 signal handler, not a kernel-driver wall or an unimplemented `ntoskrnl.exe` function.

> **Bottom line:** Stage 1 is fixed by two novel Rosetta 2 signal-handling corrections in `dlls/ntdll/unix/signal_x86_64.c`. These are general CrossOver-on-Apple-Silicon bugs that affect any VMProtect/TenProtect-protected title, and they are worth upstreaming to CodeWeavers (see [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as prior art).

---

## 2. The Symptom

When launching `Endfield.exe` (directly or via the Gryphline launcher), the process exhibits the following behavior:

1. `Endfield.exe` and `EndfieldBase.dll` load successfully (both report as `native`).
2. No ACE module (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) ever loads — the failure precedes ACE bootstrap entirely.
3. `EndfieldBase.dll` performs heavy anti-debug / environment probing via `NtQueryInformationProcess` (handle `-1`), hundreds of times:
  - `0x07` — ProcessDebugPort (anti-debug): **21 hits**
  - `0x1a` — ProcessWow64Information (arch/env detection): **71 hits**
  - `0x22` — ProcessExecuteFlags (DEP state): **137 hits**
  - `0x0c` — debug/priority-related: **350 hits**
4. Execution then **jumps to an invalid address `0x6CD268`** and attempts to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute/DEP fault**, not a data read).
5. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**:
  - `unwind_exception_handler detected collided unwind`
  - The handler is re-invoked over and over (~273× `c0000005` on one thread)
  - `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion
6. The process **relaunches** (a fresh `Endfield.exe` PID appears) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced because this is a handled-exception loop, not an unhandled crash.

### Representative log excerpt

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

## 3. Root Cause

### 3.1 The instruction

Instrumentation of the illegal-instruction handler captured the faulting bytes:

```asm
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** On real x86 hardware (and on Linux), `0F 1F` NOPs are valid no-op instructions with zero side effects. VMProtect emits them *pervasively* — 23,227 of them fire during a single Endfield launch — and Rosetta 2 rejects some forms of them.

### 3.2 Why Wine didn't handle it

Wine's `segv_handler` (`TRAP_x86_PRIVINFLT` case in `dlls/ntdll/unix/signal_x86_64.c`) already contains a CrossOver hack called `handle_cet_nop` that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. However, it had **no case for `0F 1F`**. The NOP fell through to `EXCEPTION_ILLEGAL_INSTRUCTION` (`c000001d`), triggering the protector's SEH recovery path, which mis-computed a branch target (`0x6CD268`) and entered the collided-unwind loop described above.

### 3.3 The collided-unwind loop (symptom, not cause)

The stack overflow and repeated `c0000005` faults are **portable C behavior** — byte-identical on macOS and Linux (`unwind_exception_handler`, `RtlUnwindEx` collided case; `virtual_setup_exception`). Wine is not buggy here; it faithfully resumes an unwind whose handler happens to re-fault. The loop is a *symptom* of the root cause: Rosetta rejecting the `0F 1F` NOP.

### 3.4 Prior art

This is a known class of problem:

| Source | Similarity | Status |
|--------|-----------|--------|
| **WineHQ Bug 45083** | VMProtect-3.x 64-bit app (MetaTrader 5) runs on Linux Wine but faults on macOS Wine with identical exception family: recursive `c0000005` + `RtlUnwindEx` + stack overflow | **NEW**, unfixed |
| **Bug 34254** | Same terminal signature, different root cause | — |
| **vinegar #382** | Identical `virtual_setup_exception stack overflow` for Roblox/Hyperion | Unfixed |
| **dawn issue #12** | VMProtect detects Wine-on-macOS as a VM | Adjacent |

No public report shows the exact `0x6CD268` signature from `EndfieldBase.dll+0x4b02d0`, but the mechanism is corroborated on all sides.

---

## 4. The Fix

### 4.1 Patch location

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Function:** `segv_handler` → `handle_cet_nop`  
**Patch set:** `patches/stage1-macos/` (see [patches/README.md](../patches/README.md))

### 4.2 What the patch does

Adds a `case 0x1F` to `handle_cet_nop` that:

1. Detects when an illegal-instruction fault is received on `0x0F 0x1F`.
2. Decodes the instruction length (ModR/M byte, optional SIB byte, and displacement).
3. Increments `RIP` past the instruction, allowing execution to continue.

```c
/* Conceptual representation of the fix */
case 0x1F:  /* multi-byte NOP (0F 1F ...) */
    /* Decode NOP length: modrm + optional SIB + displacement */
    rip += nop_instruction_length;
    break;
```text

### 4.3 Why it is safe

A `0F 1F /0` NOP has **zero side effects**. Skipping it is semantically exact — the CPU state is unchanged except for `RIP` advancing past the instruction. This matches what real hardware does.

### 4.4 Results

| Metric | Before fix | After fix |
|--------|-----------|-----------|
| `c000001d` (illegal instruction) | Thousands | **0** |
| `0x6CD268` execute faults | Constant | **0** |
| Stack overflow | Every launch | **0** |
| Protector execution | Crashes | **Runs cleanly** |
| ACE loading | Never reached | **Fully loads** (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys`) |

This achieves **exact parity with working Linux/dw-proton** — the game then proceeds to the Stage 2 `ntoskrnl.exe` aborts that the dw-proton em-backports fix.

---

## 5. Second Rosetta Fix (same file, same stage)

Stage 1 also includes a second Rosetta 2 correction in the same signal handler, required for ACE's anti-VM probe:

### Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid opcode** fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### Result

ACE's anti-VM check passes completely — no more driver-error-13.

---

## 6. Reproduction and Experiments

The following experiments were used to isolate and verify the Stage 1 root cause. They are ordered cheapest-first.

### E1 — `+relay` trace (no build required)

Confirm whether `tpshell` calls `GetProcAddress("KiUserApcDispatcher"` / `"KiUserCallbackDispatcher")`, and capture the first collided unwind's handler `ControlPc` and branch target.

```bash

# Full log: wrapper's own log + CrossOver default channels + your channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+relay,+seh,+virtual" \
  --wait-children --cx-app "$TARGET"
```bash

> **Note:** CrossOver's `bin/wine` is a Perl wrapper that overwrites an exported `WINEDEBUG`. Always pass channels via `--debugmsg`, not `WINEDEBUG`.

### E2 — Build + apply the int3/NOP fix (the #1 fix experiment)

```bash

# 1. Build 64-bit CrossOver Wine

./scripts/build-wine.sh all

# 2. Apply Stage 1 patches

git apply patches/stage1-macos/*.patch

# 3. Rebuild

./scripts/build-wine.sh build

# 4. Swap into CrossOver

./scripts/swap-into-crossover.sh

# 5. Test Endfield

./scripts/launch-endfield.sh
```text

**Decision tree:**
- If Endfield runs past `0x6CD268` → root cause was the dispatcher-readback / NOP fault; proceed to Stage 2.
- If it still loops → the macOS residual is isolated to CrossOver's exception delivery / memory layout; file a precise bug report to CodeWeavers (with Bug 45083 + dw-proton as the Linux-works reference).

### E3 — Memory layout (if E2 still loops)

Make `0x6CD268` valid under CrossOver as it is on Linux. Likely tied to CrossOver/Apple Silicon lacking the Linux `wine-preloader` low-memory reservation.

### E4 — DEP / ProcessExecuteFlags (cheap, complementary)

`info[0]=8` only survives because DEP is reported enabled. Hook `NtQueryInformationProcess(ProcessExecuteFlags)` so the execute-fault is reported as a read fault, and test whether that matches Linux behavior.

### E5 — Rosetta synthesized fields (last resort)

If E2–E4 fail, the residue points at Rosetta synthesizing `ERROR_sig` / `EFlags.TF` / debug-register state differently than the Linux kernel. Instrument `ERROR_sig` and CONTEXT fields; compare to a known-good Windows CONTEXT.

---

## 7. How to Capture Logs on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `
