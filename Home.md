# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)  
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)  
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)  

> **What this is:** a set of **patches** to CrossOver’s (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game — you bring your own licensed copies of each.  

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve’s Proton on Linux) — no in‑game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours.  

---

## 🎮 Quick Overview

- **Near‑native macOS gaming experience** on Apple Silicon (M‑series) Macs.  
- **Custom‑patched CrossOver Wine** that lets Endfield’s ACE anti‑cheat run uninterrupted.  
- **Two novel Rosetta 2 bug fixes** (signal handling & privileged‑register detection).  
- **DW‑Proton anti‑cheat port** – 17 kernel back‑ports, ACE‑CORE driver shim, and an `lsass.exe` stub.  
- **Graphics optimisation** – DXMT (`-force‑d3d11`) for D3D11→Metal, optional GPTK4/D3DMetal path for Vulkan‑derived calls.  
- **Full engineering write‑up** – why the community thought this was impossible and how it was finally achieved.  

---

## 🚀 Quick Start

### Using the Release Patcher (recommended)

1. Grab the latest **patcher** from the **[releases page](https://github.com/stoicswe/Endfield_FineWine/releases)**.  
2. Drop the supplied **`Arknights.Endfield.app.zip`** next to the patched CrossOver installation.  
3. If you have Apple’s **GPTK4 DMG** (Evaluation environment for Windows games), mount it first – the patcher will detect and optionally install it.  
4. The patcher also creates a **double‑clickable `Arknights Endfield.app`** that opens the Gryphline launcher via the *direct* Wine path (bypasses the QtWebEngine crash reported in [docs/15](docs/project-information/15-launcher-qtwebengine-crash.md)).  

> **Tip:** To launch the game **directly** (once installed), use `scripts/launch-endfield.sh`.  

### Manual Build & Deploy (for power users)

```bash
git clone <your‑fork> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1️⃣ build the patched Wine
./scripts/swap-into-crossover.sh     # 2️⃣ deploy into a CrossOver copy → /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # 3️⃣ create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

open /Applications/CrossOver_Endfield_Patch.app   # 4️⃣ run the game (NOT the stock CrossOver app)
```text

Full step‑by‑step instructions live in **[docs/installation.md](docs/installation.md)**.  

---

## 📚 Table of Contents

Below is the complete wiki navigation. Click any section to jump straight to the details.  

| Section | Pages |
|---|---|
| **Home** | Overview, Quick Start |
| **Getting Started** | Requirements, Installation, Bottle & Game Install, Running the Game |
| **User Guide** | Graphics & Performance, GPTK4 Upgrade, Performance on 16 GB Macs |
| **How It Works** | The Working Solution, Rosetta Signal Fixes, dw‑proton ACE Patches, Patch & Script Reference |
| **Engineering Reference** | Crossover Wine Architecture, Building Crossover Wine, Swapping Into Crossover, Graphics Backends, Spoofing & Detection |
| **Troubleshooting** | Troubleshooting, Known Issues |
| **Development** | Contributing, Development Setup, Running Tests, Test Coverage, CI/CD Pipeline, Automated Deployment |
| **Project History** | Executive Summary, Milestone 1 Results, Linux vs macOS Comparison, Stage 1 Protector Fault, Risks & Roadmap |
| **References** | Source References |

---

## 🛠️ Key Features at a Glance

- **Patched Wine Modules** – only 3 Wine DLLs swapped, with `@loader_path/../../../lib64` rpath for D3DMetal.  
- **ACE Anti‑Cheat Support** – kernel‑level back‑ports and a lightweight ACE‑CORE driver shim.  
- **Rosetta 2 Optimisations** – fixes for multi‑byte `0F 1F` NOP loops and privileged `mov cr3` classification.  
- **Graphics Backends** –  
  - `CX_GRAPHICS_BACKEND=dxmt` (DXMT 0.80+ with optional NGX fix for DLSS).  
  - Optional GPTK4/D3DMetal path for pure‑Metal rendering.  
- **Performance** – 120 FPS on an M4 Pro (Max settings, DXMT + `-force‑d3d11`), ~8‑12 GB RAM.  
- **Full Documentation** – engineering deep‑dives, build scripts, and a reproducible CI pipeline.  

---

## 📖 Need Help?

- **GitHub Issues** – file bugs or feature requests in the repo.  
- **Discord / Slack** – community channel (link in README).  
- **Wiki & Docs** – all build steps, troubleshooting, and performance tuning are covered in the `/docs/` folder.  

> **Remember:** This project is **compatibility work only**. It does **not** bypass anti‑cheat; it simply lets Endfield’s ACE services run on macOS. Use at your own risk.  

---

## 📜 License & Credits

- **Scripts & Documentation** – [MIT](LICENSE)  
- **Patches** – LGPL‑2.1 (modifications to Wine); stage‑2 patches derived from **dw‑proton / Dawn Winery**.  
- **Core Technologies** – CodeWeavers CrossOver, Wine, Apple Game Porting Toolkit, MoltenVK (Apache‑2.0).  

Special thanks to the **dw‑proton** team, **CodeWeavers**, **Apple**, and the WineHQ community that made this possible.  

---  

*Welcome to the Endfield_FineWine wiki! Use the navigation above or the links in each section to get started, troubleshoot, or contribute.*
