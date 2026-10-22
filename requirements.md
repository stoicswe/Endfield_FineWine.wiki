# Requirements — Endfield_FineWine (Getting Started)

This page lists every hardware, operating-system, and software requirement for running **Arknights: Endfield** on Apple Silicon macOS through the custom-patched CrossOver Wine provided by the **Endfield_FineWine** project.

> [!TIP]
> If you just want to get the game running as quickly as possible, start with the [Quick Start](../README.md#quick-start) in the project README, then use this page to verify your system meets the prerequisites before building or deploying anything.

---

## Requirements at a Glance

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | **Intel Macs are not supported.** |
| **Cooling** | Actively cooled Mac | MacBook Air is **off-limits** (no fans). |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover). |
| **The game** | Licensed Arknights: Endfield | Installed via the **Gryphline launcher** into a CrossOver bottle. |
| **Xcode CLT** | `xcode-select --install` | Needed for the manual build path. |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon prefix (`/opt/homebrew`). |
| **Disk / time** | ~5 GB build tree | ~10 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner. |
| **GPTK4** | Optional, highly recommended | Apple's Game Porting Toolkit 4 (best performance, ~50% less RAM). |

---

## 1. Hardware Requirements

### Apple Silicon Only

Endfield_FineWine builds and runs a **64-bit x86_64 Wine** under Apple's **Rosetta 2** translation layer. The patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are x86_64 binaries, so the host Mac **must** be Apple Silicon (M1, M2, M3, M4, or later).

> [!WARNING]
> **Intel Macs are not supported.** There is no Rosetta 2 on Intel, and the project's Rosetta 2-specific signal-handling fixes have no equivalent on x86_64 hardware.

### Actively Cooled Mac Required

Sustained play keeps at least one CPU core at ~100 % under Rosetta 2, with chip temperatures reaching ~90 °C on actively cooled machines.

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling fans. The workload causes severe thermal throttling, heavy stuttering, freezes, and stalls very quickly. Use a **MacBook Pro, Mac Studio, or Mac mini**.

### Memory Recommendations

Endfield's GPU allocations share **unified memory** with the rest of the system, so RAM is often the real limit—not the GPU.

| Mac Configuration | Expected Experience |
|---|---|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | ~120 FPS on Max settings with DXMT + `-force-d3d11` |
| **M4 / M3 / M1 / M2 (16 GB)** | Playable at Medium/Low settings; memory is the limit |
| **MacBook Air (any chip)** | Not recommended — see cooling warning above |

On 16 GB machines, quit browsers, Discord, and other heavy apps before launching. See [docs/14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for measured memory behavior and the memory-pressure freeze.

### Disk Space

- **~5 GB** for the Wine build tree
- Additional space for the CrossOver bottle, the Gryphline launcher, and the game itself

---

## 2. Operating System Requirements

### macOS Version

- **Minimum:** macOS 15 (Sequoia)
- **Tested:** macOS 27.0 and macOS 26.5
- **Recommended:** The latest macOS version supported by your hardware

### Rosetta 2

Rosetta 2 is mandatory because the patched Wine is x86_64 and runs under translation on Apple Silicon.

Install it once (requires administrator privileges):

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Verify it is available:

```bash
pgrep -f oahd || echo "Rosetta 2 daemon not running"
```bash

---

## 3. Software Requirements

### CrossOver 26.3 (Licensed)

You must supply your own licensed copy of **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).

> [!IMPORTANT]
> The patched Wine modules must match CrossOver 26.3's **Wine 11.0 ABI**. Other CrossOver versions (including 27 previews) are **not** guaranteed to work with the module swap, because CodeWeavers point builds can ship different Wine modules even when they all report `26.3`.

Check your installed version:

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
```bash

### Arknights: Endfield (Licensed)

You must own a licensed copy of the game. It is installed through the **Gryphline launcher** into a CrossOver bottle named `Arknights Endfield`.

- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- The launcher is only needed to install and update the game; once installed, you can launch `Endfield.exe` directly with `-force-d3d11`

### Xcode Command Line Tools

Required for the manual build path (compilers, headers, build tools).

```bash
xcode-select --install
```bash

### Homebrew

Required to install build dependencies such as `bison`, `mingw-w64`, `meson`, and `pkg-config`.

[Install Homebrew](https://brew.sh) (Apple Silicon uses `/opt/homebrew`):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

---

## 4. Build Dependencies (Manual Build Only)

If you are building the patched Wine from source rather than using the `FineWine Patcher.app`, install these dependencies first:

```bash
brew install bison mingw-w64 meson pkg-config
```bash

> [!WARNING]
> **Bison version matters.** Homebrew's `bison` must be **≥ 3.0** and must come **before** macOS's system `bison` (2.3) on your `PATH`, or `configure` will fail with *"Your bison version is too old"*. Verify with:
>
> ```bash
> which bison   # must NOT be /usr/bin/bison
> bison --version
> ```

### Additional Runtime Libraries (Optional)

Depending on your build configuration, you may also want:

```bash
brew install freetype gnutls molten-vk sdl2
```bash

### Build Time and Disk Estimates

| Metric | Estimate |
|---|---|
| Disk for build tree | ~5 GB |
| Build time (10-core M4) | ~10 minutes |
| Build time (3-vCPU CI runner, cold) | 1.5–2.5 hours |
| Build time (general) | 20–60 minutes |

The build is intentionally **minimal** (no bundled fonts/TLS/graphics libraries). Only three core Wine modules are swapped into CrossOver; everything else is provided by your existing CrossOver installation.

---

## 5. Optional but Recommended Components

### Apple Game Porting Toolkit 4 (GPTK4)

GPTK4 upgrades CrossOver's bundled **D3DMetal 3.0 → 4** (DirectX 12 → Metal 4, MetalFX frame generation, HDR). It is **not required** for the DXMT + DirectX 11 path, but it is highly recommended for the best performance.

> [!IMPORTANT]
> Apple's GPTK is **evaluation-only software**. You must download it yourself from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). It is **never bundled or redistributed** by this project.

- **File to download:** *"Evaluation environment for Windows games 4.x"*
- **Install location:** The DMG holds the D3DMetal redistributable in `redist/lib/external/`
- **Application:** Use `scripts/swap-into-crossover.sh` with `GPTK_DIR` pointing at that folder, or let the **FineWine Patcher.app** handle it automatically

> [!NOTE]
> GPTK4 is **macOS 27-era software**. On macOS 26, stay on CrossOver's bundled D3DMetal 3.0—no action needed. GPTK4 does **not** affect the DXMT rendering path; DXMT has its own D3D11→Metal implementation.

---

## 6. What Is NOT Supported

| Item | Status | Reason |
|---|---|---|
| Intel Macs | ❌ Not supported | No Rosetta 2; x86_64 Wine cannot run natively |
| MacBook Air | ❌ Off-limits | No active cooling; severe thermal throttling |
| CrossOver ≠ 26.3 | ⚠️ Not guaranteed | Module swap requires matching Wine 11.0 ABI |
| DirectX 12 renderer | ❌ Broken | `vkd3d` cannot compile DXIL/SM6 shaders → white screen |
| High Resolution Mode | ❌ Off | Renders a white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |
| Wine Staging / GE-Proton | ❌ Not used | This project patches CrossOver's Wine directly |

---

## 7. Verify Your System Before Starting

Run these checks to confirm your Mac is ready:

```bash

# 1. Confirm Apple Silicon

uname -m                      # should show arm64
sysctl -n machdep.cpu.brand_string  # should show an Apple M-series chip

# 2. Confirm macOS version

sw_vers

# 3. Confirm Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license

# 4. Confirm CrossOver 26.3 is installed

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# 5. Confirm Xcode CLT

xcode-select -p               # should print a path, not error

# 6. Confirm Homebrew

brew --prefix                 # should print /opt/homebrew on Apple Silicon

# 7. Check available disk space

df -h ~                       # ensure ~5 GB+ free for the build tree
```text

If any check fails, resolve it
