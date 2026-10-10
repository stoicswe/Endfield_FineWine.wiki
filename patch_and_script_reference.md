# Endfield_FineWine — `patch_and_script_reference`

**How It Works: Patches & Scripts Reference**

> **This page serves as the comprehensive reference for all patches and scripts used in the Endfield_FineWine project.** It documents what each patch fixes, how the scripts orchestrate the build/deploy process, and how they interrelate to bring Arknights: Endfield to macOS via CrossOver Wine.

- **Project status (2026-09-23):** ✅ Verified working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB.
- **Patches covered:** Stage 1 (Rosetta 2 signal handling) + Stage 2 (dw-proton ACE port)
- **Scripts covered:** Build, swap, bottle creation, launch, and debug capture
- **Related guides:** [installation.md](installation.md) · [graphics-performance.md](graphics-performance.md) · [troubleshooting.md](troubleshooting.md) · [13-working-solution.md](13-working-solution.md)

---

## 1. Patches Overview

The project applies two distinct patch sets to CrossOver's Wine 11.0 source. Together they solve three independent blocking layers:

| Layer | Blocking Component | Patch Set | What It Fixes |
|---|---|---|---|
| **Stage 1** | VMProtect/TenProtect `EndfieldBase.dll` | `patches/stage1-macos/` | Rosetta 2 exception-handling bugs that cause protector crash loops |
| **Stage 2** | ACE Anti-Cheat Expert | `patches/stage2-dwproton/` | Missing `ntoskrnl.exe` kernel exports, dispatcher probe spoofing, QPC timing |

### 1.1 Stage 1 — Rosetta 2 Signal Handling Fixes

**Location:** `patches/stage1-macos/`

These two fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case). They address Rosetta 2 bugs that affect any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon.

#### Fix A: Multi-byte `0F 1F` NOP skip

- **Problem:** VMProtect emits `0F 1F` NOPs (e.g. `0F 1F C1` = `nop ecx`) by the hundreds of thousands. Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, triggering Wine's SEH recursive fault loop and stack overflow.
- **Fix:** When an illegal-instruction fault fires on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, displacement) and advance `RIP` past the NOP.
- **Result:** VMProtect executes without crashing; the protector runs to completion.

#### Fix B: Privileged `mov cr3` instruction classification

- **Problem:** ACE's kernel driver (`ACE-BASE.sys`) reads `CR3` via `mov rbx, cr3` as an anti-VM probe. On real x86 or Linux KVM, this generates a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION` — ACE's SEH handler catches this and continues. Under Rosetta 2, however, `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translates this as `EXCEPTION_ILLEGAL_INSTRUCTION`, ACE fails verification, and the game aborts with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes; the kernel driver loads successfully.

**Files modified (Stage 1):**
- `dlls/ntdll/unix/signal_x86_64.c` — The two Rosetta fixes (added `case 0x1F` to `handle_cet_nop` + privileged-instruction dispatch)

**Upstream relevance:** These are general CrossOver-on-Apple-Silicon bugs (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

### 1.2 Stage 2 — dw-proton ACE Port

**Location:** `patches/stage2-dwproton/`

These patches port the Linux dw-proton (Dawn Winery) ACE fixes to CrossOver's Wine 11.0. They satisfy ACE's user-mode and kernel-mode requirements without a real Windows kernel driver.

#### Patch A — int3-stub `KiUser*Dispatcher` spoof

**File:** `dlls/kernel32/module.c`

- **Mechanism:** ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.
- **Arch guard:** `#ifdef __x86_64__` — only compiles into an x86_64 Wine build (the DIY FOSS build produces exactly this).
- **Process gate:** `needs_int3_hack()` matches process names `Endfield.exe` or `EM-Win64-Shipping.exe`, or can be force-enabled via `PROTON_ENABLE_INT3_HACK=1`.
- **Verified behavior:** On Linux dw-proton, this lets ACE load; on CrossOver, it is the #1 experiment (E2 in [12-stage1-protector-fault.md](12-stage1-protector-fault.md)) to try after stage 1 clears.

**Files modified:**
- `dlls/kernel32/module.c` — `get_proc_address()` int3 spoof + `needs_int3_hack()` gate

#### Patch B — `ntoskrnl.exe` em-backports (17 functions)

**Files:** `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}`

ACE's user-mode code calls into `ntoskrnl.exe` kernel exports that stock Wine does not implement. These 17 backported functions satisfy those calls:

| # | Function | Status |
|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement |
| 0002 | `KeReleaseGuardedMutex` | implement |
| 0003 | `PsGetProcessSessionId` | implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement |
| 0005 | `PsGetThreadProcess` | implement |
| 0006 | `KeRegisterBugCheckCallback` | stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub |
| 0009 | `MmGetVirtualForPhysical` | semi-stub |
| 0010 | `PsGetProcessImageFileName` | implement |
| 0011 | `SeLocateProcessImageName` | implement |
| 0012 | `PsReferencePrimaryToken` | implement |
| 0013 | `PsGetContextThread` | implement (no arch `#ifdef`) |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

**Key files:**
- `dlls/ntoskrnl.exe/ntoskrnl.c` — Main emulation; includes the `create_process_object` fix (the only process-creation patch)
- `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` — Export map; ensures ACE can find the stubbed functions

#### Patch C — `NtDelayExecution` via QPC

**File:** `dlls/ntdll/unix/sync.c`

- **Mechanism:** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution `NtQueryPerformanceCounter` + busy-`select()` spin loops avoids anti-cheat timeouts.
- **Commit message:** *"Some applications are very timing sensitive."*
- **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [08](08-risks-unknowns-open-questions.md)).

#### Patch D — Supporting HACKs (misc-dw family)

**Files:** Various in `patches/stage2-dwproton/misc/`

These are not all strictly ACE-blockers but improve stability:

| # | Patch | Purpose |
|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | ALSA driver under env flag |
| 0002 | `wdfldr.sys` add stub dll | WDF loader stub (what `ace-base.sys` binds against) |
| 0003 | `wdfldr.sys` semi-implement `WdfVersionBind` | WDF bind |
| 0004 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | WDF table |
| 0005 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | IRQL stub |
| 0006 | `ntdll` stop unwinding on access violation | AV unwind fix |
| 0007 | `win32u` fix `NtUserEnableMouseInPointer` | mouse-in-pointer |
| 0008 | HACK `kernelbase` delay return for `VersionService.exe` | timing HACK (process-gated) |
| 0009 | `ntdll` stop unwinding on access violation | AV unwind fix |
| 0010 | HACK `winex11` skip some overlay windows | overlay (X11-only, macOS-irrelevant) |

**Note:** The wintrust signature-check bypass (historical, now removed) was dw-proton's only detection-evasion patch; it targeted `winex11.drv`/`winewayland.drv`, which CrossOver on macOS does not use.

---

## 2. Scripts Reference

All scripts live in the project root `scripts/` directory. They are designed to be run from the project directory after cloning.

### 2.1 `scripts/build-wine.sh` — Build Patched Wine from Source

**Purpose:** Fetch CrossOver 26.3 source, apply all patches, configure, and build a 64-bit-only Wine under Rosetta 2.

**Usage:**
```bash

# One-shot: deps → fetch → patch → configure → build

./scripts/build-wine.sh all

# Step by step (useful for debugging)

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**Key notes from the build documentation ([04](04-building-crossover-wine.md)):**

- **No `cx-llvm` / `win32on64` needed:** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the (now-unavailable) patched CrossOver clang.
- **Dependency gaps to pre-fix:**
  - `brew install bison` (must be ≥ 3.0; put on PATH before macOS bison 2.3)
  - `brew install mingw-w64 meson`
  - `pkg-config`, `git`, `make`, `flex` are already present
- **Build target:** CrossOver 26.3 source (the release whose `CrossOver.app` is installed)
- **Build time:** ~20–60 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner
- **Output:** `build/wine-build64/` — the patched Wine binaries

**Dependencies (Homebrew):**
```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2
```bash

### 2.2 `scripts/swap-into-crossover.sh` — Deploy Patched Wine into CrossOver

**Purpose:** Copy a stock CrossOver.app, surgically swap in the 3 patched modules, re-sign the bundle, and move it into place as `CrossOver_Endfield_Patch.app`.

**Usage:**
```bash
./scripts/swap-into-crossover.sh
```bash

**What it does (scripted, recommended):**

1. Copies `/Applications/Cross
