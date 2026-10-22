# Stage 1: Protector Fault Investigation

> **Status: ✅ SOLVED** — The VMProtect/TenProtect (`EndfieldBase.dll`) exception loop was fixed by adding a multi-byte NOP (`0F 1F`) skip in Wine's x86_64 signal handler. This document preserves the full investigation record.

---

## Overview

Arknights: Endfield uses **Tencent's TenProtect "tpshell"** (a VMProtect-based anti-tamper layer) in `EndfieldBase.dll`. On macOS under CrossOver (x86_64 Wine translated by Rosetta 2), this protector triggered an **infinite SEH collided-unwind loop** that exhausted the stack and crashed the game before the ACE anti-cheat even loaded.

**Root cause:** Rosetta 2 incorrectly raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION` → `EXCEPTION_ILLEGAL_INSTRUCTION`) on valid multi-byte `0F 1F` NOP instructions emitted pervasively by VMProtect. Wine's existing `handle_cet_nop` only handled `0F 1E` (CET/RDSSP) NOPs, so `0F 1F` fell through to the default illegal-instruction path.

**Fix:** Decode the `0F 1F` instruction length (modrm + optional SIB + displacement) and advance `RIP` past it in `dlls/ntdll/unix/signal_x86_64.c`. A NOP has zero side effects, so skipping it is semantically exact.

---

## The Failure Signature

### Observed on Stock CrossOver 26.3 / 27 Preview (M3, macOS 26.5)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault (DEP)
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```bash

### Key Characteristics

| Aspect | Detail |
|--------|--------|
| **Faulting module** | `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") |
| **Fault address** | Constant `0x6CD268` (unmapped, not relative to module base) |
| **Exception code** | `c0000005` with `info[0]=8` → execute/DEP fault |
| **Loop mechanism** | Protector's SEH handler at `+0x4b02d0` jumps to `0x6CD268` → faults → Wine's `unwind_exception_handler` detects collided unwind → resumes unwind → handler re-invoked → repeat |
| **Iterations** | ~273 before guard page hit → `virtual_setup_exception stack overflow` |
| **ACE modules loaded** | **None** — failure precedes ACE entirely |
| **macOS crash report** | Not generated (handled-exception loop, not unhandled crash) |

---

## Root Cause Analysis

### 1. The Instruction That Triggered It

Instrumentation in `segv_handler` captured the faulting bytes:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.**

### 2. Why Wine Didn't Handle It

Wine's `signal_x86_64.c` has a CrossOver-specific hack `handle_cet_nop` that skips `0F 1E` (CET `RDSSP`/`ENDBR`) NOPs which Rosetta also mis-faults. **It had no case for `0F 1F`.**

```c
// Existing code (simplified)
static BOOL handle_cet_nop(THREAD *thread, CONTEXT *context) {
    BYTE *rip = (BYTE *)context->Rip;
    if (rip[0] == 0x0F && rip[1] == 0x1E) {   // CET NOPs only
        context->Rip += 2;  // or decode length
        return TRUE;
    }
    return FALSE;
}
```html

VMProtect emits `0F 1F` multi-byte NOPs by the **hundreds of thousands** (23,227 observed in one launch). Each one Rosetta rejected → SEH handler → collided unwind → stack overflow.

### 3. Why the Constant Address `0x6CD268`?

The protector's SEH handler (at `EndfieldBase.dll+0x4b02d0`) computes a recovery address from the faulting context. Because the NOP fault was mis-classified as `EXCEPTION_ILLEGAL_INSTRUCTION` instead of being silently skipped, the handler derived a **wrong constant target** (`0x6CD268`) that is unmapped on macOS/Wine. On Linux the same protector runs fine because the NOP doesn't fault.

---

## The Fix

### Patch: `patches/stage1-macos/0001-ntdll-Add-0F-1F-multi-byte-NOP-skip.patch`

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Function:** `handle_cet_nop` (renamed/extended to `handle_rosetta_nop`)

```c
static BOOL handle_rosetta_nop(THREAD *thread, CONTEXT *context) {
    BYTE *rip = (BYTE *)context->Rip;
    
    // Existing CET NOP handling (0F 1E)
    if (rip[0] == 0x0F && rip[1] == 0x1E) {
        context->Rip += 2;  // CET NOPs are 2 bytes
        return TRUE;
    }
    
    // NEW: Multi-byte NOP (0F 1F /0) — VMProtect/TenProtect emits these pervasively
    if (rip[0] == 0x0F && rip[1] == 0x1F) {
        // Decode ModR/M + optional SIB + displacement to get instruction length
        UINT modrm = rip[2];
        UINT mod = modrm >> 6;
        UINT rm  = modrm & 7;
        UINT len = 3;  // 0F 1F + ModR/M
        
        if (mod != 3) {  // Memory operand → may have SIB + displacement
            if (rm == 4) {  // SIB present
                len++;      // SIB byte
                UINT sib = rip[3];
                UINT base = sib & 7;
                if (mod == 0 && base == 5) len += 4;  // disp32
                else if (mod == 1) len += 1;          // disp8
                else if (mod == 2) len += 4;          // disp32
            } else {
                if (mod == 0 && rm == 5) len += 4;    // disp32 (RIP-relative)
                else if (mod == 1) len += 1;          // disp8
                else if (mod == 2) len += 4;          // disp32
            }
        }
        context->Rip += len;
        return TRUE;
    }
    return FALSE;
}
```html

**Called from `segv_handler` before the default `EXCEPTION_ILLEGAL_INSTRUCTION` path:**

```c
case EXC_BAD_INSTRUCTION:
    if (handle_rosetta_nop(thread, context)) {
        return EXCEPTION_CONTINUE_EXECUTION;
    }
    // ... existing CET/xgetbv handling ...
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
    break;
```text

### Result

| Metric | Before Fix | After Fix |
|--------|------------|-----------|
| `c000001d` (illegal instruction) faults | 23,227/launch | **0** |
| `0x6CD268` execute faults | 273 → stack overflow | **0** |
| Protector execution | ❌ Loops & crashes | ✅ Runs to completion |
| ACE driver (`ACE-BASE.sys`) | Never loads | ✅ Loads & registers `\\Device\\ACE-BASE` |
| Game state | Stuck at protector | **Reaches ACE init (Stage 2)** |

---

## Prior Art & Corroboration

### WineHQ Bug 45083 — Near-Exact Analog

- **Title:** VMProtect 3.x 64-bit app (MetaTrader 5) runs on Linux Wine but faults on macOS Wine with recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow"
- **Status:** NEW, empty "Fixed by" field
- **Analyst conclusion:** *"incompatibility of the software protection scheme with Wine on macOS"*
- **Significance:** Confirms this is a **known class** of VMProtect exception-recursion bugs on Wine/macOS, genuinely macOS-specific, and **never solved publicly** until this fix.

### Other Related Reports

| Reference | Relevance |
|-----------|-----------|
| **Bug 34254** | Same terminal signature (stack overflow in `virtual_setup_exception`), different root cause (generic C++ EH) |
| **vinegar #382** | Identical `virtual_setup_exception stack overflow … 0x6ffff…` kill for Roblox/Hyperion protector in same relocated range |
| **dawn issue #12** | "macOS is detected as Virtual Machine" — VMProtect detects Wine-on-macOS as VM via CPUID/hypervisor-bit handling by Rosetta |

---

## Investigation Timeline & Experiments

### Superseded Hypotheses (Kept for Record)

<details>
<summary><strong>AVX-512 / <code>emulate_xgetbv</code> Hypothesis (WRONG)</strong></summary>

Early reasoning suspected `emulate_xgetbv` over-advertising AVX-512 (`0xE7`) on macOS 15+, leading the protector to execute an AVX-512 instruction Rosetta rejects. **Disproved by instruction-byte capture** — the faulting instruction was `0F 1F C1` (NOP), not AVX-512.
</details>

### Decisive Experiments

| Experiment | Purpose | Outcome |
|------------|---------|---------|
| **E1: `+relay` trace** | Confirm whether tpshell calls `GetProcAddress("KiUserApcDispatcher")` | Not needed — root cause found via instruction capture |
| **E2: Build + apply NOP skip** | Test the fix | ✅ **Protector runs, ACE loads** — stage 1 cleared |
| **E3: Memory layout (if E2 failed)** | Map `0x6CD268` as valid | Not needed |
| **E4: DEP/ProcessExecuteFlags** | Downgrade execute fault to read fault | Not needed |
| **E5: Rosetta synthesized fields** | Compare `ERROR_sig`/`EFlags.TF` to Windows | Not needed |

---

## Technical Deep Dive

### Why This Is a Rosetta 2 Bug

| Layer | Behavior |
|-------|----------|
| **Real x86_64 hardware** | `0F 1F /0` = valid multi-byte NOP, zero side effects, no fault |
| **Linux KVM / Wine** | Executes natively, no fault |
| **Rosetta 2 (macOS)** | **Incorrectly raises `EXC_BAD_INSTRUCTION`** on some `0F 1F` forms |

This is a **Rosetta 2 translation bug** — the instruction is architecturally valid. Wine must work around it because Rosetta 2 is the execution environment.

### Why the Collided Unwind Loop Occurs

1. Protector deliberately triggers faults for obfuscation/control-flow
2. Its SEH handler expects specific exception codes (`EXCEPTION_PRIV_INSTRUCTION` for privileged probes, or silent NOP skip)
3. Rosetta delivers `EXCEPTION_ILLEGAL_INSTRUCTION` for `0F 1F`
4. Handler computes wrong recovery address (`0x6CD268`) → jumps there
5. `0x6CD268` is unmapped → `EXCEPTION_ACCESS_VIOLATION` (execute fault, `info[0]=8`)
6. Fault occurs **inside** the SEH handler → Wine's `unwind_exception_handler` detects **collided unwind**
7. Wine correctly **resumes the original unwind** (Windows-faithful behavior)
8. Resumed unwind re-invokes the same handler → re-jumps to `0x6CD268` → infinite loop
9. Each iteration nests a new exception frame → ~273 iterations → guard page → stack overflow

**Wine's unwind logic is correct** — the bug is the mis-classified NOP fault that starts the chain.

### DEP / `ProcessExecuteFlags` Interaction

The execute fault (`info[0]=8`) survives only because the protector enables DEP via `NtQueryInformationProcess(ProcessExecuteFlags)`. Wine's `segv_handler` downgrades execute faults to read faults **unless** DEP is reported enabled. The protector's own anti-debug probe enables it, so the execute fault propagates to SEH instead of being downgraded.

---

## Deployment

The fix is part of the **stage1-macos** patch set applied during the Wine build:

```bash

# In build-wine.sh flow:

./scripts/build-wine.sh apply   # Applies stage1-macos/ patches via git apply
./scripts/build-wine.sh build   # Compiles patched ntdll.so
./scripts/swap-into-crossover.sh  # Deploys ntdll.so into CrossOver_Endfield_Patch.app
```text

The patched module deployed:
- `lib/wine/x86_64-unix/ntdll.so` — contains both Rosetta fixes (NOP skip + `mov cr3` classification)

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [13-working-solution.md](13-working-solution.md) | Complete working solution overview (both Rosetta fixes + dw-proton patches) |
| [10-milestone-1-results.md](10-milestone-1-results.md) | Original failure capture on stock CrossOver |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Why Linux passes stage 1 but macOS fails |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Stage 2: dw-proton ACE patches (applied after stage 1 clears) |
| [patches/stage1-macos/](../patches/stage1-macos/) | The actual patch files |
| [scripts/build-wine.sh](../scripts/build-wine.sh) | Build script that applies patches |

---

## Upstreaming Note

Both Rosetta fixes (NOP skip + `mov cr3` classification) are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title. They should be reported to **CodeWeavers** with **WineHQ Bug 45083** as reference.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
|---------|--------------|------------|
| Game still crashes at `0x6CD268` | Patched `ntdll.so`
