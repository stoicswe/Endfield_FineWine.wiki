# Endfield_FineWine — Installation Guide

**Endfield_FineWine** runs **Arknights: Endfield** (and other Windows games) on an **Apple Silicon Mac**. The repository ships two projects that share that goal:

| Component | What it is | When to use |
|---|---|---|
| **FineWine** (standalone) | A menu bar app with its own Wine runtime — no CrossOver, no Rosetta 2 required | Playing many games (Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, …) |
| **FineWine Patcher** | Patches a copy of your **licensed CrossOver 26.3** so Endfield's protection and **ACE anti-cheat** run on macOS | The established way to play **Arknights: Endfield only** |

> [!IMPORTANT]
> This is **not** a `pip` or `conda` package. It is distributed as prebuilt macOS app bundles from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), and as source you build locally with shell scripts. The "installation methods" below reflect that: **(A)** prebuilt download, **(B)** the Patcher for CrossOver, and **(C)** build-from-source.

> [!CAUTION]
> Both are provided as-is. Neither bypasses anti-cheat — they change the Wine environment so the game's own anti-cheat runs uninterrupted. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [System Requirements](#1-system-requirements)
2. [Prerequisites](#2-prerequisites)
3. [Method A — FineWine (standalone, prebuilt)](#method-a--finewine-standalone-prebuilt)
4. [Method B — FineWine Patcher (for CrossOver)](#method-b--finewine-patcher-for-crossover)
5. [Method C — Build from Source](#method-c--build-from-source)
6. [Dependency Installation](#6-dependency-installation)
7. [Platform-Specific Notes](#7-platform-specific-notes)
8. [Post-Installation: Bottle, Game & Launch](#8-post-installation-bottle-game--launch)
9. [Verification](#9-verification)
10. [Troubleshooting](#10-troubleshooting)
11. [Related Documentation](#11-related-documentation)

---

## 1. System Requirements

| | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS (standalone FineWine)** | macOS **26** or newer |
| **macOS (FineWine Patcher)** | macOS **15** (Sequoia) or newer; tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | Required for the x64 CrossOver variant (`softwareupdate --install-rosetta --agree-to-license`). Not needed by standalone FineWine (x64 code runs through FEX). |
| **CrossOver** | **26.3** specifically, **licensed**, for the Patcher. The swapped modules must match the build's Wine 11.0 ABI. |
| **The game** | A licensed copy of Arknights: Endfield, installed via the Gryphline launcher |
| **Disk / time (source builds)** | ~5 GB for the build tree; the build takes ~20–60 min |
| **RAM** | 16 GB minimum (MacBook Air supported with 16 GB+, but throttles under sustained load) |

**Optional but recommended:** Apple's **Game Porting Toolkit 4 (GPTK4)** for best performance (~120 FPS, ~50% less RAM). GPTK4 is evaluation-only software you download yourself; it is **not** bundled or redistributed.

---

## 2. Prerequisites

Install these once, regardless of method (needed for building, and by some helper scripts):

```bash

# 1. Rosetta 2 (needed for the x64 CrossOver variant)

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (Apple Silicon installs to /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Confirm Homebrew is on your PATH and points at `/opt/homebrew`:

```bash
brew --prefix        # should print /opt/homebrew
```bash

---

## Method A — FineWine (standalone, prebuilt)

The simplest path for most users. No CrossOver, no Rosetta 2, no developer tools.

**Step 1 — Download.** Get the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Step 2 — Install to /Applications.**

```bash

# Unzip and move the app bundle into place

unzip ~/Downloads/FineWine.zip -d ~/Downloads/
mv ~/Downloads/FineWine.app /Applications/

# If macOS quarantines the download, clear the quarantine attribute

xattr -drs com.apple.quarantine /Applications/FineWine.app
```sql

**Step 3 — Launch.** Open `FineWine.app`. It lives in the **menu bar**; open its manager window from there.

**Step 4 — Create a prefix and install a game.**

1. Choose **New Prefix**, give it a name, keep **FineWine Defaults** (or pick a profile).
2. Right-click the prefix → **Run Installer…** → select the game's Windows installer.
3. Start a program from the list or the menu bar. **Make Shortcut App** places it in `~/Applications/FineWine` for Finder, Launchpad and the Dock.

> [!NOTE]
> Already have the game in a CrossOver bottle? **Import CrossOver Bottle…** makes a FineWine prefix from a *copy* — the original bottle is not changed. 32-bit Windows programs and installers are supported (32-bit games are not yet tested).

---

## Method B — FineWine Patcher (for CrossOver)

This turns a copy of **CrossOver 26.3** into a patched build that runs Endfield. Your original CrossOver is never modified.

**Step 1 — Install CrossOver 26.3 and Rosetta 2.**

Install a [licensed CrossOver 26.3](https://www.codeweavers.com/crossover), then:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

**Step 2 — Download and open the Patcher.** Get the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.

**Step 3 — Run Automated Setup.**

Choose **Automated Setup…**. It will:

- Create the patched copy at `/Applications/CrossOver_Endfield_Patch.app`.
- Optionally install Apple's GPTK4 / D3DMetal 4 (from a DMG you download yourself).
- Ask for the Gryphline installer, create the bottle in the patched app, and start the installer.

> **Create Patched Copy…** performs only the first of these steps if you prefer to do the rest manually.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle **from the patched app**. CrossOver stamps every launcher with the bundle identifier of the app that created it — a bottle or launcher made in the *stock* app keeps opening the *stock* CrossOver. Delete any launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from `CrossOver_Endfield_Patch.app`.

**Step 4 — Launch the game** from the Gryphline launcher in the **patched** app with **Launch with DirectX 11** (see [§8](#8-post-installation-bottle-game--launch)).

---

## Method C — Build from Source

For people who want to audit the patches, build the Wine runtime themselves, or deploy without the GUI app.

**Step 1 — Clone the repository.**

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

**Step 2 — Build the patched Wine** (deps → fetch source → apply patches → configure → build):

```bash

# One shot (~20–60 min)

./scripts/build-wine.sh all
```bash

Or step by step (useful if a stage needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

**Step 3 — Deploy into a copy of CrossOver** (scripted, recommended):

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**Step 4 — Create the bottle and install the launcher:**

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it (see [§8](#8-post-installation-bottle-game--launch)).

### Manual (auditable) deployment

If you prefer to do the swap by hand:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then ad-hoc sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc and verify BEFORE first launch

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

---

## 6. Dependency Installation

Standalone FineWine and the prebuilt Patcher bundle everything they need. **Dependencies are only required when building from source** (Method C). The `deps` step installs them automatically, but you can install them manually:

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config flex git make

# Runtime libraries (used by some build paths)

brew install freetype gnutls molten-vk sdl2
```bash

> [!WARNING]
> **The #1 build failure is `bison`.** Homebrew's `bison` (≥ 3.0) must be **ahead of macOS's system bison (2.3)** on PATH, or `configure` fails with "Your bison version is too old" — often *after* a long build. Verify:
>
> ```bash
> which bison    # must NOT be /usr/bin/bison
> brew --prefix bison
> ```

The build is intentionally **minimal** (64-bit-only, no bundled fonts/TLS/graphics libs) — it swaps only 3 core modules into CrossOver, which already provides everything else. No `cx-llvm` / `win32on64` custom compiler is needed because Endfield is 64-bit only.

---

## 7. Platform-Specific Notes

### macOS (Apple Silicon) — the only supported platform

- **Apple Silicon only.** Intel Macs are not supported.
- **Standalone FineWine** requires **macOS 26+** and does **not** need Rosetta 2 (x64 code runs through FEX).
- **FineWine Patcher** requires **macOS 15+** and **Rosetta 2** for the x64 CrossOver variant.
- **MacBook Air** is supported (16 GB+ recommended) but has no fan and throttles under sustained load (~90 °C, frame rates that drop after several minutes). A cooling pad or hard, flat surface helps.

### Windows — not supported

Endfield_FineWine is a macOS compatibility layer. On Windows, install the game natively via the Gryphline launcher; no compatibility tooling is required.

### Linux — not supported (upstream reference only)

The project's Wine patches are **ported from Linux's dw-proton**, but this repository targets macOS. Linux users should use **dw-proton / GE-Proton** directly. The two novel Rosetta 2 signal-handling fixes are macOS-specific and do not apply to Linux.

---

## 8. Post-Installation: Bottle, Game & Launch

**Step 1 — Create the bottle with
