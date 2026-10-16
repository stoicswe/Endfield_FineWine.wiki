# Building CrossOver Wine for Arknights: Endfield

## Overview

This documentation provides comprehensive guidance for building a custom CrossOver Wine distribution that enables Arknights: Endfield to run on Apple Silicon Macs. The project addresses three critical challenges:

1. **VMProtect/TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal/DXMT)

The solution combines novel Rosetta 2 bug fixes, a port of dw-proton anti-cheat patches, and surgical module replacement into CrossOver.

## Technical Architecture

### Core Components

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"]
    Armor["Protector Armor (VMProtect / TenProtect)"]
    RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Spoof["kernel32.dll int3 dispatcher spoof"]
    Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Unity["Unity Engine Renderer"]
    DXMT["DXMT (D3D11 → Metal translation)"]
    Metal["Apple Silicon GPU (Metal 3 / 4)"]
    
    Game --> Armor
    Armor --> RosettaFix1
    RosettaFix1 --> ACE
    ACE --> RosettaFix2
    Armor --> Spoof
    ACE --> Ntoskrnl
    ACE --> QPC
    Game --> Unity
    Unity --> DXMT
    DXMT --> Metal
```html

### Key Innovations

#### 1. Rosetta 2 Bug Fixes

**Bug 1: Multi-byte NOP (`0F 1F`) faults**
- VMProtect emits hundreds of thousands of `0F 1F` NOPs
- Rosetta 2 erroneously raises illegal-instruction faults on valid no-ops
- **Fix:** Decode instruction length and increment RIP past the instruction

**Bug 2: Privileged instruction misclassification**
- ACE driver reads `mov rbx, cr3` as anti-VM probe
- Under Rosetta 2, generates invalid opcode fault instead of #GP
- **Fix:** Inspect faulting opcode and deliver `EXCEPTION_PRIV_INSTRUCTION`

#### 2. Anti-Cheat Port (from dw-proton)

**Three core patches:**
1. **`ntoskrnl.exe` backports (17 kernel routines)**
2. **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`)
3. **`NtDelayExecution` via QPC timing** (`ntdll.so`)

#### 3. Surgical Module Swap Architecture

Only three core modules are swapped from stock CrossOver:
- `ntdll.so` - Rosetta 2 signal handling fixes + QPC timing
- `kernel32.dll` - `KiUser*Dispatcher` int3 spoof  
- `ntoskrnl.exe` - 17 backported NT kernel functions

All other libraries remain stock CodeWeavers binaries.

## Building Process

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### Step-by-Step Build

#### 1. Clone Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

#### 2. Build Dependencies

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
```bash

#### 3. Fetch Source

```bash
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
```bash

#### 4. Apply Patches

```bash
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
```bash

#### 5. Configure Build

```bash
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
```bash

#### 6. Build Wine

```bash
./scripts/build-wine.sh build      # make -j
```bash

### Alternative: One-Shot Build

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)
```bash

## Implementation Details

### Patch Set Overview

The project applies 24 patches to CrossOver's Wine 11.0:

| Patch | File | Purpose |
|-------|------|---------|
| stage1-macos | `dlls/ntdll/unix/signal_x86_64.c` | Rosetta 2 signal handling fixes |
| stage2-dwproton | Multiple files | dw-proton anti-cheat patches |
| wintrust_main | `dlls/wintrust/wintrust_main.c` | Signature-check bypass (removed) |

### Module Swap Process

The custom Wine is built minimal (no graphics libs), then only three core modules are swapped:

```bash

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Code Signing and Verification

```bash

# Remove quarantine attributes

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-seal the outer bundle ad-hoc

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the patched app

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Graphics Backend Selection

### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

## Troubleshooting

### Common Issues and Solutions

#### 1. "CrossOver.app is version X, expected 26.3"

**Problem:** The swap needs a matching Wine ABI. Install CrossOver 26.3.

**Solution:** Install CrossOver 26.3 specifically.

#### 2. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is missing or broken.

**Solution:** Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.

#### 3. ACE "driver error 13" comes back

**Problem:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading.

**Solution:** Verify the swap paths and that you launched the *patched* app.

#### 4. White / blank screen after game update

**Problem:** The game shipped an update that reset its renderer to Vulkan or DirectX 12.

**Solution:** Run the game in DirectX 11 — start it with the launcher\'s **Launch with DirectX 11** or launch `Endfield.exe` with `-force-d3d11`.

## Advanced Configuration

### Custom Bottle Creation

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

### GPTK4 Installation (Optional)

```bash

# Point the swap script at the DMG\'s D3DMetal libraries

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Debug Logging

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# With debug logging:

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh        # Full CrossOver log
```text

## Performance Considerations

### Hardware Requirements

- **Apple Silicon (M-series) required** — Intel not supported
- **24 GB RAM recommended** for optimal performance
- **Actively cooled Mac required** — MacBook Air is OFF-LIMITS
- **Rosetta 2 required** for x86_64 Wine build

### Performance Tips

1. **Close background applications** before launching
2. **Use `-force-d3d11` launch flag** (or select "Launch with DirectX 11" in launcher)
3. **Set in-game resolution to 1080p** or use 70–80% render scale
4. **Enable MSync** in CrossOver bottle settings
5. **Avoid NVIDIA DLSS** — use TAAU or AMD FSR3 instead

## Verification Checklist

### Pre-Build Verification

- [ ] CrossOver 26.3 installed
- [ ] Rosetta 2 installed and enabled
- [ ] Xcode Command Line Tools installed
- [ ] Homebrew installed
- [ ] Sufficient disk space (~5 GB)

### Build Verification

- [ ] Dependencies installed successfully
- [ ] Patches apply cleanly
- [ ] Wine builds without errors
- [ ] All three core modules swapped correctly
- [ ] Bundle re-signed and verified

### Runtime Verification

- [ ] Game launches past ACE anti-cheat
- [ ] Protector armor (`EndfieldBase.dll`) loads
- [ ] Graphics backend initializes correctly
- [ ] Login screen renders
- [ ] Game is playable

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Deep dive into implementation details
- [Mod Injection](mod-injection/README.md) - XXMI/EFMI modding support

## License and Credits

- **Scripts and documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (Wine's license)
- **Credits:** dw-proton/Dawn Winery, CodeWeavers CrossOver, Apple GPTK, Khronos MoltenVK

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

This documentation provides a comprehensive guide to building and deploying the custom CrossOver Wine distribution that enables Arknights: Endfield to run on Apple Silicon Macs. The solution addresses the complex interplay between anti-cheat systems, graphics translation, and macOS compatibility through careful patching and surgical module replacement.
