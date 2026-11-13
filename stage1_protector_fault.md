# Stage 1 Protector Fault (`EndfieldBase.dll`)

> **Status: ✅ SOLVED (2026-07-14).** This page is the investigation record of the first, macOS-specific blocker that had to be cracked before the Linux `dw-proton` anti-cheat patches (stage 2) could matter. The fault is fixed by the `0F 1F` multi-byte NOP skip in `patches/x64/stage1-macos/`. The final patch set and the complete solution are documented in [The Working Solution](13-working-solution.md).

---

## Overview

Before *Arknights: Endfield* ever reaches its ACE anti-cheat, it must survive its own **protector layer** — Tencent **TenProtect ("tpshell")**, a VMProtect-style anti-tamper runtime shipped inside `EndfieldBase.dll`. On stock CrossOver for Apple Silicon, this protector crashed the game process **before ACE even loaded**, in a way that no public Linux/Proton report had ever shown.

The investigation traced the crash to a single, surprising root cause:

> **Apple's Rosetta 2 translation layer raises an illegal-instruction fault on a plain, side-effect-free multi-byte NOP (`0F 1F`).** VMProtect emits these NOPs by the tens of thousands, and each one Rosetta rejects cascades into a fatal exception loop.

The fix is a few lines in Wine's x86_64 Unix signal handler. It is one of **two novel Rosetta 2 bug fixes** discovered by this project (the second addresses ACE's `mov cr3` privileged-instruction probe).

| | |
|---|---|
| **Affected component** | `EndfieldBase.dll` (TenProtect "tpshell" / VMProtect VM) |
| **Faulting instruction** | `0F 1F C1` = `nop ecx` (multi-byte NOP, group `0F 1F /0`) |
| **Fault type** | `EXCEPTION_ILLEGAL_INSTRUCTION` (`c000001d`) → cascading `EXCEPTION_ACCESS_VIOLATION` (`c0000005`) |
| **Fix location** | `dlls/ntdll/unix/signal_x86_64.c` → `handle_cet_nop()` |
| **Fix family** | Rosetta 2 signal-handling bug (general to CrossOver-on-Apple-Silicon, not Endfield-specific) |

---

## Background: the two-stage launch model

Endfield's launch path has **two independent protection stages**, and they must be understood separately because they fail differently and are fixed by different patches:

```bash
STAGE 1  — Protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES.  The relocated protector runs its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE (before this fix).  ← THIS PAGE
                      Execute-fault at 0x6CD268 → collided-unwind loop → stack overflow.

STAGE 2  — ACE init (kernel shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine → fixed by dw-proton's patches.
           └─ macOS:  UNREACHED until stage 1 is cleared.
```text

Stage 1 is the **critical path**: nothing downstream matters until the protector runs. See [Linux vs. macOS comparison](11-linux-vs-macos-comparison.md) for the full two-stage analysis and [The dw-proton ACE Patches](02-dwproton-ace-patches.md) for stage 2.

---

## The failure signature

Captured on real hardware (Apple M3, macOS 26.5, CrossOver 26.3.0) using `scripts/01-capture-failure.sh`, the crash produced a distinctive, repeating signature:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault (DEP)
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

### What the signature shows

1. `Endfield.exe` and `EndfieldBase.dll` load fine. **No ACE module ever loads** — the failure precedes ACE bootstrap entirely.
2. The protector runs heavy anti-debug / environment probing via `NtQueryInformationProcess` (ProcessDebugPort, ProcessWow64Information, **ProcessExecuteFlags**).
3. Execution jumps to the **constant absolute address `0x6CD268`**, which is **unmapped** on macOS, and tries to execute it → `EXCEPTION_ACCESS_VIOLATION` with `info[0]=8` (an execute/DEP fault).
4. The fault happens **inside** the protector's own SEH unwind handler (`EndfieldBase.dll+0x4b02d0`). Wine's `unwind_exception_handler` correctly reports a "collided unwind" and resumes the original unwind — which re-invokes the handler, which re-jumps to the same `0x6CD268`, which re-faults.
5. This loops **~273 times** on one thread until the guard page is hit → `virtual_setup_exception stack overflow` → the thread dies → the process relaunches (an anti-tamper watchdog re-exec).

### Key observation: `0x6CD268` is constant

The fault target `0x6CD268` stays **constant across every run**, even though `EndfieldBase.dll`'s runtime base changes each launch (it is relocated from its preferred `0x180000000` to the `0x6FFFxxxx` region). This told the investigators that `0x6CD268` is **not** `EndfieldBase_base + offset` — it is a fixed address the protector *computes* as a recovery target, and it is unmapped under Wine's address-space layout.

---

## The investigation

### The wrong first hypothesis (AVX-512)

The earliest reasoning suspected that CrossOver's `emulate_xgetbv` hack over-advertised **AVX-512** (`0xe7`) on macOS 15+, leading the protector to execute an AVX-512 instruction that Rosetta 2 rejects (AVX-512 is still unsupported under Rosetta).

This hypothesis was **wrong**, but it was a reasonable starting point: it correctly predicted an *illegal-instruction fault* as the first exception, and it pointed at the right general area (Rosetta mishandling an instruction that native x86_64 handles fine).

> <details>
> <summary>Superseded AVX-512 hypothesis (kept for the record)</summary>
>
> The theory: `emulate_xgetbv` advertises AVX-512 state, the protector runs an AVX-512 instruction, Rosetta faults on it, and the fault cascades into the `0x6CD268` loop. The instruction-byte capture disproved this — the actual instruction was `0f 1f c1` (a NOP), not any AVX-512 encoding.
> </details>

### The breakthrough: instrument the illegal-instruction handler

The decisive step was to **build a custom x86_64 CrossOver-26.3 Wine, reproduce the fault, and instrument the illegal-instruction handler to log the actual faulting bytes.**

This revealed the true exception sequence:

1. **Before** the `0x6CD268` execute-fault, the *first* exception is an `EXCEPTION_ILLEGAL_INSTRUCTION` (`c000001d`) inside `EndfieldBase.dll`'s `.tvm0` section (the VMProtect VM bytecode).
2. The protector's SEH handler processes that illegal instruction and, during its unwind, computes a jump to `0x6CD268` — the mis-computed recovery from the illegal instruction.
3. So `0x6CD268` is a **symptom**; the illegal instruction is the **root cause**.

The captured instruction bytes:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** On real x86 hardware (and native Linux), `0F 1F` is a valid, zero-side-effect no-op. Under Rosetta, some forms of it erroneously raise `EXC_BAD_INSTRUCTION`.

---

## Root cause: Rosetta rejects a plain NOP

Wine's `segv_handler` (`dlls/ntdll/unix/signal_x86_64.c`, the `TRAP_x86_PRIVINFLT` case) already contains a CrossOver hack — `handle_cet_nop` — that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. **But it had no case for the multi-byte `0F 1F` NOP.**

So every `0F 1F` NOP the protector executed fell through to `c000001d`. And VMProtect emits them **pervasively** — **23,227 of them fire in a single launch**. Each one Rosetta rejects drives the protector's exception-based control flow further off the rails, ultimately producing the fatal `0
