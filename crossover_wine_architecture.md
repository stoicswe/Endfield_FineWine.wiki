# Endfield_FineWine — CrossOver Wine Architecture

## Engineering Reference

> **Status (2026-09-23): ✅ Working.** Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

This document provides a comprehensive technical overview of the CrossOver Wine architecture as it relates to **Arknights: Endfield** on Apple Silicon macOS. It covers the architectural decisions, patch sets, and deployment mechanisms that enable the game to run past the VMProtect/TenProtect protector and ACE anti-cheat, rendering through Apple's D3DMetal.

---

## 1. Architecture Overview

### 1.1 CrossOver as a Wine Distribution

CrossOver (CodeWeavers) is a commercial distribution of **Wine**, forked from upstream Wine and governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`). Key architectural differences from Proton's Wine:

| Aspect | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI driver** | Mature `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/anti-cheat hacks** | CrossOver-specific | Proton/dw-proton-specific |

> **Confidence: high** — verified from CodeWeavers forum output and source inspection.

### 1.2 Apple Silicon: x86_64 under Rosetta 2

On Apple Silicon, CrossOver Wine is an **x86_64 build** translated by Apple's **Rosetta 2** (x86_64 → arm64), with a **`win32on64`** scheme for 32-bit code:

```text
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```

> **Confidence: high** — confirmed from CodeWeavers blog posts and build observations.

> **VERIFIER CAUTION:** The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code**; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. This difficulty is *why* 32-bit bottles are being dropped.

### 1.3 The `win32on64` Scheme

CrossOver's answer to Apple removing all 32-bit code starting with macOS 10.15 Catalina:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (local descriptor table)** / `i386_set_ldt`
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary
- Enabled with `./configure --enable-win32on64`

> **Confidence: high** — CONFIRMED via Gcenx/wine-on-mac and CodeWeavers documentation.

> **Strategic risk:** CrossOver 27 retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, drops Intel Mac support entirely, and requires Apple Silicon on **macOS 14 Sonoma or later**. The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish.

### 1.4 CrossOver Variants

| Variant | Base | Notes |
|---|---|---|
| **CrossOver 26.x** | Wine 11.0 | Ships D3DMetal 3.0; our patched target |
| **CrossOver 27** | Wine 11.x+ | Retires `win32on64`/32-bit bottles; requires macOS 14+; ARM64 preview in progress |
| **CrossOver ARM** | aarch64 Wine | Native arm64 Wine; no Rosetta; `win32on64` discontinued; ARM64X for x64 emulation via FEX |
| **CrossOver Preview** | CodeWeavers' internal builds | Preview 20261015 → Wine 11.17; Preview 20261111 → Wine 11.21 |

> **Confidence: high** — from CodeWeavers blog, preview build numbers, and source inspection.

---

## 2. The Working Solution: Two-Stage Model

The project follows a **two-stage model** that is critical to understand:

```text
STAGE 1 — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
    ├─ Linux:  PASSES (with dw-proton patches)
    └─ macOS:  FAILS HERE. Execute-fault at 0x6CD268 → collided-unwind loop → stack overflow.
              ← WE ARE STUCK HERE. Not fixed by dw-proton.

STAGE 2 — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
    ├─ Linux:  fails on stock Wine → THIS is what dw-proton b816be489 fixes.
    └─ macOS:  UNREACHED — we never get here.
```

### 2.1 Stage 1: The `EndfieldBase.dll` Protector Fault

The **VMProtect/TenProtect "tpshell"** protector in `EndfieldBase.dll` deliberately triggers execute-faults and drives control flow through SEH/VEH handlers. On macOS under CrossOver (x86_64 under Rosetta 2):

1. The protector emits multi-byte `0F 1F` NOPs pervasively (23,227+ per launch)
2. **Rosetta 2 raises an illegal-instruction fault** on these NOPs (a Rosetta 2 bug)
3. CrossOver's `handle_cet_nop` had no `0F 1F` case → falls through to `c000001d` (EXCEPTION_ILLEGAL_INSTRUCTION)
4. The protector's SEH handler re-enters itself repeatedly → **collided unwind** → **stack overflow** after ~273 iterations
5. Process relaunches (anti-tamper watchdog) — no macOS crash report produced

> **Solved (2026-07-14):** Added `0F 1F` NOP-skip in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case). Decode the NOP length (modrm + optional SIB + displacement) and advance `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

> **Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. **The protector runs, and ACE fully loads.**

> **General impact:** This is a Rosetta-2 NOP-handling gap affecting *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

### 2.2 Stage 2: The dw-proton ACE Patches

Once Stage 1 clears, the game reaches the ACE anti-cheat initialization. The **dw-proton** (Dawn Winery) patches make Endfield launch on Linux with four key patches:

| Patch | Purpose | File |
|---|---|---|
| **int3-stub hack** | Return naked `int3` (`0xCC`) stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` instead of real addresses | `dlls/kernel32/module.c` |
| **ntoskrnl em-backports** | Implement/stub kernel functions ACE calls (17+ functions) | `dlls/ntoskrnl.exe/` |
| **NtDelayExecution QPC** | Reimplement relative waits using `NtQueryPerformanceCounter` + busy-select | `dlls/ntdll/unix/sync.c` |
| **wintrust bypass** | *Removed from tree*; targeted `winex11`/`winewayland` — **macOS-irrelevant** (CrossOver uses `winemac.drv`) |

> **Confidence: high** — verified from patch-level inventory in [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md).

> **Critical caveat:** The int3 hack is `#ifdef __x86_64__` — it **only compiles into an x86_64 Wine** (Rosetta-translated build). A native arm64 CrossOver would not include it.

### 2.3 The Two-Stage Model in Practice

| Stage | Linux (dw-proton) | macOS (CrossOver) |
|---|---|---|
| **Stage 1 — Protector** | PASSES (with int3 spoof + NOP-skip) | FAILS (Rosetta NOP bug + privileged-instr bug) |
| **Stage 2 — ACE init** | Fails on stock Wine → fixed by dw-proton | UNREACHED (never gets past Stage 1) |
| **Fix priority** | Stage 2 patches (ntoskrnl backports, int3 gate) | **Stage 1 fixes first** (Rosetta NOP + privileged-instr) |

> **Key insight:** The int3 `KiUser*Dispatcher` spoof (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our Stage 1 protector**. It is therefore a **Stage 1 fix candidate** — possibly *our* fix. See [12-stage1-protector-fault.md](12-stage1-protector-fault.md).

---

## 3. The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/x64/stage1-macos/](../patches/x64/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

> **Patches:** [patches/x64/stage1-macos/](../patches/x64/stage1-macos/) (our Rosetta fixes) + [patches/x64/stage2-dwproton/](../patches/x64/stage2-dwproton/) (dw-proton set). The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

### 3.1 The Two Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

#### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

- **Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR