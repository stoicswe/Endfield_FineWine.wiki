# Milestone 1 Results — Endfield_FineWine Wiki

## Page Overview

**Milestone 1** represents the critical breakthrough in the Endfield_FineWine project, where the actual failure signature was captured on stock CrossOver/macOS, establishing the foundation for all subsequent work. This page documents the observed failure, its root cause, and the solution that enabled the project to progress.

> **Status:** ✅ **COMPLETE** (2026-07-14, Apple M3, macOS 26.5.2, CrossOver 26.3.0/27.0 Preview)

> **Gate:** Milestone 1 is the **prerequisite gate** for all subsequent milestones. Without capturing the real failure signature, later work would be speculative. ✅ **DONE**

---

## 1. The Actual Failure Signature

### 1.1 Capture Setup

| Component | Configuration |
|-----------|---------------|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine arch** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** ✅ |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **Windows 11 Pro** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture method** | `scripts/01-capture-failure.sh` using `CX_LOG` + `--wait-children`; pass channels with `--debugmsg` — CrossOver's wrapper overwrites an exported `WINEDEBUG`, which is why a plain `WINEDEBUG=… wine … &> log` captured nothing |

### 1.2 Direct `Endfield.exe` Launch (Decisive Run: `20260714-152216`)

The capture file `~/endfield-debug/20260714-152216/cxlog.txt` (76,837 lines) contains the definitive trace. Key excerpts:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```python

### 1.3 Launcher Path (Run: `20260714-152928`)

Running through `GRYPHLINK/Launcher.exe` and clicking **Launch** produced the **identical** result: same execute-fault at constant address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines). The launcher itself runs fine; only the game child crashes.

### 1.4 The Verdict

> **The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.** This is a **user-space-fixable class of problem** and is squarely on the dw-proton path.

> Risk #1 (categorical ACE force-quit) is **downgraded** by this evidence. The failure occurs *before* ACE loads at all.

---

## 2. What Actually Happens

### 2.1 Execution Flow (Direct `Endfield.exe` Launch)

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:
  - `0x07` — **ProcessDebugPort** (anti-debug): **21** hits
  - `0x1a` — **ProcessWow64Information** (arch/env detection): **71** hits
  - `0x22` — **ProcessExecuteFlags** (DEP state): **137** hits
  - `0x0c` — (debug/priority-related): **350** hits
3. Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.
4. The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

### 2.2 One-Line Trace Excerpts (from `~/endfield-debug/20260714-152216/cxlog.txt`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```html

### 2.3 Image Relocation Detail

- `EndfieldBase.dll` has **preferred base `0x180000000`** and **Wine relocates it** every run (`relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`). That region is contended — Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too (`-> 6fffff710000`).
- The fault target `0x6CD268` is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). So `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed absolute address the protector assumes is valid**, and it's unmapped on Wine (the unwind shows `base 0 rip 6cd268` = no module).
- `Endfield.exe` itself loads at its preferred `0x140000000` (not relocated); `EndfieldBase.dll` does **not** get its preferred base.

### 2.4 Hypothesis: Image Relocation / Load Layout

> The VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation. This is a **more specific and more testable** target than "generic exception dispatch," and it may explain why we never reach the `KiUser*Dispatcher` stage dw-proton patches.

---

## 3. Root Cause Analysis

### 3.1 The Core Problem: Rosetta 2 NOP Handling Gap

> **Solved (2026-07-14):** Rosetta 2 rejects a plain NOP; skip it.

Built a custom x86_64 CrossOver-26.3 Wine, reproduced the fault, instrumented the illegal-instruction handler to log the faulting bytes, and found the root cause. **It was simpler than the AVX-512 hypothesis** (which was wrong).

**The instruction (captured via instrumentation):**
```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it has no case for `0F 1F`.** So our NOP fell through to `c000001d`.

VMProtect emits `0F 1F` NOPs *pervasively* (23,227 of them fire in one launch), and each one Rosetta rejects.

**The fix** (`patches/stage1-macos/`, applied to `dlls/ntdll/unix/signal_x86
