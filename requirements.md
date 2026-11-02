# System Requirements

Complete hardware, software, and environment requirements for running **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine patched CrossOver Wine.

---

## Hardware Requirements

### Supported Systems

| Requirement | Specification | Notes |
|-------------|---------------|-------|
| **Architecture** | **Apple Silicon (M-series) only** | M1, M2, M3, M4 families. **Intel Macs are not supported.** |
| **CPU** | M-series Pro/Max/Ultra recommended | Base M-chips work but are GPU-bound at higher resolutions. MacBook Air (any chip) is **not recommended** — no active cooling. |
| **RAM** | **16 GB minimum**, 24 GB+ recommended | Unified memory is shared with GPU. 16 GB runs but is memory-constrained; 24 GB+ provides comfortable headroom. |
| **Storage** | ~5 GB for build tree + game install | Game itself requires ~30–40 GB. SSD required. |
| **Display** | Native Retina or external | High Resolution Mode (192 DPI) causes white screen — **must be disabled**. |

### Thermal Considerations

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling. Sustained Rosetta 2 translation under load causes severe thermal throttling, stuttering, and freezes within minutes.

- **Expected temperatures:** ~90 °C on actively cooled MacBook Pro / Mac Studio / Mac mini under sustained play
- **Apple Silicon thermal limit:** 100–105 °C before hard throttling
- **Mitigation:** Quit all background apps (browsers, Discord, Creative Cloud, AI tools) before launching

---

## Software Requirements

### macOS

| Version | Status | Notes |
|---------|--------|-------|
| **macOS 15 (Sequoia)** | ✅ Minimum supported | Rosetta 2 AVX/AVX2 support added |
| **macOS 26.5** | ✅ Tested | Stable baseline |
| **macOS 27.0 (beta)** | ✅ Tested | Required for GPTK4 / D3DMetal 4 |

### Rosetta 2

**Required** — the patched Wine is x86_64 and runs under Rosetta 2 translation.

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### CrossOver

| Version | Status | Source |
|---------|--------|--------|
| **CrossOver 26.3** | ✅ **Required** | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) |

> **Critical:** The patched modules are built against CrossOver 26.3's Wine 11.0 ABI. Other versions (26.2, 27.x) will **not work** — the module swap will fail or produce runtime crashes.

### Development Toolchain (for manual build)

| Tool | Version | Install Command |
|------|---------|-----------------|
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest (Apple Silicon, `/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **bison** | ≥ 3.0 (must be first on PATH) | `brew install bison` |
| **mingw-w64** | Latest | `brew install mingw-w64` |
| **meson** | Latest | `brew install meson` |
| **pkg-config** | Latest | `brew install pkg-config` |
| **git** | Latest | Included with Xcode CLT |

> **Note:** The build uses the **standard toolchain** (Apple/Homebrew clang + mingw-w64). No `cx-llvm` or custom CrossOver clang is needed because Endfield is 64-bit only — we build a 64-bit-only Wine, sidestepping the `win32on64` compiler requirement.

---

## Game Requirements

| Component | Requirement |
|-----------|-------------|
| **Arknights: Endfield** | Licensed copy, installed via Gryphline launcher |
| **Gryphline Launcher** | Downloaded from [endfield.gryphline.com](https://endfield.gryphline.com) |
| **Game Installation** | Must be installed **into the CrossOver bottle** via the patched CrossOver app |

---

## Optional Enhancements

### Apple Game Porting Toolkit 4 (GPTK4) — Highly Recommended

| Aspect | Details |
|--------|---------|
| **What it provides** | D3DMetal 4.0 (DirectX 12 → Metal 4, MetalFX frame generation, HDR) |
| **Performance gain** | ~50% RAM reduction, 120 FPS on M4 Pro (vs ~60 FPS on D3DMetal 3.0) |
| **macOS requirement** | **macOS 27 (beta)** — GPTK4 is macOS 27-era software |
| **Installation** | Manual: mount Apple's *"Evaluation environment for Windows games 4.x"* DMG and apply via `swap-into-crossover.sh` or FineWine Patcher.app |
| **License** | **Evaluation-only** — you must download it yourself from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/). This project **cannot bundle or redistribute it**. |

> **Important:** GPTK4 upgrades the **D3DMetal backend only**. It does **not** affect the **DXMT backend** (which has its own D3D11→Metal implementation). For the recommended DXMT + `-force-d3d11` path, GPTK4 is **not required**.

### MoltenVK (for Vulkan renderer)

| Version | Status | Notes |
|---------|--------|-------|
| **1.4.2+** | ✅ Required for Vulkan | CrossOver 26.3 bundles 1.2.10 (has swapchain bug). Patched MoltenVK 1.4.2 is included in FineWine Patcher.app and `swap-into-crossover.sh`. |
| **Patched MoltenVK** | ✅ Recommended | Fixes: GPU hang on Snowy Forest teleport, TAAU/FSR3 artifacts, pipeline cache stutter. Source: `patches/x64/moltenvk` (ported from mary-ext's fork). |

---

## Network Requirements

- **Internet connection** required for:
  - Downloading CrossOver (licensed)
  - Downloading Gryphline launcher (~200 MB)
  - Downloading game assets (~30–40 GB)
  - Git clone of this repository
  - Homebrew package installation
  - (Optional) GPTK4 DMG from Apple Developer portal

---

## Compatibility Matrix

| Configuration | CrossOver 26.3 | macOS 26.5 | macOS 27.0 | GPTK4 | DXMT Backend | D3DMetal Backend | Vulkan Backend |
|---------------|----------------|------------|------------|-------|--------------|------------------|----------------|
| **M4 Pro 24 GB** | ✅ | ✅ | ✅ | ✅ | ✅ Best (120 FPS) | ✅ Good (~60 FPS) | ✅ Works (half RAM) |
| **M3 Pro 24 GB** | ✅ | ✅ | ✅ | ✅ | ✅ Excellent | ✅ Good | ✅ Works |
| **Base M3 24 GB** | ✅ | ✅ | ✅ | ✅ | ✅ Good (cap 60 FPS) | ✅ Playable | ✅ Works |
| **16 GB (any M)** | ✅ | ✅ | ✅ | ✅ | ✅ Playable (Low/Med) | ⚠️ Memory pressure | ✅ Better RAM usage |
| **MacBook Air** | ❌ | ❌ | ❌ | ❌ | ❌ Thermal throttle | ❌ Thermal throttle | ❌ Thermal throttle |
| **Intel Mac** | ❌ | ❌ | ❌ | ❌ | ❌ Not supported | ❌ Not supported | ❌ Not supported |

---

## Verification Checklist

Before starting, verify each item:

```bash

# 1. Apple Silicon?

uname -m

# → arm64

# 2. macOS 15+?

sw_vers

# → ProductVersion: 15.x or 26.x or 27.x

# 3. Rosetta 2 installed?

/usr/bin/pgrep -q oahd && echo "Rosetta 2 running" || echo "Install Rosetta 2"

# 4. CrossOver 26.3 installed?

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# → 26.3.0

# 5. Xcode CLT?

xcode-select -p

# → /Library/Developer/CommandLineTools

# 6. Homebrew on Apple Silicon?

brew --prefix

# → /opt/homebrew

# 7. bison ≥ 3.0 first on PATH?

which bison

# → /opt/homebrew/bin/bison (NOT /usr/bin/bison)

bison --version | head -1

# → bison (GNU Bison) 3.8.x

# 8. mingw-w64, meson, pkg-config?

brew list mingw-w64 meson pkg-config
```yaml

---

## Known Incompatibilities

| Component | Issue | Workaround |
|-----------|-------|------------|
| **High Resolution Mode** (bottle setting) | White screen | **Must be disabled** |
| **DirectX 12 renderer** (game default) | White screen, `Cannot load DXIL conversion library` | Force DirectX 11 via launcher dropdown or `-force-d3d11` |
| **CrossOver 26.3 stock DXMT 0.80 + DLSS** | Black screen (`NGX: missing evaluation parameter Color`) | Use **TAAU** or **AMD FSR3**; DLSS needs DXMT NGX fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) |
| **Stock MoltenVK 1.2.10** | Black window after FPS/V-Sync change | Upgrade to 1.4.2+ (included in FineWine) |
| **Launcher via CrossOver GUI Start button** | QtWebEngine renderer crashes (`0xe0000008`) | Launch via `wine --cx-app` command (see [Installation](installation.md#5-run-the-game)) |
| **Direct `Endfield.exe` launch** | Black window on recent builds | **Not supported** — use Gryphline launcher |

---

## Next Steps

Once all requirements are verified:

1. **[Quick Start](README.md#quick-start)** — Use the FineWine Patcher.app (easiest)
2. **[Manual Build & Installation](installation.md)** — Build from source if you prefer full control
3. **[Graphics & Performance](graphics-performance.md)** — Configure backends, GPTK4, upscaling
4. **[Troubleshooting](troubleshooting.md)** — If something goes wrong

---

## Related Documentation

- [Installation Guide](installation.md) — Step-by-step build, deploy, bottle creation, and launch
- [Graphics & Performance](graphics-performance.md) — Backend selection, GPTK4, upscaling, Vulkan
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — Memory-constrained tuning
- [Technical Architecture](technical.md) — How the patches work under the hood
- [Troubleshooting](troubleshooting.md) — Common failures and fixes
- [NotProton Integration](notproton.md) — Running via Steam with NotProton
