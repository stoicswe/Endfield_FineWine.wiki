# Endfield_FineWine — Arknights: Endfield on Apple Silicon

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience.

> ⚠️ **Important Disclaimer:** These patches for CrossOver are provided as-is. While the patches allow the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 🎯 What This Project Does

| Aspect | Details |
|--------|---------|
| **Core Achievement** | First known working setup for Endfield on CrossOver (rated "Installs, Will Not Run" by CodeWeavers) |
| **Anti-Cheat** | Does **NOT** bypass anti-cheat — adjusts CrossOver environment to allow ACE anti-cheat services to run uninterrupted |
| **Graphics** | Optimizes translated calls from DX11/Vulkan to Apple's **D3DMetal** via DXMT |
| **Performance** | **120 FPS on Max settings** (M4 Pro, 24 GB, DXMT + `-force-d3d11`) |
| **Scope** | Patches to CrossOver's (LGPL) Wine + scripts + documentation — **no redistributed binaries** |

---

## 📚 Table of Contents

### 🏠 Getting Started
- [Overview](overview.md) — Project philosophy, scope, and ethics
- [Quick Start](quick_start.md) — Fastest path to playing
- [Requirements](requirements.md) — Hardware, software, and license prerequisites
- [Installation](installation.md) — Step-by-step manual build and deploy
- [Bottle & Game Install](bottle_and_game_install