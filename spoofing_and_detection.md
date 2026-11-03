# Spoofing and Detection

## Overview

This page documents the **spoofing and detection** techniques used in Endfield_FineWine to satisfy Arknights: Endfield's anti-cheat (ACE) and protector (VMProtect/TenProtect "tpshell") while running under CrossOver Wine on Apple Silicon macOS. The project combines **two novel Rosetta 2 bug fixes**, a port of the Linux **dw-proton** anti-cheat patches, and surgical module replacement into CrossOver.

> **Note:** The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 1. Problem Statement

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert)** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The solution requires **environment spoofing** at multiple layers — Rosetta 2 translation, Wine environment fingerprints, and OS version presentation — plus **kernel-surface patches** to emulate missing Windows APIs that ACE expects.

---

## 2. Rosetta 2 Detection Surface

### 2.1 `VirtualApple` CPUID Brand String

Rosetta 2 translates x86_64 → arm64 and reports a CPUID vendor string of `GenuineIntel`, but the brand string contains `VirtualApple`:

```html
CPUID leaves 0x80000002–0x80000004 → "VirtualApple @ 2.50GHz"
```html

This is the **single strongest Rosetta tell** an x86 process can self-detect. However, ACE's Windows-side code under Wine cannot reach `/proc/cpuinfo` or `sysctl.proc_translated` — these are macOS syscalls not exposed through the Wine translation layer. The `VirtualApple` tell matters to CrossOver's own tooling, not ACE directly.

> **Confidence:** high — confirmed against primary write-ups, but ACE's Windows code cannot reach this surface.

### 2.2 AVX / AVX2 / AVX-512 Support

- **AVX/AVX2** were unsupported under Rosetta 2 before macOS 15 (Sequoia), raising `SIGILL` ("illegal hardware instruction").
- **macOS 15 added AVX and AVX2** support, but **AVX-512 is still unsupported**.
- A binary probing for AVX (present on any real gaming CPU) can detect translation or crash.

> **Confidence:** high — confirmed, with the AVX-512 caveat added by the verifier.

### 2.3 Memory Ordering & Instruction Timing

Apple's TSO (Total Store Order) mode and instruction-timing side channels are theoretically usable, but **no evidence ACE uses them**. These are low-priority concerns compared to the concrete fingerprint surfaces above.

---

## 3. Wine Environment Fingerprints

### 3.1 Tell-Tale Exported Symbols

Real Windows never exports these; their presence betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```html

### 3.2 `HideWineExports` Registry Patch

Filters the telltale exports out of `LdrGetProcedureAddress`:

- **Gate:** registry `HKCU\Software\Wine` value `HideWineExports` (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values = `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`).
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it's on by default, is unverified — check the bottle and the CrossOver Wine tree.
- **dw-proton does NOT hide Wine exports** for Endfield — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try* (roadmap milestone 2), not a known requirement.

> **Confidence:** high — confirmed against wine-staging code and hexacorn's detection research.

### 3.3 `RtlGetVersion` / `RtlGetNtVersionNumbers`

Reads `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```html
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
```html

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. **Free to try** (roadmap milestone 2). Open question: which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

> **Confidence:** high — confirmed in `dlls/ntdll/version.c`.

---

## 4. The int3-stub Hack (KiUser*Dispatcher Spoof)

### 4.1 Mechanism

ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

> **tpshell** = Tencent/ACE `tp` shell loader.

### 4.2 Code (verbatim from `11.0-7`)

In `dlls/kernel32/module.c`:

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

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\tint3\t\tint3\t\tint3"); }

# endif

```python

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 ||
         strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function);
      return (FARPROC)&int3_stub; }

# endif

```python

### 4.3 Arch Guard

- **`#ifdef __x86_64__`** — the hack only compiles into an **x86_64** Wine build.
- A native arm64 CrossOver Wine would **not** include it; an x86_64 Wine under Rosetta 2 **would**.
- Gated by `needs_int3_hack()`, matching a process whose image name ends in **`Endfield.exe`** OR **`EM-Win64-Shipping.exe`** (via `wcsicmp`), or force-enabled with **`PROTON_ENABLE_INT3_HACK=1`**.

> **Confidence:** high — verified against current `11.0-7` sources.

### 4.4 Why It Works (Hypothesis)

The int3 stub short-circuits tpshell's computation of a branch target from the dispatcher's contents/address. Under Wine, the real dispatchers differ from Windows in both address and prologue bytes, so tpshell derives a *wrong constant target* (the shape of `0x6CD268`). The int3 stub provides a controlled breakpoint the protector expects to catch in its own SEH.

---

## 5. Ntoskrnl.exe Backports (Em-Backports)

### 5.1 17 Kernel Routines Ported from dw-proton

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

| Function | Status |
|---|---|
| `KeAcquireGuardedMutex` | implement |
| `KeReleaseGuardedMutex` | implement |
| `PsGetProcessSessionId` | implement |
| `PsGetProcessCreateTimeQuadPart` | implement |
| `PsGetThreadProcess` | implement |
| `KeRegisterBugCheckCallback` | stub |
| `KeRegisterBugCheckReasonCallback` | stub |
| `KeDeregisterBugCheckReasonCallback` | stub |
| `MmGetVirtualForPhysical` | semi-stub |
| `PsGetProcessImageFileName` | implement |
| `SeLocateProcessImageName` | implement |
| `PsReferencePrimaryToken` | implement |
| `PsGetContextThread` | implement (no arch `#ifdef`) |
| `create_process_object` fix | fix in `ntoskrnl.c` |
| `SeLocateProcessImageName` follow-up fix | fix |
| `KeCapturePersistentThreadState` | stub |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetProcessPeb` | implement |

> **Confidence:** high — verified against `11.0-7`'s `ntoskrnl.exe.spec`.

### 5.2 `NtDelayExecution` via QPC

Reimplements relative waits using `NtQueryPerformanceCounter` + busy-`select()`:

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```sql

> **macOS concern:** validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [08](08-risks-unknowns-open-questions.md)).

> **Confidence:** high — confirmed verbatim from patch.

---

## 6. Detection and Avoidance Strategies

### 6.1 Free User-Space Spoofs (No Rebuild)

Roadmap milestone 2 experiments:

```bash
1. winecfg  →  set Windows version to Windows 10 (or 11)

# writes CurrentVersion keys

2. reg add "HKCU\Software\Wine" /v HideWineExports /d Y

# inside the bottle, via wine reg

# or per-app: HKCU\Software\Wine\AppDefaults\Endfield.exe

3. retest Endfield; compare failure signature to the milestone-1 baseline

If ACE progresses further → blocker is environment detection.
If it aborts identically → blocker is the kernel-API surface (needs the [02](02-dwproton-ace-patches.md) patches).
```json

### 6.2 When Rebuild is Necessary

If free spoofs don't suffice, the full patch set must be built and deployed:

1. **Build patched Wine** (`scripts/build-wine.sh all`)
2. **Swap modules into CrossOver** (`scripts/swap-into-crossover.sh`)
3. **Re-sign and de-quarantine** the patched app
4. **Create bottle and install game** (`scripts/create-bottle.sh`)
5. **Launch with `-force-d3d11`** from the Gryphline launcher

> **Confidence:** high — this is the proven deployment pipeline.

---

## 7. Practical Examples

### 7.1 Applying the int3-stub Hack

```bash

# Build patched Wine with the int3 spoof

./scripts/build-wine.sh all

# Or apply patches manually

git apply patches/x64/stage2-dwproton/misc/0009-int3-stub.patch
git apply patches/x64/stage2-dw
