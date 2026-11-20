# Spoofing and Detection

> **Section:** Engineering Reference  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** Documented — reflects the working solution as of CrossOver 26.3 / Wine 11.0  
> **Related projects:** [FineWine (standalone)](../README.md#finewine-standalone) · [FineWine Patcher](../README.md#finewine-patcher)

---

## Overview

Running Arknights: Endfield on Apple Silicon macOS requires the game to believe it is executing on a genuine Windows PC. The game's protection stack — **VMProtect/TenProtect ("tpshell")** in `EndfieldBase.dll` and the **ACE (Anti-Cheat Expert)** anti-cheat — actively probes the environment for signs of emulation, virtualization, or Wine. If any probe fails, the game refuses to launch or crashes during initialization.

This page documents the **spoofing and detection surface** relevant to Endfield_FineWine:

1. What the game and ACE check (detection vectors).
2. How the patched Wine build spoofs or neutralizes those checks.
3. What remains detectable, and why some detections cannot be fixed in user space.

> **Scope & ethics:** This is compatibility work in the same category as Valve's Proton on Linux. Nothing here bypasses anti-cheat; the patches change the Wine environment so the game's own anti-cheat services run uninterrupted. Using this software is your choice and the risk is yours. See the [repository README](../README.md) for the full scope and ethics statement.

---

## Detection Layers

Endfield's protection operates in three layers, each with its own detection surface:

| Layer | Component | What it detects | Fix status |
|-------|-----------|-----------------|------------|
| **Protector** | VMProtect/TenProtect ("tpshell") in `EndfieldBase.dll` | Wine exception dispatch, dispatcher addresses, memory layout | ✅ Patched (stage 1) |
| **Anti-cheat** | ACE (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) | Missing `ntoskrnl.exe` exports, timing anomalies, dispatcher hooks | ✅ Patched (stage 2) |
| **Platform** | Rosetta 2 (x86_64 → ARM64 translation) | `VirtualApple` CPUID brand, missing AVX-512, signal delivery differences | ⚠️ Partially mitigated |

The fixes live in the custom Wine build that gets swapped into CrossOver. They are **user-space only**: no kernel extensions, no driver loading, no modification of the game binary.

---

## 1. Rosetta 2 Detection Surface

On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2**. Rosetta reports a mostly genuine Intel CPUID, but several tells remain that a determined anti-cheat could use.

### 1.1 CPUID brand string (`VirtualApple`)

CPUID leaves `0x80000002`–`0x80000004` return the processor brand string. Under Rosetta 2 this reads:

```text
VirtualApple @ 2.50GHz
```text

This is the strongest Rosetta-specific tell an x86 process can self-detect. A real gaming CPU never reports `VirtualApple`.

- **Confidence:** High — confirmed via `machdep.cpu.brand_string` and CPUID leaf inspection.
- **Mitigation:** None in the current patch set. ACE does not appear to key on this string for Endfield, but it remains a theoretical detection vector.
- **Note:** Do not confuse this with Linux/VM Rosetta surfaces (`/proc/cpuinfo`, `sysctl.proc_translated`). Those are not reachable from ACE's Windows-side code under Wine.

### 1.2 AVX / AVX2 / AVX-512

Rosetta 2 did not support AVX/AVX2 before macOS 15 (Sequoia), raising `SIGILL` on those instructions. macOS 15 added AVX and AVX2 support, but **AVX-512 remains unsupported**. A binary that probes for AVX (present on essentially every real gaming CPU) can detect translation or crash on unsupported instructions.

- **Confidence:** High — confirmed, with the AVX-512 caveat.
- **Mitigation:** CrossOver's `wine` wrapper exports `ROSETTA_ADVERTISE_AVX=1` by default, so Wine reports AVX capability to the game. No additional spoofing is applied.

### 1.3 Memory ordering and timing

Apple Silicon uses a weaker memory model than x86 TSO. FEX (used by FineWine standalone) and Rosetta both handle this, but instruction-timing side channels are theoretically usable for detection. There is **no evidence** ACE uses them for Endfield.

---

## 2. Wine Environment Fingerprints

Wine exports a set of symbols and registry keys that real Windows never has. Their presence is the primary way software detects Wine.

### 2.1 Telltale exported symbols

Real Windows does not export these; their presence in `ntdll.dll`, `kernel32.dll`, etc. betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler

kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init

legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```html

### 2.2 `HideWineExports`

The wine-staging `ntdll-Hide_Wine_Exports` patch filters these symbols out of `LdrGetProcedureAddress`. It is gated by the registry value:

```html
HKCU\Software\Wine\HideWineExports = Y   (or per-app under AppDefaults\<app.exe>)
```yaml

- **Status in Endfield_FineWine:** Not applied by default. dw-proton does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. Export hiding is a **free lever to try** (no rebuild required), but it is not a known requirement for this game.
- **How to try it:** See the [spoofing levers](#free-spoofing-levers-no-rebuild) section below.

### 2.3 Other environment tells

| Tell | Description | Confidence |
|------|-------------|------------|
| `HKCU\Software\Wine` registry key | The Wine configuration hive itself | Medium |
| `Z:` drive | Maps the Unix root into the Windows namespace (default Wine prefix behavior) | Medium |
| `wine_get_version` | Exported from `ntdll.dll` | High |

Whether ACE enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

---

## 3. Windows / OS Version Spoofing

ACE and the protector read the Windows version through `RtlGetVersion` / `RtlGetNtVersionNumbers`, which read:

```text
HKLM\Software\Microsoft\Windows NT\CurrentVersion
  CurrentMajorVersionNumber
  CurrentMinorVersionNumber
  CurrentVersion
  CurrentBuild
  CurrentBuildNumber
  ProductName
  CSDVersion
```yaml

Wine's built-in tables report:
- Windows 10: `10.0` build `19045`
- Windows 11: `10.0` build `22000`

`RtlGetNtVersionNumbers` applies `(0xF0000000 | dwBuildNumber)`.

### 3.1 Recommended configuration

The Endfield bottle is created as **Windows 11 64-bit**. This is set during bottle creation (`scripts/create-bottle.sh`) and can be verified or changed via CrossOver's bottle settings or `winecfg`.

```bash

# Check the current Windows version reported to the game

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" reg query "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion"
```bash

- **Free to try:** Changing the Windows version requires no rebuild (roadmap milestone 2).
- **Open question:** Which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Windows 11 build plus matching `ProductName`?

---

## 4. ACE Anti-Cheat Detection & Evasion

ACE is Tencent's Anti-Cheat Expert, a rebrand of TenProtect ("TP"). It ships a user-mode component and, on native Windows, a kernel driver (`ACE-BASE.sys`). Wine cannot load a real Windows kernel driver, so Endfield must use ACE's **user-mode-capable path**. That user-mode code still calls Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

### 4.1 The dw-proton fix set

Linux's dw-proton (Dawn Winery) solved ACE execution under Proton. Endfield_FineWine ports these patches to CrossOver's Wine 11.0:

| Patch family | Component | Purpose |
|--------------|-----------|---------|
| **int3-stub spoof** | `dlls/kernel32/module.c` | Defeat ACE's dispatcher-hook / environment probe |
| **ntoskrnl.exe em-backports** | `dlls/ntoskrnl.exe/` | Implement/stub kernel functions ACE calls |
| **`NtDelayExecution` QPC** | `dlls/ntdll/unix/sync.c` | Timing-sensitive sleep reimplementation |

### 4.2 int3 dispatcher spoof (`tpshell` workaround)

**tpshell** (the VMProtect/TenProtect shell loader in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return a naked `int3` (`0xCC`) stub, satisfying the hook without exposing real dispatcher addresses.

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
        if ((p = wcsrchr(name, L'/')))  name = p + 1;
        if ((p = wcsrchr(name, L'\\'))) name = p + 1;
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

And in `get_proc_address()`:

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

**Key constraints:**
- **`#ifdef __x86_64__`-guarded.** The hack only compiles into an x86_64 Wine build. A native arm64 CrossOver Wine would **not** contain it; an x86_64 Wine under Rosetta 2 **would**.
- **Process-name gate.** Matches `Endfield.exe` or `EM-Win64-Shipping.exe`. Force-enable with `PROTON_ENABLE_INT3_HACK=1`.
- **Arch-fragile.** On ARM, `asm("int3")` is meaningless; an ARM equivalent (`brk #0`-style) would need to be written from scratch.

> **Correction:** The original patch carried the comment `/* workaround for tpshell */`. That comment was **removed** in current dw-proton code (`11.0-7`) when the patch was refactored. Do not grep live sources for it.

### 4.3 `ntoskrnl.exe` em-backports (17 functions)

ACE communicates with its kernel driver and expects standard NT kernel exports. Stock Wine leaves many unimplemented. The backports implement or stub:

| Function | Status |
|----------|--------|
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
| `PsGetContextThread` | implement |
| `KeCapturePersistentThreadState` | stub |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetProcessPeb` | implement |
| `create_process_object` fix | fix in `ntoskrnl.c` |

`create_process_object` is the only process-creation patch and is the one most likely to conflict with CrossOver's `winecx` fork.

### 4.4 `NtDelayExecution` via QPC timing

ACE performs timing checks sensitive to sleep
