# Risks & Roadmap

> **Status (2026-10-15): ✅ Working.** Arknights: Endfield launches and is playable on Apple Silicon macOS under the patched CrossOver Wine. This page documents the **risks that were identified during the research phase**, the **roadmap that de-risked the project**, and how those risks were resolved (or remain open). It is the project's risk register and decision record.

## Overview

This page consolidates the pre-implementation risk analysis and the staged roadmap that guided the project from "is this possible?" to "it works." The risks are ordered by how likely they were to kill the project, and each is tagged with its **resolution status** based on what was ultimately found and fixed.

The companion documents that feed this analysis are:
- [10-milestone-1-results.md](project-information/10-milestone-1-results.md) — the actual failure signature captured on stock CrossOver
- [11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) — why the Linux fix wasn't enough on macOS
- [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) — the root cause of the stage-1 fault
- [13-working-solution.md](project-information/13-working-solution.md) — the final solution
- [14-ace-core-regression.md](project-information/14-ace-core-regression.md) — the Oct-2026 ACE-CORE regression and its fix

---

## Risk Register

### Risk 1 — ACE runs a macOS check no user-space Wine patch can satisfy

**Status: ⚠️ DOWNGRADED (not eliminated)**

This was the existential risk: that Endfield's ACE anti-cheat would hard-require kernel-driver telemetry, or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and — unlike the (unproven) Steam Deck case — **not tolerate it**. CodeWeavers observed ACE **force-quitting** Endfield on CrossOver 25.1.1 after one launcher frame.

**What milestone 1 found:** The actual failure captured on M3/CrossOver 26/27 was **not** a categorical force-quit and **not** a missing-function abort. It was an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), **before ACE even loads**. That is a **user-space-fixable class**, on the dw-proton path.

**Current status:** Stage 1 is solved (the `0F 1F` NOP-skip fix in `patches/stage1-macos/`). Stage 2 (the dw-proton port) is also solved. The game launches and is playable. However, the Oct-2026 ACE-CORE regression (issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43)) introduced a new wall — a `KeBugCheckEx 0x65636157` from the new `ACE-CORE*.sys` driver — which was also resolved by porting the downstream `mary-ext/crossover-wine-endfield` fix (see [14](project-information/14-ace-core-regression.md)).

**Remaining caveat:** The faithful launcher path and later ACE stages were initially untested. The `ACE-CORE` regression confirmed that ACE continues to evolve, and the project must track new driver generations.

---

### Risk 2 — The Linux fixes don't port to CrossOver's Wine

**Status: ✅ RESOLVED**

The dw-proton int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or 64-bit-bottle-only CrossOver 27 could make the fix non-buildable on a *supported* CrossOver.

**Resolution:** The DIY FOSS build produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. The patches were ported to CrossOver 26.3's Wine 11.0 tree and apply cleanly. See [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) for the patch inventory and [13-working-solution.md](project-information/13-working-solution.md) for the final patch set.

**Future-facing caveat:** CrossOver is moving to native arm64 (dropping Rosetta ahead of ~macOS 28). The int3 hack would not compile into a native arm64 Wine. This is a long-term platform risk, not a current blocker.

---

### Risk 3 — Build-toolchain unavailability

**Status: ✅ RESOLVED**

`win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle was reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1.

**Resolution:** Arknights: Endfield is **64-bit only**, so the project builds a **64-bit-only Wine** with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the `cx-llvm`/`win32on64` requirement entirely. See [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) and the [Quick Start](README.md#manual-build-and-installation) for the build commands.

---

### Risk 4 — Rosetta 2 timing / sync mismatch

**Status: ⚠️ MONITORED**

ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.

**Current status:** The game launches and is playable with the QPC patch ported. No timing-related ACE failures have been observed in testing. However, this remains a class of risk that could surface under different macOS versions or hardware. The [performance docs](performance.md) note that gameplay is CPU + RAM bound, not GPU, and that Rosetta 2 JIT overhead is significant — but ACE's specific timing checks have not tripped.

---

### Risk 5 — macOS code-signing / hardened runtime / library validation

**Status: ✅ RESOLVED**

Editing binaries inside a signed `.app` invalidates the bundle seal. Under hardened runtime + library validation, replacement dylibs not signed by Apple or the same Team ID won't load.

**Resolution:** The project uses **ad-hoc re-signing** of the outer bundle (`codesign --force --sign - --preserve-metadata=entitlements`), keeping CodeWeavers' nested signatures intact. The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own. See [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4) for the verified recipe.

---

### Risk 6 — Graphics (downstream of "launch")

**Status: ✅ RESOLVED (for launch)**

Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied, the game may be unplayable.

**Resolution:** The game must run in **DirectX 11 mode** (`-force-d3d11`). DX11 uses the mature D3DMetal/DXMT path and renders correctly. See [graphics-performance.md](graphics-performance.md) for the backend selection and [13-working-solution.md](project-information/13-working-solution.md) for the rendering notes. Performance is excellent on M4 Pro (120 FPS on Max settings with DXMT + `-force-d3d11`).

---

## The Roadmap (De-risking Plan)

The project followed an ordered, de-risking milestone plan. Each milestone was a **gate** producing evidence that decided whether the next, more expensive milestone was worth starting.

### Milestone 0 — Environment inventory ✅ DONE

Establish exactly what you're working with before touching anything:
```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Is the bundled Wine x86_64 or arm64?

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# macOS + hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```bash

### Milestone 1 — Capture the REAL failure signature ⭐ ✅ DONE

**Result:** See [10-milestone-1-results.md](project-information/10-milestone-1-results.md). The failure is a **protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`** (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE loads — a user-space-fixable class, not a kernel wall.

### Milestone 2 — Free user-space spoofs (no rebuild)

Isolate "environment detection" from "kernel-API surface" for free:
```bash

# set Windows 10/11 for the bottle

<CrossOver winecfg>            # GUI → Windows Version → Windows 10 (or 11)

# hide Wine exports

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f
```python

### Milestone 3 — Linux baseline + patch bisect (no macOS compilation)

Prove the fix on the platform where it's known to work, and find the **minimal** load-bearing patch subset to port.

### Milestone 4 — Toolchain + swap + sign pipeline proof ✅ DONE

Validate the entire build → swap → sign → load pipeline with an **unmodified** Wine, so any later failure is attributable to *your patches*, not the plumbing.

### Milestone 5 — Integrate the graphics payload

If Endfield needs GPTK4/D3DMetal 4 specifically, stage the `/lib64/apple_gpt` payload swap CXPatcher-style.

### Milestone 6 — Port the minimal patch subset ⭐ ✅ DONE

Apply the minimal load-bearing subset: the int3 `kernel32` hack, the required `ntoskrnl.exe` functions, and the `NtDelayExecution` QPC patch.

### Milestone 7 — Graphics + timing tuning ✅ DONE

Try backends in order of likely fit: **DXMT (force DX11)** → **D3DMetal (DX12)** → **DXVK** → MoltenVK/Vulkan.

---

## Dependency Graph

```python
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

## Current Status & Next Steps

The project is **working** — Endfield launches and is playable on Apple Silicon macOS. The remaining work is:

1. **Tracking ACE evolution:** The Oct-2026 ACE-CORE regression (issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43)) showed that ACE continues to evolve. The fix has been ported, but future driver generations may require new patches. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) for the full analysis.

2. **The Gryphline launcher crash (unresolved):** The Gryphline launcher's Chromium renderer (`QtWebEngineProcess.exe`) crashes under Wine (`0xe0000008`). This is **not** ACE-related and **not** a Wine syscall failure. The workaround is to use the direct wine path (`scripts/launch-endfield.sh` or the `Arknights Endfield.app` launcher alias). See [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md).

3. **Upstreaming the Rosetta fixes:** The two Rosetta signal-handling fixes (`0F 1F` NOP-skip and `mov cr3` privileged-instruction classification) are general CrossOver-on-Apple-Silicon bugs that affect any VMProtect/TenProtect-protected game. They are worth reporting to CodeWeavers (with WineHQ Bug 45083 as reference).

4. **Mod injection (research only):** The `mod-injection/` sub-package documents the research into getting XXMI Launcher / EFMI mod injection working. This is **not yet implemented** and remains a documentation-only research effort. See [mod-injection/README.md](mod-injection/README.md).

---

## Related Documentation

- [Project Information Index](project-information/README.md) — the full documentation index
- [10-milestone-1-results.md](project-information/10-milestone-1-results.md) — the actual failure signature
- [11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) — Linux vs macOS failure comparison
- [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) — the stage-1 protector fault root cause
- [13-working-solution.md](project-information/13-working-solution.md) — the complete working solution
- [14-ace-core-regression.md](project-information/14-ace-core-regression.md) — the ACE-CORE regression analysis
- [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md) — the original risk register
- [09-implementation-roadmap.md](project-information/09-implementation-roadmap.md) — the original roadmap plan
- [references.md](project-information/references.md) — consolidated source list
