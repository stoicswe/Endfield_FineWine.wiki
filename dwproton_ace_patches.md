# dwproton ACE Patches — Endfield_FineWine Wiki

## Page Overview

**Page Name:** dwproton_ace_patches  
**Section:** How It Works  
**Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
**Related Documentation:**
- [project-information/02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) — Patch-level inventory
- [project-information/14-ace-core-regression.md](project-information/14-ace-core-regression.md) — ACE-CORE regression analysis
- [project-information/10-milestone-1-results.md](project-information/10-milestone-1-results.md) — Milestone 1 failure signature
- [project-information/12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) — Stage 1 protector fault investigation
- [project-information/11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) — Linux vs macOS comparison
- [project-information/08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md) — Risk register

---

## 1. Introduction

The **dwproton** (Dawn Winery) project provides the foundational anti-cheat patches that enable Arknights: Endfield to launch under Wine on Linux. This documentation covers how those patches are identified, ported, and integrated into the Endfield_FineWine project for macOS CrossOver deployment.

### 1.1 Why dwproton Patches Are Necessary

Arknights: Endfield uses **ACE (Anti-Cheat Expert)**, a rebranded TenProtect system from Tencent. ACE consists of:

- A **kernel driver** (`ACE-BASE.sys`) that handles low-level system operations
- **User-mode components** (`ACE-Service64.exe`, `ACE-Setup64.exe`) that enforce integrity checks
- **Dispatcher hooks** that detect debugging/probing environments

Stock Wine/CrossOver cannot load a real Windows kernel driver, and ACE's user-mode code calls into `ntoskrnl.exe` kernel exports that are unimplemented. The dwproton project addresses these gaps with a minimal, targeted patch set.

> **Note:** The dwproton patches are **necessary but not sufficient** on macOS. The project faces an earlier stage-1 protector fault (`EndfieldBase.dll` VMProtect/TenProtect exception loop) before ACE even loads (see [Stage 1 Protector Fault](project-information/12-stage1-protector-fault.md)).

### 1.2 Patch Origin and Status

- **Source:** dwproton release `11.0-7` (commit `b816be489049a10453b470c6a12dcf552ea41773`)
- **Current Tree:** `dawn-winery/wine-dwproton` submodule, branch `base`
- **Ported Into:** This repository's `patches/stage2-dwproton/` directory
- **License:** LGPL-2.1-or-later (Wine patches) + upstream authors' rights for dwproton patches

---

## 2. The dwproton Patch Set

The dwproton fix commit `b816be489` contains **four misc patches imported from upstream Wine**. Below is the current-tree inventory verified against `11.0-7`.

### 2.1 Patch Family 1 — `em-backports` (`ntoskrnl.exe` implementations)

Author: **Etaash Mathamsetty**. These implement/stub the kernel functions ACE calls that stock Wine leaves unimplemented.

| # | Function | Status | Description |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement | Guarded mutex primitive |
| 0002 | `KeReleaseGuardedMutex` | implement | Guarded mutex release |
| 0003 | `PsGetProcessSessionId` | implement | Process session ID |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process creation time |
| 0005 | `PsGetThreadProcess` | implement | Thread-to-process mapping |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug check callback registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug check reason registration |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Bug check reason deregistration |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Virtual-to-physical translation |
| 0010 | `PsGetProcessImageFileName` | implement | Process image file name |
| 0011 | `SeLocateProcessImageName` | implement | Process image name lookup |
| 0012 | `PsReferencePrimaryToken` | implement | Primary token reference |
| 0013 | `PsGetContextThread` | implement (no arch `#ifdef`) | Thread context |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` | Process creation object |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix | Follow-up fix |
| 0016 | `KeCapturePersistentThreadState` | stub | Thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | implement | PEB retrieval |

> **Key file:** `dlls/ntoskrnl.exe/ntoskrnl.c` + `dlls/ntoskrnl.exe/ntoskrnl.exe.spec`

### 2.2 Patch Family 2 — `misc-dw` (the HACKs)

Mixed authors. This family is **larger than earlier drafts stated** — it's not just the int3 hack + `NtDelayExecution`.

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | timing-sensitivity | portable |
| 0005–0007 | `wdfldr.sys` stubs | dw | WDF loader related | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | mouse-in-pointer | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, **macOS-irrelevant**) |

> **Key files:** `dlls/kernel32/module.c` (int3 hack), `dlls/ntdll/unix/sync.c` (QPC timing)

### 2.3 The "Fourth Patch" Mystery — Resolved

The historical "fourth patch" was the **wintrust signature-check bypass** (`0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`). This was:

- **Real but removed** from the tree (verified absent in `11.0-7`)
- **macOS-irrelevant** — targets `winex11.drv`/`winewayland.drv`; CrossOver uses `winemac.drv`
- **Dropped** because ACE on Linux tolerates Wine's telltale exports

> **Current status:** dwproton carries **no** `wine_get_version` export hiding, no registry hiding, and no graphics/GPTK patches — other than the (removed) wintrust one.

---

## 3. macOS-Specific Considerations

### 3.1 Architecture Constraints

| Patch | x86_64-under-Rosetta CrossOver | native arm64 CrossOver |
|---|---|---|
| int3 hack (misc 0002/0003) | ✅ **compiles** (`#ifdef __x86_64__` satisfied) | ❌ **compiles out entirely** — would need ARM equivalent |
| `NtDelayExecution` QPC (misc 0004) | ✅ portable | ✅ portable |
| em-backports (all 18) | ✅ portable C | ✅ portable C |
| wdfldr / KeGetCurrentIrql / misc | ✅ portable | ✅ portable |

> **Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists.

### 3.2 Rosetta 2 Detection Surface

ACE may fingerprint the Rosetta environment via:

- **CPUID brand string `VirtualApple`** (strongest tell, but Linux-surface, not Windows-surface)
- **Missing AVX-512** (unsupported under Rosetta 2 on macOS 15+, AVX/AVX2 added in macOS 15)
- **Timing sensitivity** — QPC busy-wait may diverge under Rosetta 2 translation

> **Confidence:** High on `VirtualApple` + AVX-512 caveat; medium on timing divergence.

### 3.3 Free User-Space Spoofs (No Rebuild Required)

Before committing to a full build, try these free spoofs:

```bash

# 1. Set Windows version in the bottle

<CrossOver winecfg>            # GUI → Windows Version → Windows 10 (or 11)

# 2. Hide Wine exports (per-bottle registry)

<CrossOver wine> reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# or per-app:

<CrossOver wine> reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f

# 3. Retest and compare to milestone-1 baseline

```python

**Decision criteria:**
- ACE gets further → blocker is environment detection (spoofs help)
- Aborts identically → blocker is the kernel-API surface (need dwproton patches)

---

## 4. Build and Deployment Pipeline

### 4.1 Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

### 4.2 Dependencies (Homebrew)

```bash

# toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# runtime libs

brew install freetype gnutls molten-vk sdl2
```bash

> **Critical:** `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old."

### 4.3 Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### 4.4 Deploy into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Manual (auditable)

APP="/Applications
