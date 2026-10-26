# Patch & Script Reference

This page provides a comprehensive reference for the **patches** and **scripts** that make up the Endfield_FineWine project. It covers what each patch does, how the build and deployment scripts work, and how to use them effectively.

---

## Overview

Endfield_FineWine consists of two main components:

1. **Patches** — modifications to CrossOver's Wine that fix Rosetta 2 bugs and port anti-cheat compatibility fixes from Linux's dw-proton project.
2. **Scripts** — automation tools for building, deploying, and running the patched Wine.

Together, these allow **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine.

---

## Patches

All patches are located in the [`patches/`](../patches/README.md) directory and are organized into two stages:

### Stage 1: macOS-Specific Fixes (`patches/stage1-macos/`)

These are **original fixes** developed specifically for macOS/Apple Silicon:

#### `signal_x86_64.c` — Rosetta 2 Signal Handling Fixes

**File:** `patches/stage1-macos/0001-ntdll-Add-Rosetta-2-NOP-skip-and-privileged-instruction-fix.patch`

**Purpose:** Fixes two critical Rosetta 2 bugs in how it delivers CPU faults for x86_64 instructions:

1. **Multi-byte NOP fault (`0F 1F`):** VMProtect/TenProtect emits `0F 1F` NOPs pervasively. Rosetta 2 erroneously raises an illegal-instruction fault on these. The fix decodes the NOP length and skips it.

2. **Privileged instruction misclassification (`mov cr3`):** ACE's kernel driver reads `CR3` as an anti-VM probe. On Linux this causes a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, it arrives as an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with "driver error 13". The fix delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Location:** `dlls/ntdll/unix/signal_x86_64.c`

**Impact:** Without these fixes, the game crashes in an exception-handling loop before ACE even loads.

### Stage 2: dw-proton Port (`patches/stage2-dwproton/`)

These patches are **ported from Linux's dw-proton project** to make ACE anti-cheat work under Wine:

#### `kernel32.dll` — KiUser*Dispatcher int3 Spoof

**File:** `patches/stage2-dwproton/misc/0009-kernel32-Add-int3-stub-for-KiUser-dispatchers.patch`

**Purpose:** Spoofs `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to return an `int3` stub, defeating ACE's dispatcher hook detection.

**Location:** `dlls/kernel32/module.c`

**Note:** Guarded by `#ifdef __x86_64__` — only compiles into x86_64 Wine builds (which is what CrossOver uses under Rosetta 2).

#### `ntdll.so` — NtDelayExecution QPC Timing

**File:** `patches/stage2-dwproton/misc/0010-ntdll-Use-QPC-for-NtDelayExecution-relative-waits.patch`

**Purpose:** Reimplements relative waits using `QueryPerformanceCounter` + busy-select, because ACE is timing-sensitive and Wine's default sleep granularity is insufficient.

**Location:** `dlls/ntdll/unix/sync.c`

#### `ntoskrnl.exe` — Kernel Function Backports

**Files:** `patches/stage2-dwproton/em-backports/`

**Purpose:** Implements/stubs 17+ kernel functions that ACE's driver calls but Wine doesn't provide:

| Function | Purpose |
|---|---|
| `KeAcquireGuardedMutex` | Guarded mutex primitives |
| `PsGetProcessSessionId` | Process session metadata |
| `PsGetProcessImageFileName` | Process image name |
| `PsReferencePrimaryToken` | Token access |
| `MmGetPhysicalMemoryRanges` | Memory layout info |
| `KeRegisterBugCheckCallback` | Bug check callbacks |
| `KeCapturePersistentThreadState` | Thread state capture |

**Location:** `dlls/ntoskrnl.exe/`

#### ACE-CORE Regression Fixes (`patches/stage2-dwproton/ace-core/`)

**Purpose:** Additional patches for the late-2026 ACE-CORE driver regression (see [14-ace-core-regression.md](project-information/14-ace-core-regression.md)):

- `0002` — `DriverInit` return-address kernel-bit fix
- `0007` — `lsass.exe` stub
- `0008` — Token kernel object support
- `0009` — Directory kernel object support
- `0010` — MDL/section-view implementations
- `0011` — Additional ntoskrnl exports
- `0015` — Real `ObRegisterCallbacks` dispatch
- `0016` — `IoThreadToProcess` implementation
- `0017` — Process/thread notify routines
- `0019` — Load-image notify routines

---

## Scripts

All scripts are located in the [`scripts/`](../scripts/README.md) directory.

### Build Scripts

#### `build-wine.sh`

Builds the patched Wine from CrossOver's source.

```bash

# Full build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Step by step

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure the build
./scripts/build-wine.sh build      # Compile
```yaml

**Key features:**
- Builds under `arch -x86_64` (Rosetta host)
- 64-bit only (Endfield is 64-bit only)
- Uses standard toolchain (no custom clang needed)
- Live terminal dashboard with progress bars
- Full logs saved to `build/*.log`

**Environment variables:**
- `NO_UI=1` — Force plain log output (for CI/piping)
- `MODULES` — Override the list of modules to build

### Deployment Scripts

#### `swap-into-crossover.sh`

Deploys the patched Wine into a copy of CrossOver.

```bash

# Basic usage

./scripts/swap-into-crossover.sh

# With GPTK4

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# Skip GPTK, keep stock D3DMetal

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```text

**What it does:**
1. Copies `/Applications/CrossOver.app` to `/Applications/CrossOver_Endfield_Patch.app`
2. Swaps in the 3 patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
3. Adds the required `LC_RPATH` to `ntdll.so`
4. Optionally installs GPTK4's D3DMetal
5. Re-seals the bundle with ad-hoc signature
6. Verifies the bundle

#### `create-bottle.sh`

Creates the "Arknights Endfield" bottle with optimal settings.

```bash

# Create bottle with defaults

./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Custom settings

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
METAL_HUD=1 ./scripts/create-bottle.sh
```text

**Default settings:**
- Windows 11 64-bit
- D3DMetal backend
- DLSS enabled
- MSync enabled

### Game Scripts

#### `launch-endfield.sh`

Launches the game with optimal settings.

```bash

# Standard launch

./scripts/launch-endfield.sh

# Debug logging

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh        # Full CrossOver log

# Custom graphics args

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```text

**Features:**
- Handles wineserver cleanup
- Sets graphics backend and debug logging
- Appends `-force-d3d11` by default

#### `01-capture-failure.sh`

Captures detailed failure logs for debugging.

```bash

# Capture with specific debug channels

WINEDEBUG="+ntoskrnl,+module,+loaddll" ./scripts/01-capture-failure.sh
```bash

### NotProton Integration

#### `notproton-register.sh`

Registers the patched CrossOver as a Steam compatibility tool.

```bash

# Register

./scripts/notproton-register.sh

# With custom paths

./scripts/notproton-register.sh --app /path/to/CrossOver_Endfield_Patch.app
./scripts/notproton-register.sh --display-name "Endfield FineWine (Custom)"

# Unregister

./scripts/notproton-register.sh --unregister
```bash

### Mod Chain Support

#### `swap-into-crossover.sh` (mod chain options)

```bash

# Enable mod chain support

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh

# With custom options

MOD_CHAIN=1 MOD_BOTTLE="Arknights Endfield" MOD_CHAIN_MODE="copy" ./scripts/swap-into-crossover.sh

# Revert mod chain

MOD_CHAIN=1 MOD_CHAIN_REVERT=1 ./scripts/swap-into-crossover.sh
```text

---

## Patch Application Order

Patches are applied in a specific order to ensure clean application:

1. **dw-proton em-backports** (`patches/stage2-dwproton/em-backports/`)
2. **dw-proton misc** (`patches/stage2-dwproton/misc/`)
3. **ACE-CORE fixes** (`patches/stage2-dwproton/ace-core/`)
4. **macOS-specific fixes** (`patches/stage1-macos/`)

This order is handled automatically by `build-wine.sh`.

---

## Environment Variables

### Build Variables

| Variable | Default | Description |
|---|---|---|
| `NO_UI` | unset | Force plain log output |
| `MODULES` | (default list) | Override modules to build |
| `MVK_VER` | `1.4.2` | MoltenVK version |
| `GPTK_DIR` | unset | Path to GPTK4 external libraries |
| `SKIP_GPTK` | unset | Skip GPTK4 installation |

### Runtime Variables

| Variable | Default | Description |
|---|---|---|
| `DEBUG` | unset | Enable debug logging (`light` or `1`) |
| `GFXARGS` | `-force-d3d11` | Graphics arguments |
| `CX_LOG` | unset | Path for CrossOver log file |
| `CX_GRAPHICS_BACKEND` | `d3dmetal` | Graphics backend |
| `ROSETTA_ADVERTISE_AVX` | `1` | Advertise AVX support |

### Bottle Variables

| Variable | Default | Description |
|---|---|---|
| `BACKEND` | `d3dmetal` | Graphics backend |
| `MSYNC` | `1` | Enable MSync |
| `UPDATE` | unset | Update existing bottle |
| `METAL_HUD` | unset | Enable Metal HUD |

---

## Troubleshooting

### Common Issues

#### "CrossOver.app is version X, expected 26.3"

The swap requires a matching Wine ABI. Install CrossOver 26.3.

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Re-run `swap-into-crossover.sh`, which re-seals it.

#### "ACE driver error 13"

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify the swap paths and that you launched the patched app.

#### Black screen after game update

The game reset its renderer to DirectX 12. Run the game in DirectX 11 mode:
- Use the launcher's "Launch with DirectX 11" dropdown
- Or add `-force-d3d11` flag

#### DLSS causes black screen

CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug. Use **TAAU** or **AMD FSR3** instead.

---

## Related Documentation

- [Installation Guide](installation.md) — Full setup instructions
- [Technical Architecture](technical.md) — Deep dive into how the patches work
- [Graphics Performance](graphics-performance.md) — Backend selection and optimization
- [Troubleshooting](troubleshooting.md) — Common failures and fixes
- [Patches README](../patches/README.md) — Patch licensing and provenance
- [Scripts README](../scripts/README.md) — Detailed script documentation

---

## License

- **Patches:** LGPL-2.1-or-later (modifications to Wine)
- **Scripts:** GNU GPL-3.0-or-later
- **dw-proton patches:** Retain upstream authors' rights

See [LICENSE](../LICENSE) for details.
