# Executive Summary

> **Status (2026-12-10): Historical, superseded.** This page records the research-phase summary written on 2026-07-14, before implementation began. The project has since **succeeded**. What actually worked is documented in [13 — The Working Solution](13-working-solution.md); the observed failure signature is in [10 — Milestone 1 Results](10-milestone-1-results.md).
>
> **Superseded:** The engine is **Unity**, not Unreal Engine 5. Endfield is **Unity 2021.3 IL2CPP** (`unityplayer.dll` + `GameAssembly.dll`, confirmed at runtime), not Unreal Engine 5 as stated in the original text below.

---

## Overview

This executive summary captures the research-phase understanding (2026-07-14) of why *Arknights: Endfield*'s ACE anti-cheat ran on Linux under dw-proton but not on macOS under CrossOver, and it lays out the go/no-go decision framework for porting the fix.

It is kept as the record of how the project was de-risked before any code was written. Several assumptions in it were later corrected; each section notes where later findings changed the picture.

---

## The Problem

*Arknights: Endfield* (Gryphline / Tencent) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat, which is a rebrand of TenProtect ("TP"). On macOS through CrossOver, the game does not launch: CodeWeavers' own compatibility test shows the Gryphlink launcher rendering a single ~1 ms frame and then the app is force-quit by ACE. CodeWeavers rates it **"Installs, Will Not Run"** and officially does not work on anti-cheat issues.

ACE ships a Windows **kernel driver** (`ACE-BASE.sys`) plus a **user-mode** component. Wine/CrossOver cannot load a real Windows kernel driver, so any game that hard-requires the driver is impossible under Wine. Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still calls into Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

---

## Why Linux Solved It

**dw-proton** (Dawn Winery, the "gacha games" Proton fork) makes Endfield launch on Linux with four Wine patches. GE-Proton's maintainer explicitly identified them as commit `b816be489…` — "4 misc patches imported from upstream wine":

| # | Patch | File | Purpose |
|---|-------|------|---------|
| 1 | **int3-stub hack** | `dlls/kernel32/module.c` | Intercept `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`; return a naked `int3` (`0xCC`) stub instead of the real address. Defeats ACE's TenProtect dispatcher-hook / environment probe. Commented `/* workaround for tpshell */`. Guarded by `#ifdef __x86_64__`; gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`; force-enable via `PROTON_ENABLE_INT3_HACK=1`. |
| 2 | **`ntoskrnl.exe` em-backports** | `dlls/ntoskrnl.exe/` | Implement/stub kernel functions ACE calls — e.g. `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and ~a dozen more. |
| 3 | **`NtDelayExecution` via QPC** | `dlls/ntdll/unix/sync.c` | Reimplement relative waits using `QueryPerformanceCounter` + busy-select, because some applications are very timing sensitive. |
| 4 | **wintrust signature-check bypass** | `dlls/wintrust/` | Hide `winex11`/`winewayland` from ACE. **Removed** from current dw-proton and **macOS-irrelevant** (CrossOver uses `winemac.drv`). |

On Linux this is enough: GamingOnLinux / AreWeAntiCheatYet report Endfield **working** on current dw-proton.

---

## Why macOS Is Harder Than Linux

CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64, with a **`win32on64`** scheme for 32-bit code, a Metal graphics stack (D3DMetal / DXMT / DXVK+MoltenVK), and Mach-based synchronization (MSync). Every extra layer is surface area the Linux fix never had to survive:

| Challenge | Detail |
|-----------|--------|
| **Architecture guard** | The int3 hack's `#ifdef __x86_64__` means it only compiles into an x86_64 Wine (the Rosetta-translated build). A future **native arm64** CrossOver would not include it. CrossOver is moving that way (dropping Rosetta ahead of Apple removing it in ~macOS 28; CrossOver 27 retires 32-bit bottles and Intel Macs). |
| **Toolchain** | Building `win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1 (this specific claim is unverifiable but plausible). |
| **Timing sensitivity** | ACE is explicitly timing-sensitive; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present. |
| **Rosetta fingerprinting** | ACE may fingerprint the Rosetta environment specifically (CPUID brand string `VirtualApple`, missing AVX-512) — vectors that don't exist on Linux. |

---

## The Single Most Important Open Question

> **Nobody has captured the actual failure signature of Endfield on stock CrossOver/macOS.** The only documented stock-Proton abort in the primary source (GE issue #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So it is **not yet proven** that the ntoskrnl backports are even the relevant fix on macOS, versus an ACE environment force-quit that no user-space patch can cure.

⚠️ **This must be resolved first** (it's free) before any build effort.

---

## Decision Framework (Go / No-Go)

Run the cheap experiments in [09 — Implementation Roadmap](09-implementation-roadmap.md) **in order**; each is a gate:

### Milestone 1 — Observe the real failure (cheapest, most decisive)

Capture the failure on stock CrossOver using `scripts/01-capture-failure.sh`:

```bash

# In a dedicated bottle, launch the launcher/game with Wine debug logging

<CrossOver wine> --bottle <bottle> --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-launch.log

# Also watch the macOS side

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info
```javascript

**Decision:**
- If you see `wine: Call from … to unimplemented function ntoskrnl.exe.<X>, aborting` → **fixable**; `<X>` names the load-bearing patch family. Proceed.
- If you see `unimplemented function msimg32.dll.AlphaBlend` → note it; may be co-occurring.
- If ACE **force-quits with no unimplemented-function abort** → likely categorical; this is the **kill signal**. Investigate whether ACE logged an environment verdict before deciding to continue.

### Milestone 2 — Free user-space spoofs (no rebuild)

Isolate "environment detection" from "kernel-API surface" for free:

```bash

# Set Windows 10/11 for the bottle

<CrossOver winecfg>   # GUI → Windows Version → Windows 10 (or 11)

# Hide Wine exports

<CrossOver wine> reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f

# Or per-app:

<CrossOver wine> reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y /f

# Retest, compare to milestone-1 baseline

```json

**Decision:** ACE gets further → blocker is environment detection (spoofs help). Aborts identically → blocker is the kernel-API surface (need the dw-proton patches).

### Milestone 3 — Linux baseline + patch bisect (no macOS compilation)

Prove the fix on the platform where it's known to work, and find the **minimal** load-bearing patch subset to port:

1. On an **x86_64 Linux** box (or VM), install Endfield under prebuilt **dw-proton** (via ProtonPlus / Heroic / Lutris). Confirm it launches — establishes the known-good baseline.
2. Bisect the patches in `b816be489`:
  - Toggle the int3 hack off; see if it still launches.
  - Remove em-backports subsets; see which `ntoskrnl` functions are actually reached.
  - Remove the `NtDelayExecution` QPC patch; see if timing breaks.

**Output:** the minimal patch set that must be ported to macOS.

### Milestone 4 — Toolchain + swap + sign pipeline proof (first build, no patch risk)

Validate the entire build → swap → sign → load pipeline with an **unmodified** Wine, so any later failure is attributable to your patches, not the plumbing:

1. Obtain CrossOver `winecx` source matching your installed CrossOver's Wine base version.
2. Obtain the patched clang (`brew install gcenx/wine/cx-llvm`; if unavailable, compile bundled `clang/llvm` from the tarball).
3. Build **unmodified** `wine64` then `wine32on64` (x86_64, under Rosetta).
4. Swap the built binaries/libs into a copy of `CrossOver.app` (`Contents/SharedSupport/CrossOver/bin` + `lib*/wine`), **keeping** the `/lib64/apple_gpt` payload.
5. Re-sign + de-quarantine:
   ```bash
   codesign --force --deep --sign - CrossOver_patched.app
   xattr -drs com.apple.quarantine CrossOver_patched.app
   spctl -a -vv CrossOver_patched.app
```python
6. Launch a **trivial app** (notepad / winecfg) from the patched bundle.

**Decision:** Trivial app runs → pipeline works, proceed. Fails to load/sign → resolve code-signing risks before any patching.

### Milestone 6 — Port the minimal patch subset (first real integration)

Apply the minimal load-bearing subset onto the CrossOver Wine tree from milestone 4:

- the int3 `kernel32` hack (`dlls/kernel32/module.c`) — resolve conflicts with CrossOver's `win32on64` module.c;
- the required `em-backports` `ntoskrnl.exe` functions (whichever milestone 1/3 proved reached);
- the `NtDelayExecution` QPC patch (`dlls/ntdll/unix/sync.c`).

Rebuild → swap → re-sign → retest Endfield. Expect **rebase conflicts** (Proton Wine vs. `winecx`) — this is where the real engineering is.

**Decision:** Launcher survives past the 1-frame crash → major milestone; iterate on remaining aborts. Still force-quit → revisit risk #1/#4.

### Milestone 7 — Graphics + timing tuning (only after it launches)

- Try backends in order of likely fit: **DXMT (force DX11)** → **D3DMetal (DX12)** → **DXVK** → MoltenVK/Vulkan.
- Verify **timing stability** under Rosetta across a play session (QPC wait + MSync interaction). If ACE trips intermittently on timing, this is where it shows.

---

## Dependency Graph

```text
M0 inventory ─┐
M1 real failure ⭐ ── (kill gate: categorical force-quit → STOP)
M2 free spoofs ──── narrows: env-detection vs kernel-API
M3 linux bisect ─── produces: minimal patch set
                          │
M4 pipeline proof ─── (gate: build/swap/sign works)
                          │
M6 port patches ⭐ ─── (gate: launches past 1-frame crash)
                          │
M7 graphics/timing ── playable
```python

---

## Honest Assessment

Theoretically possible, practically hard, and **not yet proven viable** (at the time of writing).

The Linux fixes prove the missing kernel functions can be stubbed and the dispatcher probe can be defeated. The wildcards are:

1. **Whether ACE's macOS behavior is a fixable abort or a categorical force-quit.**
2. **Whether an x86_64-under-Rosetta CrossOver Wine — the only build the known fix compiles into — remains buildable and behaves like Linux under ACE's timing checks.**

The roadmap is designed to answer both cheaply and early.

**Kill criteria:** If milestone 1 shows a categorical ACE force-quit with no fixable abort, or milestone 3 shows the fix depends on the `#ifdef __x86_64__` int3 hack and your only viable CrossOver base is native-arm64, the project is likely a dead end and further effort isn't warranted.

---

## What Changed Since This Summary

| Original assumption | Corrected position |
|---------------------|--------------------|
| Engine is Unreal Engine 5 | **Unity 2021.3 IL2CPP** (`unityplayer.dll` + `GameAssembly.dll`) |
| Failure signature unknown | Captured in milestone 1: protector exception-dispatch loop in `EndfieldBase.dll` before ACE loads |
| ntoskrnl backports are the primary fix | Stage 1 (Rosetta NOP / privileged-instruction fixes) clears the protector; stage 2 (dw-proton) clears ACE |
| Project viability unproven | **Succeeded** — Endfield reaches the login screen on macOS under patched CrossOver 26.3 |

---

## Key Identifiers (for Grepping / RE)

```text
Anti-cheat:      ACE (Anti-Cheat Expert) = rebranded TenProtect / "TP" / "tpshell"
Kernel driver:   ACE-BASE.sys  (ACE-BASE64 NT Driver, CVE-2024-22830, v1.0.2202.6217)
User-mode procs: ACE-Service64
