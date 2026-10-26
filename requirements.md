# System Requirements

Complete hardware, software, and environment requirements for running **Arknights: Endfield** on Apple Silicon macOS via the Endfield_FineWine patched CrossOver Wine.

---

## 🖥️ Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | M1 / M2 / M3 / M4 — **Intel Macs are not supported** |
| **RAM** | 16 GB minimum, **24 GB+ recommended** | 16 GB works but is memory-constrained; see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) |
| **Storage** | ~15 GB free | ~5 GB for build tree + game install (~8–10 GB) + swap headroom |
| **Cooling** | **Active cooling required** | MacBook Air (any chip) is **not recommended** — sustained Rosetta 2 translation causes severe thermal throttling |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling means the device will thermal-throttle into heavy stuttering/freezes within minutes. Use MacBook Pro, Mac Studio, or Mac mini.

### Recommended Configurations

| Mac Tier | Expected Experience |
|----------|---------------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | 120 FPS on Max settings (DXMT + `-force-d3d11`) |
| **M3 / M4 Base (24 GB)** | 45–60 FPS on Custom/Medium, 1080p-class |
| **M1 / M2 / M3 / M4 Base (16 GB)** | Playable on Low/Medium with memory management; see [16 GB guide](14-performance-on-16gb-macs.md) |

---

## 💿 Software Requirements

| Software | Version | Source |
|----------|---------|--------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 & 26.5 |
| **Rosetta 2** | Installed & active | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3 exactly** (licensed) | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **Game** | Arknights: Endfield (licensed) | Installed via Gryphline launcher into CrossOver bottle |
| **GPTK 4** *(optional, recommended)* | Game Porting Toolkit 4 | [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/) — **not bundled**, you must download |

> **CrossOver version is critical.** The patched Wine modules are built against CrossOver 26.3's Wine 11.0 ABI. Other versions will not work.

---

## 🔧 Build-Time Dependencies

If building from source (instead of using the Patcher.app), the following Homebrew packages are required:

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries (CrossOver provides most, but these help the build)

brew install freetype gnutls molten-vk sdl2

# Optional but recommended for full feature parity

brew install gphoto2 gst-plugins-base krb5 sane-backends
```html

> **Critical:** Homebrew's `bison` (≥ 3.0) **must be first on PATH** — macOS ships 2.3 at `/usr/bin/bison`. Verify with `which bison` (should be `/opt/homebrew/bin/bison`).

---

## ⏱️ Time & Resource Estimates

| Task | Time (M4 Pro 10-core) | Time (M1/M2 8-core) | Notes |
|------|----------------------|---------------------|-------|
| **Full build** (`./scripts/build-wine.sh all`) | ~10–20 min | ~1.5–2.5 hours | Cold build; incremental is faster |
| **Deploy to CrossOver** (`./scripts/swap-into-crossover.sh`) | ~30 sec | ~1 min | Includes code-signing |
| **Create bottle & install game** | ~5–10 min | ~5–10 min | Depends on download speed |
| **Disk space (build tree)** | ~5 GB | ~5 GB | Cleaned up after deploy if desired |

---

## 📋 Requirement Checklist

Use this checklist to verify your environment before starting:

### Pre-Flight Checks

```bash

# 1. Verify Apple Silicon

uname -m

# → arm64

# 2. Verify macOS version

sw_vers -productVersion

# → 15.x or higher

# 3. Verify Rosetta 2

/usr/bin/pgrep -q oahd && echo "Rosetta 2: OK" || echo "Rosetta 2: MISSING — run: softwareupdate --install-rosetta --agree-to-license"

# 4. Verify CrossOver 26.3

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# → 26.3.0 (or 26.3.x)

# 5. Verify CrossOver is x86_64 (Rosetta-translated)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# → Mach-O 64-bit executable x86_64

# 6. Verify Xcode CLT

xcode-select -p

# → /Library/Developer/CommandLineTools

# 7. Verify Homebrew (Apple Silicon)

brew --prefix

# → /opt/homebrew

# 8. Verify bison version

bison --version | head -1

# → bison (GNU Bison) 3.8.x (NOT 2.3)

```text

---

## 🎮 Game-Specific Requirements

| Requirement | Details |
|-------------|---------|
| **Game ownership** | You must own Arknights: Endfield — this project does not provide the game |
| **Gryphline launcher** | Downloaded from [endfield.gryphline.com](https://endfield.gryphline.com) and installed into the CrossOver bottle |
| **DirectX 11 mode** | Game must run with `-force-d3d11` (or "Launch with DirectX 11" in launcher) — DX12/Vulkan default paths do not work reliably |
| **Internet connection** | Required for game download, updates, and online play |

---

## ⚠️ Known Incompatibilities

| Component | Status | Reason |
|-----------|--------|--------|
| **Intel Macs** | ❌ Not supported | Patches target x86_64-under-Rosetta; no native x86_64 macOS Wine build |
| **MacBook Air (any M-chip)** | ❌ Not recommended | No active cooling → thermal throttling |
| **CrossOver ≠ 26.3** | ❌ Will not work | Module ABI mismatch |
| **macOS < 15** | ❌ Not supported | Rosetta 2 behavior differences; untested |
| **Parallels / VMware / UTM** | ❌ Not tested | Nested virtualization adds complexity; bare metal only |
| **Asahi Linux / Linux on Mac** | ❌ Out of scope | This project targets macOS + CrossOver only |

---

## 🔗 Related Documentation

| Document | Purpose |
|----------|---------|
| [Installation Guide](installation.md) | Step-by-step build, deploy, bottle creation, and launch |
| [Graphics & Performance](graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4, upscaling |
| [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) | Memory-constrained optimization, freeze detection |
| [Troubleshooting](troubleshooting.md) | Common failures and fixes |
| [Technical Architecture](technical.md) | Deep dive: Rosetta fixes, ACE patches, module swap |
| [NotProton Integration](notproton.md) | Running via Steam with NotProton |

---

## 📦 Quick Start Options

### Option A: FineWine Patcher.app (Recommended — No Build Required)

1. Download latest release from [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Run **Automated Setup…** — handles patching, GPTK4 (optional), bottle creation, and game install
3. Launch via `scripts/launch-endfield.sh` or the patched CrossOver app

### Option B: Manual Build & Deploy

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all           # Build patched Wine (~10-20 min on M4)
./scripts/swap-into-crossover.sh      # Deploy to /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh            # Create "Arknights Endfield" bottle

# Install Gryphline launcher via CrossOver GUI

./scripts/launch-endfield.sh          # Play!
```text

---

## 🆘 Need Help?

- **Check [Troubleshooting](troubleshooting.md)** for common issues
- **Capture a failure log** with `scripts/01-capture-failure.sh` before opening an issue
- **Review [Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** if on a base-model Mac
- **Open a GitHub Issue** with your macOS version, CrossOver build, and log output

---

> **Legal Notice:** This project provides compatibility patches only. You must own licensed copies of CrossOver, the game, and (optionally) GPTK4. Running the game in an unsupported configuration may violate its Terms of Service — that risk is yours. See [LICENSE](../LICENSE) and the [README](../README.md#scope--ethics).
