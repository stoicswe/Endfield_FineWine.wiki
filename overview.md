# FineWine — Overview

> **Run Windows games on Apple Silicon Macs.** FineWine provides two complementary approaches to run **Arknights: Endfield** and other Windows games on macOS with Apple Silicon (M-series) processors.

---

## 🎯 What is FineWine?

FineWine is a compatibility layer project that enables running Windows games on macOS Apple Silicon Macs. It consists of **two independent projects** sharing the same goal:

| | **FineWine (Standalone)** | **FineWine Patcher** |
|---|---|---|
| **What it is** | A standalone menu bar app with its own Wine runtime | An app that patches your licensed CrossOver 26.3 |
| **Games supported** | Many (Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox, etc.) | **Arknights: Endfield only** |
| **Requires CrossOver** | ❌ No | ✅ Yes (CrossOver 26.3, licensed) |
| **Requires Rosetta 2** | ❌ No (uses FEX for x64 emulation) | ✅ Yes (for x64 variant) |
| **macOS requirement** | macOS 26 (Tahoe) or newer | macOS 15 (Sequoia) or newer |
| **Current state** | Beta | Established way to play Endfield |
| **Best for** | Running multiple games, no CrossOver license needed | Playing Endfield with maximum compatibility today |

---

## ⚠️ Important Warnings

> [!WARNING]
> **Both tools are provided as-is. Neither bypasses anti-cheat:** they modify the Wine environment so the game's own anti-cheat services (ACE) run uninterrupted. Using them is your choice and the risk is yours.

> [!WARNING]
> **Scope & Ethics:** You must own the game. This is compatibility work (same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## 🚀 Quick Start

### FineWine (Standalone) — No CrossOver Needed

1. **Download** the latest `FineWine.zip` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Unzip** and move `FineWine.app` to `/Applications`
3. **Open** FineWine (lives in the menu bar; click to open main window)
4. **Click "Add New" (+)** → "New Prefix" → name it → keep "FineWine Defaults"
5. **Right-click the prefix** → "Run Installer…" → select your game's Windows installer
6. **Launch** from the list or menu bar. Use "Make Shortcut App" to add to `~/Applications/FineWine`

> Already have the game in a CrossOver bottle? Use **Add New → Import CrossOver Bottle…** to create a FineWine prefix from a copy (original bottle unchanged).

### FineWine Patcher — Requires CrossOver 26.3

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every launcher with the creating app's bundle ID.

1. **Install CrossOver 26.3** (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. **Download** the latest FineWine Patcher from [releases](https://github.com/stoicswe/Endfield_FineWine/releases)
3. **Open Patcher** → Choose **Automated Setup…** (creates patched copy, optionally installs GPTK4, creates bottle, starts installer)
4. **Launch** the game from the Gryphline launcher in the **patched** app using **Launch with DirectX 11**

---

## 📊 Performance Expectations

| Mac Tier | Configuration | Expected FPS (Endfield) |
|---|---|---|
| **M4 Pro / M3 Pro / M4 Max** (24 GB+) | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| **Base M1 / M2 / M3 / M4** (16 GB) | Medium/Low, DXMT + `-force-d3d11` + TAAU | **~45–60 FPS** |
| **MacBook Air** (any chip) | Not recommended (no fan, thermal throttling) | — |

> **Key insight:** Performance is **CPU and RAM bound**, not GPU bound. Unified memory means GPU allocations (5–6 GB) compete with system RAM. Close background apps (browsers, Discord, etc.) before playing.

---

## 📚 Documentation Index

| For | Start Here |
|---|---|
| **FineWine Standalone** — prefixes, settings, graphics, shortcuts | [finewine-app/README.md](finewine-app/README.md) |
| **FineWine Patcher** — patching CrossOver, bottle setup, launch | [patcher-app/README.md](patcher-app/README.md) |
| **Patched CrossOver Setup** — requirements, build, deploy, bottle, run | [docs/installation.md](docs/installation.md) |
| **Graphics & Performance** — backends (DXMT/D3DMetal/DXVK), GPTK4, settings | [docs/graphics-performance.md](docs/graphics-performance.md) |
| **Performance Tuning** — FPS by chip, thermals, 16 GB Macs, memory pressure | [docs/performance.md](docs/performance.md) • [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) |
| **Troubleshooting** — white screens, launcher crashes, freezes, ACE errors | [docs/troubleshooting.md](docs/troubleshooting.md) |
| **Technical Deep Dive** — Rosetta fixes, ACE patches, module swap, graphics pipeline | [docs/technical.md](docs/technical.md) |
| **Steam + NotProton** — running Endfield via Steam Play | [docs/notproton.md](docs/notproton.md) |
| **All Documentation** — complete index | [docs/README.md](docs/README.md) |

---

## 🔧 How It Works (High Level)

### FineWine Standalone

- **Wine 12 (native ARM64)** — Windows API layer with FineWine patches
- **FEX** — Runs x64/32-bit Windows code on Apple Silicon (no Rosetta 2)
- **DXMT** — Direct3D 10/11 → Metal translation
- **KosmicKrisp / MoltenVK** — Vulkan → Metal (KosmicKrisp default on macOS 26+)
- **vkd3d-proton** — Direct3D 12 → Vulkan (with KosmicKrisp)
- **MetalFX** — Automatic upscaling (DLSS via MetalFX on supported paths)

### FineWine Patcher (Patched CrossOver)

1. **Two Rosetta 2 signal-handling fixes** in `ntdll.so`:
  - Skip multi-byte `0F 1F` NOPs that Rosetta faults on (VMProtect emits thousands)
  - Deliver `EXCEPTION_PRIV_INSTRUCTION` for `mov cr3` (ACE anti-VM probe)
2. **ACE anti-cheat patches** (ported from Linux dw-proton):
  - `ntoskrnl.exe` backports (17 kernel functions ACE calls)
  - `KiUser*Dispatcher` int3 spoof (defeats VMProtect/TenProtect hooking)
  - `NtDelayExecution` QPC-based timing (ACE timing sensitivity)
  - ACE-CORE driver support (20 patches for Oct 2026 driver update)
3. **Module swap** — Only changed modules swapped into a CrossOver copy (preserves D3DMetal, fonts, TLS, etc.)
4. **Graphics** — DXMT + `-force-d3d11` recommended (best FPS, lowest RAM, mod support)

---

## 🤝 Contributing

PRs welcome for:
- Build/deploy script improvements
- App enhancements (FineWine or Patcher)
- Testing on more Mac models and macOS versions
- Documentation improvements

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

> The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

---

## 🔗 Links

- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **GitHub Repository:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Releases:** [Latest Downloads](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Issues:** [Bug Reports & Feature Requests](https://github.com/stoicswe/Endfield_FineWine/issues)

---

## 📄 License

This project is provided under the terms in [LICENSE](LICENSE). Individual components (Wine, FEX, DXMT, MoltenVK, etc.) retain their original licenses (LGPL-2.1, MIT, Zlib, etc.). See [finewine-app/README.md](finewine-app/README.md#licences) and [patcher-app/README.md](patcher-app/README.md#licences) for full attribution.

---

*Last updated: December 2026*
