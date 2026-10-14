# Spoofing & Detection

How the patched CrossOver Wine evades Rosetta 2 and ACE anti-cheat environment detection on Apple Silicon.

---

## Overview

Arknights: Endfield's **ACE (Anti-Cheat Expert)** anti-cheat — a rebrand of Tencent's TenProtect — performs extensive environment probing to detect virtualised or translated execution environments. Running under CrossOver on Apple Silicon introduces two distinct detection surfaces that the patched Wine must navigate:

1. **Rosetta 2's fingerprint surface** — hardware-level tells exposed by Apple's x86_64→arm64 translation layer
2. **Wine's environment fingerprints** — exported symbols, registry keys, and OS-version reporting that betray a Windows compatibility layer

This page documents every detection vector identified, the spoofing techniques applied, and the levers available for further hardening.

> **Scope:** These techniques apply to the patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) that are swapped into CrossOver. They do **not** bypass or disable anti-cheat — they adjust the execution environment so ACE's legitimate checks operate as they would on native Windows.

---

## 1. Rosetta 2 Detection Surface

x86_64 code running under Rosetta 2 is translated to arm64 at runtime. While Rosetta reports a standard `GenuineIntel` CPUID vendor, several concrete tells exist that ACE *could* exploit.

### 1.1 CPUID Brand String — `VirtualApple`

The single strongest Rosetta tell available to an x86_64 process:

| CPUID Leaf | What it returns |
|---|---|
| `0x80000002`–`0x80000004` | Brand string containing **`VirtualApple`** (e.g. `"VirtualApple @ 2.50GHz"`) |
| `machdep.cpu.brand_string` | Same string, exposed via macOS sysctl |

An x86_64 process can self-detect Rosetta translation by reading its own CPUID brand string. ACE's user-mode module (`ACE-Base64.dll`) runs as x86_64 under Rosetta and *could* perform this check.

> ⚠️ **Note:** Much publicly-available writing on `VirtualApple` concerns Rosetta 2 **for Linux VMs** and the `/proc/cpuinfo` path — a surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**. The `sysctl.proc_translated == 1` form is a macOS syscall that ACE's Windows-side code cannot reach through Wine; it matters to CrossOver's own tooling, not to ACE.

### 1.2 AVX / AVX2 / AVX-512 Support

| Instruction Set | Rosetta 2 Support | Risk |
|---|---|---|
| **AVX** | ✅ Supported since macOS 15 (Sequoia) | Low |
| **AVX2** | ✅ Supported since macOS 15 | Low |
| **AVX-512** | ❌ **Still unsupported** | **High** — a binary probing for AVX-512 will receive `SIGILL` |

Any real gaming CPU exposes AVX-512, so a binary that probes for it can reliably detect translation or crash. Residual `SIGILL` on some AVX2 binaries also persists (see [Stockfish #5707](https://github.com/stockfish/Stockfish/issues/5707)).

### 1.3 Memory Ordering & Timing Side Channels

Apple Silicon runs in **Apple TSO mode** under Rosetta, which matches x86 memory ordering. Instruction-timing side channels are theoretically usable but **no evidence ACE exploits them** for Endfield.

### 1.4 Rosetta Detection Summary

| Vector | Detectable by ACE? | Mitigation |
|---|---|---|
| `VirtualApple` CPUID brand | ✅ Yes (x86 self-check) | Not currently patched — ACE tolerates it on Linux |
| AVX-512 missing | ✅ Yes (probe → `SIGILL`) | Not currently patched |
| AVX/AVX2 residual `SIGILL` | ⚠️ Possible | macOS 15+ largely resolved |
| Memory ordering | Theoretical only | N/A (Apple TSO matches x86) |

> **Key finding:** Rosetta adds a modest, real fingerprint surface, but it is **not** why the game fails to launch. The actual blocker was the VMProtect/TenProtect exception-handling loop (see [12-stage1-protector-fault.md](12-stage1-protector-fault.md)), not environment detection.

---

## 2. Wine Environment Fingerprints

Wine exports several symbols that real Windows never exports. Their presence in `LdrGetProcedureAddress` betrays a Wine environment.

### 2.1 Wine-Only Exported Symbols

The following exports are never present on genuine Windows and are the primary Wine fingerprint:

| DLL | Wine-Only Exports |
|---|---|
| `ntdll` | `wine_get_version`, `wine_get_build_id`, `wine_get_host_version`, `wine_server_call`, `wine_nt_to_unix_file_name`, `wine_server_fd_to_handle`, `__wine_enter_vm86`, `__wine_set_signal_handler` |
| `kernel32` | `wine_get_unix_file_name`, `wine_get_dos_file_name`, `__wine_dll_register_16`, `__wine_dll_unregister_16`, `__wine_kernel_init` |
| Legacy | `RegisterServiceProcess`, `OpenVxDHandle` (Win9x/ME-only; never on NT+) |

### 2.2 The `HideWineExports` Patch

The **`ntdll-Hide_Wine_Exports`** patch (from wine-staging, also bundled in Proton) filters these telltale exports out of `LdrGetProcedureAddress`:

- **Gate:** Registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`)
- **True values:** `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`)
- **Implementation:** The current wine-staging code guards with `if (proc && !is_hidden_export(proc))` (helper-based), not the inline triple-comparison sometimes quoted in older write-ups. Behavior is identical.

> ⚠️ **dw-proton itself does NOT hide Wine exports for Endfield.** On Linux, ACE tolerates the telltale exports. Whether CrossOver-on-macOS needs the `HideWineExports` lever is an **empirical question** — it's a cheap thing to try, not a known requirement.

### 2.3 Other Environment Tells

| Tell | Reachable by ACE? | Notes |
|---|---|---|
| `HKCU\Software\Wine` registry key | ✅ Yes (registry API) | The key itself is a fingerprint |
| `Z:` drive mapping to Unix root | ✅ Yes (file system API) | Default Wine prefix behavior |
| `C:\windows\system32\` paths | ✅ Yes | Standard Wine prefix layout |

Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

---

## 3. OS Version & Build Spoofing

### 3.1 How Wine Reports OS Version

`RtlGetVersion` / `RtlGetNtVersionNumbers` read from `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```text
Values read: CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
             CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
```text

Wine's built-in tables:

| Windows Version | Build |
|---|---|
| WIN10 | `10.0` build `19045` |
| WIN11 | `10.0` build `22000` |

`RtlGetNtVersionNumbers` applies `(0xF0000000 | dwBuildNumber)` to the reported version.

### 3.2 Applying OS Spoofing

The bottle used for Endfield is already set to **Windows 11 Pro**. To set or change this:

```bash

# GUI: CrossOver → select bottle → Configuration → Windows Version

# Or via winecfg inside the bottle:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" winecfg
```yaml

Then select **Windows 11** (or Windows 10) from the **Windows Version** dropdown.

> **Open question:** Which exact build does ACE minimally accept? Is `19045` (Windows 10 22H2) enough, or does ACE want a specific Windows 11 build with matching `ProductName`? This is unmeasured — the current config uses Windows 11 Pro build `22000`.

---

## 4. The `wine-ntoskrnl` Companion Project

The **`Etaash-mathamsetty/wine-ntoskrnl`** project — the basis for dw-proton's ntoskrnl work — implements kernel exports and CPU-flag/instruction emulation that anti-cheats need:

| Function | Purpose |
|---|---|
| `InitializeSynchronizationBarrier` | Kernel sync barrier primitives |
| `EnterSynchronizationBarrier` | Barrier entry |
| `DeleteSynchronizationBarrier` | Barrier cleanup |
| `KeIpiGenericCall` | Inter-processor interrupt |
| `MmMapLockedPagesSpecifyCache` | Memory mapping |

It also implements x86 instruction/flag emulation, including the **`INT` instruction (`int 0x80`)** which is emulated and ignored as an anti-VM check.

> ⚠️ **Note:** The README implemented flags `PF`/`SF`/`OF` but **`AF` was still a TODO** — the project is marked **dead / being upstreamed**. These are TODO/"needs tests" notes, not guarantees of full functionality.

---

## 5. The Critical Caveat

For **Arknights: Endfield specifically**, the only documented stock-Proton abort (GE #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So "ntoskrnl is *the* Endfield blocker" is **inference, not established**. The actual macOS blocker turned out to be the VMProtect/TenProtect exception loop in `EndfieldBase.dll`, which is a separate problem (see [12-stage1-protector-fault.md](12-stage1-protector-fault.md)).

Also: the "ACE has a Steam Deck + Wine hardware allowlist" claim is **UNVERIFIABLE** — no primary source supports it. AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." **Do not build a strategy around ACE tolerating Wine by design.**

---

## 6. Cheap Spoofs to Try (No Rebuild Required)

These can be applied immediately inside the existing bottle without rebuilding any Wine modules:

### Step 1: Set Windows Version

```bash

# Inside the bottle, via CrossOver's winecfg GUI or CLI

winecfg

# → Windows Version tab → select "Windows 11"

```bash

### Step 2: Hide Wine Exports

```bash

# Bottle-wide

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app (more targeted)

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```json

### Step 3: Retest and Compare

Relaunch Endfield and compare the failure signature against the baseline captured in [10-milestone-1-results.md](10-milestone-1-results.md):

| Outcome | Meaning |
|---|---|
| ACE progresses further | Blocker is environment detection — spoofs help |
| Identical abort | Blocker is the kernel-API surface — needs dw-proton patches |

---

## 7. Implementation: The Actual Patches Applied

The working solution applies these specific changes to CrossOver's Wine 11.0:

### 7.1 Rosetta Signal Fixes (`signal_x86_64.c`)

Two novel fixes in `dlls/ntdll/unix/signal_x86_64.c`:

**Fix 1 — `0F 1F` NOP Skip:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Rosetta 2 erroneously raises `EXC_BAD_INSTRUCTION` on them. The fix decodes the NOP length and advances `RIP` past it.

**Fix 2 — Privileged Instruction Classification:** ACE's driver reads `mov rbx, cr3` as an anti-VM probe. On Linux this produces `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it produces an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. The fix inspects the faulting opcode with `is_privileged_instr()` and delivers the correct exception code.

### 7.2 dw-proton Anti-Cheat Patches

| Patch | File | Purpose |
|---|---|---|
| `KiUser*Dispatcher` int3 spoof | `dlls/kernel32/module.c` | Returns `int3` stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` |
| `NtDelayExecution` QPC timing | `dlls/ntdll/unix/sync.c` | Replaces relative waits with high-resolution QPC spin loops |
| 17 `ntoskrnl.exe` backports | `dlls/ntoskrnl.exe/` | Implements/stubs kernel functions ACE's driver calls |

Full patch-level detail: [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md).

---

## 8. Troubleshooting

### 8.1 ACE "Driver Error 13"

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify:
- You launched the **patched** app (`CrossOver_Endfield_Patch.app`), not stock `CrossOver`
- The swap paths are correct (see [installation.md](installation.md))
- The bundle verifies: `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`

### 8.2 Spoofs Don't Help — Identical Abort

If `HideWineExports` and OS-version spoofing produce no change, the blocker is not environment detection. Proceed to the dw-proton patch port ([02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)).

### 8.3 `VirtualApple` Is Visible But Game Still Fails

Rosetta detection alone is not the blocker. The actual failure is the VMProtect exception loop — see [12-stage1-protector-fault.md](12-stage1-protector-fault.md).

---

## 9. Primary Sources

| Source | What it covers |
|---|---|
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Full Rosetta detection surface and Wine-hiding levers |
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | ACE architecture and what makes it launch under Wine |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 protector fault and its resolution |
| [13-working-solution.md](13-working-solution.md) | The complete working solution |

### External References

- wine-staging `ntdll-Hide_Wine_Exports` — <https://github.com/wine-staging/wine-staging>
- hexacorn "Detecting Wine via internal and legacy APIs" — <https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/>
- Apple: Rosetta translation environment — <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment>
- `Etaash-mathamsetty/wine-ntoskrnl` — <https://github.com/Etaash-mathamsetty/wine-ntoskrnl>
- Wine `dlls/ntdll/version.c` — <https://
