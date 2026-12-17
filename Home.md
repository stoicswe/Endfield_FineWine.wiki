# FineWine Wiki

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## 🍷 Welcome to FineWine

**FineWine** enables running **Arknights: Endfield** and other Windows games on Apple Silicon Macs. This project provides two complementary solutions:

| Solution | Description | Best For |
|----------|-------------|----------|
| **[FineWine (Standalone)](#finewine-standalone)** | A native menu bar app with its own Wine runtime (Wine 12 ARM64 + FEX + DXMT). No CrossOver or Rosetta 2 required. | Running multiple games; users who want a self-contained solution |
| **[FineWine Patcher](#finewine-patcher)** | Patches your licensed CrossOver 26.3 so Endfield's anti-cheat (ACE) runs on macOS. | Playing **Arknights: Endfield** specifically with maximum compatibility |

> **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)  
> **GitHub Repository:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)  
> **Releases:** [Latest Downloads](https://github.com/stoicswe/Endfield_FineWine/releases)

---

## ⚠️ Important Disclaimers

> [!WARNING]
> **Both tools are provided as-is.** Neither bypasses anti-cheat—they modify the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

> [!IMPORTANT]
> **Scope & Ethics:** You must own the game. This is compatibility work (like Valve's Proton on Linux)—no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## 🚀 Quick Start

### FineWine (Standalone) — 5 Steps to Play

1. **Download** the latest `FineWine.zip` from [Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Install** — Unzip and move `FineWine.app` to `/Applications`
3. **Create a Prefix** — Open FineWine (menu bar), click **Add New (+)** → **New Prefix**, name it, keep **FineWine Defaults**
4. **Install the Game** — Right-click the prefix → **Run Installer…** → select the Windows installer
5. **Play** — Start from the list or menu bar. Use **Make Shortcut App** to add to `~/Applications/FineWine` for Dock/Launchpad

> Already have the game in CrossOver? **Add New → Import CrossOver Bottle…** creates a FineWine prefix from a copy (original unchanged).

### FineWine Patcher — For Arknights: Endfield Only

> [!IMPORTANT]
> **Order matters for fresh installs:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. Launchers created by stock CrossOver will open the stock app.

1. **Install prerequisites:**
   - [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed)
   - Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`
2. **Download** the latest FineWine Patcher from [Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
3. **Run Automated Setup** — Creates `/Applications/CrossOver_Endfield_Patch.app`, optionally adds GPTK4/D3DMetal 4, creates the bottle, and starts the Gryphline installer
4. **Launch the game** from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**

---

## 📚 Wiki Navigation

### 🏠 Home
- **[Overview](overview.md)** — This page
- **[Quick Start](quick_start.md)** — Get running in minutes

### 📦 Getting Started
- **[Requirements](getting-started/requirements.md)** — Hardware, macOS, and software prerequisites
- **[Installation](getting-started/installation.md)** — Detailed install procedures for both solutions
- **[Bottle & Game Install](getting-started/bottle_and_game_install.md)** — Creating prefixes/bottles and installing games
- **[Running the Game](getting-started/running_the_game.md)** — Launch options, shortcuts, and first-run setup

### 🎮 User Guide
- **[Graphics & Performance](user-guide/graphics_and_performance.md)** — DXMT, D3DMetal, Vulkan backends, upscaling, tuning
- **[GPTK4 Upgrade](user-guide/gptk4_upgrade.md)** — Installing and using Apple's Game Porting Toolkit 4
- **[Performance on 16 GB Macs](user-guide/performance_on_16gb_macs.md)** — Optimization for memory-constrained systems

### ⚙️ How It Works
- **[The Working Solution](how-it-works/the_working_solution.md)** — High-level architecture of the patched CrossOver approach
- **[Rosetta Signal Fixes](how-it-works/rosetta_signal_fixes.md)** — The two signal-handling patches that make ACE work
- **[DWProton & ACE Patches](how-it-works/dwproton_ace_patches.md)** — Anti-cheat compatibility patches
- **[Patch & Script Reference](how-it-works/patch_and_script_reference.md)** — Complete inventory of patches and build scripts

### 🔧 Engineering Reference
- **[CrossOver Wine Architecture](engineering-reference/crossover_wine_architecture.md)** — How CrossOver's Wine differs from upstream
- **[Building CrossOver Wine](engineering-reference/building_crossover_wine.md)** — Build system, dependencies, and compilation
- **[Swapping into CrossOver](engineering-reference/swapping_into_crossover.md)** — Deploying a custom Wine build into CrossOver
- **[Graphics Backends](engineering-reference/graphics_backends.md)** — DXMT, D3DMetal, MoltenVK, vkd3d-proton internals
- **[Spoofing & Detection](engineering-reference/spoofing_and_detection.md)** — How the patches avoid detection

### 🛠️ Troubleshooting
- **[Troubleshooting Guide](troubleshooting/troubleshooting.md)** — Common issues, error messages, and fixes
- **[Known Issues](troubleshooting/known_issues.md)** — Documented limitations and workarounds

### 👨‍💻 Development
- **[Contributing](development/contributing.md)** — PR guidelines, code style, testing requirements
- **[Development Setup](development/development_setup.md)** — Building from source, toolchain setup
- **[Running Tests](development/running_tests.md)** — Test suite execution and validation
- **[Test Coverage](development/test_coverage.md)** — Coverage reports and gaps
- **[CI/CD Pipeline](development/ci_cd_pipeline.md)** — GitHub Actions workflows and automation
- **[Automated Deployment](development/automated_deployment.md)** — Release process and artifact publishing

### 📜 Project History
- **[Executive Summary](project-history/executive_summary.md)** — Project goals, achievements, and status
- **[Milestone 1 Results](project-history/milestone_1_results.md)** — Initial ACE compatibility breakthrough
- **[Linux vs macOS Comparison](project-history/linux_vs_macos_comparison.md)** — Proton vs FineWine architectural differences
- **[Stage 1 Protector Fault](project-history/stage1_protector_fault.md)** — Deep dive on the first major blocker
- **[Risks & Roadmap](project-history/risks_and_roadmap.md)** — Future direction and open challenges

### 📖 References
- **[Source References](references/source_references.md)** — Upstream projects, bug trackers, and documentation links

---

## 🎯 Key Features at a Glance

### FineWine (Standalone)
- ✅ **Native ARM64 Wine 12** — No Rosetta 2 dependency
- ✅ **FEX Emulation** — Runs x64 and 32-bit Windows code on Apple Silicon
- ✅ **DXMT** — Direct3D 10/11 on Metal
- ✅ **KosmicKrisp / MoltenVK** — Vulkan on Metal (KosmicKrisp default on macOS 26+)
- ✅ **vkd3d-proton** — Direct3D 12 on Vulkan
- ✅ **Menu Bar App** — Prefix management, installer runner, shortcut creator
- ✅ **CrossOver Bottle Import** — Migrate existing bottles non-destructively
- ✅ **Tested Games:** Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox

### FineWine Patcher
- ✅ **Patches CrossOver 26.3** — Your original install remains untouched
- ✅ **ACE Anti-Cheat Support** — Two Rosetta 2 signal-handling fixes + DWProton patches
- ✅ **Automated Setup** — One-click patched app creation + bottle + launcher install
- ✅ **GPTK4 / D3DMetal 4 Integration** — Optional enhanced graphics path
- ✅ **Scriptable Deployment** — CLI scripts for reproducible builds
- ✅ **macOS 15+ Support** — Broader compatibility than standalone

---

## 📊 Performance Snapshot

| Configuration | Hardware | Settings | Typical FPS |
|---------------|----------|----------|-------------|
| **Patched CrossOver** | M4 Pro (12-core, 24 GB) | Max, DXMT + `-force-d3d11` | **120 FPS** |
| **Patched CrossOver** | Base M1–M4 (16 GB) | Medium/Low | **45–60 FPS** |
| **FineWine Standalone** | M3 | D3D11 10k draws (ARM64) | **6.0 ms/frame** |
| **FineWine Standalone** | M3 | D3D11 10k draws (x64/FEX) | **8.3 ms/frame** |

> **MacBook Air:** Supported with **16 GB RAM recommended**. Expect thermal throttling under sustained load (~90°C). Use frame caps, MetalFX upscaling, lower settings, or a cooling pad for steadier performance.

> **GPTK4 ≠ DXMT Dependency:** DXMT has its own D3D11→Metal implementation. GPTK4 only affects the separate D3DMetal path. CrossOver 26.3's bundled DXMT 0.80 has an NGX bug causing black screen with DLSS in Endfield—use **TAAU** or **AMD FSR3** instead.

---

## 🤝 Contributing

We welcome contributions! See **[Contributing Guide](development/contributing.md)** for:

- Build and deploy script improvements
- App enhancements (FineWine standalone & Patcher)
- Testing on more Apple Silicon chips and macOS versions
- Documentation improvements

> The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| **GitHub Repository** | [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases / Downloads** | [Latest Releases](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Project Website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **Issue Tracker** | [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) |
| **Discussions** | [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions) |
| **FineWine App README** | [finewine-app/README.md](https://github.com/stoicswe/Endfield_FineWine/tree/main/finewine-app) |
| **Patcher App README** | [patcher-app/README.md](https://github.com/stoicswe/Endfield_FineWine/tree/main/patcher-app) |

---

## 📄 License

This project is licensed under the terms specified in the repository. See individual component licenses in:
- **[finewine-app/README.md](https://github.com/stoicswe/Endfield_FineWine/tree/main/finewine-app)** — Standalone app and runtime licenses
- **[patcher-app/README.md](https://github.com/stoicswe/Endfield_FineWine/tree/main/patcher-app)** — Patcher app and patch licenses
- **[patches/README.md](https://github.com/stoicswe/Endfield_FineWine/tree/main/patches)** — Individual patch licenses

---

*Last updated: See [GitHub commits](https://github.com/stoicswe/Endfield_FineWine/commits/main) for the latest changes.*