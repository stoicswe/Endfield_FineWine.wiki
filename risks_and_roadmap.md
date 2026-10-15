# Risks and Roadmap

## Executive Summary

This document outlines the critical risks, unknowns, and implementation roadmap for the Endfield_FineWine project. The project aims to make Arknights: Endfield playable on Apple Silicon macOS through CrossOver Wine, but faces significant technical challenges that require careful de-risking and staged implementation.

## Current Status

**✅ Stage 1 Complete:** Identified the real failure signature - a VMProtect/TenProtect exception-handling loop in `EndfieldBase.dll` at address `0x6CD268`, causing a collided unwind and stack overflow before ACE even loads.

**⚠️ Stage 2 In Progress:** Porting dw-proton ACE patches to CrossOver's Wine 11.0 build.

**🔄 Stage 3 Pending:** Graphics optimization and timing tuning after launch success.

## Critical Risks

### Risk 1: Environment Detection vs Kernel API Surface

**Probability:** High | **Impact:** Critical | **Timeline:** Early

**Description:** The game may abort due to either:
- Wine environment detection (fingerprints like `wine_get_version`, `Z:` drive, `HideWineExports` registry)
- Missing kernel API surface (`ntoskrnl.exe` exports required by ACE)

**Evidence:**
- CodeWeavers observed ACE force-quitting Endfield after one launcher frame
- dw-proton patches address both detection evasion and kernel API backports

**Mitigation Strategy:**
```bash

# Environment detection test (no rebuild)

winecfg → Windows 11
reg add "HKCU\Software\Wine" /v HideWineExports /d Y

# Kernel API test (requires rebuild)

# Apply dw-proton em-backports and int3 hack

```json

### Risk 2: macOS-Specific Exception Handling

**Probability:** Medium | **Impact:** Critical | **Timeline:** Early

**Description:** The `EndfieldBase.dll` protector fault at `0x6CD268` is unique to macOS due to:
- Rosetta 2 translation of self-modifying code
- macOS exception delivery through Mach vs Linux signals
- CrossOver's specific address space layout

**Evidence:**
- Linux dw-proton passes this stage
- macOS fails with collided unwind loop
- No public Linux report shows identical signature

**Mitigation Strategy:**
1. Build custom x86_64 Wine under Rosetta 2
2. Instrument exception handling behavior
3. Test targeted Wine exception/unwind changes

### Risk 3: Toolchain Availability

**Probability:** High | **Impact:** Critical | **Timeline:** Early

**Description:** Building CrossOver's Wine requires:
- CodeWeavers' patched clang/LLVM (`cx-llvm`)
- Proper dependency management (bison ≥3.0, mingw-w64, meson)
- Correct configure flags for Wine 11.0

**Evidence:**
- GabLeRoux issue #51: `cx-llvm` no longer available from brew
- Build failures due to outdated system tools

**Mitigation Strategy:**
```bash

# Alternative toolchain approach

brew install bison gnutls mingw-w64 meson pkg-config

# Use system clang with proper flags

export CC=clang CXX=clang++
export BISON=$(brew --prefix bison)/bin/bison
```bash

### Risk 4: Graphics Backend Compatibility

**Probability:** Medium | **Impact:** Medium | **Timeline:** Late

**Description:** Endfield defaults to Vulkan/DX12, which fail under CrossOver:
- DX12 → `vkd3d` can't compile DXIL shaders → white screen
- Vulkan → MoltenVK swapchain recreation bug → black screen

**Evidence:**
- Community confirmation: "Endfield must run in DirectX 11 mode"
- Tested backends: DXMT + `-force-d3d11` works, D3DMetal works, DXVK experimental

**Mitigation Strategy:**
```bash

# Force DirectX 11 via launcher

scripts/launch-endfield.sh -force-d3d11

# Or via bottle settings

CX_GRAPHICS_BACKEND=dxmt
```python

### Risk 5: Arm64 Transition Impact

**Probability:** Medium | **Impact:** Critical | **Timeline:** Medium

**Description:** CrossOver is moving to native arm64, dropping x86_64/Rosetta:
- dw-proton int3 hack is `#ifdef __x86_64__` only
- Future arm64 builds would lose this critical fix
- CrossOver 27 retires 32-bit bottles and Intel Macs

**Evidence:**
- CodeWeavers ARM64 preview announced
- CrossOver 27 release notes confirm changes
- Current build requires x86_64 for int3 hack

**Mitigation Strategy:**
- Pin to x86_64 CrossOver base for now
- Monitor arm64 progress for future migration path

## Implementation Roadmap

### Phase 1: Foundation (Weeks 1-2)

**Goal:** Establish environment and capture failure signature

#### Milestone 1.0: Environment Inventory

```bash

# Collect critical system information

wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
uname -m
sysctl -n machdep.cpu.brand_string
```text

**Deliverables:**
- CrossOver version and Wine base version
- Wine binary architecture (x86_64 vs arm64)
- macOS version and hardware details

#### Milestone 1.1: Failure Signature Capture

**Goal:** Reproduce and capture the exact failure

**Procedure:**
```bash

# Use project's capture script

scripts/01-capture-failure.sh

# With appropriate debug channels

CX_LOG=1 wine --bottle Arknights\ Endfield \
  --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```python

**Decision Gates:**
- If `unimplemented function ntoskrnl.exe.X` → proceed to patch porting
- If ACE force-quit with no unimplemented function → investigate environment detection
- If `msimg32.dll.AlphaBlend` → note co-occurring issue

### Phase 2: Toolchain and Build (Weeks 3-4)

**Goal:** Establish build pipeline and swap into CrossOver

#### Milestone 2.0: Toolchain Setup

**Requirements:**
- Homebrew dependencies (bison ≥3.0, mingw-w64, meson, pkg-config)
- Custom clang/LLVM for win32on64 (or alternative approach)
- Correct Wine configure flags for Wine 11.0

**Build Commands:**
```bash

# Step 1: Dependencies

brew install bison gnutls mingw-w64 meson pkg-config

# Step 2: Configure Wine

export CC=clang CXX=clang++
export BISON=$(brew --prefix bison)/bin/bison
export MACOSX_DEPLOYMENT_TARGET=10.14

mkdir -p build/wine64
cd build/wine64
../sources/wine/configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa --without-capi --without-dbus \
  --without-inotify --without-oss --without-pulse \
  --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x

# Step 3: Build

make -j$(sysctl -n hw.ncpu)
```bash

#### Milestone 2.1: Swap into CrossOver

**Goal:** Deploy custom Wine into CrossOver bundle

**Procedure:**
```bash

# Create backup of original CrossOver

APP="/Applications/CrossOver.app"
DEST_APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn "$APP" "$DEST_APP"

# Swap patched modules

CXR="$DEST_APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup original modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign bundle

xattr -drs com.apple.quarantine "$DEST_APP"
codesign --force --sign - --preserve-metadata=entitlements "$DEST_APP"
```bash

### Phase 3: Patch Application (Weeks 5-6)

**Goal:** Apply dw-proton patches to CrossOver Wine

#### Milestone 3.0: Apply Patches

**Patch Set:** dw-proton commit `b816be489049a10453b470c6a12dcf552ea41773`

**Patches to Apply:**
1. **int3-stub hack** (`dlls/kernel32/module.c`)
  - Spoofs `KiUserApcDispatcher` and `KiUserCallbackDispatcher`
  - Guarded by `#ifdef __x86_64__`
  - Gated by process name and `PROTON_ENABLE_INT3_HACK`

2. **NtDelayExecution QPC** (`dlls/ntdll/unix/sync.c`)
  - Reimplements relative waits using `NtQueryPerformanceCounter`
  - Critical for ACE timing sensitivity

3. **ntoskrnl.exe em-backports** (18 functions)
  - Implements/stubs kernel functions ACE calls
  - Includes `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, etc.

**Application Procedure:**
```bash

# Apply patches to Wine source

cd sources/wine
git apply ../patches/stage2-dwproton/0001-misc-dw/0002-kernel32-module.c.patch
git apply ../patches/stage2-dwproton/0001-misc-dw/0004-ntdll-sync.c.patch
git apply ../patches/stage2-dwproton/0003-em-backports/*.patch

# Rebuild Wine

make -j$(sysctl -n hw.ncpu)
```bash

### Phase 4: Testing and Validation (Weeks 7-8)

**Goal:** Verify launch and identify remaining issues

#### Milestone 4.0: Basic Launch Test

**Procedure:**
```bash

# Test with patched CrossOver

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```javascript

**Success Criteria:**
- Game reaches login screen
- No `unimplemented function` aborts
- ACE loads without driver-error-13

#### Milestone 4.1: Graphics Backend Selection

**Recommended Configuration:**
```bash

# Option 1: DXMT (recommended)

export CX_GRAPHICS_BACKEND=dxmt
scripts/launch-endfield.sh -force-d3d11

# Option 2: D3DMetal

export CX_GRAPHICS_BACKEND=d3dmetal
scripts/launch-endfield.sh -force-d3d11

# Option 3: DXVK (experimental)

export CX_GRAPHICS_BACKEND=dxvk
scripts/launch-endfield.sh -force-d3d11
```bash

#### Milestone 4.2: Performance Testing

**Test on 16GB Mac:**
```bash

# Monitor system resources during gameplay

top -l 1 -o mem -n 10 -stats command,mem
sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

### Phase 5: Optimization (Weeks 9-10)

**Goal:** Fine-tune performance and resolve remaining issues

#### Milestone 5.0: Memory Management

**Settings for 16GB Mac:**
```bash

# In bottle settings or via script

MSYNC=1
BACKEND=dxmt
UPDATE=1

# Apply to existing bottle

./scripts/create-bottle.sh
```text

#### Milestone 5.1: Graphics Quality Tuning

**Recommended Settings:**
```ini
Graphics Quality: Very Low → Custom
Resolution: 1800×1169 fullscreen
FPS: 120, V-Sync: off
Texture Quality: Medium (first lever to drop)
Shadows: Very Low
Scene Details: Low
Vegetation Density: Low
Screen Space Reflections: off
Image Enhancement: TAAU or AMD FSR3
```text

## Risk Mitigation Timeline

| Week | Risk Addressed | Status |
|------|----------------|--------|
| 1-2 | Environment Detection | ✅ Complete |
| 3-4 | Toolchain Availability | ⏳ In Progress |
| 5-6 | Patch Application | ⏳ In Progress |
| 7-8 | Basic Launch Test | ⏳ Pending |
| 9-10 | Graphics Optimization | ⏳ Pending |

## Decision Gates

### Gate 1: Failure Signature Analysis

**Pass:** Proceed to Phase 2  
**Fail:** Investigate environment detection, reconsider project viability

### Gate 2: Build Pipeline Validation

**Pass:** Proceed to Phase 3  
**Fail:** Resolve toolchain issues, consider alternative approaches

### Gate 3: Patch Application Success

**Pass:** Proceed to Phase 4  
**Fail:** Rebase patches, investigate conflicts

### Gate 4: Launch Success

**Pass:** Proceed to Phase 5  
**Fail:** Debug remaining issues, consider scope reduction

## Open Questions

1. **Will the int3 hack be sufficient for macOS?**
  - Test: Apply patch and verify `EndfieldBase.dll` fault is resolved

2. **What about the ACE-CORE regression?**
  - Test: Apply ACE-CORE patches and verify `KeBugCheckEx 0x65636157` is fixed

3. **How will arm64 transition affect this?**
  - Monitor: CrossOver's native arm64 development progress
  - Plan: Maintain x86_64 compatibility for now

## Success Metrics

- **Launch:** Game reaches login screen without unimplemented function aborts
- **Performance:** 60+ FPS on M4 Pro with Max settings (DXMT + `-force-d3d11`)
- **Stability:** No crashes or force-quits during gameplay
- **Compatibility:** Works with existing XXMI/EFMI modding framework

## Next Steps

1. **Immediate:** Complete Phase 1 (environment setup and failure capture)
2. **Short-term:** Resolve toolchain issues and establish build pipeline
3. **Long-term:** Full integration and optimization testing

This roadmap provides a structured approach to de-risk the project while maintaining focus on the core objective: making Arknights: Endfield playable on Apple Silicon macOS through CrossOver Wine.
