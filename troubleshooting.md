# Endfield_FineWine Troubleshooting Guide

## Table of Contents

1. [Overview](#overview)
2. [Error Messages & Immediate Solutions](#error-messages--immediate-solutions)
3. [Diagnostic Steps & Tools](#diagnostic-steps--tools)
4. [Installation & Setup Issues](#installation--setup-issues)
5. [Runtime & Performance Problems](#runtime--performance-problems)
6. [Configuration & Environment Issues](#configuration--environment-issues)
7. [Log Analysis Guidance](#log-analysis-guidance)
8. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
9. [Integration & Compatibility Issues](#integration--compatibility-issues)
10. [Escalation & Support Contacts](#escalation--support-contacts)

---

## 1. Overview

**Endfield_FineWine** enables Arknights: Endfield to run on Apple Silicon macOS via CrossOver Wine. The project has progressed through multiple milestones:

- **Milestone 1** (complete): Captured the real failure signature — a protected memory access (`0x6CD268`) in `EndfieldBase.dll` causing a collided unwind loop and stack overflow, occurring **before** ACE anti-cheat loads.
- **Milestone 2** (complete): Freed user-space spoofs (environment detection) — the game now survives past the protector.
- **Milestone 3** (in progress): Linux baseline + patch bisect to isolate the minimal load-bearing patch subset.
- **Milestone 4** (in progress): Toolchain + swap + sign pipeline proof — building a custom 64-bit CrossOver Wine tree.
- **Milestone 5** (pending): Graphics integration (D3DMetal/DXMT/DXVK).

**Critical Path**: Stage 1 (protector fault) must be resolved first. Stage 2 (ACE anti-cheat) is secondary and only relevant after Stage 1 succeeds.

---

## 2. Error Messages & Immediate Solutions

### 2.1 Protector Crash (Stage 1 — Critical)

| Error | Message | Cause | Immediate Fix |
|-------|---------|--------|---------------|
| **Collided Unwind Loop** | `0x6CD268` (unimplemented function) → `EXCEPTION_ACCESS_VIOLATION` → `collided unwind` → stack overflow | `EndfieldBase.dll` (tpshell/VMProtect/TenProtect) attempts to access memory at `0x6CD268` that is not allocated. The processor enters a collided unwind loop within the exception handler. | **Required**: Custom Wine build that correctly maps the protector's memory regions. The current CrossOver `win32on64` build does not handle this specific memory layout. |

**Immediate Action Items:**
1. **Stop attempting to launch Endfield directly** — the crash occurs before the game can even start.
2. **Build a custom 64-bit CrossOver Wine** (see Section 4) that can correctly handle the protector's memory layout.
3. Once a working Wine tree is built, swap it into `CrossOver.app` and test Endfield again.

### 2.2 ACE Anti-Cheat Errors (Stage 2 — Secondary)

| Error | Message | Cause | Mitigation |
|-------|---------|--------|------------|
| **ACE Driver Error 13** | `driver error 13` (ACE-BASE.sys abort) | ACE kernel driver (`ACE-BASE.sys`) encounters an unimplemented function (e.g., `msimg32.dll.AlphaBlend`) | The game may need to run with the launcher's `+relay` flag to suppress the verbose log, or the game may need to be updated to a version that handles the missing function gracefully. |
| **Stack Overflow** | `virtual_setup_exception_stack_overflow` | Protector's exception handler entering an infinite loop (Stage 1 issue) | Must resolve Stage 1 before this appears. |

**Immediate Action Items:**
1. After fixing Stage 1, monitor ACE logs for `unimplemented function` entries.
2. If Stage 1 is fixed but ACE still fails, consider enabling `+relay` in the launcher to suppress verbose logging and focus on the actual error.
3. If the game runs but crashes with a specific ACE error, note the exact function name and search for corresponding fixes in dw-proton's patch set.

### 2.3 Visual Glitches (Stage 5 — Post-Launch)

| Issue | Symptom | Cause | Workaround |
|-------|---------|--------|------------|
| White screen on launch | Black screen after "Endfield.exe" appears | Protector fault prevents proper initialization | Fix Stage 1 (protector) — this is the prerequisite |
| Low FPS / stutter | Frame rate drops significantly | Rosetta 2 translation overhead, GPTK/D3DMetal integration incomplete | Optimize graphics backend (DXMT vs D3DMetal vs DXVK) after Stage 1 is resolved |

---

## 3. Diagnostic Steps & Tools

### 3.1 Essential Diagnostics

| Step | Command / Action | Purpose |
|------|-------------------|---------|
| **Verify Wine version** | `wine --version` | Confirm you're running the correct CrossOver Wine (64-bit, not 32-bit) |
| **Check macOS version** | `sw_vers` | Ensure macOS 27+ (Apple Silicon support requires recent macOS) |
| **Inspect CrossOver build** | `xcrun --version` | Confirm CrossOver is the correct version (26.3.0 or 27.0 preview) |
| **List Wine processes** | `ps aux | grep -i wine` | Identify which Wine instance is running; verify `win32on64` is active |
| **Check for code-signing issues** | `codesign -dv /Applications/CrossOver.app` | Detect quarantine or signature mismatches blocking execution |
| **Monitor memory usage** | `top` or `Activity Monitor` | Identify memory leaks or excessive swap usage |

### 3.2 Log Collection

| Log Type | Location | How to Capture |
|----------|----------|----------------|
| **Wine debug log** | `~/endfield-launch.log` (generated by `scripts/01-capture-failure.sh`) | Run with `--debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay` and `--wait-children` |
| **Wine debug log (raw)** | `~/endfield-launch.log` (from `scripts/01-capture-failure.sh`) | Use `CX_LOG` environment variable or `log stream` command |
| **Game log** | `~/endfield.log` (from `scripts/launch-endfield.sh`) | Generated by the launcher; capture full output |
| **System logs** | `/var/log/syslog` or `Console.app` | Look for kernel panic or segmentation fault entries |

### 3.3 Common Diagnostic Flags

```bash

# Enable detailed Wine debugging

export CX_LOG="CXLOG"

# Run with debug logging (crosshair view)

CX_LOG="CXLOG" ./scripts/launch-endfield.sh

# Capture full log with process tracing

CX_LOG="CXLOG" ./scripts/01-capture-failure.sh

# Check for unresolved symbol warnings during build

make -j$(sysctl -n hw.ncpu_count) 2>&1 | grep -i "warning\|error"
```bash

---

## 4. Installation & Setup Issues

### 4.1 Prerequisites

| Requirement | Minimum | Recommended | Notes |
|-------------|---------|-------------|--------|
| **macOS** | macOS 27+ (Apple Silicon) | macOS 27.0+ | CrossOver 26.3.0+ required; 27.0+ needed for Apple Silicon support |
| **Apple Silicon** | M1/M2/M3 (ARM64) | M4 (24GB+) | Tested on M3; M4 shows higher CPU utilization due to unified memory constraints |
| **CrossOver** | 26.3.0 (stable) | 27.0 preview | Must be the **64-bit** version (not 32-bit). 27.0 removes 32-bit support entirely. |
| **Xcode** | 15.0+ | 15.4+ | Needed for `xcrun`, `xccommand`, and some diagnostics |
| **Homebrew** | 6.0+ | 7.0+ | Provides `brew`, `brew install`, `brew update` |
| **Git** | 2.60+ | 2.70+ | Required for cloning and patching |
| **Python** | 3.9+ | 3.12+ | Used by some scripts |

### 4.2 Common Setup Pitfalls

| Problem | Root Cause | Solution |
|---------|------------|----------|
| **CrossOver won't launch** | Missing `codesign` or quarantine | Run `xcrun --sign --force /Applications/CrossOver.app` or strip the quarantine (`xattr -d rs` on the app bundle) |
| **Wine fails to start** | Incorrect Wine version (32-bit vs 64-bit) | Ensure you're using the **64-bit** CrossOver Wine (not the 32-bit "Wine" build). The 32-bit build lacks `win32on64` and cannot run 64-bit macOS apps. |
| **Missing `win32on64`** | CrossOver was built without the 64-bit variant | Rebuild CrossOver from source or use the official 64-bit package from codeweavers.com |
| **Signing issues** | CrossOver is not signed by Apple | Use `xcrun --sign --force` or temporarily disable signing (`codesign -d` to disable) for development builds |
| **SIP (System Integrity Protection)** | macOS SIP blocks unsigned binaries | Disable SIP locally (`sudo spctl --master-disable`) or use a container (Docker) with appropriate capabilities |

### 4.3 Installation Order (Recommended)

1. **Clone the repo** and set up the build environment (Section 3.1).
2. **Install CrossOver Wine** (64-bit, 26.3.0 or 27.0 preview).
3. **Build the patched Wine tree** (Section 4.4).
4. **Swap into CrossOver.app** and verify it launches.
5. **Deploy the game** via the patched bottle.

---

## 5. Runtime & Performance Problems

### 5.1 Performance Bottlenecks

| Issue | Symptoms | Root Cause | Optimization |
|-------|----------|-------------|--------------|
| **Low FPS / stutter** | Frames dip below 30 FPS, especially in city scenes | Rosetta 2 translation overhead on complex shaders; D3DMetal not fully optimized | Switch to **D3DMetal** (not DXVK/Vulkan) — DirectX 11 → Metal is most efficient on Apple Silicon |
| **High memory usage** | RAM usage spikes to 15+ GB | Unoptimized shaders, lack of texture compression, insufficient unified memory | Enable **D3DMetal 4.0b2+** (Apple's Metal 4), use **DLSS** (via MetalFX), reduce shadow resolution |
| **Thermal throttling** | FPS drops after 10+ minutes | CPU hitting thermal limits; no effective thermal management | Lower resolution, enable **MSync** (in bottle config), use **DLSS** for upscaling |
| **Swap thrashing** | Application freezes, "Out of Memory" | Large texture pools exceeding unified memory | Reduce texture sizes, use **ASLR** (Apple's automatic), increase swap threshold in bottle config |

### 5.2 Graphics Backend Selection

| Backend | Pros | Cons | Best For |
|---------|------|------|----------|
| **D3DMetal (DX11 → Metal)** | Most efficient on Apple Silicon; native Metal 4 support | Requires GPTK4/D3DMetal 4; limited to DX11 input | **Primary recommendation** — highest performance on M1/M2/M3 |
| **DXVK (DX12 → Vulkan → Metal)** | Good DX12 support; broader compatibility | Higher overhead; less optimized than D3DMetal | Fallback if D3DMetal fails |
| **Vulkan (DX12 → Vulkan → MoltenVK)** | Broadest compatibility; good for future-proofing | Highest overhead; requires MoltenVK 1.4.2+ | Only if D3DMetal fails completely |

**Recommendation**: Start with **D3DMetal** (DX11 → Metal). It's the most performant path on Apple Silicon and aligns with the project's current architecture.

---

## 6. Configuration & Environment Issues

### 6.1 Environment Variables (Bottle Configuration)

| Variable | Default | Recommended | Purpose |
|----------|---------|-------------|---------|
| `CX_BOTTLE_PATH` | `~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield` | `~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield` | Path to the patched bottle |
| `CX_BOOT_MODE` | `dx11` | `d3dmetal` | Choose the graphics backend (critical for performance) |
| `CX_GRAPHICS_BACKEND` | `d3dmetal` | `d3dmetal` | Force D3DMetal backend |
| `CX_ENABLE_MSYNC` | `true` | `true` | Enable MSync for frame pacing |
| `CX_ENABLE_D3DMT` | `false` | `true` | Enable D3DMetal (recommended) |
| `CX_ENABLE_DXMT` | `false` | `false` | Disable DXMT if D3DMetal is sufficient |
| `CX_ENABLE_DXVK` | `false` | `false` | Disable DXVK if D3DMetal works |

### 6.2 Environment Variables (Launcher)

When launching via the Gryphlink launcher or `bin/wine`:

```bash

# Enable debug logging

CX_LOG="CXLOG"

# Force D3DMetal backend

CX_BOOT_MODE="d3dmetal"

# Optional: set render resolution

# (handled by the bottle's cxbottle.conf)

```yaml

### 6.3 Common Misconfigurations

| Issue | Symptom | Fix |
|-------|---------|-----|
| **Wrong graphics backend** | Game runs but with poor performance | Change `CX_BOOT_MODE` to `d3dmetal` in the bottle config |
| **Missing D3DMetal libraries** | Black screen or immediate crash | Ensure `lib64/apple_gpt/apple_gpt` and `lib64/apple_gpt/d3dmetal` are present and linked |
| **Incorrect bottle path** | Cannot find the patched bottle | Verify the bottle is at `~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield` |
| **Entitlements revoked** | App crashes on launch | Re-sign the bottle: `xcrun codesign --force --deep --sign - CrossOver_Endfield_Patch.app` |

---

## 7. Log Analysis Guidance

### 7.1 Key Log Sections to Inspect

| Log Segment | What to Look For | Action |
|--------------|-------------------|--------|
| **Early startup** | `wine: Call from ... to unimplemented function` | Indicates Stage 2 (ACE) issues; fix Stage 1 first |
| **Protector phase** | `collided unwind`, `stack overflow`, `EXCEPTION_ACCESS_VIOLATION` | Stage 1 (protector) — must be fixed before proceeding |
| **ACE initialization** | `ACE-BASE.sys` loading, `NIOSYS` calls, `KE_PROTECTOR` | Stage 2 (ACE) — monitor for missing functions |
| **Renderer initialization** | `D3DMetal` / `DX
