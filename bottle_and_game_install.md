# Installation Guide — Endfield_FineWine

This guide covers every supported way to install **Endfield_FineWine**, the project that runs **Arknights: Endfield** (and other Windows games) on Apple Silicon Macs.

The repository contains two independent projects with different installation paths:

| | **FineWine** (standalone) | **FineWine Patcher** |
|---|---|---|
| What it is | A menu bar app with its own Wine runtime | Patches a copy of a CrossOver you own |
| Needs CrossOver | No | Yes — **26.3**, licensed |
| Needs Rosetta 2 | No (x64 runs through FEX) | Yes (x64 variant) |
| Minimum macOS | 26 | 15 |
| State | Beta | The established way to play Endfield |
| Detailed readme | [`finewine-app/README.md`](finewine-app/README.md) | [`patcher-app/README.md`](patcher-app/README.md) |

> [!IMPORTANT]
> **There is no `pip`, `conda`, `npm`, or Docker package.** Endfield_FineWine is a macOS application plus a set of shell build/deploy scripts. "Installation" means either downloading a prebuilt `.app` from Releases or building the patched Wine from source. Docker is **not applicable** — the project needs a real macOS GUI session, Metal GPU access, Rosetta 2, and a licensed CrossOver install.

---

## Table of Contents

1. [Platform Support](#1-platform-support)
2. [System Requirements](#2-system-requirements)
3. [Prerequisites and Dependency Installation](#3-prerequisites-and-dependency-installation)
4. [Choosing an Installation Method](#4-choosing-an-installation-method)
5. [Method A — FineWine Standalone (prebuilt release)](#5-method-a--finewine-standalone-prebuilt-release)
6. [Method B — FineWine Patcher (prebuilt release, GUI)](#6-method-b--finewine-patcher-prebuilt-release-gui)
7. [Method C — Build the Patched Wine from Source (scripted)](#7-method-c--build-the-patched-wine-from-source-scripted)
8. [Method D — Manual, Auditable Deployment](#8-method-d--manual-auditable-deployment)
9. [Method E — Steam Integration via NotProton](#9-method-e--steam-integration-via-notproton)
10. [Installing the Game](#10-installing-the-game)
11. [Verification Steps](#11-verification-steps)
12. [Optional: GPTK4 / D3DMetal 4](#12-optional-gptk4--d3dmetal-4)
13. [Troubleshooting](#13-troubleshooting)
14. [Updating and Uninstalling](#14-updating-and-uninstalling)
15. [Related Documentation](#15-related-documentation)

---

## 1. Platform Support

| Platform | Supported | Notes |
|---|---|---|
| **macOS on Apple Silicon** (M1–M5) | ✅ Yes | The only supported platform |
| macOS on Intel | ❌ No | CrossOver 27 drops Intel; the patched modules are arm64/x86_64-under-Rosetta only |
| Windows | ❌ No | The project *is* the Windows compatibility layer |
| Linux | ❌ No | Use [dw-proton](https://dawn.wine/) instead — the patches in this repo are ported *from* it |

**Why macOS only:** the fixes are specific to Apple's Rosetta 2 signal handling, CrossOver's `winemac.drv`, D3DMetal/DXMT on Metal, and macOS code signing. None of that exists on other platforms.

---

## 2. System Requirements

### 2.1 Hardware

| Component | Minimum | Recommended |
|---|---|---|
| Chip | Apple M1 | M3 Pro / M4 Pro or better |
| Memory | 16 GB (playable, memory-limited) | 24 GB+ |
| Cooling | **Actively cooled Mac required** | MacBook Pro, Mac Studio, Mac mini |
| Free disk | ~5 GB (build tree) + ~40 GB (game) | 60 GB+ |

> [!WARNING]
> **MacBook Air is not recommended.** It has no active cooling; sustained CPU translation pushes the chip to ~90 °C and it thermal-throttles into heavy stuttering and freezes.

### 2.2 Software

| Requirement | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| macOS | **26 or newer** | **15 (Sequoia) or newer** (tested on 26.5 and 27.0) |
| Rosetta 2 | Not required | **Required** |
| CrossOver | Not required | **26.3 specifically**, licensed |
| Xcode Command Line Tools | Only to build from source | Only to build from source |
| Homebrew | Only to build from source | Only to build from source |
| Licensed Arknights: Endfield | Required | Required |

> [!NOTE]
> **CrossOver must be 26.3.** The swapped Wine modules must match the build's Wine 11.0 ABI. Other versions are rejected by the swap script.

### 2.3 Performance expectations

| Mac | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| M3 (base, 8-core), 24 GB | Custom, capped 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1–M4 (16 GB) | Medium/Low, DXMT + TAAU | ~45–60 FPS |

See [`docs/performance.md`](docs/performance.md) and [`docs/14-performance-on-16gb-macs.md`](docs/14-performance-on-16gb-macs.md) for tuning.

---

## 3. Prerequisites and Dependency Installation

### 3.1 Rosetta 2 (FineWine Patcher only)

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Verify:

```bash
/usr/bin/pgrep -q oahd && echo "Rosetta 2 installed"
```bash

### 3.2 Xcode Command Line Tools (source builds only)

```bash
xcode-select --install
```bash

Verify:

```bash
xcode-select -p

# /Library/Developer/CommandLineTools

```bash

### 3.3 Homebrew (source builds only)

Install from [brew.sh](https://brew.sh) if not already present:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Confirm it is the Apple Silicon prefix:

```bash
brew --prefix

# /opt/homebrew

```python

### 3.4 Build dependencies (source builds only)

```bash
brew install bison mingw-w64 meson pkg-config
```python

> [!IMPORTANT]
> **`bison` must be ≥ 3.0 and ahead of the system bison (2.3) on `PATH`.** Otherwise `configure` fails — often *after* a long build. Verify:
> ```bash
> which bison
> # must NOT be /usr/bin/bison
> bison --version | head -1
> ```

The build script's `deps` step installs these for you:

```bash
./scripts/build-wine.sh deps
```bash

### 3.5 CrossOver 26.3 (FineWine Patcher only)

1. Purchase and install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover).
2. Launch it once and confirm it starts, then quit it.
3. Verify the version:

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# 26.3

```bash

### 3.6 The game

A **licensed** copy of Arknights: Endfield, installed through the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com). The repository does not contain or redistribute the game, CrossOver, or Apple's Game Porting Toolkit.

---

## 4. Choosing an Installation Method

```text
Do you already own CrossOver 26.3?
├── No  → Method A (FineWine standalone, prebuilt)
└── Yes
     ├── Want the GUI, one click?      → Method B (FineWine Patcher, prebuilt)
     ├── Want to build it yourself?    → Method C (scripted source build)
     ├── Want to audit every step?     → Method D (manual deployment)
     └── Want it inside Steam?         → Method E (NotProton), after B/C/D
```text

| Method | Time | Needs dev tools | Needs CrossOver | Best for |
|---|---|---|---|---|
| **A** — FineWine standalone | ~5 min | No | No | Trying the game without buying CrossOver |
| **B** — FineWine Patcher (GUI) | ~15 min | No | Yes | Most users; the established path |
| **C** — Scripted source build | 20–60 min | Yes | Yes | Developers, contributors |
| **D** — Manual deployment | 30–60 min | Yes | Yes | Auditing / understanding the swap |
| **E** — NotProton / Steam | +10 min | No | Yes | Launching from a Steam library |

---

## 5. Method A — FineWine Standalone (prebuilt release)

FineWine is a menu bar app with its own Wine runtime. It needs **no CrossOver and no Rosetta 2**.

### Step 1 — Download

Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Step 2 — Install the app

```bash
unzip ~/Downloads/FineWine-*.zip -d ~/Downloads
mv ~/Downloads/FineWine.app /Applications/
xattr -drs com.apple.quarantine /Applications/FineWine.app
```bash

### Step 3 — Launch

```bash
open /Applications/FineWine.app
```bash

FineWine lives in the menu bar; open its manager window from there.

### Step 4 — Create a prefix

1. Choose **New Prefix**.
2. Pick a profile — **Standard**, or **Arknights: Endfield**.
3. Give it a name and choose a drive (This Mac, or an external APFS/HFS+ drive).

### Step 5 — Install the game

1. Right-click the prefix → **Run Installer…**
2. Select the game's Windows installer (`GRYPHLINK_*.exe`).
3. Installed programs appear in the prefix's list.

### Step 6 — Launch and pin

Start a program from the list or the menu bar. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock.

> [!TIP]
> Already have the game in a CrossOver bottle? Use **Import CrossOver Bottle…** to make a FineWine prefix from a *copy* of it. The bottle itself is not modified.

> [!NOTE]
> 32-bit Windows programs run too (installers and ordinary programs have been tested; 32-bit games have not). See [`finewine-app/README.md`](finewine-app/README.md).

---

## 6. Method B — FineWine Patcher (prebuilt release, GUI)

The recommended path for playing Endfield.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

### Step 1 — Install prerequisites

- CrossOver 26.3 (
