# Risks & Roadmap

> **Historical document — the research/planning phase (2026-07-14), written before implementation.** The project has since **succeeded**; what actually worked is in [13-working-solution.md](13-working-solution.md), and the observed failure signature is in [10-milestone-1-results.md](10-milestone-1-results.md).

This page consolidates the two most important planning artifacts from the research phase: the **risk register** and the **implementation roadmap**. They were maintained as separate documents ([08](08-risks-unknowns-open-questions.md) and [09](09-implementation-roadmap.md)) because they serve different audiences — the risk register is a gap analysis for a future implementer, while the roadmap is an ordered, de-risking plan of action. This page brings them together for the Project History record.

---

## The Problem (recap)

*Arknights: Endfield* (Gryphline / Tencent) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat (a rebrand of TenProtect, "TP"). On macOS through CrossOver, the game does not launch: CodeWeavers' own compatibility test shows the Gryphlink launcher rendering **a single ~1 ms frame and then the app is force-quit** by ACE. CodeWeavers rates it "Installs, Will Not Run" and officially does not work on anti-cheat issues.

**Why Linux solved it:** ACE ships a Windows **kernel driver** (`ACE-BASE.sys`) plus a **user-mode** component. Wine/CrossOver cannot load a real Windows kernel driver — so any game that *hard-requires* the driver is impossible under Wine. Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still calls into Windows kernel APIs (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the environment to detect Wine.

**dw-proton** (Dawn Winery, the "gacha games" Proton fork) makes Endfield launch on Linux with four Wine patches — GE-Proton's maintainer explicitly identified them as commit `b816be489…` "4 misc patches imported from upstream wine":

1. **The int3-stub hack** (`dlls/kernel32/module.c`): intercept `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` and return a naked `int3` (`0xCC`) stub instead of the real address. This defeats ACE's TenProtect dispatcher-hook / environment probe.
2. **`ntoskrnl.exe` "em-backports"** (Etaash Mathamsetty): implement/stub the kernel functions ACE calls.
3. **`NtDelayExecution` via QPC** (`dlls/ntdll/unix/sync.c`): reimplement relative waits using `QueryPerformanceCounter` + busy-select.
4. The fourth patch was a **wintrust signature-check bypass** — since **removed** and **macOS-irrelevant** (CrossOver uses `winemac.drv`, not `winex11.drv`/`winewayland.drv`).

On Linux this is enough: GamingOnLinux / AreWeAntiCheatYet report Endfield **working** on current dw-proton.

---

## Why macOS is harder than Linux

CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64, with a **`win32on64`** scheme for 32-bit code, a Metal graphics stack (D3DMetal / DXMT / DXVK+MoltenVK), and Mach-based synchronization (MSync). Every extra layer is surface area the Linux fix never had to survive:

| Risk factor | Linux (dw-proton) | macOS (CrossOver) |
|---|---|---|
| Architecture | native x86_64 | x86_64 under Rosetta 2 |
| 32-bit support | classic WoW64 | `win32on64` + custom Clang |
| Graphics | DXVK/VKD3D over Vulkan | D3DMetal / DXMT / MoltenVK |
| Sync | esync/fsync | MSync (Mach semaphores) |
| ACE detection vectors | Wine fingerprints only | Wine fingerprints **+** Rosetta fingerprints (`VirtualApple`, AVX-512) |

---

## The Risk Register

### Risk 1 — ACE runs a macOS check no user-space Wine patch can satisfy ⚠️ DOWNGRADED

**Originally the existential risk.** The live build may hard-require kernel-driver telemetry, or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and — unlike the (unproven) Steam Deck case — **not** tolerate it. CodeWeavers observed ACE **force-quitting** Endfield on CrossOver 25.1.1 after one launcher frame.

**Status after Milestone 1 — downgraded.** The actual failure captured on M3/CrossOver 26/27 is **not** a categorical force-quit and **not** a missing-function abort — it's an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), before ACE even loads. That is a **user-space-fixable class**, on the dw-proton path. The existential risk isn't eliminated (the faithful launcher path + later ACE stages are untested), but the first decisive observation points to "fixable protector-compat" rather than "kernel wall."

### Risk 2 — The Linux fixes don't port to CrossOver's Wine

The int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or 64-bit-bottle-only CrossOver 27 could make the fix non-buildable on a *supported* CrossOver.

**Mitigant:** the DIY FOSS build produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. So on today's x86_64 CrossOver base the arch guard is satisfied. The risk is future-facing (native arm64) and rebase-conflict-facing (winecx vs Proton).

### Risk 3 — Build-toolchain unavailability

`win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1. If you cannot compile a modified CrossOver Wine at all, nothing ships.

**Resolved by roadmap milestone 4** (toolchain proof). The build was eventually achieved using a 64-bit-only configuration with the standard toolchain, sidestepping the `cx-llvm` blocker entirely since Endfield is 64-bit only.

### Risk 4 — Rosetta 2 timing / sync mismatch

ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.

### Risk 5 — macOS code-signing / hardened runtime / library validation

Blocks the swapped or re-signed Wine binaries from loading on current macOS. Surmountable but unproven end-to-end for a custom-Wine-swapped CrossOver.

**Resolved by roadmap milestone 4.** The verified recipe (re-sealing the outer bundle ad-hoc with `codesign --force --sign - --preserve-metadata=entitlements`) was confirmed working on CrossOver 26.2.0 / macOS 27.0 / M4.

### Risk 6 — Graphics (lowest — downstream of "launch")

Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable — but this does **not** threaten the stated goal of making it *launch*.

---

## Contradictions Between Sources

These were identified during research and resolved before relying on either side:

1. **How (or whether) dw-proton hides Wine from ACE.** The current-tree pass settled it: dw-proton's *only* detection-evasion patch was a **wintrust signature-check bypass** (hiding `winex11`/`winewayland` from ACE), which was **real historically but has been removed**, and is **macOS-irrelevant** (targets `winex11.drv`, not `winemac.drv`). dw-proton does **no** `wine_get_version`/registry hiding. Conclusion: on Linux, ACE tolerates Wine's fingerprints; export/OS spoofing is a *try-it* lever for macOS, **not a known requirement**.

2. **Is `ntoskrnl.exe` actually the Endfield blocker?** `ace-internals` frames the em-backports set as the fix; the `rosetta-spoofing` verifier notes the only documented Endfield abort (#433) is `msimg32.dll.AlphaBlend`, no ntoskrnl name. **The two areas disagree on what aborts first.** → Milestone 1 observation decided this: the macOS failure is a protector loop, not a missing ntoskrnl function.

3. **"D3DMetal is the only D3D12 path"** — **REFUTED** by its own verifier: `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK. And Endfield defaults to Vulkan anyway, so forcing DX11/DX12 may be unnecessary.

4. **"ACE tolerates Wine via a Steam Deck hardware allowlist"** vs. CodeWeavers observing ACE **force-quitting** Endfield on CrossOver. The allowlist claim is **UNVERIFIABLE** — do not rely on it.

5. **Architectural direction conflict.** The working fix needs an **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28) and CrossOver 27 retires 32-bit bottles + Intel Macs. The platform trend undermines the compile path long-term — pin to an x86_64 CrossOver base for now.

6. **Patch layout drift — bigger than numbering.** dw-proton **deleted the `patches/wine/` folder entirely** (between releases `11.0-1` and `11.0-2`) and moved the Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Older paths/hashes are all stale. The implementer must diff the `wine-dwproton` fork, not look for `patches/wine/`.

---

## The Implementation Roadmap

> ⚠️ **Historical document.** This was the plan of record during the research phase; milestones 0–1 are done and the two-stage plan it forked into has been **completed** — see [13-working-solution.md](13-working-solution.md). Kept as the record of how the project was de-risked.

Each milestone is a **gate**: it produces evidence that decides whether the next (more expensive) milestone is worth starting.

### ⚡ Where we were (2026-07-14) — the plan forked into two stages

Milestones 0–1 (and 1b) are **done**. The failure is **two stages**, and the roadmap reflected that:

- **STAGE 1 — the `EndfieldBase.dll` `0x6CD268` protector fault (CRITICAL PATH).** macOS-specific; not fixed by dw-proton. Investigation + experiments: [12-stage1-protector-fault.md](12-stage1-protector-fault.md). Everything below (milestone 4 build platform) exists to enable this.
- **STAGE 2 — the dw-proton port (deferred).** Milestones 3/6 apply the staged patches — but only *after* stage 1 is cleared, since we never reach the ACE stage today.

### Milestone 0 — Environment inventory ✅ DONE

Establish exactly what you're working with before touching anything.

```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Is the bundled Wine x86_64 or arm64?

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64 2>/dev/null

# macOS + hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```html

**Recorded:** Apple M3, macOS 26.5.2, CrossOver 26.2.0 + 27.0 Preview, x86_64 Wine under Rosetta 2 (confirmed via `file` on `wineserver`).

### Milestone 1 — Capture the REAL FAILURE SIGNATURE ⭐ ✅ DONE

**Result: see [10-milestone-1-results.md](10-milestone-1-results.md).** The failure is a **protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`** (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE loads — a user-space-fixable class, not a kernel wall.

**Procedure used:** `scripts/01-capture-failure.sh` with `CX_LOG` + `--wait-children`. Key finding — CrossOver's `bin/wine` is a Perl wrapper that sets `WINEDEBUG` for the real `wineloader` itself, so an exported `WINEDEBUG` never reaches Wine. The working method:

```bash
CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"
```javascript

**Decision tree from Milestone 1:**
- If you see `wine: Call from … to unimplemented function ntoskrnl.exe.<X>, aborting` → **fixable**; `<X>` names the load-bearing patch family.
- If you see `unimplemented function msimg32.dll.AlphaBlend` → note it; may be co-occurring.
- If ACE **force-quits with no unimplemented-function abort** → **likely categorical**; this is the **kill signal** (risk #1).

### Milestone 2 — Free user-space spoofs (no rebuild)

Isolate "environment detection" from "kernel-API surface" for free.

```bash

# set Windows 10/11 for the bottle

<CrossOver winecfg>            # GUI → Windows Version → Windows 10 (or 11)

# hide Wine exports

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# or per-app:

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f

# retest, compare to milestone-1 baseline

```html

**Outcome:** OS-version spoof already applied (bottle = Windows 11 Pro). `HideWineExports` tried — not proven necessary since dw-proton itself doesn't hide Wine exports for Endfield on Linux.

### Milestone 3 — Linux baseline + patch bisect (no macOS compilation)

Prove the fix on the platform where it's known to work, and find the **minimal** load-bearing patch subset to port.

1. On an **x86_64 Linux** box (or VM), install Endfield under prebuilt **dw-proton**. Confirm it launches — establishes the known-good baseline.
2. Bisect the 4 patches in `b816be489`:
  - Toggle the int3 hack off by *not* setting `PROTON_ENABLE_INT3_HACK` and renaming the process, or patch it out.
  - Remove em-backports subsets; see which `ntoskrnl` functions are actually reached.
  - Remove the `NtDelayExecution` QPC patch; see if timing breaks.

**Output:** the **minimal patch set** that must be ported to macOS —
