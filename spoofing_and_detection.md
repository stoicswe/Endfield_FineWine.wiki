# Spoofing and Detection — Engineering Reference

> **In this page:** How the Endfield_FineWine patches allow **Arknights: Endfield**'s ACE anti-cheat to run uninterrupted on Apple Silicon macOS by spoofing the environment, emulating kernel APIs, and fixing Rosetta 2 translation bugs. This is the engineering reference for the anti-cheat bypass — the *what* and *why* behind the patches.

---

## 1. The Problem: ACE Anti-Cheat on macOS

**Arknights: Endfield** uses **ACE (Anti-Cheat Expert)** — a rebrand of Tencent's TenProtect — which consists of:

- A user-mode injection (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`)
- A Windows kernel driver (`ACE-BASE.sys`, later `ACE-CORE*.sys`)

On macOS under CrossOver Wine, the game was universally unrunnable because:

1. **VMProtect/TenProtect protector** (`EndfieldBase.dll`) triggered an infinite exception loop.
2. **ACE** detected the Wine/Rosetta environment and aborted with "driver error 13".
3. **Graphics translation** (DirectX 11/12 → Metal) failed.

The solution is a combination of **four spoofing/detection techniques** plus **two Rosetta 2 bug fixes**.

> **Bottom line:** We do **not** disable anti-cheat. We adjust the CrossOver environment so ACE's own services run uninterrupted — the same compatibility category as Valve's Proton on Linux.

---

## 2. The Spoofing Techniques

### 2.1 KiUser\*Dispatcher int3 Spoof (`kernel32.dll`)

**What ACE does:** The TenProtect shell (`EndfieldBase.dll`) resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to hook them and detect debuggers/Wine.

**The spoof:** In `dlls/kernel32/module.c`, when the process is `Endfield.exe` (or `EM-Win64-Shipping.exe`) and the requested function is one of the two dispatcher names, we return a naked `int3` stub instead of Wine's real dispatcher.

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

// In get_proc_address():

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```python

**Why it works:** The four `0xCC` breakpoints satisfy the protector's hook without exposing real dispatcher addresses. This defeats the TenProtect dispatcher probe and allows ACE initialization to proceed.

> ⚠️ **Arch caveat:** This patch is `#ifdef __x86_64__` — it only compiles into an x86_64 Wine build (i.e., the Rosetta 2 translated build). A native arm64 CrossOver would need a `brk #0` ARM equivalent.

### 2.2 ntoskrnl.exe Kernel Backports (17 functions)

**What ACE does:** ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) calls standard NT kernel exports that stock Wine does not implement.

**The spoof:** We backport implementations and stubs for 17 `ntoskrnl.exe` functions:

| Category | Functions |
|---|---|
| Guarded mutex | `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex` |
| Process/session | `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsReferencePrimaryToken`, `PsGetContextThread` |
| Bug checks | `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback` |
| Memory | `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges` |
| Thread state | `KeCapturePersistentThreadState` |

These are ported from the Linux **dw-proton** project and applied to CrossOver's Wine 11.0.

> **Note:** A late-2026 ACE update added 7 new imports (`PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, etc.) — these are handled by the `ace-core/` patch series.

### 2.3 NtDelayExecution QPC Timing (`ntdll.so`)

**What ACE does:** ACE performs timing checks sensitive to sleep granularity. Under Rosetta 2 + MSync, relative waits can diverge enough to trip anti-cheat timeouts.

**The spoof:** Reimplement relative (negative timeout) waits using high-resolution `QueryPerformanceCounter` spin loops:

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;  /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if ( select( 0, NULL, NULL, NULL, &tv ) != -1 ) break;
    }
}
```yaml

This matches the Linux dw-proton fix and keeps ACE's timing checks satisfied.

### 2.4 Environment Spoofing (Free Levers)

These are **no-rebuild** configuration changes you can try:

- **Windows version spoof:** `winecfg` → set Windows 11 Pro (writes `CurrentVersion` registry keys).
- **Hide Wine exports:** `reg add "HKCU\Software\Wine" /v HideWineExports /d Y` — filters telltale exports (`wine_get_version`, etc.) from `LdrGetProcedureAddress`.
- **DLL overrides:** `WINEDLLOVERRIDES="d3dcompiler_47=n,b"` (safe; the game ships its own compiler).

> On Linux, ACE tolerates Wine's fingerprints — dw-proton does no export hiding. Whether macOS needs these is empirical.

---

## 3. The Two Rosetta 2 Bug Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` and are **general CrossOver-on-Apple-Silicon bugs** worth upstreaming to CodeWeavers.

### 3.1 Multi-byte NOP (`0F 1F`) Skip

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`) by the hundreds of thousands. Rosetta 2 erroneously raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`) on them, triggering an infinite SEH recursive fault loop and stack overflow.

**Fix:** In `handle_cet_nop`, add a `case 0x1F` that decodes the instruction length (modrm + optional SIB + displacement) and advances `RIP` past the NOP.

```c
case 0x1F: {
    /* decode multi-byte NOP length */
    BYTE modrm = context->Rax & 0xC7;  /* simplified */
    /* ... full decoding logic ... */
    context->Rip += instr_len;
    return TRUE;
}
```html

**Result:** VMProtect executes smoothly; the protector runs and ACE loads.

### 3.2 Privileged Instruction (`mov cr3`) Classification

**Problem:** ACE's driver reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. On real x86, this causes a `#GP` → Wine delivers `EXCEPTION_PRIV_INSTRUCTION`, which ACE expects. Under Rosetta 2, the same instruction generates an *invalid opcode* fault → Wine delivers `EXCEPTION_ILLEGAL_INSTRUCTION`, and ACE aborts with "driver error 13".

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`.

```c
if (is_privileged_instr(context->Rip))
    handle_exception(context, EXCEPTION_PRIV_INSTRUCTION, 0);
else
    handle_exception(context, EXCEPTION_ILLEGAL_INSTRUCTION, 0);
```html

**Result:** ACE's anti-VM check passes completely.

---

## 4. Module Swap Architecture

Instead of rebuilding the entire CrossOver app, we **swap only three core modules** into a copy of `CrossOver.app`:

| Module | Location | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dlopens `cxcompatdb.so` at startup to apply the graphics backend. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our minimal build's `ntdll.so` lacked the correct rpath, causing silent failure and fallback to wined3d (error `80004005`).

**Fix:** Inject `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This is now automated in `scripts/swap-into-crossover.sh`.

---

## 5. Graphics Translation and Anti-Cheat

The graphics backend choice does **not** affect ACE initialization, but it affects whether the game renders after anti-cheat passes.

| Backend | Flag | Anti-Cheat Safe? | Notes |
|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ | D3D11 → Metal directly; recommended |
| **D3DMetal** | `-force-d3d11` | ✅ | GPTK4 path; works but higher RAM |
| **DXVK** | `-force-d3d11` | ✅ | Extra Vulkan hop; no DLSS |
| **DirectX 12** | (default) | ❌ | `vkd3d` can't compile DXIL → white screen |

> **Key rule:** The game defaults to DirectX 12, which fails under CrossOver. Always launch with **"-force-d3d11"** (via the Gryphline launcher's dropdown) or set the bottle backend to DXMT.

---

## 6. Detection and Evasion Summary

| Layer | What ACE Detects | Our Countermeasure |
|---|---|---|
| **Protector** (VMProtect/TenProtect) | Exception-based control flow, dispatcher hooks | `0F 1F` NOP skip + `KiUser*Dispatcher` int3 spoof |
| **Kernel driver** | Missing NT kernel exports | 17 `ntoskrnl.exe` backports + `ace-core` series |
| **Timing** | Sleep granularity, QPC loops | `NtDelayExecution` QPC reimplementation |
| **Environment** | Wine exports, Rosetta fingerprint | `HideWineExports`, Windows version spoof, privileged-instruction fix |
| **Graphics** | DirectX 12 (unsupported) | Force DirectX 11 via launcher or `-force-d3d11` |

---

## 7. Troubleshooting

### ACE "driver error 13" comes back

Verify the patched `ntdll.so`/`ntoskrnl.exe` are loading — you launched the **patched** app, not the stock CrossOver.

### White screen after a game update

The game reset its renderer to DirectX 12. Re-select **"Launch with DirectX 11"** in the Gryphline launcher.

### `KeBugCheckEx 0x65636157` (ACE-CORE regression)

The `ace-core/` patch series (ported from `mary-ext/crossover-wine-endfield`) fixes this by setting kernel bits on the `DriverInit` return address and shipping an `lsass.exe` stub.

### Game runs but `KeBugCheckEx 0x65636154` ("Tace") fires

This is a cosmetic kernel-component watchdog timeout. The user-mode ACE path keeps the game playable. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) for the full analysis.

### Launcher crashes (`QtWebEngineProcess.exe` error `0xe0000008`)

This is a Chromium-under-Wine renderer issue, unrelated to ACE. Use the direct `wine --cx-app` path to start the launcher. See [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md).

---

## 8. References

- **[13-working-solution.md](project-information/13-working-solution.md)** — The full working solution.
- **[14-ace-core-regression.md](project-information/14-ace-core-regression.md)** — ACE-CORE driver analysis.
- **[02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md)** — Patch-level inventory.
- **[07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md)** — Rosetta detection surface.
- **[patches/README.md](patches/README.md)** — The Wine patch inventory and licensing.
- **[scripts/swap-into-crossover.sh](../scripts/swap-into-crossover.sh)** — The module swap automation.

---

> **Ethics note:** This is compatibility work in the same category as Valve's Proton — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours.
