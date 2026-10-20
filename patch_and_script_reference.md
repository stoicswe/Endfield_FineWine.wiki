# Patch and Script Reference

This reference provides comprehensive documentation for the patches and scripts used in the Endfield_FineWine project to enable Arknights: Endfield to run on Apple Silicon Macs through CrossOver Wine.

## Overview

The Endfield_FineWine project consists of two main components:

1. **Patches** - Modifications to CrossOver's Wine that enable compatibility with Endfield's anti-cheat and rendering requirements
2. **Scripts** - Automation tools for building, deploying, and managing the patched environment

## Patch Structure

All patches are located in the `patches/` directory and are organized into two main categories:

### Stage 1: macOS-Specific Rosetta 2 Fixes

Located in `patches/stage1-macos/`, these patches address fundamental compatibility issues between Rosetta 2 translation and Windows protection mechanisms.

#### Key Patches:

**1. Multi-byte NOP Fix (`0F 1F`)**
- **File**: `dlls/ntdll/unix/signal_x86_64.c`
- **Purpose**: Fixes Rosetta 2's incorrect handling of multi-byte NOP instructions used by VMProtect/TenProtect
- **Mechanism**: Decodes and skips invalid instruction faults on `0F 1F` sequences

```c
// Example of the fix location
case 0x1F:
    // Decode multi-byte NOP length and advance RIP
    RIP += decode_nop_length(instruction_bytes);
    break;
```text

**2. Privileged Instruction Fix (`mov cr3`)**
- **File**: `dlls/ntdll/unix/signal_x86_64.c`
- **Purpose**: Corrects ACE's anti-VM detection that relies on privileged instruction behavior
- **Mechanism**: Delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`

### Stage 2: dw-proton ACE Compatibility

Located in `patches/stage2-dwproton/`, these patches port Linux ACE compatibility fixes to CrossOver.

#### Key Components:

**ntoskrnl.exe Backports**
- 17 kernel function implementations required by ACE
- Includes: `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `MmGetPhysicalMemoryRanges`, etc.

**KiUser*Dispatcher Int3 Spoof**
- **File**: `dlls/kernel32/module.c`
- **Purpose**: Defeats tpshell's environment detection
- **Mechanism**: Returns `int3` stub instead of real dispatcher addresses

**NtDelayExecution QPC Timing**
- **File**: `dlls/ntdll/unix/sync.c`
- **Purpose**: Provides high-resolution timing for ACE
- **Mechanism**: Uses `QueryPerformanceCounter` for relative waits

### ACE-CORE Specific Patches

Located in `patches/stage2-dwproton/ace-core/`, these address the late-2026 ACE-CORE driver update.

#### Key Patches:

**DriverInit Return Address Fix**
- **Purpose**: Fixes `KeBugCheckEx 0x65636157` by setting kernel bits in return address
- **Mechanism**: ORs `0xFFFF800000000000` into return address before calling `DriverInit`

**lsass.exe Stub**
- **Purpose**: Provides required Windows security process
- **Mechanism**: Ships and starts `lsass.exe` from wineboot

## Script Reference

All scripts are located in the `scripts/` directory and provide automation for the build and deployment process.

### Build Scripts

#### `build-wine.sh`

Builds the patched Wine from source.

**Usage:**
```bash
./scripts/build-wine.sh all          # Complete build process
./scripts/build-wine.sh deps           # Install dependencies
./scripts/build-wine.sh fetch          # Download source
./scripts/build-wine.sh apply          # Apply patches
./scripts/build-wine.sh configure      # Configure build
./scripts/build-wine.sh build          # Compile
```yaml

**Key Options:**
- `ARCH=x86_64` - Build architecture (default: x86_64 for Rosetta)
- `CROSSOVER_VERSION=26.3` - Target CrossOver version

#### `build-moltenvk.sh`

Builds the patched MoltenVK for Vulkan renderer support.

**Usage:**
```bash
./scripts/build-moltenvk.sh
```bash

### Deployment Scripts

#### `swap-into-crossover.sh`

Deploys patched Wine modules into a CrossOver copy.

**Usage:**
```bash
./scripts/swap-into-crossover.sh                    # Standard deployment
GPTK_DIR="/path/to/gptk" ./scripts/swap-into-crossover.sh  # With GPTK4
```bash

**Key Options:**
- `MOD_CHAIN=1` - Enable mod chain support
- `MOD_BOTTLE="Bottle Name"` - Target bottle name
- `SKIP_GPTK=1` - Skip GPTK installation

#### `create-bottle.sh`

Creates and configures the game bottle.

**Usage:**
```bash
./scripts/create-bottle.sh                          # Create bottle
UPDATE=1 ./scripts/create-bottle.sh                 # Update existing bottle
MSYNC=0 BACKEND=d3dmetal ./scripts/create-bottle.sh # Custom configuration
```bash

**Key Options:**
- `BACKEND=d3dmetal|dxmt|dxvk` - Graphics backend
- `MSYNC=1|0` - Enable/disable MSync
- `DLSS=1|0` - Enable/disable DLSS

### Launch Scripts

#### `launch-endfield.sh`

Launches the game with proper configuration.

**Usage:**
```bash
./scripts/launch-endfield.sh                        # Standard launch
DEBUG=1 ./scripts/launch-endfield.sh                # With debug logging
GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh # Custom graphics args
```bash

#### `make-launcher-app.sh`

Creates the double-clickable launcher alias.

**Usage:**
```bash
./scripts/make-launcher-app.sh                      # Create launcher
./scripts/make-launcher-app.sh --target "game.exe" --gfxargs "-force-d3d11"
```bash

### Diagnostic Scripts

#### `01-capture-failure.sh`

Captures detailed failure logs for troubleshooting.

**Usage:**
```bash
./scripts/01-capture-failure.sh
```bash

**Environment Variables:**
- `CX_LOG` - Path for CrossOver log output
- `DEBUG` - Debug level (light, 1, or full)

## Patch Application Details

### Applying Patches

Patches are applied in a specific order:

1. **Stage 1 patches** (Rosetta fixes)
2. **Stage 2 patches** (dw-proton ACE compatibility)
3. **ACE-CORE patches** (late-2026 driver updates)

**Example patch application:**
```bash

# Apply patches in order

git apply patches/stage1-macos/*.patch
git apply patches/stage2-dwproton/*.patch
git apply patches/stage2-dwproton/ace-core/*.patch
```bash

### Patch Verification

Each patch includes verification steps:

```bash

# Verify patch application

git status
make -j$(sysctl -n hw.ncpu)

# Check for conflicts

git diff --check
```bash

## Troubleshooting Common Issues

### Patch Application Failures

**Symptom**: `error: patch failed` during `git apply`

**Solution**:
```bash

# Check for conflicts

git status

# Manually resolve conflicts in affected files

# Then stage and continue

git add <resolved-files>
git rebase --continue
```bash

### Build Failures

**Symptom**: Compilation errors during `make`

**Common causes and solutions**:

1. **Missing dependencies**:
```bash

# Install required dependencies

brew install bison mingw-w64 meson pkg-config
```bash

2. **Compiler version issues**:
```bash

# Ensure correct clang version

export CC="$(brew --prefix cx-llvm)/bin/clang"
```bash

3. **Architecture mismatch**:
```bash

# Force x86_64 build for Rosetta

arch -x86_64 ./scripts/build-wine.sh all
```bash

### Deployment Issues

**Symptom**: "CrossOver_Endfield_Patch is damaged" error

**Solution**:
```bash

# Re-sign the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```yaml

### Runtime Problems

**Symptom**: Game crashes with `KeBugCheckEx` errors

**Solution**:
1. Verify all patches are applied correctly
2. Check that the patched modules are in the correct location
3. Ensure the bottle is configured with correct backend settings

```bash

# Verify module locations

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
```bash

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Technical Architecture](technical.md) - Deep dive into the compatibility layer
- [Troubleshooting Guide](troubleshooting.md) - Common issues and solutions
- [Performance Guide](performance.md) - Optimization tips and settings

## Contributing

When contributing patches or scripts:

1. Follow the existing naming conventions
2. Include appropriate documentation comments
3. Test changes on both Intel and Apple Silicon architectures
4. Verify compatibility with CrossOver 26.3+
5. Update this reference documentation accordingly

For detailed contribution guidelines, see [CONTRIBUTING.md](../CONTRIBUTING.md).
