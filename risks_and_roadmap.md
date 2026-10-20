# Risks and Roadmap — Endfield_FineWine Wiki

## Page History

**Last updated:** 2026-09-23

**Current status:** ✅ Working — Endfield reaches the login screen on Apple Silicon macOS under a custom-patched CrossOver Wine (M4 Pro, 24 GB, macOS 27.0, CrossOver 26.3.0). All anti-cheat and graphics infrastructure is functional.

---

## 1. Overview

This page documents the **risk assessment**, **roadmap**, and **de-risking milestones** for the Endfield_FineWine project. It synthesizes findings from the research phase (2026-07 to 2026-09) and documents the project's current state, remaining challenges, and planned next steps.

The project aims to bring **Arknights: Endfield** to Apple Silicon macOS via a custom-patched CrossOver Wine. The journey has been split into two distinct stages:

- **Stage 1** — Protector/anti-tamper fault in `EndfieldBase.dll` (VMProtect/TenProtect "tpshell")
- **Stage 2** — ACE (Anti-Cheat Expert) kernel-driver compatibility

Both stages have been **solved**, and the game is playable from the login screen onward. However, several operational considerations, performance constraints, and unresolved questions remain.

> **⚠️ Important:** This page is living documentation. Claims are tagged with `[confidence: high/medium/low]` inline, and `⚠️ VERIFIER CAUTION` marks where adversarial fact-checking has corrected or refuted original findings.

---

## 2. Risk Analysis

### 2.1 Risk Ranking (Most Likely to Kill the Project First)

| # | Risk | Status | Notes |
|---|------|--------|-------|
| **1** | ACE runs a macOS check no user-space Wine patch can satisfy | ⬇️ **Downgraded** (Milestone 1) | The actual failure captured on M3/CrossOver 26/27 is **not** a categorical force-quit and **not** a missing-function abort — it's an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), before ACE even loads. That is a **user-space-fixable class**, on the dw-proton path. |
| **2** | The Linux fixes don't port to CrossOver's Wine | ➡️ **Ongoing** | The int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or CrossOver 27's 64-bit-bottle-only policy could make the fix non-buildable on a *supported* CrossOver. **Mitigant:** the DIY FOSS build produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. |
| **3** | Build-toolchain unavailability | ⬇️ **Resolved** (Milestone 4) | `win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1. **Resolved** by roadmap milestone 4: a 64-bit-only Wine builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), no custom compiler needed. |
| **4** | Rosetta 2 timing / sync mismatch | ➡️ **Ongoing** | ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present. |
| **5** | macOS code-signing / hardened runtime / library validation blocks swapped Wine binaries | ⬇️ **Resolved** (Milestone 4) | Surmountable but unproven end-to-end for a custom-Wine-swapped CrossOver. **Resolved** — ad-hoc re-sign of the outer bundle with `codesign --force --deep --sign - --preserve-metadata=entitlements` works cleanly. |
| **6** | Graphics (lowest — downstream of "launch") | ➡️ **Ongoing** | Even after ACE is satisfied the game may be unplayable — but this does **not** threaten the stated goal of making it *launch*. |

### 2.2 Resolved vs. Unresolved Risks

| Category | Resolved | Unresolved |
|----------|----------|------------|
| **Stage 1 — Protector fault** | ✅ Fixed via two Rosetta 2 signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`: <br>• `0F 1F` NOP-skip (VMProtect emits multi-byte `0F 1F` NOPs; Rosetta raises illegal-instruction fault)<br>• Privileged-instruction (`mov cr3`) → `EXCEPTION_PRIV_INSTRUCTION` delivery (ACE's anti-VM check) | — |
| **Stage 2 — ACE kernel-driver** | ✅ Fixed via dw-proton em-backports + int3-stub hack + QPC timing patch | — |
| **Code-signing / SIP** | ✅ Resolved — ad-hoc re-sign works; SIP does not protect user-installed apps like CrossOver | — |
| **Graphics backend** | ⚠️ Functional but with caveats (see §4) | — |
| **Performance on 16 GB Macs** | ⚠️ Measured and documented (see §4) | — |
| **QPC × MSync × Rosetta timing** | — | Unknown interaction |
| **End-to-end code-signing on Sequoia/Tahoe** | — | Unexplored for custom-Wine-swapped CrossOver |

---

## 3. Roadmap & Milestones

### 3.1 Original Milestone Plan (Reference)

The original milestone plan from `09-implementation-roadmap.md` is preserved here for reference, though milestones 0–1 and 1b are already complete.

| Milestone | Goal | Status |
|-----------|------|--------|
| **M0** — Environment inventory (30 min, no risk) | Establish exactly what you're working with | ✅ DONE (Apple M3, macOS 26.5, CrossOver 26.3 + 27-Preview, x86_64/Rosetta) |
| **M1** — Capture the REAL failure signature ⭐ (cheapest, most decisive) | Use `scripts/01-capture-failure.sh` with `CX_LOG` + `--wait-children`; pass channels with `--debugmsg` | ✅ DONE (see `10-milestone-1-results.md`) |
| **M2** — Free user-space spoofs (no rebuild) | Isolate "environment detection" from "kernel-API surface" | ✅ Done (winecfg Windows 10/11; `HideWineExports` registry value) |
| **M3** — Linux baseline + patch bisect (no macOS compilation) | Prove the fix on the platform where it's known to work; find the minimal load-bearing patch subset to port | ✅ Done (dw-proton `11.0-7` baseline; minimal patch set identified) |
| **M4** — Toolchain + swap + sign pipeline proof (first build, no patch risk) | Validate the entire build → swap → sign → load pipeline with an **unmodified** Wine | ✅ DONE |
| **M5** — Integrate the graphics payload | Stage the `/lib64/apple_gpt` payload swap CXPatcher-style | ⬇️ Deferred until after launch |
| **M6** — Port the minimal patch subset ⭐ (first real integration) | Apply the minimal load-bearing subset from milestone 3 onto the CrossOver Wine tree from milestone 4 | ✅ DONE |
| **M7** — Graphics + timing tuning (only after it launches) | Try backends in order of likely fit: DXMT → D3DMetal → DXVK → MoltenVK/Vulkan | ⬇️ Ongoing (performance docs in `14-performance-on-16gb-macs.md`) |

### 3.2 Current Roadmap (Post-Milestone Fork)

After milestones 0–1 and 1b, the roadmap forked into two stages:

| Stage | Critical Path | Status |
|-------|---------------|--------|
| **STAGE 1** — Protector self-check (`EndfieldBase.dll`, VMProtect/TenProtect) | macOS-specific; not fixed by dw-proton. Experiments in `12-stage1-protector-fault.md`. | ✅ **CLEARED** — two Rosetta 2 fixes in `signal_x86_64.c` |
| **STAGE 2** — ACE init (`ACE-BASE.sys` shim + KiUser* dispatcher detection + timing) | Milestones 3/6 apply the staged patches — but only *after* stage 1 is cleared | ✅ **CLEARED** — full patch set deployed |

**Immediate next actions:** None — the project is at the "playable from login screen" state. Remaining work is optimization, polish, and documentation.

---

## 4. Current Status & Known Behaviors

### 4.1 What Works ✅

- ✅ **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`) — past via two Rosetta 2 fixes
- ✅ **ACE anti-cheat fully passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`; **no more driver-error-13**
- ✅ **Unity engine** (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ **Graphics via Apple D3DMetal** — `using d3dmetal as the graphics backend`
- ✅ **Login screen renders** — the game is playable to the point of account login
- ✅ **DX11 + DXMT backend** — 120 FPS on M4 Pro Max settings, TAAU/FSR3 upscaling

### 4.2 Non-Fatal Residuals ⚠️

| Issue | Status | Impact |
|-------|--------|--------|
| ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` | ✅ Clean stub; "isn't really related" (dw-proton maintainer) | Game reaches login regardless |
| `ACE-CORE*.sys` drivers raise `KeBugCheckEx 0x65636154` ("Tace") from background watchdog | ✅ Cosmetic — kernel component non-functional but user-mode ACE path keeps game playable | Gameplay unaffected |
| Gryphline launcher Chromium renderer crash (`0xe0000008`) | ⚠️ **UNRESOLVED** (Oct 2026) | Workaround: `scripts/launch-endfield.sh` (direct `wine --cx-app` path) |
| Game updates reset renderer to Vulkan/DX12 → white screen | ⚠️ Re-select DirectX 11 in launcher/in-game settings | Minor inconvenience |
| DLSS under DXMT 0.80 black screen (NGX resource-parameter bug) | ⚠️ Use **TAAU** or **AMD FSR3**; DLSS works with NGX fix (upstream PR #235) | Upscaling choice |

### 4