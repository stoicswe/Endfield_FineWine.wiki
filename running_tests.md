# Endfield_FineWine — Development Documentation

This document covers the development lifecycle of **Endfield_FineWine**, a project that produces a custom-patched CrossOver Wine build enabling *Arknights: Endfield* to run on Apple Silicon macOS.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Coding Standards and Guidelines](#4-coding-standards-and-guidelines)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Contribution Guidelines](#7-contribution-guidelines)
8. [Debugging and Troubleshooting](#8-debugging-and-troubleshooting)
9. [Build and Release Processes](#9-build-and-release-processes)
10. [Code Review Procedures](#10-code-review-procedures)
11. [Development Tools and Resources](#11-development-tools-and-resources)

---

## 1. Overview

**Endfield_FineWine** adapts [CrossOver Wine](https://www.codeweavers.com/crossover) so that *Arknights: Endfield* (Gryphline / Tencent) can run on Apple Silicon Macs. The project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — users supply their own licensed copies of each.

The compatibility work is delivered as:

- **Wine patches** (`patches/`) — the technical core, including two novel Rosetta 2 CPU bug fixes, a port of the Linux **dw-proton** anti-cheat patches, and module-swap support.
- **Build/deploy scripts** (`scripts/`) — build, swap, bottle creation, launch, and failure-capture tooling.
- **Patcher application** (`patcher-app/`) — a SwiftUI GUI (`FineWine Patcher.app`) that automates the whole flow.
- **Documentation** (`docs/`, `project-information/`, `mod-injection/`) — user guides, engineering deep-dives, research archives.

### 1.1 Current Status

> ✅ **Working** as of 2026-09-23 on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and a base M4 with 16 GB (playable, memory-limited).

The failure chain was resolved in stages:

1. **Stage 1** — VMProtect/TenProtect protector fault in `EndfieldBase.dll` (Rosetta 2 rejects multi-byte `0F 1F` NOPs; mis-classifies privileged `mov cr3` as illegal).
2. **Stage 2** — dw-proton ACE anti-cheat port (int3 dispatcher spoof, `ntoskrnl.exe` backports, `NtDelayExecution` QPC timing).
3. **Stage 3** — ACE-CORE regression fix (late-2026 `ACE-CORE*.sys` driver requiring kernel return-address bits and an `lsass.exe` stub).

---

## 2. Development Environment Setup

### 2.1 Hardware Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel **not** supported |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

### 2.2 Getting the Source

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```python

### 2.3 Building the Patched Wine

The canonical build entry point renders a live terminal dashboard (step checklist, progress bars, scrolling log tail; full logs land in `build/*.log`). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it.

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app
```bash

Step-by-step build stages:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

Key build facts:

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain**
