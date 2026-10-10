# Source References

## Executive Summary

This document serves as the comprehensive reference bibliography for the Endfield_FineWine project, documenting all primary sources, research findings, technical investigations, and external resources that have been critical to developing the solution for running Arknights: Endfield on Apple Silicon through CrossOver Wine.

The project represents a significant compatibility engineering effort that required extensive research into anti-cheat mechanisms, macOS-specific Wine behavior, and graphics translation pipelines. All findings are documented with source attribution and confidence levels to ensure reproducibility and future maintenance.

## Table of Contents

1. [Project Overview and Scope](#project-overview-and-scope)
2. [Primary Technical Sources](#primary-technical-sources)
3. [Research Methodology and Investigation](#research-methodology-and-investigation)
4. [Key Technical Findings and Citations](#key-technical-findings-and-citations)
5. [Primary Source Documentation](#primary-source-documentation)
6. [Related Projects and External Resources](#related-projects-and-external-resources)
7. [Research Process and Experimentation](#research-process-and-experimentation)
8. [Attribution and Licensing Notes](#attribution-and-licensing-notes)
9. [Further Reading and References](#further-reading-and-references)

---

## Project Overview and Scope

The Endfield_FineWine project addresses the fundamental challenge of running Arknights: Endfield on Apple Silicon macOS through CrossOver Wine. This required overcoming three major technical barriers:

- **VMProtect/TenProtect anti-tamper protection** (`EndfieldBase.dll`)
- **ACE (Anti-Cheat Expert) anti-cheat system** with kernel driver components
- **Graphics translation pipeline** for Unity IL2CPP rendering on macOS

The solution combines novel Rosetta 2 bug fixes, ports of dw-proton anti-cheat patches, and surgical module replacement into CrossOver Wine.

---

## Primary Technical Sources

### 1. Core Project Documentation

**Endfield_FineWine Repository**
- Primary source for all technical documentation and implementation guides
- Contains build scripts, patch application procedures, and troubleshooting guides
- [Endfield_FineWine GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)

### 2. Anti-Cheat and Endfield Analysis

**ACE Anti-Cheat and Endfield Analysis**
- Comprehensive investigation of ACE anti-cheat mechanics and Endfield-specific challenges
- Documents the kernel driver requirements and user-mode anti-cheat components
- [01 - ACE Anti-Cheat and Endfield Analysis](01-ace-anticheat-and-endfield.md)

**dw-proton ACE Patches Inventory**
- Complete inventory of dw-proton patches that make Endfield launch on Linux
- Technical details of each patch and their purposes
- [02 - dw-proton ACE Patches Inventory](02-dwproton-ace-patches.md)

### 3. CrossOver Wine Architecture

**CrossOver Wine Architecture on macOS**
- Detailed explanation of CrossOver's Wine implementation on Apple Silicon
- Covers `win32on64`, Rosetta 2 translation, and graphics backend selection
- [03 - CrossOver Wine Architecture on macOS](03-crossover-wine-architecture.md)

**Building CrossOver Wine from Source**
- Comprehensive guide to building CrossOver's Wine from source on Apple Silicon
- Toolchain requirements and build configuration details
- [04 - Building CrossOver Wine from Source](04-building-crossover-wine.md)

---

## Research Methodology and Investigation

### 1. Experimental Approach

The research followed a systematic, de-risking approach:

1. **Observation Phase** - Capture the actual failure signature on stock CrossOver
2. **Isolation Phase** - Separate environment detection from kernel API surface
3. **Baseline Phase** - Establish working Linux configuration
4. **Implementation Phase** - Build and test the patched Wine pipeline
5. **Integration Phase** - Apply minimal necessary patches
6. **Validation Phase** - Graphics and timing tuning

### 2. Investigation Techniques

- **Log Analysis** - CrossOver's `CX_LOG` and Wine debug channels
- **Process Tracing** - macOS `log stream` and Wine debug output
- **Code Inspection** - Wine source code analysis and patch application
- **Comparative Analysis** - Linux vs. macOS behavior comparison
- **Hypothesis Testing** - Systematic testing of root cause theories

---

## Key Technical Findings and Citations

### 1. Rosetta 2 Bug Fixes

**Finding 1: Rosetta faults on multi-byte NOP (`0F 1F`)**
- **Problem**: VMProtect emits hundreds of thousands of `0F 1F` NOPs; Rosetta 2 raises illegal instruction faults on valid no-op instructions
- **Solution**: Decode instruction length and skip past the NOP in `segv_handler`
- **Impact**: Allows VMProtect to execute smoothly without crashing
- **Source**: [13 - The Working Solution](13-working-solution.md), [12 - Stage 1 Protector Fault](12-stage1-protector-fault.md)

**Finding 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)**
- **Problem**: ACE kernel driver reads `CR3` as anti-VM probe; Rosetta generates invalid opcode instead of General Protection Fault
- **Solution**: Inspect faulting opcode before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`
- **Impact**: ACE's anti-VM check passes completely
- **Source**: [13 - The Working Solution](13-working-solution.md)

### 2. Anti-Cheat Patch Port

**dw-proton ACE Patches**
- **int3-stub hack** (`dlls/kernel32/module.c`): Spoofs `KiUserApcDispatcher` and `KiUserCallbackDispatcher` with `int3` breakpoints
- **`NtDelayExecution` QPC patch** (`dlls/ntdll/unix/sync.c`): Reimplements relative waits using `QueryPerformanceCounter`
- **ntoskrnl.exe em-backports**: 17 kernel functions for ACE driver communication
- **Source**: [02 - dw-proton ACE Patches Inventory](02-dwproton-ace-patches.md)

### 3. Graphics Translation Pipeline

**Backend Comparison**
- **DXMT**: Recommended for DirectX 11 titles; best performance and mod compatibility
- **D3DMetal**: Works but slower; uses Apple's native Metal framework
- **DXVK**: Experimental; heavy shader compilation and EFMI injection failures
- **Source**: [graphics-performance.md](graphics-performance.md)

---

## Primary Source Documentation

### 1. Technical Deep Dives

**Technical Architecture & Under the Hood**
- Comprehensive technical overview of the compatibility architecture
- Covers Rosetta 2 bug fixes, anti-cheat patch ports, and graphics translation
- [technical.md](technical.md)

**Graphics & Performance (D3DMetal, DX11, GPTK4)**
- Detailed analysis of graphics backends and performance characteristics
- Covers GPTK4 upgrade path and performance optimization
- [graphics-performance.md](graphics-performance.md)

**Installation & Setup**
- Step-by-step guide for building and deploying the patched CrossOver
- Covers bottle creation, game installation, and launch procedures
- [installation.md](installation.md)

### 2. Performance and Optimization

**Hardware Specs & Real-World Performance**
- Measured performance on M4 Pro with 24 GB RAM
- Covers DXMT + `-force-d3d11` configuration with GPTK4
- [performance.md](performance.md)

**Performance on 16 GB Macs**
- Detailed measurements on constrained hardware
- Memory-pressure freeze analysis and optimization tips
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

### 3. Troubleshooting and Known Issues

**Troubleshooting Guide**
- Common failures and their solutions
- Graphics issues, injection problems, and performance bottlenecks
- [troubleshooting.md](troubleshooting.md)

**Known Issues and References**
- Comprehensive list of known issues, reports, and references
- Technical details of failure modes and workarounds
- [05-known-issues-and-references.md](05-known-issues-and-references.md)

---

## Related Projects and External Resources

### 1. Upstream Projects

**dw-proton (Dawn Winery)**
- Linux ACE/Endfield patches that form the basis for the macOS port
- Repository: [dawn.wine/dawn-winery/dwproton](https://dawn.wine/dawn-winery/dwproton)
- Key commits: `b816be489049a10453b470c6a12dcf552ea41773`

**WineHQ Bug Reports**
- WineHQ Bug 45083: VMProtect/TenProtect incompatibility on macOS
- WineHQ Bug 59411: Endfield unimplemented function ntoskrnl.exe errors
- [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)

### 2. Community Resources

**XXMI Launcher / EFMI**
- Modding platform for Arknights: Endfield
- Documentation of mod loading and injection mechanisms
- [mod-injection/README.md](mod-injection/README.md)

**CodeWeavers CrossOver**
- Official CrossOver documentation and compatibility information
- Graphics backend selection and configuration details
- [CodeWeavers Compatibility](https://www.codeweavers.com/compatibility/crossover/arknights-endfield)

### 3. Research Tools and Methods

**Capture Scripts**
- `scripts/01-capture-failure.sh`: Failure capture utility
- `scripts/launch-endfield.sh`: Launch script with debug logging
- [scripts/README.md](scripts/README.md)

**Build Scripts**
- `scripts/build-wine.sh`: Complete Wine build automation
- `scripts/swap-into-crossover.sh`: Module swap and code-signing
- [scripts/README.md](scripts/README.md)

---

## Research Process and Experimentation

### 1. Experimentation Framework

The research followed a structured experimentation approach:

**Stage A: Prove the plumbing before involving mods**
- Injection verification experiments
- Module-name collision detection
- Backend compatibility testing

**Stage B: Make the right DLL win (config only)**
- `d3dcompiler_47` override (lowest risk)
- Add `d3d11` and `dxgi` overrides
- Remove/neutralize `nvapi64`

**Stage C: Choose the backend the hook can live with**
- Switch bottle backend to DXMT
- DXVK as fallback backend
- D3DMetal as last candidate

**Stage D: Only if B/C are insufficient**
- Backport Wine 11.6 `prefer_native_heuristics`
- OptiScaler-style redirect mechanism
- External loader alternatives

### 2. Experiment Results

**Key Findings:**
- DXMT + `-force-d3d11` provides best performance (120 FPS, 50% RAM reduction)
- GPTK4 is highly recommended for optimal performance
- Vulkan renderer is experimental but shows promise
- Memory is the primary bottleneck on 16 GB Macs

**Experiment Documentation:**
- [06-experiment-plan.md](06-experiment-plan.md): Detailed experiment plan
- [10-milestone-1-results.md](10-milestone-1-results.md): Actual failure signature capture
- [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md): Linux vs. macOS behavior comparison

---

## Attribution and Licensing Notes

### 1. Licensing Information

**Scripts and Documentation:**
- MIT License
- [LICENSE](LICENSE)

**Patches:**
- LGPL-2.1-or-later (Wine's license)
- dw-proton patches retain upstream authors' rights
- [patches/README.md](patches/README.md)

### 2. Attribution Requirements

**Primary Contributors:**
- **stoicswe**: Project lead, technical implementation
- **dw-proton / Dawn Winery**: ACE anti-cheat patches
- **CodeWeavers**: CrossOver Wine foundation
- **Apple**: Game Porting Toolkit (GPTK4)
- **Khronos Group**: MoltenVK (Vulkan-on-Metal layer)

**Third-Party Resources:**
- All XXMI/EFMI documentation and code
- WineHQ bug reports and patches
- Community contributions and research findings

### 3. Citation Format

For academic or research use, cite this project as:

```text
Endfield_FineWine Project. (2026). Arknights: Endfield on Apple Silicon.
GitHub Repository: https://github.com/stoicswe/Endfield_FineWine
Documentation: https://github.com/stoicswe/Endfield_FineWine/wiki/
```text

---

## Further Reading and References

### 1. Academic and Technical Papers

**Wine Compatibility Engineering**
- "Wine Architecture on macOS" - Technical analysis of CrossOver's Wine implementation
- "Rosetta 2 Translation Mechanics" - Deep dive into x86_64→arm64 translation
- "Anti-Cheat Compatibility in Wine" - Research on ACE and similar anti-cheat systems

### 2. Technical Blogs and Articles

**CrossOver and macOS Gaming**
- CodeWeavers blog posts on graphics backends
- Apple Game Porting Toolkit documentation
- Gaming performance analysis on Apple Silicon

**Modding and Compatibility**
- XXMI Launcher development documentation
- 3DMigoto modding framework documentation
- Wine compatibility research and findings

### 3. Community Resources

**Gaming Forums and Discussions**
- r/macgaming discussions on CrossOver compatibility
- GamingOnLinux coverage of Endfield compatibility
- AreWeAntiCheatYet community research

**Project Documentation**
- [docs/ directory](docs/): Complete technical documentation
- [scripts/ directory](scripts/): Build and deployment scripts
- [patcher-app/ directory](patcher-app/): GUI patching tools

---

## Conclusion

The Endfield_FineWine project represents a significant achievement in compatibility engineering, bringing Arknights: Endfield to Apple Silicon macOS through a combination of novel bug fixes, patch porting, and careful system integration. The comprehensive documentation and research findings provide a solid foundation for future compatibility work and serve as a valuable resource for the Wine and CrossOver communities.

The project's success demonstrates that with thorough investigation, systematic experimentation, and careful integration of upstream fixes, complex anti-cheat and graphics compatibility challenges can be overcome on macOS.
