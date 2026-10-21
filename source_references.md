# Source References

> **Purpose** – This page documents where to find the technical details, source code, and reference material needed to understand, build, and deploy the Endfield_FineWine patches that enable **Arknights: Endfield** to run on Apple Silicon macOS under a custom‑patched CrossOver Wine.  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Key Documentation & Links](#key-documentation--links)  
3. [How to Locate and Use References](#how-to-locate-and-use-references)  
4. [Building the Patched Wine](#building-the-patched-wine)  
5. [Swapping the Patched Wine into CrossOver](#swapping-the-patched-wine-into-crossover)  
6. [Code Signing, SIP, and Bundle Integrity](#code-signing-sip-and-bundle-integrity)  
7. [Troubleshooting Common Issues](#troubleshooting-common-issues)  
8. [Contributing & Updating References](#contributing--updating-references)  
9. [Full Reference List](#full-reference-list)  

---  

## Overview

The Endfield_FineWine project is a **compatibility layer** that patches CrossOver’s Wine implementation so that the game can pass the **ACE (Anti‑Cheat Expert)** anti‑cheat and render through Apple’s **D3DMetal** graphics stack.  

The references below are the **source of truth** for every piece of the puzzle:

- **Patch source** – the actual Wine patches that make the game launch.  
- **Build scripts** – how to compile a minimal, x86_64‑only Wine that can be swapped into CrossOver.  
- **CrossOver architecture** – how the bundle is structured, where the patched modules live, and how to re‑sign the app.  
- **SIP & code‑signing** – the exact steps required to keep a patched CrossOver app functional on macOS 15 (Sequoia) and later.  

All of the material is organized so that a newcomer can follow a **step‑by‑step** workflow without having to hunt through multiple repositories or wikis.  

---  

## Key Documentation & Links

| Category | Link | What you’ll find |
|----------|------|------------------|
| **Project Overview** | <https://github.com/stoicswe/Endfield_FineWine#readme> | High‑level description, goals, and scope. |
| **Patch Inventory** | <https://github.com/stoicswe/Endfield_FineWine/tree/main/patches> | Detailed list of every patch, file location, and purpose (e.g., `0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch`). |
| **Build & Swap Scripts** | <https://github.com/stoicswe/Endfield_FineWine/tree/main/scripts> | `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`, `launch-endfield.sh`, and the `01-capture-failure.sh` helper. |
| **CrossOver Architecture** | <https://github.com/stoicswe/Endfield_FineWine/tree/main/docs/03-crossover-wine-architecture.md> | Bundle layout, `win32on64` vs native arm64, D3DMetal/DXMT/DXVK back‑ends, and the `cxbottle.conf` keys. |
| **Code Signing & SIP** | <https://github.com/stoicswe/Endfield_FineWine/tree/main/docs/05-swapping-into-crossover.md> | Exact `codesign` commands, `xattr` removal, and the ad‑hoc signing workflow. |
| **Troubleshooting** | <https://github.com/stoicswe/Endfield_FineWine/tree/main/docs/troubleshooting.md> | Common failure modes, log‑capture commands, and quick fixes. |
| **Milestones & Experiments** | <https://github.com/stoicswe/Endfield_FineWine/tree/main/docs/09-implementation-roadmap.md> | Ordered list of de‑risking experiments (stage 1, stage 2, etc.). |
| **Community & Support** | <https://discord.com/invite/endfield-finewine> | Discord channel for real‑time help, issue triage, and patch discussion. |
| **Reference List** | <https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/references.md> | Consolidated list of all external links, bug reports, and upstream sources. |

---  

## How to Locate and Use References

1. **Search the repository** – All documentation lives in the `docs/` directory. Use `git grep` or your IDE’s search to find a specific term (e.g., `cxbottle.conf`).  
2. **Read the “Milestone” pages** – The roadmap (`09-implementation-roadmap.md`) tells you which reference documents are relevant for each stage (e.g., stage 1 needs the protector‑fault analysis).  
3. **Follow the “Docs” hierarchy** – The `docs/` folder is ordered so that each page builds on the previous one. Start with **01‑ace-anticheat-and-endfield.md**, then move to **02‑dwproton-ace-patches.md**, **03‑crossover-wine-architecture.md**, **04‑building-crossover-wine.md**, and finally **05‑swapping-into-crossover.md**.  
4. **Use the scripts** – The `scripts/` directory contains ready‑to‑run Bash helpers. Run them with `--help` to see usage examples.  
5. **Check the “Full Reference List”** – The `references.md` file contains a curated list of external links (WineHQ bugs, dw‑proton commits, Apple docs, etc.) with short descriptions.  

> **Tip:** When you need a concrete command, copy the snippet from the relevant script or documentation page and adapt it to your environment.  

---  

## Building the Patched Wine

### 1. Prerequisites

```bash

# macOS (Apple Silicon) – install Homebrew if you don’t have it

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Core toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries (required by the Wine build)

brew install freetype gnutls molten-vk sdl2
```bash

> **Note:** `bison` must be **≥ 3.0** and must be the first `bison` on your `$PATH`. Verify with `which bison` – it should point to `/opt/homebrew/bin/bison` (or similar) rather than `/usr/bin/bison`.  

### 2. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 3. Build the patched Wine (x86_64 under Rosetta)

```bash

# The script forces an x86_64 build (the only architecture where the int3 hack compiles)

./scripts/build-wine.sh all
```bash

The script performs the following steps (see `scripts/build-wine.sh` for details):

1. Installs missing Homebrew dependencies (`bison`, `mingw-w64`, `meson`, …).  
2. Downloads the CrossOver 26.3 source tarball (the version that matches the installed CrossOver).  
3. Configures the build with `--enable-win64` (64‑bit only) and disables everything that isn’t needed for Endfield (e.g., `dxvk`, `vkd3d`).  
4. Compiles the **standard** clang/LLVM toolchain (no `cx-llvm` bottle needed).  
5. Produces `wine64` and `wine32on64` binaries in `build/wine64/` and `build/wine32on64/`.  

### 4. Verify the build

```bash

# Verify the binary is 64‑bit and runs under Rosetta

file build/wine64/bin/wine64

# Expected output: Mach-O 64-bit executable x86_64

```bash

If the build fails because `bison` is too old, reinstall the correct version:

```bash
brew uninstall bison
brew install bison@3.8   # or the latest 3.x version
export PATH="/opt/homebrew/opt/bison@3.8/bin:$PATH"
```bash

---  

## Swapping the Patched Wine into CrossOver

### 1. Prepare a copy of the CrossOver app

```bash

# Make a safe copy that you can re‑sign later

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
```bash

### 2. Deploy the patched modules

```bash

# Run the script that does the module swap, re‑signs, and removes quarantine attributes

./scripts/swap-into-crossover.sh
```bash

What the script does (see `swap-into-crossover.sh` for the exact command line):

| Step | Action |
|------|--------|
| **Copy** | `cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app` |
| **Swap modules** | Copies the three patched files (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into `…/SharedSupport/CrossOver/lib/wine/` and backs up the originals as `*.cxorig`. |
| **Patch bundle identifier** | Alters `CFBundleIdentifier` to `com.codeweavers.CrossOvEF` so bottle launchers always use the patched app. |
| **Patch launchers** | Modifies the `Menu Helper.cpbz2` and `Bottle Helper.cpbz2` archives so that any bottle‑created launcher points to the patched app. |
| **Re‑sign** | `codesign --force --sign - CrossOver_Endfield_Patch.app` (ad‑hoc signature). |
| **Remove quarantine** | `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` (prevents macOS from blocking the app). |

> **Important:** The script only touches files inside the **patched** bundle. It never modifies the original `CrossOver.app`.  

### 3. Verify the swap

```bash

# Check that the patched modules are in place

ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/ | grep -E 'ntdll|kernel32|ntoskrnl'

# Should show the three patched files (different sizes/permissions than the originals)

# Verify the bundle is still signed

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

If verification fails, re‑run the script; it will re‑apply the signature and quarantine removal.  

### 4. Launch the game

```bash
open /Applications/CrossOver_Endfield_Patch.app   # launches the patched CrossOver

# or, from the command line:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg   # optional, to verify the bottle
```bash

The game should now start, pass ACE, and render through D3DMetal.  

---  

## Code Signing, SIP, and Bundle Integrity

### Why signing matters

- macOS **Gatekeeper** and **System Integrity Protection (SIP)** block executables that lack a valid code signature or that have been tampered with after being notarized.  
- The patched CrossOver bundle contains **proprietary PE files** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) that are **not signed by Apple**. Stripping the bundle’s signature (as CXPatcher does) is safe **only if you re‑sign the outer bundle** with an ad‑hoc signature.  

### 5‑step signing workflow (verified on macOS 15 / M4)

```bash

# 1️⃣  Make a clean copy (never edit the original)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣  Remove quarantine & Finder‑info attributes (they block SIP checks)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  /Applications/CrossOver_Endfield_Patch.app

# 3️⃣  Re‑sign the outer bundle (ad‑hoc signature)

codesign --force --deep --sign - --preserve-metadata=entitlements \
    /Applications/CrossOver_Endfield_Patch.app

# 4️⃣  Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# You should see: "Authority= ad-hoc signature" and the bundle should be "valid"

# 5️⃣  (Optional) Check that the bundle is not quarantined any more

spctl -a -vv /Applications/CrossOver_Endfield_Patch.app   # should say "accepted"
```text

#### Why the ad‑hoc signature works

- The **inner binaries** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are **not** signed by Apple, but they are loaded by the **system‑provided loader** (`wine64`) which already has the necessary entitlements (`com.apple.security.cs.disable-library-validation`).  
- The **outer bundle** carries the ad‑hoc signature, satisfying SIP’s requirement that *the executable itself* be signed.  

### Common signing pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| “CrossOver_Endfield_Patch is damaged and can’t be opened” | The bundle still has a `com.apple.quarantine` xattr or the outer signature is missing. | Re‑run the script, then `xattr -drs com.apple.quarantine …` and re‑sign. |
| “Operation not permitted” when signing | The bundle was launched after being created (macOS adds a `com.apple.macl` xattr). | Delete the bundle, recreate it with the script, or run `xattr -cr …` before signing. |
| “Library not loaded: @rpath/libgnutls.30.dylib” | `ntdll.so` missing the `@loader_path/../../../lib64` rpath. | The swap script adds this rpath automatically; if you edited the bundle manually, re‑run the script or add the rpath manually: `install_name_tool -add_rpath "@loader_path/../../../lib64" …/ntdll.so`. |

---  

## Troubleshooting Common Issues

| Symptom | Likely cause | Quick fix |
|---------|--------------|-----------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Bundle still has a quarantine xattr or the outer signature is broken. | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then re‑sign with `codesign --force --sign - …`. |
| **Game crashes immediately after launch** | The bottle’s `CX_GRAPHICS_BACKEND` is set to `d3dmetal` but the game expects `dxmt`. | Edit `cxbottle.conf` (or use the GUI) to set `CX_GRAPHICS_BACKEND=dxmt` and restart CrossOver. |
| **White/blank screen** | Game defaulted to DirectX 12; DX12 fails under CrossOver 26.x. | Launch with `-force-d3d11` (e.g., `./scripts/launch-endfield.sh`) or select “Launch with DirectX 11” in the Gryphline launcher. |
| **Error 1114 – “missing or corrupt”** | You overwrote CrossOver’s `d3d11.dll`/`d3d12.dll`/`dxgi.dll` with the Apple‑provided D3DMetal copies. | Restore the original files from a fresh CrossOver install (`/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/...`) and **do not** replace them with the Apple‑provided DLLs. |
| **Launcher window closes instantly** | The Gryphline launcher’s Chromium renderer crashes under Wine (QtWebEngine issue). | Use the direct‑wine launch path: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` (see installation.md §5). |
| **“Failed to inject d3d11.dll”** | The launcher cannot find the DLL because the bottle path is wrong or the DLL is not in the expected location. | Verify the bottle name in `cxbottle.conf` and ensure the `d3d11.dll` from the patched Wine is present in `…/lib64/apple_gptk/wine/x86_64-windows/`. |
| **Kernel‑driver “driver error 13”** | ACE cannot find its kernel driver (`ACE-BASE.sys`). | Ensure the `ntoskrnl.exe` em‑backports are correctly swapped and that `lsass.exe` (the stub process) is running (see `014-ace-core-regression.md`). |

---  

## Contributing & Updating References

- **Adding a new reference** – Open a PR that adds a new entry to `docs/references.md`. Include:  

  - A short description (what the link points to).  
  - The exact URL.  
  - A confidence tag (`[confidence: high]`).  

- **Updating a reference** – If a link becomes stale, edit the entry in `references.md` and add a note about the change.  

- **Submitting patches** – All Wine patches live in `patches/`. Follow the commit message convention used by dw‑proton (e.g., `0001-em-backports-…`).  

- **Documentation updates** – If you discover a new reference or a clearer way to explain a step, edit the corresponding `docs/*.md` file and update `references.md`.  

---  

## Full Reference List

| # | Source | URL | Confidence |
|---|--------|-----|------------|
| 1 | Endfield_FineWine README | <https://github.com/stoicswe/Endfield_FineWine#readme> | high |
| 2 | Patch inventory (patches/ folder) | <https://github.com/stoicswe/Endfield_FineWine/tree/main/patches> | high |
| 3 | Build & swap scripts | <https://github.com/stoicswe/Endfield_FineWine/tree/main/scripts> | high |
| 4 | CrossOver architecture docs | <https://github.com/stoicswe/Endfield_FineWine/tree/main/docs/03-crossover-wine-architecture.md> | high |
| 5 | Code signing & SIP guide | <https://github.com/stoicswe/Endfield_FineWine/tree/main/docs/05-swapping-into-crossover.md> | high |
| 6 | Troubleshooting guide | <https://github.com/stoicswe/Endfield_FineWine/tree/main/docs/troubleshooting.md> | high |
| 7 | Milestone roadmap | <https://github.com/stoicswe/Endfield_FineWine/tree/main/docs/09-implementation-roadmap.md> | high |
| 7 | Discord community | <https://discord.com/invite/endfield-finewine> | medium |
| 8 | WineHQ bug 59411 (D3D11 load order) | <https://bugs.winehq.org/show_bug.cgi?id=59411> | medium |
| 9 | dw‑proton commit `b816be489…` (int3 hack) | <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch> | high |
| 9 | dw‑proton `11.0-7` branch (base Wine version) | <https://dawn.wine/dawn-winery/wine-dwproton> | high |
| 10 | Apple Game Porting Toolkit (GPTK) docs | <https://developer.apple.com/games/game-porting-toolkit/> | high |
| 11 | MoltenVK (Vulkan‑on‑Metal) repo | <https://github.com/KhronosGroup/MoltenVK> | high |
| 12 | 3Shain/dxmt (DXMT backend) | <https://github.com/3Shain/dxmt> | high |
| 13 | CodeWeavers CrossOver compatibility page | <https://www.codeweavers.com/compatibility/crossover/arknights-endfield> | high |
| 14 | Apple SIP & notarization docs | <https://support.apple.com/en-us/HT204659> | high |
| 15 | CodeWeavers CXPatcher (bundle editor) | <https://github.com/italomandara/CXPatcher> | medium |

---  

### Quick‑Start Checklist (for a fresh machine)

1. **Install Homebrew** and the required packages (`brew install …`).  
2. **Clone** the repo and run `./scripts/build-wine.sh all`.  
3. **Copy** CrossOver, run `./scripts/swap-into-crossover.sh`.  
4. **Sign & quarantine‑remove** the patched app (`codesign …` + `xattr -drs …`).  
5. **Launch** via `open /Applications/CrossOver_Endfield_Patch.app` or the direct‑wine command.  

If any step fails, consult the relevant section above (e.g., “building the patched Wine” or “troubleshooting”).  

---  

*End of documentation.*
