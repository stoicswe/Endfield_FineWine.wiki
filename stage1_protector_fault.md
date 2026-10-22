# Stage 1 Protector Fault — Endfield_FineWine Wiki

## Overview

This page documents the investigation, root cause analysis, and resolution of the **Stage 1 Protector Fault** that previously prevented Arknights: Endfield from launching on Apple Silicon macOS under CrossOver Wine. The fault was caused by Rosetta 2's handling of specific x86_64 instructions under ARM64 translation, which caused VMProtect/TenProtect's "tpshell" protector in `EndfieldBase.dll` to trigger an infinite exception loop.

**Status:** ✅ **Solved** — The game now reaches the login screen on macOS. See [13-working-solution.md](project-information/13-working-solution.md) for the complete working solution.

**Last updated:** 2026-09-23

---

## 1. Problem Description

### 1.1 Symptoms

When attempting to launch Arknights: Endfield through CrossOver on macOS, the game would fail early in the startup sequence with the following signature:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```bash

The process would loop **273×** `c0000005` execute-faults before hitting a stack overflow and relaunching. No ACE (Anti-Cheat Expert) modules would ever load — the failure occurred *before* ACE bootstrap.

### 1.2 Context

- **Platform:** Apple Silicon Mac (M-series) running macOS 26.5+/27.0
- **Wine:** CrossOver 26.3 (Wine 11.0) under Rosetta 2 translation
- **Protector:** VMProtect/TenProtect "tpshell" runtime in `EndfieldBase.dll` (35 MB image, 27 MB `.tvm0` VM section)
- **Expected behavior on Linux:** The same protector runs fine under dw-proton (Dawn Winery Proton fork)

---

## 2. Investigation Process

### 2.1 Capture Setup

The failure signature was captured using `scripts/01-capture-failure.sh` on an M3 Mac running macOS 26.5.2 with CrossOver 26.3.0:

```bash

# Launch through the Gryphline launcher path

<CrossOver wine> --bottle "Arknights Endfield" --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-launch.log

# Also monitor macOS process side

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info
```html

### 2.2 Key Observations

| Observation | Significance |
|---|---|
| Failure occurs **before** ACE loads | The blocker is user-space-fixable, not a kernel wall |
| Execute-fault at **constant address `0x6CD268`** | Not derived from `EndfieldBase.dll` runtime base (which changes per run) |
| **Collided unwind loop** — `RtlUnwindEx` re-enters handler repeatedly | Wine's unwind code faithfully resumes an unwind whose handler re-faults |
| **273 iterations** until stack overflow | Fewer frames fit in Apple Silicon's 16 KB host pages vs Linux 4 KB |
| No `unimplemented function` abort emitted | Unlike GE-Proton Linux failures, this is not a missing-export issue |

### 2.3 Ruling Out Alternatives

- **Not a missing `ntoskrnl.exe` export:** The failure happens *before* any ntoskrnl calls are made
- **Not ACE-related:** ACE modules never load; the loop is in `EndfieldBase.dll` alone
- **Not a one-off:** WineHQ Bug 45083 reports the *identical* exception family for MetaTrader 5 on macOS Wine — a known class of problem

---

## 3. Root Cause Analysis

### 3.1 The Exception Sequence

1. `EndfieldBase.dll`'s VM protector triggers an **execute-fault** at constant address `0x6CD268`
2. Under **Linux** Wine: the fault is handled correctly, control proceeds to ACE init
3. Under **macOS Wine (Rosetta 2)**: the fault re-enters Wine's SEH handler repeatedly → collided unwind → stack overflow

### 3.2 The Two Rosetta 2 Bugs Discovered

#### Bug 1: Rosetta faults on a plain multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits `0F 1F` NOPs pervasively (23,227 fired in one launch). Under standard x86 hardware, these are valid no-ops. Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, triggering Wine's SEH exception handling and the recursive fault loop.
- **Instruction captured:** `0f 1f c1 = nop ecx` (multi-byte NOP, group `0F 1F /0`)
- **Wine's existing hack:** `handle_cet_nop` had a case for `0F 1E` (RDSSP) NOPs but **no case for `0F 1F`**

**Fix:** When an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and advance `RIP` past the instruction.

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov cr3`)

- **Problem:** ACE's kernel driver (`ACE-BASE.sys`) reads `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues.
- **Under Rosetta 2:** executing `mov rbx, cr3` generates an **invalid opcode** fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### 3.3 Why This Matters Generally

These are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect-protected game. They correlate with WineHQ Bug 45083, which has stood unfixed for years. The fixes belong upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## 4. The Fixes Applied

### 4.1 Patch Files

The two fixes were applied to `dlls/ntdll/unix/signal_x86_64.c` in the CrossOver Wine source tree:

| File | Purpose |
|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | Both Rosetta fixes: `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton int3-stub `KiUser*Dispatcher` spoof (stage 2) |
| `dlls/ntdll/unix/sync.c` | `NtDelayExecution` QPC reimplementation (stage 2) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec}` | 17 `ntoskrnl.exe` em-backports (stage 2) |

### 4.2 Patch: `0F 1F` NOP Skip

Added a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length and advances `RIP` past it:

```c
/* New case for 0F 1F multi-byte NOP handling */
case 0x1F:
    /* Decode instruction length: modrm byte, optional SIB byte, displacement */
    /* For 0F 1F /0 (nop ecx), modrm = 00 00, no SIB, no displacement → 2 bytes */
    /* General case: read modrm, determine if SIB needed, compute effective length */
    rip += decode_no_length;  /* Advance past the NOP */
    break;
```text

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. The protector runs, and ACE fully loads.

### 4.3 Patch: Privileged Instruction Handling

Modified `segv_handler` to check for privileged instructions before defaulting to illegal-instruction:

```c
/* Before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
} else {
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```python

**Result:** ACE's anti-VM check passes completely; `driver error 13` no longer occurs.

### 4.4 Deployment

The patched Wine was built, modules swapped into CrossOver via `scripts/swap-into-crossover.sh`, and the bundle re-signed with ad-hoc signature. The complete deployment pipeline is documented in [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) and [13-working-solution.md](project-information/13-working-solution.md).

---

## 5. Verification

### 5.1 Successful Launch

After the patches were applied and deployed to `CrossOver_Endfield_Patch.app`, Endfield was launched successfully:

```bash
✅ VMProtect/TenProtect "tpshell" protector (EndfieldBase.dll) — passes
✅ ACE anti-cheat fully passes — ACE-Base64.dll, ACE-Service64.exe, kernel driver ACE-BASE.sys
✅ Unity engine (unityplayer.dll, GameAssembly.dll) loads and initializes
✅ Graphics via Apple D3DMetal — using d3dmetal as the graphics backend
✅ Login screen renders — game is playable to account login
```bash

### 5.2 Residual Note

One non-fatal residual exists: an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (the dw-proton maintainer noted this abort "isn't really related" to the blocker). The game reaches login regardless. A trivial stub clean-up is a follow-up.

---

## 6. Related Documentation

| Document | Topic |
|---|---|
| [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) | Original investigation record (superseded by this wiki page) |
| [13-working-solution.md](project-information/13-working-solution.md) | Complete working solution — all patches, deployment, and lessons learned |
| [10-milestone-1-results.md](project-information/10-milestone-1-results.md) | Milestone 1 capture of the real failure signature |
| [11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) | Linux vs macOS failure comparison |
| [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) | dw-proton ACE patch inventory (stage 2) |
| [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Windows/OS spoofing levers |
| [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md) | Risk register and contradictions between sources |
| [09-implementation-roadmap.md](project-information/09-implementation-roadmap.md) | De-risking milestone plan |
| [references.md](project-information/references.md) | Consolidated source list |

---

## 7. Troubleshooting

### 7.1 If the Game Still Fails at Stage 1

**Symptom:** Game still loops at `0x6CD268` / stack overflow after patches.

**Checks:**

1. **Verify patches are applied:** Confirm `git apply` succeeded on `dlls/ntdll/unix/signal_x86_64.c`:
   ```bash
   git diff dlls/ntdll/unix/signal_x86_64.c | head -50
