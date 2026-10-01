# Stage 1 Protector Fault — Investigation & Resolution

> **Status:** ✅ Solved (2026-07-14) — kept as the investigation record.
> The fault is fixed by the `0F 1F` NOP-skip in [patches/stage1-macos/](../patches/stage1-macos/); the outcome and final patch set are in [13-working-solution.md](../docs/13-working-solution.md).

---

## Overview

Before the anti-cheat (ACE) could even be addressed, the game's **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`) crashed the process on macOS under CrossOver Wine. This was the **critical path blocker** — without solving it, the dw-proton ACE patches (stage 2) could never be tested.

The failure manifested as a repeated execute-fault at a constant unmapped address (`0x6CD268`), triggering Wine's exception handler into a **collided-unwind loop** that exhausted the thread stack (~273 iterations) and forced a process relaunch.

---

## The Failure Signature

When launching `Endfield.exe` directly on stock CrossOver 26.3 (macOS 26.5/27.0, Apple M3/M4):

1. `EndfieldBase.dll` loads and runs anti-debug probes (`NtQueryInformationProcess` — hundreds of calls)
2. Execution jumps to **constant absolute address `0x6CD268`** (unmapped on macOS)
3. `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (execute/DEP fault)
4. The protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but **re-enters itself repeatedly**
5. Log shows `unwind_exception_handler detected collided unwind` ×273
6. `virtual_setup_exception stack overflow` → thread dies → process relaunches (anti-tamper watchdog)

```text
seh:dispatch_exception code=c0000005 flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d
```text

---

## Root Cause Discovery

Instrumentation of the illegal-instruction handler revealed the **actual trigger instruction** before the `0x6CD268` fault:

```html
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```html

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it has no case for `0F 1F`.**

VMProtect emits `0F 1F` NOPs *pervasively* (23,227 of them fire in one launch), and each one Rosetta rejects with `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d). The protector's SEH handler processes this, then during unwind jumps to `0x6CD268` → the collided-unwind loop → stack overflow.

> **The AVX-512 / `emulate_xgetbv` hypothesis was wrong** — the instruction was a NOP, not AVX-512. Kept only as a record of the investigation.

---

## The Fix

Applied to `dlls/ntdll/unix/signal_x86_64.c` in `patches/stage1-macos/`:

- Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it
- A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. **The protector runs, and ACE fully loads** — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\Device\ACE-BASE`).

---

## Prior Art & Context

This is a **known class of bug** (VMProtect exception recursion under Wine-on-macOS), never solved publicly:

- **WineHQ Bug 45083** — MetaTrader 5 (VMProtect 3.x) runs on Linux Wine but faults on macOS Wine with identical exception family: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow"
- **Bug 34254** — same terminal signature, different root cause
- **vinegar #382** — identical `virtual_setup_exception stack overflow` for Roblox/Hyperion

**Why this matters generally:** this is a Rosetta-2 NOP-handling gap that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## The Two Novel Discoveries

Both are **Rosetta 2 bugs** in how it delivers CPU faults for x86 instructions, fixed in `signal_x86_64.c`:

| # | Bug | Impact |
|---|---|---|
| 1 | **Rosetta faults on a plain NOP** (`0F 1F`) | VMProtect's NOP sleds trigger illegal-instruction faults → protector crash |
| 2 | **Rosetta mis-classifies privileged instructions** (`mov reg, cr3`) | ACE's driver probe gets `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` → "driver error 13" |

Both are general CrossOver-on-Apple-Silicon bugs and are worth upstreaming to CodeWeavers (with Bug 45083 as reference).

---

## Verification

The fix was verified by building custom x86_64 CrossOver-26.3 Wine, reproducing the fault, instrumenting the handler, and confirming:

- ✅ VMProtect/TenProtect "tpshell" protector runs without crashing
- ✅ ACE anti-cheat fully passes — no more driver-error-13
- ✅ Unity engine loads and initializes
- ✅ Graphics via Apple D3DMetal
- ✅ Login screen renders

One non-fatal residual remains: an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton's maintainer noted this abort "isn't really related" to the blocker; it's not in the em-backports). The game reaches login regardless.

---

## Related Documentation

- **[13-working-solution.md](../docs/13-working-solution.md)** — The complete working solution (stage 1 + stage 2 combined)
- **[10-milestone-1-results.md](../docs/10-milestone-1-results.md)** — The actual failure signature captured on stock CrossOver
- **[11-linux-vs-macos-comparison.md](../docs/11-linux-vs-macos-comparison.md)** — Linux vs macOS log comparison
- **[02-dwproton-ace-patches.md](../docs/02-dwproton-ace-patches.md)** — Stage 2: the dw-proton ACE patches
- **[patches/stage1-macos/](../patches/stage1-macos/)** — The actual patch files
- **[12-stage1-protector-fault.md](../docs/12-stage1-protector-fault.md)** — Extended investigation with experiments and hypotheses

---

## Key Takeaways

1. **The blocker was earlier than expected** — the protector fault occurs before ACE even loads, so the anti-cheat patches alone could never have fixed it
2. **Rosetta 2 has specific instruction-handling gaps** — `0F 1F` NOPs and privileged instruction classification differ from Linux behavior
3. **The fix is general** — it helps any VMProtect/TenProtect title on Apple Silicon, not just Endfield
4. **Upstreaming opportunity** — both fixes belong in CrossOver's `handle_cet_nop` alongside the existing `0F 1E` case
