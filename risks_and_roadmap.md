# Risks & Roadmap

> **Project History · Endfield_FineWine**
>
> This page consolidates the project's risk register and roadmap into a single living document. It is the reference for decisions about whether to continue effort, where to focus next, and what could still go wrong. Confidence in each claim is tagged inline as `[confidence: high/medium/low]`.

---

## 1. Where the project stands (2026-10)

**Arknights: Endfield runs on Apple Silicon macOS.** The core blocker — the VMProtect/TenProtect protector (`EndfieldBase.dll`) and the ACE anti-cheat — has been cleared. The game reaches the login screen and is playable on M4 Pro (24 GB), M3, and base M4 (16 GB, memory-limited).

| Layer | Status |
|---|---|
| VMProtect/TenProtect protector (`EndfieldBase.dll`) | ✅ Fixed — Rosetta 2 `0F 1F` NOP-skip |
| ACE anti-cheat (`ACE-BASE.sys`) | ✅ Fixed — dw-proton ports + Rosetta privileged-instruction fix |
| Unity engine + D3DMetal rendering | ✅ Working — login screen renders |
| `ACE-CORE*.sys` (Oct 2026 driver) | ⚠️ Partial — `DriverEntry` bugcheck fixed; cosmetic `"Tace"` kernel watchdog remains |
| Gryphline launcher (QtWebEngine) | ❌ Unresolved — Chromium renderer crash (`0xe0000008`) |
| Mod injection (XXMI/EFMI) | 🔬 Research only — no patches written |

**What "working" means:** the game launches, passes anti-cheat, renders through D3DMetal/DXMT, and reaches the login screen. Gameplay is playable on actively cooled Apple Silicon Macs (MacBook Pro, Mac Studio, Mac mini). MacBook Air is off-limits (no active cooling).

---

## 2. Risk register

Risks are ranked by likelihood × impact on the project's continued viability. Status reflects the most recent hardware testing (M3, M4 Pro, Oct 2026).

### R1 — ACE runs a check no user-space patch can satisfy

**[EXISTENTIAL — DOWNGRADED, NOT ELIMINATED]**

| | |
|---|---|
| **Original assessment** | ACE might categorically force-quit on macOS with no fixable abort. This was the top risk. |
| **What changed** | Milestone 1 captured the real failure: it was a protector exception loop, *not* a categorical force-quit. That was user-space-fixable. |
| **Current status** | ⚠️ The ACE-CORE regression (Oct 2026) demonstrated that ACE can deploy a hardened kernel driver whose `DriverEntry` deliberately bugchecks. That specific check (`0x65636157` — the `DriverInit` return-address kernel-bit test) was defeated. But the residual `"Tace"` (`0x65636154`) watchdog fires ~1 s after init — cosmetic for now, but it is a *deliberate* ACE self-check that no Wine-side mechanism has satisfied. |
| **Residual exposure** | Medium. Every delivered Wine kernel callback family (process/thread create, Ob callbacks cross-process, load-image notify, device IRPs) has been tried against `"Tace"` and none signals the watchdog. The remaining hypothesis is that the watchdog waits on something only a real kernel could provide. If a future ACE update makes the kernel component load-bearing (i.e., the game stops playing without it), this becomes the top risk again. |
| **Mitigation** | Keep the `ace-core/` patches as correctness improvements; monitor for ACE updates; the user-mode ACE path keeps the game playable in the current build. |

### R2 — The Linux fixes don't port to CrossOver's Wine tree

**[MANAGED]**

| | |
|---|---|
| **Original assessment** | The dw-proton patches target Proton's Wine; rebasing onto CrossOver's `winecx` + `win32on64` fork could be unbuildable. |
| **What changed** | The DIY FOSS build produces x86_64 Wine under Rosetta 2 — exactly where the `#ifdef __x86_64__` int3 hack compiles. The patches apply cleanly (31-patch series, verified). |
| **Current status** | ✅ Low. The patch set compiles and the game launches. |
| **Residual exposure** | CrossOver is moving toward native arm64 (dropping Rosetta ahead of ~macOS 28). A native arm64 build would not contain the int3 spoof. The project is pinned to an x86_64 CrossOver base. |

### R3 — Build toolchain unavailability

**[RESOLVED]**

| | |
|---|---|
| **Original assessment** | `win32on64` requires CodeWeavers' patched clang/LLVM; the `cx-llvm` Homebrew bottle was reported unavailable. |
| **What changed** | Endfield is 64-bit only, so `win32on64` is not needed. A 64-bit-only Wine builds with the standard toolchain (Apple/Homebrew clang + `mingw-w64`). |
| **Current status** | ✅ Resolved. `scripts/build-wine.sh` handles deps → fetch → patch → configure → build. |

### R4 — Rosetta 2 timing / sync mismatch

**[MANAGED — MONITOR]**

| | |
|---|---|
| **Original assessment** | ACE is timing-sensitive; the QPC busy-wait `NtDelayExecution` reimplementation was validated only on Linux x86_64. Under Rosetta 2 + MSync, timing could diverge. |
| **What changed** | The game launches and is playable, which means the timing path is functionally adequate on reference hardware. |
| **Current status** | ⚠️ Low-to-medium. Occasional ACE-related stutters under sustained load are possible. This is a play-test item, not a blocker. |
| **Mitigation** | `MSYNC=0` toggle; `scripts/launch-endfield.sh` handles Wine cleanup. |

### R5 — macOS code-signing / hardened runtime

**[RESOLVED]**

| | |
|---|---|
| **Original assessment** | Swapped binaries might not load under hardened runtime + library validation. |
| **What changed** | The verified recipe (re-seal the outer bundle ad-hoc, keep nested CodeWeavers signatures) works on macOS 27.0 / M4. `scripts/swap-into-crossover.sh` automates it. |
| **Current status** | ✅ Resolved. |

### R6 — Graphics (downstream of launch)

**[MANAGED]**

| | |
|---|---|
| **Original assessment** | Even after ACE is satisfied, the game might be unplayable. |
| **What changed** | 120 FPS on Max settings (M4 Pro, DXMT + `-force-d3d11`). Playable on 16 GB Macs at Low/Medium. |
| **Current status** | ✅ Low. The main residual is the DXMT NGX/DLSS bug (use TAAU or FSR3 on stock DXMT 0.80). |

### R7 — The Gryphline launcher crash (QtWebEngine)

**[UNRESOLVED — USER-FACING]**

| | |
|---|---|
| **What it is** | The launcher's Chromium renderer (`QtWebEngineProcess.exe`) dies with `0xe0000008` (Chromium's shared-memory OOM fatal) when started through CrossOver's GUI Start path. |
| **Why it's hard** | Instrumented Wine syscalls show **zero failing kernel calls** — the OOM is decided inside Chromium, not triggered by a Wine syscall. It is flaky (sometimes survives via direct `wine` path). |
| **Impact** | Users cannot install or update the game through the launcher GUI. They must use the direct `wine` path or `scripts/launch-endfield.sh`. |
| **Mitigation** | Documented workaround (direct wine path). The game itself launches fine. |
| **Status** | ❌ No fix. Not a Wine-patchable problem with current evidence. |

### R8 — Mod injection (XXMI/EFMI) compatibility

**[RESEARCH ONLY — NO KNOWN BLOCKER]**

| | |
|---|---|
| **What it is** | Whether EFMI/3DMigoto character mods can load in the patched CrossOver bottle. |
| **Current status** | 🔬 Research complete; no patches written. The experiment plan (`mod-injection/06-experiment-plan.md`) is documentation-only. The chain fix (`[System] proxy_d3d11`) is implemented in `scripts/swap-into-crossover.sh` and the patcher app as an opt-in step. |
| **Key unknowns** | Whether the XXMI fork honours `proxy_d3d11`; whether D3DMetal's shim is hookable; whether ACE blocks injection on the DX11 path. |

---

## 3. Roadmap

### 3.1 What has been accomplished

| Milestone | Outcome | Date |
|---|---|---|
| M0 — Environment inventory | M3, macOS 26.5, CrossOver 26.3 + 27 Preview, x86_64/Rosetta | 2026-07 |
| M1 — Capture the real failure | Protector exception loop in `EndfieldBase.dll` at `0x6CD268` | 2026-07 |
| M1b — Launcher path | Same fault through Gryphline launcher | 2026-07 |
| M2 — Free spoofs | Windows 11 Pro spoof already applied | 2026-07 |
| M3 — Linux bisect | dw-proton `b816be489` identified as the fix | 2026-07 |
| M4 — Toolchain proof | 64-bit-only Wine builds with stock clang | 2026-07 |
| M6 — Port patches | ✅ Game reaches login screen | 2026-07-14 |
| M7 — Graphics/tuning | 120 FPS on M4 Pro, DXMT + D3DMetal | 2026-09 |
| ACE-CORE regression | `0x65636157` fixed; `lsass.exe` stub added; MDL/section-view fixes ported | 2026-10 |
| Mod chain integration | `proxy_d3d11` support in patcher tools | 2026-09-21 |

### 3.2 What remains

These are ordered by user impact, not technical difficulty.

#### Immediate (polish, not blockers)

1. **Add `PsGetProcessExitStatus` em-backport stub** — silences the one residual ACE-thread abort (`KeBugCheckEx 0x65636154` is cosmetic; this is a separate `@ stub` abort). Trivial patch.
2. **Play-test past login** — combat/rendering stability, QPC-timing × D3DMetal interaction, DLSS fallback (NVIDIA-only on D3DMetal).
3. **Upstream the two Rosetta signal fixes** to CodeWeavers (with WineHQ Bug 45083 as reference). They fix a whole class of protected games on Apple Silicon.

#### Medium (new features)

4. **Mod injection (XXMI/EFMI)** — run the experiment ladder in `mod-injection/06-experiment-plan.md`. Start with Stage A (does injection work at all?), then B (DLL overrides), then C (backend selection). The chain fix is already wired into the patcher tools.
5. **Distributable overlay** — bundle the patched modules as a CXPatcher-style overlay so others can apply it to their own CrossOver 26.3 without building from source.

#### Long-term / speculative

6. **Native arm64 CrossOver port** — if CrossOver drops Rosetta, the int3 spoof would need a `brk #0`-style ARM equivalent. Not currently actionable.
7. **Launcher crash (R7)** — requires either a Chromium-on-Wine GPU path that avoids `0xe0000008`, or a native arm64 Wine where the launcher's x86_64 code behaves differently. Neither is tractable with current evidence.

### 3.3 The dependency graph

```css
Current state (game launches, playable)
  │
  ├─► Polish (PsGetProcessExitStatus stub, play-test, upstream Rosetta fixes)
  │
  ├─► Mod injection experiments (Stage A → B → C)
  │     └─► Chain fix already integrated (opt-in)
  │
  ├─► Distributable overlay (CXPatcher-style)
  │
  └─► Launcher crash (R7) — open, no known path
```css

---

## 4. Open questions

These are the questions that would change the project's direction if answered.

1. **Does a future ACE update make the `ACE-CORE` kernel driver load-bearing?** If the game stops playing without a live CORE driver, the `"Tace"` cosmetic bug check becomes the top risk (R1). Currently the user-mode ACE path keeps the game playable.

2. **Does the XXMI fork's `d3d11.dll` still honour `[System] proxy_d3d11`?** Upstream 3DMigoto parses it (`IniHandler.cpp:4143`), and EFMI's shipped `d3dx.ini` still ships the option — strong evidence yes, but the XXMI fork "removed legacy projects." Confirm via experiment L3 before building UI around it.

3. **Does D3DMetal's 114 KB shim resolve its framework dependency correctly when chain-loaded by full path from a foreign directory?** Unmeasured. DXMT's target is a full 4.7 MB implementation and is the closer analogue to the Linux/Proton case where EFMI is known to work.

4. **Does anything in ACE's integrity checks care that the game's D3D11 chain now has an extra module?** Unmeasured. This is a *record and escalate* item, not something to work around.

5. **Is there a CrossOver version that bundles D3DMetal 4 / GPTK4?** CrossOver 26 bundles D3DMetal 3.0. GPTK4 (June 2026) postdates CrossOver 26. Manual integration via CXPatcher-style payload swap is documented in `graphics-performance.md`.

6. **Does the Gryphline launcher crash (R7) have a working GPU path?** The documented way to avoid `0xe0000008` is a working GPU `cc::BitmapRasterBufferProvider`. Whether that's achievable under CrossOver's Metal stack is unknown.

---

## 5. Go / no-go decision framework

The original decision framework (`00-EXECUTIVE-SUMMARY.md`, now historical) established these gates. All have been passed:

| Gate | Original question | Outcome |
|---|---|---|
| 1. Observe the real failure | Is it a
