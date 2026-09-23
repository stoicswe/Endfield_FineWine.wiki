# Requirements

> Everything you need before you start. This page covers all hardware, software, and account requirements for building and running **Endfield_FineWine** — Arknights: Endfield on Apple Silicon through a custom-patched CrossOver Wine.

---

## Table of Contents

- [Hardware Requirements](#hardware-requirements)
- [macOS Requirements](#macos-requirements)
- [Software Dependencies](#software-dependencies)
- [CrossOver License](#crossover-license)
- [The Game](#the-game)
- [Optional: GPTK4](#optional-gptk4)
- [Disk Space & Time](#disk-space--time)
- [Pre-Flight Checklist](#pre-flight-checklist)
- [See Also](#see-also)

---

## Hardware Requirements

| Requirement | Details |
|---|---|
| **Chip** | **Apple Silicon (M-series)** — M1, M2, M3, M4, or later |
| **Intel Macs** | ❌ **Not supported.** The patched Wine is x86_64 and relies on Rosetta 2 translation, which is macOS-only on Apple Silicon. |
| **RAM** | **16 GB minimum recommended.** Endfield's GPU allocations share unified memory with everything else. On 16 GB Macs, memory (not the GPU) is the bottleneck — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md). |
| **Storage** | SSD strongly recommended. The build tree alone needs ~5 GB; the game itself adds several GB more. |

---

## macOS Requirements

| Requirement | Details |
|---|---|
| **Minimum version** | **macOS 15 (Sequoia)** |
| **Tested versions** | macOS **27.0** and macOS **26.5** |
| **Rosetta 2** | **Required.** Install with: `softwareupdate --install-rosetta --agree-to-license` |
| **Rosetta purpose** | The patched Wine is an **x86_64** build that runs under Rosetta 2 translation on Apple Silicon. Without Rosetta 2, the Wine binaries cannot execute. |

> ⚠️ **Important:** macOS versions older than 15 (Sequoia) lack AVX/AVX2 support under Rosetta 2, which affects both the build toolchain and runtime behavior. Do not attempt this project on macOS 14 or earlier.

---

## Software Dependencies

### Mandatory

| Tool | Version | Install | Purpose |
|---|---|---|---|
| **CrossOver** | **26.2** (specifically) | [codeweavers.com](https://www.codeweavers.com/crossover) | The base Wine environment. The swapped modules **must match** CrossOver 26.2's Wine 11.0 ABI. Other versions will not work. |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` | Provides `clang`, `make`, and other build essentials. |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) | Package manager for build dependencies. Must be installed for **Apple Silicon** (`/opt/homebrew`). |
| **Git** | Latest | Bundled with Xcode CLT, or `brew install git` | Cloning the repository. |

### Build Dependencies (Homebrew)

When building the patched Wine from source, the following Homebrew packages are required:

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Workflow also pulls: gphoto2 gst-plugins-base krb5 sane-backends

```yaml

> ⚠️ **The #1 documented build failure is `bison`.** Homebrew's `bison` must be **≥ 3.0** and **ahead of macOS's system bison (2.3) on PATH**, or `configure` dies with *"Your bison version is too old"* — often after a multi-hour build. Verify with `which bison` (must **not** be `/usr/bin/bison`).

### Build Notes

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so the build produces a **64-bit-only Wine** with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`). This sidesteps the now-unavailable patched CrossOver clang. See [04-building-crossover-wine.md](04-building-crossover-wine.md).
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). This is fine — only 3 core modules are swapped into CrossOver, which already provides everything else.

---

## CrossOver License

- **CrossOver must be licensed.** A licensed install from [codeweavers.com](https://www.codeweavers.com/crossover) is required.
- **Version must be 26.2.** The swapped Wine modules are built against CrossOver 26.2's Wine 11.0 ABI. Using a different version will cause the swap to fail or produce undefined behavior.
- CrossOver is a commercial product. This project patches its Wine component under the LGPL and does not redistribute CrossOver itself.

---

## The Game

| Requirement | Details |
|---|---|
| **Title** | **Arknights: Endfield** |
| **License** | A **licensed copy** of the game |
| **Installation** | Installed via the **Gryphline launcher** into a CrossOver bottle |
| **Source** | Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com) |
| **Note** | The game is **not** included in or distributed by this project. You bring your own licensed copy. |

---

## Optional: GPTK4

| | |
|---|---|
| **What** | Apple's **Game Porting Toolkit 4** — upgrades the bundled D3DMetal 3.0 to **D3DMetal 4** (DirectX 12 → Metal 4, MetalFX frame generation, HDR) |
| **When** | Released **June 2026**; macOS 27-era software |
| **Recommendation** | **Optional.** CrossOver 26.2 already bundles **D3DMetal 3.0**, which is sufficient for Endfield to run well. GPTK4 is an advanced upgrade for the newest/fastest path. |
| **Platform** | Apple Silicon only; Rosetta 2 required |
| **License** | Apple's evaluation-only software — download yourself; you may not redistribute it |
| **See also** | [graphics-performance.md](graphics-performance.md) — full GPTK4 installation instructions |

> ⚠️ **On macOS 26:** Stay on CrossOver's bundled **D3DMetal 3.0**. GPTK4 is macOS 27-era software and is not needed on older macOS versions.

---

## Disk Space & Time

| Resource | Estimate |
|---|---|
| **Build tree** | **~5 GB** |
| **Build time** | **~20–60 minutes** (depends on Mac model and load) |
| **CrossOver installation** | ~1–2 GB |
| **Game installation** | Several GB (downloaded via Gryphline launcher) |
| **Total** | **~10–15 GB** free space recommended |

---

## Pre-Flight Checklist

Before you begin, verify each item:

- [ ] **Mac is Apple Silicon** (M-series). Run `uname -m` — it should return `arm64`.
- [ ] **macOS is 15 (Sequoia) or newer.** Run `sw_vers` to check.
- [ ] **Rosetta 2 is installed.** Run `softwareupdate --install-rosetta --agree-to-license` if not.
- [ ] **CrossOver 26.2** is installed and licensed from [codeweavers.com](https://www.codeweavers.com/crossover).
- [ ] **Xcode CLT** is installed (`xcode-select --install`).
- [ ] **Homebrew** is installed for Apple Silicon (`/opt/homebrew`).
- [ ] **bison ≥ 3.0** is available on PATH (`which bison` — must not be `/usr/bin/bison`).
- [ ] **Licensed copy of Arknights: Endfield** is available.
- [ ] **~10–15 GB of free disk space.**
- [ ] **Patience** — the first build takes 20–60 minutes.

```bash

# Quick verification script

echo "=== Chip ===" && uname -m
echo "=== macOS ===" && sw_vers
echo "=== Rosetta ===" && softwareupdate --install-rosetta --agree-to-license 2>&1 || echo "Rosetta already installed"
echo "=== CrossOver ===" && defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString 2>/dev/null || echo "CrossOver not found"
echo "=== bison ===" && which bison && bison --version | head -1
echo "=== Homebrew ===" && brew --version 2>/dev/null || echo "Homebrew not found"
```html

---

## Using the Patcher.app (Simplified Path)

If you prefer not to build from source, you can use the **FineWine Patcher.app** — a GUI tool that handles the module swap and re-signing without any developer tools:

> See [patcher-app/README.md](../patcher-app/README.md) for details. The Patcher.app still requires all the same system requirements listed above (Apple Silicon, macOS 15+, CrossOver 26.2, Rosetta 2, licensed game).

---

## See Also

- [installation.md](installation.md) — Full step-by-step build, deploy, bottle creation, and launch instructions
- [graphics-performance.md](graphics-performance.md) — Graphics backends, D3DMetal, DX11 rule, GPTK4 upgrade
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes
- [04-building-crossover-wine.md](04-building-crossover-wine.md) — Detailed build instructions and toolchain notes
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) — Code-signing, SIP, and the swap mechanism
- [scripts/README.md](../scripts/README.md) — Every script, including the failure-capture helper
- [README.md](../README.md) — Project overview and documentation index
