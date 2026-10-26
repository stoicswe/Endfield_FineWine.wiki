# Stage 1 Protector Fault — Endfield_FineWine Wiki

**Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
**Section:** Project History  
**Page:** stage1_protector_fault  
**Last Updated:** 2026-09-23  
**Status:** ✅ Solved (Rosetta 2 bug fixes applied; stage 2 dw-proton port in progress)

---

## Overview

The **Stage 1 Protector Fault** is the initial blocker that prevents Arknights: Endfield from launching on CrossOver Wine on Apple Silicon macOS. This fault occurs inside the game's VMProtect/TenProtect anti-tamper runtime (`EndfieldBase.dll`, also called "tpshell") **before the ACE anti-cheat even loads**.

The fault manifests as a repeated `EXCEPTION_ACCESS_VIOLATION (c0000005)` execute-fault at the constant address `0x6CD268`, which triggers a **collided unwind loop** inside Wine's exception dispatcher. After ~273 iterations, the thread dies from stack exhaustion, and the process is relaunched by the anti-tamper watchdog.

**Key milestone:** This was the decisive blocker captured in [Milestone 1](10-milestone-1-results.md). Without resolving this, the ACE anti-cheat (Stage 2) is never reached.

> **⚠️ VERIFIER CAUTION:** The only documented Endfield abort on Windows (GE-Proton #433) is `msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. On macOS, the actual blocker is the protector exception loop, a distinct and macOS-specific failure mode.

---

## 1. The Fault Mechanism

### 1.1 Exception Sequence

Inside `EndfieldBase.dll` (the "tpshell" runtime), the following sequence occurs:

1. **Anti-debug / environment probes** via `NtQueryInformationProcess` (classes `0x07`, `0x1a`, `0x22` — hundreds of hits)
2. **Execute-fault at constant address `0x6CD268`** — `rip == 0x6CD268`, `info[0] = 8` (execute/DEP fault)
3. **Protector SEH handler** at `EndfieldBase.dll+0x4b02d0` catches the fault
4. **Wine's unwind dispatcher** re-enters the same handler repeatedly — the log prints:
```text
   seh:unwind_exception_handler detected collided unwind
   seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1
```text
5. **Loop 273×** `c0000005` → stack overflow → `virtual_setup_exception "stack overflow"` → thread abort
6. **Process relaunch** by the anti-tamper watchdog; no macOS `.ips` crash report is produced (handled exception loop, not unhandled crash)

### 1.2 One-Line Trace Excerpts (from `~/endfield-debug/20260714-152216/cxlog.txt`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

### 1.3 Why It Happens on macOS but Not Linux

Both platforms relocate `EndfieldBase.dll` into the `0x6FFFxxxx` region. On Linux, the protector executes its exception-based control flow correctly and proceeds to ACE init. On macOS, **Rosetta 2's x86_64→arm64 translation** of the protector's self-modifying code, DEP/execute-fault handling, and exception delivery produces the bad `0x6CD268` target where native x86_64 Linux does not.

**Leading hypotheses:**

| Hypothesis | Evidence |
|---|---|
| **Rosetta 2 translation of exception-based code** | VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's translation of self-modifying code and exception delivery may produce the bad `0x6CD268` target. |
| **Wine-on-macOS exception delivery (Mach/BSD signals)** | The `collided unwind` loop is generic Wine ntdll code; macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault. |
| **Preferred-base contention specific to CrossOver's macOS address space** | `EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver; if `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS relocation could break it. (Weaker — Linux relocates too and still works.) |

---

## 2. Investigation History

### 2.1 Milestone 1 — Capture the Real Failure Signature (2026-07-14)

- **Hardware:** Apple M3, macOS 26.5.2 (arm64)
- **CrossOver:** 26.3.0 and 27.0 Preview
- **Wine arch:** x86_64 under Rosetta 2 ✅ (confirms the config where the `#ifdef __x86_64__` int3 hack compiles)
- **Bottle:** `Arknights Endfield`; `ProductName` already spoofed to **Windows 11 Pro**
- **Capture method:** `scripts/01-capture-failure.sh` using `CX_LOG` + `--wait-children` + `--debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay`

**Result:** The blocker is the protector exception loop, **not** a missing `ntoskrnl` function or ACE force-quit. This downgrades the existential risk and confirms the fix is user-space-addressable.

### 2.2 Launcher Path Confirmation (2026-07-14, 152928)

Running through `GRYPHLINK/Launcher.exe` and clicking **Launch** produces the **identical** `EndfieldBase.dll` loop — same execute-fault at `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines). The launcher itself runs fine; only the game child crashes.

### 2.3 Prior Art — WineHQ Bug 45083

A near-exact analog: **WineHQ Bug 45083** reports a VMProtect-3.x 64-bit app (MetaTrader 5) that **runs fine on Linux Wine but faults on macOS Wine** with the **identical exception family** — recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." Status: **NEW**, no public fix. This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly** until now.

---

## 3. Root Cause Analysis

### 3.1 The Instruction

The faulting instruction captured via instrumentation:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it has no case for `0F 1F`.**

### 3.2 The Fix (Applied to `dlls/ntdll/unix/signal_x86_64.c`)

Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. **The protector runs, and ACE fully loads** — `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`). This is **exact parity with working Linux/dw-proton** — the game then hits the Stage 2 `ntoskrnl.exe.KeAcquireGuardedMutex` abort that dw-proton's em-backports fix addresses.

> **⚠️ VERIFIER CAUTION:** The earlier AVX-512 hypothesis (wrong) suspected `emulate_xgetbv` over-advertising AVX-512 on macOS 15+. The actual instruction was a NOP, not AVX-512.

### 3.3 Why This Matters Generally

This is a **Rosetta 2 NOP-handling gap** that affects **any** VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## 4. The Complete Patch Set

### 4.1 Files Modified (8 files, ~394 lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** (`patches/stage1-macos/`) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

**Patches:** `patches/stage1-macos/` (our Rosetta fixes) + `patches/stage2-dwproton/` (dw-proton set). The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

### 4.2 How It's Deployed

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in `scripts/swap-into-crossover.sh`:

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build)
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
  - `x86_64-windows/kernel32.dll` (int3 hack)
  - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Patch bundle identifier (`CFBundleIdentifier -> com.codeweavers.CrossOvEF`) and seed launcher archives so bottle launchers always route to the patched CrossOver.
4. `codesign --force --sign -` swapped Mach-O files; re-seal the outer bundle with ad-hoc signature; `xattr -drs com.apple.quarantine`.
5. Run the game through `CrossOver_Endfield_Patch.app` against the bottle → login screen.

---

## 5. Step-by-Step: Building and Deploying the Fix

### 5.1 Prerequisites

| Requirement | Details |
|---|---|
| **Mac
