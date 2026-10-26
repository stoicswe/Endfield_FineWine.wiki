# Spoofing & Detection

> **Section:** Engineering Reference
> **Status:** Research + implementation notes
> **Scope:** How the patched CrossOver Wine presents itself to Endfield's anti-cheat (ACE) and protector (VMProtect/TenProtect "tpshell"), and what detection surfaces exist on macOS/Apple Silicon.

---

## Overview

Running Arknights: Endfield on Apple Silicon under CrossOver requires the Wine environment to **avoid being detected as an emulator or VM** by two layers of protection:

1. **VMProtect/TenProtect ("tpshell")** — the protector in `EndfieldBase.dll` that runs first and performs anti-debug/environment probes.
2. **ACE (Anti-Cheat Expert)** — Tencent's kernel+user-mode anti-cheat that validates the environment and kernel API surface.

This page documents the **detection surfaces** the game can observe, the **spoofing levers** available in Wine/CrossOver, and how the FineWine patches interact with each.

---

## Detection Surfaces

### 1. CPUID / Rosetta 2 Fingerprints

Under Rosetta 2, x86_64 code sees a virtualized CPU. ACE or tpshell can probe:

| Signal | Value under Rosetta 2 | Notes |
|---|---|---|
| `CPUID` vendor | `GenuineIntel` | Passes naive vendor checks |
| `CPUID` brand string | `VirtualApple @ 2.50GHz` | ⚠️ Strong tell — detectable by x86 code |
| AVX / AVX2 | Supported on macOS 15+ | AVX-512 still unsupported → SIGILL risk |
| `sysctl.proc_translated` | `1` | macOS syscall — **not reachable** from Windows-side Wine code |

> **Key distinction:** The `VirtualApple` CPUID brand string is the strongest Rosetta tell an x86 process can self-detect. The `sysctl.proc_translated` flag is a macOS-only syscall that ACE's Windows-side code cannot reach through Wine.

### 2. Wine-Specific Exported Symbols

Real Windows never exports these — their presence betrays Wine:

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```yaml

### 3. Registry & Filesystem Tells

| Surface | Wine default | Spoofable? |
|---|---|---|
| `HKCU\Software\Wine` key | Present | ✅ Yes (registry edit) |
| `Z:` drive mapping | Maps to `/` | ✅ Yes (bottle config) |
| `system32\d3d11.dll` | Wine builtin (wined3d) | ✅ Yes (DLL override) |

### 4. OS Version / Build

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion`:

| Key | Wine default | Spoofable? |
|---|---|---|
| `CurrentMajorVersionNumber` | 10 | ✅ Yes (winecfg) |
| `CurrentMinorVersionNumber` | 0 | ✅ Yes (winecfg) |
| `CurrentBuild` | 19045 (Win10) / 22000 (Win11) | ✅ Yes (winecfg) |
| `ProductName` | "Windows 10" / "Windows 11" | ✅ Yes (winecfg) |

### 5. Kernel API Surface

ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) calls into `ntoskrnl.exe` functions that stock Wine does not implement. The FineWine patches backport these (see [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md)).

---

## Spoofing Levers

### 1. Hide Wine Exports

**Wine-staging patch** `ntdll-Hide_Wine_Exports` filters telltale exports from `LdrGetProcedureAddress`.

- **Gate:** registry value `HKCU\Software\Wine\HideWineExports` (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`)
- **True values:** `y`, `Y`, `t`, `T`, `1`

```bash

# Apply per-bottle via wine reg

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# Or per-app

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```bash

> **Note:** dw-proton does **not** hide Wine exports for Endfield on Linux — ACE tolerates them there. This is a *try-it* lever for macOS, not a known requirement.

### 2. OS Version Spoofing

Set via `winecfg` → Windows Version, or directly in the bottle's registry:

```bash

# Set to Windows 11 for the bottle

<CrossOver wine> reg add "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion" /v CurrentMajorVersionNumber /t REG_DWORD /d 10 /f
<CrossOver wine> reg add "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion" /v CurrentMinorVersionNumber /t REG_DWORD /d 0 /f
<CrossOver wine> reg add "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion" /v CurrentBuild /d "22000" /f
<CrossOver wine> reg add "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion" /v ProductName /d "Windows 11 Pro" /f
```bash

### 3. The int3 Dispatcher Spoof

The dw-proton int3 hack intercepts `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` — two ntdll dispatcher entry points that tpshell/ACE resolves to install hooks or detect the environment.

**What it does:** Returns a naked `int3` (`0xCC`) stub instead of the real address, defusing the probe.

**Implementation** (`dlls/kernel32/module.c`):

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
{
    asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n");
}

# endif

```python

In `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

> **⚠️ Architecture caveat:** This hack is `#ifdef __x86_64__` — it only compiles into an x86_64 Wine build. A native arm64 CrossOver Wine would **not** contain it. The FineWine build targets x86_64 CrossOver under Rosetta 2, where the guard is satisfied.

---

## What the FineWine Patches Do

The FineWine patches address spoofing at two levels:

### Stage 1: Rosetta 2 Signal Handling Fixes

Located in [`patches/stage1-macos/`](../patches/stage1-macos/), these fix two Rosetta 2 bugs in how it delivers CPU faults for x86 instructions:

1. **NOP fault skip:** VMProtect emits multi-byte `0F 1F` NOPs pervasively. Rosetta 2 erroneously raises an illegal-instruction fault on them. The patch decodes the NOP length and skips it.

2. **Privileged instruction classification:** ACE's driver reads `mov rbx, cr3` as an anti-VM probe. On Linux this causes a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, it arrives as an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. The patch delivers `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

### Stage 2: dw-proton Anti-Cheat Port

Located in [`patches/stage2-dwproton/`](../patches/stage2-dwproton/), these port the Linux dw-proton fixes:

- **17 `ntoskrnl.exe` em-backports** — kernel functions ACE's driver calls
- **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`) — defeats tpshell's dispatcher hook
- **`NtDelayExecution` via QPC** (`ntdll.so`) — timing-sensitive waits

### Stage 2: ACE-CORE Regression Fixes

Located in [`patches/stage2-dwproton/ace-core/`](../patches/stage2-dwproton/ace-core/), these address the Oct 2026 `ACE-CORE*.sys` regression:

- **`DriverInit` return-address fix** — sets bits 48–63 so ACE's kernel-address check passes
- **`lsass.exe` stub** — ACE-CORE scans for `lsass.exe` and fails without it
- **MDL/section-view implementations** — `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, etc.
- **Kernel object implementations** — Token and Directory object constructors

---

## Detection Flow

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

---

## Testing Spoofs

### Free User-Space Spoofs (No Rebuild Required)

These can be tried before any Wine rebuild:

```bash

# 1. Set Windows version (already done in the FineWine bottle = Windows 11 Pro)

<CrossOver wine> reg add "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion" /v ProductName /d "Windows 11 Pro" /f

# 2. Hide Wine exports

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# 3. Retest Endfield; compare failure signature to baseline

```bash

### Capturing the Real Failure Signature

Use `scripts/01-capture-failure.sh` or direct Wine debug logging:

```bash

# Full log: CrossOver's own log + default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"

# Lightweight: only the channels you ask for

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" > wine.log 2>&1
```python

> **Important:** CrossOver's `bin/wine` is a Perl wrapper that sets `WINEDEBUG` for the real `wineloader` — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise. An exported `WINEDEBUG` never reaches Wine. Use `--debugmsg` or `CX_LOG` instead.

---

## Troubleshooting Spoofing Issues

### Wine Exports Still Visible

If `HideWineExports` doesn't seem to work:

1. Verify the registry value is set correctly:
   ```bash
   <CrossOver wine> reg query "HKCU\\Software\\Wine" /v HideWineExports
```bash
2. Check if CrossOver's Wine carries the patch — it may need to be applied to the custom build.
3. Use `+loaddll` to verify which `d3d11.dll` is being loaded (see [02-wine-dll-loading-and-mod-dlls.md](mod-injection/02-wine-dll-loading-and-mod-dlls.md)).

### OS Version Not Spoofed

1. Verify the registry keys:
   ```bash
   <CrossOver wine> reg query "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion"
```javascript
2. Ensure `ProductName`, `CurrentBuild`, and version numbers match the target Windows version.
3. Some anti-cheat checks may read `RtlGetVersion` directly — verify the spoof is applied at the Wine level, not just the registry.

### ACE Still Detects Emulation

If ACE still force-quits after applying spoofs:

1. Capture a full `+ntoskrnl,+module,+loaddll,+seh` log to see exactly where it aborts.
2. Check if the failure is a missing `ntoskrnl.exe` function (fixable via em-backports) or a categorical environment detection (may be fatal).
3. Compare against the Linux dw-proton baseline — if Linux works with the same patches, the macOS failure is likely Rosetta-specific.

---

## Related Documentation

- [07 — Rosetta 2 detection surface & Windows/OS spoofing](project-information/07-rosetta-and-windows-spoofing.md) — Full research on Rosetta detection vectors and spoofing levers
- [02 — dw-proton ACE patches](project-information/02-dwproton-ace-patches.md) — Patch-level inventory of the int3 hack, em-backports, and NtDelayExecution
- [14 — ACE-CORE regression](project-information/14-ace-core-regression.md) — Analysis of the Oct 2026 ACE-CORE driver bug check and fixes
- [13 — Working solution](project-information/13-working-solution.md) — The complete fix that makes Endfield launch
- [06 — Graphics and GPTK](project-information/06-graphics-and-gptk.md) — Graphics backend selection (downstream of anti-cheat)
- [08 — Risks, unknowns, and contradictions](project-information/08-risks-unknowns-open-questions.md) — Risk register including macOS-specific concerns

---

## Primary Sources

- WineHQ bug 59411 — <https://bugs.winehq.org/show_bug.cgi?id=59411>
- dw-proton fix commit `b816be489` — <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch>
- WineHQ bug 45083 — <https://bugs.winehq.org/show_bug.cgi?id=45083>
- Wine `dlls/ntdll/version.c` — <https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c>
- wine-staging `ntdll-Hide_Wine_Exports` — <https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch>
- Apple: Rosetta translation environment — <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment>
- hexacorn: detecting Wine — <https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/>
