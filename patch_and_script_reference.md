# Patch and Script Reference

Complete reference for all patches and scripts in the FineWine project, organized by purpose and execution order.

---

## Overview

The FineWine project uses a **patch-based approach** to modify Wine/CrossOver for Arknights: Endfield compatibility. Patches are applied in a specific order during the build process, and scripts automate building, deployment, and runtime operations.

### Patch Categories

| Category | Directory | Purpose |
|----------|-----------|---------|
| **Stage 1: macOS/Rosetta Fixes** | `patches/x64/stage1-macos/` | Fix Rosetta 2 signal delivery bugs |
| **Stage 2: Anti-Cheat (dw-proton)** | `patches/x64/stage2-dwproton/` | Port Linux dw-proton ACE patches |
| **ACE-CORE Support** | `patches/x64/stage2-dwproton/ace-core/` | Support for updated ACE kernel driver |
| **ARM64 CrossOver** | `patches/ARM/` | Patches for CrossOver ARM preview |
| **Runtime (FineWine App)** | `patches/runtime/` | FineWine standalone runtime patches |
| **Graphics Layers** | `patches/dxmt/`, `patches/moltenvk/`, `patches/kosmickrisp/`, `patches/vkd3d-proton/` | Graphics translation fixes |
| **FEX Emulator** | `patches/fex/` | x86/x64 emulation fixes |

---

## Patch Reference

### Stage 1: macOS/Rosetta Fixes (`patches/x64/stage1-macos/`)

These patches fix two critical Rosetta 2 bugs that prevent the VMProtect/TenProtect protector from running.

| Patch | File | Description |
|-------|------|-------------|
| `0000` | `signal_x86_64.c` | **NOP skip fix**: Decodes and skips multi-byte `0F 1F` NOPs that Rosetta 2 incorrectly faults on |
| `0001` | `signal_x86_64.c` | **Privileged instruction fix**: Delivers `EXCEPTION_PRIV_INSTRUCTION` for `mov cr3` instead of `EXCEPTION_ILLEGAL_INSTRUCTION` |
| `0002` | `loader.c` | Fix `cxcompatdb.so` loading by adding `lib64` rpath to `ntdll.so` |
| `0003` | `virtual.c` | Writable/executable page switching for generated code |
| `0004` | `signal_arm64.c` | Shared data page (`0x7ffe0000`) emulation for x64 programs |
| `0005` | `signal_arm64.c` | x18 register repair for third-party ARM64 code |
| `0006` | `dlls/win32u/vulkan.c` | DLL search path ordering for DXMT/DXVK coexistence |
| `0007` | `dlls/dxgi/factory.c` | Wine DXGI built as `winedxgi.dll` for D3D12 with DXMT |
| `0008` | `dlls/win32u/vulkan.c` | Apple GPU reporting (vendor 106b) |
| `0009` | `dlls/winemac.drv/cocoa_window.m` | Launcher transparency: layered window alpha support |
| `0010` | `dlls/dwmapi/dwmapi.c` | `DwmEnableBlurBehindWindow` stub for launcher rounded corners |
| `0011` | `dlls/ntdll/unix/signal_x86_64.c` | Reuse client surfaces on swapchain recreation (DXMT fix) |
| `0012` | `dlls/ntdll/unix/signal_x86_64.c` | `KeCapturePersistentThreadState` stub |
| `0013` | `dlls/ntdll/unix/signal_x86_64.c` | `PsGetProcessPeb` implementation |

**Application Order**: `0000` → `0001` → `0002` → ... → `0013`

---

### Stage 2: dw-proton Anti-Cheat Port (`patches/x64/stage2-dwproton/`)

Ported from [dw-proton](https://dawn.wine/dawn-winery/dwproton) (Dawn Winery) which solved Endfield on Linux.

#### em-backports (17 patches) — `ntoskrnl.exe` kernel exports

| Patch | Function | Type |
|-------|----------|------|
| `0001` | `KeAcquireGuardedMutex` | Implement |
| `0002` | `KeReleaseGuardedMutex` | Implement |
| `0003` | `PsGetProcessSessionId` | Implement |
| `0004` | `PsGetProcessCreateTimeQuadPart` | Implement |
| `0005` | `PsGetThreadProcess` | Implement |
| `0006` | `KeRegisterBugCheckCallback` | Stub |
| `0007` | `KeRegisterBugCheckReasonCallback` | Stub |
| `0008` | `KeDeregisterBugCheckReasonCallback` | Stub |
| `0009` | `MmGetVirtualForPhysical` | Semi-stub |
| `0010` | `PsGetProcessImageFileName` | Implement |
| `0011` | `SeLocateProcessImageName` | Implement |
| `0012` | `PsReferencePrimaryToken` | Implement |
| `0013` | `PsGetContextThread` | Implement |
| `0014` | `create_process_object` fix | Fix |
| `0015` | `SeLocateProcessImageName` follow-up | Fix |
| `0016` | `KeCapturePersistentThreadState` | Stub |
| `0017` | `MmGetPhysicalMemoryRanges` | Implement |
| `0018` | `PsGetProcessPeb` | Implement |

#### misc (4 patches) — Core anti-cheat workarounds

| Patch | File | Description |
|-------|------|-------------|
| `0009` | `dlls/kernel32/module.c` | **int3 stub spoof**: Returns `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` when process is `Endfield.exe` or `EM-Win64-Shipping.exe` |
| `0010` | `dlls/kernel32/module.c` | **Gate**: `needs_int3_hack()` with `PROTON_ENABLE_INT3_HACK=1` override |
| `0011` | `dlls/ntdll/unix/sync.c` | **NtDelayExecution QPC**: Relative waits via `NtQueryPerformanceCounter` |
| `0008` | `dlls/ntoskrnl.exe/ntoskrnl.c` | `KeGetCurrentIrql` stub |

---

### ACE-CORE Support (`patches/x64/stage2-dwproton/ace-core/`)

Added after the October 2026 game update replaced `ACE-BASE.sys` with `ACE-CORE*.sys`.

| Patch | Description | Source |
|-------|-------------|--------|
| `0001` | New `ntoskrnl.exe` imports for ACE-CORE (7 functions) | FineWine |
| `0002` | Driver security cookie update after relocation | `upstream/0006` |
| `0003` | **DriverInit return address kernel bits** (fixes `KeBugCheckEx 0x65636157`) | `dwproton/0004` |
| `0004` | `MmCopyMemory` stub + `MM_COPY_ADDRESS` | `dwproton/0005` |
| `0005` | `DriverExtension->ServiceKeyName` = bare service name | `dwproton/0006` |
| `0006` | `PsGetContextThread` thunk | `dwproton/0008` |
| `0007` | **lsass.exe stub** + start from `wineboot` (ACE-CORE requires it) | `macos/0007` |
| `0008` | Token kernel objects in wineserver | `upstream/0024` |
| `0009` | Directory kernel objects in wineserver | `upstream/0002` |
| `0010` | **MDL/section views**: Keep mapped while locked MDL uses them | `dwproton/0007` + `upstream/0037-0042` |
| `0011` | Parity stubs: `FsRtlGetFileSize`, `PsGetProcessPeb`, etc. | FineWine |
| `0012` | Parity stubs: `Inbv*`, `PsGetProcessExitProcessCalled`, etc. | FineWine |
| `0013` | Align em-backports to current upstream | FineWine |
| `0014` | `PsGetContextThread` 3-arg signature | FineWine |
| `0015` | Real `ObRegisterCallbacks` dispatch | FineWine |
| `0016` | `IoThreadToProcess` for Ob callbacks | FineWine |
| `0017` | Process/thread notify routines implementation | FineWine |
| `0018` | Cross-process Ob notifications (wineserver `IRP_CALL_OB`) | FineWine |
| `0019` | Cross-process load-image notifications (wineserver `IRP_CALL_IMG`) | FineWine |
| `0020` | Stop echoing driver host's own handle opens | FineWine |

---

### ARM64 CrossOver Patches (`patches/ARM/`)

For CrossOver ARM Preview (Wine 11.21).

| Patch | Description |
|-------|-------------|
| `stage1-macos/0000` | `RtlIsEcCode` bounds check (logo freeze fix) |
| `stage1-macos/0008` | `winemac.drv` launcher transparency |
| `stage1-macos/0010` | `configure` drift rebase |
| `stage1-macos/0011` | `RtlWalkFrameChain` NULL func check (world-load crash) |
| `stage1-macos/0012` | `PsGetProcessPeb` (now upstream) |
| `stage1-macos/0013` | Kernel shared page reads |
| `stage1-macos/0014` | `NsiCancelChangeNotification` wait (adapter-list crash) |
| `stage2-dwproton/misc/0008` | `NtDelayExecution` QPC |
| `stage2-dwproton/misc/0009` | int3 stub spoof (x86_64 only) |
| `stage2-dwproton/misc/0010` | int3 gate |
| `stage2-dwproton/misc/0011` | `wdfldr.sys` stubs |
| `stage2-dwproton/ace-core/0003-0006` | ACE-CORE notify routines |
| `stage2-dwproton/ace-core/0015` | `KeCapturePersistentThreadState` |
| `stage2-dwproton/ace-core/0017` | Process/thread notify routines |

---

### FineWine Runtime Patches (`patches/runtime/`)

Patches for the standalone FineWine app's Wine runtime (Wine 12.0-rc1 + FEX-2612).

| Range | Area | Key Patches |
|-------|------|-------------|
| `0001` | MSync | Mach semaphore synchronization |
| `0002` | ARM64 base | x18/low memory workarounds |
| `0003` | Memory | Writable/executable page switching |
| `0004` | Shared page | `0x7ffe0000` emulation |
| `0005` | x18 repair | Third-party ARM64 code |
| `0006` | DLL path | `WINEDLLPATH` for DXMT |
| `0007` | DXGI | `winedxgi.dll` for D3D12 with DXMT |
| `0008` | GPU IDs | Apple GPU reporting |
| `0011` | Full screen | Mac full-screen Spaces |
| `0012` | Shutdown | Force shut down, alive marker |
| `0013` | Alive marker | `.finewine-alive` for prefix tracking |
| `0024` | Per-program bundles | Dock icons, Game Mode |
| `0025` | Camera housing | Display height adjustment |
| `0026` | CJK fonts | Mac font replacements |
| `0029` | CJK DirectWrite | Fallback chains |
| `0031` | Thread creation | `mach_vm_region` stepping |
| `0033` | Display re-scan | Avoid redundant display enumeration |
| `0034` | Memory trace | `FINEWINE_MEMORY_TRACE` logging |
| `0035` | Code map | Lazy commit for ARM64EC code map |
| `0036` | Zero pages | `FINEWINE_ZERO_PAGES` file-backed memory |
| `0037` | ARM64EC ranges | Lazy allocation fix |
| `0040` | MetalFX upscaling | Automatic spatial upscaling |
| `0043` | 32-bit window | 4 GB window at 1 TB |
| `0044` | OpenGL 32-bit | Buffer binding rules |
| `0045` | Memory alloc | Window-confined allocations |
| `0046` | Failed imports | Unmap failed libraries |
| `0047` | Display modes | Emulated modes in Space |
| `0048` | Vulkan 32-bit | `VK_EXT_external_memory_host` |
| `0053` | 32-bit wakeup | Lost wake-up fix |
| `0056` | File panels | `NSOpenPanel`/`NSSavePanel` |
| `0057` | Star Rail | Startup workarounds |
| `0058` | Proton switches | `WINE_HEAP_*`, `WINE_CPU_TOPOLOGY`, etc. |
| `0059` | Game fixes | Per-game compatibility switches |
| `0060` | GStreamer | Media Foundation/DirectShow |
| `0061` | Input method | Chinese IME key handling |
| `0070` | Raw mouse | Windows-sized wheel steps |
| `0095` | Second Vulkan | `FINEWINE_VULKAN_DRIVER=kosmickrisp` |
| `0096` | DXGI swapchains | vkd3d-proton queue support |
| `0097` | winevulkan | Layered API properties init |
| `0098` | Shader overlay | Compilation activity counter |
| `0099` | Streamline DLSS | `FINEWINE_TRUST_FINEWINE_NVNGX` |
| `0103` | Mac controls | AppKit-drawn controls |
| `0107` | Mac menus | `NSMenu` popups and menu bar |
| `0108` | Dock/Notifications | Progress, badges, balloons |
| `0109` | Task dialogs | `TaskDialogIndirect`, color/font panels |
| `0110` | Live controls | Experimental AppKit overlay |
| `0111` | Tab controls | Segmented control tabs |
| `0112` | Combo boxes | Mac menu dropdowns |
| `0113` | Overlay programs | Accessory app for launcher overlays |
| `0114` | IME timeout | Post key to window thread |
| `0115` | Scrolling | 48pt steps, no momentum |
| `0116` | HDR | Swapchain colorspace + metadata |
| `0117` | Shader detail | Compact/Detailed/Off levels |
| `0118` | Privacy refusals | TCC refusal