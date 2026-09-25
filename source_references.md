# Source References

This document contains the technical references, source code links, and research materials that form the foundation of the Endfield_FineWine project. All references are organized by category for easy navigation.

## Core Project References

### Primary Repository
- **Endfield_FineWine GitHub Repository**
  - Main repository: `https://github.com/stoicswe/Endfield_FineWine`
  - Releases page: `https://github.com/stoicswe/Endfield_FineWine/releases`
  - Actions workflows: `https://github.com/stoicswe/Endfield_FineWine/actions`

### Build Scripts and Tools
- **Build Scripts (`scripts/`)**
  - `scripts/build-wine.sh` - Main Wine build script
  - `scripts/swap-into-crossover.sh` - Deploy patched Wine into CrossOver
  - `scripts/create-bottle.sh` - Create CrossOver bottle for Endfield
  - `scripts/launch-endfield.sh` - Launch script with DirectX 11 support
  - `scripts/01-capture-failure.sh` - Debug logging and failure capture

- **Patcher Application**
  - `patcher-app/README.md` - FineWine Patcher.app GUI documentation

### Documentation Structure
- **Main Documentation Index**: `README.md`
- **Installation Guide**: `docs/installation.md`
- **Graphics Performance**: `docs/graphics-performance.md`
- **Troubleshooting**: `docs/troubleshooting.md`
- **Technical Architecture**: `docs/technical.md`
- **Performance on 16GB Macs**: `docs/14-performance-on-16gb-macs.md`

## Wine and CrossOver References

### CrossOver
- **CodeWeavers CrossOver**: `https://www.codeweavers.com/crossover`
- **CrossOver Compatibility List**: `https://www.codeweavers.com/compatibility/crossover/arknights-endfield`
- **CrossOver Advanced Settings**: `https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26`
- **CrossOver Source Tarballs**: `https://media.codeweavers.com/pub/crossover/source/`

### Wine
- **WineHQ**: `https://www.winehq.org/`
- **Wine Mirror**: `https://github.com/tbodt/crossover-wine`
- **Gcenx/winecx**: `https://github.com/Gcenx/winecx`
- **Gcenx/wine-on-mac**: `https://github.com/Gcenx/wine-on-mac`

## dw-proton and ACE Anti-Cheat References

### dw-proton (Dawn Winery)
- **dw-proton Mirror**: `https://github.com/dawn-winery/dwproton-mirror`
- **dw-proton Wine Fork**: `https://github.com/dawn-winery/wine-dwproton`
- **Historical dw-proton**: `https://github.com/TomerGamerTV/dwproton`
- **dw-proton Fix Commit**: `b816be489049a10453b470c6a12dcf552ea41773`

### ACE Anti-Cheat
- **ACE (Anti-Cheat Expert)**: `https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert`
- **AreWeAntiCheatYet Issue #1905**: `https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905`
- **CVE-2024-22830 (ACE-BASE.sys)**: `https://nvd.nist.gov/vuln/detail/CVE-2024-22830`
- **GE-Proton Issue #433**: `https://github.com/GloriousEggroll/proton-ge-custom/issues/433`

### WineHQ Bug Reports
- **Bug 45083 (VMProtect on macOS)**: `https://bugs.winehq.org/show_bug.cgi?id=45083`
- **Bug 59411 (Endfield ntoskrnl abort)**: `https://bugs.winehq.org/show_bug.cgi?id=59411`

## dw-proton Patch Inventory

### Patch Files
- **Stage 1 (macOS Rosetta fixes)**: `patches/stage1-macos/`
  - `signal_x86_64.c` - Rosetta NOP and privileged instruction fixes
- **Stage 2 (dw-proton ACE patches)**: `patches/stage2-dwproton/`
  - `kernel32/module.c` - int3 dispatcher spoof
  - `ntdll/unix/sync.c` - NtDelayExecution QPC timing
  - `ntoskrnl.exe/` - 17 kernel backports

### Patch Documentation
- **Patches README**: `patches/README.md`
- **dw-proton ACE Patches**: `docs/02-dwproton-ace-patches.md`

## Graphics and Gaming Toolkit References

### Apple Game Porting Toolkit (GPTK)
- **Apple GPTK Documentation**: `https://developer.apple.com/games/game-porting-toolkit/`
- **AppleGamingWiki GPTK**: `https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit`
- **GPTK4 Coverage**: `https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders`

### MoltenVK
- **KhronosGroup MoltenVK**: `https://github.com/KhronosGroup/MoltenVK`

### DXMT
- **DXMT (3Shain/dxmt)**: `https://github.com/3Shain/dxmt`

### DXVK
- **DXVK**: `https://github.com/dxvk/dxvk`

## Rosetta 2 and macOS-Specific References

### Rosetta 2 Documentation
- **Apple Rosetta Translation Environment**: `https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment`
- **Rosetta AVX SIGILL Issues**: `https://medium.com/macoclock/m1-rosetta-2-limitation-illegal-hardware-instruction-a3b48fae02e`

### Wine on macOS
- **Gcenx/wine-on-mac**: `https://github.com/Gcenx/wine-on-mac`
- **CrossOver Architecture**: `https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder`

## Build Toolchain References

### Homebrew and Dependencies
- **Homebrew**: `https://brew.sh`
- **cx-llvm**: `https://github.com/Gcenx/wine-on-mac/blob/master/Formula/cx-llvm.rb`

### Build Scripts
- **build-wine.sh**: `scripts/build-wine.sh`
- **CXPatcher**: `https://github.com/italomandara/CXPatcher`
- **Procyon**: `https://github.com/italomandara/Procyon`

## Performance and Optimization References

### Performance Documentation
- **Hardware Specs & Performance**: `docs/performance.md`
- **16 GB Mac Performance**: `docs/14-performance-on-16gb-macs.md`

### Unity and Engine References
- **Unity 2021.3.34f5**: Engine version used by Endfield
- **IL2CPP**: Unity scripting backend

## Community and Research References

### Research Documentation
- **Stage 1 Protector Fault**: `docs/12-stage1-protector-fault.md`
- **Linux vs macOS Comparison**: `docs/11-linux-vs-macos-comparison.md`
- **Milestone 1 Results**: `docs/10-milestone-1-results.md`
- **Implementation Roadmap**: `docs/09-implementation-roadmap.md`
- **Risks and Unknowns**: `docs/08-risks-unknowns-open-questions.md`

### Community Resources
- **PCGamingWiki**: `https://www.pcgamingwiki.com/wiki/Arknights:_Endfield`
- **SteamDB**: Anti-cheat detection rules
- **AreWeAntiCheatYet**: `https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet`

## Code Signing and macOS References

### Code Signing
- **CodeSigning.guide**: macOS code signing documentation
- **Apple Developer Documentation**: `https://developer.apple.com/documentation`

### SIP and Security
- **System Integrity Protection**: `https://support.apple.com/en-us/102149`
- **Hardened Runtime**: macOS security entitlements

## Technical Implementation References

### Wine Source Code
- **Wine 11.0 Source**: CrossOver 26.3 base
- **Wine Staging**: `https://github.com/wine-staging/wine-staging`
- **Wine Patches**: `https://github.com/wine-mirror/wine`

### CrossOver-Specific
- **CrossOver 27 What's In/Out**: `https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27`
- **CrossOver 26 Advanced Settings**: `https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26`

## License and Legal References

### Licensing
- **MIT License**: `LICENSE` (scripts and documentation)
- **LGPL-2.1**: Wine patches (`patches/` directory)
- **Apache-2.0**: MoltenVK (`patches/` directory)

### Legal
- **Gryphline/Hypergryph**: Game publisher
- **Tencent**: ACE anti-cheat developer
- **CodeWeavers**: CrossOver developer

## Additional Resources

### Development Tools
- **Xcode Command Line Tools**: `xcode-select --install`
- **Git**: Version control for patches and scripts
- **CMake/Meson**: Build system dependencies

### Testing and Debugging
- **WINEDEBUG**: Wine debugging environment variable
- **CrossOver Debug Logging**: `CX_LOG` environment variable
- **macOS Console**: System log viewer for debugging

## Contact and Support

### Project Support
- **GitHub Issues**: `https://github.com/stoicswe/Endfield_FineWine/issues`
- **Community**: Project Discord/Forum (if available)
- **Documentation**: Wiki generated from these markdown files

---

## Quick Reference Links

| Category | Key Link | Purpose |
|----------|----------|---------|
| **Build** | `scripts/build-wine.sh` | Build patched Wine |
| **Deploy** | `scripts/swap-into-crossover.sh` | Deploy to CrossOver |
| **Game** | `scripts/launch-endfield.sh` | Launch with DX11 |
| **Docs** | `docs/installation.md` | Installation guide |
| **Graphics** | `docs/graphics-performance.md` | Graphics configuration |
| **Debug** | `scripts/01-capture-failure.sh` | Debug logging |
| **Issues** | `docs/troubleshooting.md` | Common problems |

This comprehensive reference collection provides all the technical sources, documentation, and research materials needed to understand, build, and maintain the Endfield_FineWine project. Each reference is linked to its primary source for verification and further exploration.