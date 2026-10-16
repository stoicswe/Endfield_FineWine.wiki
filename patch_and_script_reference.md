# Patch and Script Reference

This document serves as a comprehensive reference for all patches and scripts included in the Endfield_FineWine project. It explains what each patch does, how each script functions, and how they work together to enable Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine.

## Overview

The Endfield_FineWine project consists of three main components that work in sequence:

1. **Patches** - Modifications to Wine source code that address compatibility issues
2. **Build Scripts** - Scripts that compile the patched Wine from source
3. **Deployment Scripts** - Scripts that install the patched Wine into CrossOver and set up the game environment

The workflow follows this sequence:
```javascript
Build Patched Wine → Deploy into CrossOver → Create Game Bottle → Install Game → Launch Game
```javascript

## Patches Reference

All patches are located in the `patches/` directory and are organized by functional group. The patches are applied in a specific order during the build process.

### Stage 1 Patches (macOS-specific Rosetta fixes)

Located in `patches/stage1-macos/`, these patches address Rosetta 2-specific issues that prevent the game's protector from running.

| Patch File | Purpose | Details |
|------------|---------|---------|
| `0001-ntdll-signal_x86_64-add-0F1F-nop-skip.patch` | Fixes Rosetta 2 fault on multi-byte NOP instructions | Adds handling for `0F 1F` multi-byte NOP instructions in `dlls/ntdll/unix/signal_x86_64.c`. When Rosetta 2 erroneously raises an illegal-instruction fault on these valid NOP instructions (used extensively by VMProtect/TenProtect), this patch decodes the instruction length and advances RIP past it, preventing an infinite SEH recursive fault loop. |
| `0001-ntdll-signal_x86_64-add-privileged-instr-fix.patch` | Fixes Rosetta 2 mis-classification of privileged instructions | Modifies `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c` to inspect faulting opcodes with `is_privileged_instr()` before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`. This ensures ACE's anti-VM probe (`mov rbx, cr3`) delivers the correct `EXCEPTION_PRIV_INSTRUCTION` exception that its SEH handler expects. |

### Stage 2 Patches (dw-proton anti-cheat ports)

Located in `patches/stage2-dwproton/`, these patches port the Linux dw-proton anti-cheat solution to CrossOver's Wine.

| Patch File | Purpose | Details |
|------------|---------|---------|
| `misc/0002-int3-stub-spoof.patch` | Spoofs KiUser*Dispatcher addresses | In `dlls/kernel32/module.c`, returns an `int3` stub instead of real dispatcher addresses for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` when the process is `Endfield.exe` or `EM-Win64-Shipping.exe`. This defeats tpshell's dispatcher hooking/environment probe. |
| `misc/0003-gate-int3-hack.patch` | Gates the int3 spoof to specific processes | Adds `needs_int3_hack()` function that limits the int3 spoof to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, or when `PROTON_ENABLE_INT3_HACK=1` is set. |
| `misc/0004-NtDelayExecution-via-QPC.patch` | Implements high-resolution timing waits | In `dlls/ntdll/unix/sync.c`, replaces relative waits with QPC-based spin loops for `NtDelayExecution` when timeout is negative, avoiding anti-cheat timing checks. |
| `ntoskrnl/0001-KeAcquireGuardedMutex.patch` | Implements guarded mutex primitives | Adds implementation for `KeAcquireGuardedMutex` and `KeReleaseGuardedMutex` in `ntoskrnl.exe`. |
| `ntoskrnl/0002-PsGetProcessSessionId.patch` | Implements process session ID | Adds implementation for `PsGetProcessSessionId` in `ntoskrnl.exe`. |
| `ntoskrnl/0003-PsGetProcessCreateTimeQuadPart.patch` | Implements process creation time | Adds implementation for `PsGetProcessCreateTimeQuadPart` in `ntoskrnl.exe`. |
| `ntoskrnl/0004-PsGetThreadProcess.patch` | Implements thread process retrieval | Adds implementation for `PsGetThreadProcess` in `ntoskrnl.exe`. |
| `ntoskrnl/0005-PsGetProcessImageFileName.patch` | Implements process image file name | Adds implementation for `PsGetProcessImageFileName` in `ntoskrnl.exe`. |
| `ntoskrnl/0006-SeLocateProcessImageName.patch` | Implements process image name location | Adds implementation for `SeLocateProcessImageName` in `ntoskrnl.exe`. |
| `ntoskrnl/0007-PsReferencePrimaryToken.patch` | Implements primary token reference | Adds implementation for `PsReferencePrimaryToken` in `ntoskrnl.exe`. |
| `ntoskrnl/0008-KeRegisterBugCheckCallback.patch` | Implements bug check callback registration | Adds stub implementation for `KeRegisterBugCheckCallback` in `ntoskrnl.exe`. |
| `ntoskrnl/0009-KeRegisterBugCheckReasonCallback.patch` | Implements bug check reason callback registration | Adds stub implementation for `KeRegisterBugCheckReasonCallback` in `ntoskrnl.exe`. |
| `ntoskrnl/0010-KeDeregisterBugCheckReasonCallback.patch` | Implements bug check reason callback deregistration | Adds stub implementation for `KeDeregisterBugCheckReasonCallback` in `ntoskrnl.exe`. |
| `ntoskrnl/0011-MmGetVirtualForPhysical.patch` | Implements virtual-to-physical address translation | Adds semi-stub implementation for `MmGetVirtualForPhysical` in `ntoskrnl.exe`. |
| `ntoskrnl/0012-MmGetPhysicalMemoryRanges.patch` | Implements physical memory ranges | Adds implementation for `MmGetPhysicalMemoryRanges` in `ntoskrnl.exe`. |
| `ntoskrnl/0013-PsGetContextThread.patch` | Implements context thread retrieval | Adds implementation for `PsGetContextThread` in `ntoskrnl.exe`. |
| `ntoskrnl/0014-KeCapturePersistentThreadState.patch` | Implements persistent thread state capture | Adds stub implementation for `KeCapturePersistentThreadState` in `ntoskrnl.exe`. |

### ACE-CORE Patches (for late-2026 regression)

Located in `patches/stage2-dwproton/ace-core/`, these patches address the ACE-CORE driver regression from late-2026.

| Patch File | Purpose | Details |
|------------|---------|---------|
| `0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch` | Imports missing ACE-CORE functions | Adds implementations for seven new `ntoskrnl.exe` imports required by ACE-CORE: `PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, and `ObDereferenceObjectDeferDelete`. |
| `0002-ntoskrnl-Implement-MmCopyMemory.patch` | Implements MmCopyMemory | Adds stub implementation for `MmCopyMemory` in `ntoskrnl.exe`. |
| `0003-ntoskrnl-Set-DriverInit-Return-Address.patch` | Fixes DriverInit return address check | ORs `0xFFFF800000000000` into the return address on the stack before jumping to `DriverInit` so ACE-CORE's kernel-address check passes. |
| `0004-ntoskrnl-Add-lsass-exe.patch` | Adds lsass.exe stub | Adds a stub `lsass.exe` that gets started from `wineboot` to satisfy ACE-CORE's process list check. |
| `0005-ntoskrnl-Implement-DriverExtension-ServiceKeyName.patch` | Implements ServiceName handling | Ensures `DriverExtension->ServiceKeyName` is the bare service name, not the full registry path. |
| `0006-ntoskrnl-Update-Driver-Security-Cookie.patch` | Updates driver security cookie | Updates the driver security cookie after relocation. |
| `0007-ntoskrnl-KeGetCurrentIrql.patch` | Implements IRQL retrieval | Adds stub implementation for `KeGetCurrentIrql` in `ntoskrnl.exe`. |
| `0008-ntoskrnl-KeGetProcessorNumberFromIndex.patch` | Implements processor number from index | Adds semi-stub implementation for `KeGetProcessorNumberFromIndex` in `ntoskrnl.exe`. |
| `0009-ntoskrnl-KeSetSystemGroupAffinityThread.patch` | Implements system group affinity | Adds implementation for `KeSetSystemGroupAffinityThread` and `KeRevertToUserGroupAffinityThread` in `ntoskrnl.exe`. |
| `0010-ntoskrnl-MmMapLockedPagesSpecifyCache.patch` | Implements MDL functions | Implements `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MmUnlockPages`, and related MDL functions to prevent NULL pointer dereferences. |
| `0011-ntoskrnl-Additional-stubs.patch` | Adds additional stubs | Implements `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, and `KdChangeOption` stubs. |
| `0012-ntoskrnl-Parity-stubs.patch` | Adds parity stubs | Implements `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, and `IoGetBaseFileSystemDeviceObject` stubs. |
| `0013-ntoskrnl-Align-em-backports.patch` | Aligns em-backports with upstream | Updates existing em-backport implementations to match current upstream versions. |
| `0014-ntoskrnl-PsGetContextThread-thunk.patch` | Implements PsGetContextThread as thunk | Implements `PsGetContextThread` as a thunk around a helper function. |
| `0015-ntoskrnl-ObRegisterCallbacks.patch` | Implements ObRegisterCallbacks | Implements real `ObRegisterCallbacks`/`ObUnRegisterCallbacks` with dispatch from handle-open paths. |
| `0016-ntoskrnl-IoThreadToProcess.patch` | Implements IoThreadToProcess | Implements `IoThreadToProcess` (`PETHREAD → PEPROCESS`). |
| `0017-ntoskrnl-Implement-process-and-thread-notify-routines.patch` | Implements notify routines | Makes `PsSetCreateProcessNotifyRoutine[Ex]`, `PsSetCreateThreadNotifyRoutine`, and `PsRemoveCreateThreadNotifyRoutine` register/remove real callbacks. |

### Build Fix Patches

Located in `patches/build-fix/`, these patches address build issues.

| Patch File | Purpose | Details |
|------------|---------|---------|
| `0001-win32u-vulkan-c-SONAME_LIBVULKAN.patch` | Provides Vulkan SONAME fallback | In `dlls/win32u/vulkan.c`, defines `SONAME_LIBVULKAN` if not already defined to allow minimal builds to compile. |

## Scripts Reference

All scripts are located in the `scripts/` directory and are designed to be run from the project root.

### Build Scripts

These scripts handle compiling the patched Wine from source.

#### `build-wine.sh`

The main build script that orchestrates the entire Wine build process.

**Usage:**
```bash
./scripts/build-wine.sh all          # Complete build: deps → fetch → apply → configure → build
./scripts/build-wine.sh deps         # Install build dependencies via Homebrew
./scripts/build-wine.sh fetch        # Download and prepare Wine source
./scripts/build-wine.sh apply        # Apply all patches to Wine source
./scripts/build-wine.sh configure    # Configure the Wine build
./scripts/build-wine.sh build        # Compile Wine
```yaml

**Options:**
- `all`: Runs all build steps in sequence
- `deps`: Installs required Homebrew packages (bison, mingw-w64, meson, pkg-config, etc.)
- `fetch`: Downloads CrossOver 26.3 Wine source (~142 MB) and initializes git repository
- `apply`: Applies all 24 patches from the `patches/` directory
- `configure`: Configures Wine for 64-bit-only build under `arch -x86_64` (Rosetta host)
- `build`: Compiles Wine using `make -j`

**Environment Variables:**
- `SKIP_DEPS=1`: Skip dependency installation step
- `SKIP_FETCH=1`: Skip source fetch step
- `SKIP_APPLY=1`: Skip patch application step
- `SKIP_CONFIGURE=1`: Skip configuration step
- `SKIP_BUILD=1`: Skip compilation step

#### `package.sh`

Packages the built Wine modules for deployment.

**Usage:**
```bash
./scripts/package.sh
```javascript

**Function:**
Creates a tarball of the built Wine modules at `build/wine-package.tar.gz` containing:
- `dlls/ntdll/ntdll.so`
- `dlls/kernel32/x86_64-windows/kernel32.dll`
- `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe`
- Optional: `programs/lsass/lsass.exe` (if ACE-CORE patches are applied)
- Optional: `programs/wineboot/wineboot.exe` (if ACE-CORE patches are applied)

### Deployment Scripts

These scripts handle installing the patched Wine into CrossOver and setting up the game environment.

#### `swap-into-crossover.sh`

Deploys the patched Wine modules into a copy of CrossOver.

**Usage:**
```bash
./scripts/swap-into-crossover.sh          # Basic swap into CrossOver
GPTK_DIR="/path/to/GPTK" ./scripts/swap-into-crossover.sh  # With GPTK4/D3DMetal upgrade
MOD_CHAIN=1 ./scripts/swap-into-crossover.sh  # With EFMI mod
