# Stage 1 Protector Fault

> **Status: ✅ Solved.** The `EndfieldBase.dll` protector fault — the macOS-specific blocker that had to be cracked before any of the anti-cheat work could matter — was root-caused and fixed by a small change to Wine's illegal-instruction handler. This page is the investigation record: what the fault looked like, how it was found, what the fix is, and how to verify it.

| | |
|---|---|
| **Component** | `EndfieldBase.dll` (Tencent TenProtect / "tpshell", VMProtect-style anti-tamper) |
| **Symptom** | `EXCEPTION_ACCESS_VIOLATION` at a constant unmapped address → collided unwind → stack overflow → relaunch loop |
| **Root cause** | Rosetta 2 raises an illegal-instruction fault on a plain multi-byte NOP (`0F 1F`) |
| **Fix** | Decode and skip `0F 1F` NOPs in `dlls/ntdll/unix/signal_x86_64.c` |
| **Patch** | [`patches/x64/stage1-macos/`](../patches/x64/stage1-macos/) |
| **First seen** | 2026-07-14, Apple M3 / macOS 26.5 / CrossOver 26.3 |
| **Solved** | 2026-07-14 |

---

## Overview

"Stage 1" is the first of two independent walls that stood between Arknights: Endfield and a running game on Apple Silicon:

```javascript
STAGE 1 — the protector self-check (EndfieldBase.dll / tpshell / VMProtect)
          Linux:  passes
          macOS:  FAILED HERE  ← this page
STAGE 2 — ACE anti-cheat initialisation (ntoskrnl.exe exports, dispatcher probes, timing)
          Linux:  fails on stock Wine; fixed by the dw-proton patches
          macOS:  unreachable until stage 1 cleared
```javascript

The stage-1 fault was **not** an anti-cheat problem and **not** a missing kernel function. It was a Wine-on-macOS exception-delivery bug: Apple's Rosetta 2 rejects an instruction that real x86 hardware treats as a no-op, and the game's protector reacts to that rejection by driving itself into an infinite exception loop.

Clearing it is what let ACE load at all. The stage-2 work (the dw-proton port) only became reachable afterwards.

---

## Background: the protector

### What `EndfieldBase.dll` is

`EndfieldBase.dll` is the game's **anti-tamper runtime**, shipped by Tencent as part of the TenProtect ("TP" / "tpshell") family and built on VMProtect-style obfuscation. It runs **before** ACE (Anti-Cheat Expert) initialises.

| Property | Value |
|---|---|
| Image size | ~35 MB |
| Virtualised section | `.tvm0`, ~27 MB |
| Preferred base | `0x180000000` |
| Runtime base (relocated) | `0x6FFFxxxx` region |
| Runs | Before ACE; before `unityplayer.dll` initialises |

Its job is to detect debuggers, virtual machines and tampering. It does this partly by:

- probing `NtQueryInformationProcess` with classes `ProcessDebugPort` (`0x07`), `ProcessWow64Information` (`0x1a`) and `ProcessExecuteFlags` (`0x22`);
- deliberately raising and catching CPU exceptions, using its own SEH handlers to drive control flow.

That second technique is what collided with Wine on macOS.

### The two-stage model

Understanding the fault requires keeping the two stages separate. The dw-proton patches that make Endfield work on Linux span **both** stages, which is why the distinction took a second research pass to see:

| Patch family | Targets | Stage |
|---|---|---|
| `KiUser*Dispatcher` int3 spoof | tpshell / `EndfieldBase.dll` | **Stage 1** (candidate) |
| `ntoskrnl.exe` em-backports | ACE kernel shim | Stage 2 |
| `NtDelayExecution` QPC timing | ACE timing checks | Stage 2 |

On macOS the game never reached the stage-2 code, so the int3 spoof — the patch everyone assumed was the fix — was never even exercised. See [11 — Linux vs macOS comparison](11-linux-vs-macos-comparison.md) for the full log comparison that established this.

---

## The symptom

### What the logs showed

Captured with `scripts/01-capture-failure.sh` on stock CrossOver 26.3. The game process starts, loads `Endfield.exe` and `EndfieldBase.dll`, and then:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```javascript

Key observations:

- **No ACE module ever loads.** No `ACE-Base64.dll`, no `ACE-Service64.exe`, no `ACE-BASE.sys`. The failure precedes ACE bootstrap entirely.
- **No `unimplemented function … aborting`** is ever emitted. This is not a missing-export problem.
- The fault address `0x6CD268` is **constant across every run**, even though `EndfieldBase.dll`'s runtime base changes each launch (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). It is therefore not `base + offset` — it is a fixed absolute address the protector assumes is mapped.
- The process **relaunches itself** after the stack overflow (a fresh `Endfield.exe` pid appears). No macOS `.ips` crash report is produced, because this is a handled-exception loop, not an unhandled crash.

### The exception loop

```mermaid
flowchart TD
    A["EndfieldBase.dll executes a 0F 1F NOP"] --> B["Rosetta 2 raises EXC_BAD_INSTRUCTION"]
    B --> C["Wine delivers EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)"]
    C --> D["Protector SEH handler runs, starts an unwind"]
    D --> E["Handler continuation jumps to 0x6CD268 (unmapped)"]
    E --> F["EXCEPTION_ACCESS_VIOLATION (c0000005), info[0]=8"]
    F --> G["Fault occurs inside RtlUnwindEx"]
    G --> H["Wine reports 'collided unwind' and resumes the original unwind"]
    H --> D
    H --> I["~273 nested frames later: guard page hit"]
    I --> J["virtual_setup_exception: stack overflow"]
    J --> K["abort_thread(1) → process relaunches"]
```html

The `~273` figure differs from Linux partly because Apple Silicon uses **16 KB host pages** (fewer nested frames fit) versus Linux's 4 KB.

---

## Root cause

### The illegal instruction

The decisive step was instrumenting Wine's illegal-instruction handler to log the faulting bytes. The first exception in the sequence — the one *before* the `0x6CD268` execute-fault — is:

```text
EXCEPTION_ILLEGAL_INSTRUCTION (c000001d) inside EndfieldBase.dll's .tvm0
```text

and the faulting instruction is:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.**

On real x86 hardware, `0F 1F /0` is a valid multi-byte no-op with zero side effects. VMProtect emits these pervasively — **23,227 of them fire in a single launch** — as padding and as obfuscation filler. Under Rosetta 2, some forms of `0F 1F` erroneously raise `EXC_BAD_INSTRUCTION`.

### Why the loop happens

The protector's SEH handler is designed to catch exceptions and continue. When it receives `c000001d` it starts an unwind — but its recovery path computes a branch target (`0x6CD268`) that is valid on Windows and on Linux, and unmapped on macOS. The jump faults, the fault happens *inside* the unwind handler, Wine correctly reports a "collided unwind" and resumes the original unwind, and the handler continuation re-jumps to the same address. Each round nests a fresh exception frame until the stack guard page is hit.

Two important clarifications from the investigation:

- **Wine is not buggy here.** The collided-unwind loop and the stack-overflow abort are portable C in `dlls/ntdll/signal_x86_64.c` and `dlls/ntdll/unix/virtual.c`, byte-identical on macOS and Linux. Wine faithfully resumes an unwind whose handler happens to re-fault. The loop is a *symptom*.
- **A Wine-side recursion cap would not have helped.** It would have turned the loop into one clean crash without making the game run. The root cause is the illegal instruction, not the loop.

### Why CrossOver's existing hack missed it

Wine's `segv_handler` already carries a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. It had **no case for `0F 1F`**, so the NOP fell through to the default `EXCEPTION_ILLEGAL_INSTRUCTION` path.

### The hypothesis that was wrong

Earlier reasoning suspected `emulate_xgetbv` was over-advertising AVX-512 on macOS 15+, causing the protector to execute an AVX-512 instruction
