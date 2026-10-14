# Endfield_FineWine Wiki — How It Works: The Working Solution

## Overview

This page documents the complete working solution for running **Arknights: Endfield** on Apple Silicon macOS using a custom-patched CrossOver Wine. It covers the engineering discoveries, patch set, deployment process, and operational considerations that make the game launch and render correctly.

> **Status (2026-09-23):** ✅ Verified working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## 1. The Two Novel Rosetta 2 Bug Fixes

The core insight is that **CrossOver's Wine on Apple Silicon runs x86_64 code under Rosetta 2 translation**, which introduces two previously undocumented bugs when running VMProtect/TenProtect-protected titles like Endfield.

### 1.1 Rosetta 2 Faults on Multi-byte NOP (`0F 1F`) Instructions

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`) pervasively (23,227+ per launch). Under Rosetta 2, these erroneously raise `EXCEPTION_ILLEGAL_INSTRUCTION` (`c000001d`), triggering Wine's SEH exception handling and causing an infinite recursive fault loop ("collided unwind") and stack overflow before the game even loads.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**File modified:** `dlls/ntdll/unix/signal_x86_64.c` — added `case 0x1F` to `handle_cet_nop` that decodes the NOP length and advances `RIP` past it.

**Result:** The protector runs smoothly without crashing. This is a general CrossOver-on-Apple-Silicon bug affecting any VMProtect/TenProtect-protected game.

### 1.2 Rosetta 2 Mis-classifies Privileged Instruction (`mov cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

**Both fixes are general CrossOver-on-Apple-Silicon bugs** and are worth upstreaming to CodeWeavers (reference: WineHQ Bug 45083).

---

## 2. The Anti-Cheat Port (from dw-proton)

The dw-proton (Dawn Winery) project solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0:

### 2.1 `ntoskrnl.exe` Backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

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
| `KeRegisterBugCheckCallback` | stub |
| `KeRegisterBugCheckReasonCallback` | stub |
| `KeDeregisterBugCheckReasonCallback` | stub |
| `MmGetVirtualForPhysical` | semi-stub |
| `PsGetContextThread` | implement (no arch `#ifdef`) |
| `create_process_object` fix | fix in `ntoskrnl.c` |
| `SeLocateProcessImageName` follow-up fix | fix |
| `KeCapturePersistentThreadState` | stub |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetProcessPeb` | implement |

### 2.2 `KiUser*Dispatcher` int3 Spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

### 2.3 `NtDelayExecution` via QPC Timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

---

## 3. The Surgical Module Swap Architecture

Instead of compiling and replacing the entire CrossOver app (which bundles proprietary components), we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.1 The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

**Problem:** Our minimal build did not carry the custom rpath, so `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Fix:** Scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## 4. Deployment Workflow

### 4.1 Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # Build patched Wine (deps -> fetch -> patch -> configure -> build)

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

**Notes:**
- No `cx-llvm` / `win32on64` needed. Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs). We swap only 3 core modules into CrossOver, which provides everything else.

### 4.2 Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh     # Scripted: copies CrossOver, swaps modules, re-seals bundle
```bash

**What this does:**
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

**Manual deployment** (if preferred):
```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 4.3 Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # Creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
```javascript

Then install the Gryphline launcher into it via CrossOver's GUI:
1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Keep the default install location, log in, and let the launcher download the game

### 4.4 Run the Game

**From the Gryphline launcher (recommended):**
1. Open **`CrossOver_Endfield_Patch`** — not the stock `CrossOver`
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

**Or start `Endfield.exe` directly:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYP
