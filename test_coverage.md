# Endfield_FineWine — Developer Documentation

**Project:** Endfield_FineWine  
**Description:** Compatibility patches and tooling to run *Arknights: Endfield* on Apple Silicon macOS via a custom-patched CrossOver Wine.

---

## 1. Project Structure and Architecture

Endfield_FineWine is a compatibility engineering project that ports Linux-based anti-cheat patches (dw-proton) and applies novel Rosetta 2 bug fixes to allow *Arknights: Endfield* to run on macOS. The project does not bundle CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself; users must supply their own licensed copies.

### 1.1 Repository Layout

```text
Endfield_FineWine/
├── patches/                     # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/            # Novel Rosetta 2 NOP and privileged instruction fixes
│   ├── stage2-dwproton/         # Ported dw-proton ACE anti-cheat patches
│   │   └── ace-core/            # Late-2026 ACE-CORE kernel driver fixes
│   └── moltenvk/                # Patched MoltenVK for the experimental Vulkan renderer
├── scripts/                     # Shell automation scripts (MIT)
│   ├── build-wine.sh            # Orchestrates fetching, patching, and building Wine
│   ├── swap-into-crossover.sh   # Deploys patched modules into a copy of CrossOver
│   ├── create-bottle.sh         # Configures the "Arknights Endfield" Wine bottle
│   ├── launch-endfield.sh       # Direct game launcher with optimal DX11 flags
│   ├── package.sh               # Bundles build artifacts for releases
│   └── 01-capture-failure.sh    # Captures CrossOver/Wine debug logs for bug reports
├── patcher-app/                 # FineWine Patcher.app (SwiftPM, MIT)
│   ├── Sources/                 # GUI engine (PatcherEngine.swift, ModChain.swift)
│   └── Tests/                   # Swift unit tests (ModChainTests.swift)
├── docs/                        # User guides and engineering deep-dives
├── mod-injection/               # Research sub-package for XXMI / EFMI mod loading
└── .github/
    ├── workflows/               # GitHub Actions (build, nightly, update-wiki)
    └── scripts/                 # Python automation scripts (generate-wiki.py, generate-release-notes.py)
```

### 1.2 High-Level Architecture

The project utilizes a **surgical module swap** strategy. Instead of replacing the entire CrossOver application, a minimal 64-bit-only Wine is built, and only three core modules are swapped into a copy of CrossOver:

1. `ntdll.so`: Contains the Rosetta 2 signal handling fixes (decoding multi-byte `0F 1F` NOPs and correcting privileged `mov cr3` opcode classification) and high-resolution QPC timing loops.
2. `kernel32.dll`: Implements the `KiUser*Dispatcher` int3 spoof to bypass tpshell (VMProtect/TenProtect) dispatcher hooks.
3. `ntoskrnl.exe`: Provides 17 backported NT kernel functions required by the ACE anti-cheat kernel driver.

Additionally, `lsass.exe` and `wineserver` are swapped/extended to support late-2026 `ACE-CORE*.sys` driver requirements.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP)"] --> Armor["VMProtect / TenProtect Armor"]
    Armor -->|0F 1F NOP faults| RosettaFix1["Rosetta Fix 1: NOP Skip"]
    RosettaFix1 --> ACE["ACE Anti-Cheat Driver"]
    ACE -->|mov cr3 probe| RosettaFix2["Rosetta Fix 2: PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher Hook| Spoof["int3 Dispatcher Spoof"]
    ACE -->|Kernel Exports