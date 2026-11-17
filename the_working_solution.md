# The Working Solution

## *How It Works* – Endfield_FineWine

> **Status:** ✅ Working (2026‑09‑23) – Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3/macOS 26.5, and a base M4 with 16 GB (playable, memory‑limited).  

This page documents the **“how it works”** behind bringing **Arknights: Endfield** to a near‑native macOS gaming experience on Apple Silicon. It explains why the game previously failed (“Installs, Will Not Run”), what patches were built, how they are deployed, and how to tune it for optimal performance.

---

## Table of Contents

1. [Overview](#overview)  
2. [Why This Is Needed](#why-this-is-needed)  
3. [Quick Start](#quick-start)  
  - 3.1. Using the Patcher App  
  - 3.2. Manual Build & Installation  
4. [Hardware Specs & Real‑World Performance](#hardware-specs--real-world-performance)  
5. [Technical Architecture (Under the Hood)](#technical-architecture-under-the-hood)  
  - 5.1. Two Novel Rosetta 2 Signal‑Handling Fixes  
  - 5.2. dw‑Proton Anti‑Cheat Port  
  - 5.3. Surgical Module Swap & Dynamic Linking  
  - 5.4. Graphics Translation Mechanics  
6. [Building the Patched Wine](#building-the-patched-wine)  
7. [Deploying into CrossOver](#deploying-into-crossover)  
8. [Creating the Bottle & Installing the Game](#creating-the-bottle--installing-the-game)  
9. [Running the Game](#running-the-game)  
10. [Graphics Settings & Performance](#graphics-settings--performance)  
11. [Troubleshooting Common Issues](#troubleshooting-common-issues)  
12. [Performance Measurements](#performance-measurements)  
13. [Future Work & Next Steps](#future-work--next-steps)  

---

## 1. Overview

**Endfield_FineWine** provides a working setup for **Arknights: Endfield** (Unity IL2CPP, 64‑bit PE32+) on **Apple Silicon macOS** using **CrossOver Wine**. It brings Endfield past three layers that had blocked it before:

| Layer | What it was |
|---|---|
| **VMProtect / TenProtect “tpshell” protector** (`EndfieldBase.dll`) | Obfuscated anti‑tamper that triggers execute faults. |
| **ACE Anti‑Cheat Expert** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) | Kernel driver + user‑mode detection. |
| **Graphics translation pipeline** (Unity IL2CPP → D3D11 → Metal) | Unity’s native engine rendered via D3DMetal/DXMT/Vulkan. |

The solution combines **two new Rosetta 2 bugs**, a **port of Linux dw‑proton ACE patches**, surgical module swaps, and careful graphics‑backend selection. It does **not** bypass any anti‑cheat; it simply lets Endfield’s own ACE services run uninterrupted while giving you a near‑native macOS gaming experience.

---

## 2. Why This Is Needed

CodeWeavers rated Endfield **“Installs, Will Not Run”** and community consensus was that CrossOver + Endfield was impossible on macOS. After extensive research (see *project‑information/*, *subsystem research*, and issue #43):

- On stock CrossOver 26.x, Endfield fails at **`EndfieldBase.dll`** inside its VMProtect/TenProtect shell (`0x6CD268` execute‑fault loop → stack overflow) **before** ACE even loads.
- Even when ACE starts, it aborts during `DriverEntry` with `KeBugCheckEx 0x65636157` (“Wace”) or missing exports.
- The Linux dw‑proton fix (GE‑issue #433) solves the problem on Linux but **does not translate** to macOS/CrossOver’s x86_64‑under‑Rosetta tree.

Hence, a fresh patcher (latest release on GitHub) was built, swapped into a copy of CrossOver, and configured to make Endfield playable.

> ⚠️ **Risks:** Running the game in an unsupported configuration may violate its Terms of Service. You take responsibility for those risks (see [LICENSE](patches/README.md)).

---

## 3. Quick Start

### 3.1. Using the Patcher App

1. Download the **latest release patcher** from the releases page: <https://github.com/stoicswe/Endfield_FineWine/releases>.
2. Open **PatcherApp** (`/Applications/Patcher.app`).  
  - *Create Patched Copy…* → produces patched CrossOver.  
  - *Automated Setup…* → creates patched copy, optionally installs Apple’s GPTK4/D3DMetal, downloads Gryphline installer, creates the bottle, and starts the installer.  
3. Once installed, start **Endfield.exe** from the **Gryphline launcher** and select **“Launch with DirectX 11”** (dropdown next to Start).

> **Important:** Fresh installs require order: **patch CrossOver first**, then create the bottle and install the Gryphline launcher from the patched app. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it – delete old stubs under `~/Applications/CrossOver/…` and recreate from `CrossOver_Endfield_Patch.app`.

### 3.2. Manual Build & Installation

#### Dependencies

| Item | Requirement |
|------|-------------|
| **Mac** | Apple Silicon (M‑series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed, from codeweavers.com) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · brew.sh |
| **Disk / time** | ~5 GB for build tree; build ~10 min on a 10‑core M4 (longer on fewer cores) |

#### Step‑by‑step (local)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Build the patched Wine

./scripts/build-wine.sh all          # deps → fetch → apply patches → configure → build

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # copies /Applications/CrossOver.app into staging folder,

# swaps in patched modules (+ GPTK4 if needed),

# re-seals the bundle, verifies, moves to /Applications/CrossOver_Endfield_Patch.app

# 3. Create the "Arknights Endfield" bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh           # …then install the Gryphline launcher into it

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app
```text

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: [docs/installation.md](installation.md).

---

## 4. Hardware Specs & Real‑World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12‑core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM. ⚠️ **MacBook Air is OFF‑LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

> [!IMPORTANT] **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!IMPORTANT] **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource‑parameter bug causing a black screen. Use **TAAU** or **AMD FSR3** with that build. With the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), Endfield can use DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that fix.

See **[docs/performance.md](performance.md)** for full breakdown: per‑chip FPS targets, thermal behaviour, swap pressure, optimisation tips.

---

## 5. Technical Architecture (Under the Hood)

Curious about how this works without cluttering up the setup guide? Read **[docs/technical.md](technical.md)** for the deep dive.

### 5.1. Two Novel Rosetta 2 Bug Fixes

Both reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine’s x86_64 Unix signal handler).

| Bug | Description | Fix |
|---|---|---|
| **Bug 1** | VMProtect emits multi‑byte `0F 1F` NOPs (e.g., `0F 1F C1 = nop ecx`). Under Rosetta 2 some forms raise an illegal‑instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine’s SEH exception handling → infinite recursive fault loop. | When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (modrm, SIB, displacement) and increment `RIP` past the instruction. |
| **Bug 2** | ACE kernel driver reads `mov rbx, cr
