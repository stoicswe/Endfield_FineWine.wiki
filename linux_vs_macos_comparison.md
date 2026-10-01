# Linux vs macOS Comparison: Endfield Anti-Cheat Execution

> **Project History** - Research-phase documentation comparing Linux and macOS execution behaviors for Arknights: Endfield through Wine-based compatibility layers.

## Table of Contents
- [Overview](#overview)
- [Failure Signature Comparison](#failure-signature-comparison)
- [Two-Stage Execution Model](#two-stage-execution-model)
- [Root Cause Analysis](#root-cause-analysis)
- [Implications for Fix Strategy](#implications-for-fix-strategy)
- [Related Documentation](#related-documentation)
- [Troubleshooting Tips](#troubleshooting-tips)

## Overview

This document compares the failure behaviors of Arknights: Endfield when running through Wine-based compatibility layers on Linux versus macOS (specifically Apple Silicon with Rosetta 2). Understanding these differences was critical to developing the Endfield_FineWine solution, as it revealed that the macOS blocker occurs earlier in the execution chain than the Linux blocker.

> **Key Insight**: The dw-proton patches that solve Endfield on Linux are **NECESSARY-BUT-NOT-SUFFICIENT** for macOS. The macOS blocker is an earlier, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.

## Failure Signature Comparison

### Linux Failure Patterns (What dw-proton Fixes)

On Linux systems using Proton or dw-proton, Endfield progresses significantly further before failing. The game successfully:
- Loads the VMProtect/TenProtect protector (`EndfieldBase.dll`)
- Initializes the ACE anti-cheat kernel driver (`ACE-BASE.sys`)
- Initializes graphics backends (DXVK/Vulkan on GPU)
- Only then encounters missing function aborts

| Source | Error Message | Execution Stage | Description |
|--------|---------------|-----------------|-------------|
| [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) | ACE kernel driver loaded, graphics initialized |
| [dwproton issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late | Similar to above, different ntoskrnl function |
| [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init | Occurs during ACE initialization |

**Linux Failure Characteristics**:
- Clean `unimplemented function …, aborting` errors (single thread → winedbg)
- Occurs after ACE components are loaded and initialized
- Represents missing kernel API implementations that dw-proton provides via em-backports
- The `KiUser*Dispatcher` GetProcAddress calls are reached (intercepted by dw-proton's int3 spoof)

### macOS Failure Pattern (Endfield_FineWine Research)

On macOS with CrossOver and Rosetta 2, Endfield fails much earlier in the execution chain:

| Aspect | Linux (dw-proton fixes) | **macOS (CrossOver 26/27)** |
|--------|-------------------------|-----------------------------|
| **Where it dies** | After protector runs and after ACE loads (`\\Device\\ACE-BASE` created, DXVK up) | **Before ACE loads at all** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c