# Risks and Roadmap — Endfield_FineWine Wiki

*Project History Section — Comprehensive documentation of project risks, roadmap, and implementation strategy.*

> **Last updated:** 2026-09-23
> **Status:** ✅ Working — verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB

---

## 📊 Risk Ranking (Most Likely to Kill the Project First)

| Rank | Risk | Status | Mitigation |
|------|------|--------|------------|
| **1** | **ACE runs a macOS check no user-space Wine patch can satisfy** | ⬇️ **Downgraded** — Milestone 1 captured the actual failure: a protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`, *before* ACE loads. Not a kernel wall. | See [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) §1; [10-milestone-1-results.md](10-milestone-1-results.md) |
| **2** | **Linux fixes don't port to CrossOver's Wine** | ⬇️ **Mitigated** — DIY FOSS build produces x86_64 Wine under Rosetta 2, satisfying `#ifdef __x86_64__` guard. Risk is future-facing (native arm64 transition). | Pin to x86_64 CrossOver base; see [04-building-crossover-wine.md](04-building-crossover-wine.md) |
| **3** | **Build-toolchain unavailability** | ⬇️ **Resolved** — Roadmap milestone 4 validates the full build/swap/sign pipeline with an unmodified Wine first. | See [09-implementation-roadmap.md](09-implementation-roadmap.md) milestone 4 |
| **4** | **Rosetta 2 timing / sync mismatch** | ⚠️ **Open** — ACE is timing-sensitive; QPC busy-wait validated only on Linux x86_64. | Experiment in [12-stage1-protector-fault.md](12-stage1-protector-fault.md) E3/E4 |
| **5** | **macOS code-signing / hardened runtime blocks swapped Wine** | ⬇️ **Resolved** — Ad-hoc re-sign of outer bundle works; stripping only works without `com.apple.provenance` xattr. | [05-swapping-into-crossover.md](05-swapping-into-crossover.md) verified recipe |
| **6** | **Graphics (lowest — downstream of "launch")** | ⬇️ **Not a launch blocker** — Endfield defaults to Vulkan; D3DMetal has CPU sync overhead. | See [graphics-performance.md](graphics-performance.md) backend selection |

**Key Contradictions Resolved** (see [08-risks-unknowns-open-questions.md] §2):

1. **How (or whether) dw-proton hides Wine from ACE** — RESOLVED: dw-proton's only detection-evasion patch was a wintrust signature-check bypass (removed), macOS-irrelevant. ACE tolerates Wine fingerprints on Linux; export/OS spoofing ([07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)) is a *try-it* lever for macOS, not a known requirement.

2. **Is `ntoskrnl.exe` actually the Endfield blocker?** — The two areas disagree. Milestone 1 observation decides this: the actual failure is a protector loop, not a missing ntoskrnl function.

3. **"D3DMetal is the only D3D12 path"** — REFUTED: `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK. Endfield defaults to Vulkan anyway.

4. **"ACE tolerates Wine via a Steam Deck hardware allowlist"** — UNVERIFIABLE. Do not rely on it.

5. **Architectural direction conflict** — Working fix needs x86_64 Wine (int3 `#ifdef __x86_64__`), yet CrossOver trends toward native arm64 (dropping Rosetta ahead of ~macOS 28). Pin to x86_64 CrossOver base for now.

6. **Patch layout drift** — dw-proton deleted `patches/wine/` folder (between releases `11.0-1` and `11.0-2`); patches now live in submodule fork `dawn-winery/wine-dwproton`, branch `base`. Must diff that fork, not look for `patches/wine/`.

---

## 🛣️ Implementation Roadmap (De-risking Plan)

> **This is the ordered, de-risking plan.** Each milestone is a **gate**: it produces evidence that decides whether the next (more expensive) milestone is worth starting.

### Milestone Dependency Graph

```mermaid
graph TD
    M0[M0: Environment inventory] -->|DONE| M1[M1: Capture real failure ⭐]
    M1 -->|Kill gate: categorical force-quit → STOP| M2[M2: Free user-space spoofs]
    M1 -->|Narrow: env-detection vs kernel-API| M3[M3: Linux baseline + patch bisect]
    M3 -->|Produces: minimal patch set| M4[M4: Toolchain + swap + sign pipeline proof]
    M4 -->|Gate: build/swap/sign works| M6[M6: Port minimal patch subset ⭐]
    M6 -->|Gate: launches past 1-frame crash| M7[M7: Graphics + timing tuning]
```python

### Milestone Summaries

| Milestone | Goal | Cost | Decision Point |
|-----------|------|------|----------------|
| **M0** | Environment inventory (Apple M3, macOS 26.5, CrossOver 26.3 + 27-Preview, x86_64/Rosetta) | 30 min, no risk | ✅ DONE — feeds every later decision (esp. risks #2, #3 in [08]) |
| **M1** | Capture the REAL failure signature | Cheapest, most decisive | ✅ DONE — failure is protector exception-dispatch loop in `EndfieldBase.dll`, *before* ACE loads. Not fixed by dw-proton. Two follow-ups: 1b (launcher path) and confirming exact patch (milestones 3/6). |
| **M2** | Free user-space spoofs (no rebuild) | Free | Isolate "environment detection" from "kernel-API surface". ACE gets further → blocker is environment detection (spoofs help). Aborts identically → blocker is kernel-API surface (need [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) patches). |
| **M3** | Linux baseline + patch bisect (no macOS compilation) | Low (prebuilt dw-proton on x86_64 Linux) | Prove fix on platform where it's known to work; find minimal load-bearing patch subset to port. Output: exact patch set for milestone 6. |
| **M4** | Toolchain + swap + sign pipeline proof (first build, no patch risk) | Medium (build unmodified Wine, swap, sign, load) | Validate entire build → swap → sign → load pipeline with unmodified Wine. Any later failure attributable to *your patches*, not plumbing. Trivial app runs → pipeline works, proceed. Fails → resolve risks #3/#5 before any patching. |
| **M5** | Integrate graphics payload (GPTK4/D3DMetal 4) | Low (only if needed) | Usually deferrable until after launch. See [06-graphics-and-gptk.md](06-graphics-and-gptk.md). |
| **M6** | Port minimal patch subset ⭐ (first real integration) | High (rebase conflicts expected) | Apply minimal load-bearing subset from milestone 3 onto CrossOver Wine tree: int3 kernel32 hack, required em-backports ntoskrnl functions, NtDelayExecution QPC patch. Rebuild → swap → re-sign → retest Endfield. Expect rebase conflicts (Proton Wine vs. winecx). Set `PROTON_ENABLE_INT3_HACK=1` if process-name gate doesn't match under CrossOver. **Decision**: launcher survives past 1-frame crash → major milestone; iterate on remaining aborts. Still force-quit → revisit risk #1/#4. |
| **M7** | Graphics + timing tuning (only after it launches) | Low (only after launch) | Try backends in order: DXMT (force DX11) → D3DMetal (DX12) → DXVK → MoltenVK/Vulkan. Verify timing stability under Rosetta across play session. |

### Original Milestone List (Preserved for Reference)

> **Note:** This list was the plan of record during the research phase; milestones 0–1 are done and the two-stage plan has been completed — see [13-working-solution.md](13-working-solution.md).

- **M0** — Environment inventory (30 min, no risk) — ✅ DONE
- **M1** — Capture the REAL failure signature ⭐ (cheapest, most decisive) — ✅ DONE
- **M2** — Free user-space spoofs (no rebuild) — Isolate env-detection vs kernel-API
- **M3** — Linux baseline + patch bisect (no macOS compilation) — Produces minimal patch set
- **M4** — Toolchain + swap + sign pipeline proof (first build, no patch risk)
- **M5** — (only if separately needed) integrate the graphics payload
- **M6** — Port the minimal patch subset ⭐ (first real integration)
- **M7** — Graphics + timing tuning (only after it launches)

---

## 🔍 Open Questions (Must Be Answered Before / During Implementation)

| # | Question | Criticality | Source |
|---|----------|-------------|--------|
| **1** | The `dwproton-patches` area — verbatim diffs, current-tree paths, and the Wine base version of the 4 patches in `b816be489` | **Critical** | [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) |
| **2** | Wine base version: dw-proton vs. CrossOver `winecx` — determines rebase difficulty | **Critical** | [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) §1 |
| **3** | The exact Endfield failure signature on macOS/CrossOver — never captured | **Critical** | Milestone 1 observation |
| **4** | Execution model: does the ACE-relevant game process run as x86_64 (under Rosetta, int3 hack compiles) or would a native arm64 build be used? | **Critical** | [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) §1 |
| **5** | Is CrossOver's patched clang/LLVM still obtainable for current versions? | **High** | [04-building-crossover-wine.md](04-building-crossover-wine.md) |
| **6** | Which environment checks ACE actually runs on macOS — no primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\\Software\\Wine` / `wine_get_*` | **High** | All Wine-hiding inferred from Linux |
| **7** | End-to-end code-signing on Sequoia/Tahoe for a swapped-Wine CrossOver — untested | **High** | [05-swapping-into-crossover.md](05-swapping-into-crossover.md) |
| **8** | QPC busy-wait × MSync × Rosetta timing interaction — unknown | **Medium** | [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) §1 |
| **9** | WineHQ bug 59411 full text/call stack — unrecovered (Anubis wall); only title obtained, dated 2026-02-26 | **Medium** | [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) §1 |
| **10** | Whether current CrossOver (25/26) requires ad-hoc re-sign after a binary swap, or whether signature-stripping still suffices on Sequoia/Tahoe Apple Silicon | **Medium** | Answered (2026-09): re-sealing outer bundle ad-hoc works either way |

---

## 🛠️ Practical Examples & Code Snippets

### Example 1: Capturing Failure Logs on CrossOver

```bash

# Full log: CrossOver's wrapper log + default channels + your channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
    --bottle "Arknights Endfield" \
    --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+process" \
    --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    > ~/endfield-launch.log 2>&1

# Lightweight: only the channels you ask for, on stderr

"/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
    --bottle "Arknights Endfield" \
    --debugmsg "err+all" \
    --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    > wine.log 2>&1
```bash

**Why this works:** CrossOver's `bin/wine` is a Perl wrapper that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise. Setting `CX_LOG` enables CrossOver's default channels (`+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname`) and appends your requested channels.

### Example 2: Ad-Hoc Re-Signing the Patched CrossOver Bundle

```bash

# On a fresh copy that has never been launched (staged in $TMPDIR, then mv'd into place)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app \

# else: "resource fork, Finder information, or similar detritus not allowed"

# Ad-hoc re-sign the outer bundle (preserves CodeWeavers' nested signatures)

codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app

# Verify before first launch

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app ver
