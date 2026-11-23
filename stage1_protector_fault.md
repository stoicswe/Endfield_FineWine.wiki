# Stage 1: `EndfieldBase.dll` Protector Fault

**Project:** Endfield_FineWine  
**Section:** Project History  
**Page:** stage1_protector_fault  
**Last Updated:** 2026-07-14  
**Status:** ✅ Solved — the protector fault is fixed, and the game proceeds to ACE initialization

---

## Overview

The **Stage 1 Protector Fault** is the first major blocker that must be resolved before Arknights: Endfield can run on Apple Silicon macOS under CrossOver Wine. This fault occurs inside `EndfieldBase.dll` (Tencent's TenProtect "tpshell" anti-tamper runtime, VMProtect-style) and prevents the game from ever reaching the ACE anti-cheat initialization stage.

**Key Fact:** This is a **user-space-fixable class of problem**, not a kernel-driver wall. The actual failure is an exception-dispatch loop in `EndfieldBase.dll`'s SEH handler, caused by Rosetta 2's handling of multi-byte NOP instructions (`0F 1F`).

**Outcome:** After applying the fix, the protector runs, ACE fully loads (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`, and kernel driver `ACE-BASE.sys`), and the game proceeds to the login screen.

---

## 1. The Fault Mechanism

### 1.1 Exception Sequence

Inside the game process, `EndfieldBase.dll` runs heavy anti-debug/environment probing via `NtQueryInformationProcess` (hundreds of calls), then — from inside its own SEH unwind handler at `EndfieldBase.dll+0x4b02d0` — **jumps to the constant absolute address `0x6CD268`**, which is **UNMAPPED on macOS**:

```text
jmp 0x6CD268 (unmapped) → c0000005 EXECUTE fault (info[0]=8)
  → the fault happens INSIDE an RtlUnwindEx handler
  → Wine's unwind_exception_handler reports it as a "collided unwind"
  → the resumed unwind re-invokes the handler continuation → re-jmps to the SAME 0x6CD268
  → each re-fault nests a fresh exception frame → after ~273 the guard page is hit
  → virtual_setup_exception "stack overflow" → abort_thread(1) → game relaunches → loop
```text

### 1.2 The Root Cause

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** VMProtect emits `0F 1F` NOPs pervasively (23,227 of them fire in one launch), and each one Rosetta rejects. Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs — **but it has no case for `0F 1F`.**

**The instruction captured via instrumentation:**
```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. The protector runs, and ACE fully loads.

### 1.3 Why This Matters Generally

This is a **Rosetta-2 NOP-handling gap** that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## 2. Investigation History

### 2.1 Milestone 1 Results (2026-07-14)

**Status:** milestone 1 DONE. The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.

**Direct `Endfield.exe` launch observations:**

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` runs anti-debug probes via `NtQueryInformationProcess` (classes `0x07`/`0x1a`/`0x22`/`0x0c`/`0x24`/`0x25`).
3. Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (execute-access fault, not a data read).
4. The protector's own SEH handler catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

**One-line trace excerpts (from `~/endfield-debug/20260714-152216/cxlog.txt`):**
```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```javascript

### 2.2 Milestone 1b — Launcher Path (CONFIRMED)

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the constant address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

**Confirmations:**
- The launcher itself runs fine. Full Qt5 / Qt5WebEngine / CEF stack loads. Only the **game child** crashes.
- Still no ACE module and no `ntoskrnl` unimplemented-function abort. So the direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.

### 2.3 Prior Art (Answering "Has Anyone Hit This / Added Context?")

**Yes — a near-exact, documented-but-UNFIXED analog:**
- **WineHQ Bug 45083** — a VMProtect-3.x 64-bit app (MetaTrader 5) that **runs fine on Linux Wine but faults on macOS Wine** with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." STATUS **NEW**, empty "Fixed by" field; analyst conclusion: *"incompatibility of the software protection scheme with Wine on macOS."*
- **Bug 34254** — same terminal signature, different (generic C++ EH) root cause.
- **vinegar #382** — identical `virtual_setup_exception stack overflow … 0x6ffff…` kill for Roblox/Hyperion (another protector) in the same relocated range. Unfixed.
- **dawn issue #12** "macOS is detected as Virtual Machine" — VMProtect detects Wine-on-macOS as a VM (suspected CPUID/hypervisor-bit handling by Rosetta) where Linux doesn't. Adjacent.

**No public report shows our exact signature** (`0x6CD268` from `EndfieldBase.dll+0x4b02d0`) — but the mechanism is corroborated on all sides.

### 2.4 Correction to an Earlier Assumption

Earlier docs said "on Linux the same protector runs fine." **The Linux control was dw-proton (PATCHED), not vanilla.** Vanilla/GE-Proton without the dw-proton tpshell hack *also* fails on Endfield (GE #433). So it is **not yet proven** that our fault is purely macOS-specific vs. simply the missing tpshell patch — and that ambiguity is exactly what the #1 experiment resolves.

---

## 3. The Fix (Already Staged)

### 3.1 The Two Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

#### Fix 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

#### Fix 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

- **Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

### 3.2 The Complete Patch Set (8 files, ~394 lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/x64/stage1-macos/](../patches/x64/stage1-macos/)) | `
