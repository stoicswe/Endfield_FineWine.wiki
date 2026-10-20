# Endfield_FineWine — Arknights: Endfield on Apple Silicon

> **⚠️ Important Disclaimer:** These patches for CrossOver are provided as-is. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

---

## What Is This?

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon Macs through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience.

### Key Achievements

- ✅ **VMProtect/TenProtect armor** — bypassed via Rosetta 2 signal-handling fixes
- ✅ **ACE anti-cheat** — fully functional through `ntoskrnl.exe` kernel backports and dispatcher spoofing
- ✅ **Rendering** — DirectX 11 → Metal translation via **DXMT** (with GPTK4/D3DMetal optional)
- ✅ **Performance** — **120 FPS on Max settings** (M4 Pro, 24 GB, DXMT + `-force-d3d11`)

### What This Is Not

| ❌ Not This | ✅ This Is |
|------------|-----------|
| A CrossOver/Wine/Game redistributable | Patches + scripts + documentation to build/deploy |
| An anti-cheat bypass | Compatibility work (like Valve's Proton on Linux) |
| A DRM circumvention tool | No in-game advantage, no modified game logic |
| Affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple | Independent compatibility engineering |

> **Scope & Ethics:** You must own the game. Running in an unsupported configuration may violate Terms of Service; that risk is yours (see [LICENSE](LICENSE)).

---

## Quick Start

### Option 1: FineWine Patcher.app (Recommended)

Use the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). Releases also ship **`Arknights.Endfield.app.zip`** — a double-clickable launcher alias you drop next to the patched app.

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first (never bundled, only read from your copy).

### Option 2: Manual Build & Install

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # ~10 min on M4 Pro, longer on fewer cores

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # Creates /Applications/CrossOver_Endfield_Patch.app

# + double-clickable "Arknights Endfield.app" launcher

# 3. Create the bottle and install the game

./scripts/create-bottle.sh           # "Arknights Endfield" bottle (Win11, D3DMetal+DLSS+MSync)

# Then install Gryphline launcher via CrossOver GUI

# 4. Play!

open /Applications/CrossOver_Endfield_Patch.app

# Use the generated "Arknights Endfield.app" to launch the Gryphline launcher

# Or run directly: ./scripts/launch-endfield.sh

```html

> **Full requirements & manual steps:** [docs/installation.md](docs/installation.md)

---

## Hardware Requirements & Performance

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series) — **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Tools** | Xcode CLT (`xcode-select --install`) + Homebrew ([brew.sh](https://brew.sh)) |
| **Disk/Time** | ~5 GB build tree; ~10 min build (M4 Pro 10-core) |

### Real-World Performance (M4 Pro, 24 GB, macOS 27.0)

| Configuration | FPS | Notes |
|---------------|-----|-------|
| **DXMT + `-force-d3d11` + TAAU** | **~120 FPS** | Max settings, 8–12 GB RAM |
| D3DMetal (fallback) | ~60 FPS | Medium settings |
| **Base M3 (8-core, 24 GB)** | 45–60 FPS | Cap 60 FPS, 1080p-class |
| **16 GB Macs** | Playable at Low | Memory-constrained — see [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) |
| **MacBook Air (any chip)** | ❌ **Not recommended** | No active cooling → severe thermal throttling |

> **⚠️ Thermals:** Expect ~90 °C on actively cooled Macs. Performance is **CPU + RAM bound**, not GPU.
> **⚠️ DLSS on DXMT:** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug causing black screen with DLSS. Use **TAAU** or **AMD FSR3** with stock DXMT. See [technical.md#dlss-under-dxmt](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## Technical Architecture (High Level)

```bash
Endfield.exe (Unity IL2CPP, 64-bit)
       │
       ▼
VMProtect/TenProtect "tpshell" (EndfieldBase.dll)
       │  ├── Rosetta Fix 1: Skip multi-byte 0F 1F NOP faults
       │  └── Rosetta Fix 2: Deliver PRIV_INSTRUCTION for mov cr3
       ▼
ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE*.sys)
       │  ├── 17 ntoskrnl.exe kernel backports (guarded mutex, process/thread metadata, etc.)
       │  ├── KiUser*Dispatcher int3 spoof (defeats tpshell hook detection)
       │  ├── NtDelayExecution QPC timing loops
       │  └── ACE-CORE fixes: DriverInit return-address bits + lsass.exe stub
       ▼
Unity Engine Renderer
       │
       ├── DXMT (-force-d3d11) ──────► Metal (RECOMMENDED)
       ├── D3DMetal (-force-d3d11) ──► Metal (slower)
       └── Vulkan (experimental) ────► MoltenVK → Metal
```text

### The Two Novel Rosetta 2 Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Multi-byte NOP (`0F 1F`) fault skip** — VMProtect emits 100k+ `0F 1F` NOPs; Rosetta erroneously faults on them. Fix: decode instruction length and advance `RIP`.
2. **Privileged instruction (`mov cr3`) classification** — ACE reads `CR3` as anti-VM probe. Rosetta raises invalid-opcode instead of `#GP`. Fix: detect privileged opcode via `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`.

### Surgical Module Swap

Only **3 Wine modules** are swapped into CrossOver (preserving all other CodeWeavers binaries):

| Module | Contains |
|--------|----------|
| `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes + QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

The `ntdll.so` rpath is patched to `@loader_path/../../../lib64` so `cxcompatdb.so` (graphics backend selector) loads correctly.

---

## Documentation Index

### User Guides

| Document | Description |
|----------|-------------|
| [Installation & Setup](docs/installation.md) | Complete build, deploy, bottle creation, and launch instructions |
| [Graphics & Performance](docs/graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4, DLSS, Vulkan |
| [Troubleshooting](docs/troubleshooting.md) | Common failures: damaged bundle, white screen, error 1114, launcher crashes |
| [16 GB Mac Performance](docs/14-performance-on-16gb-macs.md) | Memory-constrained tuning, freeze diagnosis, Vulkan numbers |

### Technical Deep Dives

| Document | Description |
|----------|-------------|
| [Technical Architecture](docs/technical.md) | Full architectural overview, Rosetta fixes, anti-cheat port, graphics pipeline |
| [Working Solution](docs/project-information/13-working-solution.md) | The complete patch set, deploy process, and graphics lessons learned |
| [ACE-CORE Regression](docs/project-information/14-ace-core-regression.md) | Oct 2026 driver update analysis and downstream fix |
| [Launcher QtWebEngine Crash](docs/project-information/15-launcher-qtwebengine-crash.md) | Unresolved Chromium renderer crash; workaround via direct wine path |

### Research Archive (Historical)

| Document | Description |
|----------|-------------|
| [Executive Summary](docs/project-information/00-EXECUTIVE-SUMMARY.md) | Pre-work assessment (superseded — engine is Unity IL2CPP, not UE5) |
| [ACE Anti-Cheat Analysis](docs/project-information/01-ace-anticheat-and-endfield.md) | What ACE is, Endfield specifics, dw-proton fix identification |
| [dw-proton Patch Inventory](docs/project-information/02-dwproton-ace-patches.md) | Patch-level inventory: exact files, functions, code shape |
| [CrossOver Wine Architecture](docs/project-information/03-crossover-wine-architecture.md) | win32on64, Rosetta 2, bundle layout, arm64 transition |
| [Building CrossOver Wine](docs/project-information/04-building-crossover-wine.md) | Toolchain, dependencies, configure flags, 64-bit-only build |
| [Swapping into CrossOver](docs/project-information/05-swapping-into-crossover.md) | CXPatcher mechanism, code-signing, SIP, quarantine |
| [Graphics & GPTK](docs/project-information/06-graphics-and-gptk.md) | GPTK4/D3DMetal/DXMT/DXVK, Endfield renderers, backend keys |
| [Rosetta & Windows Spoofing](docs/project-information/07-rosetta-and-windows-spoofing.md) | Rosetta detection surface, HideWineExports, OS version spoofing |
| [Milestone 1 Results](docs/project-information/10-milestone-1-results.md) | Actual failure signature captured on stock CrossOver |
| [Linux vs macOS Comparison](docs/project-information/11-linux-vs-macos-comparison.md) | Why dw-proton patches are necessary-but-not-sufficient |
| [Stage 1 Protector Fault](docs/project-information/12-stage1-protector-fault.md) | Root cause: Rosetta rejects plain NOP; investigation record |

### Modding Research (Separate Sub-package)

| Document | Description |
|----------|-------------|
| [Mod Injection Overview](docs/mod-injection/README.md) | XXMI/EFMI mod loading research, experiment plan |
| [XXMI/EFMI Mod Loading](docs/mod-injection/01-xxmi-efmi-mod-loading.md) | Package layout, injection sequence, launch modes |
| [Wine DLL Loading](docs/mod-injection/02-wine-dll-loading-and-mod-dlls.md) | Builtin vs native, Wine 11.6 heuristic, overrides |
| [CrossOver Backend Landscape](docs/mod-injection/03-crossover-backend-landscape.md) | Four D3D11 implementations, cxcompatdb.so selection |
| [dw-proton Mod Patches](docs/mod-injection/04-dwproton-and-related-patches.md) | No EFMI patches; OptiScaler redirect; Wine 11.6 fix |
| [Known Issues](docs/mod-injection/05-known-issues-and-references.md) | All issues/forum threads/commits with what they prove |
| [Experiment Plan](docs/mod-injection/06-experiment-plan.md) | Ordered config-only experiments for mod support |
| [Load Ordering & Chaining](docs/mod-injection/07-load-ordering-and-chaining.md) | `proxy_d3d11` chain-load: mod first, CrossOver mapping second |
| [Patcher Integration Plan](docs/mod-injection/08-patcher-integration-plan.md) | ✅ Implemented: mod-chain step in script + app |

---

## License

| Component | License |
|-----------|---------|
| **Scripts (`scripts/`) and Documentation (`docs/`, README)** | [MIT](LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (modifications to Wine) — MIT cannot relicense |
| **Stage 2 dw-proton patches** | Retain upstream authors' rights (Dawn Winery project) |
| **Built artifacts (Patcher.app)** | Bundle patched Wine modules (LGPL-2.1-or-later) + MoltenVK (Apache-2.0) |

> This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. You bring your own licensed copies.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (stage 2 basis)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta VMProtect problem

---

## Contributing / Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083). PRs welcome for:
- Build/deploy script improvements
- Packaging (e.g., CXPatcher-style overlay)
- Testing on more chips/macOS versions

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## Quick Links

- 📦 **Releases & Patcher:** [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- 🐛 **Issues:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- 📖 **Wiki (this documentation):** [GitHub Wiki](https://github.com/stoicswe/Endfield_FineWine/wiki)
- 🎥 **Video Demo:** [YouTube](https://www.youtube.com/watch?v=baokvOArBKc)
- 💬 **Discussions:** [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)
