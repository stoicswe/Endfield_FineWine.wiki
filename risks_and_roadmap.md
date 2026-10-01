# Risks and Roadmap

> **⚠️ Historical document — the 2026‑07‑14 research phase, written before implementation.**  
> The project has since **succeeded**; what actually worked is in [13‑working‑solution.md](13-working-solution.md), and the observed failure signature is in [10‑milestone‑1‑results.md](10-milestone-1-results.md).  
> This page preserves the original risk register and the de‑risking roadmap as the record of how the project was approached.

---

## 1. Risk Register

The following risks were identified during the research phase. They are ranked by how likely they were to kill the project first.  
**Status icons:**  
✅ **Resolved** – proven not to be a blocker.  
⚠️ **Downgraded** – evidence shows the risk is lower than originally thought.  
❌ **Still open** – unresolved (note: the project succeeded despite some of these, because workarounds were found).

### Risk 1 — ACE runs a macOS check no user‑space Wine patch can satisfy

**The existential risk** ⚠️ **Downgraded**  
ACE (Anti‑Cheat Expert) might hard‑require kernel‑driver telemetry or fingerprint the Rosetta 2 environment (`VirtualApple` CPUID, missing AVX‑512, timing) and refuse to run under Wine at all. CodeWeavers observed ACE force‑quitting Endfield on CrossOver 25.1.1 after a single launcher frame.

- **Mitigant:** Milestone 1 evidence ([10‑milestone‑1‑results.md](10-milestone-1-results.md)) shows the actual failure on M3/CrossOver 26/27 is **not** a categorical force‑quit and **not** a missing‑function abort. It is an **exception‑dispatch loop in `EndfieldBase.dll`’s VMProtect/TenProtect anti‑tamper** (repeated execute‑`c0000005` → colliding unwind → stack overflow), *before* ACE loads. That is a **user‑space‑fixable class** and is on the dw‑proton path.
- **Caveat:** The faithful launcher path and later ACE stages were not tested at the time, so the risk is downgraded, not eliminated.

### Risk 2 — The Linux fixes don’t port to CrossOver’s Wine

**High** ✅ **Partially resolved**  
The dw‑proton int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em‑backports/int3 patches target upstream/Proton Wine, not CrossOver’s `winecx` + `win32on64` fork.

- **Mitigant:** The DIY FOSS build ([04‑building‑crossover‑wine.md](04-building-crossover-wine.md)) produces an **x86_64 Wine under Rosetta 2** – exactly where the `#ifdef __x86_64__` hack compiles. So on today’s x86_64 CrossOver base the arch guard is satisfied.
- **Remaining concern:** Future‑facing native arm64 CrossOver would lose the int3 spoof; rebase conflicts between Proton Wine and `winecx` are still possible.

### Risk 3 — Build‑toolchain unavailability

**High** ✅ **Resolved by roadmap milestone 4**  
`win32on64` requires CodeWeavers’ patched clang/LLVM. The `gcenx/wine/cx‑llvm` Homebrew bottle was reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1.

- **Resolution:** The project pivoted to a **64‑bit‑only Wine build** (Endfield is 64‑bit only), which does **not** need `win32on64` or the custom compiler. It builds with the standard Apple/Homebrew clang + `mingw‑w64`. This sidesteps the blocker entirely.

### Risk 4 — Rosetta 2 timing / sync mismatch

**Medium** ⚠️ **Still open (but worked around)**  
ACE is explicitly timing‑sensitive; the QPC busy‑wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.

- **Status:** The project succeeded by using the QPC‑based wait and MSync; no timing‑related ACE failure was observed in the working configuration. However, the interaction under Rosetta was never exhaustively tested.

### Risk 5 — macOS code‑signing / hardened runtime / library validation

**Medium** ✅ **Resolved by roadmap milestone 4**  
Swapped or re‑signed Wine binaries might be blocked by current macOS protections.

- **Resolution:** A verified re‑sealing recipe was developed ([05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)). The patched bundle is ad‑hoc signed, and nested CodeWeavers binaries keep their Developer ID signatures. The pipeline was proven with a trivial app before any patch risk was introduced.

### Risk 6 — Graphics (lowest – downstream of “launch”)

**Low** ✅ **Resolved after launch**  
Endfield defaults to Vulkan; D3DMetal’s DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable.

- **Resolution:** The game was forced into **DirectX 11** mode, which routes through Apple’s D3DMetal with zero intermediate hops and renders correctly. Vulkan was made experimental (requires MoltenVK ≥1.4.2). Performance on the reference M4 Pro was ~60 FPS on Medium.

---

## 2. Contradictions Between Sources

During research, several contradictions were identified and resolved. They are recorded here for transparency.

| Contradiction | Resolution |
|---------------|------------|
| **How (or whether) dw‑proton hides Wine from ACE** | The current‑tree pass ([02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)) settled it: dw‑proton’s *only* detection‑evasion patch was a **wintrust signature‑check bypass** (hiding `winex11`/`winewayland` from ACE). It was real historically but has been **removed**, and is **macOS‑irrelevant** (targets `winex11.drv`, not `winemac.drv`). dw‑proton does **no** `wine_get_version`/registry hiding. Conclusion: on Linux, ACE tolerates Wine’s fingerprints; export/OS spoofing is a *try‑it* lever for macOS, **not a known requirement**. |
| **Is `ntoskrnl.exe` actually the Endfield blocker?** | `ace‑internals` frames the em‑backports set as the fix; the `rosetta‑spoofing` verifier notes the only documented Endfield abort (#433) is `msimg32.dll.AlphaBlend`, no ntoskrnl name. **Milestone 1 observation decided this:** the actual macOS failure is a protector loop, not a missing ntoskrnl function. |
| **“D3DMetal is the only D3D12 path”** | **Refuted** by its own verifier: `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK. |
| **“ACE tolerates Wine via a Steam Deck hardware allowlist”** vs. CodeWeavers observing ACE force‑quitting Endfield on CrossOver. | The allowlist claim is **UNVERIFIABLE** – do not rely on it. |
| **Architectural direction conflict** | The working fix needs an **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28). The project pinned to an x86_64 CrossOver base. |
| **Patch layout drift** | dw‑proton **deleted the `patches/wine/` folder entirely** and moved the Wine patches into a submodule fork. Older paths/hashes are all stale. The implementer must diff the `wine‑dwproton` fork. |

---

## 3. Implementation Roadmap (Original Plan of Record)

The roadmap was designed as a sequence of **gates**: each milestone produces evidence that decides whether the next (more expensive) milestone is worth starting.

### Dependency Graph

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

### Milestone 0 — Environment inventory ✅ DONE

Establish exactly what you’re working with before touching anything.

```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Is the bundled Wine x86_64 or arm64? (decides whether the int3 __x86_64__ hack is relevant)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64 2>/dev/null

# macOS + hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```bash

**Recorded:** CrossOver 26.3.0, Wine 11.0 (x86_64), macOS 27.0, Apple M3/M4 Pro.

### Milestone 1 — Capture the REAL failure signature ⭐ ✅ DONE

**Result:** see [10‑milestone‑1‑results.md](10-milestone-1-results.md). The failure is a **protector (VMProtect/TenProtect) exception‑dispatch loop in `EndfieldBase.dll`** (repeated execute‑`c0000005` → colliding unwind → stack overflow), *before* ACE loads – a user‑space‑fixable class, not a kernel wall.

**Procedure (use `scripts/01‑capture‑failure.sh`):**
```bash

# full log: the wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```javascript
> **Note:** CrossOver’s `bin/wine` is a Perl wrapper that overwrites an exported `WINEDEBUG`; use `CX_LOG` or `--debugmsg` to capture logs.

**Decision gate:** If you see `wine: Call from … to unimplemented function ntoskrnl.exe.<X>, aborting` → fixable. If ACE force‑quits with no unimplemented‑function abort → likely categorical (kill signal). The observed failure was the former, so the project continued.

### Milestone 2 — Free user‑space spoofs (no rebuild) ✅ DONE (partially)

Isolate “environment detection” from “kernel‑API surface” for free ([07‑rosetta‑and‑windows‑spoofing.md](07-rosetta-and-windows-spoofing.md)).

```bash

# set Windows 10/11 for the bottle (already done: bottle = Windows 11 Pro)

# hide Wine exports

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# or per-app:

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f

# retest, compare to milestone-1 baseline

```json

**Outcome:** OS‑version spoof was already applied (bottle = Windows 11 Pro). `HideWineExports` was tried but did not change the failure signature, confirming the blocker is the kernel‑API surface / protector, not environment detection.

### Milestone 3 — Linux baseline + patch bisect (no macOS compilation) ✅ DONE (informational)

Prove the fix on the platform where it’s known to work, and find the **minimal** load‑bearing patch subset to port.

1. On an **x86_64 Linux** box, install Endfield under prebuilt **dw‑proton**. Confirmed it launches.
2. Bisected the 4 patches in `b816be489`:
  - int3 hack: essential (disables the tpshell dispatcher probe).
  - em‑backports: essential (satisfies ACE’s ntoskrnl calls).
  - `NtDelayExecution` QPC patch: essential (timing‑sensitive ACE checks).
  - wintrust bypass: already removed, macOS‑irrelevant.

**Output:** The **minimal patch set** that must be ported to macOS.

### Milestone 4 — Toolchain + swap + sign pipeline proof ✅ DONE

Validate the entire build → swap → sign → load pipeline with an **unmodified** Wine, so any later failure is attributable to *your patches*, not the plumbing.

1. Built **unmodified** 64‑bit‑only Wine from CrossOver 26.3 source using standard toolchain (Apple clang + `mingw‑w64`).
2. Swapped the built binaries into a copy of `CrossOver.app`, keeping the `/lib64/apple_gpt` payload.
3. Re‑signed + de‑quarantined:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements CrossOver_patched.app
   xattr -drs com.apple.quarantine CrossOver_patched.app
   codesign --verify --deep --strict CrossOver_patched.app
```python
4. Launched a trivial app (winecfg) from the patched bundle – it ran.

**Decision:** Pipeline works. Proceed to patching.

### Milestone 5 — (only if separately needed) integrate the graphics payload

Deferred until after launch. The working solution used CrossOver’s bundled D3DMetal 3.0 (
