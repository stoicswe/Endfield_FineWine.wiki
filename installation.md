# Endfield_FineWine Installation Guide

*Endfield_FineWine* enables **Arknights: Endfield** to run on Apple Silicon macOS under a custom‑patched CrossOver Wine build. This guide covers all supported installation methods, system requirements, dependencies, step‑by‑step instructions, verification, and troubleshooting.

---

## Table of Contents

1. [System Requirements](#system-requirements)  
2. [Prerequisites & Dependencies](#prerequisites--dependencies)  
3. [Installation Methods](#installation-methods)  
  - 1️⃣  **Build‑from‑source (recommended)**  
  - 2️⃣  **Patcher.app (GUI)**  
  - 3️⃣  **Manual binary swap (advanced)**  
4. [Step‑by‑Step Build‑from‑Source Guide](#step‑by‑step-build‑from‑source)  
5. [Creating the CrossOver Bottle](#creating-the-crossover-bottle)  
6. [Installing Arknights: Endfield](#installing-arknights-endfield)  
7. [Verification & First‑Run Checklist](#verification--first‑run-checklist)  
8. [Troubleshooting Common Issues](#troubleshooting-common-issues)  
9. [Related Documentation](#related-documentation)  

---

## 1. System Requirements

| Requirement | Details |
|-------------|---------|
| **Hardware** | Apple Silicon (M1, M2, M3, M4, M4 Pro, M4 Max, etc.) – **Rosetta 2** is **not** required for the ARM64 build, but the x86_64 build runs under Rosetta 2. |
| **macOS** | macOS 15 (Sequoia) or newer. macOS 14 (Sonoma) works but may miss newer graphics back‑ends. |
| **CrossOver** | CrossOver 26.3 or newer (the patched Wine ABI must match). |
| **Rosetta 2** | Required only for the x86_64 build (the default `win32on64` build). |
| **Disk Space** | ~5 GB for the build tree + ~2 GB for the final patched app. |
| **Internet** | Required for downloading dependencies, source tarballs, and the game installer. |

> **Note:** The project is **not** supported on Intel Macs or on macOS 13 and older.  

---

## 2. Prerequisites & Dependencies

### 2.1 Homebrew (macOS)

```bash

# Install Homebrew if you don’t have it

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### 2.2 System Packages

```bash

# Core development tools

brew install git clang llvm meson ninja pkg-config bison flex

# Wine‑specific libraries (required for the win32on64 build)

brew install mingw-w64 pkgconfig freetype gnutls molten-vk sdl2

# Optional but useful

brew install wget unzip
```bash

> **Why these packages?**  
> *bison* ≥ 3.0 is required for the Wine build scripts. `mingw-w64` provides the 32‑bit Windows toolchain needed for the `win32on64` build. `meson` and `ninja` are the build system used by the CrossOver source.

### 2.3 Xcode Command‑Line Tools

```bash
xcode-select --install
```python

> **Note:** The Xcode CLT provides the `clang` compiler and the `make` utility that the build scripts rely on.

### 2.3 Python (optional)

If you plan to use the GUI **Patcher.app**, install Python 3.11+:

```bash
brew install python
```python

---

## 3. Installation Methods

### 1️⃣ Build‑from‑source (recommended)

The official, fully reproducible method. It builds a **custom patched Wine** (x86_64 under Rosetta 2) and a **CrossOver‑patched app** that contains the required anti‑cheat patches.

### 2️⃣ Patcher.app (GUI)

A drag‑and‑drop SwiftUI app that automates the same steps as the scripted method, but it **does not** replace the Wine binaries itself. Use it only if you already have a working CrossOver install and want a visual workflow.

### 3️⃣ Manual binary swap (advanced)

If you already have a patched Wine build (e.g., from a previous experiment) you can skip the Wine compilation and simply copy the patched modules into a copy of `CrossOver.app`. This method is **not recommended for first‑time users** because it requires manual code‑signing and quarantine handling.

---

## 4. Step‑by‑Step Build‑from‑Source

> **All commands are meant to be run from a terminal in your home directory (`~`).**  
> Adjust `PATH` if you installed Homebrew to a non‑default location.

### 4.1 Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 4.2 Install additional build tools

```bash

# Ensure bison is recent enough (Homebrew provides 3.8+)

brew install bison

# Verify that clang can compile 64‑bit code

clang -v
```bash

### 4.3 Build the patched Wine (x86_64)

The build script handles dependencies, configuration, and compilation.

```bash

# One‑shot build (deps → fetch → configure → build)

./scripts/build-wine.sh all
```bash

> **What this does:**  
> 1. Installs any missing Homebrew packages.  
> 2. Downloads the CrossOver 26.3 source tarball.  
> 3. Configures the build for **x86_64** (Rosetta 2) and **64‑bit‑only** Wine.  
> 4. Compiles `wine64` and `wine32on64` (the latter is only needed for 32‑bit guests, which we do not use).

> **Typical duration:** 20–45 minutes on an M4 Pro (12‑core) with 24 GB RAM.

### 4.4 Apply the anti‑cheat patches

The repository ships a set of patches that must be applied to the freshly built Wine tree.

```bash

# Apply all patches (the script does this automatically, but you can do it manually)

git apply patches/x64/stage1-macos/*.patch
git apply patches/x64/stage2-dwproton/*.patch
```bash

> **Verification:** After applying, run `git status`. You should see **no changes** (the working tree is clean) and `git log -1` should show the latest commit from the `base` branch.

### 4.5 Build the CrossOver‑patched app

The `swap-into-crossover.sh` script copies the patched Wine into a copy of `CrossOver.app`, re‑signs the bundle, and removes the quarantine flag.

```bash

# Make sure you are still in the repository root

./scripts/swap-into-crossover.sh
```bash

> **What the script does:**  
> 1. Copies `/Applications/CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
> 2. Replaces the three patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
> 3. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
> 4. Removes the quarantine flag (`xattr -drs com.apple.quarantine`).  

> **Result:** a new app at `/Applications/CrossOver_Endfield_Patch.app` that you will use for the rest of the installation.

### 4.6 Verify the build

```bash

# Check that the patched app can launch a trivial Wine program

"/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
    --version
```text

You should see something like `wine-11.0` (the exact version depends on the build).

---

## 5. Creating the CrossOver Bottle

The bottle is a Wine prefix that isolates the game’s files, registry, and DLLs.

```bash

# Use the patched CrossOver app to create a new bottle named "Arknights Endfield"

"/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg" \
    --bottle "Arknights Endfield"
```html

> **What happens:**  
> * A new directory `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/` is created.  
> * `cxbottle.conf` is populated with default settings (Windows 11, D3DMetal backend, MSync on).  

> **Tip:** You can edit `cxbottle.conf` later (Advanced Settings → Graphics) to change the backend, enable DLSS, or adjust MSync.

---

## 6. Installing Arknights: Endfield

### 6.1 Download the Gryphline launcher

1. Open the patched CrossOver app (`CrossOver_Endfield_Patch.app`).  
2. In the **Bottles** view, select **Arknights Endfield** → **Start**.  
3. The launcher will download the Windows installer (`GRYPHLINK_<version>.exe`).  

> **Alternative:** download the installer manually from <https://endfield.gryphline.com> and place it in `~/Downloads/`.

### 6.2 Run the installer

```bash

# Example (adjust version number)

wine "~/Downloads/GRYPHLINK_1.6.0.exe" --bottle "Arknights Endfield" --wait-children
```bash

The installer will:

1. Extract files into the bottle’s `drive_c/`.  
2. Register the game’s executable (`Endfield.exe`).  
3. Create the necessary shortcuts and registry entries.

### 6.3 Launch the game

- From the CrossOver app: click **Start** → **Launch with DirectX 11** (the dropdown next to the Start button).  
- Or launch directly from the bottle:

```bash
"/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
    --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
    --wait-children
```python

> **Important:** The game **must** be launched with `-force-d3d11` (the launcher adds this automatically). Launching `Endfield.exe` directly is **not supported** and can result in a black screen.

---

## 6. Verification & First‑Run Checklist

| Step | Expected outcome |
|------|------------------|
| **Launch via CrossOver** | The Gryphline launcher window appears, then the game launches. |
| **Login screen** | You see the “Terms of Service” and “Login” screens – the game is fully functional. |
| **ACE passes** | No “driver error 13” or “driver error 13” messages appear in the log. |
| **Graphics** | The game renders at the selected resolution; FPS should be stable (≈120 FPS on an M4 Pro with Max settings). |
| **Log verification** | `~/endfield-debug/<timestamp>/cxlog.txt` contains lines like `set_graphics_backend using d3dmetal as the graphics backend`. |

If any of the above fails, see the **Troubleshooting** section.

---

## 6. Troubleshooting Common Issues

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is damaged and can’t be opened”** | The bundle’s code signature is broken (e.g., after a manual binary swap). | Run the **Verified recipe** (see below) to re‑sign the outer bundle only: <br>`xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` <br>`codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app` |
| **Black screen / white screen after launch** | Wrong graphics backend or missing D3DMetal DLLs. | Verify `CX_GRAPHICS_BACKEND` in `cxbottle.conf` (should be `d3dmetal` or `dxmt`). Re‑run `swap-into-crossover.sh` if you changed the backend. |
| **“Failed to create OpenGL context”** (rare) | Incompatible MoltenVK version. | Ensure you are using the patched MoltenVK 1.4.2 (built with `scripts/build-moltenvk.sh`). |
| **“Unimplemented function ntoskrnl.exe … aborting”** | Missing ntoskrnl back‑ports (stage‑2 patches). | Verify that the `stage2-dwproton` patches are applied (`git apply patches/x64/stage2-dwproton/*.patch`). Re‑build the Wine tree if needed. |
| **“Failed to inject d3d11.dll”** (launcher error) | Wrong bottle path or missing `PROTON_ENABLE_INT3_HACK` environment variable. | Ensure the bottle name matches exactly (`Arknights Endfield`). Set `PROTON_ENABLE_INT3_HACK=1` in the bottle’s `user.reg` or via `wine reg add`. |
| **“The game crashes after a few minutes”** | Memory pressure / swap usage. | Close browsers, Discord, and other heavy apps before launching. Consider lowering texture quality or enabling MSync off (`WINEMSYNC=0`). |
| **“The game freezes at the login screen”** | ACE‑CORE driver not loaded (missing token/directory objects). | Verify that `patches/x64/stage2-dwproton/ace-core/0008` and `0009` are applied and that `wineserver` was rebuilt after the swap. Re‑run `swap-into-crossover.sh`. |

### 6.1 Re‑signing the patched app (if you see “damaged” errors)

```bash

# 1. Remove quarantine flag (if present)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app

# 2. Re‑sign the bundle (ad‑hoc signature)

codesign --force --deep --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# 3. Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```html

> **Why this works:** The outer bundle’s signature is what Gatekeeper checks. Stripping the quarantine flag and re‑signing the bundle restores execution rights without breaking the inner Wine binaries (which already carry the proper entitlements).

---

## 7. Docker Installation (Not applicable)

> **Note:** The project does **not** provide an official Docker image. All installation steps must be performed on the host macOS system.

---

## 8. Related Documentation

| Document | What it covers |
|----------|----------------|
| `installation.md` | Full requirements, building the patched Wine, swapping
