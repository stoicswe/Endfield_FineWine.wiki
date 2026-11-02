# Risks and Roadmap

## Overview

This document outlines the critical risks, unknowns, and implementation roadmap for the Endfield_FineWine project. It serves as a strategic guide for developers and contributors, helping them understand the project's challenges, priorities, and future direction.

## Current Project Status

**✅ Working** - Arknights: Endfield runs on Apple Silicon macOS under custom-patched CrossOver Wine, past VMProtect/TenProtect protector, past ACE anti-cheat, rendering through Apple's D3DMetal to the login screen and gameplay.

---

## Critical Risks

### Risk #1: ACE Runs a macOS Check No User-Space Wine Patch Can Satisfy

**Status:** ⚠️ **MONITORING** - Downgraded after milestone 1 findings

**Description:** The ACE anti-cheat may perform macOS-specific checks that cannot be satisfied through Wine patches alone, potentially causing the game to force-quit.

**Evidence:**
- CodeWeavers observed ACE force-quitting Endfield on CrossOver 25.1.1 after one launcher frame
- The actual failure captured on M3/CrossOver 26/27 is an exception-dispatch loop in `EndfieldBase.dll` (tpshell), not a categorical ACE force-quit

**Mitigation:**
- ✅ **Milestone 1 findings:** The blocker is a user-space-fixable exception-dispatch loop in the VMProtect/TenProtect protector
- ✅ **Implemented:** Two novel Rosetta 2 signal handling fixes in `dlls/ntdll/unix/signal_x86_64.c`
- ✅ **Verified:** The protector runs and ACE loads successfully

**Monitoring Required:**
- Continue testing on newer macOS versions
- Monitor for new ACE driver versions that may introduce additional checks

### Risk #2: Linux Fixes Don't Port to CrossOver's Wine

**Status:** ⚠️ **MONITORING** - Requires careful validation

**Description:** The dw-proton patches that work on Linux may not apply cleanly to CrossOver's Wine fork due to architectural differences.

**Evidence:**
- The int3 hack is `#ifdef __x86_64__` - only compiles in x86_64 Wine builds
- CrossOver's `win32on64` scheme differs from standard Wine WoW64
- Future native arm64 CrossOver builds would exclude the int3 hack entirely

**Mitigation:**
- ✅ **DIY build path:** Produces x86_64 Wine under Rosetta 2 - exactly where the int3 hack compiles
- ✅ **Current strategy:** Target x86_64 CrossOver base for compatibility
- ⚠️ **Future concern:** Native arm64 CrossOver direction may require re-engineering

### Risk #3: Build Toolchain Unavailability

**Status:** ✅ **RESOLVED** - Multiple paths available

**Description:** Building CrossOver's Wine requires CodeWeavers' patched clang/LLVM, which may not be available.

**Evidence:**
- `gcenx/wine/cx-llvm` Homebrew bottle reported unavailable (GabLeRoux issue #51)
- CrossOver 26.3 source tarball doesn't bundle clang/LLVM

**Mitigation:**
- ✅ **DIY path:** Build 64-bit-only Wine with standard toolchain (Homebrew clang + mingw-w64)
- ✅ **Alternative:** Use system clang with `-Wno-...` flags to suppress warnings
- ✅ **Verified:** The build works on Apple M3 with standard toolchain

### Risk #4: Rosetta 2 Timing / Sync Mismatch

**Status:** ⚠️ **MONITORING** - Requires validation

**Description:** ACE is timing-sensitive; the QPC busy-wait reimplementation may behave differently under Rosetta 2 translation.

**Evidence:**
- The `NtDelayExecution` QPC patch was validated on Linux x86_64
- Rosetta 2 translation could perturb timing enough to trigger ACE failures

**Mitigation:**
- ✅ **Implemented:** QPC timing patch in `dlls/ntdll/unix/sync.c`
- ⚠️ **Requires testing:** Validate timing stability under Rosetta 2 with MSync

### Risk #5: macOS Code-Signing / Hardened Runtime

**Status:** ✅ **RESOLVED** - Verified approach works

**Description:** Modified CrossOver bundles may fail library validation on macOS.

**Evidence:**
- Editing binaries inside a signed `.app` invalidates the bundle seal
- Library validation blocks unsigned swapped libs

**Mitigation:**
- ✅ **Verified approach:** Re-sign outer bundle ad-hoc with `--preserve-metadata=entitlements`
- ✅ **Tested:** The patched app verifies successfully on macOS 27.0

---

## Implementation Roadmap

### Phase 1: Foundation (✅ COMPLETE)

**Milestones:**
- **M0:** Environment inventory - Established exact configuration (Apple M3, macOS 26.5, CrossOver 26.3)
- **M1:** Capture real failure signature - Identified VMProtect exception-dispatch loop
- **M2:** Free user-space spoofs - Tested winecfg version spoofing and HideWineExports
- **M3:** Linux baseline + patch bisect - Confirmed dw-proton patches are necessary
- **M4:** Toolchain + swap + sign pipeline proof - Validated build/swap/sign process

**Deliverables:**
- Custom x86_64 Wine build with Rosetta 2 fixes
- Patched CrossOver app with anti-cheat modules
- Working bottle configuration

### Phase 2: Anti-Cheat Integration (✅ COMPLETE)

**Milestones:**
- **M5:** Port minimal patch subset - Applied dw-proton patches to CrossOver Wine
- **M6:** Graphics + timing tuning - Selected DXMT backend for optimal performance
- **M7:** Play-testing - Verified game reaches login screen and gameplay

**Deliverables:**
- All three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- Working graphics configuration (DXMT + `-force-d3d11`)
- Functional game launch

### Phase 3: Advanced Features (IN PROGRESS)

**Current Work:**
- **Mod injection support:** Adding XXMI/EFMI compatibility via `[System] proxy_d3d11` chain
- **GPTK4 integration:** Optional Game Porting Toolkit 4 for enhanced performance
- **Documentation:** Comprehensive user guides and technical references

**Planned Milestones:**
- **M8:** Complete mod injection integration
- **M9:** GPTK4 optional upgrade implementation
- **M10:** Full documentation suite completion

---

## Technical Architecture

### Core Components

#### 1. Rosetta 2 Signal Handling Fixes

```c
// In dlls/ntdll/unix/signal_x86_64.c
// Fix 1: Handle multi-byte NOP (0F 1F) exceptions
// Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION for privileged mov cr3
```javascript

#### 2. Anti-Cheat Patch Port

```c
// From dw-proton patches/
patches/stage2-dwproton/
├── misc/          // int3 dispatcher spoof, NtDelayExecution QPC
├── em-backports/ // 17 ntoskrnl.exe kernel functions
└── stage1-macos/ // Rosetta signal fixes
```javascript

#### 3. Graphics Backend Selection

```bash

# Recommended configuration

CX_GRAPHICS_BACKEND=dxmt
- force-d3d11

# Optional: GPTK4 upgrade

```bash

### Build Process

```bash

# Step 1: Build patched Wine

./scripts/build-wine.sh all

# Step 2: Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Step 3: Create bottle

./scripts/create-bottle.sh

# Step 4: Install game

# (Manual step via CrossOver GUI or wine command)

```bash

---

## Performance Characteristics

### Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | Apple Silicon (M-series) | M4 Pro (12-core) |
| Memory | 16 GB | 24 GB |
| macOS | 15 (Sequoia) | 27.0 |
| CrossOver | 26.3 | 26.3 |

### Performance Targets

| Metric | Target | Measured |
|--------|--------|----------|
| FPS (Max Settings) | 120 | ~120 (M4 Pro) |
| RAM Usage | <16 GB | ~8-12 GB (DXMT) |
| GPU Utilization | <100% | 55-66% (idle) |

### Backend Comparison

| Backend | FPS | RAM | Mod Support | Notes |
|---------|-----|-----|-------------|-------|
| DXMT | ⭐ Best | ⭐ Best | ✅ Full | Recommended |
| D3DMetal | 🔶 Good | 🔶 High | ✅ Full | Works but slower |
| DXVK | ❌ Poor | ⚠️ Medium | ❌ Limited | Heavy compilation |
| Vulkan | ⚠️ Medium | ⭐ Best | ❌ Limited | Smooth but no DLSS |

---

## Contributing Guidelines

### Development Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install dependencies

brew install bison mingw-w64 meson pkg-config

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the bottle

./scripts/create-bottle.sh
```bash

### Testing Protocol

```bash

# Test the game launch

./scripts/launch-endfield.sh

# Debug logging

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh,+process \
  ./scripts/launch-endfield.sh

# Capture failures

./scripts/01-capture-failure.sh
```css

### Code Standards

- Follow existing code style in the repository
- Maintain LGPL-2.1 compliance for patches
- Document changes with clear commit messages
- Test on target hardware before merging

---

## Troubleshooting Guide

### Common Issues and Solutions

#### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you're using CrossOver 26.3. The patched modules must match the Wine ABI.

#### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle with ad-hoc signature.

#### Issue 3: ACE "driver error 13" persists

**Solution:** Verify all three patched modules are loaded:
- `ntdll.so` (Rosetta fixes + QPC timing)
- `kernel32.dll` (int3 dispatcher spoof)
- `ntoskrnl.exe` (em-backports)

#### Issue 4: White/blank screen after game update

**Solution:** Force DirectX 11 renderer:
1. In Gryphline launcher: select "Launch with DirectX 11"
2. Or launch with `-force-d3d11` flag

### Debugging Commands

```bash

# Check patched modules

codesign -dv /Applications/CrossOver_Endfield_Patch.app
strings /Applications/CrossOver_Endfield_Patch.app/.../ntdll.so | grep "Rosetta"

# Verify bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Monitor system resources

top -l 1 -o cpu -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator
```bash

---

## Future Development

### Short-Term Goals (Next 3 Months)

1. **Complete mod injection integration** - Finalize XXMI/EFMI compatibility
2. **GPTK4 optional upgrade** - Implement optional Game Porting Toolkit 4 support
3. **Documentation suite** - Complete user guides and technical references

### Long-Term Goals (6-12 Months)

1. **Native arm64 support** - Investigate CrossOver's native arm64 direction
2. **Enhanced graphics** - Optimize for newer Apple Silicon chips
3. **Community tooling** - Develop CXPatcher-style overlay for easier deployment

### Research Priorities

1. **Rosetta 2 compatibility** - Further optimize for Apple Silicon
2. **ACE evolution** - Monitor for new anti-cheat versions and countermeasures
3. **Mod ecosystem** - Expand compatibility with other modding frameworks

---

## Risk Mitigation Strategy

### Immediate Actions

1. **Continue monitoring** ACE behavior on newer macOS versions
2. **Validate** all changes on target hardware before merging
3. **Maintain** backward compatibility with existing CrossOver installations

### Long-Term Strategy

1. **Diversify build paths** - Support both x86_64 and potential arm64 builds
2. **Community collaboration** - Work with CodeWeavers on upstream fixes
3. **Documentation maintenance** - Keep guides updated with new findings

---

## Conclusion

The Endfield_FineWine project has successfully overcome significant technical challenges to make Arknights: Endfield playable on Apple Silicon macOS. The solution combines:

- **Novel Rosetta 2 bug fixes** for signal handling
- **Ported dw-proton anti-cheat patches** for ACE compatibility
- **Strategic module swapping** for minimal, focused changes
- **Graphics optimization** for best performance

While risks remain (particularly around future macOS versions and ACE evolution), the current implementation provides a solid foundation for continued development and community use.

**Key achievements:**
- ✅ Game launches past VMProtect/TenProtect
- ✅ ACE anti-cheat fully passes
- ✅ Unity engine loads and initializes
- ✅ Graphics via Apple D3DMetal
- ✅ Login screen renders and gameplay works

The project continues to evolve with ongoing work on mod injection support and optional GPTK4 upgrades, ensuring it remains relevant and useful for the macOS gaming community.
