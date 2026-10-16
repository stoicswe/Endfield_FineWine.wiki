# Spoofing & Detection

How the patched CrossOver Wine masks the macOS/Rosetta environment so that **ACE (Anti-Cheat Expert)** — Tencent's rebranded TenProtect — believes it is running on a genuine Windows PC. This page covers every detection surface ACE can probe and the spoofing levers FineWine uses to satisfy each one.

> **Scope:** these are compatibility techniques in the same category as Valve's Proton on Linux — they make Wine look enough like Windows for ACE's *own* init path to proceed. They do **not** bypass or disable anti-cheat.

---

## 1. Why spoofing matters for Endfield

Arknights: Endfield's ACE anti-cheat performs environment checks at multiple stages. On macOS through CrossOver, ACE sees a stack that differs from real Windows in ways that would cause it to refuse to run:

| Layer | What ACE sees on macOS | What ACE expects |
|---|---|---|
| **CPU** | `VirtualApple` brand string via CPUID (Rosetta 2) | Genuine Intel/AMD brand |
| **OS** | Wine's `RtlGetVersion` reports a Windows build, but with Wine-specific registry keys | Real Windows NT kernel |
| **Exports** | `wine_get_version`, `wine_server_call`, etc. exported from ntdll | No Wine-exported symbols |
| **Graphics driver** | `winemac.drv` (CrossOver's macOS driver) | `winex11.drv` or `winewayland.drv` |
| **Timing** | Rosetta 2 translation overhead perturbs QPC timing | Native x86_64 timing |

The FineWine patches address each surface. The two load-bearing fixes are:

1. **The Rosetta 2 signal-handling fixes** in `signal_x86_64.c` — these are not *spoofs* per se, but they make Rosetta 2 behave like real x86 hardware when ACE's VMProtect-obfuscated code triggers CPU faults.
2. **The dw-proton `KiUser*Dispatcher` int3 spoof** — this intercepts `GetProcAddress` for two ntdll dispatcher symbols and returns a controlled `int3` stub, defeating ACE's dispatcher-probe.

The rest of this page catalogues every detection surface and the levers available to neutralise it.

---

## 2. Rosetta 2 detection surface

CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64. Rosetta reports CPUID vendor as `GenuineIntel`, Family 6 — so a naive vendor check passes. But there are concrete tells:

### 2.1 The `VirtualApple` brand string

**The single strongest Rosetta tell.** CPUID leaves `0x80000002`–`0x80000004` return a brand string containing `VirtualApple` (e.g. `"VirtualApple @ 2.50GHz"`). This is readable from user space via the CPUID instruction — any x86 process can self-detect.

```html
CPUID 0x80000002 → "VirtualApple" (first 16 bytes of brand)
CPUID 0x80000003 → " @ 2.50GHz" (next 16 bytes)
```html

> ⚠️ **Note:** much readily-available write-up on `VirtualApple` concerns Rosetta 2 *for Linux VMs* and the `/proc/cpuinfo` path — a surface not reachable by ACE's Windows x86 code under Wine. On macOS the tell surfaces via **CPUID leaves**. The `sysctl.proc_translated == 1` form is a **macOS syscall** ACE's Windows-side code can't reach through Wine — it matters to CrossOver's own tooling, not to ACE.

**FineWine status:** no patch currently hides this. dw-proton does not hide it either (on Linux, ACE tolerates the telltale exports, so dw-proton doesn't bother). Whether ACE actually reads the CPUID brand string for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

### 2.2 AVX / AVX2 / AVX-512

| Feature | Status under Rosetta 2 |
|---|---|
| **AVX** | ✅ Supported since macOS 15 (Sequoia) |
| **AVX2** | ✅ Supported since macOS 15 |
| **AVX-512** | ❌ **Still unsupported** — raises `SIGILL` |

A binary probing for AVX-512 (present on any real gaming CPU) can detect translation or crash. macOS 15+ added AVX and AVX2, but AVX-512 remains a gap.

**FineWine status:** CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1` unless you set it to `0`. No GPTK dependency — this is handled by the Rosetta host.

### 2.3 Memory ordering and timing

Apple Silicon runs in **Apple TSO mode**, which is x86-TSO-compatible. Instruction-timing side channels are theoretically usable but **no evidence ACE uses them**.

---

## 3. Wine environment fingerprints

Real Windows never exports these symbols. Their presence betrays Wine:

### 3.1 Wine-only exported symbols

```text
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, wine_server_fd_to_handle,
           __wine_enter_vm86, __wine_set_signal_handler
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name,
           __wine_dll_register_16, __wine_dll_unregister_16, __wine_kernel_init
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only; never on NT+)
```bash

### 3.2 The `HideWineExports` patch

The **`ntdll-Hide_Wine_Exports`** patch (from wine-staging, also bundled in Proton) filters these telltale exports out of `LdrGetProcedureAddress`.

**Gate:** registry `HKCU\Software\Wine` value **`HideWineExports`** (or per-app `HKCU\Software\Wine\AppDefaults\<app.exe>`). True values: `y`, `Y`, `t`, `T`, `1` (via `IS_OPTION_TRUE`).

```bash

# Inside the bottle, via wine reg:

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app:

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f
```text

**FineWine status:** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try*, not a known requirement.

### 3.3 Other environment tells

| Tell | Reachable by ACE? |
|---|---|
| The `HKCU\Software\Wine` registry key itself | ✅ Yes — ACE can enumerate registry |
| The **`Z:` drive** mapping the unix root (default Wine prefix behavior) | ✅ Yes — ACE can enumerate drives |
| Wine's `RtlGetVersion` returning a Wine-built table | ✅ Yes — ACE can call `RtlGetVersion` |

---

## 4. OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```text
Values read: CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
             CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```yaml

### 4.1 Setting the Windows version

Set via **winecfg** → Windows Version → **Windows 10** or **Windows 11**. This writes the `CurrentVersion` keys so ACE reads a plausible build.

**FineWine status:** the `Arknights Endfield` bottle is already configured with `ProductName` spoofed to **Windows 11 Pro**. This is done in `scripts/create-bottle.sh`.

### 4.2 Which build does ACE want?

**Open question:** is build 19045 (Win10) enough, or does ACE want a specific 22H2 / Win11 build + matching `ProductName`? This is unmeasured — no ACE disassembly confirms the minimum accepted version.

---

## 5. The `wine-ntoskrnl` companion project (kernel-side spoofing)

`Etaash-mathamsetty/wine-ntoskrnl` — the basis for dw-proton's ntoskrnl work — implements kernel exports and CPU-flag/instruction emulation anti-cheats need:

- `InitializeSynchronizationBarrier`, `EnterSynchronizationBarrier`, `DeleteSynchronizationBarrier`, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`
- x86 instruction/flag emulation; the **`INT` instruction (`int 0x80`) is emulated and ignored** as an anti-VM check
- Got "some XignCode3 games working"

Project is marked **dead / being upstreamed**. ⚠️ The README implemented flags `PF`/`SF`/`OF` but **`AF` was still a TODO**.

---

## 6. The critical caveat

For **Arknights: Endfield specifically**, the only documented stock-Proton abort (GE #433) was **`unimplemented function msimg32.dll.AlphaBlend`** — **not** an `ntoskrnl.exe` function. So "ntoskrnl is *the* Endfield blocker" is **inference, not established**; the specific ACE-triggering export is unidentified.

Also: the "ACE has a Steam Deck + Wine hardware allowlist" claim is **UNVERIFIABLE** — no primary source supports it. AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." **Do not build a strategy around ACE tolerating Wine by design.**

---

## 7. Cheap spoofs to try with NO rebuild

These are user-level changes inside the bottle — no rebuild required:

```bash

# 1. Set Windows version (via CrossOver GUI: winecfg → Windows Version)

# Bottle is already set to Windows 11 Pro via create-bottle.sh

# 2. Hide Wine exports

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# 3. Retest Endfield; compare failure signature to the known baseline

```json

**Decision tree:**

| Result | Meaning | Next step |
|---|---|---|
| ACE progresses further | Blocker is environment detection | Spoofs help; iterate |
| ACE aborts identically | Blocker is the kernel-API surface | Need the dw-proton patches (`patches/stage2-dwproton/`) |
| ACE force-quits with no abort | Categorical rejection | Likely fatal — investigate ACE's environment verdict first |

---

## 8. The actual load-bearing fixes (what FineWine actually ships)

The spoofs above are *optional levers*. The fixes that **actually make Endfield launch** are:

### 8.1 Rosetta 2 signal fixes (stage 1)

Two novel discoveries in `dlls/ntdll/unix/signal_x86_64.c`:

1. **`0F 1F` NOP-skip:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Rosetta 2 erroneously raises an illegal-instruction fault on them. The fix decodes the NOP length and skips past it.

2. **Privileged-instruction classification:** ACE's driver reads `mov rbx, cr3` as an anti-VM probe. On real x86 this is a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 it arrives as an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. The fix inspects the faulting opcode and delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### 8.2 dw-proton anti-cheat port (stage 2)

1. **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`): tpshell hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher`. The patch spoofs `GetProcAddress` to return an `int3` stub.
2. **17 `ntoskrnl.exe` kernel backports** (`ntoskrnl.exe`): implementations and stubs for missing NT kernel exports ACE's driver calls.
3. **`NtDelayExecution` QPC timing** (`ntdll.so`): relative waits replaced with high-resolution QPC spin loops.

### 8.3 ACE-CORE driver init fix (stage 2, late 2026)

The late-2026 `ACE-CORE*.sys` driver inspects the `DriverInit` return address and bug-checks when it's not a kernel address (bits 48–63 clear = user space). The fix ORs `0xFFFF800000000000` into the return address on the stack before jumping to `DriverInit`.

Additionally, ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` without one. FineWine ships an `lsass.exe` stub and starts it from `wineboot`.

---

## 9. Detection surface reference table

| Detection vector | What ACE sees on macOS | Spoof/fix | Status |
|---|---|---|---|
| CPUID brand string | `VirtualApple @ X.XXGHz` | None currently | ⚠️ Unproven if ACE reads it |
| CPUID vendor | `GenuineIntel` (correct) | Rosetta 2 provides it | ✅ Passes |
| AVX-512 | Unsupported → `SIGILL` | None | ⚠️ Unproven if ACE probes it |
| Wine exports | `wine_get_version` etc. | `HideWineExports` registry value | 🔧 Optional, not proven necessary |
| `HKCU\Software\Wine` key | Present | Registry edit | 🔧 Optional |
| `Z:` drive | Maps to `/` | None | ⚠️ Unproven if ACE enumerates drives |
| OS version/build | Wine's built-in table | winecfg → Windows 10/11 | ✅ Bottle set to Win11 Pro |
| `RtlGetVersion` | Wine's implementation | Reads `CurrentVersion` keys | ✅ Spoofed via winecfg |
| `KiUser*Dispatcher` | Real Wine addresses | int3 stub via `GetProcAddress` spoof | ✅ **Load-bearing fix** |
| `ntoskrnl.exe` exports | Missing functions | 17 em-backports + ACE-CORE additions | ✅ **Load-bearing fix** |
| `mov cr3` probe | Wrong exception code | Rosetta privileged-instruction fix | ✅ **Load-bearing fix** |
| `0F 1F` NOPs | Illegal-instruction fault | NOP-skip in `segv_handler` | ✅ **Load-bearing fix** |
| `NtDelayExecution` timing | Relative wait granularity | QPC-based spin loop | ✅ **Load-bearing fix** |
| `DriverInit` return address | User-space address | Kernel-bit OR on stack | ✅ **Load-bearing fix** |
| `lsass.exe` process | Absent | Stub `lsass.exe` + wineboot start | ✅ **Load-bearing fix** |

---

## 10. Troubleshooting

### 10.1 ACE still force-quits after all spoofs applied

If ACE force-quits with **no** `unimplemented function` abort and **no** `KeBugCheckEx`, the blocker is likely a categorical environment check no user-space patch can satisfy. Capture the failure with `scripts/01-capture-failure.sh` and open an issue.

### 10.2 `HideWineExports` doesn't seem to help

The patch only hides exports from `LdrGetProcedureAddress`. It does **not** hide:
- The `HKCU\Software\Wine` registry key itself
- The `Z:` drive
- Wine's `RtlGetVersion` behavior
- The CPUID brand string

If ACE reads any of these, `HideWineExports` won't help.

### 10.3 Game launched before but now abort
