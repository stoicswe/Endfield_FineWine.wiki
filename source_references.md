# Source References

This page consolidates the primary sources, research documents, and technical references that underpin the Endfield_FineWine project. It serves as a central index for understanding how the compatibility layer was built, what external projects it depends on, and where to find deeper technical details.

## Project Overview

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project addresses three core challenges:

1. **VMProtect/TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) anti-cheat system** (`ACE-BASE.sys`, `ACE-Base64.dll`)
3. **Graphics translation pipeline** (DirectX 11/Vulkan → Metal)

For a complete technical breakdown, see [technical.md](technical.md).

## Core Documentation

### User Guides

| Document | Description |
|----------|-------------|
| [installation.md](installation.md) | Full installation guide: requirements, building, deploying, bottle creation, and running the game. |
| [graphics-performance.md](graphics-performance.md) | Graphics backend selection, GPTK4 integration, and performance optimization. |
| [troubleshooting.md](troubleshooting.md) | Common issues and their solutions. |
| [performance.md](performance.md) | Hardware specs and real-world performance measurements. |

### Technical Deep Dives

| Document | Description |
|----------|-------------|
| [technical.md](technical.md) | Complete technical architecture: Rosetta 2 fixes, anti-cheat port, module swap, and graphics pipeline. |
| [13-working-solution.md](project-information/13-working-solution.md) | The complete working solution with patch set and deployment details. |
| [14-ace-core-regression.md](project-information/14-ace-core-regression.md) | Analysis of the ACE-CORE driver regression and its fix. |
| [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) | Investigation of the Gryphline launcher's Chromium renderer crash. |

### Research Phase Documents

| Document | Description |
|----------|-------------|
| [00-EXECUTIVE-SUMMARY.md](project-information/00-EXECUTIVE-SUMMARY.md) | Pre-work summary of the problem and go/no-go framework. |
| [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) | ACE anti-cheat internals and Endfield's implementation. |
| [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) | Detailed inventory of dw-proton's ACE patches. |
| [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) | CrossOver's Wine architecture on macOS. |
| [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) | Building CrossOver's Wine from source. |
| [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) | Deploying custom Wine into CrossOver.app. |
| [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) | Graphics backends and GPTK integration. |
| [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection and OS spoofing techniques. |
| [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md) | Risk assessment and open questions. |
| [09-implementation-roadmap.md](project-information/09-implementation-roadmap.md) | Implementation roadmap and milestones. |
| [10-milestone-1-results.md](project-information/10-milestone-1-results.md) | Results from the initial failure capture. |
| [11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) | Comparison of Linux and macOS failure modes. |
| [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) | Investigation of the stage-1 protector fault. |

## External Dependencies

### dw-proton (Dawn Winery)

The Linux ACE/Endfield patches that form the basis for stage 2 of this project.

- **Repository**: [dawn.wine/dawn-winery/dwproton](https://dawn.wine/dawn-winery/dwproton) (Anubis-walled)
- **GitHub Mirror**: [dawn-winery/dwproton-mirror](https://github.com/dawn-winery/dwproton-mirror)
- **Wine Fork**: [dawn-winery/wine-dwproton](https://dawn.wine/dawn-winery/wine-dwproton) (branch: `base`)
- **Wine Fork Proxy**: [NelloKudo/wine-dwproton](https://github.com/NelloKudo/wine-dwproton)
- **Fix Commit**: `b816be489049a10453b470c6a12dcf552ea41773`

Key patches ported:
- `dlls/kernel32/module.c` — int3 stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`
- `dlls/ntdll/unix/sync.c` — `NtDelayExecution` via QPC timing
- `dlls/ntoskrnl.exe/` — 17 backported kernel functions

### CrossOver (CodeWeavers)

- **Website**: [codeweavers.com/crossover](https://www.codeweavers.com/crossover)
- **Source**: [codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source)
- **Git Mirror**: [tbodt/crossover-wine](https://github.com/tbodt/crossover-wine)
- **Build Fork**: [Gcenx/winecx](https://github.com/Gcenx/winecx) (branch: `crossover-wine`)

### Wine

- **Main Repository**: [winehq.org](https://www.winehq.org/)
- **GitHub Mirror**: [wine-mirror/wine](https://github.com/wine-mirror/wine)
- **WineHQ Bug 45083**: [VMProtect/TenProtect on macOS](https://bugs.winehq.org/show_bug.cgi?id=45083)
- **WineHQ Bug 59411**: [Endfield ntoskrnl issues](https://bugs.winehq.org/show_bug.cgi?id=59411)

### Apple Game Porting Toolkit (GPTK)

- **Developer Page**: [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- **D3DMetal**: DirectX 11/12 → Metal translation layer
- **GPTK4**: Latest version with Metal 4 support

### MoltenVK

- **Repository**: [KhronosGroup/MoltenVK](https://github.com/KhronosGroup/MoltenVK)
- **License**: Apache-2.0
- **Vulkan → Metal translation layer**

### DXMT

- **Repository**: [3Shain/dxmt](https://github.com/3Shain/dxmt)
- **Description**: DirectX 11 → Metal translation layer
- **NGX Fix**: [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)

## Mod Injection Research

For information about XXMI Launcher / EFMI mod loading compatibility:

- [mod-injection/README.md](mod-injection/README.md)
- [mod-injection/01-xxmi-efmi-mod-loading.md](mod-injection/01-xxmi-efmi-mod-loading.md)
- [mod-injection/02-wine-dll-loading-and-mod-dlls.md](mod-injection/02-wine-dll-loading-and-mod-dlls.md)
- [mod-injection/03-crossover-backend-landscape.md](mod-injection/03-crossover-backend-landscape.md)
- [mod-injection/04-dwproton-and-related-patches.md](mod-injection/04-dwproton-and-related-patches.md)
- [mod-injection/05-known-issues-and-references.md](mod-injection/05-known-issues-and-references.md)
- [mod-injection/06-experiment-plan.md](mod-injection/06-experiment-plan.md)
- [mod-injection/07-load-ordering-and-chaining.md](mod-injection/07-load-ordering-and-chaining.md)
- [mod-injection/08-patcher-integration-plan.md](mod-injection/08-patcher-integration-plan.md)

## Key Technical References

### Rosetta 2 Bug Fixes

Two novel fixes in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Multi-byte NOP fault**: Rosetta 2 raises illegal-instruction faults on `0F 1F` NOPs. Fixed by decoding and skipping the instruction.
2. **Privileged instruction misclassification**: `mov rbx, cr3` generates an invalid-opcode fault instead of `#GP` under Rosetta. Fixed by checking `is_privileged_instr()` and delivering `EXCEPTION_PRIV_INSTRUCTION`.

### Anti-Cheat Port

The dw-proton anti-cheat patches were ported to CrossOver's Wine 11.0:

- **17 `ntoskrnl.exe` backports**: Kernel functions ACE's driver requires
- **`KiUser*Dispatcher` int3 spoof**: Defeats tpshell's dispatcher hook detection
- **`NtDelayExecution` QPC timing**: High-resolution timing for ACE's checks

### Module Swap Architecture

Only 3 Wine modules are swapped into CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Graphics Translation

- **DXMT** (`-force-d3d11`): DirectX 11 → Metal, recommended for best performance
- **D3DMetal**: DirectX 11/12 → Metal via GPTK
- **DXVK**: DirectX 10/11 → Vulkan → MoltenVK → Metal

## License and Credits

- **Scripts and documentation**: [MIT](LICENSE)
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights

### Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)**: Linux ACE/Endfield patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)**: Wine foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)**: D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)**: Vulkan-on-Metal layer

## Getting Help

- **Issues**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Releases**: [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Contributing**: [CONTRIBUTING.md](CONTRIBUTING.md)

## Related Documentation

- [README](../README.md) — Project overview and quick start
- [patches/README.md](../patches/README.md) — Patch inventory and licensing
- [scripts/README.md](../scripts/README.md) — Build and deployment scripts
- [patcher-app/README.md](../patcher-app/README.md) — FineWine Patcher.app GUI