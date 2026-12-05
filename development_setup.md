# Endfield_FineWine — Development Documentation

> **Audience:** contributors, maintainers, and engineers building or extending the project.
> **Status:** living document. Generated from the repository README, `docs/`, `patches/`, `scripts/`, and CI workflows.
> **Scope & ethics:** compatibility work only — no anti-cheat bypass, no DRM circumvention, no redistribution of CrossOver, Apple's Game Porting Toolkit, or any game. See [§12](#12-contribution-guidelines).

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Development Environment Setup](#3-development-environment-setup)
4. [Coding Standards & Guidelines](#4-coding-standards--guidelines)
5. [Testing](#5-testing)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Build & Release Process](#7-build--release-process)
8. [Debugging & Troubleshooting](#8-debugging--troubleshooting)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Contribution Guidelines](#10-contribution-guidelines)
11. [Development Tools & Links](#11-development-tools--links)
12. [Appendix A — Environment Variable Reference](#appendix-a--environment-variable-reference)
13. [Appendix B — Glossary](#appendix-b--glossary)

---

## 1. Project Overview

**Endfield_FineWine** runs Windows games — most notably *Arknights: Endfield* — on Apple Silicon macOS. The repository contains **two independent deliverables** that share that goal:

| | **FineWine** (standalone) | **FineWine Patcher** |
|---|---|---|
| What it is | Menu bar app with its own Wine runtime | Patches a copy of your licensed CrossOver |
| Games | Many; tested with *Arknights: Endfield*, *Control Resonant*, *Zenless Zone Zero*, *Genshin Impact*, *Cities: Skylines II* | *Arknights: Endfield* only |
| Needs CrossOver | No | Yes — 26.3 (or the ARM preview), licensed |
| Needs Rosetta 2 | No (x64 runs through FEX) | Yes, for the x64 variant |
| Minimum macOS | 26 | 15 |
| Source | `finewine-app/` + `patches/runtime`, `patches/fex`, … | `patcher-app/` + `patches/x64`, `patches/ARM` |

**Project website:** <https://endfield-finewine.web.app>

### 1.1 What makes the project hard

Three independent layers block *Endfield* on macOS, all of which must be solved:

1. **VMProtect / TenProtect ("tpshell")** protector in `EndfieldBase.dll`.
2. **ACE (Anti-Cheat Expert)** — `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-CORE*.sys`.
3. **Graphics translation** — Unity IL2CPP rendering via D3DMetal / DXMT / MoltenVK.

The two load-bearing discoveries are **Rosetta 2 signal-handling bugs**, fixed in `dlls/ntdll/unix/signal_x86_64.c`:

- Rosetta faults on a multi-byte `0F 1F` NOP → decode length and skip `RIP`.
- Rosetta mis-classifies `mov reg, cr3` as an illegal opcode instead of `#GP` → deliver `EXCEPTION_PRIV_INSTRUCTION` via `is_privileged_instr()`.

Both are general CrossOver-on-Apple-Silicon bugs and are worth reporting upstream (reference: WineHQ bug 45083).

---

## 2. Architecture

### 2.1 Component diagram

```mermaid
flowchart TD
    subgraph Deliverables
        FW["FineWine.app<br/>(menu bar + manager)"]
        FP["FineWine Patcher.app<br/>(SwiftUI)"]
    end

    subgraph Runtimes
        RT["FineWine Runtime<br/>ARM64 Wine + FEX + DXMT + MoltenVK<br/>+ KosmicKrisp + vkd3d-proton + mtld3d"]
        CX["CrossOver_Endfield_Patch.app<br/>(user's CrossOver 26.3, patched)"]
    end

    subgraph Patches
        P1["patches/runtime<br/>(0001…0125+)"]
        P2["patches/fex"]
        P3["patches/dxmt · dxvk · moltenvk<br/>kosmickrisp · vkd3d-proton · mtld3d · gldirect"]
        P4["patches/x64/stage1-macos<br/>patches/x64/stage2-dwproton"]
        P5["patches/ARM"]
    end

    FW --> RT
    FP --> CX
    P1 --> RT
    P2 --> RT
    P3 --> RT
    P4 --> CX
    P5 --> CX
```yaml

### 2.2 Repository layout

```yaml
Endfield_FineWine/
├── finewine-app/              # FineWine standalone (SwiftPM)
│   ├── Sources/FineWineCore/  # PrefixSettings, Runtime, LaunchPlan, GameFixes,
│   │                          # NSISArchive/NSISScript, MacFolderAccess, SteamPlay …
│   ├── Sources/FineWine/      # AppModel, MainWindow, ConfigurationTab, TagViews …
│   ├── Tests/FineWineCoreTests/
│   ├── Resources/*.lproj/     # six localisations
│   └── scripts/build-app.sh
├── patcher-app/               # FineWine Patcher (SwiftPM)
│   ├── Sources/FineWinePatcher/  # PatcherEngine, SetupEngine, ModChain,
│   │                              # D3DMetalRepair, ArmNtdllFix, ArmEmulatorIdentity
│   ├── Tests/FineWinePatcherTests/
│   └── scripts/verify-app-payload.py, check-telemetry-privacy.py
├── patches/                   # every patch, with provenance + licence
│   ├── x64/stage1-macos/      # the two Rosetta fixes (+ win32u, dwmapi, moltenvk glue)
│   ├── x
