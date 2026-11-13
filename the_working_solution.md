# The Working Solution — How Arknights: Endfield Runs on Apple Silicon

> **Status:** ✅ **Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3), M3 (macOS 26.5), and base M4 16 GB (playable, memory-limited).  
> **Last updated:** 2026-09-23

---

## Overview

Arknights: Endfield was universally considered impossible on macOS — CodeWeavers rated it **"Installs, Will Not Run"** and the community consensus was that CrossOver + Endfield could not work. This project **proves otherwise** by combining:

1. **Two novel Rosetta 2 signal-handling fixes** (macOS-specific, never solved publicly)
2. **A port of the Linux `dw-proton` anti-cheat patches** (17 `ntoskrnl.exe` backports + dispatcher spoof + QPC timing)
3. **Surgical module replacement** into CrossOver (only 3 Wine modules swapped)
4. **Dynamic linker `LC_RPATH` correction** so D3DMetal initializes correctly

The result: **Endfield launches, passes ACE anti-cheat, renders through Apple's D3DMetal, and reaches the login screen and gameplay.**

---

## The Two Novel Rosetta 2 Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler). They address bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Fix 1: Rosetta Faults on Multi-Byte NOP (`0F 1F`)

| Aspect | Details |
|--------|---------|
| **Problem** | VMProtect/TenProtect ("tpshell" in `EndfieldBase.dll`) emits hundreds of thousands of multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). On real x86 hardware these are valid no-ops. Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION` → Wine's SEH exception handling → infinite recursive fault loop ("collided unwind") → stack overflow before the game loads. |
| **Fix** | In `segv_handler` (`TRAP_x86_PRIVINFLT` case), when an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, optional SIB, displacement) and increment `RIP` past the instruction. A `0F 1F` NOP has **zero side effects**, so skipping it is semantically exact. |
| **Result** | VMProtect executes smoothly; the protector runs and ACE loads. |
| **Patch** | [`patches/x64/stage1-macos/0001-ntdll-Add-0F-1F-NOP-skip-for-Rosetta.patch`](../patches/x64/stage1-macos/0001-ntdll-Add-0F-1F-NOP-skip-for-Rosetta.patch) |

> **Why this matters generally:** This is a Rosetta 2 NOP-handling gap affecting **any VMProtect/TenProtect-protected game** under CrossOver on Apple Silicon (cf. [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` (RDSSP) case.

---

### Fix 2: Rosetta Mis-classifies Privileged Instruction (`mov reg, cr3`)

| Aspect | Details |
|--------|---------|
| **Problem** | The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 / Linux KVM / Wine, executing this in user space causes a General Protection Fault (`#GP`) → Wine delivers `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches it and continues. Under Rosetta 2, `mov rbx, cr3` generates an **invalid opcode fault** instead of `#GP`. Wine translated this to `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**. |
| **Fix** | In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. |
| **Result** | ACE's anti-VM check passes completely; the kernel driver initializes. |
| **Patch** | [`patches/x64/stage1-macos/0002-ntdll-Deliver-PRIV_INSTRUCTION-for-privileged-ops.patch`](../patches/x64/stage1-macos/0002-ntdll-Deliver-PRIV_INSTRUCTION-for-privileged-ops.patch) |

> **Why this matters generally:** This is a Rosetta 2 exception-classification bug affecting **any kernel-mode anti-cheat** that probes `CR3` (or other privileged registers) from user space on Apple Silicon. It is a general CrossOver-on-Apple-Silicon bug worth upstreaming to CodeWeavers.

---

## The Anti-Cheat Port (from Linux `dw-proton`)

Linux's [`dw-proton` (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0:

### 1. `ntoskrnl.exe` Backports (17 Kernel Routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

| Category | Functions |
|----------|-----------|
| **Guarded mutex primitives** | `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex` |
| **Process/session metadata** | `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName` |
| **Token & security** | `PsReferencePrimaryToken` |
| **Bug check callbacks** | `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback` |
| **Memory & thread tracking** | `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState` |
| **Process object fix** | `create_process_object` fix in `dlls/ntoskrnl.exe/ntoskrnl.c` |

> **Source:** [`patches/x64/stage2-dwproton/em-backports/`](../patches/x64/stage2-dwproton/em-backports/) — authored by Etaash Mathamsetty.

---

### 2. `KiUser*Dispatcher` int3 Spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers.

| Aspect | Details |
|--------|---------|
| **Mechanism** | In `dlls/kernel32/module.c` `get_proc_address()`, when the process is `Endfield.exe` or `EM-Win64-Shipping.exe` (or `PROTON_ENABLE_INT3_HACK=1`), return a naked `int3` (`0xCC`) stub instead of Wine's real dispatcher address. |
| **Guard** | `#ifdef __x86_64__` — compiles **only in x86_64 Wine** (i.e., the Rosetta-translated build). A native arm64 CrossOver would **not** include this fix. |
| **Gate** | `needs_int3_hack()` matches process name + env override. |
| **Patch** | [`patches/x64/stage2-dwproton/misc/0002-kernel32-Add-int3-stub-for-KiUser-dispatchers.patch`](../patches/x64/stage2-dwproton/misc/0002-kernel32-Add-int3-stub-for-KiUser-dispatchers.patch) + gate patch [`0003`](../patches/x64/stage2-dwproton/misc/0003-kernel32-Gate-int3-hack-to-Endfield-processes.patch) |

---

### 3. `NtDelayExecution` via QPC Timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

| Aspect | Details |
|--------|---------|
| **Mechanism** | In `dlls/ntdll/unix/sync.c`, negative-timeout (relative wait) branch uses `NtQueryPerformanceCounter` + busy-`select()` until QPC reaches target. |
| **Commit message** | *"Some applications are very timing sensitive."* |
| **Patch** | [`patches/x64/stage2-dwproton/misc/0004-ntdll-NtDelayExecution-QPC-timing.patch`](../patches/x64/stage2-dwproton/misc/0004-ntdll-NtDelayExecution-QPC-timing.patch) |

---

## The Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain **stock CodeWeavers binaries**.

### The `LC_RPATH` / `cxcompatdb.so` Dependency (Critical)

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the **calling binary** (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Our scripts** (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

```bash

# Applied automatically by swap-into-crossover.sh

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## Complete Patch Set (8 Files, ~394 Lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([stage1-macos](../patches/x64/stage1-macos/)) | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles) |

The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## How It's Deployed (Swap into CrossOver)

Automated in [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh):

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build)
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
  - `x86_64-windows/kernel32.dll` (int3 hack)
  - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Patch bundle identifier (`CFBundleIdentifier → com.codeweavers.CrossOvEF`) and seed launcher archives (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) so bottle launchers always route to the patched CrossOver.
4. `codesign --force --sign -` swapped Mach-O files; re-seal the outer bundle with ad-hoc signature; `xattr -drs com.apple.quarantine`.
5. Run the game through `CrossOver_Endfield_Patch.app` against the bottle → login screen.

### Reproduce from Scratch

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all   # deps → fetch → apply patches → configure → build (under arch -x86_64)

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle and install the game

./scripts/create-bottle.sh    # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# Then install Gryphline launcher into it via CrossOver's GUI

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# In the bottle: Start → "Launch with DirectX 11"

```text

Full build details: [04-building-crossover-wine.md](04-building-crossover-wine.md)  
Swap & code-signing details: [05-swapping-into-crossover.md](05-swapping-into-crossover.md)

---

## Operational Notes: Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur:

### Key Rules

| Rule | Details |
|------|---------|
| **Endfield runs on DirectX 11 or Vulkan** | It defaults to Vulkan/DX12. DX12 fails under CrossOver 26.3 → **white/blank screen** (`vkd3d` errors `Cannot load DXIL conversion library`). Native Vulkan renders through MoltenVK (patched app bundles patched MoltenVK 1.4.2). **DX11** uses the mature D3DMetal/DXMT path and is the most-tested choice. |
| **Set renderer in the launcher** | Use **Launch with DirectX 11** (dropdown next to Start button). This persists in the game's prefs / `Software\Gryphline\Endfield`. |
| **Game updates
