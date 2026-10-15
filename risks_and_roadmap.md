# Risks & Roadmap

> **Project History** — The risks, roadmap, and ethical considerations behind the Endfield_FineWine project. This page documents both the known risks of running the patches and the journey the project has taken to get Arknights: Endfield running on Apple Silicon.

---

## ⚠️ Risk Assessment

### Anti-Cheat & Terms of Service

The patches provided for CrossOver are **provided as-is**. While the patches do allow the Endfield anti-cheat to operate on macOS as it does on Windows, **it is your choice to use this tool and you therefore take on the risks associated with that.**

| Risk | Severity | Mitigation |
|---|---|---|
| **Terms of Service violation** | High | Running the game in an unsupported configuration may violate Gryphline/Tencent's Terms of Service. The project does **not** bypass anticheat — it adjusts the CrossOver environment to allow Endfield's anticheat services to run uninterrupted. |
| **Account action** | Medium | The patches do not provide any in-game advantage, modify game logic, or circumvent DRM. They are compatibility work in the same category as Valve's Proton on Linux. |
| **Anti-cheat detection** | Low | The patches make ACE (Anti-Cheat Expert) run as it would on Windows. They do not hide or disable it. |

> **Scope & ethics:** This is compatibility work — the same category as Valve's Proton on Linux. No in-game advantage, no modified game logic, no DRM circumvention. You must own a licensed copy of the game. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### Hardware Risks

| Risk | Details |
|---|---|
| **MacBook Air is OFF-LIMITS** | No active cooling. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling into heavy stuttering, freezes, and stalls very quickly. |
| **Thermal expectations** | Expect ~90 °C thermals on actively cooled machines. This is normal — Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling. |
| **Memory pressure** | Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU. 16 GB machines are playable but memory-constrained. |
| **Swap pressure** | Even an M4 Pro experiences significant swap pressure under sustained play. **Quit background applications** (browsers, Discord, heavy apps) before launching. |

### Build & Deployment Risks

| Risk | Details |
|---|---|
| **CrossOver version dependency** | The swapped modules must match the build's Wine 11.0 ABI. CrossOver **26.3** specifically is required. |
| **Code-signing** | A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed. Always re-seal after modifications. |
| **Rosetta 2 required** | The patched Wine is x86_64 and runs under Rosetta 2. Apple Silicon only — Intel Macs are not supported. |
| **macOS version** | Requires macOS 15 (Sequoia) or newer. Tested on 27.0 and 26.5. |

---

## 🛣️ Project Roadmap

### Phase 1: Research & Diagnosis (Completed)

| Milestone | Outcome |
|---|---|
| **M0 — Environment inventory** | Identified CrossOver 26.3 / Wine 11.0, x86_64 under Rosetta 2, Apple Silicon. |
| **M1 — Capture the real failure signature** | Discovered the failure is a protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll` — not a kernel-driver wall and not a missing `ntoskrnl` function. |
| **M1b — Launcher path** | Confirmed the identical failure through the Gryphline launcher path. |
| **M2 — Free user-space spoofs** | Applied Windows 11 version spoof; `HideWineExports` tested. |
| **M3 — Linux baseline + patch bisect** | Confirmed dw-proton patches are necessary-but-not-sufficient. Identified the minimal load-bearing patch subset. |
| **M4 — Toolchain + swap + sign pipeline proof** | Built and validated the entire build → swap → sign → load pipeline. |

### Phase 2: Implementation (Completed)

| Milestone | Outcome |
|---|---|
| **Stage 1 — Protector fault fix** | ✅ **SOLVED.** Discovered two novel Rosetta 2 bug fixes: `0F 1F` NOP-skip and privileged-instruction (`mov cr3`) → `EXCEPTION_PRIV_INSTRUCTION`. |
| **Stage 2 — dw-proton ACE port** | ✅ Ported 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. |
| **Stage 3 — Graphics translation** | ✅ DXMT (`-force-d3d11`) is the recommended path. GPTK4/D3DMetal upgrade optional. |
| **Stage 4 — Surgical module swap** | ✅ Only 3 Wine modules swapped (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) plus GPTK4 D3DMetal libraries. |
| **Stage 5 — ACE-CORE regression** | ✅ Fixed the late-2026 `ACE-CORE*.sys` driver regression with `DriverInit` return-address kernel-bit spoof and `lsass.exe` stub. |

### Phase 3: Current State & Known Issues

| Issue | Status |
|---|---|
| **Gryphline launcher crash** | ⚠️ **UNRESOLVED.** The Chromium renderer (`QtWebEngineProcess.exe`) crashes under Wine (`0xe0000008`). Workaround: use `scripts/launch-endfield.sh` to start the game directly. |
| **ACE-CORE "Tace" bug check** | Cosmetic — the kernel component is non-functional but the user-mode ACE path keeps the game fully playable. |
| **Vulkan renderer** | Experimental — works with MoltenVK 1.4.2+ but has known issues with GPU hangs and pipeline cache staleness. |
| **Mod support (EFMI/XXMI)** | Research complete — integration plan documented but not yet implemented. |

### Phase 4: Future Roadmap

| Priority | Item | Notes |
|---|---|---|
| **High** | Upstream the two Rosetta signal fixes to CodeWeavers | General CrossOver-on-Apple-Silicon bugs affecting all VMProtect/TenProtect titles |
| **High** | Distributable CXPatcher-style overlay | Bundle the patched modules so others can apply it to their own CrossOver 26.3 |
| **Medium** | EFMI mod-chain integration | Wire the `[System] proxy_d3d11` chain fix into the patcher tools |
| **Medium** | `PsGetProcessExitStatus` em-backport stub | Silence the one residual ACE-thread abort |
| **Low** | Test on more chips/macOS versions | M1, M2, M3, M4 variants; different macOS point releases |
| **Low** | Launcher crash resolution | Deep-dive into Chromium's OOM behavior under Wine |

---

## 🔬 Technical Risks & Unknowns

### Architecture Risks

| Risk | Status |
|---|---|
| **Native arm64 CrossOver direction** | The int3 hack is `#ifdef __x86_64__` — it only compiles into an x86_64 build. CrossOver is moving toward native arm64 (dropping Rosetta ahead of ~macOS 28). Pin to an x86_64 CrossOver base for now. |
| **`win32on64` build toolchain** | Requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` Homebrew bottle is reported unavailable. May need to compile bundled clang/LLVM from the CrossOver source tarball. |
| **Rosetta 2 timing/sync mismatch** | ACE is explicitly timing-sensitive. The QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge. |
| **macOS code-signing / hardened runtime** | Swapped or re-signed Wine binaries must load on current macOS. Ad-hoc re-signing of the outer bundle works; stripping alone fails if the copy carries a `com.apple.provenance` xattr. |

### Unknowns

| Question | Status |
|---|---|
| Which environment checks ACE actually runs on macOS | No primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\Software\Wine` / `wine_get_*` are read by Endfield's ACE. |
| Whether the `KiUser*Dispatcher` int3 spoof is strictly required | Undocumented — may be belt-and-suspenders rather than essential. |
| The exact Wine base version CrossOver 26.3 forks from | Needed to reason about patch rebasing difficulty. |
| Whether a full Wine-tree swap preserves the `/lib64/apple_gpt` D3DMetal integration | Unverified — you may need to swap Wine but keep the `apple_gpt` payload. |

> Full risk register and contradictions between sources: see [`08-risks-unknowns-open-questions.md`](project-information/08-risks-unknowns-open-questions.md)

---

## ⚖️ License

| Component | License |
|---|---|
| **Scripts (`scripts/`) and documentation (`docs/`, README)** | [MIT](LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them |
| **`stage2-dwproton/` patches** | Originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights |
| **Built artifacts** | Bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [`patcher-app/README.md`](patcher-app/README.md) for the corresponding-source offer |

This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Get CrossOver, GPTK, and the game from their own sources, under their own licenses.

---

## 📊 Project History Timeline

| Date | Event |
|---|---|
| **2026-07-14** | First capture of the real failure signature on stock CrossOver (M3, macOS 26.5). Discovered the protector exception-dispatch loop. |
| **2026-07-14** | Discovery of the two Rosetta 2 bug fixes (`0F 1F` NOP-skip + privileged-instruction classification). |
| **2026-07-15** | Game reaches login screen for the first time. DX11 renderer requirement identified. |
| **2026-07-16** | Fixed the `ntdll.so` rpath → `cxcompatdb.so` → D3DMetal regression. |
| **2026-09-21** | EFMI mod-chain integration plan implemented (`[System] proxy_d3d11` support in patcher tools). |
| **2026-09-23** | Verified working on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3) — 120 FPS on Max settings. |
| **2026-10-15** | Fixed the `ACE-CORE*.sys` regression (`0x65636157` bug check). Game launches and is playable. |
| **2026-10-15** | MDL/section-view fix ported — resolves the NULL deref and section-view write fault. |
| **2026-10-15** | Cross-process Ob callbacks, load-image notifications, and all deliverable kernel callback families exhausted — `"Tace"` remains cosmetic. |

---

## 🔗 Related Documentation

| Doc | What it covers |
|---|---|
| [`00-EXECUTIVE-SUMMARY.md`](project-information/00-EXECUTIVE-SUMMARY.md) | The pre-work summary: the blocker, the Linux fix, the macOS obstacles, the go/no-go framework. |
| [`08-risks-unknowns-open-questions.md`](project-information/08-risks-unknowns-open-questions.md) | The ranked risk register and the contradictions between sources. |
| [`09-implementation-roadmap.md`](project-information/09-implementation-roadmap.md) | The ordered, de-risking milestone plan with concrete commands. |
| [`13-working-solution.md`](project-information/13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned. |
| [`14-ace-core-regression.md`](project-information/14-ace-core-regression.md) | The `ACE-CORE` regression analysis, prior art, and the downstream fix to port. |
| [`troubleshooting.md`](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …). |

---

## 📝 Change Log

| Date | Change |
|---|---|
| 2026-10-15 | ACE-CORE regression fixed; MDL/section-view fix ported; `"Tace"` bug check documented as cosmetic. |
| 2026-09-23 | Project marked as working on M4 Pro / macOS 27.0. |
| 2026-09-21 | EFMI mod-chain integration plan implemented. |
| 2026-07-16 | `ntdll.so` rpath regression fixed. |
| 2026-07-15 | Game reaches login screen for the first time. |
| 2026-07-14 | Two Rosetta 2 bug fixes discovered; real failure signature captured. |