# Patch & Script Reference

This page provides a complete reference for the **patches** and **scripts** that make up the Endfield_FineWine project. It covers what each component does, how they fit together, and how to use them.

---

## Overview

Endfield_FineWine consists of two main components:

1. **Patches** — modifications to CrossOver's Wine that fix Rosetta 2 bugs and port anti-cheat compatibility from Linux's dw-proton project.
2. **Scripts** — automation tools that build the patched Wine, deploy it into CrossOver, create the game bottle, and launch the game.

Together, these components allow **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine.

---

## Patches

The patches are organized into two stages:

| Stage | Directory | Purpose |
|-------|-----------|---------|
| **Stage 1** | [`patches/stage1-macos/`](../patches/stage1-macos/) | macOS-specific Rosetta 2 bug fixes |
| **Stage 2** | [`patches/stage2-dwproton/`](../patches/stage2-dwproton/) | Anti-cheat compatibility ported from dw-proton (Linux) |

### Stage 1: macOS Rosetta 2 Fixes

These are **novel discoveries** unique to running protected Windows games under CrossOver on Apple Silicon.

#### Patch: `signal_x86_64.c` — NOP Skip & Privileged Instruction Handling

**File:** [`patches/stage1-macos/signal_x86_64.c.patch`](../patches/stage1-macos/signal_x86_64.c.patch)

**What it fixes:**

1. **Multi-byte NOP fault (`0F 1F`):**
  - VMProtect/TenProtect emits thousands of `0F 1F` NOP instructions.
  - Rosetta 2 erroneously raises an illegal-instruction fault on some forms.
  - **Fix:** Decode the NOP length and skip it (zero side effects).

2. **Privileged instruction misclassification (`mov cr3`):**
  - ACE's kernel driver reads `CR3` as an anti-VM probe.
  - On Linux: `#GP` → `EXCEPTION_PRIV_INSTRUCTION` (ACE expects this).
  - Under Rosetta: arrives as invalid-opcode → `EXCEPTION_ILLEGAL_INSTRUCTION` → ACE fails with "driver error 13".
  - **Fix:** Detect privileged instructions and deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

**Location in Wine source:** `dlls/ntdll/unix/signal_x86_64.c`

---

### Stage 2: dw-proton Anti-Cheat Port

These patches are ported from the [dw-proton](https://dawn.wine/) project (Dawn Winery), which solved ACE anti-cheat on Linux.

#### Patch: `kernel32/module.c` — KiUser*Dispatcher int3 Spoof

**File:** [`patches/stage2-dwproton/kernel32-module.c.patch`](../patches/stage2-dwproton/kernel32-module.c.patch)

**What it does:**
- Intercepts `GetProcAddress` calls for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`.
- Returns a naked `int3` (`0xCC`) stub instead of the real address.
- Defeats ACE's dispatcher-hook/environment-detection probe.
- **Guarded by `#ifdef __x86_64__`** — only compiles into x86_64 Wine builds (runs under Rosetta 2).

#### Patch: `ntdll/unix/sync.c` — NtDelayExecution QPC Timing

**File:** [`patches/stage2-dwproton/ntdll-sync.c.patch`](../patches/stage2-dwproton/ntdll-sync.c.patch)

**What it does:**
- Reimplements `NtDelayExecution` relative waits using `QueryPerformanceCounter` (QPC) + busy-`select()`.
- Addresses ACE's timing sensitivity — some applications are very timing sensitive.

#### Patch: `ntoskrnl.exe` — 17 Kernel Function Backports

**Files:** [`patches/stage2-dwproton/ntoskrnl/`](../patches/stage2-dwproton/ntoskrnl/)

**What it does:**
- Implements/stubs 17 `ntoskrnl.exe` kernel functions that ACE's driver calls.
- Examples: `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`.

**Full list:** See [`patches/README.md`](../patches/README.md) for the complete inventory.

---

## Scripts

All scripts are located in [`scripts/`](../scripts/) and are designed to be run from the project root.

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
./scripts/build-wine.sh configure  # Configure the build (64-bit only, under Rosetta)
./scripts/build-wine.sh build      # Compile
```yaml

**Key details:**
- Builds a **64-bit-only** Wine (Endfield is 64-bit only).
- Runs under `arch -x86_64` (Rosetta 2 host).
- Does **not** require `cx-llvm` or `win32on64` — uses the standard toolchain.
- Output: `build/wine-build64/`

---

### Deployment Scripts

#### `swap-into-crossover.sh`

Deploys the patched Wine modules into a copy of CrossOver.

```bash

# Basic usage

./scripts/swap-into-crossover.sh

# With GPTK4 (D3DMetal 4)

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# With mod chain support (EFMI/XXMI)

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```text

**What it does:**
1. Copies `/Applications/CrossOver.app` → `/Applications/CrossOver_Endfield_Patch.app`
2. Swaps in 3 patched modules:
  - `lib/wine/x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `lib/wine/x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
  - `lib/wine/x86_64-windows/ntoskrnl.exe` (17 kernel backports)
3. Adds `@loader_path/../../../lib64` rpath to `ntdll.so` (for D3DMetal loading)
4. Re-seals the bundle with an ad-hoc signature
5. Optionally installs GPTK4 D3DMetal and/or configures EFMI mod chain

**Environment variables:**

| Variable | Description | Default |
|----------|-------------|---------|
| `GPTK_DIR` | Path to GPTK4 `redist/lib/external` folder | (none — skips GPTK4) |
| `MOD_CHAIN` | Enable EFMI/XXMI mod chain support | `0` |
| `MOD_BOTTLE` | Bottle name for mod chain | `Arknights Endfield` |
| `MOD_CHAIN_MODE` | `path` (absolute) or `copy` (next to EFMI) | `path` |
| `SKIP_APP_PATCH` | Skip the app swap, only do mod chain | `0` |

---

#### `create-bottle.sh`

Creates the "Arknights Endfield" bottle with the correct settings.

```bash

# Create new bottle

./scripts/create-bottle.sh

# Re-apply settings to existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync (for troubleshooting)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```yaml

**Bottle configuration:**
- Windows 11 64-bit
- D3DMetal + DLSS + MSync enabled
- Backend: `d3dmetal` (or `dxmt` if specified)

---

### Game Launch Scripts

#### `launch-endfield.sh`

Launches Endfield with the correct flags and optional debug logging.

```bash

# Normal launch (DirectX 11)

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh        # Full CrossOver log

# Custom graphics args

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh
```text

**Key features:**
- Cleans up leftover Wine processes
- Appends `-force-d3d11` by default
- Supports `DEBUG` levels for troubleshooting
- Uses `CX_LOG` for full CrossOver logs

---

### Diagnostic Scripts

#### `01-capture-failure.sh`

Captures a comprehensive failure log for bug reports.

```bash
./scripts/01-capture-failure.sh
```bash

**What it captures:**
- CrossOver log (`CX_LOG`)
- macOS system log (filtered for wine/Endfield/ACE)
- Bottle configuration
- Process inventory

Output is saved to `~/endfield-debug/<timestamp>/`.

---

## How It All Fits Together

```mermaid
flowchart TD
    A[build-wine.sh] -->|Builds patched Wine| B[build/wine-build64/]
    B --> C[swap-into-crossover.sh]
    C -->|Swaps 3 modules + rpath| D[CrossOver_Endfield_Patch.app]
    D --> E[create-bottle.sh]
    E -->|Creates bottle| F[Arknights Endfield bottle]
    F --> G[launch-endfield.sh]
    G -->|Launches game| H[Endfield.exe -force-d3d11]
    
    C -.->|Optional| I[GPTK4 D3DMetal]
    C -.->|Optional| J[EFMI mod chain]
```html

---

## Patch Inventory

For the complete list of all patches, their origins, and what each one does, see:

- **[`patches/README.md`](../patches/README.md)** — Full patch inventory with licensing details

---

## Script Reference

For detailed documentation of every script, environment variable, and usage pattern, see:

- **[`scripts/README.md`](../scripts/README.md)** — Complete script reference

---

## Related Documentation

- **[installation.md](installation.md)** — Full installation and setup guide
- **[technical.md](technical.md)** — Technical architecture deep dive
- **[troubleshooting.md](troubleshooting.md)** — Common issues and solutions
- **[graphics-performance.md](graphics-performance.md)** — Graphics backend selection and optimization

---

## Quick Reference

### Build & Deploy (One Command)

```bash
./scripts/build-wine.sh all && \
./scripts/swap-into-crossover.sh && \
./scripts/create-bottle.sh
```bash

### Launch the Game

```bash
./scripts/launch-endfield.sh
```bash

### Capture a Failure Log

```bash
./scripts/01-capture-failure.sh
```bash

### With GPTK4 and Mod Support

```bash
GPTK_DIR="/Volumes/GPTK/redist/lib/external" \
MOD_CHAIN=1 \
./scripts/swap-into-crossover.sh
```bash
