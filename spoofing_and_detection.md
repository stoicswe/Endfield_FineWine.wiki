# Spoofing & Detection — Engineering Reference

> **Section:** Engineering Reference · **Page:** `spoofing_and_detection` · **Project:** Endfield_FineWine
>
> This page documents the detection surface that Arknights: Endfield's anti-cheat (ACE / TenProtect) presents on Apple Silicon macOS, and the spoofing techniques used to satisfy it. It covers Rosetta 2 fingerprints, Wine environment tells, OS/version spoofing, and the practical steps to apply them — with or without rebuilding Wine.

---

## 1. Overview

Arknights: Endfield uses **ACE (Anti-Cheat Expert)**, a rebrand of Tencent's TenProtect ("TP"). ACE defends itself in two independent layers:

| Layer | What it checks | Where it lives | Fixable by |
|---|---|---|---|
| **A — Rosetta 2 detection surface** | CPU fingerprints exposed by Apple's x86_64→arm64 translator | The Rosetta 2 runtime itself | Spoofing / environment control (no rebuild) |
| **B — Wine fingerprints & OS spoofing** | Wine-specific exports, registry keys, drive mappings, version strings | Wine / CrossOver user space | Registry edits, `winecfg`, patches (rebuild) |

The actual launch blocker is Wine's missing `ntoskrnl.exe` surface (see [02 — dw-proton ACE patches](02-dwproton-ace-patches.md) and [13 — The working solution](13-working-solution.md)), but the spoofs on this page are the **cheap, no-rebuild first step** (roadmap milestone 2). They isolate "environment detection" from "missing kernel API."

> **Framing rule:** Do not conflate the two layers. Rosetta tells are mostly a non-issue today, but they are real. Wine fingerprints are the levers you can pull for free. The hard wall is the kernel-API surface, not the spoofs.

---

## 2. Layer A — Rosetta 2 Detection Surface

On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2** to arm64. ACE's obfuscated x86_64 user-mode module runs under that translation. Rosetta reports CPUID vendor `GenuineIntel` (Family 6), so a naive vendor check passes — but there are concrete tells ACE *could* use.

### 2.1 CPUID brand string — `VirtualApple`

CPUID leaves `0x80000002`–`0x80000004` (and `machdep.cpu.brand_string`) report:

```html
VirtualApple @ 2.50GHz
```html

This is the **single strongest Rosetta tell** an x86 process can self-detect. A real Intel or AMD CPU never reports `VirtualApple`.

> ⚠️ **Verifier caution:** Much primary write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**. Do not conflate the two. The `sysctl.proc_translated == 1` form is a macOS syscall ACE's Windows-side code cannot reach through Wine; it matters to CrossOver's own tooling, not to ACE.

### 2.2 AVX / AVX2 / AVX-512

- **macOS 14 and earlier:** AVX/AVX2 raised `SIGILL` ("illegal hardware instruction") under Rosetta 2.
- **macOS 15 (Sequoia) and later:** AVX and AVX2 are supported.
- **AVX-512 remains unsupported** on all macOS versions.

A binary probing for AVX (present on any real gaming CPU) can detect translation or crash. Residual SIGILL on some AVX2 binaries persists (e.g. Stockfish #5707).

### 2.3 Memory ordering and timing side channels

Apple Silicon uses a weaker memory model than x86 TSO. Rosetta inserts barriers to approximate TSO, but instruction-timing side channels are theoretically usable. **No evidence ACE uses them.**

### 2.4 Net assessment for Layer A

| Tell | Severity | Reachable by ACE? | Action |
|---|---|---|---|
| `VirtualApple` CPUID brand | High | Yes (CPUID leaves) | None practical without a rebuild; not the current blocker |
| Missing AVX-512 | Medium | Yes (CPUID feature bits) | None practical |
| AVX2 SIGILL (macOS < 15) | High | Yes | Upgrade to macOS 15+ |
| Memory-ordering side channels | Low | No evidence | Monitor |

**Bottom line:** Rosetta adds a modest, real fingerprint surface, but it is **not why the game fails to launch today.** The stage-1 failure is an exception-dispatch loop in `EndfieldBase.dll` (see [12 — Stage 1 protector fault](12-stage1-protector-fault.md)), not a Rosetta fingerprint abort.

---

## 3. Layer B — Wine Fingerprints & OS Spoofing

Real Windows never exports certain symbols; their presence betrays Wine. These are the **primary Wine fingerprints** (confirmed against hexacorn's research):

### 3.1 Wine-only exported symbols

| DLL | Exported symbols that betray Wine |
|---|---|
| `ntdll` | `wine_get_version`, `wine_get_build_id`, `wine_get_host_version`, `wine_server_call`, `wine_nt_to_unix_file_name`, `wine_server_fd_to_handle`, `__wine_enter_vm86`, `__wine_set_signal_handler` |
| `kernel32` | `wine_get_unix_file_name`, `wine_get_dos_file_name`, `__wine_dll_register_16`, `__wine_dll_unregister_16`, `__wine_kernel_init` |
| legacy (Win9x/ME-only; never on NT+) | `RegisterServiceProcess`, `OpenVxDHandle` |

### 3.2 The `HideWineExports` patch (wine-staging → Proton)

`ntdll-Hide_Wine_Exports` filters the telltale exports out of `LdrGetProcedureAddress`.

- **Gate:** registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values = `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`).
- **Current code guard:** `if (proc && !is_hidden_export(proc))` (helper-based), not the older inline triple-comparison. Behavior is identical.
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it is on by default, is unverified — check the bottle and the CrossOver Wine tree.
- **Important context:** dw-proton itself does **not** hide Wine exports for Endfield ([02 — dw-proton ACE patches](02-dwproton-ace-patches.md)). On Linux, ACE tolerates the telltale exports. Export-hiding is **not proven necessary**; it is a cheap thing to *try* (milestone 2), not a known requirement.

### 3.3 Other environment tells (not covered by export-hiding)

| Tell | Confidence | Notes |
|---|---|---|
| The `HKCU\Software\Wine` registry key itself | Medium | Its mere existence signals Wine |
| The `Z:` drive mapping the Unix root | Medium | Default Wine prefix behavior |
| Whether ACE enumerates these for Endfield | Unproven | No ACE disassembly confirms which checks fire |

### 3.4 OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```text
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. This is **free to try** (roadmap milestone 2).

Open question: which exact build does ACE minimally accept — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

---

## 4. ACE-Specific Detection Vectors

ACE (TenProtect) probes the environment at several points. The relevant ones for spoofing:

### 4.1 `KiUser*Dispatcher` int3 spoof (tpshell workaround)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers.

The dw-proton patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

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
```bash

Gate matches `Endfield.exe` OR `EM-Win64-Shipping.exe` plus `PROTON_ENABLE_INT3_HACK=1`.

> ⚠️ **Correction vs. earlier drafts:** The `/* workaround for tpshell */` comment is **not** in current code (`11.0-7`). It was in the original spoof patch and was deleted when the gate patch replaced it. Do not grep live sources for it.

### 4.2 `NtDelayExecution` QPC timing

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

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
```javascript

> ⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [08 — Risks, unknowns, open questions](08-risks-unknowns-open-questions.md)).

### 4.3 `ntoskrnl.exe` kernel API surface

ACE's user-mode code calls into `ntoskrnl.exe` kernel APIs that stock Wine leaves unimplemented. The em-backports implement/stub these functions (full list in [02 — dw-proton ACE patches](02-dwproton-ace-patches.md)).

---

## 5. Practical Spoofing — Step-by-Step (No Rebuild)

These are the **free levers** you can pull without rebuilding Wine. Apply them inside the `Arknights Endfield` bottle.

### 5.1 Set the Windows version

```bash

# GUI method

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg

# → Applications tab → Windows version → Windows 11 (or Windows 10)

# Or via registry directly

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v ProductName /d "Windows 11 Pro" /f
```bash

### 5.2 Hide Wine exports

```bash

# Global for the bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Per-app (recommended)

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" \
  /v HideWineExports /d Y /f
```bash

### 5.3 Force the int3 dispatcher spoof (if needed)

```bash
PROTON_ENABLE_INT3_HACK=1 \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### 5.4 Verify what changed

```bash

# Check the registry values took effect

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg query "HKCU\Software\Wine" /v HideWineExports

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion" \
  /v ProductName
```text

### 5.5 Compare failure signatures

After
