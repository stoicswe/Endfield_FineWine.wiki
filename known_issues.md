# Troubleshooting

## Overview

This guide covers common failure scenarios, diagnostic techniques, and optimization strategies for **Arknights: Endfield** on Apple Silicon macOS. The project achieves a successful launch by addressing three interconnected challenges:

1. **Protector fault** – VMProtect/TenProtect anti-tamper (EndfieldBase.dll) causing a crash before ACE even loads
2. **ACE anti-cheat** – The game's anti-cheat system requiring specific environment conditions
3. **Performance** – Memory management on 16GB Macs and ensuring stable gameplay

---

## 1. Common Failure Modes

### 1.1 Protector Crash (Most Critical)

The game's anti-tamper system (VMProtect/TenProtect "tpshell") causes a fatal crash before ACE can initialize. This is the primary blocker on macOS.

**Root Cause:** The `EndfieldBase.dll` (the game's protected anti-debug/tampering layer) encounters an unresolved symbol during execution. The fault manifests as a repeated execute-`c0000005` (access violation) at address `0x6CD268`, triggering a collided unwind loop that exhausts the stack.

**Diagnostic Steps:**

```bash

# 1. Capture the full log with debug messages

./scripts/01-capture-failure.sh --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
  --wait-children --cxapp CrossOver_Endfield_Patch.app

# 2. Monitor the process tree during launch

log stream --predicate 'process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info &
watch -n 2 "ps aux | grep -i endfield"

# 3. Check the actual fault address

cat /tmp/endfield_fail.log | grep -E "(EXCEPTION|ABORT|fault)"
```javascript

**Expected Log Pattern (Failed):**
```javascript
2026-07-14 14:32:01 ERROR EndfieldBase.dll: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
2026-07-14 14:32:01 ERROR EndfieldBase.dll: Collided unwind detected at 0x6CD268
2026-07-14 14:32:01 ERROR EndfieldBase.dll: Stack overflow (virtual_setup_exception)
```javascript

**Resolution Path:**

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Apply the **int3 `KiUser*Dispatcher` spoof** (`dlls/kernel32/module.c`) | Stops the tpshell dispatcher lookup |
| 2 | Ensure `PROTON_ENABLE_INT3_HACK=1` is set for the process | Gates the int3 stub path |
| 3 | Verify the game runs past the 1-frame crash | Protector completes without fault |

**Critical:** The int3 spoof must be applied **before** the game process starts. The `PROTON_ENABLE_INT3_HACK` environment variable gates the conditional compilation in `dlls/kernel32/module.c`.

---

### 1.2 ACE Anti-Cheat Interaction

Once the protector is bypassed, the game attempts to initialize ACE (Anti-Cheat Expert). The game relies on specific environment conditions to avoid detection.

**Known Issues:**
- **Missing `ntoskrnl.exe` exports** – ACE expects certain kernel functions (e.g., `PsGetProcessImageFileName`, `PsGetProcessExitStatus`) to be present
- **Timing sensitivity** – ACE's kernel driver (`ACE-BASE.sys`) has strict timing requirements
- **Architecture constraints** – The game requires x86_64 (via Rosetta 2) on Apple Silicon; native arm64 builds lack the required kernel drivers

**Diagnostic Steps:**

```bash

# 1. Verify ACE driver is loading

wine --version | grep -i ace

# Should show: ACE Base (v1.0+)

# 2. Check for missing exports in the game process

taskset -p $(pgrep -f EndfieldBase) -L | grep -i "ntoskrnl\|PsGet\|PsSet"

# Look for missing symbols in the process list

# 3. Test with explicit environment variables

export PROTOENABLEINT3HACK=1
export PRODUCTNAME="Windows 11 Pro"
./scripts/launch-endfield.sh
```text

**Resolution:**
- Ensure the game runs with **Windows 11 Pro** (or equivalent) as the perceived OS
- The game must be launched through the **Gryphline launcher** (not directly via Wine) to preserve the correct environment variables and anti-cheat handshake
- If using the raw CrossOver Wine, set `PROTOENABLEINT3HACK=1` and `PROTOOSX=1` (for OS version)

---

### 1.3 Memory Pressure (16GB Macs)

On 16GB Macs (M3/M4), memory pressure is the primary cause of instability after the game launches successfully.

**Symptoms:**
- Black screen after login
- Frequent freezes during combat
- Game disconnects mid-match

**Diagnostic Steps:**

```bash

# During gameplay, monitor memory usage

top -b -n 1 | grep -E "(Endfield|Arknights)"|(Mem|cpu)

# Check for swap thrashing

sysctl vm.stat | grep -E "Swap|Active|Committed"

# Identify the culprit: GPTK4/D3DMetal/DX11/DX12

glxinfo | grep -i "OpenGL"  # Should show GPTK4
wineinfo | grep -i "OpenGL"   # CrossOver's OpenGL backend
```yaml

**Optimization Strategies:**

| Strategy | Impact | Configuration |
|----------|--------|---------------|
| **Force DX11** | Reduces GPU memory pressure | `--launch-args "-force-d3d11"` |
| **Force D3DMetal** | Lower memory footprint, better battery life | `--launch-args "-force-d3dmetal"` |
| **Lower texture quality** | Frees VRAM | In-game settings: Texture Quality → Low |
| **Disable DLSS** | Removes DLSS memory overhead | `--launch-args "-disable-dlss"` |
| **Reduce shadow quality** | Significant VRAM savings | In-game: Shadows → Off |

**Example Launch Flags:**

```bash

# Force DX11 (DirectX 11) backend

./scripts/launch-endfield.sh --launch-args "-force-d3d11"

# Force D3DMetal (DirectX 12 → Metal) with ML upscaling

./scripts/launch-endfield.sh --launch-args "-force-d3dmetal -enable-dlss"

# Disable Vulkan/MoltenVK (reduces GPU memory pressure)

./scripts/launch-endfield.sh --launch-args "-disable-vulkan -disable-moltenvkl"
```sql

---

## 2. Graphics Backend Selection

The game supports multiple graphics backends, each with different resource requirements. Choose the appropriate backend based on your hardware and preferences.

### 2.1 D3DMetal (Recommended for Apple Silicon)

**Pros:**
- Direct DX11 → Metal translation (no Vulkan/MoltenVK overhead)
- Better power efficiency on Apple Silicon
- Supports DLSS/DLAA for upscaling
- Most optimized for macOS

**Cons:**
- Requires recent macOS (14+)
- Less mature than Vulkan-based backends

**Configuration:**
```bash

# Launch with D3DMetal (DX11) backend

./scripts/launch-endfield.sh --launch-args "-force-d3dmetal"
```bash

### 2.2 DXVK + MoltenVK (Alternative)

**Pros:**
- Familiar Vulkan workflow
- Good performance on older hardware
- Works on macOS 12+

**Cons:**
- Higher GPU memory usage
- Additional translation overhead

**Configuration:**
```bash
./scripts/launch-endfield.sh --launch-args "-force-dxvk -force-moltenvkl"
```bash

### 2.3 Vulkan (Legacy)

**Pros:**
- Maximum compatibility
- Best performance on older hardware

**Cons:**
- Highest GPU memory consumption
- No DLSS support
- Slower on Apple Silicon

**Configuration:**
```bash
./scripts/launch-endfield.sh --launch-args "-force-vulkan"
```bash

---

## 3. Performance Optimization Guide

### 3.1 Memory Management

On 16GB Macs, memory pressure is the dominant factor affecting stability. Follow these guidelines:

1. **Start with D3DMetal** – lowest memory footprint
2. **Avoid excessive shadows** – reduces VRAM by 40-60%
3. **Disable DLSS** – saves significant memory and improves frame rate
4. **Limit texture resolution** – especially for large environments

```bash

# Example: Minimal memory profile

./scripts/launch-endfield.sh \
  --launch-args "-force-d3dmetal -disable-dlss -shadow-quality=low -texture-quality=medium"
```text

### 3.2 Frame Rate Tuning

| Setting | Effect | Recommendation |
|---------|--------|----------------|
| `FPS Cap` | Limits frame rate to prevent thermal throttling | 60 FPS for smooth gameplay |
| `DLSS Quality` | Upscales at cost of compute | Low for maximum performance |
| `Shadow Distance` | Controls environment lighting complexity | 500m for mobile-like performance |
| `Post-Processing` | Bloom, motion blur, depth of field | Turn off for best performance |

### 3.3 Thermal Management

Apple Silicon maintains thermal limits aggressively. If the system throttles:

- Reduce in-game resolution
- Lower shadow quality
- Close background applications
- Allow longer cooldowns between battles

---

## 4. Debugging Workflow

### 4.1 Complete Diagnostic Script

```bash

# !/bin/bash

# diagnose_endfield.sh - Comprehensive diagnostics

echo "=== System Info ==="
uname -m
sw_versions
sysctl -n machdep.cpu.brand_string

echo ""
echo "=== Wine Version ==="
wine --version

echo ""
echo "=== Process Tree ==="
ps aux | grep -i endfield | grep -v grep

echo ""
echo "=== Memory Usage ==="
free -h
top -b -n 1 | grep -E "(Endfield|Arknights)"

echo ""
echo "=== Log Analysis ==="
if [ -f "/tmp/endfield_log.txt" ]; then
    cat "/tmp/endfield_log.txt" | grep -E "(FAILURE|FAILED|ABORT|FAULT)" | tail -50
fi

echo ""
echo "=== Launch Attempt ==="
./scripts/launch-endfield.sh --launch-args "-force-d3dmetal" 2>&1 | tee launch.log
```javascript

### 4.2 Post-Mortem Analysis

When the game crashes, examine the log for these indicators:

| Error Type | Likely Cause | Fix |
|------------|--------------|-----|
| `EXCEPTION_ACCESS_VIOLATION (c0000005)` | Protector fault (EndfieldBase.dll) | Apply int3 spoof, set `PROTOENABLEINT3HACK=1` |
| `unimplemented function ntoskrnl.exe.<X>` | Missing kernel export | Ensure `PROTOENABLEINT3HACK=1` and correct OS version |
| `Stack overflow` | Protector loop (collided unwind) | Same as above |
| `Vulkan context lost` | Insufficient VRAM | Lower texture/mesh quality |
| `Out of memory` | Too many assets loaded | Reduce asset density, close background apps |

---

## 5. Platform-Specific Considerations

### 5.1 macOS vs Linux Differences

| Aspect | macOS (CrossOver) | Linux (Proton) |
|--------|---------------------|-----------------|
| Protector | VMProtect/TenProtect (EndfieldBase.dll) | Similar but different implementation |
| Kernel Drivers | ACE-BASE.sys (kernel module) | ACE-TRP (kernel module) |
| Graphics | D3DMetal (primary), DXMT, DXVK | DXVK, Vulkan, MoltenVK |
| Memory Model | Unified Memory (shared) | Separate heap per process |
| Anticheat | Custom (ACE) | Custom (ACE) |

**Key Difference:** The macOS protector fault occurs **before** ACE initialization. The Linux version typically fails later during ACE startup due to missing kernel exports. This explains why the same game works on Linux but fails on macOS.

### 5.2 Apple Silicon Specifics

- **Rosetta 2 translation** introduces latency that can exacerbate timing-sensitive anti-cheat checks
- **Unified memory** means the game cannot distinguish between system RAM and GPU memory, complicating memory allocation strategies
- **Power management** is aggressive; the game may throttle under sustained load

---

## 6. Troubleshooting Checklist

### Before Launch

- [ ] Verify CrossOver version (26.3.0 or 27.0 preview)
- [ ] Confirm `PROTOENABLEINT3HACK=1` is set for the process
- [ ] Ensure the correct OS version is presented (Windows 11 Pro)
- [ ] Disable unnecessary features (DLSS, high shadow quality)
- [ ] Close background applications (browser tabs, video streaming)

### At Launch

- [ ] Observe the first 30 seconds for crashes
- [ ] Check for `EXCEPTION_ACCESS_VIOLATION` in logs
- [ ] If crash occurs, immediately capture the full log
- [ ] If crash persists, try with `PROTOOSX=1` (OS version hint)

### After Launch

- [ ] Monitor memory usage during gameplay
- [ ] Watch for black screens or freezes
- [ ] If freezing occurs, reduce graphics settings
- [ ] If crash occurs, restart the process and re-examine logs

---

## 7. Known Limitations

- **Protector fault is platform-specific** – The int3 spoof only works on macOS with CrossOver's specific Wine implementation. Linux may require different fixes.
- **Memory pressure is unavoidable on 16GB systems** – The game is designed for higher-end hardware; performance degradation is expected.
- **ACE anti-cheat is strict** – The game may refuse to launch if the environment doesn't meet its requirements (correct OS version, correct CPU architecture, etc.)

---

## 8. Related Documentation

- [Installation & Setup](installation.md) – Full requirements and build instructions
- [Graphics Performance](graphics-performance.md) – Detailed graphics backend comparison
- [Troubleshooting Deep Dive](troubleshooting.md) – This guide
- [Building the Patched Wine](04-building-crossover-wine.md) – Wine compilation and patching
- [ACE Integration](01-ace-anticheat-and-endfield.md) – Anti-cheat system architecture

---

**Summary:** The primary path to a working build is:

1. **Apply the int3 `KiUser*Dispatcher` spoof** to bypass the protector
2. **Ensure `PROTOENABLEINT3HACK=1`** is set for the game process
3. **Choose D3DMetal** as the primary graphics backend for optimal performance on Apple Silicon
4. **Manage memory carefully** on 16GB Macs—reduce textures, shadows, and DLSS
5. **Monitor logs** after each launch to identify remaining issues

Following this checklist systematically eliminates the majority of common failure modes and leads to a stable, playable experience.
