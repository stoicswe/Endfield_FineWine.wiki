# Requirements

## Getting Started — Endfield_FineWine

This page outlines the system requirements, dependencies, and prerequisites needed to build and run **Arknights: Endfield** on Apple Silicon macOS using the custom-patched CrossOver Wine setup provided by the Endfield_FineWine project.

---

## 🖥️ Hardware Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Mac Model** | Apple Silicon (M-series) | Apple Silicon (M-series) |
| **Chip** | Any M-series chip | M3 Pro/Max or M4 Pro/Max |
| **Memory (RAM)** | 16 GB | 24 GB+ |
| **Storage** | ~5 GB free disk space | ~5 GB+ for build tree |
| **GPU** | Integrated Apple Silicon GPU | Integrated/Discrete (performance varies) |

### ⚠️ Important Notes

- **MacBook Air is OFF-LIMITS** — no active cooling; sustained Rosetta 2 translation generates intense heat, causing thermal throttling and performance collapse.
- **Actively cooled machines** (MacBook Pro, Mac Studio, Mac mini) are required for sustained gameplay.
- Performance is **CPU + RAM bound**, not GPU bound. Rosetta 2 JIT overhead and Unity IL2CPP single-threaded render dispatch dominate frame pacing.

---

## 💻 Software Requirements

| Component | Version | Notes |
|-----------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and macOS 26.5 |
| **CrossOver** | **26.3** specifically | Licensed copy from [CodeWeavers](https://www.codeweavers.com/crossover). Version must match the patched Wine build's ABI (Wine 11.0). |
| **Rosetta 2** | Required | Install via: `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Latest | Install via: `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The Game** | Licensed Arknights: Endfield | Installed via the Gryphline launcher into a CrossOver bottle |

### ⚠️ CrossOver Version Criticality

The patched Wine modules are built against **CrossOver 26.3**'s Wine 11.0 ABI. Using a different CrossOver version (e.g., 25.x or 27-Preview) will cause module-swap failures and launch errors. Always ensure your installed CrossOver is version **26.3** before beginning the build process.

---

## 📦 Dependencies (Homebrew)

Install the following dependencies via Homebrew before building:

```bash

# Toolchain

brew install bison flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Build tools (verify versions)

# bison ≥ 3.0 (system bison is 2.3 — must be upgraded)

# Ensure bison is on PATH before system bison

which bison  # must NOT be /usr/bin/bison
```bash

### ⚠️ Critical Dependency: `bison`

Homebrew's `bison` must be **≥ 3.0** and **ahead of macOS's system bison (2.3) on PATH**, or the Wine configure script will fail with `"Your bison version is too old"` — often *after* a multi-hour build (see [issue #4](https://github.com/stoicswe/Endfield_FineWine/issues/4)).

Verify with:
```bash
which bison

# Must output something like /usr/local/bin/bison, NOT /usr/bin/bison

```bash

---

## 🏗️ Build Environment

| Resource | Requirement |
|----------|-------------|
| **Disk space** | ~5 GB for the build tree |
| **Build time** | ~20–60 minutes on a 10-core M4; 1.5–2.5 hours on fewer cores (cold CI runner: 3 vCPU) |
| **Compiler** | Apple/Homebrew `clang` + `mingw-w64` (no `cx-llvm` needed — Endfield is 64-bit only) |
| **Build script** | `./scripts/build-wine.sh all` (one-shot) or step-by-step: `deps → fetch → apply → configure → build` |

### Build Process Overview

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Step-by-step (for troubleshooting)

./scripts/build-wine.sh deps       # Install deps
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```yaml

---

## 📄 Licensing

| Component | License |
|-----------|---------|
| **Scripts (`scripts/`)** and **documentation (`docs/`, README)** | [MIT](LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. |
| **Built artifacts** (e.g. `FineWine Patcher.app`) | Bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for corresponding-source offer. |

### ⚠️ Key Licensing Points

- This repo **does not** include CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies.
- Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
- Own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention.

---

## 🛠️ Quick Checklist

Before starting, verify you have:

- [ ] Apple Silicon Mac (M-series)
- [ ] macOS 15 (Sequoia) or newer
- [ ] CrossOver **26.3** licensed and installed
- [ ] Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- [ ] Xcode CLT installed (`xcode-select --install`)
- [ ] Homebrew installed and `bison ≥ 3.0` on PATH
- [ ] ~5 GB free disk space
- [ ] Licensed Arknights: Endfield
- [ ] ~1 hour of build time available

---

## 📚 Related Documentation

- **[installation.md](installation.md)** — Full step-by-step build, deploy, and launch guide
- **[graphics-performance.md](graphics-performance.md)** — Graphics backends, D3DMetal, GPTK4 upgrade, and renderer selection
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes (damaged bundle, white screen, error 1114, etc.)
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Memory-constrained Mac behavior and settings optimization
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** — Detailed build toolchain, dependencies, and configure flags
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** — Module swap, code-signing, and bundle re-sealing procedure

---

## 💡 Tips for New Users

1. **Start with the installation guide** — `installation.md` walks through the entire process from cloning to launching.
2. **Keep CrossOver at 26.3** — the patched modules are built specifically for this version; upgrading/downgrading will break the swap.
3. **Close background apps** before launching — Rosetta 2 overhead + Unity main thread already tax the CPU; free memory is critical for 16 GB Macs.
4. **Use DirectX 11** — Endfield defaults to Vulkan/DX12, which fail under CrossOver 26.3. Set the renderer to DX11 via the Gryphline launcher's "Launch with DirectX 11" dropdown or `-force-d3d11`.
5. **Save your logs** — if something goes wrong, capture with `DEBUG=light ./scripts/launch-endfield.sh` or `DEBUG=1 ./scripts/launch-endfield.sh` for troubleshooting.

---

**Last updated:** 2026-09-23

**Project status:** ✅ Working — verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable with memory management).
