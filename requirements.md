# Requirements

> **Getting Started** — Step 1 of 4

Before you begin, verify that your Mac meets the requirements. This page covers **hardware**, **software**, and **setup prerequisites** for running **Arknights: Endfield** on Apple Silicon through a custom-patched CrossOver Wine.

---

## Overview

The Endfield_FineWine project requires a specific combination of hardware, software, and licenses. The core requirement is an **Apple Silicon Mac** running a supported version of macOS, with a licensed copy of **CrossOver 26.3** and a licensed copy of **Arknights: Endfield**. Additionally, you'll need development tools if building from source, and optionally Apple's Game Porting Toolkit 4 (GPTK4) for best performance.

---

## 1. Hardware Requirements

### 1.1 Supported Macs

| Requirement | Details |
|---|---|
| **Architecture** | Apple Silicon (M-series: M1, M2, M3, M4, Pro, Max, Ultra). **Intel Macs are not supported.** |
| **Cooling** | **Actively cooled** (MacBook Pro, Mac Studio, Mac mini). **MacBook Air is OFF-LIMITS** — no active cooling leads to severe thermal throttling. |
| **RAM** | **16 GB minimum** (playable at Low settings). **24 GB+ recommended** for Max settings at ~120 FPS. |
| **Storage** | ~5 GB free for the build tree (if building from source). |

> **Performance varies by chip:**
> - **M4 Pro / M3 Pro / M4 Max (24 GB+):** ~120 FPS at Max settings with DXMT + `-force-d3d11`
> - **Base M1 / M2 / M3 / M4 (16 GB):** ~45–60 FPS at Medium/Low settings
> - **M3 (8-core, 24 GB):** ~45–60 FPS at 1080p-class resolution; GPU becomes co-bottleneck above ~1440p
>
> Full per-chip breakdown: **[docs/performance.md](performance.md)**

### 1.2 Why Apple Silicon?

The patched Wine is an **x86_64 build** that runs under **Rosetta 2** translation. The anti-cheat patches (particularly the `#ifdef __x86_64__` int3 dispatcher spoof) only compile into an x86_64 Wine. A native arm64 CrossOver build would not contain these fixes.

---

## 2. Software Requirements

### 2.1 Operating System

| Requirement | Version |
|---|---|
| **macOS** | **15 (Sequoia) or newer** |
| **Tested versions** | macOS 27.0, macOS 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |

> **GPTK4 note:** Apple's Game Porting Toolkit 4 targets **macOS 27 (beta)** + Metal 4. On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

### 2.2 Required Software

| Component | Version | Source |
|---|---|---|
| **CrossOver** | **26.3** specifically | [codeweavers.com](https://www.codeweavers.com/crossover) (licensed) |
| **Wine** (bundled) | Wine 11.0 | Included with CrossOver 26.3 |
| **Rosetta 2** | Latest | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |
| **Arknights: Endfield** | Licensed copy | [endfield.gryphline.com](https://endfield.gryphline.com) |

### 2.3 Optional but Recommended

| Component | Version | Purpose |
|---|---|---|
| **GPTK4 (Game Porting Toolkit 4)** | 4.x | Upgrades D3DMetal 3.0 → 4.0; improves Metal shader compilation and resource management. **~50% RAM reduction, 120 FPS on M4 Pro.** |
| **DXMT** (bundled) | 0.80 (CrossOver 26.3) | D3D11→Metal translation layer. Use TAAU or FSR3 with stock build. |

> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

---

## 3. Build Dependencies (for Manual Build)

If building the patched Wine from source (rather than using the pre-built patcher), you'll need:

### 3.1 Homebrew Packages

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk

# Optional

brew install sdl2
```yaml

> **⚠️ Critical: bison version.** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old" — often *after* a multi-hour build. Verify with `which bison` (must NOT be `/usr/bin/bison`).

### 3.2 Disk Space & Time

| Resource | Estimate |
|---|---|
| **Build tree** | ~5 GB |
| **Build time (10-core M4)** | ~10 minutes |
| **Build time (fewer cores)** | 1.5–2.5 hours (cold on 3-vCPU CI runner) |
| **CrossOver source download** | ~142 MB |

### 3.3 Build Tools

| Tool | Purpose |
|---|---|
| `git` | Clone the repository and apply patches |
| `make` | Build the patched Wine |
| `clang` / `clang++` | Compiler (from Xcode CLT) |
| `install_name_tool` | Fix rpath on `ntdll.so` |
| `codesign` | Re-seal the patched app bundle |
| `ditto` | Copy bundles with attributes preserved |

---

## 4. Required Licenses

> **You must own licensed copies of:**
> 1. **CrossOver** — from [CodeWeavers](https://www.codeweavers.com/crossover)
> 2. **Arknights: Endfield** — from [Gryphline](https://endfield.gryphline.com)
>
> This project does **not** bundle or redistribute CrossOver, Wine, Apple's GPTK, or the game. You bring your own licensed copies of each.

**Scope & ethics:** This is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 5. Prerequisite Setup

### 5.1 Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 5.2 Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 5.3 Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://brew.sh)"
```bash

### 5.4 Install CrossOver 26.3

Download and install from [codeweavers.com](https://www.codeweavers.com/crossover). Verify the version:

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```bash

### 5.5 Verify Wine Architecture

The bundled Wine must be **x86_64** (runs under Rosetta 2 on Apple Silicon):

```bash
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```bash

Expected output: `Mach-O 64-bit x86_64 executable`

---

## 6. Verification Checklist

Before proceeding with installation, verify:

- [ ] Apple Silicon Mac (M1/M2/M3/M4 or Pro/Max/Ultra variant)
- [ ] macOS 15 (Sequoia) or newer
- [ ] Rosetta 2 installed
- [ ] CrossOver 26.3 installed and licensed
- [ ] Xcode CLT and Homebrew installed
- [ ] At least 5 GB free disk space
- [ ] Licensed copy of Arknights: Endfield downloaded
- [ ] (Optional) GPTK4 DMG mounted if using D3DMetal 4

---

## 7. Next Steps

Once requirements are verified, proceed to:

| Step | Page | Description |
|---|---|---|
| **1** | **[Requirements](requirements.md)** | ✅ You are here |
| **2** | **[Installation](installation.md)** | Build the patched Wine, deploy into CrossOver, create the bottle, install the game |
| **3** | **[Graphics & Performance](graphics-performance.md)** | Backend selection, GPTK4 setup, Vulkan vs DX11, DLSS configuration |
| **4** | **[Troubleshooting](troubleshooting.md)** | Common failures and fixes |

---

## Related Documentation

- **[Installation](installation.md)** — Full setup guide with build, deploy, and launch instructions
- **[Graphics & Performance](graphics-performance.md)** — Renderer backends, GPTK4, and tuning
- **[Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** — Memory-constrained machine measurements
- **[Technical Architecture](technical.md)** — Under-the-hood details (Rosetta fixes, ACE patches, module swap)
- **[README](../README.md)** — Project overview and quick start
