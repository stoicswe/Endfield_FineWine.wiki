# Linux vs macOS Comparison — Endfield_FineWine Project History

*This page documents the comparative analysis of Endfield: Arknights Endfield execution across Linux (via dw-proton/Proton) and macOS (via CrossOver), documenting the distinct failure points, the two-stage model, and the engineering rationale for the project's approach.*

## Executive Summary

Endfield: Arknights Endfield presents **two distinct barrier layers** across platforms:

| Platform | Stage 1 Blocker | Stage 2 Blocker | Current Status |
|---|---|---|---|
| **Linux (dw-proton)** | ✅ Passes | `ntoskrnl.exe` missing exports / `KiUser*Dispatcher` detection | ✅ Working with dw-proton patches |
| **macOS (CrossOver)** | ❌ **Protector loop** (`EndfieldBase.dll` → `0x6CD268` → collided unwind → stack overflow) | Unreached | ❌ Stage 1 fault must be resolved first |

The macOS failure is **earlier, different in nature, and macOS-specific** — it occurs inside the VMProtect/TenProtect protector (`EndfieldBase.dll`) *before* ACE anti-cheat even loads. This is why the project follows a **two-stage roadmap**: resolve Stage 1 (protector compatibility), then port the dw-proton Stage 2 patches.

---

## The Two-Stage Failure Model

```mermaid
flowchart TD
    STAGE1["Stage 1: Protector (tpshell / EndfieldBase.dll)"]
    STAGE2["Stage 2: ACE Anti-Cheat (ACE-BASE.sys + ntoskrnl)"]
    
    direction TB
    
    Game["Endfield.exe"] -->|Loads| Protector["EndfieldBase.dll (VMProtect/TenProtect tpshell)"]
    Protector --> STAGE1
    STAGE1 -->|Passes| ACE["ACE init (ACE-Service64.exe, ACE-BASE.sys)"]
    STAGE1 -->|Fails| Loop["Execute-fault at 0x6CD268 → collided unwind → stack overflow"]
    Loop -->|Process abort| Reload["Game relaunches (anti-tamper watchdog)"]
    
    ACE --> STAGE2
    STAGE2 -->|Missing ntoskrnl| Abort["Driver error 13 / abort"]
    STAGE2 -->|Patches applied| ✅ Launch
```

### Stage 1 — The Protector Fault (macOS-specific)

**Linux:** The protector executes correctly, control flows through its SEH/VEH handlers, and the game proceeds to ACE initialization.

**macOS (CrossOver x86_64 under Rosetta 2):** The protector triggers an execute-fault at constant address `0x6CD268`, which is unmapped in Wine's address space. The SEH handler re-enters itself repeatedly (`collided unwind`), looping ~273 times until stack exhaustion (`virtual_setup_exception stack overflow`). **This is the decisive blocker** — ACE never loads.

> **Key insight:** This fault is **not** a missing `ntoskrnl.exe` function. It is a **Rosetta 2 / Wine exception-delivery incompatibility** with VMProtect/TenProtect's exception-based obfuscation.

### Stage 2 — The ACE Init (Linux-fixed, macOS-unreached)

Once Stage 1 clears, Linux dw-proton patches handle:
- `KiUserApcDispatcher`/`KiUserCallbackDispatcher` int3 spoof
- `ntoskrnl.exe` em-backports (17 kernel routines)
- `NtDelayExecution` QPC reimplementation

On macOS, Stage 2 is **never reached** because Stage 1 faults first.

---

## Linux Failure Analysis (dw-proton Working Config)

### Known Failure Signatures (from WineHQ bug 59411, dwproton issue #30, GE-Proton #433)

| Source | Failure Signature | Stage |
|---|---|---|
| **WineHQ bug 59411** (Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | ACE loaded |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | ACE loaded |
| **GE-Proton #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**Linux working config** (dw-proton commit `b816be489`):
1. **int3-stub hack** (`dlls/kernel32/module.c`): Returns naked `int3` (`0xCC`) stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` when process is `Endfield.exe` or `EM-Win64-Shipping.exe` (gated by `#ifdef __x86_64__` + `PROTON_ENABLE_INT3_HACK=1`)
2. **ntoskrnl.exe em-backports**: Implement 18+ kernel functions ACE calls (`KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, etc.)
3. **`NtDelayExecution` QPC reimplementation**: Uses `NtQueryPerformanceCounter` + busy-`select()` loop instead of `NtQuerySystemTime`

> **Note:** On Linux, ACE tolerates Wine's telltale exports (`wine_get_version`, etc.). dw-proton carries **no** export-hiding patches — export spoofing is a macOS-only this on on on 1 on -.0
0.1. On on-1 on 1.0 1.0  1.   .0.   .0.  On   1. .  0. . 1. . 1. . 0. 0. .  . 0. 0.  .  .  1. 0. 0. 0. .  the  1. .  0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. .  0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0.  . 0. 0. 0.  0.  0. 0. . .  . .  1. 0. 0. 0. . .  .  .  .  .  .  .  .  . ..... . 0. 0. .   0. 0. .  .  .  .  .   . 0. 0. 0. 0. 0. 0. .  . . . . .. 0. 0. 1. . 0. . 0. . 0. . 0. 0. 0. . 0. 0. 0. 0. 0. 0. 0. 0. 0. 0. 0.. 0. 0. 0.  0. 0. 0... . . . 0. 0. 0. 0. . . .  0. 0. 0. 0.  0.  0. ... 0. 0. 0.  0. 0.  0. . . .  . . . 0. 0. 0. 0. 0. 0. .  .. 0. .   . 0. 0. 0. .. 0. .. 0. . 0.. . 0. 0. 0.  0. 0. . 0.. . 0. 0. . 0.. 0. 0. . 0.. 0.  0. 0.  0. . 0. . 0.. 0. 0.  0.  0.   0. . 0.  0.  .. 0. . 0. 0.  . 0. . 0. 0.  . 0.. 0. . 0.. 0. 0. . 0.. 0. . 0.. 0. . 0... . .. 0.  . . 0.  . . 0.  . . 0. 0.  .  0. .. 0. . 0. .  0. . 0.. 0.  .  0. . 0.  0.       0.   0.   . 0..  0.   . 0.   . 0.   . 0.   . 0.   . 0.   . 0.    0.   .  0.  . 0.    .  0.   . 0.  0.  . 0.   . 0.  0. . 0.   .  0.  0.   . 0.   . 0.  0.  0 0. 0.  0.  0.    0.  0.  . 0.  0.   0.   0.  0.   0.   0.   0 0 0. 0.  0.  0.  0.    0.  0.  0.  0.   0.  0.  0 0. 0.               0. 0.  0.  0.  0. . 0.. 0.. 0.      0. 0.   0.  0.  0.  0.  0.  0.  0.  0 0. 0 0.                      0. 0.  0.  0.  0.  0.  0.  0.  0 0.   0.  0.  0.  0.  0.  0.  0.  0 0. 0.                      0..                     .  0.   0.  0.  0.  0.  0.  0.  0.  0.  0 0.           0 0. 0.           .             .  0.   0.  0.  0.  0.  0.  0.  0.  0.  0.  0.  0.  0..    0.          .   .     .      .     .       .  0.   0.  0.  0.  0.  0.  0.  0. . 0.   . . 0.  .. 0.         0.   .    . .. 0.   ... 0. 0.        0.   . .  0.   .   . . 0. 0.  . . 0. 0.       0.   . .. 0 0. 0.      0. .   .. .. 0..   0.   .   .   . .. 0.  0. .   .. 0.  0.   ..   0.   ..  . . 0. 0.   0. ..   0.  .  .. 0.    0.  .  . . 0..   0. . .    0. ...