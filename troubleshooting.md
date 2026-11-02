# Endfield_FineWine – Troubleshooting Guide

*Version: 2026‑09‑23*  

---  

## Table of Contents

1. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
2. [Installation & Setup](#installation--setup)  
3. [Common Error Messages & Solutions](#common-error-messages--solutions)  
4. [Diagnostic Steps & Tools](#diagnostic-steps--tools)  
5. [Runtime & Performance Issues](#runtime--performance-issues)  
6. [Configuration & Environment Issues](#configuration--environment-issues)  
7. [Debugging Procedures](#debugging-procedures)  
8. [Log Analysis Guidance](#log-analysis-guidance)  
9. [System Requirements Troubleshooting](#system-requirements-troubleshooting)  
10. [Integration & Compatibility Issues](#integration--compatibility-issues)  
11. [Escalation & Support Contact Information](#escalation--support-contact-information)  

---  

## 1. System Requirements & Prerequisites

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| **Mac** | Apple Silicon (M1/M2/M3/M4) | Apple Silicon (M4 Pro) | Intel Macs are **not supported**. |
| **macOS** | macOS 15 (Sequoia) or newer | macOS 27 (Sequoia) | Rosetta 2 must be enabled. |
| **CrossOver** | CrossOver 26.3 (or 26.2) | CrossOver 26.3 | Must match the Wine version used for the patched build. |
| **Rosetta 2** | Installed (`softwareupdate --install-rosetta`) | Enabled | Required because the patched Wine is x86_64‑under‑Rosetta. |
| **Homebrew** | Installed (`brew`) | Up‑to‑date | Needed for `bison`, `mingw-w64`, `meson`, etc. |
| **Xcode Command‑Line Tools** | Installed (`xcode-select --install`) | Up‑to‑date | Provides `make`, `clang`, `pkg-config`. |
| **Disk Space** | ~5 GB for the build tree | 10 GB+ | Build takes ~10 min on an M4; longer on slower CPUs. |
| **RAM** | 16 GB (minimum) | 24 GB+ | 16 GB is the lower bound; 24 GB gives comfortable headroom. |
| **GPU** | Any Metal‑capable GPU (integrated or discrete) | Apple Silicon GPU (M4 Pro) | DXMT/D3DMetal require Metal support. |

> **⚠️** The **MacBook Air** is **off‑limits** – it lacks active cooling and will overheat under sustained Rosetta translation.

---  

## 2. Installation & Setup

### 2.1 Prerequisites

1. **Install Rosetta 2**  

   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

2. **Install Xcode Command‑Line Tools**  

   ```bash
   xcode-select --install
```bash

3. **Install Homebrew (if not present)**  

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

4. **Install required Homebrew packages**  

   ```bash
   brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2
```bash

5. **Verify CrossOver version**  

   ```bash
   defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```bash

   Must be **26.3** (or 26.2). Anything newer may require a different Wine base.

### 2.2 Build the Patched Wine (if needed)

> **Only needed if you are building from source** (e.g., to get the latest `win32on64` compiler).  

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1) Build dependencies

./scripts/build-wine.sh deps

# 2) Build the 64‑bit Wine (x86_64 under Rosetta)

./scripts/build-wine.sh all
```bash

*If you are using the pre‑built patched Wine from the releases page, skip this step.*

### 2.3 Deploy the Patched Wine into CrossOver

1. **Copy the patched Wine binaries** into a copy of `CrossOver.app`  

   ```bash
   cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Swap the Wine modules** (the three core files)  

   ```bash
   ./scripts/swap-into-crossover.sh
```bash

   This script:  

  - Copies the patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into  
     `Contents/SharedSupport/CrossOver/lib/wine/`.  
  - Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
  - Removes quarantine (`xattr -drs com.apple.quarantine`).  

3. **Verify the bundle**  

   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
   spctl -a -vv /Applications/CrossOver_Endfield_Patch.app
```bash

### 2.4 Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

- **Bottle name**: `Arknights Endfield` (or any name you prefer).  
- **Graphics backend**: set to `dxmt` (DXMT) or `d3dmetal` (D3DMetal) as described in the *backend* section.  
- **DLSS/TAAU/FSR3**: enable the upscaler you prefer (see §6).  

### 2.4.1 Install the Gryphline Launcher

1. Download the Windows launcher from `https://endfield.gryphline.com`.  
2. In CrossOver, select **Arknights Endfield → Install Application into Bottle**.  
3. Log in, let the launcher download the game, and **launch with DirectX 11** from the dropdown next to **Start**.  

> **⚠️** The launcher’s Chromium renderer can crash; use the direct‑wine path if needed (see §5).

### 2.4.2 Launch the Game

- **Supported way**: `Launcher.exe → “Launch with DirectX 11”` (dropdown next to the **Start** button).  
- **Unsupported**: launching `Endfield.exe` directly or using `scripts/launch-endfield.sh` (may stop at a black screen on recent builds).  

---  

## 3. Common Error Messages & Solutions

| Error / Symptom | Likely Cause | Fix |
|-----------------|--------------|-----|
| **“CrossOver.app is damaged and can’t be opened”** (repeated) | Bundle seal is broken after swapping binaries. | 1. Remove quarantine: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`  <br>2. Re‑sign the bundle ad‑hoc: `codesign --force --sign - /Applications/CrossOver_Endfield_Patch.app` <br>3. Verify with `codesign --verify --deep --strict`. |
| **“unimplemented function ntoskrnl.exe.<name>, aborting”** | Missing em‑backport for the listed `ntoskrnl` function. | Ensure the **dw‑proton** patches (stage 2) are applied. Re‑run `./scripts/swap-into-crossover.sh` and re‑sign. |
| **“Failed to inject d3d11.dll”** (error 130/300) | Module‑name collision – the game tries to load the builtin `d3d11.dll` instead of the mod’s DLL. | 1. Add a `WINEDLLOVERRIDES="d3d11=n,b;dxgi=n,b;d3dcompiler_47=n,b"` override (or per‑app `AppDefaults`). <br>2. Verify the bottle’s `CX_GRAPHICS_BACKEND` is set to `dxmt` or `d3dmetal`. |
| **White / black screen after launch** | Wrong graphics backend or missing `-force-d3d11` flag. | 1. Set the bottle’s **Graphics** → **DXMT** (or `d3dmetal`). <br>2. Ensure the game is launched with `-force-d3d11` (launcher dropdown or `GFXARGS`). |
| **“ACE driver error 13”** | ACE cannot locate its kernel driver (`ACE‑BASE.sys`). | Verify that the **ACE‑CORE** patches (stage 2) are applied, that `lsass.exe` stub is present, and that the bottle’s `CX_GRAPHICS_BACKEND` is correct. |
| **Launcher crashes (QtWebEngineProcess.exe) / “0xe0000008”** | Chromium OOM under Wine (shared‑memory allocation failure). | 1. Ensure a working GPU is present (disable `--disable-gpu` if you must). <br>2. Launch via the direct‑wine command: <br>```bash\nexport CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"\n"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"\n``` |
| **Game stops at login screen** | ACE‑CORE bugcheck (`0x65636157`) or missing `lsass.exe` stub. | Apply **patches/x64/stage2-dwproton/ace-core/0004** (return‑address fix) and **0007** (lsass stub). Re‑create the bottle if needed. |
| **Memory‑pressure freeze (sound keeps playing, picture freezes)** | Swap usage > 6 GB with < 150 MB free memory. | 1. Quit all background apps (Chrome, Discord, etc.). <br>2. Lower in‑game settings (texture quality → Medium/Low, lower resolution). <br>3. Use the **DXMT** backend to halve RAM usage. |
| **“Cannot find d3d11.dll”** (missing DLL) | The bottle’s `system32` path is not being used; the game looks in the wrong location. | Ensure the bottle’s `system32` path is **z:** (the default). Verify with `ls "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/windows/system32/d3d11.dll"`. |
| **“Game runs but ACE does not start”** | ACE‑CORE driver fails to load because `PsGetProcessExitStatus` is missing. | Apply **patches/x64/stage2-dwproton/ace-core/0007** (lsass stub) and **0008** (token/directory fixes). Re‑create the bottle. |

---  

## 4. Diagnostic Steps & Tools

| Goal | Command / Tool | What to Look For |
|------|----------------|------------------|
| **Capture full logs** | `./scripts/01-capture-failure.sh` (add `--debugmsg "+loaddll,+seh,+process"` as needed) | Logs in `~/endfield-debug/<timestamp>/cxlog.txt`. |
| **Show per‑process debug channels** | `CX_DEBUG=1 ./scripts/launch-endfield.sh` | Full CrossOver log (heavy). |
| **Show only module loads** | `WINEDEBUG=+loaddll ./scripts/launch-endfield.sh` | Every DLL that the game loads – useful for spotting missing `d3d11.dll`. |
| **Inspect Wine’s exception handling** | `WINEDEBUG=+seh,+virtual ./scripts/launch-endfield.sh` | Look for `collided unwind`, `stack overflow`, `c
