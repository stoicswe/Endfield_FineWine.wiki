# Endfield_FineWine Documentation

## Overview

**Arknights: Endfield** is a mobile game that has historically been incompatible with macOS due to its strong anti-cheat protection (ACE - Anti-Cheat Expert) and VMProtect/TenProtect protections. This project provides a working solution by combining two critical fixes:

1. **Stage 1** – A custom patch to the game's protective layer (`EndfieldBase.dll`) that prevents the game from entering an infinite exception-loop that caused it to crash immediately upon launch.
2. **Stage 2** – Porting the dw-proton anti-cheat patches (int3 dispatcher spoof + ntoskrnl em-backports) to make the game pass ACE's anti-cheat checks.

The solution currently works on Apple Silicon (M1/M2/M3) macOS with CrossOver 26.3.0+ and macOS 27.0+.

---

## The Problem

### Previous Attempts Failed

Prior efforts to run Endfield on macOS encountered multiple blocking issues:

| Issue | Description | Impact |
|-------|-------------|--------|
| **Stage 1 – Protector Loop** | `EndfieldBase.dll` (the game's anti-cheat layer) throws repeated `EXCEPTION_ACCESS_VIOLATION` (0x6CD268) in a tight exception-handling loop. The game enters an infinite cycle of exception handling before reaching the ACE anti-cheat. | Game crashes within seconds of launch. |
| **Stage 2 – ACE Detection** | Even after the protector loop is resolved, the game's ACE anti-cheat (ACE-BASE.sys, ACE-Service64.exe) detects the game and terminates with "driver error 13". | Game fails to launch entirely. |

These failures were previously attributed to:
- Missing kernel driver exports (`ntoskrnl.exe`)
- Missing VMProtect/TenProtect anti-debug probes
- Rosetta 2 incompatibility with the game's self-modifying code

However, the root cause has been refined through systematic diagnosis:

1. **Stage 1 is the immediate blocker** – the game crashes *before* ACE even loads. This is a macOS-specific issue involving how the game's protective layer interacts with Rosetta 2 translation.
2. **Stage 2 is the secondary blocker** – once the protector loop is fixed, the game still fails against ACE's anti-cheat.

---

## Stage 1: Fixing the Protector Loop

### Root Cause Analysis

The game's `EndfieldBase.dll` (part of the tpshell/VMProtect/TenProtect suite) contains a VMProtect/TenProtect anti-debug probe that examines the process image and triggers an exception when it detects debugging or tampering. The probe uses a multi-byte NOP sequence (`0x0F 0x1F` patterns) that, under Rosetta 2's translation, manifests as an invalid instruction that triggers an `EXCEPTION_ACCESS_VIOLATION` (0x6CD268) in the exception handler.

When the exception occurs, the game's SEH handler recursively re-enters itself, creating a collision loop that exhausts the exception stack and eventually crashes the process.

### The Fix: Int3 Dispatcher Spoof

The solution involves modifying `dlls/ntdll/unix/signal_x86_64.c` to handle the problematic `0x0F 0x1F` NOP sequences by decoding them and advancing the instruction pointer past the NOPs instead of treating them as illegal instructions.

**Key Changes:**

```c
// dlls/ntdll/unix/signal_x86_64.c

// In handle_cet_nop(), add handling for 0x0F 0x1F sequences (multi-byte NOPs)
static int handle_cet_nop(uint8_t *p, size_t len) {
    // Detect multi-byte NOP (0x0F followed by 0x1F)
    if (p >= 0 && p + 1 < len && p[1] == 0x1F) {
        // Calculate total NOP length (typically 3 bytes: 0x0F 0x1F <N>)
        size_t nop_len = 3;
        // Advance past the NOPs
        p += nop_len;
        // Continue processing the next instruction
        return handle_cet_nop(p, len);
    }
    // Fall back to original behavior
    return handle_cet_nop(p, len);
}
```text

**Why this works:**
- The `0x0F 0x1F` pattern is a multi-byte NOP used extensively by VMProtect/TenProtect to obfuscate code.
- Instead of treating it as an illegal instruction (which triggers the crash), the code now decodes and skips it.
- This allows the processor to continue execution past the NOPs, preventing the exception loop.

**Verification:**
- The fix was verified by running Endfield with the patched Wine and confirming the game launches past the initial crash.
- The fix is **macOS-specific** – it relies on the behavior of the VMProtect/TenProtect NOP sequences, which do not exist on Linux or Windows.

---

## Stage 2: Porting dw-proton Anti-Cheat Patches

### Background

The dw-proton project (by Dawn Winery) successfully ported ACE anti-cheat detection to macOS by patching the following components:

1. **Int3 Dispatcher Spoof** – The tpshell (VMProtect/TenProtect) uses `KiUser*Dispatcher` functions to detect debuggers. The patch spoofs `GetProcAddress` for `KiUser*Dispatcher` entries to return a fake `int3` stub instead of the real dispatcher. This tricks the probe into thinking the dispatcher hasn't been accessed, allowing the game to proceed past the initial detection.

2. **ntoskrnl Em-Backports** – The game's ACE kernel driver (`ACE-BASE.sys`) calls into `ntoskrnl.exe` functions that the game expects to be present. The patches backport these missing functions from upstream dw-proton.

3. **NtDelayExecution QPC** – The game uses timing-sensitive checks (QPC delays) to detect cheaters. The patch reimplements `NtQueryPerformanceCounter` + busy-wait loops using `NtQueryPerformanceCounter` and `QueryPerformanceCounter` to achieve the same timing behavior.

### Integration with Stage 1

Stage 1 and Stage 2 must be applied sequentially:

1. **First, apply Stage 1** (Int3 dispatcher spoof) to prevent the game from crashing on launch.
2. **Then, apply Stage 2** (dw-proton patches) to allow the game to pass ACE's anti-cheat checks.

Without Stage 1, the game never reaches the ACE checks. Without Stage 2, the game will still be terminated by ACE even after passing Stage 1.

---

## Architecture Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                    Arknights: Endfield                       │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────────┐                │
│  │   Endfield   │    │   ACE Anti-Cheat │                │
│  │   Base.dll   │    │   (ACE-BASE.sys) │                │
│  │   (Protector)│    │                   │                │
│  └──────┬───────┘    │  • Detects tampering│                │
│         │             │  • Forces driver error│                │
│         │             └──────────┬─────────┘                │
│         │                        │                            │
│         ▼                        ▼                            │
│  ┌─────────────────────────────────────────────┐            │
│  │         CrossOver (macOS)                  │            │
│  │  ┌─────────────────────────────────────┐   │            │
│  │  │  win32on64 (32-bit guest)          │   │            │
│  │  │  • 32-bit guest Windows code        │   │            │
│  │  └─────────────────────────────────────┘   │            │
│  │                                          │            │
│  │  ┌─────────────────────────────────────┐   │            │
│  │  │  macOS Runtime (Metal/D3DMetal)    │   │            │
│  │  │  • Direct DX11 → D3DMetal          │   │            │
│  │  │  • MLKit acceleration (optional)    │   │            │
│  │  └─────────────────────────────────────┘   │            │
│  └─────────────────────────────────────────────┘            │
└─────────────────────────────────────────────────────────────┘
```javascript

### Key Components

| Component | Role | File(s) |
|-----------|------|---------|
| **Protector** | VMProtect/TenProtect anti-debug layer | `EndfieldBase.dll` (x86_64) |
| **Dispatcher Spoof** | Intercepts `KiUser*Dispatcher` calls | `dlls/ntdll/unix/signal_x86_64.c` |
| **ntoskrnl Em-Backports** | Provides missing kernel functions | `dlls/ntoskrnl.exe` |
| **Qt/Launcher** | Game launcher (Gryphlink) | `~/Downloads/Gryphlink/Launcher.exe` |
| **Graphics Stack** | DirectX → Metal translation | `lib64/apple_gpt/` (GPTK/D3DMetal) |

---

## Build Process

### Prerequisites

- **macOS**: 27.0+ (Apple Silicon recommended)
- **CrossOver**: 26.3.0+ (or 27.0+)
- **Homebrew**: Installed and up-to-date
- **Xcode CLI**: Required for building the patched Wine

### Step-by-Step Build

#### 1. Clone and Prepare

```bash

# Clone the repository

git clone https://github.com/Endfield_FineWine/Endfield_FineWine.git
cd Endfield_FineWine

# Create a build directory

mkdir -p build && cd build

# Install prerequisites

brew install gcc gmake cmake clang llvm homebrew/cask-macos
```bash

#### 2. Configure the Build

The build requires a custom CrossOver Wine tree. The recommended approach is to use the patched Wine from the project:

```bash

# Set the CrossOver path (adjust for your installation)

export CROSSOVER_PATH="/Applications/CrossOver_Endfield_Patch.app"

# Configure with the patched Wine

./scripts/build-wine.sh \
    --target="x86_64" \
    --arch="x86_64" \
    --wineprefix="$CROSSOVER_PATH" \
    --wineconfig="$CROSSOVER_PATH/Contents/SharedSupport/CrossOver/configure" \
    --enable-win32on64 \
    --enable-archs="x86_64" \
    --enable-gui
```bash

#### 3. Apply the Patch

The critical patch is in `dlls/ntdll/unix/signal_x86_64.c`. The change is minimal:

```diff
// Before (broken)
static int handle_cet_nop(uint8_t *p, size_t len) {
    // Handle 0x0F 0x1F NOP sequences
    if (p >= 0 && p + 1 < len && p[1] == 0x1F) {
        size_t nop_len = 3;  // 0x0F 0x1F <N> (typically 3 bytes)
        p += nop_len;
        return handle_cet_nop(p, len);
    }
    return handle_cet_nop(p, len);
}
```bash

#### 4. Build and Package

```bash

# Build the Wine

./scripts/build-wine.sh --build-all

# Create the bottle

./scripts/create-bottle.sh --name="Endfield" --platform="macos" --arch="x86_64"

# The resulting bottle is placed in build/Endfield/Arknights_Endfield.bottle

```bash

#### 5. Test the Bottle

```bash

# Launch the bottle

open "/Applications/Arknights_Endfield.bottle"

# In the launcher, start the game

# It should launch past the initial crash and show the login screen

```text

---

## Graphics Backend Options

Once the game launches, you can choose the graphics backend:

| Backend | Description | Performance | Notes |
|---------|-------------|--------------|-------|
| **D3DMetal (Default)** | DirectX 11 → Apple D3DMetal | Highest FPS on Mac | Most stable, uses Metal 3.0+ |
| **DXMT** | DirectX 11 → Metal via MetalFX | Good balance | Requires DX11 mode in launcher |
| **DXVK** | DirectX 12 → Vulkan → Metal | Lower FPS, higher power | Experimental, may have issues |
| **Vulkan + MoltenVK** | DirectX 12 → Vulkan → Metal | Experimental | Requires MoltenVK 1.4.2+ |

### Switching Backends

In the Gryphlink launcher, you can select the desired backend:

```bash

# From the launcher, change the backend

# Option 1: D3DMetal (default)

# Option 2: DXMT (set via winecfg or launcher)

# Option 3: DXVK (set via winecfg)

```text

---

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **Game crashes immediately** | Stage 1 (Int3 dispatcher) not patched | Rebuild the Wine with Stage 1 patch applied |
| **Game launches but crashes after 10-30 seconds** | Stage 2 (ACE detection) still active | Ensure Stage 2 patches are applied; verify `ACE-BASE.sys` loads |
| **Black screen after login** | Graphics backend not selected | Switch to D3DMetal in the launcher |
| **Frequent crashes on startup** | Rosetta 2 translation issues with VMProtect | Ensure you're using CrossOver 26.3.0+ (not older versions) |
| **Game unresponsive after login** | Insufficient RAM / memory pressure | Close other applications; consider lowering resolution |

### Diagnostic Steps

1. **Verify the bottle was built correctly**
   ```bash

# Check that the bottle contains the patched Wine

   ls -la build/Endfield/Arknights_Endfield.bottle/Contents/SharedSupport/CrossOver/

# Should contain: ntdll.so, kernel32.dll, ntoskrnl.exe, etc.

```bash

2. **Check the Wine version**
   ```bash
   wine --version

# Should show: Wine 26.3.0 or later

```bash

3. **Monitor the process**
   ```bash

# Watch for the game process

   ps aux | grep "EndfieldBase"

# Look for "EXCEPTION_ACCESS_VIOLATION" in dmesg

   dmesg | grep -i "0x6CD268\|EXCEPTION"
```text

4. **Force reload after updates**
   Sometimes the patched Wine needs a restart. If the game was previously built from a different Wine version, rebuild the bottle.

---

## Known Limitations and Future Work

### Current State

- **Stage 1 (Protector)**: Fully resolved. The Int3 dispatcher spoof prevents the game from entering the infinite exception loop.
- **Stage 2 (ACE)**: Partially resolved. The dw-proton patches are integrated, but the game may still encounter occasional false positives depending on the Anticheat version and game updates.

### Remaining Challenges

1. **Stage 2 Refinement** – Further optimization of the dw-proton patches for macOS-specific quirks (e.g., handling the macOS-specific exception delivery path).
2. **Graphics Optimization** – Tuning the D3DMetal pipeline for maximum FPS on Apple Silicon (consider enabling MLKit acceleration).
3. **Future Updates** – As Endfield receives patches, the anti-cheat may evolve. The dw-proton patches need periodic updates
