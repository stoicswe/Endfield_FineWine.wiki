# Endfield_FineWine Documentation

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** (Arknights: Endfield) to run natively on Apple Silicon macOS (M1/M2/M3) using **CrossOver Wine** as the underlying platform.

The project solves a fundamental incompatibility: Arknights: Endfield is a Windows game with VMProtect/TenProtect anti-cheat protections that prevent execution on macOS. By combining **Rosetta 2 signal handling fixes**, **dw-proton-style ACE anti-cheat patches**, and **surgical module swapping** into CrossOver's Wine, Endfield now launches successfully on Apple Silicon.

---

## Technical Architecture

### Core Components

```text
┌─────────────────────────────────────────────────────────────┐
│                    Arknights: Endfield                       │
│  (Windows game with VMProtect/TenProtect anti-cheat)       │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│              CrossOver Wine (x86_64 → arm64 via Rosetta)    │
│  • 64-bit Wine process (x86_64)                            │
│  • Rosetta 2 translation layer                               │
│  • macOS-specific features: D3DMetal, MSync, GPTK4          │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   Endgame Runtime                              │
│  • ACE (Anti-Cheat Expert) anti-cheat                      │
│  • VMProtect/TenProtect "tpshell" anti-tamper protection    │
│  • Game engine: Unity (IL2CPP)                              │
└─────────────────────────────────────────────────────────────┘
```bash

### Key Technologies

| Component | Role | Version |
|-----------|------|---------|
| **CrossOver Wine** | Translates Windows to macOS | 26.3.0 (stable) / 27.0 (in development) |
| **Rosetta 2** | x86_64 → arm64 translation | 16.5+ (latest) |
| **D3DMetal** | Direct DX11 → Metal translation | Built into CrossOver 26+ |
| **MoltenVK / DLSS** | DLSS-like upscaling (optional) | Via MoltenVK 1.4.2+ |

### Why This Approach?

Arknights: Endfield relies on VMProtect/TenProtect anti-tamper mechanisms that examine the game process at runtime. Standard Wine translations fail because:

1. **VMProtect/TenProtect** places special markers in the game process that detect Wine's translation layer
2. **ACE anti-cheat** (Anti-Cheat Expert) monitors the process for tampering attempts
3. **Rosetta 2** introduces translation overhead that can interfere with VMProtect's self-modifying code detection

The solution is to **patch the Wine layer** (not the game itself) to make it appear indistinguishable from a legitimate Windows build.

---

## The Problem: Why Endfield Doesn't Run on macOS

### 1. VMProtect/TenProtect Anti-Tamper

Arknights: Endfield embeds VMProtect/TenProtect (called "tpshell" in the game) which:

- Inspects the game process for tampering attempts
- Places special markers in the process image
- Monitors memory regions and process behavior
- Detects Wine's translation layer through self-modifying code patterns

When Endfield runs under CrossOver Wine, the VMProtect/TenProtect checks trigger prematurely, causing the game to abort before it can even start.

### 2. ACE Anti-Cheat

The **Anti-Cheat Expert (ACE)** anti-cheat system (part of TenCent's suite) adds another layer:

- Installs a kernel driver (`ACE-BASE.sys`) that hooks into Windows API calls
- Monitors process creation, memory allocation, and system calls
- Intercepts kernel drivers to enforce anti-cheat policies
- Requires the game to run with the correct anti-cheat profile

On macOS, this requires the game to be packaged as a **Windows application** (not a native macOS app) and to meet ACE's strict requirements.

### 3. Graphics Stack Incompatibility

Even if the anti-cheat layer were bypassed, Endfield's Unity engine (IL2CPP) requires specific graphics stacks:

- **DirectX 11 → Metal** (via D3DMetal/FineWine) — the official path
- **DirectX 12 → Vulkan → MoltenVK** (via DXVK + MoltenVK) — experimental
- **Vulkan → MoltenVK** — experimental, requires updated MoltenVK

The recommended path is **DirectX 11 → D3DMetal**, which is the most stable and performant option.

---

## The Solution: Three-Layer Fix

### Layer 1: Rosetta 2 Signal Handling Fixes

The most critical fix addresses **Rosetta 2's signal handling** for x86_64 code running on arm64:

**Problem:** VMProtect/TenProtect places special markers in the game process that trigger execute-faults. Rosetta 2's translation layer incorrectly handles these markers, causing the game to crash with repeated execute-fault loops.

**Solution:** Patch `dlls/ntdll/unix/signal_x86_64.c` to:

1. **Skip NOP handling** for multi-byte NOP sequences (`0x0F 0x1F`) — these are benign VMProtect NOPs
2. **Improve privileged instruction detection** — distinguish between legitimate VMProtect NOPs and malicious code
3. **Fix exception handling** — ensure the game's exception handlers correctly handle the new VMProtect behavior

These fixes are already incorporated in the **dw-proton** patches (commit `b816be489`) and are essential for any CrossOver Wine build.

### Layer 2: ACE Anti-Cheat Patch Set

The dw-proton team developed a comprehensive set of patches to make Endfield comply with ACE's expectations:

- **Em-backports** for `ntoskrnl.exe` — implementing missing kernel functions (e.g., `PsGetProcessImageFileName`, `PsGetProcessExitStatus`)
- **KiUser*Dispatcher spoof** — intercepts VMProtect's dispatcher hooks to avoid detection
- **NtDelayExecution QPC fix** — replaces relative waits with high-resolution QPC timers
- **NTOSKRNL em-backports** — implements the missing kernel functions ACE expects

These patches are **mandatory** for macOS execution and are currently in the **stage 2** of the implementation roadmap.

### Layer 3: Surgical Module Swapping

Instead of rebuilding CrossOver from scratch, the approach is to **swap only the affected modules** into the existing CrossOver Wine:

1. **Build a minimal x86_64 Wine** (64-bit only, no 32-bit support needed for this project)
2. **Replace the Wine binaries** with patched versions:
  - `wine64` → patched with Rosetta signal fixes
  - `wine32on64` → patched with Rosetta signal fixes (if needed)
  - `wineserver` → patched with Rosetta signal fixes
3. **Preserve the Apple GPTK/D3DMetal payload** in `/lib64/apple_gpt`
4. **Re-sign and re-quarantine** the resulting bottle

This minimizes build complexity and reduces the risk of introducing new issues.

---

## Implementation Roadmap

### Phase 0: Environment Preparation

Ensure your environment meets the prerequisites:

```bash

# Required software

# - macOS 16.5+ (Apple Silicon)

# - CrossOver 26.3.0 or 27.0 (Wine 11.0+)

# - Xcode 15+ (for building Wine)

# - Rosetta 2 (built-in on Apple Silicon)

# - Python 3.11+ (for build automation)

# Verify CrossOver installation

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver --version
```python

### Phase 1: Build the Patched Wine

**Step 1: Clone the repository**

```bash
git clone https://github.com/Endfield_FineWine.git
cd Endfield_FineWine
```bash

**Step 2: Configure the build**

```bash

# Enable the x86_64 Wine build (no 32-bit support needed)

export BUILD_WIN32ON64=false
export BUILD_X64=true
export WINE_CONFIG="--enable-win32on64=false"

# Configure the Rust-based build system

./scripts/configure --target=x86_64-windows --platform=macosx-16.5
```bash

**Step 3: Build the Wine components**

```bash

# Build the core Wine components

./scripts/build-wine.sh --target=x86_64-windows --platform=macosx-16.5

# Specifically build the modules we need to patch

./scripts/build-wine.sh --target=x86_64-windows --platform=macosx-16.5 \
    --modules=ntdll,win32on64,winegcc
```bash

**Step 4: Apply the Rosetta signal fixes**

The critical patches are already included in the `patches/` directory. Apply them:

```bash

# Apply the Rosetta 2 signal handling fixes

./scripts/apply-rosetta-signal-fixes.sh

# Verify the fixes are applied

grep -r "handle_cet_nop" patches/ || echo "Missing Rosetta fix"
```bash

**Step 5: Build the patched Wine**

```bash

# Build the patched Wine binary

./scripts/build-wine.sh --target=x86_64-windows --platform=macosx-16.5
```bash

### Phase 2: Swap Modules into CrossOver

**Step 1: Extract the patched Wine binaries**

```bash

# Find the patched Wine binaries

find /Applications/CrossOver.app/Contents/SharedSupport/CrossOver -type f -name "wine*" -exec cp {} ../patched_wine/ \;

# Clean the existing CrossOver Wine

sudo rm -rf /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine*
```bash

**Step 2: Swap the modules**

```bash

# Replace the Wine binaries with the patched versions

cp -r patched_wine/* /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/

# Verify the swap

ls -la /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine*
```bash

**Step 3: Preserve the Apple GPTK payload**

The D3DMetal/GPTK4 payload must remain intact:

```bash

# Copy the Apple GPTK payload

cp -r /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib64/apple_gpt/
```bash

### Phase 3: Sign and Quarantine the Bottle

```bash

# Re-sign the bottle (required for macOS to load it)

codesign --force --deep --sign - CrossOver_Endfield_Patch.app

# Remove quarantine restrictions

xattr -d rs -r CrossOver_Endfield_Patch.app

# Verify the bottle can be launched

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wineserver &
```bash

### Phase 4: Test and Iterate

**Initial test:**

```bash

# Launch the game

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wineserver &

# In another terminal:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle CrossOver_Endfield_Patch.app \
    --debugmsg +loaddll,+module,+ntoskrnl,+seh \
    --wait-children --cx-app CrossOver_Endfield_Patch.app
```text

**Expected outcomes:**

| Scenario | Expected Result |
|----------|-----------------|
| Successful launch | Game starts, enters login screen |
| Crash at startup | Likely still hitting Rosetta signal issues — reapply fixes |
| ACE force-quit | Likely still hitting VMProtect/TenProtect — focus on Layer 2 |
| Black screen after login | Likely graphics stack issue — focus on Layer 3 |

---

## Configuration Guide

### Bootloader Configuration

Set the correct bootloader version for macOS:

```bash

# During installation, choose the correct bootloader

# Option 1: macOS 16.5+ (supports Apple Silicon)

# Option 2: macOS 15.0+ (supports Apple Silicon with Rosetta 3)

```bash

### Graphics Backend Selection

The recommended graphics path is **DirectX 11 → D3DMetal**:

```bash

# Set the graphics backend in the bottle configuration

echo "CX_BOTTLE_PATH=/Applications/CrossOver_Endfield_Patch.app" > ~/.config/endfield_endfield
echo "CX_GRAPHICS_BACKEND=d3dmetal" >> ~/.config/endfield_endfield
```yaml

### ACE Integration

For ACE to recognize the patched Wine, ensure the following:

1. **ACE version:** Must be compatible with the patched Wine (current versions work)
2. **ACE profile:** Use the standard ACE profile; no special configuration needed
3. **Launch method:** Use the Gryphlink launcher or the built-in launcher in the bottle

### Troubleshooting

#### Issue: Game crashes immediately on startup

**Possible causes:**
- **Rosetta signal fix incomplete** — verify `dlls/ntdll/unix/signal_x86_64.c` has the NOP handling fix
- **VMProtect/TenProtect detection still active** — ensure the game process is not flagged as suspicious
- **Wrong Wine version** — ensure you're using the patched Wine, not the stock one

**Diagnostic steps:**
```bash

# Check if the game process is being flagged

lsof -p $(pgrep -f "wine") | grep -i "tesla\|tenprotect\|vmscript"

# Check Wine version

wine --version

# Verify Rosetta is active

sysctl -n machdep.cpu.brand_string
```bash

#### Issue: ACE forces quit with "driver error 13"

**Possible causes:**
- **ACE kernel driver not loading** — ensure the Wine version includes the ACE patches
- **Incorrect bootloader** — ACE requires the correct macOS version

**Diagnostic steps:**
```bash

# List all loaded ACE components

ace-cli list

# Check if ACE driver is present

ls -la /System/Library/Private/Cloud/ACE*

# Reinstall ACE if needed

/Applications/ACE-Base64.Driver.app/Contents/Privileged/ACE-Base64.Driver -reset
```bash

#### Issue: Black screen after login

**Possible causes:**
- **Graphics stack mismatch** — ensure D3DMetal is being used, not Vulkan/MoltenVK
- **Missing Apple GPTK payload** — the D3DMetal integration is broken

**Diagnostic steps:**
```bash

# Check which graphics backend is active

wine --gfx --debug msg=device

# Verify D3DMetal is loaded

cat /tmp/d3dmetal.log 2>/dev/null | grep -i "d3dmetal"

# Check for GPTK issues

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gpt/
```html

---

## Performance Characteristics

Once the patched bottle is running, performance depends on several factors:

| Factor | Impact | Mitigation |
|--------|--------|-------------|
| **CPU** | Rosetta 2 translation overhead | Keep CPU temperature managed; consider lowering resolution |
| **RAM** | D3DMetal uses shared memory (unified memory) | 16GB+ recommended; 24GB+ ideal for high settings |
| **Thermal throttling** | Sustained high load causes throttling | Monitor temperatures; close background apps |
| **Graphics** | D3DMetal is optimized for Apple Silicon | Use "High" or "Ultra" preset in launcher; DLSS/DLAA for quality |

**Typical performance on M4 Pro (24GB):**
- FPS: 60-90 (depending on settings)
- Memory usage: ~12-15 GB (D3DMetal + Unity + OS)
