# Linux vs macOS Comparison — Endfield_FineWine

## Overview

This document compares the experience of running **Arknights: Endfield** on **Linux** (using dw-proton) versus **macOS** (using Endfield_FineWine patches). Both platforms face similar anti-cheat challenges but have different technical approaches, performance characteristics, and user experiences.

## Technical Architecture Comparison

### Linux (dw-proton)

**Architecture:**
- Uses **Proton-CachyOS** dw-proton patches on top of **Wine 11.0**
- Runs natively on ARM64 Linux (no Rosetta translation)
- Uses **DXVK** or **DXMT** for graphics translation
- **Steam integration** via Proton

**Key Components:**
- `ntoskrnl.exe` backports (17 kernel functions)
- `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
- `NtDelayExecution` QPC timing in `ntdll.so`
- Two Rosetta 2 signal handling fixes (adapted for Linux)

**Setup:**
```bash

# Standard Proton setup via Steam

steam://install/1903430 // Arknights: Endfield
```bash

### macOS (Endfield_FineWine)

**Architecture:**
- Uses **CrossOver 26.3** with custom Wine 11.0 patches
- Runs **x86_64 Wine under Rosetta 2** (ARM64 → x86_64 translation)
- Uses **D3DMetal**, **DXMT**, or **DXVK** for graphics
- **Manual CrossOver integration** required

**Key Components:**
- Same dw-proton patches ported to CrossOver
- Two novel Rosetta 2 signal handling fixes
- Custom module swapping into CrossOver
- GPTK4 optional for enhanced performance

**Setup:**
```bash

# Manual build and deployment

git clone <repo> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```yaml

## Performance Comparison

### Frame Rate & Settings

| Platform | Configuration | Expected FPS | RAM Usage | Notes |
|----------|---------------|--------------|-----------|-------|
| Linux (dw-proton) | Max settings, DX11 | ~120 FPS | ~8-12 GB | Native ARM64, no Rosetta overhead |
| macOS (Endfield_FineWine) | Max settings, DX11 | ~120 FPS | ~8-12 GB | Rosetta 2 translation overhead |
| macOS (Endfield_FineWine) | Medium, D3DMetal | ~60 FPS | ~16 GB | Higher memory usage, slower |

### Memory Usage Comparison

| Component | Linux (dw-proton) | macOS (Endfield_FineWine) |
|-----------|-------------------|---------------------------|
| Game Process | ~8-12 GB | ~8-12 GB |
| System Overhead | Lower (native) | Higher (Rosetta translation) |
| Graphics Backend | DXVK/DXMT | D3DMetal/DXMT/DXVK |

## Graphics Backend Comparison

### Backend Options

| Backend | Linux (dw-proton) | macOS (Endfield_FineWine) | Notes |
|---------|-------------------|---------------------------|-------|
| DXMT | ✅ Full support | ✅ Full support | Best performance, D3D11 required |
| D3DMetal | ❌ Not available | ✅ Full support | Native Apple integration |
| DXVK | ✅ Full support | ✅ Full support | Works via MoltenVK |
| D3D12 | ❌ Not supported | ❌ Not supported | Both platforms have issues |

### Backend Selection

**Linux:**
```bash

# Set DXMT backend

export CX_GRAPHICS_BACKEND=dxmt

# Launch with DirectX 11

- force-d3d11
```bash

**macOS:**
```bash

# Set DXMT backend

# In CrossOver bottle settings:

# Graphics → DXMT

# Launch with DirectX 11

- force-d3d11
```text

## Anti-Cheat Comparison

### Linux (dw-proton)

**Status:** ✅ Working
- ACE anti-cheat fully passes
- No kernel driver conflicts
- All ntoskrnl exports implemented

**Patches Applied:**
- `ntoskrnl.exe` backports (17 functions)
- `KiUser*Dispatcher` int3 spoof
- `NtDelayExecution` QPC timing
- Rosetta 2 signal handling fixes

### macOS (Endfield_FineWine)

**Status:** ✅ Working
- ACE anti-cheat fully passes
- No kernel driver conflicts
- All ntoskrnl exports implemented

**Patches Applied:**
- Same dw-proton patches ported to CrossOver
- Two novel Rosetta 2 signal handling fixes
- Custom module swapping into CrossOver

## Setup Complexity Comparison

### Linux (dw-proton)

**Complexity:** Low
- Steam integration handles everything
- Pre-built Proton packages available
- No compilation required

**Steps:**
1. Install via Steam Play
2. Configure graphics settings
3. Launch game

### macOS (Endfield_FineWine)

**Complexity:** High
- Manual Wine compilation required
- Custom CrossOver patching needed
- Multiple deployment steps

**Steps:**
1. Clone repository
2. Build patched Wine
3. Deploy into CrossOver
4. Create bottle
5. Install game
6. Configure graphics

## Known Issues & Workarounds

### Linux Issues

| Issue | Description | Workaround |
|-------|-------------|------------|
| ACE updates | Late-2026 ACE-CORE driver changes | Use dw-proton 11.0-14 |
| Graphics driver conflicts | ACE signature checks | Use `d3d11=n,b` overrides |
| Timing sensitivity | ACE timing checks | Use QPC timing patches |

### macOS Issues

| Issue | Description | Workaround |
|-------|-------------|------------|
| Rosetta translation | x86_64 → ARM64 overhead | Use x86_64 Wine build |
| Graphics integration | CrossOver backend selection | Use DXMT for best performance |
| Code signing | Modified app signatures | Ad-hoc re-signing required |
| Launcher crash | QtWebEngine renderer issues | Use direct wine command |

## Future Outlook

### Linux

**Current State:** ✅ Stable
- Well-integrated with Proton
- Community support strong
- Regular updates from dw-proton

**Future:** Likely stable
- More ACE updates may require patches
- Graphics improvements ongoing

### macOS

**Current State:** ✅ Working
- Manual setup required
- Community growing
- Documentation improving

**Future:** Improving
- CrossOver 27 may simplify setup
- Native arm64 builds possible
- GPTK4 integration becoming standard

## Migration Guide

### From Linux to macOS

If you're migrating from Linux dw-proton to macOS Endfield_FineWine:

1. **Backup your Linux bottle:**
```bash
cp -r ~/.steam/steamapps/compatdata/1903430/pfx ~/backup_linux_bottle
```bash

2. **Install Endfield_FineWine:**
```bash
git clone <repo> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```bash

3. **Transfer game data:**
```bash

# Copy save files from Linux bottle

cp -r ~/backup_linux_bottle/drive_c/users/steamuser/ ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/drive_c/users/crossover/
```bash

4. **Configure graphics:**
  - Set backend to DXMT
  - Enable DLSS if available
  - Set launch options to `-force-d3d11`

### From macOS to Linux

If you're migrating from macOS Endfield_FineWine to Linux dw-proton:

1. **Backup your macOS bottle:**
```bash
cp -r ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield ~/backup_macos_bottle
```bash

2. **Install via Steam:**
```bash
steam://install/1903430
```bash

3. **Transfer game data:**
```bash

# Copy save files from macOS bottle

cp -r ~/backup_macos_bottle/drive_c/users/crossover/ ~/.steam/steamapps/compatdata/1903430/pfx/drive_c/users/steamuser/
```bash

## Conclusion

Both Linux (dw-proton) and macOS (Endfield_FineWine) provide viable paths to run Arknights: Endfield, but with different trade-offs:

- **Linux:** Easier setup, native performance, Steam integration
- **macOS:** More complex setup, Rosetta overhead, manual configuration

The choice depends on your platform preference, technical comfort level, and specific needs. Both solutions successfully address the anti-cheat challenges that previously made Endfield unplayable on these platforms.
