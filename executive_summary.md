# Executive Summary — Project History

> **Section:** Project History · **Page:** `executive_summary`  
> **Status:** ⚠️ **Historical document** — written during the 2026-07-14 research phase, before implementation began. The project has since **succeeded**; the observed failure signature and the actual working solution are documented separately (see [Related Documentation](#related-documentation)).  
> **Known correction:** Endfield is **Unity IL2CPP**, not Unreal Engine 5 as stated in the original research notes.

---

## 1. Overview

This page is the **pre-implementation executive summary** for the Endfield_FineWine project. It captures the problem statement, the Linux reference solution, the macOS-specific obstacles, and the go/no-go decision framework that guided the early research phase.

It is kept in the wiki as a **historical record** of how the project was de-risked. For the current state of the project, see:

| Document | What it covers |
|---|---|
| [13-working-solution.md](13-working-solution.md) | ✅ The actual working solution: the two Rosetta 2 fixes, the full patch set, deployment, and lessons learned. |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver (the stage-1 protector loop). |
| [installation.md](../installation.md) | Full user-facing requirements, build, deploy, bottle creation, and launch instructions. |
| [troubleshooting.md](../troubleshooting.md) | Common failures and fixes. |

---

## 2. The Problem

**Arknights: Endfield** (Gryphline / Tencent) does not launch on macOS through CrossOver. CodeWeavers' own compatibility test showed the Gryphline launcher rendering a single ~1 ms frame before the app was **force-quit by ACE** (Anti-Cheat Expert). CodeWeavers rates the title *"Installs, Will Not Run"* and officially does not support anti-cheat issues.

### What ACE is

- **ACE = Anti-Cheat Expert**, Tencent's anti-cheat, a rebrand of **TenProtect ("TP")** renamed in 2021.
- ACE ships a Windows **kernel driver** (`ACE-BASE.sys`) plus a **user-mode** component.
- Wine/CrossOver **cannot load a real Windows kernel driver**, so any game that hard-requires the driver is impossible under Wine.
- Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still calls Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

### Process tree (observed under Wine)

Endfield spawns, among others:
- `QtWebEngineProcess.exe` (Qt WebEngine, Chromium-based)
- `CefViewWing.exe` (Chromium Embedded Framework)
- `ACE-Service64.exe` / `ACE-Setup64.exe`
- `Endfield.exe` (the game)
- `EM-Win64-Shipping.exe` (a shipping game binary)

---

## 3. Why Linux Solved It

**dw-proton** (Dawn Winery, the "gacha games" Proton fork) makes Endfield launch on Linux. GE-Proton's maintainer explicitly identified the fix as commit `b816be489…` — *"4 misc patches imported from upstream wine"*:

| # | Patch | File | Purpose |
|---|---|---|---|
| 1 | **int3-stub hack** | `dlls/kernel32/module.c` | Intercept `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`; return a naked `int3` (`0xCC`) stub instead of the real address. Defeats ACE's TenProtect dispatcher-hook / environment probe. |
| 2 | **ntoskrnl.exe "em-backports"** | `dlls/ntoskrnl.exe/` | Implement/stub kernel functions ACE calls — e.g. `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and ~a dozen more. |
| 3 | **NtDelayExecution via QPC** | `dlls/ntdll/unix/sync.c` | Reimplement relative waits using `QueryPerformanceCounter` + busy-select, because "some applications are very timing sensitive." |
| 4 | **wintrust signature-check bypass** | `dlls/wintrust/wintrust_main.c` | Hide `winex11`/`winewayland` from ACE. dw-proton's only detection-evasion patch; since **removed** and macOS-irrelevant (CrossOver uses `winemac.drv`). |

The int3 hack is **guarded by `#ifdef __x86_64__`** and gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe` (force-enable via `PROTON_ENABLE_INT3_HACK=1`).

dw-proton also moved all its Wine patches **out of `patches/wine/`** into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`) as of release `11.0-2`. The implementer must diff that fork, not look for `patches/wine/`.

On Linux this is enough: GamingOnLinux / AreWeAntiCheatYet report Endfield **working** on current dw-proton.

---

## 4. Why macOS Is Harder Than Linux

CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64, with a **`win32on64`** scheme for 32-bit code, a Metal graphics stack (D3DMetal / DXMT / DXVK+MoltenVK), and Mach-based synchronization (MSync). Every extra layer is surface area the Linux fix never had to survive:

| Obstacle | Detail |
|---|---|
| **Rosetta 2 translation** | The whole 64-bit Wine process runs under Rosetta 2 (x86_64 → arm64). The int3 hack's `#ifdef __x86_64__` guard means it only compiles into an x86_64 Wine. |
| **Native arm64 transition** | CrossOver is moving toward native arm64 (dropping Rosetta ahead of Apple removing it in ~macOS 28). A future native arm64 CrossOver would not include the int3 fix. |
| **Build toolchain** | `win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable (GabLeRoux issue #51, May 2025). |
| **Timing sensitivity** | ACE is explicitly timing-sensitive; the QPC busy-wait was validated on Linux x86_64, and Rosetta 2 translation could perturb timing. |
| **Rosetta fingerprinting** | ACE may fingerprint the Rosetta environment specifically (CPUID brand string `VirtualApple`, missing AVX-512) — vectors that don't exist on Linux. |

### Rosetta 2 detection surface

x86_64 code (Wine's x86_64 build and ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells ACE could use:

1. **CPUID brand string contains `VirtualApple`** (CPUID leaves `0x80000002`–`0x80000004`; `machdep.cpu.brand_string` → `"VirtualApple @ 2.50GHz"`). The single strongest Rosetta tell an x86 process can self-detect.
2. **AVX / AVX2 / AVX-512** were unsupported under Rosetta 2 before macOS 15, raising SIGILL. macOS 15 added AVX and AVX2, but **AVX-512 is still unsupported**.
3. Memory-ordering (Apple TSO mode) and instruction-timing side channels are theoretically usable, but no evidence ACE uses them.

---

## 5. The Single Most Important Open Question (at the time)

> **Nobody had captured the actual failure signature of Endfield on stock CrossOver/macOS.**

The only documented stock-Proton abort in the primary source (GE issue #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So it was not yet proven that the ntoskrnl backports were even the relevant fix on macOS, versus an ACE environment force-quit that no user-space patch could cure.

This had to be resolved **first** (it was free) before any build effort.

---

## 6. Decision Framework (Go / No-Go)

The cheap experiments were to be run **in order**; each was a gate:

### Step 1 — Observe the real failure

Capture WINEDEBUG logs on stock CrossOver. This tells you whether the blocker is a missing function (fixable) or a categorical ACE force-quit (likely fatal).

```bash

# In a dedicated bottle, launch the launcher/game with Wine debug logging

<CrossOver wine> --bottle <bottle> --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-launch.log

# Also watch the macOS side

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info
```bash

### Step 2 — Free user-space spoofs (no rebuild)

Isolate "environment detection" from "kernel-API surface":

```bash

# Set Windows 10/11 for the bottle

<CrossOver winecfg>   # GUI → Windows Version → Windows 10 (or 11)

# Hide Wine exports

<CrossOver wine> reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app:

<CrossOver wine> reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f

# Retest and compare to the Step 1 baseline

```python

### Step 3 — Linux baseline + patch bisect (no macOS compilation)

Prove the fix on x86_64 Linux with prebuilt dw-proton, and find the minimal load-bearing patch subset to port.

### Step 4 — Toolchain proof

Build **unmodified** `win32on64` Wine, swap into CrossOver, re-sign, and launch a trivial app (notepad/winecfg). Validates the whole build/swap/sign/load pipeline before adding patch risk.

### Step 5 — Port the minimal patch subset

Apply the patches from Step 3, rebuild, swap, retest Endfield. First real integration milestone.

### Step 6 — Graphics + timing tuning

Only after the game launches.

### Kill criteria

- If Step 1 shows ACE force-quitting categorically with no fixable abort → likely a dead end.
- If Step 3 shows the fix depends on the `#ifdef __x86_64__` int3 hack **and** the only viable CrossOver base is native-arm64 → the project is likely a dead end.

---

## 7. Honest Assessment

The project was **theoretically possible, practically hard, and not yet proven viable** at the time of writing.

The Linux fixes proved the missing kernel functions could be stubbed and the dispatcher probe could be defeated. The wildcards were:

1. **(a)** Whether ACE's macOS behavior was a fixable abort or a categorical force-quit.
2. **(b)** Whether an x86_64-under-Rosetta CrossOver Wine — the only build the known fix compiles into — remained buildable and behaved like Linux under ACE's timing checks.

The roadmap was designed to answer both cheaply and early.

---

## 8. Corrections & Superseded Information

The original research notes contained several inaccuracies that have since been corrected:

| Original claim | Corrected position |
|---|---|
| Endfield uses **Unreal Engine 5** | **Unity IL2CPP** — verified at runtime: the game loads `unityplayer.dll` + `GameAssembly.dll`, and `Player.log` reports `Initialize engine version: 2021.3.34f5`. |
| The blocker was presumed to be an `ntoskrnl.exe` missing-function abort | The actual failure (captured in [10-milestone-1-results.md](10-milestone-1-results.md)) is a **protector exception-dispatch loop in `EndfieldBase.dll`** (VMProtect/TenProtect anti-tamper) before ACE even loads. |
| The project was "not yet proven viable" | The project has since **succeeded** — see [13-working-solution.md](13-working-solution.md). |

---

## 9. Practical Examples

### Capturing the failure signature (Step 1)

```bash

# Full log using CX_LOG (CrossOver's wrapper overwrites exported WINEDEBUG)

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine" \
