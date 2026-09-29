# Endfield_FineWine Troubleshooting Guide

## Table of Contents

1. [Overview & Scope](#overview--scope)
2. [Prerequisites & System Requirements](#prerequisites--system-requirements)
3. [Common Error Messages & Immediate Solutions](#common-error-messages--immediate-solutions)
4. [Diagnostic Procedures & Log Analysis](#diagnostic-procedures--log-analysis)
5. [Installation & Configuration](#installation--configuration)
6. [Runtime & Performance Problems](#runtime--performance-problems)
7. [Environment & Integration Issues](#environment--integration-issues)
8. [Debugging Workflow](#debugging-workflow)
9. [Escalation & Support Contacts](#escalation--support-contacts)

---

## 1. Overview & Scope

**Endfield_FineWine** is a patch that enables *Arknights: Endfield* to run on Apple Silicon macOS via CrossOver Wine. The project has achieved **stable operation** on macOS 27.0 with CrossOver 26.3.0, but faces persistent issues that prevent reliable launch.

**Primary Blocker (Stage 1)**: A recursive exception handler loop in `EndfieldBase.dll` (the tpshell/VMProtect anti-cheat layer) causes a stack overflow before the anti-cheat even loads. This is **platform-specific to macOS** and unrelated to the Linux dw-proton patches.

**Secondary Blocker (Stage 2)**: The dw-proton anti-cheat patches (int3 dispatcher spoof, ntoskrnl em-backports) are required for Linux compatibility but have not yet been successfully ported to macOS Wine.

---

## 2. Prerequisites & System Requirements

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|--------|
| **macOS** | 12.6 (macOS 12 Monterey) | 13.0 (Sonoma) or 14.5 (Sequoia) | The project requires macOS 13+; 14+ recommended for better performance |
| **Apple Silicon** | M1/M2/M3 (ARM64) | M4 (24GB+) | The project relies on Rosetta 2 translation; Intel Macs are unsupported |
| **CrossOver** | 26.3.0 (build 26.3.0) | 27.0+ (native arm64) | Must be the latest stable build; 27.0+ includes native arm64 support |
| **Wine** | 11.0+ (crossOver includes Wine 11) | 11.2+ | The Wine version bundled with CrossOver must be recent enough |
| **CPU** | Apple M1/M2/M3 (Rosetta 2) | M4 (24GB+) | Higher memory capacity reduces memory-pressure freezes |

**Critical**: The project is **not compatible with Intel Macs** (no Rosetta 2 support). Intel Macs will not run this build.

---

## 3. Common Error Messages & Immediate Solutions

### 3.1. "Force Quit" / Crash on Launch

**Error Message**
```javascript
Arknights: Endfield crashed with exit code 1
Arknights: Endfield crashed with exit code 1
...
wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

**Immediate Solutions**

1. **Switch to DX11/DX12 (DirectX 11)**
  - The game's default renderer attempts DX12 → Vulkan → MoltenVK. This path is unstable on macOS.
  - **Solution**: Launch with `--force-d3d11` or use the Gryphlink launcher's "Launch with DirectX 11" option.
  - Command: `CXR/bin/wine --bottle <bottle> --force-d3d11`

2. **Force DXVK/MoltenVK (Experimental)**
  - Some users report successful launches with DXVK enabled (D3D12 → Vulkan → Metal).
  - **Solution**: Launch with `--force-vulkan` or `--force-dxvk`. This path is less stable but may work on some configurations.

3. **Disable Vulkan/MoltenVK**
  - If the game runs in a "black screen" state, try disabling the experimental path:
```yaml
   CXR/bin/wine --bottle <bottle> --no-vulkan --no-dxvk
```html

### 3.2. "Driver Error 13" / "ACS" (Anti-Cheat)

**Error Message**
```yaml
ACE-BASE.sys: Driver error 13: ACS detected suspicious activity
Arknights: Endfield crashed immediately upon launch
```yaml

**Immediate Solutions**

1. **Verify the bottle is correctly configured**
  - Ensure `cxbottle.conf` has `[EnvironmentVariables]` section set to `CX_BOTTLE_PATH="Arknights_Endfield"`.
  - Confirm the bottle path is correct: `~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield/`

2. **Clear Wine cache**
  - Delete the old bottle: `rm -rf ~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield`
  - Rebuild the bottle from scratch using `scripts/swap-into-crossover.sh`

3. **Reset the bottle**
  - Delete the bottle folder and let `swap-into-crossover.sh` recreate it from the CrossOver build.

### 3.3. Memory Pressure / Freezing

**Error Message**
```javascript
Arknights: Endfield hung (frozen) after loading
Arknights: Endfield hung (frozen) after loading
...
FREE_MEMORY: 0.0%
```text

**Immediate Solutions**

1. **Reduce in-game settings**
  - Lower resolution (Max Resolution: 1600×900)
  - Reduce shadow quality, texture quality, and shadow distance
  - Disable DLSS/DLAA (if available)
  - Turn off MSync (use native Metal sync)

2. **Close background applications**
  - macOS memory pressure is severe on 16GB systems. Close all non-essential apps before launching.

3. **Increase swap usage**
  - Enable swap in Activity Monitor (System Settings → Memory → Memory Pressure → Allow swap usage)
  - Alternatively, increase swap size in `MX` (Activity Monitor) or via `sysctl -w vm.swapusage=100%`

---

## 4. Diagnostic Procedures & Log Analysis

### 4.1. Capture Comprehensive Logs

**Command**
```bash

# Launch with extended logging

CXR/bin/wine --bottle Arknights_Endfield \
  --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe"

# Simultaneously monitor macOS processes

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield"' --info &
```text

**Log Locations**
- `~/endfield-launch.log` (generated by the wrapper)
- `~/endfield-launch.log` (macOS process stream)
- `~/endfield-launch.log` (Wine debug log if `--debugmsg` was used)

### 4.2. Key Log Indicators

| Log Pattern | Meaning | Action |
|--------------|---------|--------|
| `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName` | Stage 1 blocker (EndfieldBase.dll exception loop) | Apply Stage 1 fix (int3 dispatcher spoof) |
| `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus` | Stage 1 blocker (different tpshell path) | Same fix applies |
| `wine: Call from 00006FFFFFBFD917 to unimplemented function msimg32.dll.AlphaBlend` | Stage 1 blocker (AlphaBlend missing) | Stage 1 fix (ems-backports) |
| `wine: Call from 00006FFFFFBFD917 to unimplemented function msimg32.dll.AlphaBlend` + `ACE driver error 13` | Combined Stage 1 + Stage 2 | Both fixes needed |
| `wine: Call from 00006FFFFFBFD917 to unimplemented function ...` followed by `wine: Call from 00006FFFFFBFD917 to ...` (loop) | Recursive unwind → stack overflow | Stage 1 fix required |
| `wine: Device creation failed` | Vulkan/MoltenVK path failure | Switch to DX11 or disable MoltenVK |
| `wine: Device creation failed` + `FPS: 0` | Black screen (Vulkan path) | Switch to DX11 or disable MoltenVK |

### 4.3. Step-by-Step Log Analysis

1. **Identify the first error** — the earliest fatal error in the log.
2. **Trace the call stack** — follow the call chain from the error to the root cause.
3. **Determine if the error occurs before or after ACE loads**:
  - If the error appears **before** any ACE references → Stage 1 (protector) is the issue.
  - If the error appears **after** ACE initialization → Stage 2 (anti-cheat) is the issue.
4. **Check for repeated patterns** — if the same error repeats, it's a consistent bug; if it varies, it may be timing/race condition.

---

## 5. Installation & Configuration

### 5.1. Correct Bottle Configuration

**File**: `~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield/cxbottle.conf`

```ini
[Bottle Defaults]
CX_BOTTLE_PATH="Arknights_Endfield"
CX_GRAPHICS_BACKEND="d3dmetal"   # Recommended: D3DMetal (DirectX 11)
CX_GRAPHICS_BACKEND="d3dmetal"    # Alternative: DX12 → Vulkan → MoltenVK
CX_ENABLE_MSYNC=false                # Disable MSync if experiencing issues
CX_ENABLE_D3D12=false                 # Disable if using DX11
CX_ENABLE_DXVK=false                  # Disable if using MoltenVK path

[Environment Variables]
CX_BOTTLE_PATH="Arknights_Endfield"
```text

**Key Settings**:
- **`CX_BOTTLE_PATH`**: Must match the bottle name in `cxbottle.conf`.
- **`CX_GRAPHICS_BACKEND`**: `d3dmetal` (recommended) → DirectX 11 → Metal. Avoid `dxvk`/`dvxk` initially.
- **`CX_ENABLE_MSYNC`**: Set to `false` if you're seeing stutter or stuttering.
- **`CX_ENABLE_D3D12`**: Set to `true` only if you've tried and succeeded with DX12.

### 5.2. Wine Binary Path

Ensure the CrossOver wine binary is correctly pointing to the CrossOver application:
```bash

# Verify the wine binary path

echo $WINE_PATHS

# Should show something like: /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine

```bash

### 5.3. CrossOver Build Verification

```bash

# Check CrossOver version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected: 26.3.0 or later

# Check Wine version included

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should show Wine 11.x (CrossOver 26.3+ includes Wine 11)

# Verify the bottle is built from the correct CrossOver version

ls -la ~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield/
```text

---

## 6. Runtime & Performance Problems

### 6.1. Memory Pressure (16GB Macs)

**Symptoms**: Game freezes, unresponsive, or freezes on startup.

**Root Cause**: macOS memory pressure forces aggressive swapping, which interferes with the game's memory allocation patterns.

**Solutions**:

1. **Lower in-game settings aggressively**:
  - Resolution: 1600×900 (max)
  - Texture quality: Low
  - Shadow quality: Off or Minimal
  - Shadow distance: Far (reduce fog density)
  - Enable "Low Detail" mode in the launcher if available

2. **Close background apps**:
  - macOS 14+ allows "Focus" modes. Put Slack, Slack, Discord, etc. in "Do Not Disturb".

3. **Monitor memory**:
   ```bash

# Watch memory pressure in Activity Monitor

# Look for "Memory Pressure" indicator (yellow/orange)
   
# Or use perf

   perf top -p $(pgrep -f "Arknights_Endfield")
```bash

4. **Increase swap**:
  - System Settings → Memory → Memory Pressure → "Allow swap usage" → Maximum
  - Or manually resize swap in Activity Monitor (System Settings → Memory → Memory Pressure → Adjust)

### 6.2. CPU Utilization (Performance)

**Symptoms**: High CPU usage, stuttering, frame drops.

**Root Cause**: Rosetta 2 translation overhead on Apple Silicon, plus Unity's D3D11/DX11 rendering path.

**Solutions**:

1. **Force DirectX 11** (recommended):
   ```bash
   CXR/bin/wine --bottle Arknights_Endfield --force-d3d11
```bash

2. **Disable Vulkan/MoltenVK** (if using experimental path):
   ```bash
   CXR/bin/wine --bottle Arknights_Endfield --no-vulkan --no-dxvk
```bash

3. **Disable MSync** (reduces synchronization overhead):
   ```bash
   CXR/bin/wine --bottle Arknights_Endfield --no-msync
```bash

4. **Enable D3DMetal** (if using DX12 path):
   ```bash
   CXR/bin/wine --bottle Arknights_Endfield --force-d3d12
```bash

### 6.3. Graphics Backend Selection

| Backend | Pros | Cons | Recommendation |
|----------|------|-------|----------------|
| **D3DMetal (DirectX 11)** | Fastest, native Metal path, DLAA support | Requires DX11/DX12 support in game | **First choice** – set `CX_GRAPHICS_BACKEND="d3dmetal"` |
| **DX12 → Vulkan → MoltenVK** | Better Vulkan features, potential DLSS | Experimental, unstable on macOS, higher latency | Second choice – only if D3DMetal fails |
| **Vulkan → MoltenVK** | Good for future-proofing | Requires MoltenVK 1.4.2+, experimental | Last resort – only if other paths fail |

---

## 7. Environment & Integration Issues

### 7.1. Antivirus / Security Software

**Issue**: Antivirus may flag the Wine binary or the bottle as malicious.

**Solutions**:
- Temporarily disable antivirus during testing
- Ensure the bottle is placed in a trusted location (`~/Library/Application Support/CrossOver/Bottles/`)
- Use a clean macOS profile (not a personal profile) for development

### 7.2. macOS Gatekeeper & Entitlements

**Issue**: The bottle may be rejected by Gatekeeper.

**Solutions**:
```bash

# Revoke Gatekeeper restrictions temporarily

sudo spctl --master-disable

# Or remove the quarantine tag

xattr -d rsymkey -d com.apple.quarantine ~/Library/Application Support/Cross
