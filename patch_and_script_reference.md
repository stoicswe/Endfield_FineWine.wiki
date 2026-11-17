# Patch & Script Reference

> **Section:** How It Works  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Purpose:** Complete reference for every patch and script in the repository, what they do, where they come from, and how to use them.

This page is the technical reference for the two deliverables that make Endfield run on Apple Silicon macOS:

1. **Patches** — modifications to CrossOver's Wine (and related components) that fix the Rosetta 2 signal-handling bugs, port the Linux dw-proton anti-cheat patches, and address the ACE-CORE regression.
2. **Scripts** — automation that builds the patched Wine, deploys it into a copy of CrossOver, creates the game bottle, launches the game, and captures diagnostic logs.

> [!NOTE]
> This repository does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You bring your own licensed copies of each. Patches remain under their original licenses (see [Licensing](#licensing)).

---

## Table of Contents

- [Patch Reference](#patch-reference)
  - [Patch Categories](#patch-categories)
  - [Stage 1: Rosetta 2 Fixes](#stage-1-rosetta-2-fixes)
  - [Stage 2: dw-proton ACE Patches](#stage-2-dw-proton-ace-patches)
  - [ACE-CORE Patches](#ace-core-patches)
  - [Platform & Component Patches](#platform--component-patches)
  - [Patch Inventory Table](#patch-inventory-table)
  - [Licensing](#licensing)
- [Script Reference](#script-reference)
  - [Build Scripts](#build-scripts)
  - [Deployment Scripts](#deployment-scripts)
  - [Bottle & Launch Scripts](#bottle--launch-scripts)
  - [Diagnostic & Test Scripts](#diagnostic--test-scripts)
  - [Script Inventory Table](#script-inventory-table)
- [Workflow: How Patches and Scripts Work Together](#workflow-how-patches-and-scripts-work-together)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Patch Reference

### Patch Categories

Patches are organized by purpose and platform in the `patches/` directory:

| Directory | Contents | License |
|-----------|----------|---------|
| `patches/x64/stage1-macos/` | Novel Rosetta 2 signal-handling fixes (NTDLL) | Project-specific (GPL-compatible) |
| `patches/x64/stage2-dwproton/` | dw-proton anti-cheat port (kernel32, ntdll, ntoskrnl) | LGPL-2.1-or-later (Wine) / dw-proton authors |
| `patches/x64/stage2-dwproton/ace-core/` | ACE-CORE regression fixes (Oct 2026) | dw-proton / mary-ext downstream |
| `patches/ARM/` | CrossOver ARM / Wine 11.21 port fixes | Project-specific |
| `patches/runtime/` | FineWine standalone runtime patches (x18, low memory, etc.) | Project-specific |
| `patches/moltenvk/` | MoltenVK ray tracing and NGX patches | Apache-2.0 (MoltenVK) |
| `patches/dxmt/` | DXMT NGX resource-parameter fix | DXMT license |
| `patches/fex/` | FEX x18 and compatibility fixes | FEX-Emu license |

> The full patch inventory with licensing and provenance is maintained in [patches/README.md](../patches/README.md).

---

### Stage 1: Rosetta 2 Fixes

These are **novel discoveries** specific to CrossOver on Apple Silicon. They live in `dlls/ntdll/unix/signal_x86_64.c` and fix how Rosetta 2 delivers CPU exceptions for x86_64 instructions on ARM64 hardware.

#### Fix 1: Multi-byte NOP (`0F 1F`) Illegal-Instruction Fault

| Item | Detail |
|------|--------|
| **File** | `patches/x64/stage1-macos/0001-ntdll-skip-0f-1f-nop.patch` |
| **Problem** | VMProtect/TenProtect emits hundreds of thousands of multi-byte `0F 1F` NOPs. Rosetta 2 erroneously raises `EXCEPTION_ILLEGAL_INSTRUCTION` on them, causing Wine's SEH handler to enter a collided-unwind loop and stack overflow before the game loads. |
| **Fix** | Add a `case 0x1F` to `handle_cet_nop()` that decodes the NOP length (ModR/M, optional SIB, displacement) and advances `RIP` past the instruction. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact. |
| **Result** | `c000001d` faults drop to zero; the protector runs and ACE fully loads. |

#### Fix 2: Privileged Instruction Mis-classification (`mov reg, cr3`)

| Item | Detail |
|------|--------|
| **File** | `patches/x64/stage1-macos/0002-ntdll-privileged-instr.patch` |
| **Problem** | ACE's kernel driver reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. On real x86 / Linux this raises `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE expects. Under Rosetta 2 it arrives as an invalid-opcode fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE aborted with **driver error 13**. |
| **Fix** | In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. |
| **Result** | ACE's anti-VM check passes completely. |

> Both fixes are general CrossOver-on-Apple-Silicon bugs (cf. WineHQ Bug 45083) and are candidates for upstreaming to CodeWeavers.

---

### Stage 2: dw-proton ACE Patches

Ported from Linux [dw-proton (Dawn Winery)](https://dawn.wine/), these patches make the ACE anti-cheat initialize under Wine.

| Patch Family | Component | Purpose |
|--------------|-----------|---------|
| **em-backports** | `ntoskrnl.exe` | 17 backported NT kernel routines ACE's driver calls (guarded mutexes, process/session metadata, token/security, bug-check callbacks, memory/thread tracking). |
| **misc-dw / int3 spoof** | `kernel32.dll` | Spoofs `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to return an `int3` stub, defeating tpshell's dispatcher probe. Gated to `Endfield.exe` / `EM-Win64-Shipping.exe` (or `PROTON_ENABLE_INT3_HACK=1`). x86_64 only. |
| **misc-dw / QPC timing** | `ntdll.so` | Reimplements `NtDelayExecution` relative waits using `NtQueryPerformanceCounter` + `select()` busy-wait, avoiding ACE timing timeouts. |
| **misc-dw / other** | Various | `wdfldr.sys` stubs, `KeGetCurrentIrql`, `win32u` mouse fix, process-gated timing hacks, AV unwind fix. |

> The full function-level inventory is in [02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md). The wintrust signature-check bypass that dw-proton once carried has been **removed** and is macOS-irrelevant (it targeted `winex11.drv`/`winewayland.drv`; CrossOver uses `winemac.drv`).

---

### ACE-CORE Patches

A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE<version>.sys` driver that bugchecks during `DriverEntry` (`KeBugCheckEx 0x65636157`). These patches live in `patches/x64/stage2-dwproton/ace-core/`:

| Patch | Downstream ID | Fixes |
|-------|---------------|-------|
| `ace-core/0003` | `dwproton/0004` (`09a9cb034e`) | **`KeBugCheckEx 0x65636157`** — ORs bits 48–63 into the `DriverInit` return address so ACE's "invoked by the kernel?" check passes. Also patches `instr.c` vectored-handler kernel-bit `Rip` fixup. |
| `ace-core/0007` | `macos/0007` | ACE-CORE scans for `lsass.exe` and fails `DriverInit` without one. Adds `programs/lsass` stub, started from `wineboot`. |
| `ace-core/0005` | `dwproton/0006` (`4acd1acf8a`) | `DriverExtension->ServiceKeyName` must be the bare service name, not the full registry path. |
| `ace-core/0004` | `dwproton/0005` (`593daa15ba`) | `MmCopyMemory` export stub + `MM_COPY_ADDRESS` in `wdm.h`. |
| `ace-core/0002` | `upstream/0006` | Updates the driver security cookie after relocation. |
| `ace-core/0006` | `macos/0005` | Real `PsGetProcessExitStatus` (was a `@ stub`). |
| `ace-core/0010` | `dwproton/0007` (`84407729bf`) | Keeps section views mapped while a locked MDL uses them. |
| `ace-core/0014` | `dwproton/0008` (`dac7007ad0`) | `PsGetContextThread` thunk; ACE-CORE bugchecks before login without it. |
| `ace-core/0008` | `upstream/0024` | Token kernel-object constructor for `wineserver`. |
| `ace-core/0009` | `upstream/0002` | Directory kernel-object constructor for `wineserver`. |
| `ace-core/0011` | downstream parity | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` stubs. |
| `ace-core/0012` | downstream parity | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject`. |
| `ace-core/0013` | upstream reorg | Aligns em-backports to current upstream implementations (`PsGetContextThread`, `PsReferencePrimaryToken`, `SeLocateProcessImageName`, `MmGetPhysicalMemoryRanges`, guarded mutex `FASTCALL`). |
| `ace-core/0015` | new | Real `ObRegisterCallbacks` / `ObUnRegisterCallbacks` with pre/post callback dispatch from `ObReferenceObjectByHandle`. |
| `ace-core/0016` | new | `IoThreadToProcess` (`PETHREAD → PEPROCESS`). |
| `ace-core/0017` | new | Real process/thread/load-image notify routines (`PsSetCreateProcessNotifyRoutineEx`, etc.). |
| `ace-core/0019` | new | Cross-process load-image notifications (`IRP_CALL_IMG`) with replay of pre-registration images. |

> Hardware testing confirmed the `0x65636157` entry bugcheck is fixed, but a later `0x65636154` ("Tace") watchdog timeout remains cosmetic — gameplay is unaffected because the user-mode ACE path runs in its own process. See [14-ace-core-regression.md](../project-information/14-ace-core-regression.md).

---

### Platform & Component Patches

| Directory | Target | Key Fixes |
|-----------|--------|-----------|
| `patches/ARM/` | CrossOver ARM / Wine 11.21 | ARM64EC `RtlWalkFrameChain` missing `!func` check (world-load crash), `ntdll` `RtlIsEcCode` bitmap bounds check (logo freeze), `IoThreadToProcess`, `Ob