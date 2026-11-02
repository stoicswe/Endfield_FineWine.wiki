# Executive Summary (Historical)

> **⚠️ Historical Document** — This executive summary was written on **2026-07-14** during the research phase, *before* implementation began. The project has since **succeeded**; the actual working solution is documented in [The Working Solution](13-working-solution.md), and the observed failure signature is captured in [Milestone 1 Results](10-milestone-1-results.md).
>
> **Known correction:** The original research stated Endfield uses Unreal Engine 5; runtime verification confirms it is **Unity IL2CPP** (Unity 2021.3.34f5).

---

## The Problem

**Arknights: Endfield** (Gryphline / Tencent) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat (a rebrand of TenProtect, "TP"). On macOS through CrossOver, the game does not launch:

- CodeWeavers' own compatibility test shows the Gryphlink launcher rendering **a single ~1 ms frame and then the app is force-quit** by ACE
- CodeWeavers rates it **"Installs, Will Not Run"** and officially does not support it due to anti-cheat issues

---

## Why Linux Solved It (and How)

ACE ships a Windows **kernel driver** (`ACE-BASE.sys`) plus a **user-mode** component. Wine/CrossOver cannot load a real Windows kernel driver — so any game that *hard-requires* the driver is impossible under Wine.

Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still calls into Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

**dw-proton** (Dawn Winery, the "gacha games" Proton fork) makes Endfield launch on Linux with four Wine patches — GE-Proton's maintainer explicitly identified them as commit `b816be489…` *"4 misc patches imported from upstream wine"*:

| # | Patch | Purpose |
|---|-------|---------|
| 1 | **int3-stub hack** (`dlls/kernel32/module.c`) | Intercept `GetProcAddress` for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` and return a naked `int3` (`0xCC`) stub. Defeats ACE's TenProtect dispatcher-hook / environment probe. Guarded by `#ifdef __x86_64__`; gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`; force-enable via `PROTON_ENABLE_INT3_HACK=1`. |
| 2 | **`ntoskrnl.exe` "em-backports"** (Etaash Mathamsetty) | Implement/stub kernel functions ACE calls: `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and ~a dozen more. |
| 3 | **`NtDelayExecution` via QPC** (`dlls/ntdll/unix/sync.c`) | Reimplement relative waits using `QueryPerformanceCounter` + busy-select because *"some applications are very timing sensitive."* |
| 4 | **Wintrust signature-check bypass** | Hide `winex11`/`winewayland` from ACE — **removed** from the tree and **macOS-irrelevant** (CrossOver uses `winemac.drv`). |

On Linux this is sufficient: GamingOnLinux / AreWeAntiCheatYet report Endfield **working** on current dw-proton.

---

## Why macOS Is Harder Than Linux

CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64, with a **`win32on64`** scheme for 32-bit code, a Metal graphics stack (D3DMetal / DXMT / DXVK+MoltenVK), and Mach-based synchronization (MSync). Every extra layer is surface area the Linux fix never had to survive:

| Challenge | Impact |
|-----------|--------|
| **`#ifdef __x86_64__` guard** on the int3 hack | Only compiles into an x86_64 Wine (i.e., the Rosetta-translated build). A future **native arm64** CrossOver would not include it — and CrossOver is moving that way (dropping Rosetta ahead of Apple removing it in ~macOS 28; CrossOver 27 retires 32-bit bottles and Intel Macs). |
| **`win32on64` requires CodeWeavers' patched clang/LLVM** | Source may have been removed from CrossOver tarballs after v20.0.1. |
| **ACE is timing-sensitive** | The QPC busy-wait was validated on Linux x86_64; Rosetta 2 translation could perturb timing. |
| **ACE may fingerprint the Rosetta environment** | CPUID brand string `VirtualApple`, missing AVX-512 — vectors that don't exist on Linux. |

---

## The Single Most Important Open Question (at time of writing)

> **Nobody has captured the *actual* failure signature of Endfield on stock CrossOver/macOS.**

The only documented stock-Proton abort in the primary source (GE issue #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So it is *not yet proven* that the ntoskrnl backports are even the relevant fix on macOS, versus an ACE environment force-quit that no user-space patch can cure.

⚠️ **This must be resolved first** (it's free) before any build effort.

---

## Decision Framework (Go / No-Go)

Run the cheap experiments in [Implementation Roadmap](09-implementation-roadmap.md) **in order**; each is a gate:

```mermaid
flowchart TD
    M1[Milestone 1: Observe real failure on stock CrossOver<br/>WINEDEBUG logs] -->|Missing function abort| M2[Milestone 2: Free user-space spoofs<br/>winecfg → Windows 10/11; HideWineExports]
    M1 -->|Categorical ACE force-quit| KILL[STOP: Likely fatal]
    M2 --> M3[Milestone 3: Linux baseline + patch bisect<br/>Prebuilt dw-proton on x86_64 Linux]
    M3 --> M4[Milestone 4: Toolchain proof<br/>Build unmodified win32on64 Wine, swap into CrossOver, re-sign, launch trivial app]
    M4 --> M5[Milestone 5: Port minimal patch subset<br/>Rebuild, swap, retest Endfield]
    M5 --> M6[Milestone 6: Graphics + timing tuning<br/>Only after it launches]
```

**Kill criteria:** If Milestone 1 shows ACE force-quitting categorically with no fixable abort, or Milestone 3 shows the fix depends on the `#ifdef __x86_64__` int3 hack *and* your only viable CrossOver base is native-arm64, the project is likely a dead end and further effort isn't warranted.

---

## Honest Assessment (2026-07-14)

| Aspect | Assessment |
|--------|------------|
| **Theoretically possible** | ✅ Yes — Linux proves the missing kernel functions can be stubbed and the dispatcher probe defeated |
| **Practically hard** | ✅ Yes — Rosetta, `win32on64`, custom clang, code-signing, timing divergence |
| **Proven viable** | ❌ **Not yet** — the macOS failure signature is unknown; the `#ifdef __x86_64__` guard is a concrete reason a native arm64 CrossOver build would differ |
| **Wildcards** | (a) Whether ACE's macOS behavior is a fixable abort or categorical force-quit<br>(b) Whether x86_64-under-Rosetta CrossOver Wine remains buildable and behaves like Linux under ACE's timing checks |

The roadmap is designed to answer both cheaply and early.

---

## Current Status (2026-09-23)

✅ **PROJECT SUCCEEDED** — Arknights: Endfield runs on Apple Silicon macOS under a custom-patched CrossOver Wine:

- Past the VMProtect/TenProtect protector
- Past the **ACE (Anti-Cheat Expert)** anti-cheat
- Rendering through Apple's **D3DMetal**
- Into the login screen and gameplay

**Verified on:** Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md)).

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [The Working Solution](13-working-solution.md) | ✅ The two Rosetta fixes, full patch set, deploy process, and graphics/rpath lessons learned |
| [Milestone 1 Results](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver (stage-1 protector loop) |
| [Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) | Why dw-proton patches were necessary-but-not-sufficient |
| [Stage 1 Protector Fault](12-stage1-protector-fault.md) | Root cause analysis: Rosetta rejects a plain NOP |
| [Implementation Roadmap](09-implementation-roadmap.md) | The ordered, de-risking milestone plan with concrete commands |
| [Risks & Unknowns](08-risks-unknowns-open-questions.md) | Ranked risk register and contradictions between sources |

---

## Quick Links

- **User Guides:** [Installation](installation.md) · [Graphics & Performance](graphics-performance.md) · [Troubleshooting](troubleshooting.md)
- **Technical Deep Dive:** [Technical Architecture](technical.md) · [ACE-CORE Regression](project-information/14-ace-core-regression.md)
- **Project Repository:** [Endfield_FineWine on GitHub](https://github.com/stoicswe/Endfield_FineWine)
- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)