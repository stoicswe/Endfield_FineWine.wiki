# Patch & Script Reference

Complete reference for all patches, build scripts, deployment scripts, and runtime helpers in the Endfield_FineWine project.

---

## Table of Contents

- [Patch Inventory](#patch-inventory)
- [Build Scripts](#build-scripts)
- [Deployment Scripts](#deployment-scripts)
- [Runtime & Utility Scripts](#runtime--utility-scripts)
- [Patcher App](#patcher-app)
- [Module Swap Architecture](#module-swap-architecture)
- [Patch Application Order](#patch-application-order)
- [Script Environment Variables](#script-environment-variables)
- [Troubleshooting Patches & Scripts](#troubleshooting-patches--scripts)

---

## Patch Inventory

All patches live under `patches/` and are applied by `scripts/build-wine.sh apply`. They target **CrossOver 26.3's Wine 11.0** source tree.

### Stage 1 — macOS/Rosetta Fixes (`patches/stage1-macos/`)

| Patch | File | Purpose |
|-------|------|---------|
| `0001-ntdll-Add-0F-1F-NOP-skip-to-handle_cet_nop.patch` | `dlls/ntdll/unix/signal_x86_64.c` | Decodes and skips multi-byte `0F 1F` NOP instructions that Rosetta 2 incorrectly faults on (VMProtect/TenProtect emits ~23k per launch). |
| `0002-ntdll-Deliver-PRIV_INSTRUCTION-for-privileged-opcodes.patch` | `dlls/ntdll/unix/signal_x86_64.c` | When Rosetta raises an illegal-instruction fault on a privileged opcode (e.g., `mov rbx, cr3`), deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION` so ACE's anti-VM check passes. |

**Combined effect:** Clears the `EndfieldBase.dll` protector fault (stage 1 blocker) — the game reaches ACE initialization.

### Stage 2 — dw-proton ACE Port (`patches/stage2-dwproton/`)

#### em-backports (`em-backports/`) — 17 `ntoskrnl.exe` kernel routines

| # | Patch | Function | Type |
|---|-------|----------|------|
| 0001 | `KeAcquireGuardedMutex` | Implement |
| 0002 | `KeReleaseGuardedMutex` | Implement |
| 0003 | `PsGetProcessSessionId` | Implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Implement |
| 0005 | `PsGetThreadProcess` | Implement |
| 0006 | `KeRegisterBugCheckCallback` | Stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | Stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Stub |
| 0009 | `MmGetVirtualForPhysical` | Semi-stub |
| 0010 | `PsGetProcessImageFileName` | Implement |
| 0011 | `SeLocateProcessImageName` | Implement |
| 0012 | `PsReferencePrimaryToken` | Implement |
| 0013 | `PsGetContextThread` | Implement |
| 0014 | `create_process_object` fix | Fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up | Fix |
| 0016 | `KeCapturePersistentThreadState` | Stub |
| 0017 | `MmGetPhysicalMemoryRanges` | Implement |
| 0018 | `PsGetProcessPeb` | Implement |

#### misc-dw (`misc/`) — Anti-cheat workarounds

| # | Patch | File | Purpose |
|---|-------|------|---------|
| 0001 | `mmdevapi` allow winealsa | `dlls/mmdevapi/` | ALSA driver under env flag (Linux-only, harmless on macOS) |
| 0002 | **int3-stub spoof** | `dlls/kernel32/module.c` | Return `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` — defeats tpshell/ACE dispatcher probe. **`#ifdef __x86_64__`** |
| 0003 | **gate the int3 hack** | `dlls/kernel32/module.c` | `needs_int3_hack()` — matches `Endfield.exe` or `EM-Win64-Shipping.exe`, or `PROTON_ENABLE_INT3_HACK=1` |
| 0004 | **`NtDelayExecution` QPC** | `dlls/ntdll/unix/sync.c` | Relative waits via high-resolution QPC spin loop (timing sensitivity) |
| 0005–0007 | `wdfldr.sys` stubs | `dlls/wdfldr/` | WDF loader stubs for driver binding |
| 0008 | `KeGetCurrentIrql` stub | `dlls/ntoskrnl.exe/` | IRQL stub |
| 0009 | `NtUserEnableMouseInPointer` | `dlls/win32u/` | Mouse-in-pointer fix |
| 0010 | `VersionService.exe` delay | `dlls/kernelbase/` | Process-gated timing HACK |
| 0011 | Stop unwinding on AV | `dlls/ntdll/` | Access violation unwind fix |
| 0012 | `winex11` overlay skip | `dlls/winex11/` | X11-only, macOS-irrelevant |

#### ace-core (`ace-core/`) — Late-2026 ACE-CORE driver support

| # | Patch | Origin | Purpose |
|---|-------|--------|---------|
| 0001 | Implement ACE-CORE new imports | Local | 7 new `ntoskrnl.exe` exports (`PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete`) |
| 0002 | `PsGetProcessExitStatus` real impl | `macos/0005` | Replaces `@ stub` |
| 0003 | **DriverInit return-address kernel bits** | `dwproton/0004` (`09a9cb034e`) | OR `0xFFFF800000000000` into return address so ACE-CORE's entry check passes |
| 0004 | `MmCopyMemory` export | `dwproton/0005` | Stub + `MM_COPY_ADDRESS` in `wdm.h` |
| 0005 | `DriverExtension->ServiceKeyName` | `dwproton/0006` | Bare service name, not full registry path |
| 0006 | Keep section views mapped for locked MDL | `dwproton/0007` | Defer `ZwUnmapViewOfSection` while MDL maps it |
| 0007 | **`lsass.exe` stub + wineboot start** | `macos/0007` | ACE-CORE scans process list for `lsass.exe`; stock CrossOver has none |
| 0008 | Kernel object: Token | `upstream/0024` | `get_kernel_obj_list` for Token type |
| 0009 | Kernel object: Directory | `upstream/0002` | `get_kernel_obj_list` for Directory type |
| 0010 | **MDL implementations + section-view fix** | `upstream/0037,0039,0040,0042` + `dwproton/0007` | Real `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MmUnlockPages`, `MmBuildMdlForNonPagedPool`, `MmUnmapLockedPages` |
| 0011 | Parity stubs | Downstream | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` |
| 0012 | `Inbv*` / `PsGetProcessExitProcessCalled` / `SeQueryInformationToken` / `IoGetBaseFileSystemDeviceObject` | Downstream | Hardening for other ACE builds |
| 0013 | Aligned em-backports to upstream | Downstream | `FASTCALL` conventions, corrected implementations |
| 0014 | `PsGetContextThread` thunk | `dwproton/0008` | Required before login |
| 0015 | Real `ObRegisterCallbacks` dispatch | Local | In-process handle-operation callbacks |
| 0016 | `IoThreadToProcess` | Local | Required by ACE's pre-op callback |
| 0017 | Process/thread notify routines | Local | Real `PsSetCreateProcessNotifyRoutine[Ex]`, `PsSetCreateThreadNotifyRoutine` |
| 0018 | Cross-process Ob callbacks (wineserver) | Local | `IRP_CALL_OB` routing via wineserver |
| 0019 | Cross-process load-image notify (wineserver) | Local | `IRP_CALL_IMG` + replay for pre-registration images |

> **Note:** Patches 0015–0019 are correctness improvements; the `0x65636154` ("Tace") watchdog bugcheck remains cosmetic (gameplay unaffected). See [14-ace-core-regression.md](project-information/14-ace-core-regression.md).

### MoltenVK (`patches/moltenvk/`)

Ported from [mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield). Fixes:
- Swapchain recreation black screen (MoltenVK #2722)
- Snowy Forest GPU hang (WindowServer kill)
- TAAU/FSR3 artifacts near Recycling Stations
- Stale pipeline cache after module swap

Applied by `scripts/build-moltenvk.sh` → `scripts/package.sh` → `scripts/apply-modules.sh`. Bundled in FineWine Patcher.app from v1.1.0+.

### Build Fix (`patches/build-fix/`)

| Patch | File | Purpose |
|-------|------|---------|
| `0001-win32u-Add-SONAME_LIBVULKAN-fallback.patch` | `dlls/win32u/vulkan.c` | Allows minimal 64-bit-only build to compile without Vulkan loader. |

---

## Build Scripts

Located in `scripts/`. All scripts support `NO_UI=1` for CI/non-TTY output (plain logs instead of live dashboard).

### `build-wine.sh` — Main Build Orchestrator

```bash
./scripts/build-wine.sh <step>
```bash

| Step | Description | Duration (M4 Pro) |
|------|-------------|-------------------|
| `deps` | Install Homebrew dependencies (bison ≥3.0, mingw-w64, meson, pkg-config, etc.) | ~30 s |
| `fetch` | Download CrossOver 26.3 Wine source (~142 MB), git-init it | ~1 min |
| `apply` | Apply all 24+ patches (verified clean apply) | ~10 s |
| `configure` | Configure 64-bit-only build under `arch -x86_64` (Rosetta host) | ~2 min |
| `build` | `make -j$(sysctl -n hw.ncpu)` | ~10–20 min |
| `all` | Run all steps sequentially (default) | ~15–25 min |

**Output:** `build/wine-build64/` — minimal 64-bit Wine tree with patched modules.

**Key environment variables:**
```bash
export NO_UI=1              # Disable live dashboard (CI)
export WINE_SRC_URL=...     # Override source tarball URL
export BUILD_DIR=...        # Custom build directory
```bash

### `build-moltenvk.sh` — MoltenVK Build (Optional)

```bash
./scripts/build-moltenvk.sh [version]
```bash

- Requires **full Xcode** (not just CLT)
- Defaults to MoltenVK 1.4.2 (set `MVK_VER` to pin)
- Outputs to `build/moltenvk/`

### `package.sh` & `apply-modules.sh` — Module Packaging

```bash
./scripts/package.sh           # Creates tarball of patched modules + MoltenVK
./scripts/apply-modules.sh     # Applies packaged modules to a CrossOver copy
```bash

Used by the Patcher app and CI for reproducible payloads.

---

## Deployment Scripts

### `swap-into-crossover.sh` — Deploy Patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh [options]
```bash

**What it does:**
1. Copies `/Applications/CrossOver.app` → staging area
2. Swaps 3 patched modules + optional GPTK4 D3DMetal
3. Injects `@loader_path/../../../lib64` rpath into `ntdll.so`
4. Ad-hoc signs swapped binaries
5. Re-seals outer bundle with `--preserve-metadata=entitlements`
6. Verifies signature (`codesign --verify --deep --strict`)
7. Moves to `/Applications/CrossOver_Endfield_Patch.app`

**Options:**
```bash
GPTK_DIR="/Volumes/GPTK/redist/lib/external"  # Install GPTK4 D3DMetal
SKIP_GPTK=1                                    # Skip GPTK even if GPTK_DIR set
MOD_CHAIN=1                                    # Also apply EFMI mod chain (see below)
MOD_BOTTLE="Arknights Endfield"                # Target bottle for mod chain
MOD_CHAIN_MODE="path"                          # "path" (Z:\ absolute) or "copy"
SKIP_APP_PATCH=1                               # Run only mod-chain step (no app rebuild)
```python

**Mod-chain flags (also via env):**
```bash
--mod-chain / --mod-chain-revert
--bottle <name>
--app <patched-app-path>
--importer <efmi-folder>
--chain-mode path|copy
--bottles-root <path>
--skip-app-patch
```python

### `create-bottle.sh` — Create & Configure Game Bottle

```bash
./scripts/create-bottle.sh [options]
```bash

**Creates bottle:** `Arknights Endfield` (Windows 11 64-bit)

**Configures `cxbottle.conf`:**
```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = dxmt
DXMT_ENABLE_NVEXT = 1
WINEMSYNC = 1
```bash

**Options:**
```bash
UPDATE=1              # Re-apply settings to existing bottle
MSYNC=0               # Disable MSync (for launcher crash workaround)
BACKEND=d3dmetal      # Override graphics backend (dxmt|d3dmetal|dxvk)
```bash

### `launch-endfield.sh` — Game Launcher

```bash
./scripts/launch-endfield.sh [options]
```bash

**What it does:**
- Cleans up stale `wineserver` processes
- Sets graphics backend env vars (`CX_GRAPHICS_BACKEND=dxmt`)
- Launches `Endfield.exe` with `-force-d3d11`
- Supports debug logging levels

**Options:**
```bash
DEBUG=light           # Wine errors only (cheap, playable)
DEBUG=1               # Full CrossOver log (heavy)
GFXARGS="-force-vulkan"  # Override graphics args
```bash

**Direct wine equivalent:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Runtime & Utility Scripts

### `01-capture-failure.sh` — Failure Log Capture

```bash
./scripts/0
