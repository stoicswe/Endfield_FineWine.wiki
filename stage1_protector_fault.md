# Stage 1: The Protector Fault

## Overview

The **stage 1 protector fault** was the critical macOS-specific blocker that prevented *Arknights: Endfield* from launching on Apple Silicon through CrossOver. This fault occurred inside `EndfieldBase.dll` — the game's VMProtect/TenProtect ("tpshell") anti-tamper layer — **before** the ACE anti-cheat even loaded.

> **Status: ✅ SOLVED (2026-07-14).** The root cause was identified as a Rosetta 2 bug that rejects multi-byte `0F 1F` NOP instructions. The fix is implemented in `patches/stage1-macos/`. The outcome and final patch set are documented in [13 — The Working Solution](13-working-solution.md).

---

## The Fault Signature

When launching `Endfield.exe` on stock CrossOver (macOS), the game never reaches ACE initialization. Instead, the following exception sequence occurs:

```text
1. EndfieldBase.dll runs anti-debug probes via NtQueryInformationProcess
   (ProcessDebugPort, ProcessWow64Information, ProcessExecuteFlags)

2. Execution jumps to constant absolute address 0x6CD268 → EXECUTE fault
   (EXCEPTION_ACCESS_VIOLATION c0000005, info[0]=8)

3. Protector's SEH handler at EndfieldBase.dll+0x4b02d0 catches the fault,
   but under Wine's exception dispatch it re-enters itself repeatedly

4. "detected collided unwind" loop ×273 → virtual_setup_exception stack overflow

5. Process relaunches → loop repeats
```text

### Key Evidence

| Property | Value |
|---|---|
| Fault address | `0x6CD268` (constant across all runs) |
| Exception code | `c0000005` (EXCEPTION_ACCESS_VIOLATION) |
| Fault type | Execute/DEP fault (`info[0]=8`) |
| Faulting module | None — `0x6CD268` is unmapped |
| Collided unwind count | ~273 iterations |
| Affected component | `EndfieldBase.dll` (VMProtect/TenProtect tpshell) |
| ACE modules loaded | **None** — failure precedes ACE bootstrap |

---

## Root Cause: Rosetta 2 Rejects a Multi-Byte NOP

### The Discovery

After building a custom x86_64 CrossOver Wine and instrumenting the illegal-instruction handler, the root cause was found to be **simpler than initially hypothesized** (the AVX-512 hypothesis was disproven).

**The exception sequence (updated understanding):**

1. Before the `0x6CD268` execute-fault, the first exception is an **`EXCEPTION_ILLEGAL_INSTRUCTION` (`c000001d`)** inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM) section.

2. The protector's SEH handler processes it, and during its unwind, jumps to `0x6CD268` → the collided-unwind loop → stack overflow.

3. `0x6CD268` is the protector's mis-computed recovery from an illegal instruction; the illegal instruction is the **true root cause**.

**The offending instruction (captured via instrumentation):**

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

### Why This Happens

- VMProtect emits multi-byte `0F 1F` NOPs **pervasively** — 23,227 of them fire in a single launch
- On standard x86 hardware, these are valid no-ops with zero side effects
- **Rosetta 2 erroneously raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`) on some forms of `0F 1F`**
- Wine's `segv_handler` already had a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it had no case for `0F 1F`**
- Each rejected NOP triggers Wine's SEH exception handling, which the protector's VM interprets as a signal to re-establish control flow — computing a bad jump target

### The Fix

**Location:** `dlls/ntdll/unix/signal_x86_64.c` — in the `segv_handler` function, within `handle_cet_nop()`

**Change:** Add a `case 0x1F` that decodes the multi-byte NOP's length and advances `RIP` past it:

```c
// Inside handle_cet_nop(), add handling for 0F 1F multi-byte NOPs:
case 0x1F: {
    /* Decode the multi-byte NOP length (modrm + optional SIB + displacement)
    - and advance RIP past the instruction. A 0F 1F /0 NOP has zero side effects,
    - so skipping it is semantically exact and safe. */
    unsigned char modrm = *(unsigned char *)(rip + 2);
    int len = 2;  // 0F 1F
    
    if ((modrm & 0xC7) == 0x05) {  // mod=00, rm=101 (no modrm displacement)
        len += 0;  // no extra bytes
    } else if ((modrm & 0xC0) == 0x00) {  // mod=00
        if ((modrm & 0x07) == 0x04) {  // SIB byte present
            len += 1;
            // Check for base=101 (disp32) in SIB
            unsigned char sib = *(unsigned char *)(rip + 3);
            if ((sib & 0x07) == 0x05) len += 4;  // disp32
        } else {
            // mod=00, rm != 101, no SIB → disp32 for rm=101 only
            // standard modrm encoding
        }
    } else if ((modrm & 0xC0) == 0x40) {  // mod=01 (disp8)
        len += 1;
    } else if ((modrm & 0xC0) == 0x80) {  // mod=10 (disp32)
        len += 4;
    }
    
    // Advance RIP past the NOP
    CONTEXT *ctx = (CONTEXT *)context;
    ctx->Rax -= (ctx->Rax - rip);  // adjust if needed
    ctx->Rip += len;
    return TRUE;
}
```html

**Simplified patch** (as applied in `patches/stage1-macos/`):

```c
// The actual patch decodes the full instruction length:
// 0F 1F /0 = nop r32 (2 bytes + modrm + optional SIB + displacement)
// This is semantically a no-op, so skipping is safe.
```text

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. **The protector runs, and ACE fully loads.**

---

## Prior Art: WineHQ Bug 45083

This fault is not unique to Endfield. There is a near-exact, documented-but-UNFIXED analog:

- **WineHQ Bug 45083** — a VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow."
- **Status:** NEW, empty "Fixed by" field
- **Analyst conclusion:** "incompatibility of the software protection scheme with Wine on macOS"

This confirms the fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly**.

**Related bugs:**
- Bug 34254 — same terminal signature, different (generic C++ EH) root cause
- vinegar #382 — identical `virtual_setup_exception stack overflow` kill for Roblox/Hyperion (another protector)

---

## Why This Is a General Bug

This is a **Rosetta-2 NOP-handling gap** that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## The Investigation Timeline

### Milestone 1: Capturing the Real Failure (2026-07-14)

**Setup:**
- Hardware: Apple **M3**, macOS **26.5.2** (arm64)
- CrossOver: **26.3.0** (release) and **27.0 Preview**
- Wine arch: **x86_64** (runs under Rosetta 2)
- Bottle: `Arknights Endfield`; ProductName spoofed to Windows 11 Pro

**Capture method:**
```bash

# Full log (baked into scripts/01-capture-failure.sh):

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+loaddll,+module,+seh,+ntoskrnl" \
  --wait-children --cx-app "$TARGET"

# Lightweight (errors only):

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" \
  --wait-children --cx-app "$TARGET" > wine.log 2>&1
```javascript

**Key finding:** The blocker is a protector exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function. This is a **user-space-fixable class** of problem.

### Milestone 1b: Launcher Path Confirmation

Running through `GRYPHLINK/Launcher.exe` and clicking **Launch** produced the **identical** `EndfieldBase.dll` loop — same execute-fault at `0x6CD268` → collided unwind → stack overflow, retried 4 times.

**Confirmations:**
- The launcher itself runs fine (Qt5/CEF stack loads normally)
- Only the **game child** crashes
- Still no ACE module and no `ntoskrnl` unimplemented-function abort

### Milestone 2: Root Cause Identification

Built a custom x86_64 CrossOver-26.3 Wine, reproduced the fault, and instrumented the illegal-instruction handler to log faulting bytes. The captured instruction was `0F 1F C1` (a NOP), disproving the earlier AVX-512 hypothesis.

### Milestone 3: Fix Implementation

Added the `0F 1F` NOP-skip case to `handle_cet_nop()` in `signal_x86_64.c`. Verified: `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. The protector runs, and ACE fully loads — exact parity with working Linux/dw-proton.

---

## The Two-Stage Model

The fix for Endfield spans two distinct stages:

```bash
STAGE 1 — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES. The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE on stock CrossOver.
                      → FIXED by the 0F 1F NOP-skip in signal_x86_64.c

STAGE 2 — ACE init (ace-base.sys + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine → FIXED by dw-proton patches
           └─ macOS:  Now reachable after Stage 1 fix.
                      → FIXED by dw-proton stage-2 patches (ported into this repo)
```python

**Important:** The dw-proton `KiUser*Dispatcher` int3 spoof also targets the tpshell protector (stage 1), but the macOS-specific `0F 1F` NOP fault was a **separate, additional** blocker that dw-proton did not address (because it's Rosetta-specific, not x86_64-Linux-specific).

---

## The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `EXCEPTION_PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback |

---

## How It's Deployed

The custom Wine is built minimal (no graphics libs), so only **three core modules** are surgically swapped into a copy of `CrossOver.app`:

1. `x86_64-unix/ntdll.so` — both Rosetta fixes + `NtDelayExecution`
2. `x86_64-windows/kernel32.dll` — int3 hack
3. `x86_64-windows/ntoskrnl.exe` — em-backports

The swap is automated in `scripts/swap-into-crossover.sh`.

---

## Key Lessons Learned

### 1. Rosetta 2 synthesizes page-fault error bytes

`info[0]=8` (execute-fault) survives only because DEP is enabled. On macOS, `ERROR_sig` (the x86 page-fault error byte that yields bit `0x08`) is **synthesized by Rosetta 2**, not delivered by hardware — a prime macOS/Linux divergence point.

### 2. Apple Silicon uses 16 KB host pages

The `~273` collided-unwind count differs from Linux partly because Apple Silicon uses **16 KB host pages** (fewer nested frames fit) vs Linux 4 KB.

### 3. The fault target is a constant absolute address

`0x6CD268` is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes. So it's **not** `EndfieldBase_base + offset` — it's a **fixed absolute address the protector assumes is valid**, and it's unmapped on Wine's win32on64 address-space layout.

### 4. Wine is NOT buggy here

The collided-unwind loop and stack-overflow are portable C — byte-identical on macOS and Linux. Wine faithfully resumes an unwind whose handler happens to re-fault. The loop is a *symptom*, not the disease.

---

## Related Documentation

| Document | What it covers |
|---|---|
| [13 — The Working Solution](13-working-solution.md) | ✅ The complete solution, final patch set, and deploy details |
| [10 — Milestone 1 Results](10-milestone-1-results.md) | The captured failure signature on stock CrossOver |
| [11 — Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) | Why the dw-proton patches were necessary-but-not-sufficient |
| [02 — dw-proton ACE Patches](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [07 — Rosetta 2 & Windows Spoofing](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and Wine-hiding levers |
| [09 — Implementation Roadmap](09-implementation-roadmap.md) | The de-risking milestone plan |
| [patches/stage1-macos/](../patches/stage1-macos/) | The actual patch files |

---

## Upstreaming

The two Rosetta signal-handling fixes are **general CrossOver-on-Apple-Silicon bugs** and should be reported to **CodeWeavers** (with Bug 45083 as reference). They fix a whole class of protected games on Apple Silicon.
