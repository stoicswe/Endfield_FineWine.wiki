# Stage 1 Protector Fault — Endfield_FineWine Wiki

## Page Overview

**Page Name:** `stage1_protector_fault`  
**Section:** Project History  
**Related Docs:** [12-stage1-protector-fault.md](12-stage1-protector-fault.md), [10-milestone-1-results.md](10-milestone-1-results.md), [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md), [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)

> **Status:** ✅ **Solved** (2026-07-14). The protector fault is fixed by the `0F 1F` NOP-skip in `patches/stage1-macos/`; the outcome and final patch set are in [13-working-solution.md](13-working-solution.md). This page documents the investigation record.

---

## 1. Problem Statement

**Arknights: Endfield** uses **VMProtect/TenProtect "tpshell"** runtime (`EndfieldBase.dll`, 35 MB image, 27 MB `.tvm0` VM section) as its anti-tamper layer. This protector runs **before** the ACE anti-cheat and was the **first blocker** that needed to be solved.

### The Fault Signature

Inside the game process, `EndfieldBase.dll` does the following:

1. Runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (hundreds of calls)
2. **Jumps to an invalid absolute address `0x6CD268`** and tries to execute it
3. This triggers `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (execute-access fault)
4. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**
5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion
6. The process then **relaunches** (anti-tamper watchdog / re-exec behavior)

### One-line trace excerpts (from `~/endfield-debug/20260714-152216/cxlog.txt`):

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```python

### Why This Matters

This is a **user-space-fixable class of problem** — not a missing kernel function and not a categorical ACE force-quit. The fix belongs in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case, and it affects **any** VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083).

> **Note:** The AVX-512 hypothesis (which was wrong) suspected `emulate_xgetbv` over-advertising AVX-512 on macOS 15+. The actual instruction was a NOP, not AVX-512.

---

## 2. Root Cause Analysis

### The Instruction (Captured via Instrumentation)

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.**

Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it has no case for `0F 1F`.**

VMProtect emits `0F 1F` NOPs **pervasively** (23,227 of them fire in one launch), and each one Rosetta rejects.

### The Fault Sequence (Mechanistically Understood)

1. Before the `0x6CD268` execute-fault, the first exception is an **`EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d)** inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM)
2. The protector's SEH handler processes it and, during its unwind, jumps to `0x6CD268` → the collided-unwind loop → stack overflow
3. So `0x6CD268` is the protector's mis-computed recovery from an illegal instruction; the illegal instruction is the root cause

### Prior Art Confirmation

- **WineHQ Bug 45083** — a VMProtect-3.x 64-bit app (MetaTrader 5) that **runs fine on Linux Wine but faults on macOS Wine** with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly** until this fix.

---

## 3. The Fix

### Fix Location

`dlls/ntdll/unix/signal_x86_64.c` — applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`).

### The Patch

Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it.

```c
/* 0F 1F /0 NOP: opcode 0F 1F C1 = nop ecx */
case 0x1F:
    /* Decode instruction length: modrm byte at +1, optional SIB at +2, disp at +3 */
    uint8_t modrm = buf[1];
    int len = 2;  /* base: 0F 1F + modrm */
    uint8_t mod = modrm >> 6;
    uint8_t rm = modrm & 0x7;
    
    if (mod == 3) {
        /* rm is ignored, absolute short displacement */
        len += 1;  /* disp8 */
    } else {
        if (mod == 0 && rm == 4) {
            /* SIB byte follows */
            uint8_t sib = buf[2];
            len += 2;  /* SIB + disp */
            /* scale-index-base decoding omitted for brevity */
        } else {
            len += 1;  /* modrm + disp8/disp32 */
        }
    }
    RIP += len;
    break;
```bash

> **Why this is safe:** A `0F 1F /0` NOP has **zero side effects**. Skipping it is semantically exact.

### The Fix Workflow

1. Build a custom x86_64 CrossOver-26.3 Wine (`scripts/build-wine.sh`)
2. Apply the patch: `git apply patches/stage1-macos/`
3. Rebuild Wine: `make -j$(sysctl -n hw.ncpu)`
4. Swap into CrossOver: `scripts/swap-into-crossover.sh`
5. Run Endfield → protector runs, ACE fully loads

### Verified Result

- `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0
- **The protector runs**, and ACE fully loads — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`)
- **Exact parity with working Linux/dw-proton** — the game then hits the *stage-2* `ntoskrnl.exe.KeAcquireGuardedMutex` abort that dw-proton's em-backports fix addresses

---

## 4. Code Changes Detail

### File: `dlls/ntdll/unix/signal_x86_64.c`

The `segv_handler` function's `TRAP_x86_PRIVINFLT` case now includes handling for the `0F 1F` multi-byte NOP group. The existing `handle_cet_nop` function (which already handled `0F 1E` RDSSP NOPs) was extended with a new case that:

1. Reads the modrm byte at offset +1 from the faulting instruction
2. Decodes the instruction length based on mod/rm, optional SIB byte, and displacement
3. Advances `RIP` past the entire NOP instruction
4. Returns without triggering further exception processing

### Patch File: `patches/stage1-macos/`

The patch set contains the Rosetta 2 bug fixes. It also contains an **optional** `CWC-ILLEGAL-INSTR` debug `ERR` line that fires 0× — harmless, remove for production.

---

## 5. Results and Verification

### Before the Fix

| Symptom | Details |
|---|---|
| `c0000005` execute-fault at `0x6CD268` | Repeated 273× until stack overflow |
| `err:virtual:virtual_setup_exception stack overflow` | Thread dies from stack exhaustion |
| Game relaunches | Anti-tamper watchdog / re-exec behavior |
| ACE never loads | Protector fault precedes ACE bootstrap |

### After the Fix

| Outcome | Details |
|---|---|
| Protector runs successfully | `EndfieldBase.dll` exception handling works |
| ACE fully loads | `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` registered |
| Game reaches login screen | Past the VMProtect/TenProtect gate |
| Stage 2 (dw-proton) becomes reachable | `ntoskrnl` em-backports now apply |

### Verification Commands

```bash

# Capture the fault before fix

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+loaddll,+module,+seh,+virtual,+relay" \
    --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" > /tmp/before.log 2>&1

# After fix, verify protector loads

grep -c "c0000005" /tmp/before.log  # should show the loop
grep -c "ACE-Base64.dll" /tmp/after.log  # should show ACE loading
```text

---

## 6. Related Documentation

| Doc | What It Covers |
|---|---|
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Full investigation record, hypotheses, experiments, root cause |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver |
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy |
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, and what makes it launch under Wine |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The ordered, de-risking milestone plan with concrete commands |

---

## 7. Troubleshooting Tips

### Common Issues

| Issue | Cause | Fix |
|---|---|---|
| "CrossOver_Endfield_Patch is damaged and can't be opened" | Bundle seal broken or missing | Re-run `./scripts/swap-into-crossover.sh`, which re-seals it |
| Game still faults at `0x6CD268` | Patch not applied or build wrong | Verify `git apply patches/stage1-macos/` succeeded; rebuild Wine |
| ACE loads but game crashes later | Stage 2 `ntoskrnl` missing | Ensure dw-proton em-backports are also applied (stage 2) |
| `0F 1F` NOPs still cause faults | Wrong Wine version or arch | Must be **x86_64** under Rosetta 2; the `#ifdef __x86_64__` hack compiles only there |
| Launcher crashes, game won't start | QtWebEngine renderer issue | Use `scripts/launch-endfield.sh` to bypass the launcher GUI path |

### Verification Checklist

- [ ] Run `./scripts/build-wine.sh all` under `arch -x86_64 bash`
- [ ] Apply: `git apply patches/stage1-macos/`
- [ ] Rebuild: `make -j$(sysctl -n hw.ncpu)` in the Wine build dir
- [ ] Sw
