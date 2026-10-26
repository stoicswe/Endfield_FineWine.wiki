# The Working Solution — How Endfield Runs on Apple Silicon

> **Status:** ✅ **Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3), M3 / macOS 26.5, and base M4 (16 GB, playable with memory constraints).  
> **Last updated:** 2026-09-23  
> **Related:** [Installation Guide](../installation.md) · [Graphics & Performance](../graphics-performance.md) · [Troubleshooting](../troubleshooting.md) · [Technical Deep Dive](../technical.md)

---

## Overview

Arknights: Endfield was universally considered impossible to run on macOS — CodeWeavers rated it **"Installs, Will Not Run"** and the community consensus was that CrossOver + Endfield could not work. This project is the **first known working setup**, achieved by solving three independent blocking layers:

| Layer | Component | Status |
|-------|-----------|--------|
| **1. Protector** | VMProtect / TenProtect ("tpshell") in `EndfieldBase.dll` | ✅ Fixed |
| **2. Anti-Cheat** | ACE (Anti-Cheat Expert) — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` / `ACE-CORE*.sys` | ✅ Fixed |
| **3. Graphics** | Unity IL2CPP rendering via DirectX 11 → Metal translation | ✅ Working |

The solution combines **two novel Rosetta 2 signal-handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver — all without modifying the game, bypassing anti-cheat, or redistributing proprietary binaries.

---

## Architecture at a Glance

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE*.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

---

## 1. The Two Novel Rosetta 2 Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler). They correct bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Fix 1: Rosetta Faults on Multi-Byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (e.g., `0F 1F C1` = `nop ecx`). On real x86 hardware these are valid no-ops. Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, triggering Wine's SEH exception handling. This caused an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.
- **Fix:** When an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing. The protector runs, ACE loads, and the game proceeds to the anti-cheat stage.

```c
// In segv_handler, TRAP_x86_PRIVINFLT case:
case 0x1F:  // 0F 1F /0 — multi-byte NOP
    // Decode modrm, optional SIB, optional displacement
    // Advance RIP by instruction length
    // No side effects — semantically exact skip
    break;
```text

### Fix 2: Rosetta Mis-classifies Privileged Instructions (`mov reg, cr3`)

- **Problem:** The ACE kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 or Linux KVM/Wine, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Under Rosetta 2, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this to `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely. The kernel driver initializes and the game reaches the login screen.

```c
// In segv_handler, before default illegal-instruction path:
if (is_privileged_instr(faulting_rip)) {
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
}
```html

> **Both are general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083). They are worth upstreaming to CodeWeavers.

---

## 2. The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0:

### 2.1 `ntoskrnl.exe` Backports (17 Kernel Routines)

ACE communicates with its Windows kernel driver which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

| Category | Functions |
|----------|-----------|
| **Guarded mutex** | `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`, `KeTryToAcquireGuardedMutex` |
| **Process/thread metadata** | `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsGetProcessPeb`, `PsGetCurrentThreadTeb` |
| **Token & security** | `PsReferencePrimaryToken`, `PsDereferencePrimaryToken`, `SeQueryInformationToken` |
| **Bug check callbacks** | `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback` |
| **Memory & thread tracking** | `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `MmCopyMemory`, `PsGetContextThread`, `KeCapturePersistentThreadState` |
| **IPI & affinity** | `KeIpiGenericCall`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex` |
| **Object management** | `ObDereferenceObjectDeferDelete`, `IoThreadToProcess` |
| **Driver init fixes** | `create_process_object` fix, `DriverExtension->ServiceKeyName` fix, security cookie after relocation |
| **Misc** | `KeGetCurrentIrql`, `FsRtlGetFileSize`, `KdChangeOption` |

### 2.2 `KiUser*Dispatcher` int3 Spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

```c
// In dlls/kernel32/module.c, get_proc_address():

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\n\tint3\n\tint3\n\tint3\n\t");
}
```python

- **Guarded by `#ifdef __x86_64__`** — only compiles into an x86_64 Wine build (the Rosetta-translated build we use).
- **Gated by `needs_int3_hack()`** — matches processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, or force-enabled via `PROTON_ENABLE_INT3_HACK=1`.

### 2.3 `NtDelayExecution` via QPC Timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

```c
// In dlls/ntdll/unix/sync.c, relative-wait branch:
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  // QPC 100ns ticks → µs
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

### 2.4 ACE-CORE Regression Fixes (Oct 2026)

A late-2026 game update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborted during `DriverEntry` with `KeBugCheckEx 0x65636157` ("Wace"). The fix required:

1. **`DriverInit` return-address kernel bits** — ACE-CORE inspects the driver-init return address and bug-checks if bits 48–63 are clear (user space). The patch ORs `0xFFFF800000000000` into the return address on the stack before jumping to `DriverInit`.
2. **`lsass.exe` stub** — ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` when none exists. Stock CrossOver 26.3 / Wine 11.0 has no `lsass.exe`; we add a stub started from `wineboot`.
3. **MDL/section-view implementations** — `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MmUnlockPages`, `MmBuildMdlForNonPagedPool`, `MmUnmapLockedPages` + `dwproton/0007` (keep section views mapped while a locked MDL uses them).
4. **Real notify routines** — `PsSetCreateProcessNotifyRoutineEx`, `PsSetCreateThreadNotifyRoutine`, `PsSetLoadImageNotifyRoutineEx`, `ObRegisterCallbacks` (in-process + cross-process via wineserver), `IoThreadToProcess`.

> **Result:** The `0x65636157` bug check is fixed and the game launches. A later `0x65636154` ("Tace") watchdog remains but is **cosmetic** — the user-mode ACE path keeps the game fully playable. See [14-ace-core-regression.md](../project-information/14-ace-core-regression.md) for full analysis.

---

## 3. Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Our scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`**, ensuring D3DMetal initializes correctly.

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```python

---

## 4. Graphics Translation Pipeline

### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **Mods (EFMI)** | ✅ Loads and works |

> **GPTK4 is highly recommended.** The performance gains documented here (120 FPS, 50% RAM reduction) were achieved with the GPTK4 patch installed. Without GPTK4, you may see significantly worse performance and shader translation issues.

```json
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D11-to-Metal translation layer)
       │ (Thin, direct DX11 → Metal API mapping)
       ▼
Metal Framework / Apple Silicon GPU
```json

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|
