# Requirements — Endfield_FineWine (Getting Started)

This page lists every hardware, software, and network requirement for running **Arknights: Endfield** on Apple Silicon macOS through the Endfield_FineWine patched CrossOver Wine build. Use it as a pre-flight checklist before beginning the [installation](installation.md) or [build](docs/04-building-crossover-wine.md) process.

> **Scope:** Endfield_FineWine provides **patches to CrossOver's Wine** plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself — you must bring your own licensed copies of each.

---

## 1. Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | M1, M2, M3, M4 (Pro/Max/Ultra included). **Intel Macs are not supported.** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0. |
| **Unified Memory (RAM)** | 16 GB minimum; 24 GB+ recommended | Endfield's GPU allocations share unified memory with the OS. 16 GB machines are memory-constrained — see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md). |
| **Storage** | ~5 GB free for build tree; ~20 GB+ for the game | The patched Wine build tree needs ~5 GB. The game itself (via Gryphline) requires additional space. |
| **Cooling** | Actively cooled Mac required | **MacBook Air is OFF-LIMITS** — no active cooling means severe thermal throttling under sustained Rosetta 2 translation. Use a MacBook Pro, Mac Studio, or Mac mini. |

### Thermal Expectations

On an actively cooled Apple Silicon Mac under sustained play:

- **CPU:** At least one core pegged near 100 % (Rosetta 2 x86_64 JIT translation + Unity IL2CPP main thread).
- **Temperature:** ~90 °C is normal; Apple Silicon throttles at 100–105 °C.
- **GPU:** 55–65 % busy on M4 Pro; the bottleneck is CPU and RAM, not GPU.

> [!WARNING]
> **Do not attempt this on a MacBook Air.** Sustained CPU translation under Rosetta 2 generates continuous heat with no active cooling, causing heavy stuttering, freezes, and stalls very quickly.

---

## 2. Software Requirements

### Mandatory

| Component | Requirement | How to install / verify |
|-----------|-------------|-------------------------|
| **CrossOver** | **26.3** (licensed) | Download from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped Wine modules must match CrossOver 26.3's Wine 11.0 ABI. |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Required | `xcode-select --install` |
| **Homebrew** | Required (Apple Silicon) | [brew.sh](https://brew.sh) — installs to `/opt/homebrew` |
| **Arknights: Endfield** | Licensed copy | Installed via the Gryphline launcher into a CrossOver bottle. |

### Optional but Recommended

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Apple Game Porting Toolkit 4 (GPTK4)** | Evaluation DMG from Apple | Upgrades D3DMetal 3.0 → 4.0 for better performance. **Not bundled** — you must download and mount it yourself. See [Installing GPTK4](graphics-performance.md#installing-gptk4-optional). |
| **Metal Performance HUD** | Built into macOS | Optional overlay for real-time GPU/frame metrics. Enable via `METAL_HUD=1 ./scripts/create-bottle.sh` or the Patcher app. |

### Verify Your Software Stack

Run these commands to confirm your environment meets the baseline:

```bash

# 1. Apple Silicon

uname -m

# Expected: arm64

# 2. macOS version

sw_vers

# Expected: macOS 15 or newer

# 3. Rosetta 2 installed

pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto

# Or check: sysctl -n sysctl.proc_translated (1 = translated process)

# 4. CrossOver 26.3 installed

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Expected: 26.3

# 5. Xcode CLT

xcode-select -p

# Expected: /Library/Developer/CommandLineTools

# 6. Homebrew

brew --version
```bash

---

## 3. Network Requirements

| Purpose | Requirement |
|---------|-------------|
| **Download CrossOver 26.3** | Internet access to [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Clone Endfield_FineWine** | Internet access to GitHub |
| **Build dependencies** | Homebrew needs internet to fetch `bison`, `mingw-w64`, `meson`, `pkg-config`, etc. |
| **Download the game** | Gryphline launcher downloads Arknights: Endfield files (~20 GB+) |
| **GPTK4 (optional)** | Apple Developer account (free tier historically sufficient) to download the "Evaluation environment for Windows games" DMG from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) |

---

## 4. Pre-Flight Checklist

Complete every item before starting [installation](installation.md):

- [ ] **Mac is Apple Silicon** (not Intel)
- [ ] **macOS 15+** is installed
- [ ] **Rosetta 2** is installed and licensed
- [ ] **CrossOver 26.3** is installed and licensed
- [ ] **Xcode Command Line Tools** are installed
- [ ] **Homebrew** is installed and working
- [ ] **~5 GB free disk space** for the build tree
- [ ] **Licensed Arknights: Endfield** account ready
- [ ] **Actively cooled Mac** (not MacBook Air)
- [ ] (Optional) **GPTK4 DMG** downloaded and mounted, if targeting D3DMetal 4

---

## 5. Known Limitations & Warnings

### CrossOver Version Matching

The patched Wine modules are built against **CrossOver 26.3 specifically**. Using a different CrossOver version will cause ABI mismatches and the swap will fail or produce unstable results.

> **Do not** attempt to swap modules into CrossOver 25, 27, or point releases without rebuilding the Wine source against that exact version.

### Bottle & Launcher Binding

CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver instance that created it. If you create the bottle or install the Gryphline launcher using the **stock** CrossOver app, those launchers will keep opening the stock app — bypassing your patched modules entirely.

**Rule:** Patch CrossOver **first**, then create the bottle and install the launcher **from the patched app** (`CrossOver_Endfield_Patch.app`).

### Game Updates & Renderer Resets

Endfield defaults to Vulkan/DX12. DirectX 12 does not work under CrossOver 26.3 (`vkd3d` cannot compile DXIL shaders → white screen). A game update can reset the renderer back to DirectX 12.

**Fix:** Always launch with **DirectX 11** via the Gryphline launcher dropdown ("Launch with DirectX 11") or pass `-force-d3d11`.

### macOS Code-Signing & Quarantine

After swapping modules into CrossOver, the bundle must be re-sealed with an ad-hoc signature. If macOS flags the patched app as "damaged" or kills binaries with exit code 137, the signature seal is broken. Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle automatically.

---

## 6. Related Documentation

| Document | What it covers |
|----------|----------------|
| [Installation & Setup](installation.md) | Full step-by-step: build, deploy, bottle, install, launch |
| [Building CrossOver Wine](docs/04-building-crossover-wine.md) | Toolchain, dependencies, and build instructions |
| [Swapping into CrossOver](docs/05-swapping-into-crossover.md) | Module swap, code-signing, SIP, quarantine |
| [Graphics & Performance](graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4, upscaling |
| [Hardware Specs & Performance](performance.md) | Real-world FPS, thermals, memory usage per chip tier |
| [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) | Memory-constrained tuning and the memory-pressure freeze |
| [Troubleshooting](troubleshooting.md) | Common failures: damaged bundle, white screen, error 1114, ACE errors |
| [Technical Architecture](technical.md) | Rosetta 2 fixes, anti-cheat port, graphics pipeline |

---

## 7. Still Missing Something?

If your hardware or software configuration isn't covered here, or a requirement check fails:

1. Review [troubleshooting.md](troubleshooting.md) for known issues.
2. Capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh).
3. Open an issue on the [Endfield_FineWine repository](https://github.com/stoicswe/Endfield_FineWine/issues) including:
  - Your Mac model and chip (`sysctl -n machdep.cpu.brand_string`)
  - macOS version (`sw_vers`)
  - CrossOver version (`defaults read ... CFBundleShortVersionString`)
  - The exact step that failed and any error messages

---

> **Next step:** Once you've verified every requirement above, proceed to [Installation & Setup](installation.md) to build the patched Wine, deploy it into CrossOver, and get Arknights: Endfield running.
