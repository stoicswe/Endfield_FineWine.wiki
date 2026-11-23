# Executive Summary

> ⚠️ **Historical document — the 2026-07-14 research phase, written before implementation.** The project has since **succeeded**; what actually worked is in [13-working-solution.md](13-working-solution.md), and the observed failure signature is in [10-milestone-1-results.md](10-milestone-1-results.md). Known correction: Endfield is **Unity IL2CPP**, not Unreal Engine 5 as stated below.

---

## 1. Project Overview

**Endfield_FineWine** is a repository that enables **Arknights: Endfield** (a Tencent game developed by Gryphline) to run on **Apple Silicon macOS** via Wine and CrossOver. It contains two projects sharing the goal:

- **FineWine (standalone)** – a menu-bar app with its own Wine runtime; needs no CrossOver and no Rosetta 2.
- **FineWine Patcher** – patches a licensed CrossOver copy so the game’s protection and the **ACE anti-cheat** run uninterrupted on macOS as they do on Windows.

Both are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Running them is your choice and carries risk.

> 🔗 Project website: [endfield-finewine.web.app](https://endfield-finewine.web.app)

| Feature | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| What it is | Its own app and Wine runtime | Patches for a CrossOver you own |
| Needs CrossOver | No | Yes, 26.3 (or ARM preview), licensed |
| Needs Rosetta 2 | No (x64 code runs through FEX) | Yes for x64 variant |
| macOS requirement | 26+ | 15+ |
| State | Beta | Established way to play Endfield |

---

## 2. Why Linux Solved It (and How)

On **Linux**, Endfield launches because **dw-proton** (Dawn Winery, the Proton fork) carried four Wine patches identified by GE-Proton issue #433:

1. **Int3-stub hack** (`dlls/kernel32/module.c`) – intercepts `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")` and returns a naked `int3` (`0xCC`) stub instead of the real address.  
   *Guarded by `#ifdef __x86_64__`; gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`; force-enable via `PROTON_ENABLE_INT3_HACK=1`.*

2. **`ntoskrnl.exe` em-backports** – implements/stubs 17 kernel functions ACE calls (e.g., `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `KeRegisterBugCheckReasonCallback`).  

3. **`NtDelayExecution` via QPC** (`dlls/ntdll/unix/sync.c`) – reimplements relative waits using `QueryPerformanceCounter` + busy-select, because “some applications are very timing sensitive.”  

4. **wintrust signature-check bypass** – hides `winex11.drv`/`winewayland.drv` from ACE detection. *(Removed later but historically relevant.)*

**Why it matters:** ACE (Anti-Cheat Expert, Tencent's anti-cheat, rebrand of TenProtect "TP") cannot load a real Windows kernel driver (`ACE-BASE.sys`) under Wine. Endfield gets away with **user-mode-only** execution, but its live ACE still probes kernel APIs (`ntoskrnl.exe`) and detects Wine. The Linux setup lets Endfield reach the login screen and pass ACE.

> 📄 Full patch inventory: [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)

---

## 3. What Actually Happened (Real Failure Signature)

### 3.1 The Observed Symptom

CodeWeavers' test reports show Endfield crashes immediately upon launching:

- A **single ~1 ms frame** then the app is **force-quit** by ACE.
- CodeWeavers rates it **"Installs, Will Not Run"** and officially does not work on anti-cheat issues.

### 3.2 The Actual Failure (Discovered Milestone 1)

Capturing logs on stock CrossOver/macOS revealed two distinct layers:

#### Layer A – Protector Self-Check (Stage 1)

Inside `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" anti-tamper layer):

```bash
jmp 0x6CD268 (unmapped) → c0000005 EXECUTE fault (info[0]=8)
  → the fault happens INSIDE an RtlUnwindEx handler, so Wine's unwind_exception_handler reports it as a
     "collided unwind" and RESUMES the original unwind (this is correct, Windows-faithful behavior)
  → the resumed unwind re-invokes the handler continuation → re-jmps to the SAME 0x6CD268 → re-faults
```python

This loops **~273 times** until `virtual_setup_exception "stack overflow"` aborts the thread. The process relaunches (fresh `Endfield.exe` pid). This is a **user-space exception-handling loop in EndfieldBase.dll**, triggered by a jump to an **unmapped absolute address** `0x6CD268` during SEH/VEH unwinding. It occurs **before ACE ever loads**.

#### Layer B – ACE Kernel Driver Check (Stage 2)

After the protector runs, ACE tries to initialize its kernel driver `ACE-BASE.sys` (`ACE-CORE*.sys`), which imports several functions (`PsGetCurrentThreadTeb`, `KeIpiGenericCall`, etc.). Stock CrossOver 26.3/Wine lacks implementations for these, leading to `KeBugCheckEx 65636157` ("Wace"). On Linux, dw-proton patches fixed this; on macOS, it was never addressed.

### 3.3 The Known Confusion

Earlier documents mentioned `msimg32.dll.AlphaBlend` (GE-Proton #433). That is a separate, possibly co-occurring, issue. The **primary documented stock-Proton abort** is `unimplemented function msimg32.dll.AlphaBlend`, but **not** an `ntoskrnl.exe` function. So "nosnkrnl is the blocker" is inference, not established.

---

## 4. Two-Stage Architecture

```bash
Game (Endfield.exe) ──> VMProtect/TenProtect "tpshell" (EndfieldBase.dll)
                        │
                        ▼
               Rosetta 2 translation (x86_64 → arm64)
                        │
                        ▼
                    ACE Anti-Cheat (ACE-Base64.dll, ACE-Service64.exe, ACE-BASE.sys)
                        │
                        ▼
                    Unity engine (IL2CPP, custom renderer)
```text

### Stage 1 – Protector Self-Check (CRITICAL PATH, UNRESOLVED ON MACOS)

- **Problem**: `EndfieldBase.dll` executes a **multi-byte NOP sequence** (`0F 1F C1 = nop ecx`) pervasively (23,227 fires per launch). Under standard hardware these are harmless no-ops. Under **Rosetta 2**, some forms raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`). CrossOver's `handle_cet_nop` only skips `0F 1E` (RDSSP NOPs) — **not `0F 1F`**. Result: infinite recursive fault loop → stack overflow before ACE loads.
- **Fix**: Add a `case 0x1F` to `signal_x86_64.c` (`unwind_exception_handler`) that decodes the multi-byte NOP length (modrm + SIB + displacement) and advances `RIP` past it. Zero side effects.

### Stage 2 – ACE Init (DELAYED UNREACHED BY STAGE
