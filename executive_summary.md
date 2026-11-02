# Executive Summary

> ⚠️ **Historical Document** — This executive summary was written on **2026-07-14** during the research phase, **before implementation began**. The project has since **succeeded**; the actual working solution is documented in [The Working Solution](13-working-solution.md), and the observed failure signature is captured in [Milestone 1 Results](10-milestone-1-results.md).
>
> **Known correction:** The original document states Endfield uses Unreal Engine 5; the engine is actually **Unity IL2CPP** (Unity 2021.3.34f5), confirmed at runtime.

---

## The Problem

**Arknights: Endfield** (Gryphline / Tencent) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat (a rebrand of TenProtect, "TP"). On macOS through CrossOver, the game does not launch: CodeWeavers' own compatibility test shows the Gryphlink launcher rendering **a single ~1 ms frame and then the app is force-quit** by ACE. CodeWeavers rates it *"Installs, Will Not Run"* and officially does not support it due to anti-cheat issues.

---

## Why Linux Solved It and How

ACE ships a Windows **kernel driver** (`ACE-BASE.sys`) plus a **user-mode** component. Wine/CrossOver cannot load a real Windows kernel driver — so any game that *hard-requires* the driver is impossible under Wine. Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still calls into Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

**dw-proton** (Dawn Winery, the "gacha games" Proton fork) makes Endfield launch on Linux with four Wine patches — GE-Proton's maintainer explicitly identified them as commit `b816be489…` *"4 misc patches imported from upstream wine"*:

| # | Patch | Purpose |
|---|-------|---------|
| 1 | **int3-stub hack** (`dlls/kernel32/module.c`) | Intercept `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`, return a naked `int3` (`0xCC`) stub. Defeats ACE's TenProtect dispatcher-hook / environment probe. Guarded by `#ifdef __x86_64__`; gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`; force-enable via `PROTON_ENABLE_INT3_HACK=1`. |
| 2 | **`ntoskrnl.exe` "em-backports"** (Etaash Mathamsetty) | Implement/stub kernel functions ACE calls — e.g., `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and ~a dozen more. |
| 3 | **`NtDelayExecution` via QPC** (`dlls/ntdll/unix/sync.c`) | Reimplement relative waits using `QueryPerformanceCounter` + busy-select, because *"some applications are very timing sensitive."* |
| 4 | **Wintrust signature-check bypass** | Hide `winex11`/`winewayland` from ACE — **removed** from the tree and **macOS-irrelevant** (CrossOver uses `winemac.drv`). |

On Linux this is enough: GamingOnLinux / AreWeAntiCheatYet report Endfield **working** on current dw-proton.

---

## Why macOS Is Harder Than Linux

CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64, with a **`win32on64`** scheme for 32-bit code, a Metal graphics stack (D3DMetal / DXMT / DXVK+MoltenVK), and Mach-based synchronization (MSync). Every extra layer is surface area the Linux fix never had to survive:

| Challenge | Impact |
|-----------|--------|
| **`#ifdef __x86_64__` guard** | The int3 hack only compiles into an x86_64 Wine. A future **native arm64** CrossOver would not include it — and CrossOver is moving that way (dropping Rosetta ahead of Apple removing it in ~macOS 28; CrossOver 27 retires 32-bit bottles and Intel Macs). |
| **Build toolchain** | `win32on64` requires **CodeWeavers' patched clang/LLVM**, whose source may have been removed from CrossOver tarballs after v20.0.1. |
| **Timing sensitivity** | The QPC busy-wait was validated on Linux x86_64; Rosetta 2 translation could perturb timing. |
| **Rosetta fingerprinting** | ACE may fingerprint the Rosetta environment specifically (CPUID brand string `VirtualApple`, missing AVX-512) — vectors that don't exist on Linux. |

---

## The Single Most Important Open Question (Resolved)

> **⚠️ This was the critical unknown at research time. It has since been resolved by Milestone 1.**

**Nobody had captured the *actual* failure signature of Endfield on stock CrossOver/macOS.** The only documented stock-Proton abort in the primary source (GE issue #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So it was *not yet proven* that the ntoskrnl backports are even the relevant fix on macOS, versus an ACE environment force-quit that no user-space patch can cure.

**Milestone 1 (capture the real failure) resolved this:** The actual failure is a **protector (VMProtect/TenProtect) exception-handling loop in `EndfieldBase.dll`** — a user-space-fixable class of problem, squarely on the dw-proton path. The existential risk of a categorical ACE force-quit was **downgraded** by this evidence.

---

## Decision Framework (Go / No-Go)

The roadmap in [Implementation Roadmap](09-implementation-roadmap.md) defines cheap, decisive gates — **do not compile anything until they've said "go"**:

| Step | Experiment | Decision Gate |
|------|------------|---------------|
| **1** | Observe the real failure on stock CrossOver (WINEDEBUG logs) | Blocker = missing function (fixable) vs. categorical ACE force-quit (likely fatal) |
| **2** | Free user-space spoofs (winecfg → Windows 10/11; `HideWineExports`) | Isolates "environment detection" from "kernel-API surface" |
| **3** | Linux baseline + patch bisect (prebuilt dw-proton on x86_64 Linux) | Confirms minimal load-bearing patch set to port, zero macOS compilation |
| **4** | Toolchain proof (build *unmodified* `win32on64` Wine, swap into CrossOver, re-sign, launch trivial app) | Validates entire build/swap/sign/load pipeline before adding patch risk |
| **5** | Port minimal patch subset, rebuild, swap, retest Endfield | First real integration milestone |
| **6** | Graphics + timing tuning | Only after it launches |

**Kill criteria:** If step 1 shows ACE force-quitting categorically with no fixable abort, or step 3 shows the fix depends on the `#ifdef __x86_64__` int3 hack *and* your only viable CrossOver base is native-arm64, the project is likely a dead end.

---

## Honest Assessment (Research Phase)

> **This assessment reflects the state of knowledge on 2026-07-14. The project has since proven viable.**

| Aspect | Assessment |
|--------|------------|
| **Theoretical possibility** | ✅ Proven by Linux/dw-proton |
| **Practical difficulty** | High — macOS-specific layers (Rosetta, win32on64, Metal stack) |
| **Proven viable?** | ❌ **Not yet** at research time — the macOS failure signature was unknown |
| **Critical wildcards** | (a) ACE macOS behavior: fixable abort vs. categorical force-quit<br>(b) x86_64-under-Rosetta CrossOver buildability and ACE timing behavior |

The roadmap was designed to answer both wildcards cheaply and early. **Milestone 1 answered wildcard (a): the blocker is a fixable protector-compat issue, not a kernel wall.**

---

## Current Status (2026-09-23)

| Component | Status |
|-----------|--------|
| **VMProtect/TenProtect protector** | ✅ Passes (Rosetta NOP-skip fix) |
| **ACE anti-cheat** | ✅ Fully passes — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`; no more driver-error-13 |
| **Unity engine** | ✅ Loads and initializes (`unityplayer.dll`, `GameAssembly.dll`) |
| **Graphics** | ✅ Via Apple D3DMetal / DXMT |
| **Login screen** | ✅ Renders — game playable to account login |
| **Gameplay** | ✅ Verified on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3) — 120 FPS max settings |

**Residual non-fatal issue:** One ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton's maintainer noted this abort "isn't really related" to the blocker; trivial stub = clean follow-up).

---

## Key Documents for Implementation

| Document | Purpose |
|----------|---------|
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, full patch set, deploy, and graphics/rpath lessons learned. |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver (stage-1 protector loop). |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux-vs-macOS log comparison: why dw-proton patches were necessary-but-not-sufficient. |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP). ✅ Solved. |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape. |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The ordered, de-risking milestone plan with concrete commands. |

---

## Quick Navigation

- **User Guides:** [Installation](installation.md) · [Graphics & Performance](graphics-performance.md) · [Troubleshooting](troubleshooting.md) · [16 GB Mac Performance](14-performance-on-16gb-macs.md)
- **Technical Deep Dive:** [Technical Architecture](technical.md) · [ACE-CORE Regression](project-information/14-ace-core-regression.md) · [Launcher QtWebEngine Crash](project-information/15-launcher-qtwebengine-crash.md)
- **Project History:** [Implementation Roadmap](project-information/09-implementation-roadmap.md) · [Risks & Unknowns](project-information/08-risks-unknowns-open-questions.md) · [References](project-information/references.md)

---

## License & Ethics Reminder

> This project is **compatibility work** (same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](../LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

**You must own the game.** This repository provides patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.