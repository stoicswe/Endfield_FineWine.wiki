# patch_and_script_reference

> **Location:** *How It Works* → **Endfield_FineWine Wiki**  
> **Page:** `patch_and_script_reference.md`  

---

## Table of Contents

1. [Purpose](#1-purpose)  
2. [Patch Inventory](#2-patch-inventory)  
   - 2.1 [Core Rosetta Signal‑Handling Fixes](#21-core-rosetta-signal-handling-fixes)  
   - 2.2 [Anti‑Cheat (ACE) Port – em‑backports & Stage 1]  
   - 2.3 [D3DMetal Glue Mismatch (CN Issue #18)]  
   - 2.4 [NotProton Integration]  
   - 2.5 [Chinese Input Method]  
3. [Scripts Reference](#3-scripts-reference)  
   - 3.1 [Build Wine (`build-wine.sh`)]  
   - 3.2 [Swap Into CrossOver (`swap-into-crossover.sh`)]  
   - 3.3 [Create Bottle (`create-bottle.sh`)]  
   - 3.4 [NotProton Registration (`notproton-register.sh`)]  
   - 3.5 [Verification & Testing (`verify-app-payload.py`, `check-telemetry-privacy.py`)]  
4. [Deploying the Patch – Step‑by‑Step](#4-deploying-the-patch--step-by-step)  
5. [Troubleshooting](#5-troubleshooting)  
6. [Performance Notes](#6-performance-notes)  
7. [Related Documentation](#7-related-documents)  

---

## 1. Purpose

This page collects the **references to every patch and script** you need to get **Arknights: Endfield** running on Apple Silicon macOS through a custom‑patched CrossOver Wine. It covers:

- Building the minimal x86_64‑under‑Rosetta Wine binary.  
- Swapping three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into CrossOver.  
- Creating the game’s “Arknights Endfield” bottle and installing the Gryphline launcher.  
- Running the game via the launcher or direct `wine` invocation.  
- Debugging common failures (white screens, error 1114, launcher crashes, memory‑pressure freezes).

All work is **compatibility compatibility** – no modification of the game logic or anti‑cheat circumvention.

---

## 2. Patch Inventory

### 2.1 Core Rosetta Signal‑Handling Fixes

Two bugs in `dlls/ntdll/unix/signal_x86_64.c` cause VMProtect/TenProtect (`EndfieldBase.dll`) to loop forever when executing a plain NOP.

| Bug | Symptom | Fix |
|---|---|---|
| **Bug 1 – Multi‑byte NOP** (`0F 1F …`) | Rosetta raises an illegal‑instruction fault (`EXCEPTION_ILLEGAL_INSTRUCTION`). CrossOver’s `handle_cet_nop` has no `case 0x1F`. | Add `case 0x1F` that decodes the length (modrm/SIB/displacement) and advances RIP past the instruction. Zero side effects. |
| **Bug 2 – Privileged instruction** (`mov rbx, cr3`) | ACE reads `CR3` as an anti‑VM probe. On Linux it becomes `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it arrives as an *invalid opcode* fault → Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION` → ACE fails with driver‑error 13. | In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine’s `is_privileged_instr()`. Deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux). |

**Files changed**

- `dlls/ntdll/unix/signal_x86_64.c` *(new)*  
- `dlls/ntdll/unix/virtual.c` (collided unwind handling)  
- `dlls/ntdll/unix/signal_x86_64.c` (already referenced above)

---

### 2.2 Anti‑Cheat (ACE) Port – em‑backports & Stage 1

ACE ships a real kernel driver (`ACE-BASE.sys`) plus a user‑mode component. Stock Wine cannot load a real Windows kernel driver, so the whole solution is built entirely in user space.

#### 2.2.1 em‑backports (`ntoskrnl.exe`)

Implement/stub 17 functions called by ACE. Full list (from `02-dwproton-ace-patches.md`):

| # | Function | Status |
|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement |
| 0002 | `KeReleaseGuardedMutex` | implement |
| 0003 | `PsGetProcessSessionId` | implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement |
| 0005 | `PsGetThreadProcess` | implement |