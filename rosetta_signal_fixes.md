# Rosetta 2 Signal-Handling Fixes

> **Status: ✅ working (the two novel discoveries this project is built on).** Both fixes live in
> `dlls/ntdll/unix/signal_x86_64.c` and ship inside the patched `ntdll.so`. They are general
> CrossOver-on-Apple-Silicon bugs — they affect any VMProtect/TenProtect-protected or kernel
> anti-cheat title running x86_64 Wine under Rosetta 2, not just *Arknights: Endfield*.

This page explains the two CPU-fault-translation bugs in Apple's **Rosetta 2** that stopped
Endfield from launching, and the surgical Wine-side fixes that resolve them. For the surrounding
architecture (the dw-proton anti-cheat port, the module swap, the graphics pipeline) see
[technical.md](technical.md); for the full investigation history see
[12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) and
[13-working-solution.md](project-information/13-working-solution.md).

---

## 1. Background: why signal handling is the fault line

On Apple Silicon, CrossOver's Wine is an **x86_64 build**. Every x86_64 instruction the game runs —
Wine's own code *and* the game's protected binaries — is translated to arm64 at runtime by
**Rosetta 2**. Rosetta is remarkably complete, but it does not reproduce x86's fault semantics
perfectly. When an x86 instruction would raise a CPU exception on real hardware, Rosetta has to
synthesize the equivalent Mach/BSD fault for Wine's Unix signal handler to catch.

Two kinds of instruction expose the gap:

| Instruction class | Real x86-64 behaviour | Rosetta 2 behaviour | Consequence under Wine |
|---|---|---|---|
| Multi-byte NOP (`0F 1F /0`) | Valid no-op, zero side effects | Erroneously raises `EXC_BAD_INSTRUCTION` | Illegal-instruction fault storm |
| Privileged `mov reg, cr3` | `#GP` (General Protection Fault) in user mode | Raises an *invalid-opcode* fault instead | Wrong Windows exception code delivered |

Endfield hits **both**, in sequence, before the game window ever appears:

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, x86_64)"] --> Armor["Protector Armor<br/>(VMProtect / TenProtect 'tpshell', EndfieldBase.dll)"]
    Armor -->|"emits 0F 1F multi-byte NOPs"| Fix1["Rosetta Fix 1<br/>Decode & skip the NOP"]
    Fix1 --> ACE["ACE Anti-Cheat<br/>(ACE-BASE.sys kernel driver)"]
    ACE -->|"mov rbx, cr3 anti-VM probe"| Fix2["Rosetta Fix 2<br/>Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Fix2 --> Play["Gameplay"]
```python

> [!IMPORTANT]
> **These are not anti-cheat bypasses.** The fixes make Rosetta report the *same* CPU faults that
> real x86 hardware (and Linux/Wine) would report, so that the protector and ACE's own
> exception-based logic run unmodified. Nothing about the game's protection is disabled — see the
> [scope & ethics note](../README.md).

---

## 2. Bug 1 — Rosetta faults on a multi-byte NOP (`0F 1F`)

### 2.1 Symptom

On stock CrossOver, the game process died **before ACE ever loaded**, inside the
VMProtect/TenProtect protector (`EndfieldBase.dll`). The captured signature
([10-milestone-1-results.md](project-information/10-milestone-1-results.md)) was a recursive
protector crash:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # re-entered
err:virtual:virtual_setup_exception stack overflow ...
```text

An execute-fault at a **constant, unmapped address** (`0x6CD268`) that re-entered its own SEH
handler ~273 times until the thread's stack overflowed.

### 2.2 Root cause

The protector uses **exception-based control flow**: it deliberately triggers and handles CPU
faults as part of its obfuscation. The first fault in the chain was not the `0x6CD268` execute-fault
— it was an earlier **illegal-instruction fault (`c000001d`)** inside the protector's VM section.
Instrumenting Wine's illegal-instruction handler to log the faulting bytes revealed the culprit:

```text
0f 1f c1   =   nop ecx        (multi-byte NOP, group 0F 1F /0)
```text

VMProtect/TenProtect emits these multi-byte NOPs **pervasively** — 23,227 of them fired in a single
launch. On real x86 hardware a `0F 1F /0` NOP is a valid, side-effect-free no-op. Under Rosetta 2,
some encodings of it **wrongly raise an illegal-instruction fault**.

CrossOver already carries a Rosetta workaround, `handle_cet_nop`, for a *different* NOP that Rosetta
mis-faults (`0F 1E`, the CET-space `RDSSP` instruction) — but it had **no case for `0F 1F`**. So
each NOP fell through to `EXCEPTION_ILLEGAL_INSTRUCTION`. The protector's SEH handler tried to
recover, mis-computed its resume target as the constant `0x6CD268` (unmapped under Wine's address
layout), and the collided-unwind loop followed.

> [!NOTE]
> **Why the loop is a symptom, not the disease.** Wine's collided-unwind handling and
> `virtual_setup_exception` stack-overflow guard are byte-identical on macOS and Linux — Wine is
> behaving correctly. The disease is that Rosetta faults an instruction it should execute silently.
> A recursion cap in Wine would only convert the loop into one clean crash; it would not make the
> game run. See [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md).

### 2.3 The fix

Extend CrossOver's existing `handle_cet_nop` with a `case 0x1F` that **decodes the multi-byte NOP's
length and advances `RIP` past it**, so the faulting instruction is simply skipped:

- Read the ModR/M byte, and if it requires one, the SIB byte and any displacement.
- Advance the saved instruction pointer (`RIP`) beyond the whole instruction.
- Resume execution.

Because a `0F 1F /0` NOP has **zero architectural side effects**, skipping it is semantically exact
and safe — the CPU state is identical to having executed it.

### 2.4 Result

| Metric | Before | After |
|---|---|---|
| `c000001d` (illegal-instruction) faults | 23,227+ | **0** |
| Execute-faults at `0x6CD268` | hundreds | **0** |
| Collided-unwind stack overflows | 1 (fatal) | **0** |
| Protector (`EndfieldBase.dll`) | crashes | **runs to completion** |
| ACE (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) | never loads | **loads fully** |

This cleared **stage 1** and brought macOS to exact parity with working Linux/dw-proton — which
then exposed the *stage-2* `ntoskrnl.exe` abort that the dw-proton backports fix (see
[technical.md](technical.md#3-the-anti-cheat-port-from-linux-dw-proton)).

---

## 3. Bug 2 — Rosetta mis-classifies a privileged instruction (`mov reg, cr3`)

### 3.1 Symptom

With stage 1 cleared, ACE loaded but aborted during its own initialization with **"driver error
13"** — ACE's anti-VM self-check failed.

### 3.2 Root cause

ACE's kernel driver (`ACE-BASE.sys`) reads the **`CR3` control register** (`mov rbx, cr3`) as an
anti-virtual-machine probe. `CR3` is a ring-0-only register, so accessing it from user mode is
supposed to trap:

- **On real x86 hardware, and under Linux/KVM/Wine:** the access raises a **General Protection
  Fault (`#GP`)**. Wine converts `#GP` into the Windows exception **`EXCEPTION_PRIV_INSTRUCTION`**,
  which ACE's structured-exception handler is written to catch. The probe "passes" and ACE
  continues.
- **Under Rosetta 2:** `mov rbx, cr3` raises an **invalid-opcode fault** instead of `#GP`. Wine's
  `segv_handler` therefore translated it into **`EXCEPTION_ILLEGAL_INSTRUCTION`** — the *wrong*
  code. ACE received an exception it wasn't expecting, its internal verification failed, and it
  aborted with driver error 13.

### 3.3 The fix

In `segv_handler` (the `TRAP_x86_PRIVINFLT` path), **before** defaulting to
`EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing
`is_privileged_instr()` helper. If the instruction is privileged (like `mov reg, cr3`), deliver
**`EXCEPTION_PRIV_INSTRUCTION`** — matching what Linux/Wine and real hardware report.

This is a *classification correction*: the same fault, re-labelled so ACE's handler sees the code it
expects.

### 3.4 Result

ACE's anti-VM check passes completely. Combined with the dw-proton `ntoskr
