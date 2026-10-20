# Stage 1: EndfieldBase.dll Protector Fault

## Page History: `stage1_protector_fault`

**Last Updated**: 2026-07-14 (research phase) — **Solved**: 2026-07-14 (fix applied)

> ⚠️ **Historical document** — this page documents the research phase that preceded the working solution in [13-working-solution.md](13-working-solution.md). The fault is now resolved; this page serves as the investigation record and reference for how the fix was discovered.

---

## 1. Overview

This page documents the **Stage 1** blocker that prevented Arknights: Endfield from launching on macOS via CrossOver Wine. The fault is located in `EndfieldBase.dll` (Tencent **TenProtect** "tpshell" runtime = VMProtect-style anti-tamper) and manifests as a **Rosetta 2 exception-handling loop** that causes a stack overflow before ACE (Anti-Cheat Expert) even loads.

**Status**: ✅ **Solved** — the two Rosetta 2 bug fixes in `dlls/ntdll/unix/signal_x86_64.c` decode and skip multi-byte `0F 1F` NOPs and correctly classify `mov rbx, cr3` as a privileged instruction.

**Milestone**: Part of the [09-implementation-roadmap.md](09-implementation-roadmap.md) de-risking plan. Stage 1 must clear before Stage 2 (dw-proton ACE patches) can be reached.

---

## 2. The Fault (Stock CrossOver/macOS)

### 2.1 Symptom

When launching `Endfield.exe` (or through the Gryphline `Launcher.exe`), the game process enters an exception-dispatch loop inside `EndfieldBase.dll`:

1. `EndfieldBase.dll` triggers an **execute-fault** at constant address `0x6CD268` (unmapped on macOS Wine).
2. Wine's `unwind_exception_handler` detects a **collided unwind** — the SEH handler re-enters itself.
3. This loops **273×** `c0000005` (EXCEPTION_ACCESS_VIOLATION) until `virtual_setup_exception "stack overflow"` kills the thread.
4. The process **relaunches** (anti-tamper watchdog behavior). No macOS `.ips` crash report is produced (handled exception loop).

**Direct `Endfield.exe` launch log excerpt** (from `~/endfield-debug/20260714-152216/cxlog.txt`):

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```bash

### 2.2 Where It Dies

| Platform | Failure Location | ACE Status |
|---|---|---|
| **Linux (dw-proton)** | After protector runs; ACE loads (`\\Device\\ACE-BASE` created) | ✅ ACE proceeds |
| **macOS (CrossOver 26/27)** | **Before ACE loads** — inside `EndfieldBase.dll` (tpshell) | ❌ Stack overflow before ACE |

### 2.3 Key Observations

- **No `unimplemented function` abort** is emitted — the loop is purely a Wine-on-macOS exception-dispatch issue.
- The fault **precedes** any ntoskrnl.exe function call — it is a **user-space-fixable class**, not a kernel wall.
- The same protector loop appears on **WineHQ Bug 45083** (MetaTrader 5), confirming this is a known class of macOS Wine incompatibility.

> ⚠️ **VERIFIER CAUTION**: Earlier drafts assumed the blocker was a missing ntoskrnl export (dw-proton space). Milestone 1 ([10-milestone-1-results.md](10-milestone-1-results.md)) proved the actual failure is the protector loop, not a missing function. The dw-proton patches target Stage 2; Stage 1 must clear first.

---

## 3. Investigation Process

### 3.1 Capture Setup

Use `scripts/01-capture-failure.sh` with CrossOver's `--debugmsg` (CrossOver's `bin/wine` wrapper overwrites exported `WINEDEBUG`, so `CX_LOG` + `--debugmsg` is required):

```bash

# Full log with CrossOver's default channels + requested channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+loaddll,+module,+seh,+unwind,+process,+relay" \
    --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-launch.log

# macOS side (optional)

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info
```javascript

### 3.2 Decision Points (from roadmap milestone 1)

| Observed Signature | Meaning | Next Step |
|---|---|---|
| `wine: Call from … to unimplemented function ntoskrnl.exe.<X>, aborting` | Fixable — `<X>` names the load-bearing patch family ([02](02-dwproton-ace-patches.md)) | Proceed to Stage 2 patches |
| `unimplemented function msimg32.dll.AlphaBlend` | Note it; may be co-occurring (see [01](01-ace-anticheat-and-endfield.md)) | Investigate separately |
| **`c0000005` execute-fault at `0x6CD268` → collided unwind → stack overflow** (this page) | **User-space-fixable protector-compat** — on the dw-proton path | Fix Stage 1 first (this page) |
| ACE force-quits with no unimplemented-function abort (CodeWeavers' 1-frame observation) | **Likely categorical** — kill signal (risk #1) | Investigate ACE environment verdict |

### 3.3 Root Cause Lead: Image Relocation / Load Layout

- `EndfieldBase.dll` has **preferred base `0x180000000`** and is **relocated by Wine** every run (`-> 6fffee950000`).
- The fault target `0x6CD268` is **constant across all runs** even though the runtime base changes.
- `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed absolute address the protector assumes is valid**, and it's unmapped on Wine's win32on64 address-space layout after relocation.

> **Hypothesis**: The VMProtect/tpshell layer makes an absolute jump/allocation valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's address space after relocation. This is a **more specific and more testable** target than "generic exception dispatch."

---

## 4. Root Cause (Solved: 2026-07-14)

### 4.1 The Instruction

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** CrossOver's `handle_cet_nop` already has a hack for CET-space `0F 1E` (RDSSP) NOPs, but **no case for `0F 1F`**. So each `0F 1F` NOP fired by VMProtect falls through to `c000001d` (illegal instruction).

### 4.2 The Fix (Two Rosetta 2 Bug Fixes)

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler).

#### Fix 1: Multi-byte NOP (`0F 1F`) Decode & Skip

**Problem**: VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under Rosetta 2, these erroneously raise `EXC_BAD_INSTRUCTION`, triggering Wine's SEH exception handling → infinite recursive fault loop → stack overflow.

**Fix**: When an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Result**: VMProtect executes smoothly without crashing. `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0.

#### Fix 2: Privileged Instruction (`mov rbx, cr3`) Classification

**Problem**: ACE kernel driver (`ACE-BASE.sys`) reads `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware or Linux KVM/Wine, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid opcode** fault instead of `#GP`. Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong exception code, fails internal verification, and aborts with **"driver error 13"**.

**Fix**: In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result**: ACE's anti-VM check passes completely.

### 4.3 Why This Matters Generally

These are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fixes belong upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## 5. The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

**Patches**: [patches/stage1-macos/](../patches/stage1-macos/) (our Rosetta fixes) + [patches/stage2-dwproton/](../patches/stage2-dwproton/) (dw-proton set).

> ⚠️ The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## 6. Deployment into CrossOver

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app`:

Automated in [`scripts/swap-into-crossover.sh`](scripts/swap-into-crossover.sh):

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build).
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
