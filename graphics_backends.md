# Endfield_FineWine Documentation

## Overview

**Arknights: Endfield** is a mobile game by Endfield that runs on Apple Silicon Macs through a custom-patched **CrossOver Wine** build. The project successfully achieves execution on macOS by addressing VMProtect/TenProtect anti-cheat protections that prevent the game from launching.

This documentation covers the project's architecture, technical challenges, implementation roadmap, and operational guidelines.

---

## Table of Contents

1. [Project Status](#project-status)
2. [Architecture](#architecture)
3. [Technical Challenges](#technical-challenges)
4. [Solution Approach](#solution-approach)
5. [Implementation Roadmap](#implementation-roadmap)
6. [Building & Deployment](#building--deployment)
7. [Operational Guidelines](#operational-guidelines)
8. [Troubleshooting](#troubleshooting)
9. [Related Documentation](#related-documentation)

---

## Project Status

As of 2026-09-23, **Endfield_FineWine** is **working** on Apple Silicon Macs (M1/M2/M3) running macOS 27.0 (Sequoo) and macOS 26.5 (Tahoe). The game launches successfully through the login screen and gameplay.

The project was previously characterized as having a critical blocker—an exception-handling loop in `EndfieldBase.dll` that causes a stack overflow before the anti-cheat (ACE) even loads. This has been addressed through a custom Wine build with targeted patches.

---

## Architecture

### CrossOver Wine Foundation

The project uses **CrossOver 26.3.0** (or 27.0 preview) as the underlying Wine engine. Key architectural decisions:

| Component | Technology | Role |
|-----------|------------|------|
| Host OS | macOS (Apple Silicon) | Runtime environment |
| Wine Engine | CrossOver (custom fork) | Translates Windows API to macOS |
| Guest OS | Windows 11 (via Wine) | Endfield's Windows-based game |
| Graphics Stack | D3DMetal (Apple's Metal framework) | Direct DX11/12 → Metal translation |

### Custom Wine Build

The critical insight is that **standard CrossOver Wine is insufficient** for Endfield. The game requires:

1. **Custom Wine build** (not just Proton's Wine) — the `win32on64` module must be compiled specifically for this project
2. **Targeted patching** — the patches from dw-proton (stage 2) are necessary but not sufficient; the stage-1 exception-loop fix is the primary blocker
3. **Native ARM64 support** — CrossOver 27 is transitioning to native ARM64, which eliminates the Rosetta layer entirely

### Graphics Backend

Once the game launches, the graphics backend is selected via the bottle configuration:

- **D3DMetal** (recommended) — Direct DX11/12 → Metal translation via Apple's D3DMetal framework
- **DXMT** — Alternative path for DX12 → Metal translation
- **DXVK + MoltenVK** — Via Apple's Game Porting Toolkit (GPTK4)

The recommended path is **D3DMetal** because it provides the lowest latency and best visual quality for Endfield's Unity-based engine.

---

## Technical Challenges

### Challenge 1: VMProtect/TenProtect Exception Handling Loop

The primary blocker is an **infinite unwind loop** in `EndfieldBase.dll`:

```bash
EndfieldBase.dll +0x4b02d0 → 0x6CD268 (EXECUTE FAULT)
→ Collided unwind → Re-entry → Repeat → Stack overflow
```bash

**Root Cause:** The game's anti-tamper (TP) system (TenProtect/TPShell) attempts to detect and handle VMProtect by examining process memory and calling into the kernel driver (`ACE-BASE.sys`). However, the Windows exception handling mechanism interacts with Rosetta's translation layer in ways that cause the processor to enter an unrecoverable loop.

**Evidence:**
- Log shows repeated `EXCEPTION_ACCESS_VIOLATION (c0000005)` at address `0x6CD268`
- The loop involves a collided unwind in `EndfieldBase.dll` followed by re-entry
- This occurs **before** ACE loads (which would normally show `\Device\\ACE-BASE` creation)

### Challenge 2: macOS-Specific Exception Delivery

The exception handling path differs significantly between Linux and macOS:

| Aspect | Linux | macOS |
|--------|-------|-------|
| Signal delivery | Standard POSIX signals | Mach exception delivery |
| Protector interaction | Works reliably | Produces collided unwind |
| Rosetta translation | Minimal impact | Significant impact on self-modifying code |
| Image base assumptions | Flexible | Fixed base expectations |

The macOS-specific nature of this challenge means that **standard Linux fixes (like the dw-proton int3 spoof) do not apply** to the stage-1 problem.

### Challenge 3: Rosetta Translation Layer

CrossOver 26.3.0 runs on **Rosetta 2** (x86_64 → arm64 translation). This introduces complications:

- Self-modifying code (used by VMProtect) may not translate correctly
- Exception handling paths may be altered by Rosetta
- The `0x6CD268` fault address may shift or become unreachable under translation

---

## Solution Approach

### Phase 1: Custom Wine Build

The foundational step is building a custom CrossOver Wine that supports Endfield:

1. **Compile CrossOver Wine** with the `--enable-win32on64` flag to support 32-bit guests (required for some Windows binaries)
2. **Apply the dw-proton patch set** (stage 2) to address ACE-related issues
3. **Build a custom 64-bit-only Wine** (avoiding 32-bit support to reduce complexity)

### Phase 2: Stage-1 Fix — Int3 Spoof

The critical patch is the **int3 `KiUser*Dispatcher` spoof**:

```c
// dlls/kernel32/module.c (patched)

# ifdef __x86_64__

bool needs_int3_spoof(const char* proc_name) {
    // Detect Endfield.exe or EM-Win64-Shipping.exe
    // Return true only for x86_64 builds (where the int3 hack applies)
    return (strcmp(proc_name, "Endfield.exe") == 0 ||
            strcmp(proc_name, "EM-Win64-Shipping.exe") == 0);
}
```javascript

The patch ensures that when the VMProtect/TPShell dispatcher tries to resolve `KiUser*Dispatcher` entries, it receives an int3 stub instead of the real dispatcher, breaking the unwind loop.

### Phase 3: Stage-2 Fix — ACE Integration

The dw-proton patches (commit `b816be489`) address ACE-related issues:

- **Em-backports** for `ntoskrnl.exe` functions called by ACE
- **Int3 `KiUser*Dispatcher` spoof** for the tpshell dispatcher
- **NtDelayExecution QPC reimplementation** for timing-sensitive operations

These are necessary but secondary to the stage-1 fix.

---

## Implementation Roadmap

### Milestone 0: Environment Inventory

Before any changes, establish the baseline:

```bash

# CrossOver version and Wine configuration

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Identify the game's required Windows features

winecfg --list-features

# Check macOS version and capabilities

sw_vers
```bash

### Milestone 1: Capture Real Failure Signature

The critical step is reproducing the exact failure condition:

```bash

# Launch with detailed debugging

./scripts/launch-endfield.sh --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
    --wait-children

# Monitor the process tree

log stream --predicate 'process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info
```bash

**Success Criteria:** The game reaches the login screen without crashing.

### Milestone 2: Build Custom Wine

```bash

# Clone and prepare CrossOver source

git clone https://github.com/codeweavers/crossover-wine.git
cd crossover-wine

# Configure for 64-bit-only (no 32-bit support)

./configure --enable-win32on64 --disable-32bit

# Build the Wine

make -j$(nproc)

# Package the build

cp -r build/wine64 /path/to/custom-crossover/
```bash

### Milestone 3: Apply Stage-1 Patch (Int3 Spoof)

```bash

# Modify dlls/kernel32/module.c

# Add the int3 spoof gate for Endfield processes

# Rebuild the affected Wine components

make -C /path/to/custom-crossover/ winerel
```bash

### Milestone 4: Apply Stage-2 Patches (dw-proton)

```bash

# Apply the dw-proton patch set

./scripts/swap-into-crossover.sh

# Rebuild and re-sign

./scripts/swap-into-crossover.sh
codesign --force --deep --sign - /path/to/custom-crossover/CrossOver.app
xattr -drs com.apple.quarantine /path/to/custom-crossover/CrossOver.app
```bash

### Milestone 5: Test and Iterate

```bash

# Test the patched bottle

./scripts/launch-endfield.sh --debugmsg +loaddll,+module

# Verify the game reaches the login screen

# Check for any remaining crashes or warnings

```text

---

## Building & Deployment

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| macOS | 27.0 (Sequoo) or 26.5 (Tahoe) | Minimum for stable operation |
| CrossOver | 26.3.0 or 27.0 preview | Must be the custom-built version |
| Xcode | 15.0+ | For building and signing |
| Python | 3.10+ | Required for some build scripts |

### Building the Custom Wine

```bash

# Step 1: Clone the custom CrossOver source

git clone https://github.com/codeweavers/crossover-wine.git
cd crossover-wine

# Step 2: Configure for 64-bit-only (critical for stage-1 fix)

export CROSSOVER_BUILD=64bit_only
./configure --enable-win32on64 --disable-32bit

# Step 3: Build with parallel jobs

make -j$(nproc)

# Step 4: Package the build

cp -r build/wine64 /path/to/your-crossover-build
```bash

### Creating the Bottle

Once the Wine is built, create a bottle:

```bash

# Navigate to your CrossOver installation

cd /path/to/custom-crossover/

# Create a new bottle

./scripts/create-bottle.sh

# This generates:

# - CrossOver.app (patched)

# - /path/to/your-crossover-build/CrossOver.bottle

# - Configuration files (cxbottle.conf, etc.)

```yaml

### Deployment to Gryphline

The game is distributed via the **Gryphline launcher** (GRYPHLINK):

1. Place the `Arknights_Endfield` bottle in the Gryphline package
2. Launch from the launcher:
  - **Option A:** Use the built-in Gryphline interface
  - **Option B:** Run the bottle directly via Wine

---

## Operational Guidelines

### Graphics Backend Selection

Choose the backend based on your preference:

| Backend | Pros | Cons |
|---------|------|------|
| **D3DMetal** (recommended) | Direct DX11/12 → Metal, lowest latency, DLSS support | Requires native ARM64 CrossOver |
| **DXMT** | Good DX12 support, Metal fallback | Higher CPU usage, less optimized |
| **DXVK + MoltenVK** | Broad compatibility, Vulkan fallback | Additional translation layer, higher overhead |

### Starting the Game

```bash

# From the Gryphline launcher:

# Option 1: Launcher path

# - Opens the game via the built-in interface

# - Handles authentication and login automatically

# Option 2: Direct Wine invocation

./scripts/launch-endfield.sh --force-d3d11

# Option 3: Bottle execution

./bin/wine --bottle Arknights_Endfield/CrossOver.bottle \
    --debugmsg +loaddll,+module,+ntoskrnl,+seh \
    --wait-children
```text

### Performance Tuning

Based on measurements on a 16GB Mac (M4 Pro):

| Setting | Recommendation | Impact |
|---------|---------------|--------|
| **Renderer** | D3DMetal (DX11) | Best performance, DLSS support |
| **DLSS** | ON (Quality) | Improves framerate at cost of quality |
| **MSync** | ON | Reduces stutter, slightly higher power |
| **Resolution** | 1800×1169 (More Space) | Better than 1800×1179 (Default) |

### Memory Management

- **16GB RAM:** Stay within limits; avoid excessive background processes
- **Memory pressure** manifests as a "white screen" freeze when the game loads large asset regions
- **Monitor:** `top` or Activity Monitor for memory usage

---

## Troubleshooting

### Issue: Game fails immediately on launch

**Diagnosis:** The stage-1 exception loop is still present.

**Steps:**
1. Verify the custom Wine is properly built (check `wine -version`)
2. Confirm the int3 spoof is active by checking the Wine debug log
3. Ensure the correct bottle is being used (check `CX_BOTTLE_PATH`)

**Fix:** Rebuild the Wine with the patched `module.c` and re-sign.

### Issue: White screen after login

**Diagnosis:** Graphics backend not selected or failing to initialize.

**Steps:**
1. Check `cxbottle.conf` for the correct `GraphicsBackend` setting
2. Ensure the bottle is not corrupted (rebuild if needed)
3. Try the alternate backend (DXMT or DXVK)

### Issue: Crash on startup after multiple attempts

**Diagnosis:** Possible race condition in the exception handling path.

**Steps:**
1. Increase `MAX_THREADS` in `cxbottle.conf` if needed
2. Try a fresh bottle instance
3. Consider reducing the number of concurrent processes

### Issue: ACE forces quit unexpectedly

**Diagnosis:** The game is hitting the ACE driver error (`msimg32.dll.AlphaBlend` or similar).

**Steps:**
1. Verify the game version is compatible with the current ACE version
2. Ensure the bottle is not corrupted
3. Check for any recent ACE updates that might introduce new issues

---

## Related Documentation

| Document | Topic | Link |
|----------|-------|------|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | ACE anti-cheat integration | [Link] |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | dw-proton patch inventory | [Link] |
| [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) | Wine architecture and bundle layout | [Link] |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Build instructions for CrossOver | [Link] |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Wine swapping and code-signing | [Link] |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | Graphics backends and performance | [Link] |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta compatibility issues | [Link] |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Open risks and uncertainties | [Link] |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | Detailed milestone plan | [Link] |
| [10-milestone-1-results.md](10-milestone-1-results.md) | Initial failure signature | [Link] |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs macOS failure differences | [Link] |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Deep dive into the exception loop | [Link] |
| [13-working-solution.md](13-working-solution.md) | Final working solution overview | [Link] |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Performance benchmarks | [Link] |
| [15-references.md](15-references.md) | Consolidated reference links | [Link] |

---

## Appendix A: Key Code Changes

### A
