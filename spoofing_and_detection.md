# Spoofing & Detection — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Active research / implemented
>
> This page documents the detection surfaces Arknights: Endfield's ACE anti-cheat (and its TenProtect/"tpshell" protector) uses to identify Wine, Rosetta 2, and non-Windows environments — and the spoofing techniques this project employs to satisfy them. It covers the Rosetta 2 fingerprint, Wine-only exports, OS version spoofing, the `KiUser*Dispatcher` int3 spoof, `ntoskrnl.exe` kernel-surface backports, and the ACE-CORE integrity checks introduced in late 2026.

---

## 1. Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` / `ACE-CORE*.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

This page focuses on **layers 1 and 2**: the detection mechanisms and the spoofing/emulation work that lets the game launch and run on Apple Silicon under CrossOver Wine.

> **Scope & ethics:** This is compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention. The goal is to let ACE run *uninterrupted*, not to bypass it. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).

---

## 2. Detection Layers

ACE and its protector perform detection at multiple levels. Understanding each layer is essential before applying spoofs.

| Layer | Component | What it detects | Project response |
|-------|-----------|-----------------|------------------|
| **A** | Rosetta 2 | `VirtualApple` CPUID brand, missing AVX-512, translated x86_64 → arm64 | Signal-handler fixes (NOP skip, privileged-instruction classification) |
| **B** | Wine | `wine_get_version`, `wine_get_build_id`, `HKCU\Software\Wine`, `Z:` drive | `HideWineExports`, Windows version spoofing (winecfg) |
| **C** | ACE / tpshell | `KiUserApcDispatcher` / `KiUserCallbackDispatcher` hooks, `ntoskrnl.exe` exports, timing checks | `int3` dispatcher spoof, 17 `ntoskrnl.exe` backports, QPC `NtDelayExecution` |
| **D** | ACE-CORE (late-2026+) | Kernel-image integrity, `DriverInit` return-address bits, `lsass.exe` presence, MDL/section views | Return-address bit-setting, `lsass.exe` stub, MDL implementations |

---

## 3. Layer A — Rosetta 2 Detection Surface

On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2** to arm64. Rosetta reports CPUID vendor `GenuineIntel` (Family 6), so naive vendor checks pass — but there are concrete tells ACE *could* use.

### 3.1 CPUID brand string: `VirtualApple`

CPUID leaves `0x80000002`–`0x80000004` return a brand string containing `VirtualApple` (e.g. `VirtualApple @ 2.50GHz`). This is the single strongest Rosetta tell an x86 process can self-detect.

> ⚠️ **Verifier caution:** Much primary write-up on `VirtualApple` concerns Rosetta 2 for Linux VMs and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via CPUID leaves. The `sysctl.proc_translated == 1` form is a macOS syscall ACE's Windows-side code cannot reach through Wine.

### 3.2 AVX / AVX2 / AVX-512

- **macOS 15 (Sequoia) and later:** AVX and AVX2 are supported under Rosetta 2.
- **AVX-512:** Still unsupported. A binary probing for AVX-512 can detect translation or crash with `SIGILL` ("illegal hardware instruction").
- Residual SIGILL on some AVX2 binaries persists on older macOS versions.

### 3.3 Memory ordering and timing

Apple TSO mode and instruction-timing side channels are theoretically usable, but **no evidence ACE uses them**.

> **Net:** Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today. The actual blocker is Wine's missing `ntoskrnl.exe` surface and the protector's exception-dispatch loop (see [Stage 1: Protector Fault](12-stage1-protector-fault.md)).

---

## 4. Layer B — Wine Fingerprints & OS Spoofing

Real Windows never exports certain symbols; their presence betrays Wine. These are the "free levers" — no rebuild required.

### 4.1 Wine-only exported symbols

| Module | Telltale exports |
|--------|------------------|
| `ntdll` | `wine_get_version`, `wine_get_build_id`, `wine_get_host_version`, `wine_server_call`, `wine_nt_to_unix_file_name`, `wine_server_fd_to_handle`, `__wine_enter_vm86`, `__wine_set_signal_handler` |
| `kernel32` | `wine_get_unix_file_name`, `wine_get_dos_file_name`, `__wine_dll_register_16`, `__wine_dll_unregister_16`, `__wine_kernel_init` |
| legacy | `RegisterServiceProcess`, `OpenVxDHandle` (Win9x/ME-only; never on NT+) |

### 4.2 `HideWineExports` patch

The `ntdll-Hide_Wine_Exports` patch (wine-staging → Proton) filters telltale exports out of `LdrGetProcedureAddress`.

- **Gate:** registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values = `y`, `Y`, `t`, `T`, `1`.
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it's on by default, is unverified — check the bottle and the CrossOver Wine tree.
- ⚠️ **Important context:** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. Export-hiding is **not proven necessary**; it's a cheap thing to *try* (roadmap milestone 2), not a known requirement.

### 4.3 Other environment tells

| Tell | Confidence | Notes |
|------|------------|-------|
| `HKCU\Software\Wine` registry key | medium | |
| `Z:` drive mapping the unix root | medium | Default Wine prefix behavior |
| ACE enumerating these for Endfield | unproven | No ACE disassembly confirms which checks fire |

### 4.4 OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

| Value | Wine built-in |
|-------|---------------|
| `CurrentMajorVersionNumber` | 10 |
| `CurrentMinorVersionNumber` | 0 |
| `CurrentVersion` | 10.0 |
| `CurrentBuild` / `CurrentBuildNumber` | 19045 (Win10) / 22000 (Win11) |
| `ProductName` | Windows 10 / Windows 11 |
| `CSDVersion` | Service Pack |

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. **Free to try** (roadmap milestone 2). Open question: which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

```bash

# Example: set HideWineExports inside the bottle (no rebuild)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f
```bash

---

## 5. Layer C — ACE / tpshell Detection

This is the core of the port. These are the actual Wine patches that make Endfield launch on Linux (dw-proton), ported to CrossOver's Wine 11.0.

### 5.1 The `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1)
    {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, '/')))  name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\t\n"
        "int3\t\n"
        "int3\t\n"
        "int3\t\n");
}

# endif

```python

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

**Mechanism:** ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

- **Guarded by `#ifdef __x86_64__`.** Only compiles into an x86_64 Wine build (the Rosetta-translated build). A native arm64 CrossOver Wine would **not** contain it.
- **Gated by `needs_int3_hack()`**, matching a process whose image name ends in `Endfield.exe` OR `EM-Win64-Shipping.exe`, or force-enabled with `PROTON_ENABLE_INT3_HACK=1`.

> ⚠️ **Correction:** The `/* workaround for tpshell */` comment was in the original spoof patch and was **deleted** when the gate patch replaced it with `needs_int3_hack()`. Do not grep current sources for it.

### 5.2 `ntoskrnl.exe` backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

| # | Function | Status |
|---|----------|--------|
| 1 | `KeAcquireGuardedMutex` | implement |
| 2 | `KeReleaseGuardedMutex` | implement |
| 3 | `PsGetProcessSessionId` | implement |
| 4 | `PsGetProcessCreateTimeQuadPart` | implement |
| 5 | `PsGetThreadProcess` | implement |
| 6 | `KeRegisterBugCheckCallback` | stub |
| 7 | `KeRegisterBugCheckReasonCallback` | stub |
| 8 | `KeDeregisterBugCheckReasonCallback` | stub |
| 9 | `MmGetVirtualForPhysical` | semi-stub |
| 10 | `PsGetProcessImageFileName` | implement |
| 11 | `SeLocateProcessImageName` | implement |
| 12 | `PsReferencePrimaryToken` | implement |
| 13 | `PsGetContextThread` | implement |
| 14 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 15 | `SeLocateProcessImageName` follow-up fix | fix |
| 16 | `KeCapturePersistentThreadState` | stub |
| 17 | `MmGetPhysicalMemoryRanges` | implement |

### 5.3 `NtDelayExecution` via QPC timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
