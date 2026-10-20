# Risks and Roadmap — Project History

> **Historical Document** — This page captures the risk register and implementation roadmap as they stood during the research and early implementation phases (2026-07 to 2026-10). The project has since **succeeded**; the working solution is documented in [The Working Solution](13-working-solution.md) and the [ACE-CORE Regression](14-ace-core-regression.md) analysis. This page is preserved as the project history record.

---

## Executive Summary (Pre-Implementation)

Arknights: Endfield (Gryphline/Tencent) uses **ACE (Anti-Cheat Expert)** — a rebrand of TenProtect ("TP"). On macOS through CrossOver, the game was rated *"Installs, Will Not Run"* by CodeWeavers; the community consensus was that CrossOver + Endfield was impossible.

**Linux solved it:** The [dw-proton](https://dawn.wine/) (Dawn Winery) Proton fork makes Endfield launch on Linux with four Wine patches (commit `b816be489`):
1. **int3-stub `GetProcAddress` hack** — spoofs `KiUserApcDispatcher`/`KiUserCallbackDispatcher` (`/* workaround for tpshell */`)
2. **`ntoskrnl.exe` "em-backports"** — 17 kernel functions ACE calls
3. **`NtDelayExecution` via QPC** — timing-sensitive busy-wait
4. **Wintrust signature-check bypass** (since removed; macOS-irrelevant)

**Why macOS is harder:** CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2**, with `win32on64` for 32-bit code, a Metal graphics stack (D3DMetal/DXMT/DXVK+MoltenVK), and Mach-based MSync. Every extra layer is surface area the Linux fix never had to survive.

**The single most important open question (pre-milestone 1):** Nobody had captured the *actual* failure signature of Endfield on stock CrossOver/macOS. The only documented stock-Proton abort (GE #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So it was *not yet proven* that the ntoskrnl backports were even the relevant fix on macOS, versus an ACE environment force-quit that no user-space patch can cure.

---

## Risk Register

*Ranked by likelihood to kill the project. Status annotations reflect knowledge as of 2026-10-15.*

### 1. ACE runs a macOS check no user-space Wine patch can satisfy **[DOWNGRADED by Milestone 1]**

- **Original concern:** The live build may hard-require kernel-driver telemetry, or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and — unlike the unproven Steam Deck case — **not** tolerate it. CodeWeavers observed ACE **force-quitting** Endfield on CrossOver 25.1.1 after one launcher frame.
- **Milestone 1 evidence ([10-milestone-1-results.md](project-information/10-milestone-1-results.md)):** The actual failure captured on M3/CrossOver 26/27 is **not** a categorical force-quit and **not** a missing-function abort — it's an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE even loads. That is a **user-space-fixable class**, on the dw-proton path.
- **Residual risk:** The faithful launcher path + later ACE stages were untested at milestone 1 (see [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) for the separate launcher crash). The Oct-2026 ACE-CORE regression ([14-ace-core-regression.md](project-information/14-ace-core-regression.md)) introduced a new `KeBugCheckEx 0x65636157` wall that *was* a deliberate kernel-image integrity check — but it was defeated by the downstream fix (`dwproton/0004` + `macos/0007`).

### 2. The Linux fixes don't port to CrossOver's Wine **[PARTIALLY MITIGATED]**

- The int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or 64-bit-bottle-only CrossOver 27 could make the fix non-buildable on a *supported* CrossOver.
- **Mitigant:** The DIY FOSS build ([04-building-crossover-wine.md](project-information/04-building-crossover-wine.md)) produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. So on today's x86_64 CrossOver base the arch guard is satisfied. The risk is future-facing (native arm64) and rebase-conflict-facing (winecx vs Proton).

### 3. Build-toolchain unavailability **[RESOLVED]**

- `win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle was reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1.
- **Resolution:** The project **does not need `win32on64`** — Endfield is 64-bit only. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the `cx-llvm` blocker entirely. Verified working on M3/M4, macOS 26.5/27.0.

### 4. Rosetta 2 timing / sync mismatch **[ONGOING MONITORING]**

- ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.
- **Status:** The QPC patch (`dlls/ntdll/unix/sync.c`) is in the patch set. No timing-related ACE trips observed in playtesting on M4 Pro / M3 / base M4 (16 GB). The `ace-core/0017` notify-routine experiment showed ACE's watchdog is a **cross-process handshake timeout**, not a timing check per se.

### 5. macOS code-signing / hardened runtime / library validation blocks swapped binaries **[RESOLVED]**

- Editing binaries inside a signed `.app` invalidates the bundle seal. Under hardened runtime + library validation, replacement dylibs not signed by Apple or the same Team ID won't load.
- **Resolution:** The verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4) — **re-seal only the outer bundle ad-hoc with `--preserve-metadata=entitlements`**, keeping CodeWeavers' Developer ID signatures on nested binaries. Stripping the signature alone fails once the copy carries a `com.apple.provenance` xattr (every binary gets SIGKILLed). See [05-swapping-into-crossover.md → Verified Recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### 6. Graphics (lowest — downstream of "launch") **[LARGELY RESOLVED]**

- Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable — but this does **not** threaten the stated goal of making it *launch*.
- **Status:** DXMT + `-force-d3d11` delivers **120 FPS on Max settings** on M4 Pro (24 GB). On 16 GB Macs it is playable at Low/Medium settings; memory is the limit, not the GPU. See [graphics-performance.md](graphics-performance.md) and [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## Contradictions Between Sources (Resolved During Research)

| # | Contradiction | Resolution |
|---|---|---|
| 1 | **How (or whether) dw-proton hides Wine from ACE.** | **RESOLVED.** dw-proton's *only* detection-evasion patch was a **wintrust signature-check bypass** (hiding `winex11`/`winewayland`), which was **real historically but has been removed**, and is **macOS-irrelevant** (targets `winex11.drv`, not `winemac.drv`). dw-proton does **no** `wine_get_version`/registry hiding. On Linux, ACE tolerates Wine's fingerprints; export/OS spoofing is a *try-it* lever for macOS, **not a known requirement**. |
| 2 | **Is `ntoskrnl.exe` actually the Endfield blocker?** | **RESOLVED BY MILESTONE 1.** The only documented Endfield abort (#433) was `msimg32.dll.AlphaBlend`, no ntoskrnl name. Milestone 1 showed the blocker is the **stage-1 protector loop**, not an ntoskrnl abort. The ntoskrnl backports become relevant only *after* stage 1 clears (stage 2). |
| 3 | **"D3DMetal is the only D3D12 path"** | **REFUTED.** `vkd3d 1.18` (bundled in CrossOver 26) also translates **D3D12 → Vulkan → MoltenVK → Metal**. D3DMetal is only the backend that does D3D12 **directly** to Metal. |
| 4 | **"ACE tolerates Wine via a Steam Deck hardware allowlist"** vs. CodeWeavers observing ACE force-quitting Endfield on CrossOver. | **UNVERIFIABLE.** The allowlist claim has no primary source; AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." Do not build strategy around it. |
| 5 | **Architectural direction conflict:** working fix needs **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28) and CrossOver 27 retires 32-bit bottles + Intel Macs. | **ACKNOWLEDGED.** The platform trend undermines the compile path long-term. Pin to an x86_64 CrossOver base for now. The downstream fork `mary-ext/crossover-wine-endfield` tracks this. |
| 6 | **Patch layout drift:** dw-proton **deleted the `patches/wine/` folder entirely** (between releases `11.0-1` and `11.0-2`) and moved Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). | **DOCUMENTED.** Older paths/hashes are stale. The implementer must diff the `wine-dwproton` fork, not look for `patches/wine/`. See [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md)'s current-tree inventory. |

---

## Open Questions (As of 2026-10-15)

| Question | Status / Notes |
|---|---|
| **Wine base version: dw-proton vs. CrossOver `winecx`.** | Without both, you can't tell whether the patches apply cleanly, need rebasing, or collide with the `win32on64` patchset. The project builds against CrossOver 26.3's Wine 11.0 source. |
| **Which environment checks ACE actually runs on macOS?** | No primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\Software\Wine` / `wine_get_*` are read by Endfield's ACE. All Wine-hiding is inferred from Linux. |
| **QPC busy-wait × MSync × Rosetta timing interaction.** | Unknown. No timing-related ACE trips observed in playtesting, but not exhaustively stress-tested. |
| **WineHQ bug 59411 full text/call stack.** | Unrecovered (Anubis anti-bot wall); only the title was obtained, dated 2026-02-26. |
| **The `ACE-CORE` "Tace" watchdog (`KeBugCheckEx 0x65636154`).** | **COSMETIC** — the kernel component is non-functional but the user-mode ACE path keeps the game fully playable. Every Wine-deliverable callback family now fires (process/thread create, Ob callbacks in-process and cross-process, device IRPs, load-image notify + replay) and none signals the watchdog. It is an internal, VMProtect-virtualized timing/consistency watchdog inside `ACE-CORE*.sys` that cannot be satisfied by delivering kernel events. A Windows/Parallels reference trace is the realistic next step. See [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md). |
| **`ACE-Helper.exe` absence.** | The game calls `CreateProcessInternalW` for `…\AntiCheatExpert\ACE-Helper.exe 5000 3` but the file exists nowhere in the bottle and nothing creates it. `fs_usage` proves no write/extract occurs. On Windows/Parallels WoA, does this file exist and where does it come from? (Downstream fork has a stub; not the trigger for `Tace`.) |

---

## Implementation Roadmap (Plan of Record)

> **Milestones 0–1 are done** ([10-milestone-1-results.md](project-information/10-milestone-1-results.md), [11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md)). The failure is **two stages**, and the roadmap forked into:
> - **STAGE 1** — the `EndfieldBase.dll` `0x6CD268` protector fault (CRITICAL PATH, **solved** — see [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) and [13-working-solution.md](project-information/13-working-solution.md))
> - **STAGE 2** — the dw-proton port (**completed** — patches applied, ACE-CORE regression fixed — see [14-ace-core-regression.md](project-information/14-ace-core-regression.md))

The original milestone list is preserved below for historical reference.

### Milestone 0 — Environment Inventory (30 min, no risk) ✅ **DONE**

Establish exactly what you're working with before touching anything.
```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin
