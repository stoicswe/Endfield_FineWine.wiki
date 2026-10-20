# Executive Summary

> ⚠️ **Historical document — the 2026-07-14 research phase, written before implementation.** The project has since **succeeded**; what actually worked is in [13-working-solution.md](13-working-solution.md), and the observed failure signature is in [10-milestone-1-results.md](10-milestone-1-results.md). Known correction: Endfield is **Unity IL2CPP**, not Unreal Engine 5 as stated below.

## The Problem

*Arknights: Endfield* (Gryphline / Tencent, Unity IL2CPP) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat (a rebrand of TenProtect, "TP"). On macOS through CrossOver, the game does not launch: CodeWeavers' own compatibility test shows the Gryphlink launcher rendering **a single ~1 ms frame and then the app is force-quit** by ACE. CodeWeavers rates it "Installs, Will Not Run" and officially does not work on anti-cheat issues.

## Why Linux Solved It and How

ACE ships a Windows **kernel driver** (`ACE-BASE.sys`) plus a **user-mode** component. Wine/CrossOver cannot load a real Windows kernel driver — so any game that *hard-requires* the `.sys` driver is impossible under Wine. Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still calls into Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

**dw-proton** (Dawn Winery, the "gacha games" Proton fork) makes Endfield launch on Linux with four Wine patches — GE-Proton's maintainer explicitly identified them as commit `b816be489…` "4 misc patches imported from upstream wine":

1. **The int3-stub hack** (`dlls/kernel32/module.c`): intercept `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` and return a naked `int3` (`0xCC`) stub instead of the real address (the original patch was commented `/* workaround for tpshell */` — tpshell = TenProtect shell). This defeats ACE's TenProtect dispatcher-hook / environment probe. **Guarded by `#ifdef __x86_64__`; gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`; force-enable via `PROTON_ENABLE_INT3_HACK=1`.**
2. **`ntoskrnl.exe` backports** (Etaash Mathamsetty): implement/stub the kernel functions ACE calls — e.g. `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and ~a dozen more.
3. **`NtDelayExecution` via QPC** (`dlls/ntdll/unix/sync.c`): reimplement relative waits using `QueryPerformanceCounter` + busy-select, because "some applications are very timing sensitive."
4. The fourth patch in `b816` was a **wintrust signature-check bypass** (`wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`) (hiding `winex11`/`winewayland` from ACE's signature check) — dw-proton's only detection-evasion patch. It has since been **removed** and is **macOS-irrelevant** anyway (it targets `winex11.drv`/`winewayland.drv`; CrossOver uses `winemac.drv`). See [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) for the full history and the definitive current-tree inventory.

On Linux this is enough: GamingOnLinux / AreWeAntiCheatYet report Endfield **working** on current dw-proton.

## Why macOS Is Harder Than Linux

CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64, with a **`win32on64`** scheme for 32-bit code, a Metal graphics stack (D3DMetal / DXMT / DXVK+MoltenVK), and Mach-based synchronization (MSync). Every extra layer is surface area the Linux fix never had:

- The int3 hack's `#ifdef __x86_64__` guard means it **only compiles into an x86_64 Wine** (i.e. the Rosetta-translated build). A future **native arm64** CrossOver would not include it; an x86_64 Wine under Rosetta 2 **would**.
- Building `win32on64` requires **CodeWeavers' patched clang/LLVM**, whose source may have been removed from CrossOver tarballs after v20.0.1.
- ACE is **timing-sensitive**; the QPC busy-wait was validated on Linux x86_64, and Rosetta 2 translation could perturb timing.
- ACE may fingerprint the **Rosetta environment** (CPUID brand string `VirtualApple`, missing AVX-512) — vectors that don't exist on Linux.

## The Single Most Important Open Question

**Nobody has captured the *actual* failure signature of Endfield on stock CrossOver/macOS.** The only documented stock-Proton abort in the primary source (GE issue #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So it is *not yet proven* that the ntoskrnl backports are even the relevant fix on macOS, versus an ACE environment force-quit that no user-space patch can cure. ⚠️ This must be resolved **first** (it's free) before any build effort.

## Decision Framework (Go / No-Go)

Run the cheap experiments in [09-implementation-roadmap.md](09-implementation-roadmap.md) **in order**; each is a gate:

1. **Observe the real failure** on stock CrossOver (WINEDEBUG logs). → Tells you whether the blocker is a missing function (fixable) or a categorical ACE force-quit (likely fatal).
2. **Free user-space spoofs** (winecfg → Windows 10/11; `HideWineExports`) with no rebuild. → Isolates "environment detection" from "kernel-API surface."
3. **Linux baseline + patch bisect** (prebuilt dw-proton on x86_64 Linux). → Confirms the minimal load-bearing patch set to port, with zero macOS compilation.
4. **Toolchain proof** (build *unmodified* `win32on64` Wine, swap into CrossOver, re-sign, launch a trivial app). → Validates the whole build/swap/sign/load pipeline before adding patch risk.
5. **Port the minimal patch subset**, rebuild, swap, retest Endfield. → First real integration milestone.
6. **Graphics + timing tuning** — only after it launches.

**Kill criteria:** if step 1 shows ACE force-quitting categorically with no fixable abort, or step 3 shows the fix depends on the `#ifdef __x86_64__` int3 hack *and* your only viable CrossOver base is native-arm64, the project is likely a dead end and further effort isn't warranted.

## Honest Assessment

Theoretically possible, practically hard, and **not yet proven viable**. The Linux fixes prove the missing kernel functions can be stubbed and the dispatcher probe can be defeated. The wildcards are (a) whether ACE's macOS behavior is a fixable abort or a categorical force-quit, and (b) whether an x86_64-under-Rosetta CrossOver Wine — the only build the known fix compiles into — remains buildable and behaves like Linux under ACE's timing checks. The roadmap is designed to answer both cheaply and early.

## Key Identifiers (For Grepping / RE)

```javascript
Anti-cheat:      ACE (Anti-Cheat Expert) = rebranded TenProtect / "TP" / "tpshell"
Kernel driver:   ACE-BASE.sys  (ACE-BASE64 NT Driver, CVE-2024-22830, v1.0.2202.6217)
User-mode procs: ACE-Service64.exe, ACE-Setup64.exe
Endfield shell:  gsp / gsp_core.dll  (VMProtect-obfuscated)
Launcher:        Program Files/GRYPHLINK/Launcher.exe   (Gryphline / Gryphlink)
Game process:    Endfield.exe   (and EM-Win64-Shipping.exe)
Distributor:     endfield.gryphline.com
Fix commit:      dwproton b816be489049a10453b470c6a12dcf552ea41773
Failure string:  "wine: Call from <addr> to unimplemented function ntoskrnl.exe.<name>, aborting"
                 (Endfield-specific documented abort: msimg32.dll.AlphaBlend)
WineHQ bug:      59411  "Endfield crashes on unimplemented function ntoskrnl.exe" (body behind Anubis anti-bot wall); only the title was obtained, dated 2026-02-26 (after the late-Jan patch work, so possibly a newer build).
```javascript

## Primary Sources

- GE-Proton issue #433 — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- dw-proton fix commit — <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch>
- PCGamingWiki: Anti-Cheat Expert — <https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert>
- PCGamingWiki: Arknights: Endfield — <https://www.pcgamingwiki.com/wiki/Arknights:_Endfield>
- Wikipedia: Anti-Cheat Expert — <https://en.wikipedia.org/wiki/Anti-Cheat_Expert>
- CVE-2024-22830 — <https://nvd.nist.gov/vuln/detail/CVE-2024-22830> · advisory <https://github.com/advisories/GHSA-q4jw-jxm3-52jh> · loldrivers <https://www.loldrivers.io/>
- AreWeAntiCheatYet #1905 — <https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905>
- rhea.dev: Installing Windows games on Linux: Arknights: Endfield — <https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield>
