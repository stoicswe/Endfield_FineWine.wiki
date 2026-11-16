# Requirements

Before you begin, make sure your Mac and software meet the requirements below. **Endfield_FineWine** runs *Arknights: Endfield* on Apple Silicon through a custom-patched CrossOver Wine, and that stack has firm hardware and software constraints. Reviewing this page first will save you from a failed build or an unplayable result.

> [!IMPORTANT]
> **The two hard blockers:** you need an **Apple Silicon Mac with active cooling**, and you need a **licensed copy of CrossOver 26.3**. Intel Macs are not supported, and fanless MacBook Air models will thermal-throttle into unplayable stutter. Everything else on this page is either a supporting dependency or an optional enhancement.

---

## At a Glance

| Category | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | **Intel not supported** |
| **Cooling** | Active cooling required | MacBook Pro, Mac Studio, Mac mini. **MacBook Air is off-limits** |
| **Memory** | 16 GB minimum, 24 GB+ recommended | Memory, not the GPU, is the limit on 16 GB machines |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | Required for manual builds | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **The game** | Licensed *Arknights: Endfield* | Installed via the Gryphline launcher |
| **Disk / time** | ~5 GB build tree; ~10 min+ build | Longer on fewer CPU cores |

---

## Hardware Requirements

### Supported Macs

Endfield_FineWine requires an **Apple Silicon (M-series) Mac**. Intel-based Macs are **not supported** — the patched Wine is an x86_64 build that runs under Rosetta 2, and the graphics stack targets Apple's Metal API on Apple Silicon GPUs.

### Active cooling is mandatory

> [!WARNING]
> **MacBook Air (any chip) is OFF-LIMITS.** Sustained CPU translation under Rosetta 2 generates intense, continuous heat. Without a fan, an Air thermal-throttles almost immediately, producing heavy stuttering, freezes, and stalls. An **actively cooled Mac is required**: MacBook Pro, Mac Studio, or Mac mini.

Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal for the workload — Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.

### Memory

Unified memory is shared between the game's GPU allocations (~5–6 GB) and everything else on the system. This makes **memory, not the GPU, the primary constraint**.

| Memory | Experience |
|---|---|
| **16 GB** | Playable at mostly Low settings, but memory-limited. Quit background apps before playing. See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md). |
| **24 GB+** | Recommended. Comfortable headroom at higher settings. |

### Performance is CPU and RAM bound

Gameplay performance is overwhelmingly **CPU and RAM bound, not GPU bound**, because of three factors:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime, amplified by the game's VMProtect/TenProtect obfuscation.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread runs very hot.
3. **Unified memory pressure** — GPU VRAM competes with the OS and game for the same physical RAM pool.

➜ See [Hardware Specs & Real-World Performance](performance.md) for per-chip FPS targets and thermal behavior.

---

## Software Requirements

### macOS

**macOS 15 (Sequoia) or newer.** The project has been tested on **macOS 27.0** and **macOS 26.5**.

> [!NOTE]
> **GPTK4 is macOS 27-era software.** If you plan to use Apple's Game Porting Toolkit 4 (optional), it targets macOS 27 (beta) + Metal 4. On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version — no action needed. See [Graphics & Performance](graphics-performance.md).

### Rosetta 2

The patched Wine is an **x86_64 build** that runs under Rosetta 2, so Rosetta 2 is **required**. Install it if you haven't already:

```bash
softwareupdate --install-rosetta --agree-to-license
```python

### CrossOver 26.3

You need a **licensed copy of CrossOver 26.3**, available from [codeweavers.com](https://www.codeweavers.com/crossover).

> [!IMPORTANT]
> **The version must be 26.3 specifically.** The swapped Wine modules must match the build's Wine 11.0 ABI. Other versions will fail with a version-mismatch error during the swap. Note that CrossOver point builds that all report `26.3` can ship different Wine modules — include your exact build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) when reporting issues.

**You bring your own licensed copy.** This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.

### Xcode Command Line Tools and Homebrew

Required **only for the manual build path** (not needed if you use the [FineWine Patcher.app](patcher-app/README.md)):

```bash
xcode-select --install          # Xcode Command Line Tools

# then install Homebrew from https://brew.sh (Apple Silicon, /opt/homebrew)

```bash

The manual build also pulls several Homebrew packages (bison, mingw-w64, meson, pkg-config, and others), installed automatically by `scripts/build-wine.sh deps`.

### The game

A **licensed copy of *Arknights: Endfield***, installed via the **Gryphline launcher** into a CrossOver bottle. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).

---

## Disk Space and Build Time

| Resource | Requirement |
|---|---|
| **Build tree** | ~5 GB |
| **Build time** | ~10 min on a 10-core M4; longer on fewer cores (1.5–2.5 h cold on a 3-vCPU CI runner) |

These apply to the **manual build path**. If you use the **FineWine Patcher.app**, you skip the build entirely — the patcher ships the pre-built patched modules.

---

## Requirements by Installation Method

Endfield_FineWine offers two paths. Choose the one that matches your comfort level.

### Path A — FineWine Patcher.app (recommended for most users)

The GUI patcher requires the least setup. You still need the hardware, macOS, Rosetta 2, and CrossOver 26.3 requirements above, but you **do not** need Xcode CLT, Homebrew, or the ~5 GB build tree.

The patcher's **Automated Setup…** handles the whole fresh install: it creates the patched copy, optionally installs Apple's GPTK4 / D3DMetal 4, creates the bottle, and starts the game installer.

➜ See the [FineWine Patcher README](patcher-app/README.md).

### Path B — Manual build (auditable)

The manual path requires the full toolchain: **Xcode CLT**, **Homebrew**, and the disk/time budget above. It builds a minimal 64-bit-only Wine and swaps only three core modules into a copy of CrossOver.

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle
```yaml

➜ See [Installation & Setup](installation.md) for the full manual walkthrough.

---

## Optional and Recommended

### Apple Game Porting Toolkit 4 (GPTK4)

> [!TIP]
> **Highly recommended for best performance, but optional.** The documented performance figures (120 FPS, ~50% less RAM) were achieved with GPTK4 installed. However, GPTK4 is **not** a dependency of the DXMT backend — DXMT has its own D3D11→Metal implementation and does not load D3DMetal.

- **Apple's GPTK is evaluation-only software.** You must download it yourself; it may not be redistributed, so this project never bundles it.
- GPTK4 targets **macOS 27 (beta)** + Metal 4. On **macOS 26**, stay on CrossOver's bundled D3DMetal 3.0.
- The patcher can install it for you if you mount the *"Evaluation environment for Windows games …"* DMG first.

➜ See [Installing GPTK4](graphics-performance.md#installing-gptk4-optional).

### A note on upscaling and DLSS

- On **stock CrossOver 26.3 / DXMT 0.80**, use **TAAU** or **AMD FSR3**. DLSS is broken on that DXMT build (an NGX resource-parameter bug causes a black screen).
- DLSS upscaling through MetalFX requires a DXMT build containing the [NGX fix](https://github.com/3Shain/dxmt/pull/235). FineWine 1.2.3 does not ship that fix.

---

## Pre-Flight Checklist

Run through this before you start:

- [ ] **Mac is Apple Silicon** (M-series), not Intel
- [ ] **Mac has active cooling** (MacBook Pro / Mac Studio / Mac mini — **not** a MacBook Air)
- [ ] **Memory** is 16 GB (accept Low settings) or ideally 24 GB+
- [ ] **macOS 15 (Sequoia) or newer** installed
- [ ] **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)
- [ ] **CrossOver 26.3** installed and licensed
- [ ] **The game** — licensed *Arknights: Endfield* + Gryphline launcher downloaded
- [ ] **Disk space** — ~5 GB free if building manually
- [ ] For manual builds only: **Xcode CLT** (`xcode-select --install`) and **Homebrew** installed
- [ ] (Optional) **GPTK4 DMG** downloaded from Apple if you want the performance upgrade

---

## Troubleshooting Prerequisites

If something goes wrong, the most common requirement-related failures are:

| Symptom | Likely cause |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Wrong CrossOver version — install 26.3 |
| **Severe stutter, freezes, thermal throttling** | Fanless Mac (MacBook Air) or too little RAM — check background apps |
| **Build fails with "bison version too old"** | Homebrew's `bison` (≥3.0) must be ahead of macOS's system bison (2.3) on `PATH` |
| **White/blank screen in game** | Game reset to DirectX 12 — relaunch with **Launch with DirectX 11** |

➜ See [Troubleshooting](troubleshooting.md) for the full list of common failures and fixes.

---

## Related Documentation

- [Installation & Setup](installation.md) — full build, deploy, bottle, and launch walkthrough
- [Graphics & Performance](graphics-performance.md) — backends, GPTK4, and the DirectX 11 rule
- [Hardware Specs & Real-World Performance](performance.md) — per-chip FPS targets and thermals
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — memory-constrained tuning
- [FineWine Patcher.app](patcher-app/README.md) — the no-build GUI path
- [Troubleshooting](troubleshooting.md) — common failures and fixes
