# Patch and Script Reference

> **Part of the [How It Works](../README.md) section** of the Endfield_FineWine wiki

This page is the reference for every patch and every script in the Endfield_FineWine repository — what each one does, why it exists, and how they fit together to make Arknights: Endfield run on Apple Silicon macOS.

---

## Overview

The Endfield_FineWine project works by applying a series of patches to a custom-built Wine runtime, deploying those patched modules into a copy of CrossOver, and then launching the game through that patched environment.

The complete workflow looks like this:

```text
./scripts/build-wine.sh all        # 1. Build the patched Wine
./scripts/swap-into-crossover.sh   # 2. Deploy into a copy of CrossOver
./scripts/create-bottle.sh         # 3. Create the "Arknights Endfield" bottle
./scripts/launch-endfield.sh      # 4. Launch the game
```text

Each step is covered in detail on its own page, but this reference catalogues the individual patches and scripts so you can understand what is being changed and why.

---

## Patch Reference

### Stage 1: macOS-Specific Patches (`patches/x64/stage1-macos/`)

These patches fix bugs in how Wine handles CPU exceptions under Rosetta 2 on Apple Silicon. They are the foundation of the entire solution — without them, the game cannot even get past the protector layer.

| Patch | File | Purpose |
|---|---|---|
| `0001` | `dlls/ntdll/unix/signal_x86_64.c` | Skip multi-byte NOPs (`0F 1F`) that Rosetta 2 incorrectly faults on |
| `0002` | `dlls/ntdll/unix/signal_x86_64.c` | Deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions (e.g. `mov cr3`) |

#### The two Rosetta 2 bugs

**Bug 1: Rosetta faults on a plain NOP.**

VMProtect emits multi-byte `0F 1F` NOPs pervasively (hundreds of thousands per launch). Under standard x86 hardware these are valid no-ops; under Rosetta 2, some forms raise an illegal-instruction fault. Wine's `handle_cet_nop` had a case for `0F 1E` (CET) but not `0F 1F`. The fix decodes the NOP length (modrm + SIB + displacement) and advances RIP past it.

**Bug 2: Rosetta mis-classifies privileged instructions.**

The ACE kernel driver reads `mov rbx, cr3` as an anti-VM probe. On Linux this produces `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta, it produces an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. The fix checks `is_privileged_instr()` and delivers the correct exception.

**Status:** ✅ Solved — see [12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md)

---

### Stage 2: dw-Proton ACE Patches (`patches/x64/stage2-dwproton/`)

These patches port the Linux dw-proton anti-cheat fixes to CrossOver's Wine. They address the ACE (Anti-Cheat Expert) anti-cheat system used by Arknights: Endfield.

| Patch | Purpose |
|---|---|
| `misc/0002` | int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher` |
| `misc/0003` | Gate the int3 hack (`needs_int3_hack()`) |
| `misc/0004` | `NtDelayExecution` via QPC timing |
| `ace-core/0001` | Implement ACE-CORE new ntoskrnl.exe imports |
| `ace-core/0002`–`0009` | Various ACE-CORE fixes (MDL, tokens, directories, etc.) |

#### The int3-stub hack

The single most Endfield-specific fix. In `dlls/kernel32/module.c`, when the process is `Endfield.exe` or `EM-Win64-Shipping.exe` and it resolves `KiUserApcDispatcher` or `KiUserCallbackDispatcher`, return a naked `int3` stub instead of the real address.

#### The `NtDelayExecution` QPC fix

ACE performs timing-sensitive operations. The fix replaces relative waits with high-resolution `QueryPerformanceCounter` spin loops.

#### The ntoskrnl.exe em-backports

Implements the kernel functions ACE calls that stock Wine leaves unimplemented.

**Status:** ✅ Working through the ACE-CORE regression phase — see [14-ace-core-regression.md](../project-information/14-ace-core-regression.md)

---

### Runtime Patches (`patches/runtime/`)

These patches fix general Wine behaviors needed for the game to run well on macOS.

| Patch | Purpose |
|---|---|
| `0001` | MSync support |
| `0002` | macOS ARM64: no x18, no low memory |
| `0003` | Writable + executable pages |
| `0004`–`0006` | Shared-page reads, x18 repair, DLL path order |
| `0031` | Thread creation memory search optimization |
| `0032`–`0034` | Various runtime fixes |
| `0056`–`0061` | Mac file panels, IME keys, etc. |

**Status:** ✅ Many runtime patches are in use — see [23-behaving-like-a-mac-game.md](../project-information/23-behaving-like-a-mac-game.md) and related docs.

---

### Graphics Patches

| Patch | Purpose |
|---|---|
| `dxmt/0001`–`0017` | DXMT (D3D11→Metal) patches, including DLSS via MetalFX |
| `dxvk/0001`–`0003` | DXVK (Direct3D 9→Vulkan) patches |
| `moltenvk/0001`–`0008` | MoltenVK (Vulkan→Metal) patches |
| `mtld3d/0001`–`0002` | mtld3d (Direct3D 9→Metal) patches |
| `gldirect/0001` | GLDirect (OpenGL→Direct3D 9) patches |

**Status:** ✅ Various graphics patches in use — see [31-direct3d-9-on-vulkan.md](../project-information/31-direct3d-9-on-vulkan.md) and [21-metal4-and-ray-tracing.md](../project-information/21-metal4-and-ray-tracing.md).

---

### ARM-Specific Patches (`patches/ARM/`)

These patches apply to CrossOver ARM (native arm64) builds.

| Patch | Purpose |
|---|---|
| `stage1-macos/0000`–`0014` | ARM-specific fixes (wdfldr, ntdll, etc.) |
| `winemac-shim/fwalpha.m` | Fix black margin around launcher |

**Status:** 🔄 Experimental — see [19-arm-wine-11.21.md](../project-information/19-arm-wine-11.21.md).

---

### Complete Patch Inventory

For the complete list of all patches and their origins, see:

- **[patches/README.md](../../patches/README.md)** — every patch and where it came from
- **[docs/technical.md](../../docs/technical.md)** — how the CrossOver patches work

---

## Script Reference

### Build Scripts (`scripts/`)

#### `scripts/build-wine.sh`

The main build script. Handles the full pipeline:

```bash
./scripts/build-wine.sh all          # One shot: deps → fetch → apply → configure → build
./scripts/build-wine.sh deps        # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Build
```yaml

**Purpose:** Build the patched Wine runtime from source.

**Status:** ✅ Used for the x64 (Rosetta) build.

---

#### `scripts/build-wine-arm.sh`

Build the ARM64 Wine runtime (for CrossOver ARM).

```bash
./scripts/build-wine-arm.sh
```bash

**Purpose:** Build the ARM64 Wine runtime for CrossOver ARM.

**Status:** 🔄 Used for the ARM experimental build.

---

#### `scripts/build-dxvk.sh`

Build DXVK for Direct3D 9→Vulkan.

```bash
./scripts/build-dxvk.sh
```bash

**Purpose:** Build DXVK with the patches needed for Direct3D 9 on Vulkan.

---

#### `scripts/build-mtld3d.sh`

Build mtld3d for Direct3D 9→Metal.

```bash
./scripts/build-mtld3d.sh
```bash

**Purpose:** Build mtld3d (Direct3D 9 straight to Metal).

---

#### `scripts/build-gldirect.sh`

Build GLDirect for OpenGL→Direct3D 9.

```bash
./scripts/build-gldirect.sh
```bash

**Purpose:** Build GLDirect (OpenGL 1.x on Direct3D 9 for 32-bit programs).

---

### Deployment Scripts (`scripts/`)

#### `scripts/swap-into-crossover.sh`

The critical deployment script. Swaps patched modules into a copy of CrossOver.

```bash
./scripts/swap-into-crossover.sh
```bash

**What it does:**

1. Copies `/Applications/CrossOver.app` to a staging folder
2. Swaps in the patched modules
3. Re-seals the bundle with an ad-hoc signature
4. Verifies the bundle
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

**Patched modules swapped:**

| Module | Purpose |
|---|---|
| `x86_64-unix/ntdll.so` | Rosetta fixes + NtDelayExecution QPC |
| `x86_64-windows/kernel32.dll` | int3-stub spoof |
| `x86_64-windows/ntoskrnl.exe` | ACE em-backports |

**Status:** ✅ Used for the x64 (Rosetta) build.

---

#### `scripts/create-bottle.sh`

Creates the "Arknights Endfield" bottle.

```bash
./scripts/create-bottle.sh
```bash

**What it does:**

- Creates a Windows 11 64-bit bottle named "Arknights Endfield"
- Sets graphics backend (D3DMetal, DXMT, etc.)
- Sets MSync
- Sets upscaler settings

**Environment variables:**

| Variable | Purpose |
|---|---|
| `UPDATE=1` | Re-apply settings to an existing bottle |
| `MSYNC=0` | Disable MSync |
| `BACKEND=d3dmetal` | Set backend |
| `METAL_HUD=1` | Enable Metal HUD |

**Status:** ✅ Used for the x64 (Rosetta) build.

---

### Launch Scripts (`scripts/`)

#### `scripts/launch-endfield.sh`

Launch script for the game.

```bash
./scripts/launch-endfield.sh
```bash

**What it does:**

- Handles wineserver cleanup
- Sets graphics args
- Handles debug logging

**Environment variables:**

| Variable | Purpose |
|---|---|
| `GFXARGS` | Graphics arguments (e.g., `-force-d3d11`) |
| `DEBUG` | Debug level (light, 1) |

**Status:** ✅ Used for the x64 (Rosetta) build.

---

#### `scripts/01-capture-failure.sh`

Failure capture helper for bug reports.

```bash
./scripts/01-capture-failure.sh
```bash

**Purpose:** Capture failure logs for bug reports.

**Status:** ✅ Used for the x64 (Rosetta) build.

---

### Test Scripts (`scripts/`)

#### `scripts/test-finewine-runtime.sh`

Runs the full FineWine runtime test suite.

```bash
./scripts/test-finewine-runtime.sh
```bash

**Purpose:** Run the runtime test suite (12+ checks).

**Status:** ✅ Used for the x64 (Rosetta) build.

---

### Other Scripts

| Script | Purpose |
|---|---|
| `scripts/build-fex.sh` | Build FEX (x64 emulator) |
| `scripts/build-dxmt.sh` | Build DXMT |
| `scripts/build-moltenvk.sh` | Build MoltenVK |
| `scripts/build-kosmickrisp.sh` | Build KosmicKrisp |
| `scripts/build-vkd3d-proton.sh` | Build vkd3d-proton |
| `scripts/build-fex-pkg.sh` | Build FEX package |
| `scripts/notproton-register.sh` | Register with NotProton |

---

## How Patches and Scripts Work Together

### The Complete Workflow

```bash

# Step 1: Build the patched Wine

./scripts/build-wine.sh all

# Step 2: Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Step 3: Create the bottle

./scripts/create-bottle.sh

# Step 4: Launch the game

./scripts/launch-endfield.sh
```yaml

### Data Flow

```yaml
Wine Source (CrossOver 26.3 base)
    │
    ├── Apply patches (patches/x64/stage1-macos/, patches/x64/stage2-dwproton/, patches/runtime/)
    │
    ├── Configure build (64-bit only, under arch -x86_64)
    │
    ├── Build (./scripts/build-wine.sh build)
    │
    ├── Swap into CrossOver (./scripts/swap-into-crossover.sh)
    │   ├── Copy CrossOver.app → CrossOver_Endfield_Patch.app
    │   ├── Swap ntdll.so, kernel32.dll, ntoskrnl.exe
    │   ├── Add rpath to ntdll.so
    │   ├── Re-seal bundle
    │   └── Verify
    │
    ├── Create bottle (./scripts/create-bottle.sh)
    │   ├── Create "Arknights Endfield" bottle
