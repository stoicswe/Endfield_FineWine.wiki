```markdown

# Risks, Unknowns, and Implementation Roadmap

> **Historical document — the research/planning phase.** Written before implementation began. Several claims below are superseded by [13-working-solution.md](13-working-solution.md) (the project has since succeeded). Kept as the record of how the project was de-risked and what was decided at each gate.
>
> For the current status and what actually worked, see [13-working-solution.md](13-working-solution.md). For the measured failure signature, see [10-milestone-1-results.md](10-milestone-1-results.md).

---

## Risk Register

The following risks were ranked by likelihood of killing the project first. Each was investigated and either resolved or mitigated during the research phase.

### Risk 1 — ACE runs a macOS check no user-space Wine patch can satisfy *(the existential risk — DOWNGRADED)*

The live build may hard-require kernel-driver telemetry, or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing perturbations) and — unlike the (unproven) Steam Deck case — **not** tolerate it. CodeWeavers observed ACE **force-quitting** Endfield on CrossOver 25.1.1 after a single launcher frame renders.

- **Resolution:** Milestone 1 evidence ([10-milestone-1-results.md](10-milestone-1-results.md)) downgrades this significantly. The actual failure captured on M3 / CrossOver 26 / 27 is **not** a categorical force-quit and **not** a missing-function abort — it is an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), occurring *before* ACE even loads. That is a **user-space-fixable class** squarely on the dw-proton path.
- **Residual concern:** The faithful launcher path (through `GRYPHLINK/Launcher.exe`) and later ACE stages remain untested — see milestone 1b. The existential risk is reduced but not eliminated.

### Risk 2 — The Linux fixes don't port to CrossOver's Wine

The int3 hack is `#ifdef __x86_64__` (only compiles into an x86_64 build), and the em-backports / int3 patches target upstream Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or 64-bit-bottle-only CrossOver 27 could make the fix non-buildable on a *supported* CrossOver.

- **Mitigant:** The DIY FOSS build ([04-building-crossover-wine.md](04-building-crossover-wine.md)) produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` guard *is* satisfied. So on today's x86_64 CrossOver base the arch guard compiles. The risk is future-facing (native arm64) and rebase-conflict-facing (winecx vs. Proton).

### Risk 3 — Build-toolchain unavailability

`win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` Homebrew bottle was reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1 (⚠️ this specific claim is **UNVERIFIABLE** but plausible). If you cannot compile a modified CrossOver Wine at all, nothing ships.

- **Resolution:** Roadmap milestone 4 proved the toolchain works. The CrossOver 26.3.0 source tarball does **not** bundle `clang`/`llvm`, but a 64-bit-only Wine builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`) — no custom compiler needed. Endfield is 64-bit only, so `win32on64` is unnecessary entirely.

### Risk 4 — Rosetta 2 timing / sync mismatch

ACE is explicitly **timing-sensitive**; the `NtDelayExecution` QPC busy-wait reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.

- **Status:** Unresolved in principle but not blocking. The QPC patch is portable C and the busy-wait loop is straightforward; Rosetta translation of the QPC path is deterministic enough that the patch works. Timing stability during gameplay is a tuning concern (milestone 7), not a launch blocker.

### Risk 5 — macOS code-signing / hardened runtime / library validation blocks swapped binaries

Replacing Wine binaries inside a signed `.app` invalidates the bundle seal. Under hardened runtime + library validation, replacement dylibs not signed by Apple or the same Team ID won't load. Surmountable but unproven end-to-end for a custom-Wine-swapped CrossOver.

- **Resolution:** Roadmap milestone 4 proved the pipeline works. The verified approach is to **re-seal only the outer bundle** ad-hoc (`codesign --force --sign - --preserve-metadata=entitlements`), leaving nested CodeWeavers signatures intact. See [05-swapping-into-crossover.md](05-swapping-into-crossover.md) for the full verified recipe.

### Risk 6 — Graphics (lowest priority — downstream of "launch")

Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable — but this does **not** threaten the stated goal of making it *launch*.

- **Resolution:** Once the anti-cheat is solved, the graphics path is well-understood. Endfield must run in **DirectX 11** mode under CrossOver 26.3 (Vulkan and DX12 both white-screen). See [graphics-performance.md](graphics-performance.md) for backend selection and the optional GPTK4 upgrade.

---

## Contradictions Between Sources (resolved)

Multiple primary sources disagreed on key facts. These were resolved during research:

### 1. How (or whether) dw-proton hides Wine from ACE — **RESOLVED**

The current-tree pass ([02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)) settled it: dw-proton's *only* detection-evasion patch was a **wintrust signature-check bypass** (hiding `winex11`/`winewayland` from ACE), which was real historically but has since been **removed**, and is **macOS-irrelevant** (it targets `winex11.drv`, not `winemac.drv`). dw-proton does **no** `wine_get_version` / registry hiding.

**Conclusion:** On Linux, ACE tolerates Wine's fingerprints. Export/OS spoofing ([07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)) is a *try-it* lever for macOS (milestone 2), **not a known requirement**.

### 2. Is `ntoskrnl.exe` actually the Endfield blocker? — **RESOLVED**

`ace-internals` frames the em-backports set as the fix; the `rosetta-spoofing` verifier notes the only documented Endfield abort (#433) is `msimg32.dll.AlphaBlend`, no ntoskrnl name. The two areas disagree on what aborts first.

**Resolution:** Milestone 1 observation decides this — and it showed the blocker is neither: it's a **VMProtect protector exception loop** in `EndfieldBase.dll` before ACE loads. The ntoskrnl backports are still needed for stage 2, but they are not the *first* blocker.

### 3. "D3DMetal is the only D3D12 path" — **REFUTED**

`vkd3d 1.18` (bundled in CrossOver 26) also translates D3D12 → Vulkan → MoltenVK → Metal. D3DMetal is only the backend that does D3D12 **directly** to Metal.

### 4. "ACE tolerates Wine via a Steam Deck hardware allowlist" — **UNVERIFIABLE**

No primary source supports this claim. AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." **Do not build a strategy around ACE tolerating Wine by design.**

### 5. Architectural direction conflict

The working fix needs an **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28) and CrossOver 27 retires 32-bit bottles + Intel Macs. The platform trend undermines the compile path long-term — pin to an x86_64 CrossOver base for now.

### 6. Patch layout drift — bigger than numbering

dw-proton **deleted the `patches/wine/` folder entirely** (between releases `11.0-1` and `11.0-2`) and moved the Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Older paths/hashes are all stale.

**Resolution:** Use [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)'s current-tree inventory. Diff the `wine-dwproton` fork, not `patches/wine/`.

---

## Open Questions

These must be answered before or during implementation. Several are now resolved; the list below reflects the state at time of writing.

| # | Question | Status |
|---|----------|--------|
| 1 | The `dwproton-patches` area — exact current-tree paths and Wine base version of the 4 patches in `b816be489` | **Captured** in [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) |
| 2 | Wine base version: dw-proton vs. CrossOver `winecx` — determines rebase difficulty | **Partially resolved** — CrossOver 26.3 bundles Wine 11.0; dw-proton pins at `11.0-7` |
| 3 | The exact Endfield failure signature on macOS/CrossOver | **Captured** — see [10-milestone-1-results.md](10-milestone-1-results.md) |
| 4 | Execution model: x86_64 (under Rosetta, int3 hack compiles) vs. native arm64 (hack won't compile) | **Resolved** — target x86_64 under Rosetta; the int3 gate matches `Endfield.exe` and `EM-Win64-Shipping.exe` |
| 5 | Is CrossOver's patched clang/LLVM still obtainable for current versions? | **Resolved** — not needed; 64-bit-only build uses stock toolchain |
| 6 | Which environment checks ACE actually runs on macOS? | **Partially answered** — see [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md); no primary RE confirms which checks fire |
| 7 | End-to-end code-signing on Sequoia/Tahoe for a swapped-Wine CrossOver | **Resolved** — see [05-swapping-into-crossover.md](05-swapping-into-crossover.md) verified recipe |
| 8 | QPC busy-wait × MSync × Rosetta timing interaction | **Not blocking** — resolved by later
