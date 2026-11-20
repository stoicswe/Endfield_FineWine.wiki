# Stage 1 Protector Fault — Project History

> **Status:** ✅ **Solved** (2026-07-14) — kept as the investigation record.  
> **Section:** Project History  
> **Related component:** `patches/x64/stage1-macos/`  
> **Severity:** Critical path — blocked Endfield from launching on macOS before ACE even loaded.

---

## Overview

The **Stage 1 protector fault** was the macOS-specific blocker that prevented *Arknights: Endfield* from launching under CrossOver on Apple Silicon. The game crashed inside `EndfieldBase.dll` (Tencent's **TenProtect / "tpshell"** VMProtect-style anti-tamper layer) before the ACE anti-cheat ever initialized.

CodeWeavers rated Endfield *"Installs, Will Not Run"* on macOS. This fault was the reason. It is distinct from the later Stage 2 ACE/ntoskrnl issues handled by the dw-proton patch set.

> **Two-stage model:**  
> - **Stage 1** — protector self-check (`EndfieldBase.dll`, VMProtect/TenProtect). **This is where macOS failed.**  
> - **Stage 2** — ACE init (`ntoskrnl.exe` shims, dispatcher spoof, timing). Reached only after Stage 1 clears.

---

## Symptoms

When launching `Endfield.exe` (directly or via the Gryphline launcher):

1. `Endfield.exe` and `EndfieldBase.dll` load normally.
2. `EndfieldBase.dll` runs anti-debug / environment probing via `NtQueryInformationProcess` (hundreds of calls).
3. Execution jumps to an unmapped address `0x6CD268` and attempts to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute/DEP fault**).
4. The protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**.
5. The log prints `unwind_exception_handler detected collided unwind` and loops **273×** until `virtual_setup_exception stack overflow`.
6. The thread dies from stack exhaustion; the process relaunches (anti-tamper watchdog / re-exec behavior).
7. No macOS `.ips` crash report is produced — it is a handled-exception loop, not an unhandled crash.

### One-line trace excerpts

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

---

## Root Cause

### The instruction

Instrumentation of Wine's illegal-instruction handler captured the faulting bytes:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** VMProtect emits `0F 1F` NOPs pervasively (23,227 of them fire in a single launch), and each one Rosetta rejects.

### Why Wine didn't handle it

Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) in `dlls/ntdll/unix/signal_x86_64.c` already contains CrossOver's `handle_cet_nop` hack, which skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. However, it had **no case for `0F 1F`**, so the NOP fell through to `c000001d` (`EXCEPTION_ILLEGAL_INSTRUCTION`).

### The collided-unwind loop

The protector's SEH handler mis-computes a recovery target from the fault, jumps to `0x6CD268` (unmapped on macOS), re-faults, and Wine faithfully resumes the unwind — which re-invokes the same handler. Each re-fault nests a fresh exception frame until the guard page is hit:

```text
jmp 0x6CD268 (unmapped) → c0000005 EXECUTE fault
  → fault happens INSIDE an RtlUnwindEx handler → "collided unwind"
  → resumed unwind re-invokes handler continuation → re-jmp to SAME 0x6CD268
  → each re-fault nests a fresh exception frame
  → after ~273, guard page hit → stack overflow → abort_thread(1)
```text

### Key findings from Wine-source analysis

| Finding | Detail |
|---|---|
| **Wine is not buggy here** | The collided-unwind loop and stack overflow are portable C, byte-identical on macOS and Linux. Wine faithfully resumes an unwind whose handler re-faults. |
| **Root cause is macOS-specific mapping** | `0x6CD268` is mapped+executable on Linux but unmapped on macOS. On Linux the `jmp` succeeds; on macOS it re-faults forever. |
| **DEP must be enabled** | `info[0]=8` survives only because DEP is enabled in the process. `segv_handler` downgrades execute-faults to read-faults unless `ProcessExecuteFlags` reports DEP enabled — which the protector's own anti-debug enables. |
| **Page size difference** | The `~273` count differs from Linux because Apple Silicon uses **16 KB host pages** vs Linux 4 KB — fewer nested frames fit. |

---

## Prior Art

A near-exact, documented-but-unfixed analog exists:

- **WineHQ Bug 45083** — a VMProtect-3.x 64-bit app (MetaTrader 5) runs fine on Linux Wine but faults on macOS Wine with the identical exception family: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." Status: **NEW**, never fixed publicly.
- **Bug 34254** — same terminal signature, different root cause.
- **vinegar #382** — identical `virtual_setup_exception stack overflow` kill for Roblox/Hyperion (another protector) in the same relocated range. Unfixed.
- **dawn issue #12** — "macOS is detected as Virtual Machine" — VMProtect detects Wine-on-macOS as a VM where Linux doesn't. Adjacent.

No public report shows the exact `0x6CD268` signature from `EndfieldBase.dll+0x4b02d0`, but the mechanism is corroborated on all sides.

---

## The Fix

### Implementation

The fix adds a `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c`. It decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past the instruction.

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

**Patch location:** `patches/x64/stage1-macos/` → `dlls/ntdll/unix/signal_x86_64.c`

### Result

| Metric | Before | After |
|---|---|---|
| `c000001d` (illegal instruction) | >23,000 | **0** |
| Fault at `0x6CD268` | Present | **0** |
| Stack overflow | Present | **0** |
| Protector execution | Crashed | **Runs** |
| ACE loading | Never reached | **Fully loads** (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys`) |

This achieves **exact parity with working Linux/dw-proton**. The game then proceeds to Stage 2, where it hits the `ntoskrnl.exe.KeAcquireGuardedMutex` abort fixed by dw-proton's em-backports.

---

## Verification

### Test environment

| Component | Version |
|---|---|
| Hardware | Apple M3, macOS 26.5.2 (arm64) |
| CrossOver | 26.3.0 (release) and 27.0 Preview |
| Wine arch | x86_64 (runs under Rosetta 2) |
| Bottle | `Arknights Endfield`, `ProductName` spoofed to `Windows 11 Pro` |

### Launcher path (milestone 1b)

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: the game process dies in the **identical** `EndfieldBase.dll` loop — same execute-fault at the constant address `0x6CD268` → collided unwind → stack overflow — and retried 4 times (4 stack overflows, 1092 `c0000005`, 261k log lines).

Confirmations:
- The launcher itself runs fine (full Qt5 / Qt5WebEngine / CEF stack).
- Only the **game child** crashes — matching CodeWeavers' "launcher frame renders, then the app is force-quit."
- Still no ACE module and no `ntoskrnl` unimplemented-function abort — confirming the direct-`Endfield.exe` failure was not a launch-method artifact.

---

## Related Documentation

| Document | Relevance |
|---|---|
| [13-working-solution.md](../project-information/13-working-solution.md) | The complete working solution: both Rosetta fixes, full patch set, deployment, and graphics lessons. |
| [10-milestone-1-results.md](../project-information/10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver — the observation everything was gated on. |
| [11-linux-vs-macos-comparison.md](../project-information/11-linux-vs-macos-comparison.md) | Linux vs macOS log comparison: why dw-proton patches were necessary-but-not-sufficient. |
| [02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix (Stage 2). |
| [04-building-crossover-wine.md](../project-information/04-building-crossover-wine.md) | Building CrossOver's Wine from source — required to apply and test the Stage 1 fix. |
| [05-swapping-into-crossover.md](../project-information/05-swapping-into-crossover.md) | Getting a custom Wine into CrossOver.app: code-signing, SIP, quarantine. |
| [patches/x64/stage1-macos/](../patches/x64/stage1-macos/) | The actual patch files for the Stage 1 protector fix. |
| [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) | Near-exact prior art: VMProtect exception recursion under Wine-on-macOS. |

---

## Troubleshooting

### Symptom: Game relaunches in a loop with no crash report

**Cause:** The protector's collided-unwind loop exhausts the stack, triggering `abort_thread(1)` and anti-tamper re-exec behavior.

**Fix:** Apply the `0F 1F` NOP-skip patch in `dlls/ntdll/unix/signal_x86_64.c` (see [patches/x64/stage1-macos/](../patches/x64/stage1-macos/)).

### Symptom: `unimplemented function ntoskrnl.exe.X, aborting`

**Cause:** This is a **Stage 2** issue, not Stage 1. The game has passed the protector but is missing ntoskrnl exports.

**Fix:** Apply the dw-proton em-backports for `ntoskrnl.exe` (see [02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md)).

### Symptom: `0x6CD268` still faults after patching

**Possible causes:**
1. The patched `ntdll.so` was not swapped into CrossOver correctly — verify `swap-into-crossover.sh` ran successfully.
2. You are launching the **stock** CrossOver instead of `CrossOver_Endfield_Patch.app`.
3. The bundle signature seal is broken — macOS kills binaries with exit 137. Re-seal with `codesign --force --sign - --preserve-metadata=entitlements`.

### Symptom: `cxcompatdb.so` fails to load → `80004005` DirectX device creation failure

**Cause:** The minimal Wine build's `ntdll.so` lacks the `@loader_path/../../../lib64` rpath needed by `cxcompatdb.so` (which depends on `libgnutls.30.dylib` in `lib64/`).

**Fix:** Add the rpath and re-sign:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

This step is automated in `scripts/swap-into-crossover.sh`.

---

## Technical Deep Dive: The `handle_cet_nop` Context

CrossOver's existing `handle_cet_nop` handles `0F 1E` (RDSSP) NOPs:

```c
// Existing code (simplified)
switch (opcode_byte) {
    case 0x1E: // RDSSP / CET NOP
        // Skip the instruction
        break;
    // case 0x1F was MISSING
}
```text

The fix extends this to `0F 1F` multi-byte NOPs. Decoding the length requires reading the
