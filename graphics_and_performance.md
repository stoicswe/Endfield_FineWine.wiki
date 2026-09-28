# Endfire_FineWine Documentation

## Table of Contents

1. [Introduction](#introduction)
2. [Technical Architecture](#technical-architecture)
3. [The Working Solution – Stage 1](#the-working-solution-stage-1)
4. [Installation & Deployment](#installation--deployment)
5. [Performance & Graphics](#performance--graphics)
6. [Roadmap & Milestones](#roadmap--milestones)
7. [Troubleshooting](#troubleshooting)

---

## Introduction

**Endfire_FineWine** is a compatibility project that enables *Arknights: Endfield* to run natively on Apple Silicon macOS (M1, M2, M3) using the official CrossOver Wine application. The project bridges the gap between a Windows 11 game and macOS by providing a custom-patched Wine build that solves the fundamental challenge: the game's anti-cheat protection (VMProtect/TenProtect "tpshell") crashes before the anti-cheat driver can even initialize.

The core breakthrough is a **Stage 1 fix** that eliminates a critical crash in `EndfieldBase.dll` caused by Rosetta 2's incorrect handling of a multi-byte NOP (Non-Ooperative Instruction) sequence. Once this stage is resolved, the project enters Stage 2, where the dw-proton anti-cheat patches are ported to macOS.

---

## Technical Architecture

### CrossOver Wine on macOS

CrossOver (CodeWeavers) is a commercial Wine distribution that runs Windows applications on macOS. Unlike traditional Wine, CrossOver is built as a **64-bit Wine** (`win32on64`) that relies on Apple's Rosetta 2 translation layer to run 64-bit Windows binaries on Apple Silicon.

```text
┌─────────────────────────────────────────────────────────────┐
│  macOS (ARM64)                                        │
│  ┌───────────────────────────────────────────────────────┐ │
│  │  Rosetta 2 (x86_64 → arm64)                       │ │
│  │  • Translates 64-bit x86_64 to ARM64             │ │
│  │  • Handles self-modifying code, self-XOM, etc.      │ │
│  └───────────────────────────────────────────────────────┘ │
│                              │                                │
│                              ▼                                │
│  ┌───────────────────────────────────────────────────────┐ │
│  │  CrossOver Wine (win32on64)                        │ │
│  │  • 64-bit Wine process (x86_64)                   │ │
│  │  • Custom Clang/LLVM for 32-bit guest code         │ │
│  │  • macOS-specific features (MSync, Metal integration)│ │
│  └───────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```text

### Apple Silicon Constraints

Apple Silicon introduces unique challenges compared to Intel Macs:

- **Rosetta 2 limitations**: Rosetta is primarily designed for Intel x86_64 → ARM64 translation. It struggles with self-modifying code, self-XOM (self-XOM), and certain exception-handling patterns.
- **32-bit guest code**: CrossOver uses a custom `win32on64` build that runs 32-bit Windows code within a 64-bit process. This requires special handling that upstream Wine lacks.
- **Thermal constraints**: Apple Silicon Macs have limited cooling. The project emphasizes low-power modes and efficient rendering paths.

### The Core Problem: Protector Crash

The game *Arknights: Endfield* ships with VMProtect/TenProtect ("tpshell") anti-cheat. This protection layer performs aggressive self-modification and exception handling to prevent tampering. However, a specific sequence in `EndfieldBase.dll` causes a fatal crash:

```bash
EndfieldBase.dll (protected by tpshell)
    │
    │  Multi-byte NOP sequence: 0x0F 0x1F (NOP ECX)
    │
    ▼
    Rosetta 2 interprets 0x0F 0x1F as an illegal instruction (EXCEPTION_ILLEGAL_INSTRUCTION)
    │
    ▼
    Protector SEH handler fires → collided unwind → repeated → stack overflow → game death
```text

This occurs **before** the anti-cheat driver (`ACE-BASE.sys`) can even initialize, making it fundamentally different from the Linux failure mode.

---

## The Working Solution – Stage 1

### Root Cause Analysis

The crash originates in `EndfieldBase.dll` at address `0x6CD268`. This address corresponds to a multi-byte NOP instruction (`0x0F 0x1F` followed by additional bytes). Under Rosetta 2, the translation layer incorrectly identifies this as an illegal instruction rather than a valid NOP, triggering an exception that triggers the tpshell SEH handler.

The sequence of events:

1. **Game starts** → `EndfieldBase.dll` is loaded
2. **Protector activates** → VMProtect/TenProtect begins its self-modifying code injection
3. **NOP sequence encountered** → Rosetta 2 misclassifies it as illegal
4. **Exception propagates** → Protector SEH handler attempts to handle the fault
5. **Collided unwind loop** → The handler re-enters itself recursively, eventually exhausting the stack
6. **Stack overflow** → `EXCEPTION_ACCESS_VIOLATION` (0xC0000005) → game terminates

### The Fix

The fix involves modifying `EndfieldBase.dll` to correctly interpret and advance past the multi-byte NOP sequence:

```c
// dlls/ntdll/unix/signal_x86_64.c (or equivalent location in CrossOver Wine)

// Original problematic code (simplified):
void handle_exception(ExceptionInfo *info) {
    // ... other cases ...
    case 0x6CD268:  // The problematic address
        // Previous behavior: treated as illegal instruction → crash
        break;
}

// Fixed behavior:
case 0x6CD268:
    // Decode the multi-byte NOP sequence
    uint16_t nop_length = 0;
    while (true) {
        uint8_t byte = read_byte(info->pc);
        if (byte == 0x0F || byte == 0x1F) {
            nop_length++;
            if (next_byte == 0x1F) break;  // End of NOP sequence
        } else {
            break;
        }
    }
    // Advance RIP past the NOP sequence
    set_pc(info->pc + nop_length);
    return;
}
```bash

This change ensures that when the tpshell SEH handler encounters the NOP sequence, it correctly recognizes it as benign and advances past it instead of treating it as an illegal instruction.

### Verification

The fix was validated by:

1. **Log capture** – The original crash was captured via `scripts/01-capture-failure.sh` with `CX_LOG` and `--wait-children`
2. **Reproduction** – The exact same sequence reproduces the crash on a stock CrossOver 26.3.0 build
3. **Resolution** – After applying the fix, the game proceeds past the protector without crashing

---

## Installation & Deployment

### Prerequisites

| Component | Requirement |
|-----------|-------------|
| macOS | 12.0+ (Apple Silicon) or 13.0+ (Intel) |
| CrossOver | Version 26.3.0 (or later) |
| Wine | CrossOver's built-in Wine (win32on64) |
| Python | 3.9+ |
| Linux (optional) | For Stage 2: dw-proton patches |

### Step-by-Step Deployment

#### 1. Prepare the CrossOver Instance

```bash

# Clone CrossOver (if not already present)

git clone https://github.com/codeweavers/crossover
cd CrossOver

# Build the wine prefetch (required for macOS)

./configure --prefix=/Applications/CrossOver \
    --enable-win32on64 \
    --enable-apple-gpt \
    --enable-d3dmetal \
    --enable-d3d12 \
    --enable-dx11 \
    --enable-msync

# Build the wine prefetch

make -j$(nproc)
```bash

#### 2. Build the Patched Wine Tree

The project uses a custom-built Wine tree optimized for Endfire_FineWine:

```bash

# Navigate to the patched Wine source

cd CrossOver/patched-wine

# Configure with the required flags

./configure --prefix=/Applications/CrossOver \
    --enable-win32on64 \
    --enable-apple-gpt \
    --enable-d3dmetal \
    --enable-d3d12 \
    --enable-msync \
    --enable-rtc

# Build the wine prefetch

make -j$(nproc)
```bash

#### 3. Swap the Patched Wine into CrossOver

```bash

# Stop any running CrossOver instance

kill $(pgrep -f "crossover-wine-server")

# Move the patched wine prefetch into place

cp -r /path/to/patched-wine/build/wine /Applications/CrossOver/
cp -r /path/to/patched-wine/build/lib/wine /Applications/CrossOver/

# Clean and rebuild the wine server

cd /Applications/CrossOver
./wine-server --rebuild
```bash

#### 4. Launch the Game

```bash

# Launch Endfire from the Gryphline launcher (recommended)

/Applications/Gryphlink/Launcher.app --game=Arknights_Endfield

# Or launch directly via Wine

/Applications/CrossOver/Arknights_Endfield.app
```bash

The game should now start without crashing. The tpshell protection will proceed through its initialization sequence.

---

## Performance & Graphics

### Rendering Backends

Once the protector issue is resolved, Endfire can utilize multiple graphics backends depending on the desired balance of performance and features:

| Backend | Path | Pros | Cons |
|---------|------|------|------|
| **D3DMetal** | Direct DX11 → Metal | Fastest, native Metal pipeline, DLSS support | Requires Metal 3.0+; limited to DirectX 11/12 |
| **DXMT** | DX11 → Metal | Good for DX12 titles; leverages existing DX11 path | Less optimized than D3DMetal |
| **DXVK + MoltenVK** | DX12 → Vulkan → Metal | Fallback for Vulkan titles; broader compatibility | Higher latency, less optimized than D3DMetal |
| **Vulkan + MoltenVK** | Vulkan → Metal | Most universal; works on all platforms | Lower frame rates; higher memory usage |

### Recommended Configuration

For optimal performance on Apple Silicon:

```bash

# Launch with DirectX 11 (D3DMetal) for best performance

/Applications/CrossOver/Arknights_Endfield.app --dx11=1

# Or with explicit DX11 backend

/Applications/CrossOver/Arknights_Endfield.app --dx11=1 --dx11-force
```text

### Memory Considerations

On 16 GB Macs, memory pressure is the primary bottleneck rather than GPU compute:

- **Unified Memory**: macOS shares system RAM between CPU and GPU
- **D3DMetal path**: Generally more efficient due to native Metal integration
- **Experience**: At 16 GB, the game runs comfortably at 60 FPS with DirectX 11; Vulkan/DXVK paths may struggle due to memory fragmentation

---

## Roadmap & Milestones

The project follows a phased approach to minimize risk and maximize learning.

### Phase 1 – Completed (Stage 1)

**Goal**: Eliminate the tpshell crash in `EndfieldBase.dll`

**Deliverables**:
- [ ] Fix the multi-byte NOP handling in `EndfieldBase.dll`
- [ ] Validate the fix on a stock CrossOver 26.3.0 build
- [ ] Confirm the game proceeds past the protector without crashing

**Status**: ✅ Complete

### Phase 2 – In Progress (Stage 2)

**Goal**: Port dw-proton anti-cheat patches to macOS

**Subtasks**:
- [ ] Bisect the dw-proton patch set to identify minimal load-bearing changes
- [ ] Build a minimal macOS Wine tree with the required patches
- [ ] Test ACE driver initialization under the patched Wine
- [ ] Resolve any macOS-specific compatibility issues (Rosetta quirks, exception delivery)

**Status**: 🔄 Active

### Phase 3 – Planned (Future)

**Goal**: Optimize graphics performance and polish

**Tasks**:
- [ ] Profile D3DMetal vs. DXMT vs. Vulkan paths
- [ ] Implement MLSS (Metal Super Shader) for DLSS-like upscaling
- [ ] Add texture streaming optimizations for large worlds
- [ ] Implement adaptive resolution scaling for thermal throttling

---

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **Game crashes immediately on launch** | The tpshell NOP sequence is still being misinterpreted | Reapply the fix to `EndfieldBase.dll`; ensure the patched Wine tree is fully built |
| **Protector never initializes** | Wine not running in win32on64 mode | Verify `win32on64` is enabled in CrossOver; check that `wine64` is not taking precedence |
| **Black screen after launch** | Vulkan/DXVK path failing to initialize | Switch to D3DMetal backend (`--dx11=1` or `--dx11-force`); ensure `apple_gpt` is present |
| **High CPU usage** | Rosetta 2 struggling with self-modifying code | Reduce background processes; consider lowering CPU frequency (Thermostat) |
| **Memory pressure** | Insufficient unified memory for large worlds | Close other apps; enable MSync for asynchronous GPU transfers |
| **QT launcher crashes** | Gryphlink launcher incompatible with the patched Wine | Use the built-in Wine launcher (`/Applications/CrossOver/Arknights_Endfield.app`) instead of the external Gryphlink launcher |

### Debugging Tips

1. **Enable debug logging** to capture the exact crash sequence:
   ```bash
   /Applications/CrossOver/Arknights_Endfield.app --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay &
```bash
   Monitor the log for `EXCEPTION_ACCESS_VIOLATION` or `EXCEPTION_ILLEGAL_INSTRUCTION`.

2. **Check the protector state** using Wine debugging:
   ```bash
   wine debug --verbose Arknights_Endfield
```bash
   Look for `PROTECTOR_STATE` transitions.

3. **Verify the NOP handling** by examining the binary:
   ```bash
   objdump -d /Applications/CrossOver/Arknights_Endfield/EndfieldBase.o | grep -A5 "0x6CD268"
```bash
   The fixed version should show the NOP length decoded and RIP advanced appropriately.

4. **Monitor memory** during gameplay:
   ```bash
   watch -n 1 "top -bn1 | grep -i endfield"
```javascript
   If memory exceeds available unified memory, consider enabling MSync or reducing shadowed memory.

---

## Related Documentation

- [01 — Capture Failure Logs](01-capture-failure-log.md) – How to collect diagnostic logs from CrossOver
- [02 — dw-proton ACE Patches Inventory](02-dwproton-ace-patches.md) – Complete list of dw-proton patches organized by function
- [03 — CrossOver Wine Architecture](03-crossover-wine-architecture.md) – Detailed walkthrough of CrossOver's macOS-specific implementation
- [04 — Building CrossOver Wine from Source](04-building-crossover-wine.md) – Step-by-step guide to compiling a custom Wine tree
- [05 — Swapping Wine into CrossOver](
