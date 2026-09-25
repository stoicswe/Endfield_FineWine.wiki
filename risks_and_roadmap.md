# Risks & Roadmap

> **Project History section** — the research-phase risk register and the ordered, de-risking implementation plan that got Endfield running. Milestones 0–1 are complete (see [10-milestone-1-results.md](10-milestone-1-results.md)); the two-stage plan it forked into has been **completed** — see [13-working-solution.md](13-working-solution.md). Kept as the record of how the project was de-risked.

This page is the **risk register** and the **plan of record** for the project: what could kill it, what was unknown at the start, and the ordered, de-risking milestone plan that was followed. Each milestone is a **gate** — it produces evidence that decides whether the next (more expensive) milestone is worth starting.

---

## Risk Ranking (most likely to kill the project first)

### 1. ACE runs a macOS check no user-space Wine patch can satisfy

**[The existential risk — DOWNGRADED by milestone 1]**

The live build may hard-require kernel-driver telemetry, or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and — unlike the (unproven) Steam Deck case — **not** tolerate it. CodeWeavers observed ACE **force-quitting** Endfield on CrossOver 25.1.1 after one launcher frame.

- ✅ **Milestone 1 evidence ([10-milestone-1-results.md](10-milestone-1-results.md)) downgrades this.** The actual failure captured on M3/CrossOver 26/27 is **not** a categorical force-quit and **not** a missing-function abort — it's an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), before ACE even loads. That is a **user-space-fixable class**, on the dw-proton path. The existential risk isn't eliminated (the faithful launcher path + later ACE stages are untested — milestone 1b), but the first, decisive observation points to "fixable protector-compat" rather than "kernel wall."

### 2. The Linux fixes don't port to CrossOver's Wine

The int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or 64-bit-bottle-only CrossOver 27 could make the fix non-buildable on a *supported* CrossOver.

- ✅ **Mitigant:** the DIY FOSS build ([04-building-crossover-wine.md](04-building-crossover-wine.md)) produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. So on today's x86_64 CrossOver base the arch guard is satisfied. The risk is future-facing (native arm64) and rebase-conflict-facing (winecx vs Proton).

### 3. Build-toolchain unavailability

`win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1 (⚠️ this specific claim is **UNVERIFIABLE** but plausible). If you cannot compile a modified CrossOver Wine at all, nothing ships. → **Resolved by roadmap milestone 4.**

### 4. Rosetta 2 timing / sync mismatch

ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.

### 5. macOS code-signing / hardened runtime / library validation

blocks the swapped or re-signed Wine binaries from loading on current macOS. Surmountable but unproven end-to-end for a custom-Wine-swapped CrossOver. → **Resolved by roadmap milestone 4.**

### 6. Graphics (lowest — downstream of "launch")

Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable — but this does **not** threaten the stated goal of making it *launch*.

---

## Contradictions Between Sources (resolve before relying on either side)

1. **How (or whether) dw-proton hides Wine from ACE. — RESOLVED.** The current-tree pass ([02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)) settled it: dw-proton's *only* detection-evasion patch was a **wintrust signature-check bypass** (hiding `winex11`/`winewayland` from ACE), which was **real historically but has been removed**, and is **macOS-irrelevant** (targets `winex11.drv`, not `winemac.drv`). dw-proton does **no** `wine_get_version`/registry hiding. Conclusion: on Linux, ACE tolerates Wine's fingerprints; export/OS spoofing ([07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)) is a *try-it* lever for macOS (milestone 2), **not a known requirement**.

2. **Is `ntoskrnl.exe` actually the Endfield blocker?** `ace-internals` frames the em-backports set as the fix; the `rosetta-spoofing` verifier notes the only documented Endfield abort (#433) is `msimg32.dll.AlphaBlend`, no ntoskrnl name. **The two areas disagree on what aborts first.** → Milestone 1 observation decides this.

3. **"D3DMetal is the only D3D12 path"** — **REFUTED** by its own verifier: `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK. And Endfield defaults to Vulkan anyway, so forcing DX11/DX12 may be unnecessary.

4. **"ACE tolerates Wine via a Steam Deck hardware allowlist"** vs. CodeWeavers observing ACE **force-quitting** Endfield on CrossOver. The allowlist claim is **UNVERIFIABLE** — do not rely on it.

5. **Architectural direction conflict.** The working fix needs an **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28) and CrossOver 27 retires 32-bit bottles + Intel Macs. The platform trend undermines the compile path long-term — pin to an x86_64 CrossOver base for now.

6. **Patch layout drift — bigger than numbering.** dw-proton **deleted the `patches/wine/` folder entirely** (between releases `11.0-1` and `11.0-2`) and moved the Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Older paths/hashes (`0002-misc/0008-0011`, `0003-em-backports`, `c4dec62a…`) are all stale. The implementer must diff the `wine-dwproton` fork, not look for `patches/wine/`. → Use [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)'s current-tree inventory.

---

## Open Questions (must be answered before / during implementation)

- **The `dwproton-patches` area is the most implementation-critical** and is (re)captured in [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) — verbatim diffs, current-tree paths, and the Wine base version of the 4 patches in `b816be489`.
- **Wine base version: dw-proton vs. CrossOver `winecx`.** Without both, you can't tell whether the patches apply cleanly, need rebasing, or collide with the `win32on64` patchset.
- **The exact Endfield failure signature on macOS/CrossOver** — never captured. (Milestone 1.)
- **Execution model:** does the ACE-relevant game process run as x86_64 (under Rosetta, int3 hack compiles) or would a native arm64 build be used (hack won't compile)? The int3 gate matches both `Endfield.exe` and the 64-bit `EM-Win64-Shipping.exe`. (Milestone 2.)
- **Is CrossOver's patched clang/LLVM still obtainable** for current versions? (Milestone 4 / risk 3.)
- **Which environment checks ACE actually runs on macOS** — no primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\Software\Wine` / `wine_get_*` are read by Endfield's ACE. All Wine-hiding is inferred from Linux.
- **End-to-end code-signing** on Sequoia/Tahoe for a swapped-Wine CrossOver — untested. (Milestone 4.)
- **QPC busy-wait × MSync × Rosetta timing** interaction — unknown. (Milestone 7.)
- **WineHQ bug 59411** full text/call stack — unrecovered (Anubis anti-bot wall); only the title was obtained, dated 2026-02-26 (after the late-Jan patch work, so possibly a newer build).

---

## The Honest Bottom Line

This is **theoretically possible but not yet proven viable.** Milestones 1–3 are cheap and decisive; do not compile anything until they've said "the blocker is a fixable missing-function abort, and the minimal patch set is X." If milestone 1 shows a categorical ACE force-quit, stop.

---

## The Implementation Roadmap (Plan of Record)

> ⚠️ **Historical document.** This was the plan of record during the research phase; milestones 0–1 are done ([10-milestone-1-results.md](10-milestone-1-results.md)) and the two-stage plan it forked into has been **completed** — see [13-working-solution.md](13-working-solution.md). Kept as the record of how the project was de-risked.

> This is the ordered, de-risking plan. Each milestone is a **gate**: it produces evidence that decides whether the next (more expensive) milestone is worth starting.

### ⚡ Where We Are Now (2026-07-14) — The Plan Has Forked Into Two Stages

Milestones 0–1 (and 1b) are **done** ([docs/10](10-milestone-1-results.md), [docs/11](11-linux-vs-macos-comparison.md)). The failure is **two stages**, and the roadmap now reflects that:

- **STAGE 1 — the `EndfieldBase.dll` `0x6CD268` protector fault (CRITICAL PATH, unsolved).** macOS-specific; not fixed by dw-proton. Investigation + experiments: **[docs/12](12-stage1-protector-fault.md)**. Everything below (milestone 4 build platform) exists to enable this.
- **STAGE 2 — the dw-proton port (deferred).** Milestones 3/6 apply the staged patches ([patches/stage2-dwproton/](../patches/)) — but only *after* stage 1 is cleared, since we never reach the ACE stage today.

**Immediate next actions:** Milestone 4 (build + swap a vanilla 64-bit CrossOver Wine, prove parity) → then the stage-1 experiments in [docs/12](12-stage1-protector-fault.md). Milestones 2 (free spoofs) and 3 (Linux bisect) are **lower value now**: OS-version spoof is already applied (bottle = Windows 11 Pro), and the user has no Linux box. Skip/defer them.

The original milestone list is preserved below for reference.

### Milestone 0 — Environment Inventory (30 min, no risk) — ✅ DONE

Establish exactly what you're working with before touching anything.

```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Is the bundled Wine x86_64 or arm64? (decides whether the int3 __x86_64__ hack is relevant)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64 2>/dev/null

# macOS + hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```html

**Record:** CrossOver version, Wine base version, wine binary arch (x86_64 vs arm64), macOS version. These feed every later decision (esp. risks #2 and #3 in [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)).

### Milestone 1 — Capture the REAL Failure Signature ⭐ (cheapest, most decisive) — ✅ DONE

**Result: see [docs/10-milestone-1-results.md](10-milestone-1-results.md).** The failure is a **protector (VMProtect/TenProtect) exception-handling loop in `EndfieldBase.dll`** (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE loads — a user-space-fixable class, not a kernel wall. Two follow-ups remain: **1b** (run the faithful launcher path, not direct `Endfield.exe`) and confirming the exact patch that fixes it (milestones 3/6).

Original procedure (use `scripts/01-capture-failure.sh`, which now uses `CX_LOG` + `--wait-children`; pass channels with `--debugmsg` — CrossOver's wrapper overwrites an exported `WINEDEBUG`, which is why a plain `WINEDEBUG=… wine … &> log` captured nothing, see [10](10-milestone-1-results.md#practical-finding-how-to-capture-logs-on-crossover)):

```bash

# In a dedicated bottle, launch the launcher/game with Wine debug logging

<CrossOver wine> --bottle <bottle> --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-launch.log

# also watch the macOS side:

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info
```javascript

**Decision:**
- If you see `wine: Call from … to unimplemented function ntoskrnl.exe.<X>, aborting` → **fixable**; `<X>` names the load-bearing patch family ([02](02-dwproton-ace-patches.md)). Proceed.
- If you see `unimplemented function msimg32.dll.AlphaBlend` → note it; may be co-occurring (see [01](01-ace-anticheat-and-endfield.md)).
- If ACE **force-quits with no unimplemented-function abort** (matches CodeWeavers' 1-frame observation) → **likely categorical**; this is the **kill signal** (risk #1). Investigate whether ACE logged an environment verdict before deciding to continue.

### Milestone 2 — Free User-Space Spoofs (no rebuild)

Isolate "environment detection" from "kernel-API surface" for free ([07](07-rosetta-and-windows-spoofing.md)).

```bash

# set Windows 10/11 for the bottle

<CrossOver winecfg>            # GUI → Windows Version → Windows 10 (or 11)

# hide Wine exports

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# or per-app:

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f

# retest, compare to milestone-1 baseline

```json

**Decision:** ACE gets further → blocker is environment detection (spoofs help). Aborts identically → blocker is the kernel-API surface (need [02](02-dwproton-ace-patches.md) patches). Either way you've narrowed it for free.

### Milestone 3 — Linux Baseline + Patch Bisect (no macOS compilation)

Prove the fix on the platform where it's known to work, and find the **minimal** load-bearing patch subset to port.

1. On an **x86_64 Linux** box (or VM), install Endfield under prebuilt **dw-proton** (via ProtonPlus / Heroic / Lutris). Confirm it launches — establishes the known-good baseline.
2. Bisect the 4 patches in `b816be489`:
  - Toggle the int3 hack off by *not* setting `PROTON_ENABLE_INT3_HACK` and renaming the process, or patch it out; see if it still launches.
  - Remove em-backports subsets; see which `ntoskrnl` functions are actually reached.
  - Remove the `NtDelayExecution` QPC patch; see if timing breaks.
**Output:** the **minimal patch set** that must be ported to macOS — which is exactly what milestone 6 applies. Cheap because it's all prebuilt.

### Milestone 4 — Toolchain + Swap + Sign Pipeline Proof (first build, no patch risk)

Validate the entire build → swap → sign → load pipeline with an **unmodified** Wine, so any later failure is attributable to *your patches*, not the plumbing. See [04](04-building-crossover-wine.md) + [05](05-swapping-into
