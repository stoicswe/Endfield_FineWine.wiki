# Getting Started — Endfield_FineWine

> **⚠️ Important:** These patches for Crossover are provided as-is. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.
>
> **You bring your own licensed copies** of CrossOver, Apple's Game Porting Toolkit (optional), and Arknights: Endfield. This project does not contain or redistribute CrossOver, Wine, Apple's GPTK, or the game.

## 📋 Requirements

Before beginning the setup process, ensure your system meets all the following requirements. Failure to meet these requirements may result in build failures, runtime errors, or an inability to launch the game.

### 🖥️ Hardware Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Apple Silicon (M-series), 16 GB+ RAM |
| **Processor** | ARM64 (Apple M1/M2/M3/M4) | ARM64 (Apple M3/M4), 8-core+ CPU |
| **Memory (RAM)** | 8 GB unified memory | 16 GB+ unified memory (120 FPS target) |
| **Storage** | ~5 GB free disk space | ~10 GB free disk space (build tree + bottle) |
| **GPU** | Apple Integrated GPU | Apple Integrated GPU (M3/M4 Pro/Max for optimal performance) |

> **⚠️ MacBook Air is OFF-LIMITS** — no active cooling fans. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required for this workload.

### 💻 Software Requirements

| Requirement | Version | Notes |
|---|---|---|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and macOS 26.5 |
| **Rosetta 2** | Installed & active | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically | Licensed install from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI. |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | Licensed Arknights: Endfield | Installed via the Gryphline launcher into a CrossOver bottle |

### 📦 Build & Dependencies

| Component | Requirement | Installation |
|---|---|---|
| **Bison** | Version ≥ 3.0 | `brew install bison` (put first on PATH) |
| **Flex** | Latest | `brew install flex` |
| **Mingw-w64** | Latest | `brew install mingw-w64` |
| **Meson** | Latest | `brew install meson` |
| **Pkg-config** | Latest | `brew install pkg-config` |
| **Clang/LLVM** | CodeWeavers patched or system clang | `gcenx/wine/cx-llvm` bottle (may be unavailable; see [04](04-building-crossover-wine.md)) |
| **CrossOver source** | 26.3.x | Download from [codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source) |

### 🔧 Optional but Highly Recommended

| Component | Purpose | Notes |
|---|---|---|
| **Apple Game Porting Toolkit 4 (GPTK4)** | Best performance (120 FPS, ~50% less RAM) | Highly recommended for optimal performance. See [technical.md](technical.md) for details. |
| **DXMT NGX fix** | DLSS upscaling through MetalFX | Required for DLSS on DXMT backend. See [technical.md](technical.md#dlss-under-dxmt-stock-and-patched-builds). |
| **Metal Performance HUD** | Real-time FPS, frame timing, Metal memory | Enable via `METAL_HUD=1` or **Tools → Metal HUD…** in Patcher app. |
| **GPTK4 / D3DMetal 4** | Upgrades D3DMetal 3.0 → 4.0 | Optional advanced upgrade. See [graphics-performance.md](graphics-performance.md). |

### 🛡️ Licensing & Ethics

| Requirement | Details |
|---|---|
| **CrossOver license** | Must be a valid, licensed copy from CodeWeavers |
| **Arknights: Endfield** | Must own a legitimate copy via [endfield.gryphline.com](https://endfield.gryphline.com) |
| **Project scope** | Compatibility work only — no in-game advantage, no modified game logic, no DRM circumvention |
| **Risk acceptance** | Running in unsupported configuration may violate Terms of Service; risk is yours (see [LICENSE](LICENSE)) |
| **Not affiliated** | Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple |

### 🐛 Troubleshooting Preparation

Before starting, ensure you can:

1. **Capture failure logs** — use `scripts/01-capture-failure.sh` with `CX_LOG` and `--debugmsg` flags
2. **Verify CrossOver version** — `defaults read /Applications/CrossOver.app/Contents/Info CFBundleVersion` must show `26.3`
3. **Check quarantine status** — `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`
4. **Have a backup plan** — keep your stock `CrossOver.app` intact; the patched app is `CrossOver_Endfield_Patch.app`

## 🚀 Quick Setup Overview

1. **Build the patched Wine** — `./scripts/build-wine.sh all` (deps → fetch → patch → configure → build)
2. **Deploy into CrossOver** — `./scripts/swap-into-crossover.sh` (creates `CrossOver_Endfield_Patch.app`)
3. **Create the bottle** — `./scripts/create-bottle.sh` (Windows 11 64-bit, D3DMetal + DLSS + MSync)
4. **Install the game** — Use CrossOver's GUI to install Gryphline launcher, then let it download Arknights: Endfield
5. **Launch the game** — `./scripts/launch-endfield.sh` (or use Gryphline launcher's "Launch with DirectX 11")

> **⚠️ Order matters:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the stock CrossOver.

## 📚 Related Documentation

| Document | What it covers |
|---|---|
| [installation.md](installation.md) | Full build, deploy, bottle creation, and launch steps |
| [graphics-performance.md](graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade, upscaling options |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on 16 GB Macs, memory-pressure freeze |
| [notproton.md](notproton.md) | Using Endfield through Steam with NotProton |
| [13-working-solution.md](13-working-solution.md) | The two Rosetta fixes, full patch set, deploy lessons learned |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, building CrossOver Wine from source |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Getting custom Wine into CrossOver.app: code-signing, SIP, quarantine |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Wine-hiding/OS spoofing levers |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs macOS log comparison: why dw-proton patches are necessary-but-not-sufficient |

## 💡 Tips for Different Skill Levels

### 🟢 Beginner
- Start with the **FineWine Patcher.app** GUI — it automates most steps
- Use **Automated Setup…** in the patcher for fresh installs
- Follow the **Quick Setup Overview** above step-by-step
- Keep your stock `CrossOver.app` untouched — never modify it directly

### 🟡 Intermediate
- Build Wine from source using `./scripts/build-wine.sh all`
- Run manual deployment with `./scripts/swap-into-crossover.sh`
- Customize bottle settings via `./scripts/create-bottle.sh`
- Experiment with different graphics backends (D3DMetal vs DXMT vs DXVK)

### 🔴 Advanced
- Modify and rebuild Wine modules as needed
- Port additional dw-proton patches for ACE-CORE regression
- Integrate mod-chain support via `[System] proxy_d3d11` in `d3dx.ini`
- Troubleshoot complex issues using `WINEDEBUG`, `CX_LOG`, and `fs_usage`

## ⚠️ Known Limitations & Workarounds

| Issue | Workaround |
|---|---|
| **DXMT 0.80 DLSS bug** | Use **TAAU** or **AMD FSR3** on stock DXMT 0.80. DLSS requires the NGX fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). |
| **Game update resets renderer** | Re-select **DirectX 11** — game defaults to DX12 after updates, causing white screen. |
| **Vulkan black screen on swapchain recreation** | Use **MoltenVK 1.4.2+** (bundled by Patcher) or launch in DX11. |
| **MacBook Air thermal throttling** |