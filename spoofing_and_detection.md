# Spoofing and Detection

> **Engineering Reference** — how Arknights: Endfield's protection stack (VMProtect/TenProtect "tpshell" and ACE anti-cheat) probes the environment, which probes Wine-on-macOS fails, and the spoofs and emulations that make the game run. This page is the map; the per-subsystem deep dives are linked throughout.

The Endfield_FineWine project does **not** bypass anti-cheat. It adjusts the CrossOver/Wine environment so ACE's own checks pass — the same category of compatibility work as Valve's Proton on Linux. Every spoof described here is a *faithful emulation of what Windows would report*, not a defeat of a security control. See the [README scope note](https://github.com/stoicswe/Endfield_FineWine#scope--ethics) and [LICENSE](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE).

---

## 1. The detection stack at a glance

Endfield is blocked by **three independent layers**, each of which probes the environment differently:

| Layer | Component | What it probes | Where the fix lives |
|---|---|---|---|
| **Protector** | VMProtect/TenProtect "tpshell" (`EndfieldBase.dll`) | CPU instruction decoding, exception dispatch, `KiUser*Dispatcher` addresses | [`patches/x64/stage1-macos/`](https://github.com/stoicswe/Endfield_FineWine/tree/main/patches/x64/stage1-macos) |
| **Anti-cheat (user-mode)** | ACE (`ACE-Base64.dll`, `ACE-Service64.exe`) | `ntoskrnl.exe` exports, timing, OS version, Wine exports | [`patches/x64/stage2-dwproton/`](https://github.com/stoicswe/Endfield_FineWine/tree/main/patches/x64/stage2-dwproton) |
| **Anti-cheat (kernel)** | `ACE-CORE*.sys` driver | `DriverInit` return address, `lsass.exe` presence, MDLs, notify routines | [`patches/x64/stage2-dwproton/ace-core/`](https://github.com/stoicswe/Endfield_FineWine/tree/main/patches/x64/stage2-dwproton/ace-core) |

The layers are ordered: the protector runs **before** ACE loads, and ACE's kernel driver runs **after** its user-mode component. A failure in an earlier layer hides every later one — which is why the project's investigation was staged ([docs/10](project-information/10-milestone-1-results.md), [docs/11](project-information/11-linux-vs-macos-comparison.md)).

```mermaid
flowchart TD
    Game["Endfield.exe"] --> Protector["Protector (tpshell / EndfieldBase.dll)"]
    Protector -->|"0F 1F NOPs"| NOP["Rosetta NOP-skip fix"]
    Protector -->|"KiUser*Dispatcher probe"| Int3["int3 dispatcher spoof"]
    Protector --> ACEUser["ACE user-mode (ACE-Base64.dll)"]
    ACEUser -->|"mov cr3 anti-VM probe"| Priv["Privileged-instruction fix"]
    ACEUser -->|"ntoskrnl exports"| Ntos["17+ ntoskrnl backports"]
    ACEUser -->|"timing checks"| QPC["NtDelayExecution QPC"]
    ACEUser --> ACEKernel["ACE-CORE*.sys driver"]
    ACEKernel -->|"DriverInit return address"| RetAddr["Kernel-bit return-address spoof"]
    ACEKernel -->|"lsass.exe scan"| Lsass["lsass.exe stub"]
    ACEKernel -->|"MDL / section views"| MDL["MDL implementations"]
```html

---

## 2. Rosetta 2 detection surface

x86_64 code — both Wine's x86_64 build and ACE's obfuscated x86_64 user-mode module — runs under **Rosetta 2**, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells ACE *could* use.

### 2.1 CPUID brand string contains `VirtualApple`

CPUID leaves `0x80000002`–`0x80000004` return the brand string from `machdep.cpu.brand_string`, which under Rosetta is `"VirtualApple @ 2.50GHz"`. **This is the single strongest Rosetta tell** an x86 process can self-detect.

> [!NOTE]
> Much of the readily-available write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**; don't conflate the two. The `sysctl.proc_translated == 1` form is a **macOS syscall** ACE's Windows-side code can't reach through Wine.

**Status in FineWine:** not spoofed. ACE tolerates the `VirtualApple` brand string on the reference machine — the game reaches login and plays. If a future ACE build starts rejecting it, the lever is a CPUID hook in Wine's `ntdll` (see [docs/07](project-information/07-rosetta-and-windows-spoofing.md)).

### 2.2 AVX / AVX2 / AVX-512

AVX and AVX2 were unsupported under Rosetta 2 before macOS 15, raising **SIGILL** ("illegal hardware instruction"). macOS 15 (Sequoia) added **AVX and AVX2** — but **AVX-512 is still unsupported**, and residual SIGILL on some AVX2 binaries persists.

A binary probing for AVX (present on any real gaming CPU) can detect translation or crash. CrossOver's `bin/wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1` unless you set it to `0`, so AVX2 is advertised correctly on macOS 15+.

### 2.3 Memory ordering and timing

Apple TSO mode and instruction-timing side channels are theoretically usable, but **no evidence ACE uses them** for Endfield. The QPC timing patch (see §5.3) exists because ACE *is* timing-sensitive in a different way — it measures sleep granularity, not translation latency.

---

## 3. Wine environment fingerprints

### 3.1 Wine-only exported symbols

Real Windows never exports these; their presence betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```bash

### 3.2 The `HideWineExports` lever

The wine-staging `ntdll-Hide_Wine_Exports` patch filters the telltale exports out of `LdrGetProcedureAddress`. It is gated by a registry value:

```bash

# Inside the bottle, via the patched CrossOver's wine:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" reg add \
  "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# Or per-application:

"$CXR/bin/wine" --bottle "Arknights Endfield" reg add \
  "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```python

True values are `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`).

> [!IMPORTANT]
> **dw-proton does not hide Wine exports for Endfield on Linux.** On Linux, ACE tolerates the telltale exports. Export-hiding is a **cheap thing to try**, not a known requirement. FineWine does not enable it by default.

### 3.3 Other environment tells

| Tell | Notes |
|---|---|
| `HKCU\Software\Wine` registry key | Present in every Wine prefix. Not currently hidden. |
| `Z:` drive mapping the Unix root | Default Wine prefix behaviour. The bottle's `dosdevices/z: -> /` is what makes the app bundle visible in-bottle (used by the mod-chain feature). |
| `HKLM\Software\Microsoft\Windows NT\CurrentVersion` | Read by `RtlGetVersion` / `RtlGetNtVersionNumbers`. Spoofable via winecfg (see §4). |

Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

---

## 4. OS version and build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```text
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```bash

### 4.1 Setting the Windows version

The bottle created by `scripts/create-bottle.sh` is **Windows 11 64-bit** by default. To change it:

```bash

# GUI

open /Applications/CrossOver_Endfield_Patch.app

# → select the "Arknights Endfield" bottle → Advanced Settings → Windows Version

# Or via winecfg inside the bottle:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" winecfg
```bash

### 4.2 ARM bottles: Windows 11 24H2 (build 26100)

Anti-cheat support on Windows on ARM came with **24H2 (build 26100)**. The FineWine Patcher's Automated Setup sets ARM bottles to report build 26100 instead of the template's 22000:

```bash

# For an existing ARM bottle, set by hand:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield ARM" reg add \
  "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion" \
  /v CurrentBuild /t REG_SZ /d 26100 /f
"$CXR/bin/wine" --bottle "Arknights Endfield ARM" reg add \
  "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion" \
  /v CurrentBuildNumber /t REG_SZ /d 26100 /f
```bash

With no `HKCU\Software\Wine\Version` set, Wine takes its version from `HKLM\Software\Microsoft\Windows NT\CurrentVersion`, so setting `CurrentBuild` and `CurrentBuildNumber` makes `RtlGetVersion`, the PEB and `KUSER_SHARED_DATA` all report 26100.

> [!NOTE]
> **This did not change ACE's behaviour on ARM** in testing (see [docs/19](project-information/19-arm-wine-11.21.md)). The project keeps 26100 for ARM bottles anyway, as the correct value for the platform.

---

## 5. Anti-cheat dispatcher and instruction spoofing

### 5.1 The `KiUser*Dispatcher` int3 spoof

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The dw-proton patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

The patch lives in `dlls/kernel32/module.c`:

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
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```python

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```python

**Mechanism:** ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

> [!WARNING]
> **`#ifdef __x86_64__` guard.** This is the pivotal macOS caveat: the hack only compiles into an **x86_64** Wine build. A native arm64 CrossOver Wine would **not** contain it; an x86_64 Wine under Rosetta 2 **would**. FineWine targets the x86_64 build for this reason.

**Force-enable for a renamed process:**

```bash

# If the process-name gate doesn't match (e.g. a renamed binary):

PROTON_ENABLE_INT3_HACK=1 "$CXR/bin/wine" --bottle "Arknights Endfield" ...
```bash
