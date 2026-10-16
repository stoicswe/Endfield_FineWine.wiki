# dw-proton ACE Patches — Endfield_FineWine Wiki

## Page: How It Works — dw-proton ACE Patches

> **This page documents the dw-proton ACE anti-cheat patches ported to CrossOver Wine for running Arknights: Endfield on Apple Silicon macOS.** It covers the patch inventory, application methodology, and integration with the broader FineWine project.

> **Status (2026-09-23):** ✅ Patched Wine built and deployed; ACE passes on M4 Pro / M3 / base M4 (16 GB). See [13-working-solution.md](13-working-solution.md) for the full working solution.

---

## 1. Overview

**dw-proton** (Dawn Winery) is a Linux Proton fork that solves ACE anti-cheat execution under Wine. This repository ports those patches to CrossOver on Apple Silicon, enabling Endfield to pass the anti-cheat check and reach the login screen.

> **Key insight:** The dw-proton patches span **two stages** — Stage 1 fixes the VMProtect/TenProtect protector (`EndfieldBase.dll`), and Stage 2 implements `ntoskrnl.exe` em-backports for the ACE kernel driver. Both are required for a fully working setup.

> **Architecture note:** CrossOver's Wine on Apple Silicon is an **x86_64 build under Rosetta 2**. The `#ifdef __x86_64__` guards in the dw-proton int3 hack mean these patches compile only in this configuration. A native arm64 CrossOver would not include them.

---

## 2. Patch Inventory

The complete patch set originates from dw-proton release `11.0-7` (commit `b816be489`). Patches are organized into families and applied in a specific order.

### Patch Family 1 — `em-backports` (`ntoskrnl.exe` implementations)

Author: **Etaash Mathamsetty**. These satisfy ACE's kernel-driver (`ACE-BASE.sys`) probing of `ntoskrnl.exe` exports that stock Wine does not implement.

| # | Function | Status | Notes |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | ✅ implement | Em-backport |
| 0002 | `KeReleaseGuardedMutex` | ✅ implement | Em-backport |
| 0003 | `PsGetProcessSessionId` | ✅ implement | Em-backport |
| 0004 | `PsGetProcessCreateTimeQuadPart` | ✅ implement | Em-backport |
| 0005 | `PsGetThreadProcess` | ✅ implement | Em-backport |
| 0006 | `KeRegisterBugCheckCallback` | ⚠️ stub | Minimal |
| 0007 | `KeRegisterBugCheckReasonCallback` | ⚠️ stub | Minimal |
| 0008 | `KeDeregisterBugCheckReasonCallback` | ⚠️ stub | Minimal |
| 0009 | `MmGetVirtualForPhysical` | ⚠️ semi-stub | Partial |
| 0010 | `PsGetProcessImageFileName` | ✅ implement | Em-backport |
| 0011 | `SeLocateProcessImageName` | ✅ implement | Em-backport |
| 0012 | `PsReferencePrimaryToken` | ✅ implement | Em-backport |
| 0013 | `PsGetContextThread` | ✅ implement (no arch `#ifdef`) | Portable |
| 0014 | `create_process_object` fix | 🔧 fix in `ntoskrnl.c` | Critical |
| 0015 | `SeLocateProcessImageName` follow-up fix | 🔧 fix | |
| 0016 | `KeCapturePersistentThreadState` | ⚠️ stub | |
| 0017 | `MmGetPhysicalMemoryRanges` | ✅ implement | |
| 0018 | `PsGetProcess