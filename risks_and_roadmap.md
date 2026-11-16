# Risks & Roadmap — Project History

> **Part of the Project History series** documenting how the Endfield_FineWine project was de-risked from research through to a working solution.
>
> **Last updated:** Based on implementation results through late 2026.

---

## Table of Contents

1. [The Risk Register](#the-risk-register)
2. [The Implementation Roadmap](#the-implementation-roadmap)
3. [Milestone Results](#milestone-results)
4. [Key Decision Points](#key-decision-points)
5. [Risk Evolution](#risk-evolution)
6. [Current Status & Open Items](#current-status--open-items)

---

## The Risk Register

The following risks were identified during the research phase and tracked throughout implementation. Each entry shows the initial assessment, how it changed, and the final status.

### Risk 1: ACE runs a macOS check no user-space Wine patch can satisfy

| | |
|---|---|
| **Initial severity** | 🔴 Critical — existential threat |
| **Final status** | ✅ Downgraded — proven fixable |
| **Resolution** | The actual failure captured on M3/CrossOver 26/27 was not a categorical force-quit but an exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper — a user-space-fixable class. Later, the ACE-CORE regression (Oct 2026) was also solved with targeted Wine patches. |

**Details:** The live build may hard-require kernel-driver telemetry, or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and — unlike the (unproven) Steam Deck case — not tolerate it. CodeWeavers had observed ACE force-quitting Endfield on CrossOver 25.1.1 after one launcher frame.

**Evidence that downgraded it:** Milestone 1 captured the real failure — a protector exception loop, not a kernel wall. The ACE-CORE regression was later fixed with the `dwproton/0004` return-address kernel-bit patch and an `lsass.exe` stub.

> **See also:** [14-ace-core-regression.md](14-ace-core-regression.md) for the full ACE-CORE analysis.

---

### Risk 2: The Linux fixes don't port to CrossOver's Wine

| | |
|---|---|
| **Initial severity** | 🟡 High |
| **Final status** | ✅ Mitigated |
| **Resolution** | The DIY FOSS build produces an x86_64 Wine under Rosetta 2 — exactly where the `#ifdef __x86_64__` int3 hack compiles. The patches were successfully rebased onto CrossOver 26.3 / Wine 11.0. |

**Details:** The int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork.

**Rebase conflicts** were encountered but resolved. The `win32on64` fork differences required careful merging, particularly in `dlls/kernel32/module.c` and `dlls/ntoskrnl.exe/ntoskrnl.c`.

---

### Risk 3: Build-toolchain unavailability

| | |
|---|---|
| **Initial severity** | 🟡 High |
| **Final status** | ✅ Resolved |
| **Resolution** | `win32on64` requires CodeWeavers' patched clang/LLVM. While the `gcenx/wine/cx-llvm` Homebrew bottle became unavailable, the project pivoted to building a **64-bit-only Wine** with the standard toolchain (Apple/Homebrew clang + `mingw-w64`), sidestepping the custom compiler entirely. |

**Details:** Arknights: Endfield is 64-bit only — `Endfield.exe` loads at `0x140000000`, and all game DLLs are 64-bit. A 64-bit-only Wine builds with the standard toolchain, avoiding the `cx-llvm` blocker.

> **See also:** [04-building-crossover-wine.md](04-building-crossover-wine.md) for the build-viability findings.

---

### Risk 4: Rosetta 2 timing / sync mismatch

| | |
|---|---|
| **Initial severity** | 🟡 Medium |
| **Final status** | ⚠️ Partially mitigated — gameplay verified, residual unknowns |
| **Resolution** | The QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated on Linux x86_64. Under Rosetta 2 + CrossOver MSync, the game reaches the login screen and is playable, but long-session timing stability under Rosetta remains an open area. |

**Details:** ACE is explicitly timing-sensitive. The `NtDelayExecution` QPC patch uses `NtQueryPerformanceCounter` + busy-select. On macOS under Rosetta 2, timing may diverge enough that ACE fails even with the kernel functions present. In practice, the game launches and plays, suggesting the timing checks are satisfied or tolerant.

---

### Risk 5: macOS code-signing / hardened runtime / library validation

| | |
|---|---|
| **Initial severity** | 🟡 Medium |
| **Final status** | ✅ Resolved |
| **Resolution** | The verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4) uses ad-hoc re-signing of the outer bundle only, preserving nested CodeWeavers signatures and entitlements. The `swap-into-crossover.sh` script automates this. |

**Details:** Editing binaries inside a signed `.app` invalidates the bundle seal. The working approach:
- Re-seal only the outer bundle with `codesign --force --sign - --preserve-metadata=entitlements`
- Nested binaries keep CodeWeavers' Developer ID signatures
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`

> **See also:** [05-swapping-into-crossover.md](05-swapping-into-crossover.md) for the verified recipe.

---

### Risk 6: Graphics (lowest — downstream of "launch")

| | |
|---|---|
| **Initial severity** | 🟢 Low |
| **Final status** | ✅ Resolved |
| **Resolution** | Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. The recommended path is DXMT + `-force-d3d11`, achieving 120 FPS on Max settings on M4 Pro. |

---

## Contradictions Between Sources

These were contradictions identified during research that needed resolution before relying on either side:

1. **How (or whether) dw-proton hides Wine from ACE.** — **RESOLVED.** dw-proton's only detection-evasion patch was a wintrust signature-check bypass, which was removed and is macOS-irrelevant. dw-proton does no `wine_get_version`/registry hiding. On Linux, ACE tolerates Wine's fingerprints.

2. **Is `ntoskrnl.exe` actually the Endfield blocker?** — **RESOLVED.** The ace-internals research framed the em-backports set as the fix; the documented stock-Proton abort was `msimg32.dll.AlphaBlend`, not an ntoskrnl function. The actual macOS blocker was the stage-1 protector fault, not a missing ntoskrnl export.

3. **"D3DMetal is the only D3D12 path"** — **REFUTED.** `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK.

4. **"ACE tolerates Wine via a Steam Deck hardware allowlist"** vs. CodeWeavers observing ACE force-quitting. The allowlist claim is **UNVERIFIABLE** — do not rely on it.

5. **Architectural direction conflict.** The working fix needs an x86_64 Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to native arm64. Pin to an x86_64 CrossOver base for the current working solution.

---

## The Implementation Roadmap

The roadmap was designed as a de-risking plan where each milestone is a **gate**: it produces evidence that decides whether the next (more expensive) milestone is worth starting.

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

### Milestone Results

| Milestone | Status | Result |
|---|---|---|
| **M0 — Environment inventory** | ✅ DONE | Apple M3, macOS 26.5, CrossOver 26.3 + 27-Preview, x86_64/Rosetta |
| **M1 — Capture the real failure** | ✅ DONE | Protector exception-dispatch loop in `EndfieldBase.dll` — user-space-fixable |
| **M1b — Launcher path** | ✅ DONE | Confirmed the same fault through the Gryphline launcher |
| **M2 — Free user-space spoofs** | ✅ DONE | Windows version spoof applied; `HideWineExports` tested |
| **M3 — Linux baseline + bisect** | ✅ DONE | dw-proton patches confirmed as the fix on Linux; minimal set identified |
| **M4 — Toolchain + swap + sign** | ✅ DONE | 64-bit-only Wine builds with standard toolchain; swap + sign pipeline verified |
| **M5 — Graphics payload** | ✅ DONE | GPTK4/D3DMetal integration via CXPatcher-style payload swap |
| **M6 — Port the minimal patch subset** | ✅ DONE | Rosetta 2 fixes + dw-proton patches ported; game reaches login screen |
| **M7 — Graphics + timing tuning** | ✅ DONE | DXMT + `-force-d3d11` = 120 FPS on M4 Pro Max settings |
| **ACE-CORE regression** | ✅ FIXED | `dwproton/0004` return-address patch + `lsass.exe` stub |
| **ARM port** | 🔄 IN PROGRESS | Game loads into world on Vulkan; ACE drivers still don't start |

---

## Key Decision Points

### Decision 1: Build 64-bit-only Wine, not win32on64

**Context:** The original build path required `win32on64` + custom Clang, but `cx-llvm` became unavailable.

**Decision:** Build a 64-bit-only Wine with the standard toolchain.

**Rationale:** Arknights: Endfield is 64-bit only. The `win32on64`/`cx-llvm` machinery exists only to run 32-bit guest code, which isn't needed.

**Consequence:** Simplified build, sidestepped the toolchain blocker, and the `#ifdef __x86_64__` int3 hack still compiles.

---

### Decision 2: Surgical module swap instead of full rebuild

**Context:** Rebuilding the entire CrossOver app would discard proprietary components, custom Clang builds, and graphics runtimes.

**Decision:** Build a minimal 64-bit-only Wine and swap only three core modules.

**Rationale:** Only `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` need replacement. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

**Consequence:** The `LC_RPATH` / `cxcompatdb.so` dependency issue was discovered — `ntdll.so` needed `@loader_path/../../../lib64` added so D3DMetal initializes correctly.

---

### Decision 3: Target x86_64 under Rosetta 2, not native arm64

**Context:** The dw-proton int3 hack is `#ifdef __x86_64__` — it only compiles into an x86_64 Wine build.

**Decision:** Target an x86_64 CrossOver base under Rosetta 2.

**Rationale:** This is the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 port keeps the em-backports and QPC fix but loses the int3 spoof, which may be essential for ACE.

**Risk:** CrossOver is moving toward native arm64 (dropping Rosetta ahead of ~macOS 28). The x86_64 path has a finite lifespan.

---

### Decision 4: DXMT + `-force-d3d11` as the recommended graphics path

**Context:** Endfield defaults to Vulkan/DX12. DX12 fails under CrossOver 26.3. Vulkan works through MoltenVK but has known issues.

**Decision:** Recommend DXMT (`CX_GRAPHICS_BACKEND=dxmt`) with `-force-d3d11`.

**Rationale:**
1. Thinner translation layer — DXMT maps D3D11 API calls almost 1:1 to Metal
2. GPTK4 synergy — the Game Porting Toolkit v4 patch improves Metal shader compilation
3. Mod compatibility — EFMI's 3DMigoto `d3d11.dll` wrapper chains correctly through DXMT
4. Stable frame pacing — no shader compilation stutter
5. Dramatically lower memory usage — ~8–12 GB RAM vs D3DMetal's ~16 GB

---

## Risk Evolution

### How Risks Changed Over Time

| Risk | Initial (Research) | Mid-Implementation | Final |
|---|---|---|---|
| ACE kernel wall | 🔴 Existential | 🟡 Downgraded — protector loop, not kernel | ✅ Fixed — ACE-CORE patches |
| Patch portability | 🟡 High | 🟡 Rebase conflicts | ✅ Resolved — rebased to Wine 11.0 |
| Build toolchain | 🟡 High | 🟡 cx-llvm unavailable | ✅ Resolved — 64-bit-only build |
| Rosetta timing | 🟡 Medium | 🟡 Unknown | ⚠️ Playable, residual unknowns |
| Code-signing | 🟡 Medium | 🟡 Verified recipe found | ✅ Automated in swap script |
| Graphics | 🟢 Low | 🟢 DXMT path identified | ✅ 120 FPS on M4 Pro |
| Native arm64 drift | — | 🟡 Identified | ⚠️ ARM port in progress |

### Key Turning Points

1. **Milestone 1 capture (2026-07-14):** The failure was identified as a protector exception loop, not a kernel wall. This was the single most important finding — it meant the problem was user-space-fixable.

2. **The `0F 1F` NOP discovery (2026-07-14):** Root cause of the stage-1 protector fault was identified as Rosetta 2 rejecting a plain multi-byte NOP. The fix was a simple decode-and-skip in `signal_x86_64.c`.

3. **The `LC_RPATH` discovery (2026-07-16):** A clean rebuild broke D3DMetal because `ntdll.so` lacked the `lib64` rpath. This was a subtle but critical deployment issue.

4. **ACE-CORE regression (Oct 2026):** A game update replaced `ACE-BASE.sys` with a new hardened `ACE-CORE*.sys` driver. The fix required the `dwproton/0004` return-address kernel-bit patch and an `lsass.exe` stub.

5. **ARM port (Nov 2026):** CrossOver ARM preview 20261111 (Wine 11.21) successfully runs the game into the world on Vulkan. ACE drivers still don't start, but the game is playable.

---

## Current Status & Open Items

### What Works

| Component | Status |
|---|---|
| Patched CrossOver app (`
