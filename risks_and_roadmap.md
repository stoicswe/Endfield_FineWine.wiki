# Risks and Roadmap

## Overview

The **Endfield_FineWine** project aims to make *Arknights: Endfield* run on Apple Silicon macOS through a custom-patched CrossOver Wine. This is a complex compatibility project that involves multiple layers of reverse engineering, patching, and system integration. While the project has achieved a working solution (as documented in [13-working-solution.md](13-working-solution.md)), it remains a challenging technical endeavor with significant risks.

## Current Status

✅ **Working Solution Achieved** (2026-09-23)
- Endfield launches past the VMProtect/TenProtect protector
- ACE anti-cheat fully passes
- Graphics render via Apple D3DMetal
- Login screen and gameplay functional

**Platform Support:**
- Apple M4 Pro (24 GB) - ✅ Tested
- Apple M3 / M4 (16 GB) - ✅ Tested (memory-limited)
- macOS 27.0 / 26.5 - ✅ Tested
- CrossOver 26.3.0 - ✅ Tested

## Implementation Roadmap

### Phase 1: Environment Setup and Baseline (Completed)

**Goal:** Establish the development environment and capture the real failure signature.

```bash

# CrossOver version and Wine base version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# macOS and hardware inventory

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string
```python

**Key Deliverables:**
- ✅ CrossOver 26.3.0 Wine base version
- ✅ x86_64 Wine under Rosetta 2 (confirmed int3 hack relevance)
- ✅ macOS 27.0 / M4 Pro environment

### Phase 2: Build Pipeline (Completed)

**Goal:** Build a custom Wine from source with the necessary toolchain.

```bash

# Dependencies (Homebrew)

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
brew install freetype gnutls molten-vk sdl2

# Build the patched Wine

./scripts/build-wine.sh all  # ~20-60 minutes
```text

**Key Deliverables:**
- ✅ x86_64-only Wine build (Rosetta-compatible)
- ✅ Patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
- ✅ Build artifacts in `build/wine-build64/`

### Phase 3: Module Swapping (Completed)

**Goal:** Deploy the custom Wine into CrossOver with proper code signing.

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment (for auditing)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix rpath and re-sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

**Key Deliverables:**
- ✅ Patched CrossOver bundle (`CrossOver_Endfield_Patch.app`)
- ✅ Proper code signing and entitlements
- ✅ Verified deployment

### Phase 4: Patch Application (Completed)

**Goal:** Apply the minimal load-bearing patches from dw-proton.

**Patch Set:**
1. **Rosetta 2 signal handling fixes** (`signal_x86_64.c`)
  - Skip multi-byte `0F 1F` NOP exceptions
  - Fix privileged `mov cr3` opcode classification
2. **dw-proton ACE patches:**
  - `kernel32.dll`: int3 stub for `KiUser*Dispatcher`
  - `ntdll.so`: QPC-based `NtDelayExecution`
  - `ntoskrnl.exe`: 17 em-backported kernel functions

**Key Deliverables:**
- ✅ All patches applied and verified
- ✅ Build artifacts with patches included
- ✅ Functional Endfield launcher

### Phase 5: Testing and Validation (Completed)

**Goal:** Validate the complete solution end-to-end.

```bash

# Launch with DirectX 11 (recommended)

./scripts/launch-endfield.sh

# Or with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# For full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh
```javascript

**Key Deliverables:**
- ✅ Endfield launches past ACE
- ✅ Graphics render via D3DMetal
- ✅ Login screen functional
- ✅ Performance metrics collected

## Risk Assessment

### Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **Rosetta 2 timing mismatches** | Medium | High | Use QPC-based timing in patches |
| **Code signing failures** | Low | High | Use ad-hoc signatures, preserve entitlements |
| **Memory pressure on 16GB Macs** | High | Medium | Optimize settings, close background apps |
| **Graphics backend conflicts** | Medium | High | Force DirectX 11, test backends systematically |

### Platform-Specific Risks

1. **macOS 28 (future)**: Rosetta 2 removal will break x86_64 Wine
  - **Mitigation:** Monitor CrossOver's arm64 roadmap, consider native arm64 builds
2. **CrossOver 27:** Drops 32-bit bottles, may change Wine internals
  - **Mitigation:** Test with both 26.3 and 27.x versions
3. **Apple Silicon thermal constraints:** Sustained CPU usage causes throttling
  - **Mitigation:** Use actively cooled Macs, optimize game settings

### Build and Deployment Risks

1. **Toolchain unavailability:** `cx-llvm` bottle may be removed
  - **Mitigation:** Compile bundled clang/LLVM from source
2. **Patch conflicts:** dw-proton patches vs. CrossOver's Wine fork
  - **Mitigation:** Use minimal patch set, test on Linux first
3. **Bundle signature validation:** Hardened runtime blocks unsigned modules
  - **Mitigation:** Use ad-hoc signatures, preserve entitlements

## Troubleshooting Guide

### Common Issues and Solutions

#### 1. "CrossOver.app is version X, expected 26.3"

**Problem:** The swap script requires CrossOver 26.3 specifically.

**Solution:**
```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Info CFBundleShortVersionString

# If not 26.3, download and install the correct version

# Then re-run the swap script

./scripts/swap-into-crossover.sh
```bash

#### 2. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is broken.

**Solution:**
```bash

# Click Cancel (not Move to Trash)

# Re-run the swap script

./scripts/swap-into-crossover.sh

# If manually edited, re-seal:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### 3. ACE "driver error 13"

**Problem:** The patched ntdll.so/ntoskrnl.exe aren't loading.

**Solution:**
```bash

# Verify swap paths

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Check if modules are present

file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

#### 4. White/blank screen after game update

**Problem:** Endfield resets renderer to Vulkan/DX12, which fail under CrossOver 26.3.

**Solution:**
```bash

# Force DirectX 11 via launcher

# In the Gryphline launcher: dropdown next to Start -> "Launch with DirectX 11"

# Or via command line

./scripts/launch-endfield.sh -force-d3d11
```bash

#### 5. Memory-pressure freeze on 16GB Macs

**Problem:** Game consumes too much unified memory, causing system stalls.

**Solution:**
```bash

# Close background applications before launching

# In-game settings to reduce memory usage:

# - Texture Quality: Medium or Low

# - Shadow Quality: Very Low

# - Scene Details: Low

# - Vegetation Density: Low

# - Resolution: 1080p or use render scale slider

```bash

### Debug Logging

```bash

# Lightweight logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver logging

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine call with specific channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all,+seh,+module" --wait-children
```bash

## Getting Help

### Community Resources

1. **GitHub Issues:** [Endfield_FineWine/issues](https://github.com/stoicswe/Endfield_FineWine/issues)
2. **Discord:** Join the FineWine community for real-time support
3. **Reddit:** r/Endfield_FineWine for user discussions

### Documentation Index

- [installation.md](installation.md) - Complete setup guide
- [graphics-performance.md](graphics-performance.md) - Graphics backend optimization
- [troubleshooting.md](troubleshooting.md) - Common problems and solutions
- [technical.md](technical.md) - Technical architecture details
- [13-working-solution.md](13-working-solution.md) - How the solution works

## Related Documentation

### Core Technical Documents

- [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) - ACE anti-cheat specifics
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) - dw-proton patch inventory
- [04-building-crossover-wine.md](04-building-crossover-wine.md) - Building CrossOver Wine from source
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) - Module swapping techniques
- [06-graphics-and-gptk.md](06-graphics-and-gptk.md) - Graphics backend overview

### Research and Analysis

- [10-milestone-1-results.md](10-milestone-1-results.md) - Real failure signature capture
- [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) - Linux vs. macOS comparison
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) - Stage 1 protector fault investigation
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) - Performance on memory-constrained Macs

### Project Structure

- [scripts/README.md](scripts/README.md) - Build and deployment scripts
- [patches/README.md](patches/README.md) - Patch inventory and licensing
- [patcher-app/README.md](patcher-app/README.md) - GUI Patcher.app documentation

## References

1. **GE-Proton Issue #433** - The fix identification for Endfield on Linux
2. **dw-proton (Dawn Winery)** - Linux ACE/Endfield patches
3. **CodeWeavers CrossOver** - Commercial Wine distribution for macOS
4. **Apple Game Porting Toolkit (GPTK)** - D3DMetal graphics translation
5. **WineHQ Bug 45083** - Rosetta VMProtect problem reference

---

*This documentation is continuously updated as the project evolves. For the most current information, refer to the latest commits and issue discussions.*
