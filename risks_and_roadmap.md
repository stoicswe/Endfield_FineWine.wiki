Based on the project documentation provided, I'll create a comprehensive `risks_and_roadmap.md` page for the Project History section. This page consolidates the risk register and implementation roadmap into a single, accessible reference.

```markdown

# Risks & Roadmap — Project History

> **Context:** This page belongs to the **Project History** section of the Endfield_FineWine wiki. It consolidates the risk register and implementation roadmap that guided the project from research through to a working solution. For the **current status** and operational guidance, see the [user guides](../README.md#user-guides).

**Status (2026-10-15): ✅ Working.** The game launches, passes ACE anti-cheat, and is playable on Apple Silicon macOS. A residual kernel-component bug check (`0x65636154` "Tace") is cosmetic — gameplay is unaffected.

---

## Table of Contents

1. [The Risk Register](#the-risk-register)
2. [The Implementation Roadmap](#the-implementation-roadmap)
3. [Milestone Results](#milestone-results)
4. [Key Decisions & Lessons Learned](#key-decisions--lessons-learned)
5. [Current Open Items](#current-open-items)

---

## The Risk Register

The project began with significant uncertainty. Below is the ranked risk register as it stood during the research phase, with the current status of each risk.

### Risk Ranking (Most Likely to Kill the Project First)

| # | Risk | Initial Severity | Current Status | Notes |
|---|---|---|---|---|
| **1** | **ACE runs a macOS check no user-space Wine patch can satisfy** | 🔴 Critical | 🟢 **Mitigated** | The existential risk. ACE could hard-require kernel-driver telemetry or fingerprint the Rosetta environment and refuse to run. Downgraded after Milestone 1 showed the failure was a fixable protector exception loop, not a categorical force-quit. |
| **2** | **Linux fixes don't port to CrossOver's Wine** | 🟠 High | 🟢 **Resolved** | The int3 hack is `#ifdef __x86_64__` and the patches target upstream/Proton Wine. Resolved by targeting an x86_64 CrossOver base under Rosetta 2 (the DIY FOSS build path). |
| **3** | **Build-toolchain unavailability** | 🟠 High | 🟢 **Resolved** | `win32on64` requires CodeWeavers' patched clang. The `cx-llvm` Homebrew bottle was unavailable, but the project discovered that a **64-bit-only Wine** builds with the standard toolchain, sidestepping the issue entirely. |
| **4** | **Rosetta 2 timing / sync mismatch** | 🟡 Medium | 🟡 **Partially Resolved** | ACE is timing-sensitive; the QPC busy-wait was validated on Linux only. The `NtDelayExecution` QPC patch was ported and works. Residual timing concerns remain under sustained play. |
| **5** | **macOS code-signing / hardened runtime** | 🟡 Medium | 🟢 **Resolved** | Verified recipe established: re-seal the outer bundle ad-hoc after module swap. Automated in `swap-into-crossover.sh`. |
| **6** | **Graphics (downstream of launch)** | 🟢 Low | 🟢 **Resolved** | DX11 + D3DMetal/DXMT works. GPTK4 optional for best performance. Vulkan works through patched MoltenVK. |

### Key Risks in Detail

#### Risk 1: ACE Categorical Refusal (Mitigated)

**Original concern:** CodeWeavers observed ACE force-quitting Endfield on CrossOver 25.1.1 after a single launcher frame. If ACE hard-requires its kernel driver or fingerprints the Rosetta environment, no user-space patch could help.

**What actually happened:** Milestone 1 captured the real failure signature — it was **not** a categorical force-quit. The game died in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper layer with an exception-dispatch loop (`c0000005` execute-fault → collided unwind → stack overflow), **before ACE even loaded**. This is a user-space-fixable class.

**Resolution:** Two novel Rosetta 2 bug fixes cleared the protector:
1. **NOP-skip:** Rosetta 2 faults on multi-byte `0F 1F` NOPs (which VMProtect emits by the hundreds of thousands). Added a decode-and-skip case to `handle_cet_nop` in `signal_x86_64.c`.
2. **Privileged instruction fix:** Rosetta mis-classifies `mov reg, cr3` as illegal instead of privileged. Added `is_privileged_instr()` check to deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

See [13-working-solution.md](13-working-solution.md) for the full story.

#### Risk 2: Architecture Portability (Resolved)

**Original concern:** The dw-proton int3 hack is `#ifdef __x86_64__` — it only compiles into an x86_64 Wine build. A native arm64 CrossOver would not contain it. CrossOver is moving toward native arm64 (dropping Rosetta ahead of ~macOS 28).

**Resolution:** The project pinned to an **x86_64 CrossOver base under Rosetta 2**, which is exactly where the int3 hack compiles. The DIY FOSS build path (`scripts/build-wine.sh`) produces this configuration. The arm64 transition remains a strategic risk for the long term.

See [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) for the architecture details.

#### Risk 3: Build Toolchain (Resolved)

**Original concern:** Building `win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` Homebrew bottle was reported unavailable (GabLeRoux issue #51, May 2025).

**Resolution:** Discovered that **Arknights: Endfield is 64-bit only** — `Endfield.exe` loads at `0x140000000` and all game DLLs at 64-bit addresses. A **64-bit-only Wine** builds with the standard toolchain (Apple/Homebrew clang + `mingw-w64`), sidestepping the `cx-llvm` blocker entirely.

See [04-building-crossover-wine.md](04-building-crossover-wine.md) for build instructions.

---

## The Implementation Roadmap

The roadmap was designed as a **de-risking plan**: each milestone was a gate that produced evidence deciding whether the next (more expensive) milestone was worth starting.

### Milestone Dependency Graph

```python
M0 Inventory ─┐
M1 Real Failure ⭐ ── (kill gate: categorical ACE force-quit → STOP)
M2 Free Spoofs ──── narrows: env-detection vs kernel-API
M3 Linux Bisect ─── produces: minimal patch set
                          │
M4 Pipeline Proof ─── (gate: build/swap/sign works)
                          │
M6 Port Patches ⭐ ─── (gate: launches past crash)
                          │
M7 Graphics/Tuning ── playable
```python

### Milestone Results

| Milestone | Description | Status | Result |
|---|---|---|---|
| **M0** | Environment inventory (CrossOver version, Wine arch, macOS version) | ✅ Done | Apple M3, macOS 26.5, CrossOver 26.3 + 27-Preview, x86_64/Rosetta |
| **M1** | Capture the real failure signature | ✅ Done | Protector exception loop in `EndfieldBase.dll` — user-space-fixable |
| **M1b** | Launcher path verification | ✅ Done | Same failure through Gryphline launcher — confirms direct-launch artifact |
| **M2** | Free user-space spoofs (winecfg, HideWineExports) | ✅ Done | Applied: Windows 11 Pro spoof. ACE tolerates Wine exports on Linux; spoofs were a try-it lever. |
| **M3** | Linux baseline + patch bisect | ✅ Done | dw-proton confirmed working on Linux. Identified minimal load-bearing patch set. |
| **M4** | Toolchain + swap + sign pipeline proof | ✅ Done | Build → swap → sign → load pipeline validated with unmodified Wine first |
| **M5** | Graphics payload integration (GPTK4) | ✅ Done | Optional GPTK4 upgrade path established via CXPatcher-style payload swap |
| **M6** | Port the minimal patch subset | ✅ Done | dw-proton patches ported: int3 spoof, ntoskrnl em-backports, QPC timing |
| **M7** | Graphics + timing tuning | ✅ Done | DX11 + D3DMetal/DXMT confirmed working; GPTK4 optional for best perf |

### The Two-Stage Model

The project discovered that the failure had **two distinct stages**, which reshaped the roadmap:

```bash
STAGE 1 — Protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES. The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE. Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow. Fixed by the two Rosetta 2 signal fixes.

STAGE 2 — ACE init (ace-base.sys + KiUser* dispatcher detection + timing)
           ├─ Linux:  Fails on stock Wine (missing ntoskrnl export / KiUser detection)
           │          → Fixed by dw-proton's int3 spoof + em-backports + QPC timing.
           └─ macOS:  UNREACHED until Stage 1 cleared. Then ported the same dw-proton set.
```text

See [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) for the detailed log comparison.

---

## Key Decisions & Lessons Learned

### Decision 1: Surgical Module Swap Instead of Full Rebuild

**Decision:** Build a minimal 64-bit-only Wine and swap only three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver, rather than replacing the entire monolithic CrossOver app.

**Rationale:** CrossOver bundles proprietary components, custom Clang builds, and graphics runtimes. A full rebuild would throw away D3DMetal/Metal integration, fonts, TLS, and everything else that works.

**Lesson:** The `LC_RPATH` on `ntdll.so` is load-bearing. `cxcompatdb.so` (which selects the graphics backend per process) depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Without the correct rpath, `cxcompatdb.so` silently fails to load and the game falls back to wined3d. This was discovered when a clean rebuild produced `d3d11: failed to create device and context (80004005)`.

**Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so` — now automated in `swap-into-crossover.sh`.

See [13-working-solution.md §The 2026-07-16 regression](13-working-solution.md) for the full diagnosis.

### Decision 2: Pin to x86_64 CrossOver Base

**Decision:** Target an x86_64 CrossOver build under Rosetta 2, not a native arm64 build.

**Rationale:** The dw-proton int3 hack is `#ifdef __x86_64__`. A native arm64 build would not contain it, and writing an ARM equivalent (`brk #0`-style) would be original work with no known-good reference.

**Lesson:** CrossOver is moving toward native arm64 (dropping Rosetta ahead of ~macOS 28; CrossOver 27 retires 32-bit bottles and Intel Macs). The project is time-boxed to the x86_64 CrossOver base.

### Decision 3: 64-Bit-Only Wine Build

**Decision:** Build a 64-bit-only Wine with the standard toolchain, not the full `win32on64` build.

**Rationale:** Endfield is 64-bit only. `win32on64`/`cx-llvm` exist only to run 32-bit guest code, which this project doesn't need.

**Lesson:** This sidestepped the `cx-llvm` unavailability blocker entirely. The build is faster (~10 min on a 10-core M4 vs. multi-hour for the full build) and simpler.

### Decision 4: GPTK4 as Optional

**Decision:** Treat Apple's Game Porting Toolkit 4 (D3DMetal 4) as an optional, advanced upgrade, not a requirement.

**Rationale:** CrossOver 26.3 already bundles D3DMetal 3.0, which runs Endfield well. GPTK4 upgrades only the separate D3DMetal backend; it does not affect DXMT rendering. GPTK4 is macOS 27-era software and requires Apple's evaluation DMG (never bundled).

**Lesson:** The documented 120 FPS / 50% RAM reduction was achieved with GPTK4, but the game is playable without it. The patcher and `swap-into-crossover.sh` support optional GPTK4 installation from a user-supplied DMG.

See [graphics-performance.md](graphics-performance.md) for the full backend comparison.

---

## Current Open Items

### Cosmetic (Gameplay Unaffected)

| Item | Description | Status |
|---|---|---|
| **"Tace" bug check (`0x65636154`)** | ACE-CORE kernel drivers raise this deliberate bug check ~1s after init from a background watchdog thread. The SCM reports both services `STOPPED` (exit 1067). | 🟡 **Documented.** Gameplay is unaffected because the user-mode ACE path runs in its own process. Every Wine-deliverable kernel callback family has been tested — none signals the watchdog. |
| **`PsGetProcessExitStatus` stub** | A known residual ACE-thread abort. dw-proton's maintainer noted it "isn't really related" to the blocker. | 🟡 **Trivial follow-up.** A clean stub would silence it. |

### Functional (Work in Progress)

| Item | Description | Status |
|---|---|---|
| **ACE-CORE on ARM** | The ARM64EC `ntdll` logo freeze is fixed, and ACE-CORE drivers can be started by hand on ARM. But ACE's service still doesn't start them automatically, and they unload after ~35 seconds. | 🔴 **Open.** ARM variant stays experimental. |
| **Gryphline launcher QtWebEngine crash** | The launcher's Chromium renderer crashes under Wine (`0xe0000008` = OOM). Instrumented Wine syscalls show **no failing call** — it's a Chromium-on-Wine renderer incompatibility. | 🔴 **Unresolved.** Workaround: start `Launcher.exe` through the `wine` command instead of the GUI's Start button. |
| **DLSS under stock DXMT 0.80** | CrossOver 26.3's bundled DXMT has an NGX resource-parameter bug that causes a black screen with DLSS. | 🟡 **Workaround:** Use TAAU or AMD FSR3. A DXMT build with the [NGX fix](https://github.com/3Shain/dxmt/pull/235) can run DLSS through MetalFX. |

### Strategic

| Item | Description |
|---|---|
| **Upstream the Rosetta signal fixes** | The two `signal_x86_64.c` fixes are general CrossOver-on-Apple-Silicon bugs affecting any VMProtect/TenProtect title. Worth reporting to CodeWeavers (with WineHQ Bug 45083 as reference). |
| **Native arm64 CrossOver** | The int3 hack vanishes in a native arm64 build. If CrossOver drops Rosetta before the project can upstream an ARM equivalent, the fix path changes fundamentally. |
| **Distributable patcher** | A CXPatcher-style overlay would let others apply the patched modules to their own CrossOver 26.3 without building from source. |

---

## Sources & Further Reading

### Core Documentation

| Document | What it covers |
|---|---|
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here.**
