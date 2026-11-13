# Patch & Script Reference — Endfield_FineWine

> **Section:** How It Works  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** Reference documentation for the patching system and automation scripts

This page is the technical reference for **all patches** and **all scripts** in the Endfield_FineWine repository. It explains what each patch does, where it comes from, how it is applied, and how to use every script in the `scripts/` directory. Use this page when you need to audit, modify, or troubleshoot the patch-and-deploy pipeline.

For step-by-step setup instructions, see [installation.md](installation.md). For the architectural deep dive, see [technical.md](technical.md).

---

## Table of Contents

1. [Overview](#overview)
2. [Directory Layout](#directory-layout)
3. [Patch Reference](#patch-reference)
  - [Patch Categories](#patch-categories)
  - [Stage 1: macOS / Rosetta Fixes](#stage-1-macos-rosetta-fixes)
  - [Stage 2: dw-proton ACE Patches](#stage-2-dw-proton-ace-patches)
  - [ACE-CORE Regression Patches](#ace-core-regression-patches)
  - [ARM Patches](#arm-patches)
  - [Patch Licensing](#patch-licensing)
  - [Applying Patches](#applying-patches)
4. [Script Reference](#script-reference)
  - [build-wine.sh](#build-winesh)
  - [swap-into-crossover.sh](#swap-into-crossoversh)
  - [create-bottle.sh](#create-bottlesh)
  - [launch-endfield.sh](#launch-endfieldsh)
  - [01-capture-failure.sh](#01-capture-failuresh)
  - [notproton-register.sh](#notproton-registersh)
  - [Mod Chain Integration](#mod-chain-integration)
5. [Environment Variables Reference](#environment-variables-reference)
6. [Common Workflows](#common-workflows)
7. [Troubleshooting Scripts & Patches](#troubleshooting-scripts--patches)
8. [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or Arknights: Endfield. Instead, it provides:

- **Patches** — modifications to CrossOver's Wine (LGPL-2.1-or-later) that fix Rosetta 2 signal handling, port the Linux dw-proton anti-cheat patches, and handle the late-2026 ACE-CORE driver regression.
- **Scripts** — automation to build a minimal 64-bit Wine, swap the patched modules into a copy of CrossOver, create the game bottle, and launch the game.

The workflow is:

```text
build-wine.sh  →  swap-into-crossover.sh  →  create-bottle.sh  →  launch via Gryphline
     ↓              ↓                         ↓                    ↓
  patched Wine   patched CrossOver.app     "Arknights Endfield"   Endfield.exe
  (64-bit only)  (3 modules swapped)       bottle (Win11 64-bit)  (-force-d3d11)
```text

---

## Directory Layout

```text
Endfield_FineWine/
├── patches/
│   ├── README.md                          # Patch inventory + licensing
│   ├── x64/
│   │   ├── stage1-macos/                  # Novel Rosetta 2 signal fixes
│   │   ├── stage2-dwproton/               # dw-proton ACE port (ntoskrnl, int3, QPC)
│   │   │   └── ace-core/                  # ACE-CORE regression patches (Oct 2026)
│   │   └── ...
│   └── ARM/
│       └── stage1-macos/                  # CrossOver ARM fixes
├── scripts/
│   ├── build-wine.sh                      # Build patched Wine (deps, fetch, apply, configure, build)
│   ├── swap-into-crossover.sh             # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh                   # Create and configure the game bottle
│   ├── launch-endfield.sh                 # Launch Endfield (unsupported direct path)
│   ├── 01-capture-failure.sh              # Capture Wine debug logs for failure analysis
│   ├── notproton-register.sh              # Register FineWine runner in NotProton/Steam
│   └── lib/
│       └── menu-helper.sh                 # Menu Helper replacement scripts
├── patcher-app/
│   └── ...                                # FineWine Patcher.app GUI (SwiftPM)
└── docs/
    ├── installation.md
    ├── technical.md
    ├── graphics-performance.md
    ├── troubleshooting.md
    └── ...
```text

---

## Patch Reference

### Patch Categories

Patches are grouped by origin and purpose. The full inventory with licensing notes lives in [`patches/README.md`](patches/README.md).

| Category | Location | Origin | Purpose |
|---|---|---|---|
| **Stage 1 — macOS/Rosetta** | `patches/x64/stage1-macos/` | Endfield_FineWine (novel) | Fix Rosetta 2 signal handling for VMProtect/TenProtect and ACE anti-VM probes |
| **Stage 2 — dw-proton** | `patches/x64/stage2-dwproton/` | dw-proton / Dawn Winery | Port Linux ACE anti-cheat patches to CrossOver Wine 11.0 |
| **ACE-CORE regression** | `patches/x64/stage2-dwproton/ace-core/` | mary-ext / dw-proton forks | Fix late-2026 `ACE-CORE*.sys` driver `KeBugCheckEx 0x65636157` / `0x65636154` |
| **ARM** | `patches/ARM/stage1-macos/` | Endfield_FineWine | CrossOver ARM ntdll fixes, logo freeze, world-load crash |

### Stage 1: macOS / Rosetta Fixes

These are **novel discoveries** specific to CrossOver on Apple Silicon. Both live in `dlls/ntdll/unix/signal_x86_64.c`.

#### Fix 1 — Multi-byte `0F 1F` NOP skip

**File:** `dlls/ntdll/unix/signal_x86_64.c` (`handle_cet_nop`)

**Problem:** VMProtect/TenProtect ("tpshell") in `EndfieldBase.dll` emits hundreds of thousands of multi-byte `0F 1F` NOPs (e.g. `0F 1F C1` = `nop ecx`). Rosetta 2 erroneously raises an illegal-instruction fault (`EXCEPTION_ILLEGAL_INSTRUCTION`) on these, triggering Wine's SEH handler. The protector's SEH handler re-enters itself, causing a "collided unwind" loop and stack overflow before the game loads.

**Fix:** Add a `case 0x1F` to `handle_cet_nop` that decodes the instruction length (ModR/M, optional SIB, displacement) and advances `RIP` past the NOP. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact.

**Result:** `c000001d` = 0, `0x6CD268` faults = 0, stack overflow = 0. The protector runs and ACE fully loads.

#### Fix 2 — Privileged `mov cr3` classification

**File:** `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, `TRAP_x86_PRIVINFLT` case)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) executes `mov rbx, cr3` as an anti-VM probe. On real hardware/Linux this is a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION` — the code ACE's SEH expects. Under Rosetta 2, the same instruction generates an *invalid opcode* fault, which Wine reports as `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong exception code, fails verification, and aborts with **"driver error 13"**.

**Fix:** Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

> Both fixes are **general CrossOver-on-Apple-Silicon bugs** (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

### Stage 2: dw-proton ACE Patches

Ported from Linux [dw-proton (Dawn Winery)](https://dawn.wine/). These make the ACE anti-cheat initialize under CrossOver Wine 11.0.

#### 1. `ntoskrnl.exe` backports (17 kernel routines)

ACE's driver (`ACE-BASE.sys`) calls NT kernel exports that stock Wine leaves unimplemented. The backports implement or stub:

| Function | Status |
|---|---|
| `KeAcquireGuardedMutex` | implement |
| `KeReleaseGuardedMutex` | implement |
| `PsGetProcessSessionId` | implement |
| `PsGetProcessCreateTimeQuadPart` | implement |
| `PsGetThreadProcess` | implement |
| `PsGetProcessImageFileName` | implement |
| `SeLocateProcessImageName` | implement |
| `PsReferencePrimaryToken` | implement |
| `PsGetContextThread` | implement |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetProcessPeb` | implement |
| `KeRegisterBugCheckCallback` | stub |
| `KeRegisterBugCheckReasonCallback` | stub |
| `KeDeregisterBugCheckReasonCallback` | stub |
| `MmGetVirtualForPhysical` | semi-stub |
| `KeCapturePersistentThreadState` | stub |
| `create_process_object` fix | fix in `ntoskrnl.c` |

#### 2. `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)

**File:** `dlls/kernel32/module.c` (`get_proc_address()`)

**Mechanism:** tpshell hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to detect debugger presence. The patch returns a naked 4×`int3` (`0xCC`) stub instead of the real dispatcher addresses, satisfying the hook without exposing real dispatcher addresses.

**Gating:** `#ifdef __x86_64__` — only compiles into x86_64 Wine. Process-name gate matches `Endfield.exe` or `EM-Win64-Shipping.exe`; force-enable with `PROTON_ENABLE_INT3_HACK=1`.

> ⚠️ **Architecture caveat:** This patch does **not** compile into a native arm64 Wine. Target an x86_64 CrossOver base under Rosetta 2.

#### 3. `NtDelayExecution` via QPC timing (`ntdll.so`)

**File:** `dlls/ntdll/unix/sync.c`

ACE performs timing checks sensitive to sleep granularity. The patch replaces relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops using `NtQueryPerformanceCounter`, avoiding anti-cheat timeouts.

### ACE-CORE Regression Patches

A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE
