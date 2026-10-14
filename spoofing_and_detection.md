# Spoofing & Detection

> **Section:** Engineering Reference  
> **Status:** Research phase — documentation only, no source-code changes.  
> **Confidence:** High on mechanism; medium on macOS-specific applicability (most evidence is Linux/Proton).

This page covers everything the project needed to understand about **how ACE/TenProtect detects Wine/Rosetta**, and **what can be spoofed from user-space without rebuilding Wine**. It is the bridge between the failure signature captured in [10-milestone-1-results.md](project-information/10-milestone-1-results.md) and the dw-proton patches in [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md).

---

## 1. Two detection surfaces, two layers

Anti-cheat detection has two distinct layers. They are easy to conflate; do not.

| Layer | What it inspects | Where it runs | Can we spoof it from user-space? |
|---|---|---|---|
| **A. Rosetta 2 / hardware surface** | CPUID (`VirtualApple` brand string), missing AVX-512, memory ordering | Inside the x86_64 guest process, via CPUID / `sysctl` | **Partially** — CPUID is readable by the guest; `sysctl.proc_translated` is a macOS syscall the guest *cannot* reach through Wine. |
| **B. Wine-environment surface** | Wine-only exports (`wine_get_version`, etc.), `HKCU\Software\Wine` registry key, `Z:` drive, OS version string | Inside the guest process, via `GetProcAddress` / `RegQueryValue` / `NtQueryInformationProcess` | **Yes** — via `HideWineExports`, `winecfg` version, and registry edits. No rebuild required. |

> **Key framing:** Layer B is the *cheap, no-rebuild* lever. Layer A is the *existential risk* — if ACE hard-fails on a Rosetta tell, no amount of Wine-hiding fixes it.

---

## 2. Layer A — Rosetta 2 detection surface

x86_64 code (Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells ACE *could* use: `[confidence: high]`

### 2.1 CPUID brand string contains `VirtualApple`

- **How it's read:** CPUID leaves `0x80000002`–`0x80000004`; `machdep.cpu.brand_string` → "VirtualApple @ 2.50GHz".
- **Why it matters:** The single strongest Rosetta tell an x86 process can self-detect.
- ⚠️ **VERIFIER CAUTION:** much readily-available primary write-up on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**; don't conflate the two. The `sysctl.proc_translated == 1` form is a **macOS syscall** ACE's Windows-side code can't reach through Wine — it matters to CrossOver's own tooling, not to ACE.

### 2.2 AVX / AVX2 / AVX-512

- Before macOS 15, AVX/AVX2/AVX-512 were unsupported under Rosetta 2, raising **SIGILL** ("illegal hardware instruction").
- macOS 15 (Sequoia) added **AVX and AVX2** — but **AVX-512 is still unsupported**, and residual SIGILL on some AVX2 binaries persists (Stockfish #5707).
- A binary probing for AVX (present on any real gaming CPU) can detect translation or crash. `[confidence: high — CONFIRMED, with the AVX-512 caveat added by verifier]`

### 2.3 Memory-ordering and timing side channels

- Apple TSO mode and instruction-timing side channels are theoretically usable, but **no evidence ACE uses them**.

**Net:** Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today.

---

## 3. Layer B — Wine fingerprints & OS spoofing (the free levers)

### 3.1 Wine-only exported symbols

Real Windows never exports these; their presence betrays Wine: `[confidence: high — CONFIRMED against hexacorn]`

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```html

### 3.2 The `HideWineExports` patch (wine-staging → Proton)

`ntdll-Hide_Wine_Exports` filters the telltale exports out of `LdrGetProcedureAddress`. `[confidence: high — CONFIRMED]`

- **Gate:** registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`); true values = `y`,`Y`,`t`,`T`,`1` (via `IS_OPTION_TRUE`).
- ⚠️ **VERIFIER CORRECTION:** the current wine-staging code guards with `if (proc && !is_hidden_export(proc))` (helper-based), **not** the inline `if (proc == &wine_get_version || …)` triple-comparison the research quoted. Behavior identical; the inline snippet is an older/paraphrased form.
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it's on by default, is unverified — check the bottle and the CrossOver Wine tree.

### 3.3 OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`): `[confidence: high — CONFIRMED in `dlls/ntdll/version.c`]`

```text
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. **Free to try** (roadmap milestone 2). Open question: which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

### 3.4 Other environment tells (not covered by export-hiding)

- The `HKCU\Software\Wine` registry key itself. `[confidence: medium]`
- The **`Z:` drive** mapping the unix root (default Wine prefix behavior). `[confidence: medium]`

### 3.5 The `wine-ntoskrnl` companion project (for the kernel side)

`Etaash-mathamsetty/wine-ntoskrnl` — the basis for dw-proton's ntoskrnl work — implements kernel exports and CPU-flag/instruction emulation anti-cheats need: `[confidence: high — CONFIRMED against README]`

- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`.
- x86 instruction/flag emulation; the **`INT` instruction (`int 0x80`) is emulated and ignored** as an anti-VM check.
- Got "some XignCode3 games working." Project is marked **dead / being upstreamed**.
- ⚠️ **VERIFIER CORRECTION:** the README implemented flags **PF/SF/OF** but **AF was still a TODO** — the research's "PF/SF/OF/AF" overstates by listing AF as done. These are TODO/"needs tests" notes, not a guarantee the barrier functions are fully functional.

---

## 4. What dwproton does (and does NOT) hide

### 4.1 dwproton has **no** Wine-export hiding, no registry hiding, no OS-version spoofing

- dwproton's ACE set includes **no `wine_get_version` export hiding, no registry hiding, no Wine-presence environment-detection patch** — other than the (removed) wintrust one. `[confidence: medium-high]`
- **Meaning:** on Linux, ACE tolerates Wine's telltale exports, so dwproton doesn't bother hiding them. Whether macOS/CrossOver needs the separate `Hide_Wine_Exports` lever is an empirical question for milestone 2 — dwproton is not evidence that it's required.

### 4.2 The wintrust bypass — real, but removed (and macOS-irrelevant)

The historical patch **`0003-dna/0018-wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`** (author NelloKudo, 2025-12-31, "based on a patch from Lily; fixes DNA crashing at startup") added `needs_wintrust_fixes()` matching `EM-Win64-Shipping.exe`; in `WINTRUST_DefaultVerify`, when the verified file path was `C:\windows\system32\winex11.drv` or `…winewayland.drv`, it **forced `err = 0`** — skipping signature verification so ACE couldn't flag the Wine graphics driver as unsigned. `[confidence: high]`

- This was **the only anti-cheat *detection-evasion* patch dwproton ever carried.**
- It was renamed to `0002-misc/0008` in commit `b816`, then **dropped** — verified **absent** in `11.0-7` (`dlls/wintrust/wintrust_main.c` has 0 matches for `needs_wintrust_fixes`/`winewayland`).
- ⚠️ **macOS-irrelevant regardless:** it targets `winex11.drv` / `winewayland.drv`. CrossOver on macOS uses **`winemac.drv`**, so this exact patch does nothing here. If an analogous "hide the graphics driver from ACE's signature check" is ever needed on macOS, it would have to target `winemac.drv` — but there is **no evidence** ACE performs this check on macOS, and dwproton itself dropped it on Linux.

---

## 5. The int3-stub hack — the actual dw-proton spoof (and why it's arch-fragile)

This is the **only** detection-evasion mechanism dw-proton carries that is relevant to Endfield, and it is **not** a Wine-export/registry spoof — it is a **dispatcher-address spoof**:

### 5.1 The patch (verbatim, current `11.0-7`)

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

```javascript

### 5.2 Mechanism

ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them / detect the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds. "tpshell" = Tencent/ACE `tp` shell loader.

### 5.3 ⚠️ Corrections vs. earlier drafts

- The **`/* workaround for tpshell */` comment is NOT in the current code.** It was in the *original* spoof patch (Ziia Shi, 2026-01-20) and was **deleted** when the gate patch (NelloKudo, 2026-01-24) replaced it with `needs_int3_hack()`. Don't grep current sources for it.
- The gate matches **`Endfield.exe` OR `EM-Win64-Shipping.exe`** plus **`PROTON_ENABLE_INT3_HACK=1`**. (The very first b816 version gated on `Endfield.exe` only with no env override; both were added later.)

### 5.4 Architecture-portability (the crux for macOS)

| Patch | x86_64-under-Rosetta CrossOver | native arm64 CrossOver |
|---|---|---|
| int3 hack (misc 0002/0003) | ✅ **compiles** (`#ifdef __x86_64__` satisfied by the DIY x86_64 build) | ❌ **compiles out entirely** — `needs_int3_hack`, `int3_stub`, and the spoof branch vanish; `asm("int3")` is meaningless on ARM. Would need a `brk #0`-style ARM equivalent written from scratch. **Most arch-fragile patch.** |
| `NtDelayExecution` QPC (misc 0004) | ✅ portable | ✅ portable |
| em-backports (all 18) | ✅ portable C | ✅ portable C (`PsGetContextThread`/`create_process_object` use Wine's arch-abstracted types) |
| wdfldr / KeGetCurrentIrql / misc | ✅ portable | ✅ portable (winex11 overlay HACK is X11-only, moot on macOS) |

**Bottom line:** target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 port keeps the em-backports and the QPC fix but **loses the int3 spoof**, which may be essential for ACE. This is compatible with today's DIY FOSS build ([04-building-crossover-wine.md](project-information/04-building-crossover-wine.md)) but collides with CrossOver's native-arm64 direction (risks #2/#5 in [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md)).

---

## 6. The cheap, no-rebuild spoofs (try these first)

These are **Layer B** levers — no Wine rebuild required. They are the roadmap's "milestone 2" and should be attempted before any build effort.

### 6.1 Set the Windows version

```bash

# set Windows 10/11 for the bottle

<CrossOver winecfg>            # GUI → Windows Version → Windows 10 (or 11)
```bash

### 6.2 Hide Wine exports

```bash

# hide Wine exports (bottle-wide)

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# or per-app:

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```json

### 6.3 Retest and compare

After applying the above, re-run the game and compare the failure signature to the [milestone-1 baseline](10-milestone-1-results.md).

- **ACE gets further** → blocker is environment detection (spoofs help).
- **Aborts identically** → blocker is the kernel-API surface (need [02](02-dwproton-ace-patches.md) patches).

Either way you've narrowed it for free.

---

## 7. What is confirmed vs. unknown

### Confirmed

- ACE = rebranded TenProtect; the fix ties to "tpshell." (both CONFIRMED)
- The int3 hack, its two spoofed exports, the `#ifdef __x86_64__` guard, the process-name gate (incl. `EM-Win64-Shipping.exe`), and `PROTON_ENABLE_INT3_HACK=1`. (CONFIRMED)
- The `NtDelayExecution` QPC patch. (CONFIRMED)
- The em-backports ntoskrnl function list. (CONFIRMED against filenames)
- `ACE-BASE.sys` / CVE-2024-2283
