# Risks & Roadmap — Project History

> **Last updated:** 2026-10-15
> **Project:** [Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
> **Status:** ✅ Working — Game launches, passes ACE anti-cheat, renders via D3DMetal/DXMT

---

## Table of Contents

1. [Current Status](#current-status)
2. [Risk Register](#risk-register)
3. [Technical Roadmap](#technical-roadmap)
4. [Known Limitations](#known-limitations)
5. [Security & Ethical Considerations](#security--ethical-considerations)
6. [Future Work](#future-work)
7. [Contributing to Risk Mitigation](#contributing-to-risk-mitigation)

---

## Current Status

**Arknights: Endfield** runs on Apple Silicon macOS through a custom-patched CrossOver Wine. The project has achieved:

- ✅ VMProtect/TenProtect "tpshell" protector bypass (Rosetta 2 NOP fix)
- ✅ ACE anti-cheat passes (int3 dispatcher spoof + ntoskrnl backports)
- ✅ Unity engine loads and initializes
- ✅ Graphics via Apple D3DMetal / DXMT
- ✅ Login screen and gameplay
- ⚠️ ACE-CORE kernel drivers bugcheck with `0x65636154` ("Tace") — cosmetic, gameplay unaffected
- ⚠️ Gryphline launcher QtWebEngine crash unresolved (workaround: direct wine path)

**Tested on:** M4 Pro (24 GB, macOS 27.0, CrossOver 26.3), M3 (macOS 26.5), base M4 (16 GB, playable)

---

## Risk Register

### Risk 1: ACE-CORE Kernel Driver Bugcheck (`0x65636154` "Tace")

| Attribute | Detail |
|-----------|--------|
| **Severity** | 🔶 Medium (cosmetic) |
| **Status** | ⚠️ Open |
| **Impact** | Kernel ACE component non-functional; user-mode ACE runs fine; gameplay unaffected |
| **Description** | The new ACE-CORE driver deliberately bugchecks after a ~1s watchdog timeout. This is a kernel↔user handshake that Wine cannot satisfy. |
| **Mitigation** | Game remains playable; user-mode ACE path is separate and unaffected |
| **Documentation** | [14-ace-core-regression.md](project-information/14-ace-core-regression.md) |

**What's been tried:**

| Mechanism | Delivered? | Signals Watchdog? |
|-----------|------------|-------------------|
| Process/thread create notify | ✅ | ❌ |
| ObRegisterCallbacks (in-process) | ✅ | ❌ |
| ObRegisterCallbacks (cross-process) | ✅ (~18k) | ❌ |
| Control device IRP (CREATE + IOCTLs) | ✅ | ❌ |
| User-mode load-image notify + replay | ✅ (~2,960) | ❌ |
| KeSetTimer/DPC, ExNotifyCallback | ACE never calls them | ❌ |

### Risk 2: Gryphline Launcher QtWebEngine Crash

| Attribute | Detail |
|-----------|--------|
| **Severity** | 🔶 Medium |
| **Status** | ⚠️ Open (unresolved) |
| **Impact** | Launcher GUI crashes; game must be started via direct wine path |
| **Description** | Chromium renderer (`QtWebEngineProcess.exe`) dies with `0xe0000008` (OOM). Instrumented Wine syscalls show **no failing call** — this is a Chromium-on-Wine incompatibility. |
| **Workaround** | Start `Launcher.exe` via `wine --bottle` command instead of GUI Start button |
| **Documentation** | [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) |

### Risk 3: Rosetta 2 Removal (macOS 28, ~2027)

| Attribute | Detail |
|-----------|--------|
| **Severity** | 🔴 High (long-term) |
| **Status** | ⚠️ Anticipated |
| **Impact** | x86_64-under-Rosetta build path becomes unavailable |
| **Description** | CodeWeavers states Rosetta 2 will be "largely discontinued with macOS 28 in 2027." The dw-proton int3 hack is `#ifdef __x86_64__` — it only compiles into an x86_64 Wine build. |
| **Mitigation** | CodeWeavers is developing native arm64 CrossOver with FEX; ARM patches being ported |
| **Documentation** | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md), [19-arm-wine-11.21.md](project-information/19-arm-wine-11.21.md) |

### Risk 4: CodeWeavers Proprietary Changes

| Attribute | Detail |
|-----------|--------|
| **Severity** | 🔶 Medium |
| **Status** | ⚠️ Ongoing |
| **Impact** | CrossOver updates may break the module swap process |
| **Description** | The swap relies on specific paths and ABI compatibility with CrossOver 26.3. Future versions may restructure the bundle. |
| **Mitigation** | Build scripts target specific CrossOver versions; Patcher.app can adapt to new versions |
| **Documentation** | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |

### Risk 5: Game Updates Breaking Patches

| Attribute | Detail |
|-----------|--------|
| **Severity** | 🔶 Medium |
| **Status** | ⚠️ Ongoing |
| **Impact** | Game updates may introduce new ACE drivers, changed exception behavior, or renderer changes |
| **Description** | Late-2026 update replaced `ACE-BASE.sys` with `ACE-CORE*.sys`; another update reset renderer to DX12 (white screen) |
| **Mitigation** | Patches are modular; new ACE driver generations have dedicated patch directories (`ace-core/`); renderer setting is user-configurable |
| **Documentation** | [14-ace-core-regression.md](project-information/14-ace-core-regression.md), [troubleshooting.md](troubleshooting.md) |

### Risk 6: Memory Pressure on 16 GB Macs

| Attribute | Detail |
|-----------|--------|
| **Severity** | 🔶 Medium |
| **Status** | ⚠️ Managed |
| **Impact** | Gameplay possible but limited; memory-pressure freeze can occur |
| **Description** | Unified memory means GPU allocations (5-6 GB) compete with system RAM. With other apps open, swap can climb to 6+ GB. |
| **Mitigation** | Close background apps; use DXMT backend (50% less RAM than D3DMetal); cap FPS at 60; lower texture quality |
| **Documentation** | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |

### Risk 7: MacBook Air Thermal Throttling

| Attribute | Detail |
|-----------|--------|
| **Severity** | 🔴 High (for Air users) |
| **Status** | ⚠️ Permanent limitation |
| **Impact** | MacBook Air cannot sustain the workload |
| **Description** | No active cooling; sustained Rosetta translation + Unity render thread causes severe thermal throttling |
| **Mitigation** | Actively cooled Mac required (MacBook Pro, Mac Studio, Mac mini) |
| **Documentation** | [performance.md](performance.md) |

### Risk 8: Legal & ToS

| Attribute | Detail |
|-----------|--------|
| **Severity** | 🔶 Medium |
| **Status** | ⚠️ User responsibility |
| **Impact** | Running game in unsupported config may violate ToS |
| **Description** | This is compatibility work (same category as Proton). No game logic modification, no DRM circumvention. Running in unsupported config is user's choice. |
| **Mitigation** | Clear documentation; LICENSE file; scope/ethics statement in README |
| **Documentation** | [LICENSE](LICENSE), README scope note |

---

## Technical Roadmap

### Phase 1: Core Compatibility (✅ COMPLETE)

| Milestone | Status | Description |
|-----------|--------|-------------|
| Rosetta 2 NOP fix | ✅ | `0F 1F` multi-byte NOP skip in `signal_x86_64.c` |
| Rosetta 2 privileged instruction fix | ✅ | `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` |
| dw-proton anti-cheat port | ✅ | 17 ntoskrnl backports, int3 dispatcher spoof, QPC timing |
| Module swap into CrossOver | ✅ | Surgical replacement of 3 core modules |
| D3DMetal graphics backend | ✅ | DX11 → D3DMetal → Metal rendering |
| ACE-CORE regression fix | ✅ | DriverInit return-address kernel bits fix |
| lsass.exe stub | ✅ | Required by ACE-CORE process list scan |
| MDL/section-view fix | ✅ | Real MmMapLockedPages implementations |

### Phase 2: Polish & Stability (🔄 IN PROGRESS)

| Item | Status | Priority |
|------|--------|----------|
| ACE-CORE "Tace" bugcheck investigation | ⚠️ Open | High |
| Gryphline launcher crash fix | ⚠️ Open | Medium |
| 16 GB Mac optimization | 📋 Planned | Medium |
| CrossOver ARM support | 🔄 Experimental | Low |
| EFMI mod chain support | ✅ Implemented | Low |

### Phase 3: Future Enhancements (📋 PLANNED)

| Item | Description | Priority |
|------|-------------|----------|
| CXPatcher-style overlay | Distributable patch overlay for CrossOver 26.3 | Medium |
| Upstream Rosetta fixes to CodeWeavers | General fixes benefit all protected games | High |
| DXMT DLSS NGX fix | Ship fixed DXMT build with `3Shain/dxmt#235` | Medium |
| GPTK4 integration automation | Streamline GPTK4 installation | Low |
| ARM64 native build | Track CodeWeavers arm64 direction | Low |
| Wine 11.6 heuristic backport | `prefer_native_heuristics` for mod loading | Low |

### Phase 4: Long-term (📋 RESEARCH)

| Item | Description | Priority |
|------|-------------|----------|
| KosmicKrisp Vulkan driver | Replace MoltenVK with conformant Vulkan 1.4 driver | Low |
| Metal 4 backend for DXMT | Future graphics improvement | Low |
| Cross-process rendering | DXMT roadmap item requiring Wine upstream changes | Low |

---

## Known Limitations

### Functional Limitations

1. **Gryphline Launcher GUI:** The launcher's Chromium renderer crashes under Wine. Use the direct `wine` command path.
2. **Direct game launch:** Starting `Endfield.exe` directly (bypassing launcher) is unsupported and may produce a black window.
3. **DX12 renderer:** DirectX 12 does not work under CrossOver 26.3 (`vkd3d` cannot compile DXIL shaders). Always use DirectX 11 or Vulkan.
4. **DLSS on stock DXMT:** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug causing black screen with DLSS. Use TAAU or FSR3, or apply the [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) fix.
5. **MacBook Air:** Not supported due to thermal constraints.
6. **Intel Macs:** Not supported (Apple Silicon only).
7. **32-bit bottles:** Retired in CrossOver 27; Endfield is 64-bit only.

### Performance Limitations

- **CPU-bound:** Rosetta 2 JIT translation + Unity IL2CPP main thread pegs at ~100% of one core
- **Memory:** 8-12 GB RAM usage on DXMT; 16 GB on D3DMetal
- **Thermals:** Expect ~90°C under sustained play on actively cooled machines
- **Shader compilation:** Occasional stutters during first encounter with new effects

### Platform Limitations

- **Rosetta 2 dependency:** Current x86_64 build requires Rosetta 2 (being deprecated in macOS 28)
- **CrossOver version:** Patches target CrossOver 26.3 specifically (Wine 11.0 ABI)
- **macOS version:** Requires macOS 15 (Sequoia) or newer; tested on 26.5 and 27.0

---

## Security & Ethical Considerations

### What This Project Does

- ✅ **Compatibility work** — same category as Valve's Proton on Linux
- ✅ **No game logic modification** — patches adjust the Wine/CrossOver environment, not the game
- ✅ **No DRM circumvention** — anti-cheat is allowed to run uninterrupted
- ✅ **No in-game advantage** — no modified game logic, no cheating

### What This Project Does NOT Do

- ❌ Does not bypass or disable anti-cheat
- ❌ Does not redistribute CrossOver, Wine, Apple's GPTK, or the game
- ❌ Does not modify game binaries or game logic
- ❌ Is not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

### User Responsibility

> ⚠️ **Running the game in an unsupported configuration may violate its Terms of Service.**
> That risk is yours to assume. This project provides compatibility patches as-is.

### Licensing

| Component | License |
|-----------|---------|
| Project tooling, scripts, documentation, patcher UI | GPL-3.0-or-later |
| Wine patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| dw-proton stage2 patches | Retain upstream authors' rights |
| MoltenVK (bundled) | Apache-2.0 |
| CrossOver, GPTK, game | User's own licensed copies |

---

## Future Work

### Immediate (Next Release)

1. **ACE-CORE "Tace" investigation** — Identify what the watchdog waits for; implement wineserver-side routing if needed
2. **Launcher crash deeper analysis** — Investigate Chromium's `0xe0000008` OOM path under Wine
3. **16 GB Mac settings guide** — Document optimal settings for memory-constrained machines
4. **ARM port stabilization** — Continue porting to CrossOver ARM preview builds

### Medium Term

1. **CXPatcher-style overlay** — Package the patched modules as a distributable overlay
2. **Upstream Rosetta fixes** — Submit the two `signal_x86_64.c` fixes to CodeWeavers
3. **DXMT DLSS fix** — Ship a DXMT build with the NGX resource-parameter fix
4. **GPTK4 automation** — Streamline the GPTK4 installation process

### Long Term

1. **KosmicKrisp adoption** — Evaluate Vulkan 1.4 conformant driver as MoltenVK replacement
2. **Metal 4 backend** — DXMT Metal 4 backend for future macOS versions
3. **ARM64 native** — Track and contribute to CodeWeavers' native arm64 direction

---

## Contributing to Risk Mitigation

### Testing

- Test on different Mac models, macOS versions, and CrossOver builds
- Report thermal behavior and performance on various configurations
- Test game updates and report breakage patterns

### Code Contributions

- Fix build/deploy scripts for new CrossOver versions
- Port patches to new Wine base versions
- Improve patcher app UI/UX
- Add testing infrastructure

### Documentation

- Add performance measurements for specific configurations
- Document workarounds for common issues
- Update troubleshooting guides

### Upstream Work

- Report Rosetta 2 signal handling bugs to CodeWeavers (reference Bug 45083)
- Contribute DW-proton patches upstream where appropriate
- Report ACE behavior findings to relevant communities

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [README](../README.md) | Project overview and quick start |
| [installation.md](installation.md) | Full setup guide |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [performance.md](performance.md) | Hardware specs and real-world performance |
| [graphics-performance.md](graphics-performance.md) | Graphics backends and GPTK4 |
| [13-working-solution.md](project-information/13-working-solution.md) | The working solution details |
| [14-ace-core-regression.md](project-information/14-ace-core-regression.md) | ACE-CORE regression analysis |
| [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) | Launcher crash investigation |
| [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md) | Original risk register |
| [09