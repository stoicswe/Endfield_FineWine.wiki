# Endfield_FineWine — Getting Started: Requirements

## Overview

This page lists all hardware, software, and environmental requirements needed to build, deploy, and run **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine project. Ensure all requirements are met before proceeding to the [installation](installation.md) step.

---

## System Requirements

### Mac Hardware

| Requirement | Details |
|---|---|
| **Processor** | Apple Silicon (M-series): M1, M2, M3, or M4. Intel-based Macs are **not supported**. |
| **Architecture** | ARM64 (Apple Silicon native). The build and runtime are x86_64 under Rosetta 2, or native arm64 with FEX. |
| **Memory (RAM)** | **16 GB minimum** recommended. 24 GB+ strongly recommended for optimal performance, especially with GPTK4. MacBook Air is **not recommended** due to lack of active cooling and thermal throttling under sustained load. |
| **Storage** | ~5 GB free disk space for the build tree and runtime. Additional space needed for the CrossOver app, bottles, and game files. |
| **GPU** | Apple Silicon GPU (integrated). Performance varies by chip: M4 Pro/M3 Pro target ~120 FPS on Max settings; base M1–M4 with 16 GB reach ~45–60 FPS on Medium/Low. |

### macOS

| Requirement | Details |
|---|---|
| **Version** | **macOS 15 (Sequoia) or newer** recommended. Tested on macOS 27.0 and macOS 26.5. |
| **Updates** | Ensure your Mac is running the latest macOS point release for best compatibility with Rosetta 2 and CrossOver. |
| **SIP** | System Integrity Protection must not be disabled for `/Applications`. CrossOver patches do not require `csrutil disable`. |

### Rosetta 2

| Requirement | Details |
|---|---|
| **Installation** | Required. Run: `softwareupdate --install-rosetta --agree-to-license` |
| **Purpose** | The patched Wine is x86_64; Rosetta 2 translates x86_64 instructions to ARM64 at runtime. Without Rosetta 2, the Wine binary cannot execute. |
| **Verification** | Confirm Rosetta is active: `sysctl -n sysctl.proc_translated` should return `1` when running x86_64 Wine processes. |

### CrossOver

| Requirement | Details |
|---|---|
| **Version** | **CrossOver 26.3** specifically. The swapped modules must match the build's Wine 11.0 ABI. |
| **License** | A licensed CrossOver install from [codeweavers.com](https://www.codeweavers.com/crossover). The free trial is sufficient for building and testing, but a licensed copy is required for production use. |
| **Bundle Identifier** | The patched app will have `CFBundleIdentifier` set to `com.codeweavers.CrossOvEF` to isolate it from the stock CrossOver. |
| **SIP/Quarantine** | No need to disable SIP. The swap script handles code-signing and quarantine removal automatically. |

### Build Dependencies

| Requirement | Details |
|---|---|
| **Xcode Command Line Tools** | Run: `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`). Required for: `bison`, `mingw-w64`, `meson`, `pkg-config`, and other build tools. |
| **Bison** | Version **≥ 3.0** required. Homebrew's system bison is 2.3; use `brew install bison` and ensure it's first on PATH. |
| **Clang/LLVM** | The DIY FOSS build uses **standard Apple/Homebrew clang** for a 64-bit-only Wine (no `win32on64`/`cx-llvm` needed, since Endfield is 64-bit only). If `cx-llvm` is available via `brew tap gcenx/wine`, it can be used but is not required. |
| **Git** | For cloning the repository and fetching source. |
| **Make & Flex** | Standard build tools. |

### The Game

| Requirement | Details |
|---|---|
| **License** | A **licensed copy of Arknights: Endfield**. The game must be installed via the **Gryphline launcher** into a CrossOver bottle. |
| **Launcher** | The Gryphline launcher (`Launcher.exe`) is required for game installation and launch. Direct `Endfield.exe` launches are **not supported** on recent game builds. |
| **Installation Path** | The game must be installed into a CrossOver bottle named `Arknights Endfield` (or equivalent). |

### Disk and Time

| Requirement | Details |
|---|---|
| **Disk Space** | ~5 GB for the build tree. The full runtime and packaged app may use additional space. |
| **Build Time** | ~20–60 minutes depending on machine speed and whether dependencies are cached. |
| **Runtime Time** | Initial bottle creation and game installation: ~5–15 minutes. First launch may take longer due to shader compilation. |

### GPTK4 (Highly Recommended, Optional)

| Requirement | Details |
|---|---|
| **Purpose** | Apple's Game Porting Toolkit 4 (GPTK4) provides D3DMetal 4, significant performance gains (~120 FPS on M4 Pro, ~50% RAM reduction), and MetalFX frame generation. |
| **Download** | From [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). Sign in with an Apple ID (free Developer account historically sufficient). Download **"Evaluation environment for Windows games 4.x"** DMG. |
| **Integration** | GPTK4 is **optional** but highly recommended for best performance. The FineWine Patcher can install it automatically via the GUI, or manually via `scripts/swap-into-crossover.sh`. |
| **Compatibility** | GPTK4 requires macOS 27 (beta) or later. On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version — no action needed. |
| **Note** | GPTK4 is evaluation-only software; you must download it yourself. This repository does not bundle or redistribute it. |

---

## Build and Deploy Prerequisites

### Scripts and Tools

| Requirement | Details |
|---|---|
| **Repository** | Clone `Endfield_FineWine` from GitHub: `git clone <url>` |
| **Scripts** | All build, swap, and bottle scripts are in the `scripts/` directory. Key scripts: |
| - `scripts/build-wine.sh` | Builds the patched Wine from source. |
| - `scripts/swap-into-crossover.sh` | Deploys patched modules into a CrossOver copy and re-signs the bundle. |
| - `scripts/create-bottle.sh` | Creates the `Arknights Endfield` bottle with configured settings. |
| - `scripts/launch-endfield.sh` | Launches the game from the Gryphline launcher or directly. |
| **Permissions** | Terminal must have access to `/Applications`, `~/Library/Application Support/`, and `/usr/local/bin/`. |
| **Code Signing** | The swap script handles ad-hoc signing (`codesign --force --sign -`) and quarantine removal (`xattr -drs com.apple.quarantine`). No manual signing is required. |

### Known Conflicts and Caveats

| Issue | Resolution |
|---|---|
| **CrossOver 27+** | CrossOver 27 retires `win32on64`/32-bit bottles and Intel Mac support. Stick to CrossOver 26.3 for this project. |
| **Rosetta 2 removal** | CodeWeavers plans to drop Rosetta 2 ahead of macOS ~28 (2027). This project currently relies on Rosetta 2; native arm64 Wine is a future goal. |
| **GPTK4 on macOS 26** | Do not install GPTK4 on macOS 26; stay on the bundled D3DMetal 3.0. GPTK4 is for macOS 27+. |
| **DXMT 0.80 DLSS bug** | CrossOver 26.3's bundled DXMT 0.80 has an NGX bug causing black screens with DLSS. Use TAAU or AMD FSR3 with stock DXMT, or install a fixed DXMT build. |
| **Launcher crash (QtWebEngine)** | The Gryphline launcher's Chromium renderer may crash under Wine GUI path. Use the direct `wine --cx-app` path as workaround (see [troubleshooting.md](troubleshooting.md)). |
| **Game updates resetting renderer** | Game updates can reset the renderer to DirectX 12, causing a white screen. Re-select DirectX 11 via the launcher or `-force-d3d11`. |

---

## Quick Checklist

Before starting, verify you have:

- [ ] Apple Silicon Mac (M1–M4)
- [ ] macOS 15+ (27.0 or 26.5 tested)
- [ ] Rosetta 2 installed and active
- [ ] Licensed CrossOver 26.3
- [ ] ~5 GB free disk space
- [ ] Licensed Arknights: Endfield + Gryphline launcher
- [ ] (Optional but recommended) GPTK4 DMG downloaded for macOS 27+
- [ ] Homebrew installed with bison ≥ 3.0 on PATH
- [ ] Xcode CLT installed

---

## Related Documentation

- [installation.md](installation.md) — Full build, deploy, and launch steps
- [graphics-performance.md](graphics-performance.md) — Backend selection, GPTK4, and performance tuning
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — Memory-constrained Mac guidance
- [technical.md](technical.md) — Technical architecture and under-the-hood details
- [04-building-crossover-wine.md](04-building-crossover-wine.md) — Building Wine from source details
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) — Deploying patched modules into CrossOver

---

## Version History

| Date | Change |
|---|---|
| 2026-09-23 | Initial requirements documentation for Endfield_FineWine |
| 2026-10-15 | Added GPTK4 section, updated CrossOver version requirements |
| 2026-12-04 | Updated macOS version requirements, added performance notes, clarified GPTK4 compatibility |

---

*This requirements page is part of the Endfield_FineWine Getting Started section. All requirements are subject to change as the project evolves. Check the repository [README](../README.md) and wiki for the latest updates.*