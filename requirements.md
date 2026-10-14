# System Requirements

Complete hardware, software, and environment requirements for running **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine patched CrossOver Wine.

---

## Overview

| Category | Requirement | Notes |
|---|---|---|
| **Architecture** | Apple Silicon (M-series) only | Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **CrossOver** | **26.3** exactly | Must match Wine 11.0 ABI; licensed copy required |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Memory** | 16 GB minimum, 24 GB+ recommended | Unified memory shared with GPU |
| **Storage** | ~5 GB for build + game install | SSD strongly recommended |

---

## Hardware Requirements

### ✅ Supported Macs

| Mac Model | Minimum Chip | Recommended Chip | Notes |
|---|---|---|---|
| MacBook Pro (14"/16") | M1 Pro / M2 Pro / M3 Pro / M4 Pro | M3 Pro / M4 Pro / M4 Max | Active cooling required |
| Mac Studio | M1 Max / M1 Ultra / M2 Max / M2 Ultra | M2 Ultra | Best sustained performance |
| Mac mini | M1 / M2 / M4 / M4 Pro | M4 Pro | Adequate cooling |
| Mac Pro | M2 Ultra | M2 Ultra | Overkill but works |

### ❌ Explicitly Unsupported

| Mac Model | Reason |
|---|---|
| **MacBook Air (any generation)** | No active cooling → severe thermal throttling within minutes |
| **Intel-based Macs** | Rosetta 2 translates x86_64→ARM64; Intel runs natively but Wine build is x86_64-only |
| **Macs with < 16 GB RAM** | Game + GPU allocations exceed available unified memory |

### Memory Considerations

| RAM | Playability | Notes |
|---|---|---|
| **8 GB** | ❌ Not playable | System + game + GPU VRAM exceeds physical memory |
| **16 GB** | ⚠️ Playable with compromises | Must close all background apps; Low/Medium settings; see [16 GB Performance Guide](14-performance-on-16gb-macs.md) |
| **24 GB** | ✅ Recommended | Comfortable headroom for Max settings |
| **32 GB+** | ✅ Optimal | No memory pressure; future-proof |

> **Why unified memory matters:** The game allocates **5–6 GB of GPU VRAM** from the same unified memory pool as system RAM. A PC with 16 GB RAM + 8 GB VRAM has effectively 24 GB; a 16 GB Mac has only 16 GB total.

### Thermal Requirements

- **Active cooling is mandatory** — MacBook Pro, Mac Studio, Mac mini, Mac Pro only
- Expect **~90 °C** sustained temperatures on M-series Pro/Max chips
- MacBook Air will thermal-throttle to unusable performance within 5–10 minutes
- Quit browsers, Discord, Creative Cloud, and other heavy apps before launching

---

## Software Requirements

### macOS Version

| Version | Status | Notes |
|---|---|---|
| **macOS 27.0 (beta)** | ✅ Tested | Best DXMT + GPTK4 support |
| **macOS 26.5 (Sequoia)** | ✅ Tested | Stable baseline |
| **macOS 15.0–15.x (Sequoia)** | ✅ Supported | Minimum for AVX2 via Rosetta 2 |
| **macOS 14.x (Sonoma)** | ⚠️ Untested | May work but not validated |
| **macOS < 14** | ❌ Unsupported | No Rosetta 2 AVX2; CrossOver 26+ requires 14+ |

### CrossOver

| Version | Status | Notes |
|---|---|---|
| **26.3** | ✅ **Required** | Wine 11.0 ABI; patched modules must match exactly |
| 26.2 | ⚠️ May work | Not tested; ABI differences possible |
| 27.x | ❌ Not yet | CrossOver 27 drops 32-bit; architecture changes |
| < 26 | ❌ Unsupported | Wine version too old; missing DXMT/ntsync |

> **Licensed copy required** — Purchase from [codeweavers.com](https://www.codeweavers.com/crossover). The patched modules are swapped into your licensed CrossOver.app.

### Rosetta 2

```bash

# Required for x86_64 Wine translation on Apple Silicon

softwareupdate --install-rosetta --agree-to-license
```bash

- Installs automatically on first x86_64 binary execution if missing
- Run explicitly to avoid first-launch delay
- **AVX2 support requires macOS 15+** — CrossOver's `wine` wrapper exports `ROSETTA_ADVERTISE_AVX=1` automatically

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

Required for:
- `clang` / `clang++` (system compiler for 64-bit Wine build)
- `make`, `ld`, `codesign`, `install_name_tool`
- SDK headers for Wine configure

### Homebrew (Apple Silicon)

```bash

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Required packages for Wine build

brew install bison mingw-w64 meson pkg-config git
```bash

| Package | Purpose | Minimum Version |
|---|---|---|
| `bison` | Wine parser generator | **≥ 3.0** (macOS ships 2.3 — must be first in PATH) |
| `mingw-w64` | Windows cross-compiler | Any recent |
| `meson` | Build system (for MoltenVK) | ≥ 1.0 |
| `pkg-config` | Library detection | Any |
| `git` | Source fetching | Any |

> **Critical:** Ensure Homebrew `bison` is first in PATH:
> ```bash
> echo 'export PATH="$(brew --prefix bison)/bin:$PATH"' >> ~/.zprofile
> source ~/.zprofile
> which bison  # Must show /opt/homebrew/bin/bison, NOT /usr/bin/bison
> ```

---

## Build Dependencies (for Local Compilation)

If building the patched Wine from source instead of using the Patcher.app:

### Disk Space

| Component | Space Required |
|---|---|
| CrossOver Wine source tarball | ~142 MB |
| Build tree (`build/wine-build64`) | ~3–4 GB |
| Temporary files / ccache | ~1–2 GB |
| **Total** | **~5–6 GB** |

### Build Time Estimates

| Machine | Clean Build | Incremental |
|---|---|---|
| M4 Pro (12-core) | ~10–15 min | ~2–5 min |
| M3 Pro / M2 Pro | ~15–25 min | ~3–8 min |
| M1 Pro / M1 Max | ~25–40 min | ~5–10 min |
| Base M1 / M2 / M3 / M4 (8–10 core) | ~30–60 min | ~5–15 min |
| CI (3 vCPU) | 1.5–2.5 hours | N/A |

### Network

- Internet access required for:
  - Downloading CrossOver Wine source (~142 MB from CodeWeavers)
  - Fetching dw-proton patches (GitHub)
  - Homebrew package installation
  - GPTK4 DMG download from Apple Developer (optional)

---

## Optional but Recommended

### Apple Game Porting Toolkit 4 (GPTK4)

| Aspect | Details |
|---|---|
| **What it provides** | D3DMetal 4.0 — DirectX 12 → Metal 4 translation, MetalFX frame generation, HDR |
| **Performance impact** | ~50% RAM reduction, better DX12 shader compilation |
| **Required for** | DX12 rendering path; **not required for DXMT + DX11** (recommended path) |
| **macOS requirement** | macOS 27 (beta) for GPTK4; macOS 26 uses bundled D3DMetal 3.0 |
| **License** | Evaluation-only — **download yourself from Apple Developer**; cannot be redistributed |
| **Installation** | Mount DMG → `GPTK_DIR=/Volumes/.../redist/lib/external ./scripts/swap-into-crossover.sh` |

> **Important:** GPTK4 upgrades the **D3DMetal** backend only. The recommended **DXMT + `-force-d3d11`** path does not use D3DMetal and does not require GPTK4.

### MoltenVK (for Vulkan renderer)

| Version | Status | Notes |
|---|---|---|
| CrossOver bundled (1.2.10) | ❌ Broken | Swapchain recreation bug → black screen on FPS/V-Sync change |
| **Stock 1.4.2** | ✅ Works | Fixes swapchain bug; install via `swap-into-crossover.sh` |
| **Patched (this repo)** | ✅ Best | Fixes Snowy Forest GPU hang, TAAU artifacts; bundled in Patcher.app 1.1.0+ |

---

## Known Incompatible Configurations

| Configuration | Issue | Workaround |
|---|---|---|
| **NVIDIA DLSS enabled in-game** | Black screen under DXMT | Use **TAAU** or **AMD FSR3** instead |
| **High Resolution Mode** (bottle setting) | White screen | Leave disabled ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |
| **DirectX 12 renderer** (game default) | `Cannot load DXIL conversion library` → white screen | Force **DirectX 11** via launcher dropdown or `-force-d3d11` |
| **Vulkan renderer** (game default) | Requires MoltenVK 1.4.2+; experimental | Use DX11 instead; see [Vulkan notes](graphics-performance.md#experimental-the-vulkan-renderer) |
| **Overwriting `d3d11/d3d12/dxgi.dll` with GPTK copies** | `unityplayer.dll` error 1114 | Never do this; use CrossOver's backend mechanism only |
| **Launching from Spotlight/Launchpad stubs** | "Damaged app" / signature verification fails | Launch from **CrossOver_Endfield_Patch.app** GUI only |
| **Multiple game instances** | File locking conflicts ("process cannot access file") | Quit all instances; start only one |

---

## Quick Verification Checklist

Before starting installation, verify:

```bash

# 1. Apple Silicon?

[[ $(uname -m) == "arm64" ]] && echo "✅ Apple Silicon" || echo "❌ Intel - UNSUPPORTED"

# 2. macOS 15+?

sw_vers -productVersion | awk -F. '{if ($1 >= 15) print "✅ macOS 15+"; else print "❌ Too old"}'

# 3. Rosetta 2 installed?

/usr/bin/pgrep -q oahd && echo "✅ Rosetta 2" || echo "⚠️ Run: softwareupdate --install-rosetta --agree-to-license"

# 4. CrossOver 26.3 installed?

[[ -d "/Applications/CrossOver.app" ]] && \
  defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString | grep -q "26.3" \
  && echo "✅ CrossOver 26.3" || echo "❌ Install CrossOver 26.3 from codeweavers.com"

# 5. Xcode CLT?

xcode-select -p &>/dev/null && echo "✅ Xcode CLT" || echo "❌ Run: xcode-select --install"

# 6. Homebrew + bison ≥ 3.0?

command -v brew &>/dev/null && [[ $(bison --version | head -1 | grep -oE '[0-9]+\.[0-9]+') > "2.3" ]] \
  && echo "✅ Homebrew + bison" || echo "❌ Install Homebrew + bison"

# 7. Free disk space ≥ 10 GB?

df -h / | awk 'NR==2 {gsub(/[G%]/,"",$4); if ($4 >= 10) print "✅ Disk space"; else print "❌ Low disk space"}'
```bash

---

## Next Steps

| Path | Document |
|---|---|
| **Quick start with Patcher.app** | [Installation Guide → Patcher.app](installation.md#using-the-patcherapp) |
| **Manual build from source** | [Installation Guide → Manual Build](installation.md#manual-build-and-installation) |
| **Graphics backend selection** | [Graphics & Performance](graphics-performance.md) |
| **Troubleshooting common issues** | [Troubleshooting](troubleshooting.md) |
| **Performance on 16 GB Macs** | [16 GB Performance Guide](14-performance-on-16gb-macs.md) |

---

## Related Documentation

- [Installation & Setup](installation.md) — Complete step-by-step installation
- [Graphics & Performance](graphics-performance.md) — Backend selection, GPTK4, upscaling
- [Troubleshooting](troubleshooting.md) — Common failures and fixes
- [Technical Architecture](technical.md) — Deep dive on Rosetta fixes, anti-cheat patches, module swap
- [16 GB Mac Performance](14-performance-on-16gb-macs.md) — Memory-constrained optimization

---

*Last updated: 2026-09-23 | Tested on M4 Pro / macOS 27.0 / CrossOver 26.3*
