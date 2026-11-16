# Endfield_FineWine — **Milestone 1 Results**

## Overview

**Milestone 1** was the decisive gate for the entire project. Before any build or deployment, the team needed to confirm exactly how *Arknights: Endfield* failed on macOS. The result was a **user‑space exception‑handling loop inside `EndfieldBase.dll` (the Tencent “tpshell” VMProtect/TenProtect protector)**, which crashed the game **before Anti‑Cheat Expert (ACE)** could even load.  

This page documents the investigation, the root cause, the fixes found, and the state of play today.

---

## 1. Project Context

| Item | Detail |
|------|--------|
| **Game** | *Arknights: Endfield* (Unity IL2CPP, 64‑bit PE32+) |
| **Target platform** | Apple Silicon Mac (M4/M3, macOS 15+/26+, Rosetta 2) |
| **Compatibility layer** | Custom‑patched CrossOver Wine (LGPL) running under Rosetta 2 |
| **Previous rating** | CodeWeavers: **“Installs, Will Not Run”** |
| **Key issue** | Blocked by three layers: 1) VMProtect/TenProtect armor, 2) ACE anti‑cheat, 3) Graphics translation pipeline |

---

## 2. What Was Observed (Capture Date: 2026‑07‑14)

Captured on the **real hardware** (Apple M3/M4, macOS 26.5–27.0, CrossOver 26.3/27‑Preview, stock Wine 11.0). The failure occurred **before ACE initialized**.

### 2.1 Setup

```bash

# Create a dedicated bottle directory

mkdir -p ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/steamuser/

# Launch the launcher and start the game

./scripts/01-capture-failure.sh \
  CX_LOG="$HOME/endfield-debug/20260714-152216/cxlog.txt" \
  --wait-children \
  --debugmsg "+seh,+loaddll,+process,+module,+dxgi,+d3d,+d3d11,+wgl,+opengl,warn+all,fixme-all" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

*(A lighter option: `--debugmsg "err+all"` redirects only stderr.)*

### 2.2 One‑Line Trace Excerpt (from `~/endfield-debug/20260714-152216/cxlog.txt`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
process:NtQueryInformationProcess (...)
```text

- **`c0000005`** = `EXCEPTION_ACCESS_VIOLATION` (execute‑fault).
- Constant target **`0x6CD268`** even though `EndfieldBase.dll`’s runtime base shifts between runs (`0x6FFFEE950000` → `0x6FFFEF0…`).
- The fault happens **inside an RtlUnwindEx handler**, causing a **collided unwind loop** that repeats ~273 times until a stack overflow aborts the process.

---

## 3. Root Cause Analysis (Stage 1)

The failure is **not a kernel‑driver wall**. It is a **user‑space exception‑dispatch collision** in `EndfieldBase.dll` (Tencent’s “tpshell” VMProtect/TenProtect obfuscator). Two separate bugs were discovered in **Rosetta 2**:

### Bug 1 — Rosetta rejects plain NOPs

- VMProtect emits **multi‑byte `0F 1F` NOPs** (e.g., `0F 1F C1 = nop ecx`) hundreds of thousands of times per launch.
- Standard x86 hardware treats them as harmless no‑ops.
- **Rosetta 2** mistakenly raises an **illegal‑instruction fault** (`EXC_BAD_INSTRUCTION`) on those patterns, triggering Wine’s SEH exception handling.
- Result: **infinite recursive fault loop (“collided unwind”)** → stack overflow → crash **before ACE ever starts**.

#### Fix (staged in `patches/x64/stage1-macos/`)

In `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`), add a case for `0x1F`:

```c
case 0x1F: {
    // Decode modrm/SIB/offset and advance RIP past the NOP.
}
```html

> ⚠️ **Not a kernel problem** – completely user‑space fixable.

### Bug 2 — Privileged instruction misclassification

- ACE’s kernel driver (`ACE-BASE.sys`) probes `mov rbx, cr3` (CR3 control register) as an anti‑VM check.
- On Linux/KVM/Wine this yields a **#GP** → Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION`.
- Under Rosetta 2, `mov rbx, cr3` becomes an **invalid‑opcode fault** instead of #GP.
- Wine translates that to `EXCEPTION_ILLEGAL_INSTRUCTION`, but ACE expects `EXCEPTION_PRIV_INSTRUCTION` (Linux behaviour).
- Result: **DriverError 13** – ACE aborts.

#### Fix (staged in `dlls/kernel32/module.c`)

Inspect the faulting opcode with Wine’s `is_privileged_instr()`. If privileged, return `EXCEPTION_PRIV_INSTRUCTION` matching Linux.

> Both fixes belong in `dlls/ntdll/unix/signal_x86_64.c` and `dlls/kernel32/module.c` respectively.

### Additional Patch Set (later stages)

- **17 `ntoskrnl.exe` em‑backports** (missing kernel exports ACE calls need).
- **KiUser\*Dispatcher int3 spoof** (`kernel32.dll`) – defeats ACE’s dispatcher hooks.
- **QPC timing reimplementation** (`NtDelayExecution` via `NtQueryPerformanceCounter`).
- **Wine 11.6 heuristic** (`prefer_native_heuristics`) – optional upstream backport.

These were applied in the downstream fork `mary-ext/crossover-wine-endfield` and ported into `patches/x64/stage2-dwproton/ace-core/`.

---

## 4. Why It Happened Only on macOS

| Platform | Behavior |
|----------|----------|
| **Linux (dw‑proton)** | Works out of the box after the same four patches. |
| **macOS (CrossOver Wine)** | Fails at Stage 1 because: <br>• Rosetta 2 breaks NOP handling.<br>• Rosetta mishandles privileged instruction faults.<br>• Wine’s exception dispatch does not match Windows semantics. |

The macOS differences stem from **Rosetta 2 translating x86_64→ARM64** and its own exception delivery model (BSD signals vs. Win32), plus Apple’s memory layout and `winemac.drv` handling.

---

## 5. Verification After Fixes

After applying the **int3 spoof** and other patches, the following held true:

- No more `c0000005` at `0x6CD268`.
- Game reached the **login screen** and started gameplay.
- ACE anti‑cheat passed without error 13.
- The game rendered via **Apple’s D3DMetal** backend.

> ✅ **Milestone 1 solved** – the protector loop is eliminated.  
> ❗️ **Still open**: whether the **exact ACE‑CORE hardening** (new `KeBugCheckEx 0x65636154` “Tace”, missing token/ directory objects, etc.) is required remains to be confirmed.

---

## 6. Next Steps (Recorded Roadmap)

|
