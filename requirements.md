# System Requirements

Complete hardware, software, and system requirements for running **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine patched CrossOver Wine.

---

## Overview

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Mac** | Apple Silicon (M-series) | M3 Pro / M4 Pro or better |
| **macOS** | 15 (Sequoia) | 26.5+ / 27.0+ |
| **RAM** | 16 GB Unified Memory | 24 GB+ Unified Memory |
| **CrossOver** | 26.3 (licensed) | 26.3 (licensed) |
| **Storage** | ~5 GB for build + game | ~10 GB+ free |
| **Cooling** | Active cooling required | Active cooling required |

> ⚠️ **Intel Macs are not supported.** This project only works on Apple Silicon (M-series) Macs.
>
> ⚠️ **MacBook Air is OFF-LIMITS.** No active cooling → severe thermal throttling → unplayable.

---

## Hardware Requirements

### Supported Macs

| Mac Model | Support Level | Notes |
|-----------|---------------|-------|
| **MacBook Pro (M3/M4 Pro, Max)** | ✅ **Fully Supported** | 120 FPS on Max settings (24 GB+) |
| **MacBook Pro (M3/M4 Base, 24 GB)** | ✅ **Supported** | ~45–60 FPS, cap at 60 FPS recommended |
| **MacBook Pro (M1/M2 Pro, Max, 16 GB)** | ⚠️ **Playable with Compromises** | Memory-constrained; see [16 GB Guide](14-performance-on-16gb-macs.md) |
| **Mac Studio / Mac mini (M-series)** | ✅ **Fully Supported** | Excellent sustained performance |
| **MacBook Air (any M-series)** | ❌ **Not Supported** | No active cooling → thermal throttling |
| **Intel Macs** | ❌ **Not Supported** | x86_64 Wine under Rosetta 2 only |

### Memory Requirements

| RAM | Experience |
|-----|------------|
| **24 GB+** | Optimal — 120 FPS, headroom for background apps |
| **16 GB** | Playable at Low/Medium settings — memory pressure is the bottleneck; quit all other apps |
| **8 GB** | ❌ Not viable — game + OS + Rosetta translation exceeds available memory |

> **Why memory matters:** Apple Silicon uses **unified memory** — the game's 5–6 GB GPU allocations come from the same pool as system RAM. A PC with 16 GB RAM + 8 GB VRAM has effectively 24 GB; a 16 GB Mac has only 16 GB total.

### Thermal Requirements

- **Active cooling is mandatory** (MacBook Pro, Mac Studio, Mac mini)
- Expect **~90 °C** sustained temperatures on M4 Pro under load
- MacBook Air will thermal-throttle into heavy stuttering within minutes
- Performance is **CPU + RAM bound**, not GPU bound

---

## Software Requirements

### macOS

| Version | Status | Notes |
|---------|--------|-------|
| **macOS 27.0+ (beta)** | ✅ Tested | Best compatibility; GPTK4 supported |
| **macOS 26.5 (Sequoia)** | ✅ Tested | Works well; GPTK3 (bundled) |
| **macOS 15.0+ (Sequoia)** | ✅ Minimum | Rosetta 2 AVX2 support added in 15 |
| **macOS < 15** | ❌ Unsupported | No AVX2 under Rosetta; ACE timing fails |

### CrossOver

| Version | Status | Notes |
|---------|--------|-------|
| **CrossOver 26.3** | ✅ **Required** | Wine 11.0 ABI; patches target this exact version |
| CrossOver 27 Preview | ⚠️ Untested | May work but not validated |
| CrossOver < 26.3 | ❌ Incompatible | Wine ABI mismatch; modules won't load |

> **License:** You must own a licensed copy of CrossOver from [codeweavers.com](https://www.codeweavers.com/crossover). This project does not redistribute CrossOver.

### Required Tools

```bash

# 1. Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Build dependencies (installed by build script)

# bison (≥3.0), mingw-w64, meson, pkg-config, git, make, flex

```yaml

### Game Requirements

- **Arknights: Endfield** — licensed copy, installed via Gryphline launcher
- Download launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- Game installs into the CrossOver bottle (~20–30 GB)

---

## Build Environment Requirements

If building from source (instead of using the Patcher.app):

| Component | Requirement |
|-----------|-------------|
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~20–60 min on M4 Pro (10-core); 1.5–2.5 h on 3-vCPU CI |
| **Architecture** | x86_64 build under `arch -x86_64` (Rosetta host) |
| **Toolchain** | Standard Apple/Homebrew clang + mingw-w64 (no `cx-llvm` needed) |

> **Why no `cx-llvm`?** Endfield is 64-bit only. The custom CrossOver clang (`cx-llvm`) is only needed for `win32on64` (32-bit support). We build a **64-bit-only Wine** with the standard toolchain.

---

## Graphics Stack Requirements

### Backend Options (choose one)

| Backend | CrossOver Setting | Launch Flag | Status |
|---------|-------------------|-------------|--------|
| **DXMT** (Recommended) | `CX_GRAPHICS_BACKEND=dxmt` | `-force-d3d11` | ✅ Best performance, 120 FPS, 50% less RAM |
| **D3DMetal** (GPTK3) | `CX_GRAPHICS_BACKEND=d3dmetal` | `-force-d3d11` | ✅ Works, slower than DXMT |
| **D3DMetal** (GPTK4) | `CX_GRAPHICS_BACKEND=d3dmetal` + GPTK4 | `-force-d3d11` | ✅ Best D3DMetal path; optional upgrade |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` | `-force-d3d11` | ⚠️ Works, no DLSS, extra Vulkan hop |
| **DirectX 12** | (default) | (none) | ❌ **Broken** — white screen, `vkd3d` DXIL failure |

### GPTK4 (Game Porting Toolkit 4) — Optional but Recommended

| Aspect | Details |
|--------|---------|
| **What it does** | Upgrades D3DMetal 3.0 → 4.0 (DirectX 12 → Metal 4, MetalFX frame-gen, HDR) |
| **Required for** | D3DMetal backend only; **not used by DXMT** |
| **macOS Requirement** | macOS 27 (beta) + Metal 4 |
| **Installation** | Manual — download "Evaluation environment for Windows games 4.x" DMG from [Apple Developer](https://developer.apple.com/download/all/?q=game%20porting%20toolkit) |
| **Redistribution** | ❌ Never bundled — you must download and install yourself |

> **Important:** GPTK4 does not affect DXMT performance. DXMT has its own D3D11→Metal implementation. If using DXMT (recommended), GPTK4 is irrelevant.

### Upscaling Support

| Backend | DLSS | TAAU | AMD FSR3 |
|---------|------|------|----------|
| **DXMT (stock 0.80)** | ❌ Black screen (NGX bug) | ✅ Recommended | ✅ Works |
| **DXMT (patched w/ NGX fix)** | ✅ Via MetalFX | ✅ | ✅ |
| **D3DMetal (GPTK3/4)** | ✅ Via MetalFX | ✅ | ✅ |
| **DXVK** | ❌ | ✅ | ✅ |

> **CrossOver 26.3 ships DXMT 0.80** with an NGX resource-parameter bug. Use **TAAU** or **AMD FSR3** until a fixed DXMT build is available. See [Technical Docs → DLSS](technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## Bottle Configuration Requirements

The `create-bottle.sh` script creates a bottle with these settings:

| Setting | Value | Purpose |
|---------|-------|---------|
| **Bottle Name** | `Arknights Endfield` | Identifier for scripts |
| **Windows Version** | Windows 11 64-bit | ACE compatibility |
| **Architecture** | `win64` | 64-bit only |
| **Graphics Backend** | `dxmt` (or `d3dmetal`) | DirectX 11 → Metal translation |
| **DLSS/MetalFX** | Enabled | Upscaling via MetalFX |
| **MSync** | Enabled (`WINEMSYNC=1`) | Mach semaphore sync for ACE timing |
| **High Resolution Mode** | **Disabled** | Causes white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |

### Bottle Environment Variables (in `cxbottle.conf`)

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = "dxmt"
DXMT_ENABLE_NVEXT = "1"
WINEMSYNC = "1"
ROSETTA_ADVERTISE_AVX = "1"
```text

---

## Network Requirements

- **Internet connection** required for:
  - Downloading CrossOver (if not already installed)
  - Downloading Gryphline launcher (~200 MB)
  - Downloading game assets (~20–30 GB)
  - Game login and online play
- **No special ports** — standard HTTPS (443) and game traffic

---

## Verification Checklist

Before starting, verify all requirements:

```bash

# 1. Apple Silicon?

[[ $(uname -m) == "arm64" ]] && echo "✅ Apple Silicon" || echo "❌ Intel Mac — NOT SUPPORTED"

# 2. macOS 15+?

sw_vers -productVersion | awk -F. '{if ($1 >= 15) print "✅ macOS 15+"; else print "❌ Too old"}'

# 3. Rosetta 2 installed?

/usr/bin/pgrep -q oahd && echo "✅ Rosetta 2" || echo "❌ Run: softwareupdate --install-rosetta --agree-to-license"

# 4. CrossOver 26.3 installed?

[[ -d "/Applications/CrossOver.app" ]] && \
  defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString | grep -q "26.3" \
  && echo "✅ CrossOver 26.3" || echo "❌ Need CrossOver 26.3 from codeweavers.com"

# 5. Xcode CLT?

xcode-select -p &>/dev/null && echo "✅ Xcode CLT" || echo "❌ Run: xcode-select --install"

# 6. Homebrew?

command -v brew &>/dev/null && echo "✅ Homebrew" || echo "❌ Install from brew.sh"

# 7. Available disk space (GB)?

df -h / | awk 'NR==2 {gsub(/G/,"",$4); if ($4 > 10) print "✅ " $4 " GB free"; else print "⚠️ Only " $4 " GB free"}'

# 8. Memory (GB)?

sysctl -n hw.memsize | awk '{gb=$1/1024/1024/1024; if (gb >= 24) print "✅ " gb " GB"; else if (gb >= 16) print "⚠️ " gb " GB (16 GB — see 16 GB guide)"; else print "❌ " gb " GB — insufficient"}'
```bash

---

## Common Requirement Issues

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 exactly; other versions have different Wine ABIs |
| **"bison version too old"** | `brew install bison` and ensure `$(brew --prefix bison)/bin` is first in PATH |
| **Build fails with `cx-llvm` missing** | Not needed — build script uses 64-bit-only toolchain; ensure you're on `build-wine.sh` from this repo |
| **Game white screens on launch** | Game reset to DirectX 12; use `-force-d3d11` or launcher's "Launch with DirectX 11" |
| **Thermal throttling on MacBook Pro** | Ensure vents clear; use `sudo powermetrics --samplers smc` to monitor; cap FPS at 60 |
| **Out of memory on 16 GB Mac** | Quit all apps (browser, Discord, etc.); use Low texture settings; see [16 GB Guide](14-performance-on-16gb-macs.md) |

---

## Next Steps

Once all requirements are met:

1. **[Quick Start →](README.md#quick-start)** — Use the Patcher.app (easiest)
2. **[Manual Installation →](installation.md)** — Build and deploy from source
3. **[Graphics & Performance →](graphics-performance.md)** — Configure backend and upscaling
4. **[Troubleshooting →](troubleshooting.md)** — If something goes wrong

---

## Related Documentation

- [Installation Guide](installation.md) — Step-by-step build, deploy, and setup
- [Graphics & Performance](graphics-performance.md) — Backend selection, GPTK4, upscaling
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — Memory-constrained optimization
- [Technical Architecture](technical.md) — Deep dive on Rosetta fixes, ACE patches, graphics pipeline
- [Troubleshooting](troubleshooting.md) — Common failures and fixes

---

*Last updated: 2026-10-15 | Tested on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3) and M3 (24 GB, macOS 26.5)*
