# Rosetta Signal Fixes — How It Works

## Executive Summary

⚠️ **Historical document** — the 2026-07-14 research phase, written before implementation. The project has since **succeeded**; what actually worked is in [13-working-solution.md](13-working-solution.md), and the observed failure signature is in [10-milestone-1-results.md](10-milestone-1-results.md). Known correction: Endfield is **Unity IL2CPP**, not Unreal Engine 5 as stated below.

## The Problem

*Arknights: Endfield* (Gryphline / Tencent, Unreal Engine 5) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat (a rebrand of TenProtect, "TP"). On macOS through CrossOver, the game does not launch: CodeWeavers' own compatibility test shows the Gryphlink launcher rendering **a single ~1 ms frame and then the app is force-quit** by ACE. CodeWeavers rates it "Installs, Will Not Run" and officially does not work on anti-cheat issues.

## Why Linux Solved It and How

ACE ships a Windows **kernel driver** (`ACE-BASE.sys`) plus a **user-mode** component. Wine/CrossOver cannot load a real Windows kernel driver — so any game that *hard-requires* the driver is impossible under Wine. Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still calls into Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

**dw-proton** (Dawn Winery, the "gacha games" Proton fork) makes Endfield launch on Linux with four Wine patches — GE-Proton\'s maintainer explicitly identified them as commit `b816be489…` "4 misc patches imported from upstream wine":

1. **The int3-stub hack** (`dlls/kernel32/module.c`): intercept `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` and return an `int3` stub instead of the real address (the original patch was commented `/* workaround for tpshell */` — tpshell = TenProtect shell). This defeats ACE\'s TenProtect dispatcher-probe hook. **Guarded by `#ifdef __x86_64__`; gated to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`; force-enable via `PROTON_ENABLE_INT3_HACK=1`.**
2. **`ntoskrnl.exe` "em-backports"** (Etaash Mathamsetty): implement/stub the kernel functions ACE calls — e.g. `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and ~a dozen more.
3. **`NtDelayExecution` via QPC** (`dlls/ntdll/unix/sync.c`): reimplement relative waits using `QueryPerformanceCounter` + busy-select, because "some applications are very timing sensitive."
4. The fourth patch in `b816` was a **wintrust signature-check bypass** (`wintrust-Prevent-checking-if-winex11-winewayland-are-signed`). ⚠️ It was **real historically but has since been removed** from the tree, and is **macOS-irrelevant** anyway (it targets `winex11.drv` / `winewayland.drv`; CrossOver uses `winemac.drv`). It was dw-proton\'s *only* detection-evasion patch, and dw-proton dropped it. See [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) for the full history and the definitive current-tree inventory.

On Linux this is enough: GamingOnLinux / AreWeAntiCheatYet report Endfield **working** on current dw-proton.

## Why macOS Is Harder Than Linux

CrossOver\'s Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64, with a **`win32on64`** scheme for 32-bit code, a Metal graphics stack (D3DMetal / DXMT / DXVK+MoltenVK), and Mach-based synchronization (MSync). Every extra layer is surface area the Linux fix never had to survive:

- The int3 hack\'s `#ifdef __x86_64__` guard means it **only compiles into an x86_64 Wine** (i.e. the Rosetta-translated build). A future **native arm64** CrossOver would not include it; an x86_64 Wine under Rosetta 2 **would**.
- Building `win32on64` requires **CodeWeavers\' patched clang/LLVM**, whose source may have been removed from CrossOver tarballs after v20.0.1. (⚠️ this specific claim is **UNVERIFIABLE** but plausible.)
- ACE is **timing-sensitive**; the QPC busy-wait was validated on Linux x86_64, and Rosetta 2 translation could perturb timing.
- ACE may fingerprint the **Rosetta environment** specifically (CPUID brand string `VirtualApple`, missing AVX-512, timing) — vectors that don\'t exist on Linux.

## The Single Most Important Open Question

**Nobody has captured the *actual* failure signature of Endfield on stock CrossOver/macOS.** The only documented stock-Proton abort (GE issue #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So it is *not yet proven* that the ntoskrnl backports are even the relevant fix on macOS, versus an ACE environment force-quit that no user-space patch can cure. ⚠️ This must be resolved **first** (it\'s free) before any build effort.

## Decision Framework (go / no-go)

Run the cheap experiments in [09-implementation-roadmap.md](09-implementation-roadmap.md) **in order**; each is a gate:

1. **Observe the real failure** on stock CrossOver (WINEDEBUG logs). → Tells you whether the blocker is a missing function (fixable) or a categorical ACE force-quit (likely fatal).
2. **Free user-space spoofs** (winecfg → Windows 10/11; `HideWineExports`) with no rebuild. → Isolates "environment detection" from "kernel-API surface."
3. **Linux baseline + patch bisect** (prebuilt dw-proton on x86_64 Linux). → Confirms the minimal load-bearing patch set to port, with zero macOS compilation.
4. **Toolchain proof** (build *unmodified* `win32on64` Wine, swap into CrossOver, re-sign, launch a trivial app). → Validates the whole build/swap/sign/load pipeline before adding patch risk.
5. **Port the minimal patch subset**, rebuild, swap, retest Endfield. → First real integration milestone.
6. **Graphics + timing tuning** — only after it launches.

**Kill criteria:** if step 1 shows ACE force-quitting categorically with no fixable abort, or step 3 shows the fix depends on the `#ifdef __x86_64__` int3 hack *and* your only viable CrossOver base is native-arm64, the project is likely a dead end and further effort isn\'t warranted.

## Honest Assessment

Theoretically possible, practically hard, and **not yet proven viable**. The Linux fixes prove the missing kernel functions can be stubbed and the dispatcher probe can be defeated. The wildcards are (a) whether ACE\'s macOS behavior is a fixable abort or a categorical force-quit, and (b) whether an x86_64-under-Rosetta CrossOver Wine — the only build the known fix compiles into — remains buildable and behaves like Linux under ACE\'s timing checks. The roadmap is designed to answer both cheaply and early.

## Technical Architecture (Under The Hood)

Curious about how this works under the hood without cluttering up the setup guide? Read **[docs/technical.md](docs/technical.md)** for the full architectural deep dive, including:
- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. A further `ace-core/` set adds the 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests, **calls `DriverInit` with kernel return-address bits so ACE-CORE\'s entry check passes**, and ships an `lsass.exe` stub (see [docs/14](docs/project-information/14-ace-core-regression.md)).
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics:** DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering.
- Complete subsystem research and milestone reports in [docs/](docs/).

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** these are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo\'s **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer. Get CrossOver, GPTK and the game from their own sources, under their own licenses.

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

## Contributing / upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Summary

The **Rosetta signal fixes** are two critical bug fixes that enable *Arknights: Endfield* to launch on Apple Silicon macOS under CrossOver Wine:

1. **Fix 1:** Rosetta 2 incorrectly faults on multi-byte `0F 1F` NOP instructions emitted by VMProtect/TenProtect. The fix decodes the NOP length and skips it in the signal handler.

2. **Fix 2:** Rosetta 2 misclassifies privileged instructions like `mov rbx, cr3` (used by ACE as an anti-VM probe). The fix checks for privileged instructions and delivers the correct `EXCEPTION_PRIV_INSTRUCTION` exception.

These fixes, combined with the dw-proton anti-cheat patches (int3 dispatcher spoof, ntoskrnl em-backports, QPC timing), enable Endfield to bypass ACE and reach the login screen on macOS. The solution requires building a custom x86_64 Wine under Rosetta 2 and surgically swapping only three core modules into CrossOver, preserving all other functionality.

The project represents a significant engineering achievement, solving what was previously considered impossible compatibility work for this title on Apple Silicon.