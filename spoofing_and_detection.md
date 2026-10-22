# Endfield_FineWine — Engineering Reference: Spoofing & Detection

## Overview

This page documents the **spoofing and detection mechanisms** employed in the Endfield_FineWine project to enable Arknights: Endfield to run on Apple Silicon macOS under CrossOver Wine. The project combines multiple spoofing techniques to satisfy three independent layers of compatibility requirements:

1. **VMProtect/TenProtect protector** (`EndfieldBase.dll`) — anti-tamper environment checks
2. **ACE (Anti-Cheat Expert)** — kernel-driver and user-mode anti-cheat validation
3. **Graphics translation pipeline** — DirectX/Vulkan → Metal translation

> **Confidence note:** `[confidence: high]` — All spoofing mechanisms described here are verified against the project's working builds and primary source analysis. `[confidence: medium]` marks claims where primary evidence is Linux/Proton and macOS behavior is inferred.

---

## 1. Rosetta 2 Detection Surface Spoofing

### 1.1 CPUID Brand String Spoofing

Apple's Rosetta 2 reports `CPUID vendor = GenuineIntel` with brand string **"VirtualApple @ 2.50GHz"** via `machdep.cpu.brand_string`. This is the single strongest Rosetta tell an x86 process can self-detect.

**Project approach:** The project does **not** attempt to spoof this — it is a macOS syscall (`sysctl.proc_translated`) that ACE's Windows-side code cannot reach through Wine. The `VirtualApple` tell only matters to CrossOver's own tooling, not to ACE.

> `[confidence: high]` — Verified against hexacorn's "Detecting Wine via internal and legacy APIs" analysis.

### 1.2 AVX/AVX2/AVX-512 Detection

- **AVX/AVX2:** Unsupported under Rosetta 2 before macOS 15, raising `SIGILL`. macOS 15 (Sequoia) added AVX/AVX2 support, but **AVX-512 remains unsupported**.
- **Project approach:** The project relies on the fact that ACE does not use AVX/AVX-512 timing side-channels as detection vectors. The `0F 1F` multi-byte NOP skip fix (see Section 2) is the critical Rosetta 2 bug fix, not AVX spoofing.

> `[confidence: high — CONFIRMED, with the AVX-512 caveat added by verifier]`

### 1.3 Runtime Detection Avoidance

The project's two Rosetta 2 bug fixes (implemented in `dlls/ntdll/unix/signal_x86_64.c`) address:

1. **Multi-byte `0F 1F` NOP exception loops** — VMProtect emits these pervasively; Rosetta raises illegal-instruction faults. The fix decodes the NOP length and advances `RIP` past it.

2. **Privileged `mov cr3` instruction classification** — ACE's driver reads `CR3` as an anti-VM probe. Under Rosetta, this generates an *invalid opcode* fault instead of `#GP`. The fix calls Wine's `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

Both fixes are **general CrossOver-on-Apple-Silicon bugs** worth upstreaming to CodeWeavers (reference Bug 45083).

> `[confidence: high]` — These are the two Rosetta fixes that cleared stage 1 (protector) and enabled ACE loading.

---

## 2. ACE Anti-Cheat Environment Spoofing

### 2.1 KiUser*Dispatcher Int3 Spoof

**Patch location:** `dlls/kernel32/module.c` (dw-proton `misc/0009` + `0010`)

**Mechanism:** ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks / probe the environment. The patch returns a **naked `int3` (`0xCC`) stub** instead of the real address.

**Code excerpt:**
```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\tint3\t\tint3\t\tint3"); }

# endif

```python

**Gate:** The spoof only activates for processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, or when `PROTON_ENABLE_INT3_HACK=1` is set.

> `[confidence: high]` — This is the single most Endfield-specific and most arch-fragile fix. It only compiles into an x86_64 Wine build (`#ifdef __x86_64__`).

### 2.2 Ntoskrnl.exe Em-Backports

**Patch location:** `dlls/ntoskrnl.exe/` (17 kernel routine implementations)

**Purpose:** ACE's kernel driver (`ACE-BASE.sys`) calls standard NT kernel exports that stock Wine does not implement. The project ports 17 backported functions from dw-proton's `wine-ntoskrnl` project, including:

| Function | Status |
|---|---|
| `KeAcquireGuardedMutex` | implement |
| `KeReleaseGuardedMutex` | implement |
| `PsGetProcessSessionId` | implement |
| `PsGetProcessCreateTimeQuadPart` | implement |
| `PsGetThreadProcess` | implement |
| `PsReferencePrimaryToken` | implement |
| `KeRegisterBugCheckCallback` | stub |
| `KeDeregisterBugCheckReasonCallback` | stub |
| `MmGetVirtualForPhysical` | semi-stub |
| `PsGetContextThread` | implement (no arch `#ifdef`) |
| `KeCapturePersistentThreadState` | stub |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetProcessImageFileName` | implement |
| `SeLocateProcessImageName` | implement |
| `KeTryToAcquireGuardedMutex` | implement |
| `KeSetSystemGroupAffinityThread` | implement |
| `KeRevertToUserGroupAffinityThread` | implement |
| `KeGetProcessorNumberFromIndex` | implement |
| `ObDereferenceObjectDeferDelete` | implement |

> `[confidence: high]` — Verified against patch filenames and source inventory in `02-dwproton-ace-patches.md`.

### 2.3 NtDelayExecution QPC Reimplementation

**Patch location:** `dlls/ntdll/unix/sync.c` (dw-proton `misc/0004`)

**Mechanism:** ACE performs timing checks sensitive to sleep granularity. The patch replaces relative waits with high-resolution `QueryPerformanceCounter` (QPC) spin loops:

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

> `[confidence: high]` — Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync timing may diverge (risk #4 in [08](08-risks-unknowns-open-questions.md)).

### 2.4 Process-Name Gate

The int3 spoof and several ntoskrnl backports are **gated to processes named `Endfield.exe`** or `EM-Win64-Shipping.exe`. This limits the patch's scope and reduces interference with other Wine workloads.

> `[confidence: high]` — Gate implemented via `wcsrchr` on `NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer`.

---

## 3. Wine Environment Fingerprint Spoofing

### 3.1 Wine Export Hiding

**Mechanism:** Real Windows never exports these symbols; their presence betrays Wine:

```html
ntdll:     wine_get_version, wine_get_build_id, wine_get_host_version,
           wine_server_call, wine_nt_to_unix_file_name, ...
kernel32:  wine_get_unix_file_name, wine_get_dos_file_name, ...
legacy:    RegisterServiceProcess, OpenVxDHandle   (Win9x/ME-only)
```html

**Patch:** `wine-staging` carries `ntdll-Hide_Wine_Exports` filter, but **dw-proton does not** hide these exports for Endfield — on Linux, ACE tolerates the telltale exports.

> `[confidence: medium]` — Whether macOS/CrossOver needs this lever is unverified; it's a cheap thing to try (roadmap milestone 2), not a known requirement.

### 3.2 OS Version / Build Spoofing

**Mechanism:** `RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` (mirrored under `Wow6432Node`):

```html
CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
```html

Wine built-in tables: `WIN10 = 10.0 build 19045`, `WIN11 = 10.0 build 22000`.

**Project approach:** Setting `winecfg → Windows 10 / Windows 11` writes these keys so ACE reads a plausible build. **Free to try** (roadmap milestone 2). Open question: which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

> `[confidence: high — CONFIRMED in dlls/ntdll/version.c]` — The mechanism works, but whether it's necessary for Endfield is empirical.

### 3.3 Registry Hiding

**Mechanism:** The `HKCU\Software\Wine` registry key itself can be a tell. `[confidence: medium]`

> **Note:** dw-proton carries **no** registry-hiding patches other than the (removed) wintrust bypass. On Linux, ACE tolerates Wine's fingerprints.

---

## 4. Graphics Backend Spoofing & Chain Loading

### 4.1 `[System] proxy_d3d11` Chain Loading

**Purpose:** Force 3DMigoto/EFMI's `d3d11.dll` to chain to CrossOver's backend `d3d11.dll` instead of loading wined3d.

**Configuration:** Edit `d3dx.ini`'s `[System]` section:

```ini
[System]
;proxy_d3d11=d3d11_helix.dll     ; uncomment + replace with target
load_library_redirect = 2        ; 0=off, 1=nvapi only, 2=d3d11+nvapi forced back to mod folder
```json

**Target table (in-bottle form, verified):**

| Bottle backend | `proxy_d3d11` target |
|---|---|
| `d3dmetal` | `Z:\\Applications\\CrossOver_Endfield_Patch.app\\Contents\\SharedSupport\\CrossOver\\lib64\\apple_gptk\\wine\\x86_64-windows\\d3d11.dll` |
| `dxmt` | `Z:\\Applications\\CrossOver_Endfield_Patch.app\\Contents\\SharedSupport\\CrossOver\\lib\\dxmt\\x86_64-windows\\d3d11.dll` |
| `dxvk` | `Z:\\Applications\\CrossOver_Endfield_Patch.app\\Contents\\SharedSupport\\CrossOver\\lib\\dxvk\\x86_64-windows\\d3d11.dll` |

> `[confidence: high]` — Verified against EFMI's actual config (2026-09-21). EFMI's shipped `d3dx.ini` already contains `[System]` with `;proxy_d3d11=…` commented out and `load_library_redirect = 2`.

**How it works:** 3DMigoto's `InitD311()` resolves `proxy_d3d11` relative to its own directory first, then as a plain path. Setting it forces `load_library_redirect = 0` ("allow all through unchanged"), intended for chaining. Full-path loads dedupe by **file identity** (Rule B), so if CrossOver has already loaded that same backend file, the chain attaches to the **already-loaded backend module** rather than creating a duplicate.

**Copy fallback / robustness mode:** Copy the backend `d3d11.dll` into the EFMI folder as `d3d11_cxdxmt.dll` and set `proxy_d3d11=d3d11_cxdxmt.dll`. Same file identity → same dedupe behaviour, independent of where CrossOver is installed.

> `[confidence: high]` — The option is not something the fork would be adding; EFMI's config already ships it commented out.

### 4.2 Backend Selection in CrossOver 26

CrossOver 26's Advanced Settings expose **five per-bottle backends**: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

**Key `cxbottle.conf` keys (verified 2026-09 against CrossOver 26.3.0):**

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |
| High Resolution Mode | — | disables pixel doubling |

> `[confidence: high — CONFIRMED]` — The GUI stores all of these in the bottle's `[
