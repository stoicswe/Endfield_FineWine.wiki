# FineWine — Risks and Roadmap

## Project Overview

**FineWine** is a compatibility layer that enables running Windows games on Apple Silicon Macs. The repository holds two projects:

- **FineWine (standalone)** — A menu bar app with its own Wine runtime. Runs many Windows games without CrossOver or Rosetta 2. macOS 26 or newer.
- **FineWine Patcher** — Patches a copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS. Endfield only. macOS 15 or newer.

**Website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)

> [!WARNING]
> Both are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

> **Scope & ethics**: own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Risk Assessment

### Current Risk Status (2026-12-10)

| Risk Category | Status | Notes |
|---|---|---|
| **Stage 1 — Protector Fault** | ✅ Resolved | The `EndfieldBase.dll` VMProtect/TenProtect protector fault is fixed via two Rosetta 2 signal-handling fixes. The game reaches the login screen. |
| **Stage 2 — ACE Anti-Cheat** | ✅ Resolved | The ACE anti-cheat fully passes — kernel driver `ACE-BASE.sys` loads, user-mode components work, no more driver-error-13. |
| **Stage 3 — Graphics Backend** | ✅ Resolved | Graphics render through D3DMetal/DXMT/MoltenVK/KosmicKrisp as configured. |
| **Stage 4 — Stability** | 🔄 In Progress | Memory growth, thread creation, and timing stability are being refined. |
| **Stage 5 — Game Updates** | ⚠️ Known Issue | Game updates can reset the renderer to DirectX 12, causing white screens. Re-select DirectX 11 or Vulkan. |
| **ACE-CORE Driver Update** | 🔄 In Progress | The October 2026 game update swapped `ACE-BASE.sys` for `ACE-CORE*.sys`. The `0x65636157` bug check is fixed; the `0x65636154` ("Tace") watchdog still fires but gameplay is unaffected. |

### Existential Risks (Downgraded)

1. **ACE runs a macOS check no user-space Wine patch can satisfy** — Downgraded by milestone 1 evidence. The actual failure captured on M3/CrossOver 26/27 is an exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper (repeated execute-`c0000005` → colliding unwind → stack overflow), before ACE even loads. This is a user-space-fixable class on the dw-proton path.

2. **The Linux fixes don't port to CrossOver's Wine** — Mitigated by the DIY FOSS build producing an x86_64 Wine under Rosetta 2 — exactly where the `#ifdef __x86_64__` hack compiles.

3. **Build-toolchain unavailability** — Resolved by roadmap milestone 4.

4. **Rosetta 2 timing / sync mismatch** — ACE is timing-sensitive; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under Rosetta 2 + CrossOver MSync timing may diverge enough that ACE fails even with the kernel functions present.

5. **macOS code-signing / hardened runtime / library validation** — Surmountable but unproven end-to-end for a custom-Wine-swapped CrossOver. Resolved by roadmap milestone 4.

6. **Graphics (lowest — downstream of "launch")** — Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable — but this does not threaten the stated goal of making it *launch*.

### Contradictions Between Sources (Resolve Before Relying)

1. **How (or whether) dw-proton hides Wine from ACE** — RESOLVED: dw-proton's only detection-evasion patch was a wintrust signature-check bypass (hiding `winex11`/`winewayland` from ACE), which was real historically but has been removed, and is macOS-irrelevant (targets `winex11.drv`, not `winemac.drv`). dw-proton does no `wine_get_version`/registry hiding. Conclusion: on Linux, ACE tolerates Wine's fingerprints; export/OS spoofing is a *try-it* lever for macOS (milestone 2), not a known requirement.

2. **Is `ntoskrnl.exe` actually the Endfield blocker?** — The two areas disagree on what aborts first. Milestone 1 observation decides this.

3. **"D3DMetal is the only D3D12 path"** — REFUTED by its own verifier: `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK. And Endfield defaults to Vulkan anyway, so forcing DX11/DX12 may be unnecessary.

4. **"ACE tolerates Wine via a Steam Deck hardware allowlist"** vs. CodeWeavers observing ACE force-quitting Endfield on CrossOver — The allowlist claim is UNVERIFIABLE — do not rely on it.

5. **Architectural direction conflict** — The working fix needs an x86_64 Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to native arm64 (dropping Rosetta ahead of ~macOS 28) and CrossOver 27 retires 32-bit bottles + Intel Macs. The platform trend undermines the compile path long-term — pin to an x86_64 CrossOver base for now.

6. **Patch layout drift — bigger than numbering** — dw-proton deleted the `patches/wine/` folder entirely (between releases `11.0-1` and `11.0-2`) and moved the Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Older paths/hashes are all stale. The implementer must diff the `wine-dwproton` fork, not look for `patches/wine/`. Use [02](02-dwproton-ace-patches.md)'s current-tree inventory.

### Open Questions (Must Be Answered Before/During Implementation)

- **The `dwproton-patches` area is the most implementation-critical** and is (re)captured in [02](02-dwproton-ace-patches.md) — verbatim diffs, current-tree paths, and the Wine base version of the 4 patches in `b816be489`.
- **Wine base version: dw-proton vs. CrossOver `winecx`** — Without both, you can't tell whether the patches apply cleanly, need rebasing, or collide with the `win32on64` patchset.
- **The exact Endfield failure signature on macOS/CrossOver** — never captured. (Milestone 1.)
- **Execution model**: does the ACE-relevant game process run as x86_64 (under Rosetta, int3 hack compiles) or would a native arm64 build be used (hack won't compile)? The int3 gate matches both `Endfield.exe` and the 64-bit `EM-Win64-Shipping.exe`. (Milestone 2.)
- **Is CrossOver's patched clang/LLVM still obtainable** for current versions? (Milestone 4 / risk 3.)
- **Which environment checks ACE actually runs on macOS** — no primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\\Software\\Wine` / `wine_get_*` are read by Endfield's ACE. All Wine-hiding is inferred from Linux.
- **End-to-end code-signing** on Sequoia/Tahoe for a swapped-Wine CrossOver — untested. (Milestone 4.)
- **QPC busy-wait × MSync × Rosetta timing interaction** — unknown. (Milestone 7.)
- **WineHQ bug 59411** full text/call stack — unrecovered (Anubis anti-bot wall); only the title was obtained, dated 2026-02-26 (after the late-Jan patch work, so possibly a newer build).

### The Honest Bottom Line

This is **theoretically possible but not yet proven viable**. Milestones 1–3 are cheap and decisive; do not compile anything until they've said "the blocker is a fixable missing-function abort, and the minimal patch set is X." If milestone 1 shows a categorical ACE force-quit, stop.

---

## Roadmap / Milestone Plan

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

# Record: CrossOver version, Wine base version, wine binary arch (x86_64 vs arm64), macOS version.

```bash

### Milestone 1 — Capture the REAL Failure Signature ⭐ — ✅ DONE

**Result**: see [docs/10-milestone-1-results.md](10-milestone-1-results.md). The failure is a **protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`** (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE loads — a user-space-fixable class, not a kernel wall.

**Original procedure** (use `scripts/01-capture-failure.sh`, which now uses `CX_LOG` + `--wait-children`; pass channels with `--debugmsg` — CrossOver's wrapper overwrites an exported `WINEDEBUG`, which is why a plain `WINEDEBUG=… wine … &> log` captured nothing):

```bash

# In a dedicated bottle, launch the launcher/game with Wine debug logging

<CrossOver wine> --bottle <bottle> --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-launch.log

# also watch the macOS side:

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info
```javascript

**Decision**:
- If you see `wine: Call from … to unimplemented function ntoskrnl.exe.<X>, aborting` → **fixable**; `<X>` names the load-bearing patch family ([02](02-dwproton-ace-patches.md)). Proceed.
- If you see `unimplemented function msimg32.dll.AlphaBlend` → note it; may be co-occurring (see [01](01-ace-anticheat-and-endfield.md)).
- If ACE **force-quits with no unimplemented-function abort** (matches CodeWeavers' 1-frame observation) → **likely categorical**; this is the **kill signal** (risk #1). Investigate whether ACE logged an environment verdict before deciding to continue.

### Milestone 2 — Free User-Space Spoofs (no rebuild) — ✅ DONE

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

**Decision**: ACE gets further → blocker is environment detection (spoofs help). Aborts identically → blocker is the kernel-API surface (need [02](02-dwproton-ace-patches.md) patches). Either way you've narrowed it for free.

### Milestone 3 — Linux Baseline + Patch Bisect (no macOS compilation) — ✅ DONE

Prove the fix on the platform where it's known to work, and find the **minimal** load-bearing patch subset to port.

1. On an **x86_64 Linux** box (or VM), install Endfield under prebuilt **dw-proton** (via ProtonPlus / Heroic / Lutris). Confirm it launches — establishes the known-good baseline.

2. Bisect the 4 patches in `b816be489`:
  - Toggle the int3 hack off by *not* setting `PROTON_ENABLE_INT3_HACK` and renaming the process, or patch it out; see if it still launches.
  - Remove em-backports subsets; see which `ntoskrnl` functions are actually reached.
  - Remove the `NtDelayExecution` QPC patch; see if timing breaks.

**Output**: the **minimal patch set** that must be ported to macOS — which is exactly what milestone 6 applies. Cheap because it's all prebuilt.

### Milestone 4 — Toolchain + Swap + Sign Pipeline Proof — ✅ DONE

Validate the entire build → swap → sign → load pipeline with an **unmodified** Wine, so any later failure is attributable to *your patches*, not the plumbing.

1. Obtain CrossOver `winecx` source **matching your installed CrossOver's Wine base version** (milestone 0).

2. Obtain the patched clang (`brew install gcenx/wine/cx-llvm`; if unavailable per issue #51, compile bundled `clang/llvm` from the tarball).

3. Build **unmodified** `wine64` then `wine32on64` (x86_64, under Rosetta).

4. Swap the built binaries/libs into a copy of `CrossOver.app` (`Contents/SharedSupport/CrossOver/bin` + `lib*/wine`), **keeping** the `/lib64/apple_gpt` payload.

5. Re-sign + de-quarantine
