# Risks and Roadmap

FineWine — Gaming Compatibility on Apple Silicon (ARM)

> [!NOTE]
> This page lives in the **Project History** section of the FineWine wiki. It tracks what could go wrong with the project, what has already been done, and what remains. For user-facing setup instructions, see the [main README](../README.md) and the [documentation index](docs/README.md).

---

## Contents

- [Overview](#overview)
- [Project Status Summary](#project-status-summary)
- [Risk Assessment](#risk-assessment)
  - [Existential Risks](#existential-risks)
  - [Technical Risks](#technical-risks)
  - [Operational Risks](#operational-risks)
  - [Legal and Ethical Risks](#legal-and-ethical-risks)
  - [Risk Matrix](#risk-matrix)
- [Roadmap](#roadmap)
  - [Completed Milestones](#completed-milestones)
  - [In Progress](#in-progress)
  - [Planned and Future Work](#planned-and-future-work)
  - [Long-term Vision](#long-term-vision)
- [Project History Timeline](#project-history-timeline)
- [Decision Framework (Go / No-Go)](#decision-framework-go--no-go)
- [Mitigation Strategies](#mitigation-strategies)
- [Related Documentation](#related-documentation)
- [Contributing to Risk Tracking](#contributing-to-risk-tracking)

---

## Overview

FineWine consists of two projects that share the goal of running Windows games on Apple Silicon Macs:

- **FineWine (standalone)** — a menu bar app with its own Wine runtime. Many games, macOS 26 or newer, no CrossOver or Rosetta 2.
- **FineWine Patcher** — patches a copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run. Endfield only, macOS 15 or newer.

This page is for maintainers, contributors, and anyone evaluating the project's viability. It consolidates the risk register, the implementation roadmap, and the project history into a single reference.

---

## Project Status Summary

| Area | Status | Details |
|------|--------|---------|
| **FineWine standalone** | Beta | Menu bar app, own Wine 12 runtime, FEX for x64, DXMT for D3D11, KosmicKrisp default on macOS 26. |
| **FineWine Patcher** | Established | Patches CrossOver 26.3 for Arknights: Endfield; ACE anti-cheat passes; D3DMetal/DXMT rendering works. |
| **ACE anti-cheat** | Working (x64) | Rosetta 2 signal fixes + dw-proton port; ACE-CORE driver updates ported. |
| **ACE on ARM** | Experimental | Playable but drivers do not start; work ongoing. |
| **Graphics** | Working | DXMT (recommended), D3DMetal, Vulkan/MoltenVK, vkd3d-proton on KosmicKrisp. |
| **32-bit programs** | Working | 4 GB window at 1 TB, FEX changes, NSIS interpreter for installers. |
| **Signing / notarization** | Planned | Ad-hoc signing works; Developer ID signing and notarization scripts written, not yet published. |

---

## Risk Assessment

The project's risk register originated in the research phase ([08 — Risks, unknowns, and contradictions](project-information/08-risks-unknowns-open-questions.md)) and has been updated as milestones were completed. Risks are grouped below by category.

### Existential Risks

These risks could end the project or make its core goal unachievable.

| ID | Risk | Likelihood | Impact | Status | Mitigation |
|----|------|------------|--------|--------|------------|
| R1 | **ACE runs a macOS check no user-space Wine patch can satisfy.** The live build may hard-require kernel-driver telemetry or fingerprint the Rosetta environment and refuse to run. | Low (downgraded) | Critical | Downgraded by milestone 1 evidence | The actual failure was a user-space protector exception loop, fixable with the Rosetta NOP-skip and dw-proton patches. Later ACE stages remain untested. |
| R2 | **Platform trend: native arm64 CrossOver.** The working fix needs an x86_64 Wine (the int3 hack is `#ifdef __x86_64__`). CrossOver is moving to native arm64 and dropping Rosetta ahead of ~macOS 28. | Medium | High | Open | Pin to an x86_64 CrossOver base for now. FineWine standalone already uses ARM64 Wine + FEX, independent of CrossOver. |
| R3 | **Build toolchain unavailability.** `win32on64` requires CodeWeavers' patched clang/LLVM, which is no longer readily available. | Low (resolved) | High | Resolved | Endfield is 64-bit only, so a 64-bit-only Wine builds with the standard toolchain (Apple/Homebrew clang + mingw-w64). No `cx-llvm` needed. |
| R4 | **macOS code-signing / hardened runtime blocks swapped binaries.** | Medium | Medium | Partially resolved | Ad-hoc re-sealing of the outer bundle works. Developer ID signing and notarization scripts are written ([59 — Signing and notarization](project-information/59-signing-and-notarization.md)). |

### Technical Risks

| ID | Risk | Likelihood | Impact | Status | Mitigation |
|----|------|------------|--------|--------|------------|
| T1 | **ACE-CORE driver integrity checks.** The new `ACE-CORE*.sys` driver validates the kernel image itself (anti-emulator checks). Wine cannot satisfy signature scans of `MmGetVirtualForPhysical`, `KeServiceDescriptorTableShadow`, or IDT entries. | Medium | High | Partial fix | The `DriverInit` return-address kernel-bit test (H1) was defeated by the downstream `dwproton/0004` patch, ported into `patches/x64/stage2-dwproton/ace-core/`. Remaining checks are under investigation. |
| T2 | **Rosetta 2 timing / sync mismatch.** ACE is timing-sensitive; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated on Linux x86_64, not under Rosetta 2. | Medium | Medium | Open | Monitor for intermittent ACE failures. The `NtDelayExecution` QPC patch is included; timing divergence under translation remains unquantified. |
| T3 | **Graphics regression after game updates.** Endfield defaults to Vulkan/DX12; DX12 white-screens under CrossOver 26.3. Updates can reset the renderer. | High | Medium | Ongoing | Document the `-force-d3d11` requirement. The launcher's "Launch with DirectX 11" is the supported path. |
| T4 | **Memory pressure on 16 GB Macs.** Unified memory means GPU allocations compete with system RAM. The memory-pressure freeze can freeze the picture while sound continues. | High | Medium | Documented | Documented settings for 16 GB Macs ([14 — Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md)). Quit background apps; cap frame rate; prefer DXMT for lower memory use. |
| T5 | **FEX memory growth.** The emulator commits large amounts of memory that scanners or readers can touch, turning reserved memory into real pages. | Medium | Medium | Mitigated | Commit-on-use in FEX (patches 0006/0007) reduced Endfield's footprint from 40 GB+ to ~11 GB. Zero-page and compact-records options exist behind switches. |

### Operational Risks

| ID | Risk | Likelihood | Impact | Status | Mitigation |
|----|------|------------|--------|--------|------------|
| O1 | **Launcher crash (QtWebEngine renderer).** The Gryphline launcher's Chromium renderer crashes on CrossOver's GUI start path. | High | Medium | Workaround documented | Start the launcher via `wine --bottle … --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of the GUI Start button ([15 — Launcher crash](project-information/15-launcher-qtwebengine-crash.md)). |
| O2 | **D3DMetal glue mismatch.** D3DMetal 4.0b3+ framework over CrossOver's 3.0 DLLs crashes every DirectX 11 program. | Medium | High | Fixed | The patcher installs matching DLLs and refuses mismatched frameworks. Repair option exists for existing copies ([18 — D3DMetal glue mismatch](project-information/18-d3dmetal-glue-mismatch.md)). |
| O3 | **Code signature breakage.** Editing binaries inside a signed `.app` invalidates the bundle seal; macOS kills binaries with exit 137. | Medium | High | Fixed | Re-seal only the outer bundle ad-hoc with `--preserve-metadata=entitlements`. Never strip the seal entirely ([05 — Swapping into CrossOver](project-information/05-swapping-into-crossover.md)). |
| O4 | **Prefix moves / external drives.** Symbolic links to `/` (e.g. `dosdevices/z:`) must not be followed during copies. | Low | Medium | Mitigated | `FolderCopy` copies links as links, never follows them. APFS or Mac OS Extended required; exFAT/FAT/NTFS unsupported ([27 — Prefixes on external drives](project-information/27-prefixes-on-external-drives.md)). |

### Legal and Ethical Risks

| ID | Risk | Likelihood | Impact | Status | Mitigation |
|----|------|------------|--------|--------|------------|
| L1 | **Terms of Service violation.** Running a game in an unsupported configuration may violate its ToS. | Medium | Medium | Documented | The README warns users; the project does not bypass anti-cheat, modify game logic, or circumvent DRM. |
| L2 | **Redistribution restrictions.** CrossOver, GPTK, and game files cannot be bundled or redistributed. | Low | High | Documented | Users must supply their own licensed CrossOver and GPTK downloads. The patcher operates on copies the user already owns. |
| L3 | **Anti-cheat circumvention perception.** The project modifies the Wine environment so ACE runs uninterrupted; it does not disable ACE. | Low | Medium | Documented | Explicitly scoped as compatibility work (same category as Valve's Proton). No in-game advantage, no modified game logic. |

### Risk Matrix

```html
Impact
  ^
Critical |   R1   |   R2   |   R4   |
High     |   T1   |   T2   |   T3   |   O2   |   O3   |
Medium   |   T5   |   O1   |   O4   |   L1   |   L3   |
Low      |   L2   |
  +-------------------------------------------------> Likelihood
    Low        Medium        High
```html

---

## Roadmap

The roadmap originated in [09 — Implementation roadmap](project-information/09-implementation-roadmap.md) and has been updated as milestones completed. It is organized by status.

### Completed Milestones

| Milestone | Description | Evidence |
|-----------|-------------|----------|
| **M0 — Environment inventory** | Documented CrossOver version, Wine base, binary arch, macOS version. | M3, macOS 26.5, CrossOver 26.3 + 27 Preview, x86_64/Rosetta. |
| **M1 — Real failure signature** | Captured the protector exception loop in `EndfieldBase.dll` before ACE loads. | [10 — Milestone 1 results](project-information/10-milestone-1-results.md). |
| **M1b — Launcher path** | Confirmed the same failure through the Gryphline launcher. | Same doc, run `20260714-152928`. |
| **M2 — Free user-space spoofs** | Tested Windows version spoof and `HideWineExports` with no rebuild. | [07 — Rosetta and Windows spoofing](project-information/07-rosetta-and-windows-spoofing.md). |
| **M3 — Linux baseline + patch bisect** | Confirmed dw-proton patches work on Linux; identified minimal set to port. | [02 — dw-proton ACE patches](project-information/02-dwproton-ace-patches.md). |
| **M4 — Toolchain + swap + sign pipeline** | Built unmodified 64-bit Wine, swapped into CrossOver, re-signed, launched trivial apps. | [04 — Building CrossOver Wine](project-information/04-building-crossover-wine.md), [05 — Swapping into CrossOver](project-information/05-swapping-into-crossover.md). |
| **M6 — Port minimal patch subset** | Applied Rosetta signal fixes + dw-proton patches; Endfield reaches login screen. | [13 — The working solution](project-information/13-working-solution.md). |
| **M7 — Graphics + timing tuning** | Documented DXMT + `-force-d3d11` as recommended path; DLSS/MetalFX notes. | [Technical architecture](docs/technical.md), [Graphics & performance](docs/graphics-performance.md). |

### In Progress

| Area | Work | Tracking |
|------|------|----------|
| **ACE-CORE "Tace" watchdog** | The `KeBugCheckEx 0x65636154` watchdog still fires ~1 s after init; gameplay unaffected but kernel component is not running. | [14 — ACE-CORE regression](project-information/14-ace-core-regression.md), §13.9. |
| **ACE on ARM** | Drivers do not start on CrossOver ARM; world-load and adapter crashes fixed, but ACE remains open. | [19 — CrossOver ARM on Wine 11.21](project-information/19-arm-wine-11.21.md). |
| **Signing and notarization** | Scripts and CI steps written; signing checked with Apple Development certificate; notarization untested (needs Developer ID certificate). | [59 — Signing and notarization](project-information/59-signing-and-notarization.md). |
| **Native Mac UI by default** | Wine's own dialogs, menus, controls use Apple components by default; toggles became escape hatches. | [55 — Native Mac UI by default](project-information/55-native-mac-ui-by-default.md). |
| **Main window redesign** | Home view, plain sidebar, floating toolbar; committed but hand checks open. | [57 — Main window redesign](project-information/57-main-window-redesign.md). |

### Planned and Future Work

| Area | Work | Priority | Notes |
|------|------|----------|-------|
| **ACE-CORE watchdog resolution** | Identify what `BBD0`/`BC10` events the driver waits on; implement server-side routing if needed. | High | Cosmetic for gameplay, but kernel component remains non-functional. |
| **Native arm64 CrossOver support** | Evaluate whether the int3 hack can be replaced or whether FineWine standalone (
