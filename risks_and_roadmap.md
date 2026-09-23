# Risks & Roadmap

> **Project History — Research Phase Archive.** This page records the risks, unknowns, and the de-risking plan that guided implementation. Several claims below are superseded by [13-working-solution.md](13-working-solution.md) — see the status notes. The roadmap milestones 0–1 are complete; see [10-milestone-1-results.md](10-milestone-1-results.md) for the actual outcomes.

## Risk Register

Ranked by likelihood of killing the project. Status reflects post-milestone-1 evidence.

### Risk 1 — ACE runs a macOS check no user-space patch can satisfy `[EXISTENTIAL — DOWNGRADED]`

**Original concern:** ACE may hard-require kernel-driver telemetry or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and force-quit unconditionally — unlike the unproven Steam Deck allowlist claim.

**Evidence:** CodeWeavers observed ACE force-quitting Endfield after one launcher frame on CrossOver 25.1.1.

**Milestone 1 resolution:** The actual failure captured on M3/CrossOver 26/27 is **not** a categorical force-quit — it is an **exception-dispatch loop in `EndfieldBase.dll`** (VMProtect/TenProtect anti-tamper), a user-space-fixable class on the dw-proton path. Risk downgraded, though the faithful launcher path + later ACE stages remain untested (milestone 1b).

**See also:** [10-milestone-1-results.md](10-milestone-1-results.md), [12-stage1-protector-fault.md](12-stage1-protector-fault.md)

### Risk 2 — Linux fixes don’t port to CrossOver’s Wine `[MITIGATED]`

The int3 hack is `#ifdef __x86_64__` (only compiles into x86_64 Wine), and the em-backports target upstream/Proton Wine, not CrossOver’s `winecx` + `win32on64` fork. Rebase conflicts or CrossOver 27’s native-arm64 direction could break the fix.

**Mitigant:** The DIY FOSS build ([04-building-crossover-wine.md](04-building-crossover-wine.md)) produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack compiles. Risk is future-facing (native arm64) and rebase-conflict-facing.

**See also:** [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md#architecture-portability), [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md)

### Risk 3 — Build-toolchain unavailability `[RESOLVED]`

`win32on64` requires CodeWeavers’ patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable (GabLeRoux issue #51), and LLVM sources may have been trimmed from CrossOver tarballs after v20.0.1.

**Resolution:** The project sidesteps this by building **64-bit-only Wine** with the standard toolchain (Apple/Homebrew clang + `mingw-w64`) — no `win32on64` or `cx-llvm` needed. See [04-building-crossover-wine.md](04-building-crossover-wine.md#the-single-most-important-fact-for-this-project).

### Risk 4 — Rosetta 2 timing / sync mismatch `[OPEN]`

ACE is timing-sensitive; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge.

**See also:** [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md#patch-c--ntdelayexecution-via-qpc)

### Risk 5 — macOS code-signing / hardened runtime `[RESOLVED]`

Editing binaries inside a signed `.app` invalidates the bundle seal; under hardened runtime + library validation, replacement dylibs won’t load.

**Resolution:** Ad-hoc re-signing the outer bundle with `--preserve-metadata=entitlements` works, provided the bundle has no `com.apple.provenance` xattr (see [05-swapping-into-crossover.md](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)). The scripted swap (`scripts/swap-into-crossover.sh`) automates this.

### Risk 6 — Graphics (lowest priority — downstream of “launch”) `[MANAGED]`

Endfield defaults to Vulkan; D3DMetal’s DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable — but this does not threaten the stated goal of making it launch.

**Resolution:** Force DirectX 11 via the launcher’s “Launch with DirectX 11” option. The game-side renderer setting is the fix, not the CrossOver backend toggle. See [graphics-performance.md](graphics-performance.md).

---

## Source Contradictions (Resolved)

| # | Contradiction | Resolution |
|---|---|---|
| 1 | **How dw-proton hides Wine from ACE** | dw-proton’s *only* detection-evasion patch was a **wintrust signature-check bypass** (hiding `winex11`/`winewayland`), which was **removed** and is **macOS-irrelevant** (targets `winex11.drv`, not `winemac.drv`). Export/OS spoofing is a *try-it* lever, not a known requirement. See [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md#the-wintrust-bypass--real-but-removed-and-macos-irrelevant). |
| 2 | **Is `ntoskrnl.exe` the blocker?** | The `ace-internals` area frames em-backports as the fix; `rosetta-spoofing` notes the only documented Endfield abort (#433) is `msimg32.dll.AlphaBlend`. **Milestone 1 settled this:** the actual failure is the `EndfieldBase.dll` protector loop, before any ntoskrnl call. |
| 3 | **“D3DMetal is the only D3D12 path”** | **REFUTED:** `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK. Endfield defaults to Vulkan anyway, so forcing DX11/DX12 may be unnecessary. |
| 4 | **“ACE tolerates Wine via a Steam Deck hardware allowlist”** | **UNVERIFIABLE** — no primary source supports it; AreWeAntiCheatYet #1905 only says Endfield “launches with latest Proton-DW.” Do not build a strategy around it. |
| 5 | **Architectural direction conflict** | The working fix needs **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28). Pin to an x86_64 CrossOver base for now. |
| 6 | **Patch layout drift** | dw-proton **deleted the `patches/wine/` folder** entirely (between releases `11.0-1` and `11.0-2`) and moved patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Use [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)’s current-tree inventory, not historical paths. |

---

## Open Questions

Must be answered before or during implementation:

1. **Exact Endfield failure signature on macOS/CrossOver** — never captured (Milestone 1).
2. **Execution model:** does the ACE-relevant process run as x86_64 (under Rosetta, int3 hack compiles) or would a native arm64 build be used (hack won’t compile)? The int3 gate matches both `Endfield.exe` and `EM-Win64-Shipping.exe`. (Milestone 2)
3. **Is CrossOver’s patched clang/LLVM still obtainable** for current versions? (Milestone 4 / Risk 3)
4. **Which environment checks ACE actually runs on macOS** — no primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\Software\Wine` / `wine_get_*` are read by Endfield’s ACE. All Wine-hiding is inferred from Linux.
5. **End-to-end code-signing** on Sequoia/Tahoe for a swapped-Wine CrossOver — untested. (Milestone 4)
6. **QPC busy-wait × MSync × Rosetta timing** interaction — unknown. (Milestone 7)
7. **WineHQ bug 59411** full text/call stack — unrecovered (Anubis anti-bot wall); only the title was obtained.

---

## Implementation Roadmap

> **Status:** Milestones 0–1 complete. The plan forked into a two-stage model: **Stage 1** (protector fault, critical path) and **Stage 2** (dw-proton port, deferred). See [13-working-solution.md](13-working-solution.md) for the completed implementation.

### Stage 1 — Protector Fault (Critical Path)

| Milestone | Gate | Status |
|---|---|---|
| **M0** Environment inventory | Record CrossOver version, Wine base, wine arch, macOS version | ✅ Done |
| **M1** Capture real failure signature | Observe the actual abort on stock CrossOver | ✅ Done — `EndfieldBase.dll` loop at `0x6CD268` |
| **M1b** Launcher path | Confirm faithful launcher path behavior | ✅ Done — same fault, retried 4× |
| **M2** Free spoofs | `HideWineExports`, OS version spoof | Deferred (OS already Windows 11) |
| **M3** Linux baseline + bisect | Confirm minimal patch set on dw-proton | Deferred (no Linux box) |
| **M4** Toolchain + swap pipeline proof | Build unmodified Wine, swap, sign, launch trivial app | ✅ Done |
| **M6** Port patches | Apply int3 spoof + em-backports | ✅ Done (see [13-working-solution.md](13-working-solution.md)) |

### Stage 2 — dw-proton Port (Deferred)

| Milestone | Gate | Status |
|---|---|---|
| **M3** Linux baseline | Identify load-bearing patches | Deferred |
| **M6** Port minimal subset | Rebuild, swap, retest | Deferred (Stage 1 clears first) |
| **M7** Graphics/tuning | Backend selection, timing stability | Deferred (launches past ACE) |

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

---

## Decision Framework (Go / No-Go)

Run the cheap experiments **in order**; each is a gate:

1. **Observe the real failure** on stock CrossOver (WINEDEBUG logs).  
   → Tells you whether the blocker is a missing function (fixable) or a categorical ACE force-quit (likely fatal).

2. **Free user-space spoofs** (winecfg → Windows 10/11; `HideWineExports`) with no rebuild.  
   → Isolates “environment detection” from “kernel-API surface.”

3. **Linux baseline + patch bisect** (prebuilt dw-proton on x86_64 Linux).  
   → Confirms the minimal load-bearing patch set to port, with zero macOS compilation.

4. **Toolchain proof** (build unmodified `win32on64` Wine, swap into CrossOver, re-sign, launch a trivial app).  
   → Validates the whole build/swap/sign/load pipeline before adding patch risk.

5. **Port the minimal patch subset**, rebuild, swap, retest Endfield.  
   → First real integration milestone.

6. **Graphics + timing tuning** — only after it launches
