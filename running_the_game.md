# Running Arknights: Endfield on Apple Silicon Mac

*(Getting Started)*  

Endfield (Arknights: Endfield) is now available on Apple Silicon macOS via a **custom‑patched CrossOver Wine**. This document walks you through building the patched Wine, deploying it into CrossOver, creating the game bottle, and launching the title so it reaches the login screen and plays smoothly.

---

## Table of Contents

1. [Overview](#overview)  
2. [Prerequisites](#prerequisites)  
3. [Building the Patcher (Patched CrossOver Wine)](#building-the-patcher-x-patched-crossover-wine)  
  - 3.1 Clone the repository  
  - 3.2 Dependencies  
  - 3.3 Build steps  
  - 3.4 Manual alternative  
4. [Deploying the Patch into CrossOver](#deploying-the-patch-into-crossover)  
  - 4.1 Scripted method (`swap-into-crossover.sh`)  
  - 4.2 Manual method  
  - 4.3 Bundle identifier change  
5. [Creating the Game Bottle](#creating-the-game-bottle)  
6. [Running the Game](#running-the-game)  
  - 6.1 Via Gryphline launcher (recommended)  
  - 6.2 Direct `wine` invocation  
7. [Graphics & Rendering Configuration](#graphics-and-rendering-configuration)  
8. [Troubleshooting](#troubleshooting)  
9. [Performance & Tuning](#performance--tuning)  
10. [Further Documentation](#further-documentation)  

---

## 1. Overview

Endfield was rated **“Installs, Will Not Run”** because it was blocked before reaching the game by three layers:

| Layer | What it is |
|---|---|
| 1. **VMProtect / TenProtect (“tpshell”)** | `EndfieldBase.dll` (anti‑tamper) |
| 2. **ACE Anti‑Cheat Expert** | Kernel driver `ACE-BASE.sys`, user‑mode components |
| 3. **Graphics translation pipeline** | Unity IL2CPP → D3D11→Metal via DXMT / D3DMetal |

This project supplies **only cosmetic model‑import tooling** (3DMigoto/EFMI) plus **two novel Rosetta 2 fixes**, **dw‑proton ACE patches**, and surgical module swaps into CrossOver’s Wine. It does **not** bypass anti‑cheat; it lets ACE run uninterrupted while giving Endfield native rendering on Apple Silicon.

> ⚠️ **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app. CrossOver stamps every program stub with its bundle identifier, so a bottle created in the stock app keeps opening the stock app. Delete launchers in `~/Applications/CrossOver/…` and recreate them from the patched copy.

---

## 2. Prerequisites

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M‑series); Intel not supported | Tested on M4 Pro (24 GB), M3 (8‑core, 24 GB) |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 | Rosetta 2 required |
| **CrossOver** | **26.3** (licensed from [CodeWeavers](https://www.codeweavers.com/crossover)) | Source tarball: `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz` |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) | |
| **Disk / time** | ~5 GB for build tree; build ~10 min on a 10‑core M4 (longer on fewer cores: 1.5–2.5 h cold CI runner) | |
| **Optional (highly recommended)** | **Apple’s GPTK4 / D3DMetal 4** | Upgrades the separate D3DMetal backend; needs macOS 27 beta and Metal 4 SDK |

---

## 3. Building the Patcher (Patched CrossOver Wine)

### 3.1 Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 3.2 Dependencies

```bash

# Homebrew tools

brew install bison mingw-w64 meson pkg-config flex gnutls freetype sdl2

# CrossOver source (bundled clang/LLVM no longer available – see §04)

source "https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz"
```yaml

> **Note:** The DIY FOSS
