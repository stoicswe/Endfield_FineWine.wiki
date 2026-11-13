# Endfield_FineWine — Development Documentation

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

> **Scope & ethics (read first).** This repository contains **patches, scripts, and documentation** for running *Arknights: Endfield* on Apple Silicon macOS through a custom-patched CrossOver Wine. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. It does **not** bypass anti-cheat — it adjusts the CrossOver environment so ACE (Anti-Cheat Expert) can run uninterrupted. Running the game in an unsupported configuration may violate its Terms of Service; that risk is the user's. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of contents

1. [Project overview & architecture](#1-project-overview--architecture)
2. [Repository structure](#2-repository-structure)
3. [Development environment setup](#3-development-environment-setup)
4. [Coding standards & guidelines](#4-coding-standards--guidelines)
5. [Testing procedures](#5-testing-procedures)
6. [CI/CD pipeline](#6-cicd-pipeline)
7. [Build & release process](#7-build--release-process)
8. [Debugging & troubleshooting](#8-debugging--troubleshooting)
9. [Contribution guidelines](#9-contribution-guidelines)
10. [Code review procedures](#10-code-review-procedures)
11. [Development tools](#11-development-tools)
12. [Appendix: glossary & further reading](#appendix-a-glossary)

---

## 1. Project overview & architecture

### 1.1 What the project does

*Arknights: Endfield* was rated *"Installs, Will Not Run"* on macOS because three independent layers block it:

1. **VMProtect / TenProtect ("tpshell") protector** — `EndfieldBase.dll`
2. **ACE (Anti-Cheat Expert)** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` / `ACE-CORE*.sys`
3. **Graphics translation** — Unity IL2CPP rendering via D3DMetal / DXMT / MoltenVK

The solution combines **two novel Rosetta 2 signal-handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic-linker `LC_RPATH` corrections, and **surgical replacement of three Wine modules** inside a copy of CrossOver.

### 1.2 Architecture at a glance

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE*.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 1.3 The three swapped modules

Only **three** Wine modules are replaced; everything else stays stock CodeWeavers.

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17+ backported NT kernel functions |

> **Why only three?** Building a full CrossOver replacement would require CodeWeavers' proprietary components and custom Clang. A minimal 64-bit-only Wine build with the standard toolchain is sufficient because CrossOver already provides graphics, audio, fonts, and TLS.

### 1.4 Supported configurations

| Component | Requirement |
|---|---|
| Mac | Apple Silicon (M-series). **Intel not supported.** |
| macOS | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| Rosetta 2 | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| CrossOver | **26.3** specifically (Wine 11.0 ABI must match) |
| Toolchain | Xcode CLT, Homebrew, `bison`, `mingw-w64`, `meson`, `pkg-config` |
| Disk / time | ~5 GB build tree; ~10 min on a 10-core M4, 1.5–2.5 h cold on a 3-vCPU CI runner |

---

## 2. Repository structure

```text
Endfield_FineWine/
├── README.md                     # Quick start, hardware specs, credits
├── LICENSE                       # GPL-3.0-or-later (tooling)
├── CONTRIBUTING.md               # Contribution policy
├── docs/                         # User guides + engineering write-ups
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── notproton.md
│   ├── performance.md
│   ├── 14-performance-on-16gb-macs.md
│   ├── mod-injection/            # XXMI / EFMI mod-loading research
│   └── project-information/      # Numbered research archive (00–19)
├── patches/                      # Wine patches (LGPL-2.1-or-later)
│   ├── README.md                 # Patch inventory + licensing
│   ├── x64/
│   │   ├── stage1-macos/         # Rosetta signal fixes (our work)
│   │   ├── stage2-dwproton/      # dw-proton port: misc, em-backports, ace-core
│   │   └── moltenvk/             # Patched MoltenVK
│   └── ARM/
│       ├── stage1-macos/         # ARM64EC ntdll / wdfldr / nsi fixes
│       └── winemac-shim/         # Runtime alpha shim for CrossOver ARM
├── scripts/                      # Build / deploy / bottle / launch / capture
│   ├── build-wine.sh
│   ├── build-wine-arm.sh
│   ├── build-moltenvk.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── package.sh
│   ├── apply-modules.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   └── lib/menu-helper.sh
├── patcher-app/                  # FineWine Patcher.app (SwiftPM)
│   ├── Package.swift
│   ├── Sources/FineWinePatcher/
│   │   ├── PatcherEngine.swift
│   │   ├── ModChain.swift
│   │   ├── D3DMetalRepair.swift
│   │   ├── ArmNtdllFix.swift
│   │   ├── ArmEmulatorIdentity.swift
│   │   └── ContentView.swift
│   ├── Tests/FineWinePatcherTests/
│   │   └── ModChainTests.swift
│   ├── scripts/
│   │   ├── verify-app-payload.py
│   │   └── check-telemetry-privacy.py
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
└── .github/
    ├── workflows/
    │   ├── build.yml             # Wine build CI
    │   ├── nightly.yml           # Nightly build
    │   └── update-wiki.yml       # Wiki generation
    └── scripts/
        ├── generate-wiki.py
        ├── generate-release-notes.py
        ├── announce-discord-release.py
        ├── post-bluesky-thread.py
        ├── validate-issue-version.py
        └── update-issue-version-dropdowns.py
```python

### 2.1 Component responsibilities

| Component | Language | Purpose |
|---|---|---|
| `patches/` | unified diff | Wine source modifications (LGPL — cannot be relicensed) |
| `scripts/` | Bash | Reference implementation of every build/deploy step |
| `patcher-app/` | Swift / SwiftUI | GUI equivalent of the scripts; bundles patched modules + MoltenVK |
| `tests/` | Python | Unit tests for patch logic |
| `.github/` | Python + YAML | CI builds, nightly artifacts, wiki generation, release announcements |

> **Convention:** the patcher app **mirrors the shell scripts step-for-step**. When adding a build/deploy step, implement it in `scripts/` first, then port it to `patcher-app/`.

---

## 3. Development environment setup

### 3.1 Prerequisites

```bash

# 1. Rosetta 2 (required — the patched Wine is x86_64)

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Build toolchain

brew
