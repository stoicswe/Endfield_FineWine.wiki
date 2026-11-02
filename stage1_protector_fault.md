# Stage 1: The `EndfieldBase.dll` Protector Fault

> **Section:** Project History  
> **Status:** ✅ Solved  
> **Related:** [Milestone 1 Results](../10-milestone-1-results.md) · [Linux vs macOS Comparison](../11-linux-vs-macos-comparison.md) · [Working Solution](../13-working-solution.md) · [Stage 1 Patches](../../patches/x64/stage1-macos/)

---

## Overview

The **Stage 1 protector fault** was the first critical blocker preventing *Arknights: Endfield* from launching on Apple Silicon macOS under CrossOver Wine. Before the game could even reach the ACE anti-cheat initialization, the VMProtect/TenProtect protector layer inside `EndfieldBase.dll` entered an infinite exception-handling loop that exhausted the stack and forced the process to abort and relaunch.

This page documents the investigation, root cause, fix, and verification of the Stage 1 fault. It is kept as the historical record of how the problem was cracked; the final patch set and deployment instructions live in [13-working-solution.md](../13-working-solution.md).

---

## The Problem

### Symptoms

When launching `Endfield.exe` (directly or through the Gryphline launcher), the game process:

1. Loads `Endfield.exe` and `EndfieldBase.dll` successfully.
2. Executes anti-debug / environment probes via `NtQueryInformationProcess` (hundreds of calls).
3. Jumps to a **constant, unmapped address `0x6CD268`**, triggering `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an execute/DEP fault).
4. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches the fault, but under Wine's exception dispatch it **re-enters itself repeatedly** — `unwind_exception_handler detected collided unwind`.
5. The loop nests fresh exception frames until `virtual_setup_exception stack overflow` kills the thread (~273 faults on one thread).
6. The process relaunches (a fresh `Endfield.exe` pid appears), and the cycle repeats.

No macOS `.ips` crash report is produced, because this is a handled-exception loop rather than an unhandled crash. No ACE module (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) ever loads — the failure precedes ACE bootstrap entirely.

### One-line trace excerpt

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```html

---

## Investigation

### Milestone 1 Capture

The failure signature was captured on an **Apple M3, macOS 26.5.2**, using **CrossOver 26.3.0** (x86_64 Wine under Rosetta 2). The capture method matters: CrossOver's `bin/wine` is a Perl wrapper that overwrites exported `WINEDEBUG`, so logs must be taken with `CX_LOG` + `--wait-children` via [`scripts/01-capture-failure.sh`](../../scripts/01-capture-failure.sh), not a plain `WINEDEBUG=… wine … > log` redirect.

See [10-milestone-1-results.md](../10-milestone-1-results.md) for the full capture methodology and artifacts.

### Root Cause

The root cause is **not** a missing `ntoskrnl` function, and **not** a categorical ACE force-quit. It is a **Rosetta 2 signal-handling bug** in how Apple's x86_64→arm64 translator delivers CPU exceptions for certain x86 instructions.

#### The instruction sequence

Before the `0x6CD268` execute-fault, the first exception is an **`EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)`** inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM) section. The protector's SEH handler processes it and, during its unwind, jumps to `0x6CD268` — producing the collided-unwind loop.

Instrumentation of the illegal-instruction handler captured the faulting bytes:

```asm
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain multi-byte NOP.** Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already contains a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on — but it had **no case for `0F 1F`**. The NOP fell through to `c000001d`.

VMProtect emits `0F 1F` NOPs *pervasively* — **23,227 of them fire in a single launch** — so each one Rosetta rejects feeds the protector's exception machinery and ultimately drives the collided-unwind loop.

#### Why `0x6CD268` is constant

`EndfieldBase.dll` has preferred base `0x180000000` and is relocated by Wine every run (e.g. `0x6FFFEE950000`). The fault target `0x6CD268` does **not** change with the runtime base, so it is **not** `EndfieldBase_base + offset`. It is a fixed absolute address the protector assumes is valid, and it is unmapped under Wine's address-space layout. On Linux (where dw-proton runs), the same address happens to be mapped/executable, so the protector's `jmp` succeeds and control proceeds to ACE init. On macOS it re-faults forever.

---

## Prior Art

A near-exact, documented-but-unfixed analog exists:

| Report | Title | Status | Relevance |
|--------|-------|--------|-----------|
| **WineHQ Bug 45083** | VMProtect-3.x 64-bit app (MetaTrader 5) faults on macOS Wine with identical exception family | NEW (unfixed) | Same class: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow" under Wine-on-macOS. Confirms this is a known macOS-specific VMProtect exception-recursion class. |
| Bug 34254 | Same terminal signature, different root cause | — | Not directly relevant. |
| vinegar #382 | Identical `virtual_setup_exception stack overflow` for Roblox/Hyperion | Unfixed | Same protector-family kill in the same relocated range. |

No public report shows the exact `0x6CD268` signature from `EndfieldBase.dll+0x4b02d0`, but the mechanism is corroborated across all sides.

---

## The Fix

### What was wrong

In `dlls/ntdll/unix/signal_x86_64.c`, Wine's `segv_handler` already contains `handle_cet_nop` to work around Rosetta 2 mis-faulting on CET NOPs (`0F 1E`). It was missing the `0F 1F` multi-byte NOP family. Because a `0F 1F /0` NOP has **zero side effects**, skipping it is semantically exact and safe.

### The patch

Applied to `dlls/ntdll/unix/signal_x86_64.c` in [`patches/x64/stage1-macos/`](../../patches/x64/stage1-macos/):

```c
/* Inside handle_cet_nop() or the segv_handler TRAP_x86_PRIVINFLT path */
case 0x1F: {  /* 0F 1F multi-byte NOP family */
    /* Decode instruction length: modrm + optional SIB + displacement */
    /* Advance RIP past the instruction; NOP has no side effects */
    rip += decoded_length;
    return EXCEPTION_CONTINUE_EXECUTION;
}
```text

The full patch also decodes the modrm/SIB/displacement to compute the exact instruction length before advancing `RIP`.

### Result

| Metric | Before Fix | After Fix |
|--------|-----------|-----------|
| `c000001d` (illegal instruction) | 23,227+ per launch | 0 |
| `0x6CD268` execute-faults | 273 per thread | 0 |
| Stack overflow | Yes | No |
| Protector runs | No | **Yes** |
| ACE loads | No | **Yes** (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys`) |

This achieves **exact parity with working Linux/dw-proton** — the game then proceeds to the Stage 2 `ntoskrnl.exe.KeAcquireGuardedMutex` abort, which is fixed by the dw-proton em-backports ([02-dwproton-ace-patches.md](../02-dwproton-ace-patches.md)).

### Why this belongs upstream

This is a **general CrossOver-on-Apple-Silicon bug**, not Endfield-specific. It affects any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fix belongs in CrossOver's `handle_cet_nop` alongside the existing `0F 1E` case, and is worth reporting to CodeWeavers with Bug 45083 as reference.

---

## Superseded Hypotheses (for the record)

| Hypothesis | Verdict | Notes |
|------------|---------|-------|
| AVX-512 / `emulate_xgetbv` over-advertising | ❌ Wrong | The captured faulting bytes were `0f 1f c1` (a NOP), not AVX-512. |
| "Linux runs the protector fine, macOS doesn't" | ⚠️ Refined | The Linux control was **dw-proton (patched)**, not vanilla. Vanilla/GE-Proton without the tpshell int3 hack also fails on Endfield (GE #433). |
| Missing `KiUser*Dispatcher` GetProcAddress | ⚠️ Unverified | Never ran `+relay`; `GetProcAddress` calls only appear in relay logs. tpshell may resolve them. |

---

## Related Documentation

| Doc | Relevance |
|-----|-----------|
| [10 — Milestone 1 results](../10-milestone-1-results.md) | The original failure-signature capture on stock CrossOver. |
| [11 — Linux vs macOS comparison](../11-linux-vs-macos-comparison.md) | Why dw-proton patches were necessary-but-not-sufficient for macOS. |
| [12 — Stage 1 protector fault investigation](../12-stage1-protector-fault.md) | The deeper engineering write-up (this page's source material). |
| [13 — The working solution](../13-working-solution.md) | Final patch set, deployment, and post-fix operational notes. |
| [02 — dw-proton ACE patches](../02-dwproton-ace-patches.md) | Stage 2 patches that run after Stage 1 clears. |
| [04 — Building CrossOver Wine from source](../04-building-crossover-wine.md) | How to build the custom Wine needed to apply and test the fix. |
| [05 — Swapping into CrossOver](../05-swapping-into-crossover.md) | Deploying patched modules into `CrossOver_Endfield_Patch.app`. |
| [07 — Rosetta 2 and Windows spoofing](../07-rosetta-and-windows-spoofing.md) | Rosetta detection surface and OS-spoofing levers. |
| [`patches/x64/stage1-macos/`](../../patches/x64/stage1-macos/) | The actual patch files applied to `signal_x86_64.c`. |

---

## Troubleshooting

### "The game still loops at `0x6CD268` after applying the patch"

1. **Verify you launched the patched app.** CrossOver stamps bottle launchers with the bundle identifier of the CrossOver that created them. A launcher made in the stock app keeps opening the stock CrossOver. Delete old launchers under `~/Applications/CrossOver/…` and re-create them from `CrossOver_Endfield_Patch.app`.
2. **Verify the module swap.** Confirm `x86_64-unix/ntdll.so` in the patched app is your build, not the stock CodeWeavers copy.
3. **Verify code-signing.** A broken bundle seal causes macOS to kill binaries (exit 137). Re-seal with:
   ```bash
   codesign --force --sign - --
