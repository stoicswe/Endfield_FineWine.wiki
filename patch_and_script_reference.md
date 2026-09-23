# Patch & Script Reference

Complete reference for every patch and script in the Endfield_FineWine project. This page is the authoritative index for the **How It Works** section — use it to understand what each component does, how they interact, and where to find the source.

---

## Overview

| Component | Location | Purpose |
|-----------|----------|---------|
| **Stage 1 patches** | `patches/stage1-macos/` | macOS-specific Rosetta 2 fixes (VMProtect NOP fault + privileged instruction) |
| **Stage 2 patches** | `patches/stage2-dwproton/` | dw-proton ACE/Endfield patches ported from Linux (int3 hack, ntoskrnl em-backports, QPC timing) |
| **Build scripts** | `scripts/build-wine.sh` | Fetch, patch, configure, build CrossOver's Wine from source |
| **Deploy scripts** | `scripts/swap-into-crossover.sh` | Surgically swap patched modules into a CrossOver copy + re-seal |
| **Bottle scripts** | `scripts/create-bottle.sh` | Create/configure the "Arknights Endfield" bottle with optimal settings |
| **Launch scripts** | `scripts/launch-endfield.sh` | Run the game with correct args, logging, and cleanup |
| **Debug scripts** | `scripts/01-capture-failure.sh` | Capture a full failure log for bug reports |

> **License note:** Scripts and docs are **MIT**. Patches modify Wine → **LGPL-2.1-or-later** (see [patches/README.md](../patches/README.md)).

---

## Patch Reference

### Stage 1 — macOS/Rosetta Fixes (`patches/stage1-macos/`)

These are **novel fixes discovered by this project**. They address two Rosetta 2 translation bugs that break VMProtect/TenProtect protectors (used by Endfield's `EndfieldBase.dll`) on Apple Silicon. Both fixes live in `dlls/ntdll/unix/signal_x86_64.c`.

| Patch File | Function | Root Cause | Fix |
|------------|----------|------------|-----|
| `0001-ntdll-skip-0f1f-nop.patch` | `handle_cet_nop` → new `case 0x1F` | Rosetta 2 raises `EXCEPTION_ILLEGAL_INSTRUCTION` on multi-byte `0F 1F` NOPs (VMProtect emits 100k+/launch). CrossOver's existing `handle_cet_nop` only handled `0F 1E` (CET RDSSP). | Decode the ModR/M + optional SIB/displacement, advance `RIP` past the NOP. Zero side effects — semantically exact. |
| `0002-ntdll-priv-instr-mov-cr3.patch` | `segv_handler` → `TRAP_x86_PRIVINFLT` path | ACE's anti-VM probe executes `mov rbx, cr3` (ring-0 only). On Linux this delivers `#GP` → `EXCEPTION_PRIV_INSTRUCTION`; under Rosetta it arrives as invalid-opcode → Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` → ACE fails with "driver error 13". | On the Rosetta path, call Wine's `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior. |

**Applied to:** `dlls/ntdll/unix/signal_x86_64.c`  
**Lines changed:** ~80 total  
**Upstream status:** General CrossOver-on-Apple-Silicon bugs — worth reporting to CodeWeavers (ref WineHQ Bug 45083).

> **Verification:** After applying, the `EndfieldBase.dll` protector runs cleanly — no more `c000001d` on NOPs, no more `c0000005` at `0x6CD268`, no collided-unwind stack overflow. ACE loads fully (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` device registered). See [13-working-solution.md](13-working-solution.md) and [12-stage1-protector-fault.md](12-stage1-protector-fault.md).

---

### Stage 2 — dw-proton ACE Patches (`patches/stage2-dwproton/`)

Ported from **dw-proton (Dawn Winery) release 11.0-7**, commit `b816be489`. These are the patches that make Endfield launch on Linux. They are **LGPL-2.1-or-later** (Wine's license). The original `patches/wine/` folder was deleted in dw-proton 11.0-2; these are diffed from the `wine-dwproton` submodule fork (`base` branch).

#### A. `kernel32` — int3 Dispatcher Spoof

| File | Purpose | Guard |
|------|---------|-------|
| `misc/0009-kernel32-int3-stub.patch` | In `get_proc_address()`, when the process is `Endfield.exe` or `EM-Win64-Shipping.exe` (or `PROTON_ENABLE_INT3_HACK=1`), return a naked `int3`×4 stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` instead of the real address. Defeats ACE's TenProtect dispatcher probe. | `#ifdef __x86_64__` — **only compiles in x86_64 Wine** (the Rosetta build). |
| `misc/0010-kernel32-int3-gate.patch` | Adds `needs_int3_hack()` caching the process-name check + env override. | Same `#ifdef __x86_64__`. |

**Source:** `dlls/kernel32/module.c`  
**Authors:** Ziia Shi (spoof), NelloKudo (gate)  
**Note:** The original `/* workaround for tpshell */` comment was removed in the refactor — don't grep for it.

#### B. `ntdll` — QPC Timing Fix

| File | Purpose |
|------|---------|
| `misc/0004-ntdll-NtDelayExecution-QPC.patch` | Reimplements relative (negative) `NtDelayExecution` waits using `NtQueryPerformanceCounter` + busy `select()` instead of `NtQuerySystemTime`. Commit message: *"Some applications are very timing sensitive."* |

**Source:** `dlls/ntdll/unix/sync.c`  
**Author:** Etaash Mathamsetty  
**Portability:** Portable C — works on macOS/Rosetta.  
**Risk:** Validated on Linux x86_64; Rosetta + MSync timing may diverge (see [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) risk #4).

#### C. `ntoskrnl.exe` — Em-Backports (18 functions)

All in `dlls/ntoskrnl.exe/` — plain portable C, no arch guards.

| # | Patch File | Function | Type |
|---|------------|----------|------|
| 0001 | `em-backports/0001-KeAcquireGuardedMutex.patch` | `KeAcquireGuardedMutex` | implement |
| 0002 | `em-backports/0002-KeReleaseGuardedMutex.patch` | `KeReleaseGuardedMutex` | implement |
| 0003 | `em-backports/0003-PsGetProcessSessionId.patch` | `PsGetProcessSessionId` | implement |
| 0004 | `em-backports/0004-PsGetProcessCreateTimeQuadPart.patch` | `PsGetProcessCreateTimeQuadPart` | implement |
| 0005 | `em-backports/0005-PsGetThreadProcess.patch` | `PsGetThreadProcess` | implement |
| 0006 | `em-backports/0006-KeRegisterBugCheckCallback.patch` | `KeRegisterBugCheckCallback` | stub |
| 0007 | `em-backports/0007-KeRegisterBugCheckReasonCallback.patch` | `KeRegisterBugCheckReasonCallback` | stub |
| 0008 | `em-backports/0008-KeDeregisterBugCheckReasonCallback.patch` | `KeDeregisterBugCheckReasonCallback` | stub |
| 0009 | `em-backports/0009-MmGetVirtualForPhysical.patch` | `MmGetVirtualForPhysical` | semi-stub |
| 0010 | `em-backports/0010-PsGetProcessImageFileName.patch` | `PsGetProcessImageFileName` | implement |
| 0011 | `em-backports/0011-SeLocateProcessImageName.patch` | `SeLocateProcessImageName` | implement |
| 0012 | `em-backports/0012-PsReferencePrimaryToken.patch` | `PsReferencePrimaryToken` | implement |
| 0013 | `em-backports/0013-PsGetContextThread.patch` | `PsGetContextThread` | implement |
| 0014 | `em-backports/0014-create-process-object-fix.patch` | `create_process_object` fix in `ntoskrnl.c` | fix |
| 0015 | `em-backports/0015-SeLocateProcessImageName-followup.patch` | `SeLocateProcessImageName` follow-up | fix |
| 0016 | `em-backports/0016-KeCapturePersistentThreadState.patch` | `KeCapturePersistentThreadState` | stub |
| 0017 | `em-backports/0017-MmGetPhysicalMemoryRanges.patch` | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `em-backports/0018-PsGetProcessPeb.patch` | `PsGetProcessPeb` | implement |

**Exports:** Declared in `ntoskrnl.exe.spec` (patched by the same commit).  
**Superset:** `Etaash-mathamsetty/wine-ntoskrnl` implements additional functions (sync barriers, `KeIpiGenericCall`, flag/`INT` emulation) — pull from there if milestone 1 reveals a missing export.

#### D. Build Fix

| File | Purpose |
|------|---------|
| `build-fix/0001-win32u-vulkan-soname.patch` | Adds `SONAME_LIBVULKAN` fallback so the minimal 64-bit-only build compiles `dlls/win32u/vulkan.c`. |

---

### Patch Application Order

```bash

# From repo root (scripts/build-wine.sh apply does this):

cd build/wine-src

# Stage 1 (macOS-specific) — apply first

git apply ../../patches/stage1-macos/0001-ntdll-skip-0f1f-nop.patch
git apply ../../patches/stage1-macos/0002-ntdll-priv-instr-mov-cr3.patch

# Stage 2 (dw-proton) — order matters for kernel32/module.c

git apply ../../patches/stage2-dwproton/misc/0009-kernel32-int3-stub.patch
git apply ../../patches/stage2-dwproton/misc/0010-kernel32-int3-gate.patch
git apply ../../patches/stage2-dwproton/misc/0004-ntdll-NtDelayExecution-QPC.patch

# ntoskrnl em-backports (can be applied in any order)

for p in ../../patches/stage2-dwproton/em-backports/*.patch; do
  git apply "$p"
done

# Build fix

git apply ../../patches/stage2-dwproton/build-fix/0001-win32u-vulkan-soname.patch
```html

> **Rebase conflicts:** CrossOver's `winecx` fork diverges from upstream/Proton Wine. Expect conflicts in `dlls/kernel32/module.c` (int3 hack) and `dlls/ntoskrnl.exe/ntoskrnl.c` (create_process_object fix). Resolve manually — see [04-building-crossover-wine.md](04-building-crossover-wine.md).

---

## Script Reference

All scripts are in `scripts/` and are **MIT licensed**. Run from the repo root.

### `build-wine.sh` — Build the Patched Wine

**Purpose:** One-shot or step-by-step build of CrossOver 26.2's Wine with all patches applied.

```bash
./scripts/build-wine.sh <stage>
```bash

| Stage | Description | Time |
|-------|-------------|------|
| `deps` | Install Homebrew deps (bison ≥3.0, mingw-w64, meson, pkg-config, etc.) | ~2 min |
| `fetch` | Download CrossOver 26.2 source tarball (~142 MB), git-init `build/wine-src` | ~1 min |
| `apply` | Apply all 24 patches (verified clean) | ~10 s |
| `configure` | Configure 64-bit-only build under `arch -x86_64` (Rosetta host) | ~30 s |
| `build` | `make -j$(sysctl -n hw.ncpu)` | 20–60 min |
| `all` | Run all stages sequentially | 20–60 min |

**Output:** `build/wine-build64/` — contains the 3 patched modules:
- `dlls/ntdll/ntdll.so`
- `dlls/kernel32/x86_64-windows/kernel32.dll`
- `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe`

**Key implementation details:**
- **No `cx-llvm` / `win32on64` needed** — Endfield is 64-bit only, so a 64-bit-only Wine builds with stock clang + mingw-w64. See [04-building-crossover-wine.md](04-building-crossover-wine.md).
- Build runs under `arch -x86_64` → produces x86_64 binaries that run under Rosetta 2 (required for the `#ifdef __x86_64__` int3 hack).
- Minimal build (no bundled fonts/TLS/graphics libs) — we swap only 3 core modules into CrossOver, which provides everything else.

---

### `swap-into-crossover.sh` — Deploy Into CrossOver

**Purpose:** Copy `/Applications/CrossOver.app` → `/Applications/CrossOver_Endfield_Patch.app`, swap in the 3 patched modules, optionally install GPTK4's D3DMetal, re-seal the bundle ad-hoc, verify.

```bash

# Basic (uses CrossOver's bundled D3DMetal 3.0)

./scripts/swap-into-crossover.sh

# With GPTK4 (optional, macOS 27+)

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Skip GPTK even if GPTK_DIR is set

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

**What it does (verified recipe, 2026-09):**

```bash

# 1. Stage a fresh copy (never launched → no provenance xattr)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 2. Swap the 3 patched modules (backup originals as .cxorig)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x
