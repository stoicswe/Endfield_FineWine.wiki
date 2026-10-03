# Requirements

This page lists everything you need before running **Arknights: Endfield** on an Apple Silicon Mac through the Endfield_FineWine patched CrossOver build. Requirements are split into two tiers:

- **Patcher.app path** — the minimum set to use the pre-built [FineWine Patcher.app](https://github.com/stoicswe/Endfield_FineWine/releases) with no compilation.
- **Manual build path** — the full set to build the patched Wine from source, deploy it into CrossOver, and create the game bottle yourself.

> **TL;DR:** An Apple Silicon Mac (M-series, actively cooled), macOS 15+, Rosetta 2, a licensed CrossOver 26.3, and a licensed copy of the game. That's the core. Everything else is optional or build-only.

---

## Hardware Requirements

| Component | Minimum | Recommended | Notes |
|---|---|---|---|
| **CPU** | Apple Silicon M-series (M1 or later) | M4 Pro / M3 Pro / M4 Max (24 GB+) | Intel Macs are **not supported**. The patched Wine is x86_64 and runs under Rosetta 2. |
| **Memory** | 16 GB unified memory | 24 GB+ | Performance is **CPU + RAM bound**, not GPU-bound. 16 GB Macs are playable but memory-limited — see [Performance on 16 GB Macs](../docs/14-performance-on-16gb-macs.md). |
| **Cooling** | **Actively cooled Mac required** | MacBook Pro, Mac Studio, Mac mini | ⚠️ **MacBook Air is off-limits.** No active cooling means severe thermal throttling under sustained Rosetta translation. Expect ~90 °C chip temperatures on actively cooled machines; Airs will throttle into heavy stuttering and freezes. |
| **GPU** | Integrated Apple GPU | — | The GPU is not the bottleneck. D3DMetal translates DirectX to Metal; the CPU (Rosetta JIT + Unity IL2CPP main thread) is the limiting factor. |
| **Storage** | ~5 GB free for the build tree (manual build only) | 10 GB+ free | The Patcher.app path does not require a build tree. The game itself downloads several GB via the Gryphline launcher. |

### Why MacBook Air Is Not Supported

MacBook Airs have **no active cooling fans**. Sustained x86_64-to-ARM64 translation under Rosetta 2 generates intense, continuous heat. The result is:

- Severe thermal throttling within minutes of gameplay
- Heavy stuttering, freezes, and stalls
- No recovery without a long cool-down period

An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is **required** for this workload. See [Hardware Specs & Real-World Performance](../docs/performance.md) for measured thermal and CPU behaviour.

### Performance Expectations by Hardware Tier

| Mac Tier | Recommended In-Game Settings | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Medium, 100% render scale | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Low / Very Low | 30–45 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

For tuning notes specific to 16 GB machines, see [Performance on 16 GB Macs](../docs/14-performance-on-16gb-macs.md).

---

## Software Requirements

### Core Requirements (Both Paths)

| Requirement | Version / Detail | How to Verify / Install |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | `uname -m` → `arm64` |
| **macOS** | 15 (Sequoia) or newer | `sw_vers` — tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **The Game** | Licensed Arknights: Endfield | [endfield.gryphline.com](https://endfield.gryphline.com) |

### Manual Build Path — Additional Requirements

| Requirement | Detail | How to Install |
|---|---|---|
| **Xcode Command Line Tools** | `clang`, `make`, `git`, etc. | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **Build dependencies** | `bison` (≥ 3.0), `mingw-w64`, `meson`, `pkg-config`, `flex` | Installed automatically by `./scripts/build-wine.sh deps` |

### Optional Requirements

| Requirement | Detail | Purpose |
|---|---|---|
| **GPTK4** | Apple Game Porting Toolkit 4 (evaluation DMG) | Upgrades D3DMetal 3.0 → 4 (DX12 → Metal 4, MetalFX frame generation, HDR). macOS 27-era software; optional advanced upgrade. |
| **XXMI Launcher + EFMI** | Windows modding tools (Wine 9.22+) | For 3DMigoto-based modding. DX11-only. See [Mod injection research](../mod-injection/README.md). |

---

## Detailed Prerequisites

### Apple Silicon Mac

Endfield_FineWine targets **Apple Silicon exclusively**. The patched Wine is an x86_64 build that runs under Rosetta 2 translation. Intel Macs are not supported.

```bash

# Verify your Mac is Apple Silicon

uname -m

# Expected output: arm64

# Check your chip model

sysctl -n machdep.cpu.brand_string

# Example: Apple M4 Pro

```python

> **Note:** The x86_64-under-Rosetta architecture is not incidental — it is load-bearing. The anti-cheat patches include an `int3` dispatcher spoof guarded by `#ifdef __x86_64__`, which only compiles into an x86_64 Wine build. A future native arm64 CrossOver would not include this fix. See [Technical Architecture](../docs/technical.md) for details.

### macOS 15 (Sequoia) or Newer

The patched Wine and CrossOver 26.3 require macOS 15 or later. This project has been tested on:

- **macOS 27.0** (primary test platform)
- **macOS 26.5** (secondary test platform)

```bash

# Check your macOS version

sw_vers

# Example output:

# ProductName:    macOS

# ProductVersion: 27.0

# BuildVersion:   26A5356k

```bash

> **Why macOS 15 matters:** Rosetta 2 on macOS 15+ supports **AVX and AVX2** instruction sets. Earlier macOS versions raised `SIGILL` (illegal instruction) on AVX/AVX2 code, which would crash the game. AVX-512 remains unsupported under Rosetta 2, but Endfield does not require it.

### Rosetta 2

Rosetta 2 is Apple's x86_64-to-ARM64 translation layer. The patched Wine is x86_64, so Rosetta 2 is **required** for it to run.

```bash

# Install Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license

# Verify it is installed

arch -x86_64 /usr/bin/true && echo "Rosetta 2 is working"
```bash

> **Note:** Rosetta 2 is not installed by default on Apple Silicon Macs. The first time you run an x86_64 binary, macOS will prompt you to install it. You can also install it proactively with the command above.

### CrossOver 26.3

This is the most specific requirement. The swapped Wine modules must match the **Wine 11.0 ABI** that CrossOver 26.3 bundles. Using a different CrossOver version will cause module incompatibility.

| CrossOver Version | Wine Base | Compatible? |
|---|---|---|
| **26.3** | Wine 11.0 | ✅ **Required** |
| 26.2 | Wine 11.0 | ⚠️ Tested, but 26.3 is the target |
| 27.x | Wine 11.0+ | ❌ Not tested; 27 retires 32-bit bottles and changes the bundle layout |
| 25.x | Wine 10.0 | ❌ ABI mismatch |

```bash

# Verify your CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Expected: 26.3

# Verify the bundled Wine version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected: wine-11.0 (or similar)

# Verify the Wine binary is x86_64 (runs under Rosetta)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Expected: Mach-O 64-bit x86_64

```bash

> **Licensing:** CrossOver is a commercial product. You must purchase a license from [codeweavers.com](https://www.codeweavers.com/crossover). This project does not bundle or redistribute CrossOver.

> **Version mismatch error:** If you see `"CrossOver.app is version X, expected 26.3"`, the swap script detected a version mismatch. Install CrossOver 26.3 and re-run the swap.

### Xcode Command Line Tools (Manual Build Only)

The Xcode Command Line Tools (CLT) provide `clang`, `make`, `git`, and other build tools needed to compile the patched Wine.

```bash

# Install Xcode CLT

xcode-select --install

# Verify

xcode-select -p

# Expected: /Library/Developer/CommandLineTools

clang --version

# Expected: Apple clang version 15+ (or similar)

```bash

> **Note:** You do **not** need the full Xcode IDE. The Command Line Tools are sufficient for the Wine build. The only exception is building the patched MoltenVK (for the experimental Vulkan renderer), which requires full Xcode.

### Homebrew (Manual Build Only)

Homebrew provides the build dependencies: `bison`, `mingw-w64`, `meson`, `pkg-config`, `flex`, and others.

```bash

# Install Homebrew (Apple Silicon installs to /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Verify

brew --version

# Expected: Homebrew 4.x+

# Confirm it is the Apple Silicon location

brew --prefix

# Expected: /opt/homebrew

```bash

> **Critical: bison version.** The system `bison` on macOS is version 2.3, which is too old. Homebrew's `bison` (≥ 3.0) must be **ahead of the system bison on PATH**. The `build-wine.sh deps` step handles this, but if you build manually, verify:
>
> ```bash
> which bison
> # Must NOT be /usr/bin/bison
> # Should be /opt/homebrew/bin/bison
> ```

### The Game

You need a **licensed copy** of Arknights: Endfield, installed via the **Gryphline launcher** into a CrossOver bottle.

- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- Install it into the `Arknights Endfield` bottle using CrossOver's *Install Application into Bottle* feature
- Log in and let the launcher download the game

> **Scope & ethics:** This project is compatibility work (the same category as Valve's Proton on Linux). It does not bypass anti-cheat, does not modify game logic, and does not circumvent DRM. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](../LICENSE).

---

## Optional Requirements

### Apple Game Porting Toolkit 4 (GPTK4)

GPTK4 upgrades CrossOver's bundled **D3DMetal 3.0** to **D3DMetal 4**, enabling:

- DirectX 12 → Metal 4 translation
- MetalFX frame generation (presented as NVIDIA DLSS)
- HDR support

> **You may not need GPTK4.** CrossOver 26.3 already bundles D3DMetal 3.0, and Endfield runs well on it in DirectX 11 mode. GPTK4 is an **optional, advanced** upgrade for the newest/fastest graphics path.

**Requirements for GPT
