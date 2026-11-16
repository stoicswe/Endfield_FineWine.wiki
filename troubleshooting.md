# Endfield_FineWine Troubleshooting Guide

*Version 1.0 – 2026‑11‑15*  

---  

## Table of Contents

1. [Prerequisites & System Requirements](#prerequisites--system-requirements)  
2. [Installation & Setup](#installation--setup)  
  - 2.1 [Software & Dependency Checklist](#software--dependency-checklist)  
  - 2.2 [Building the Patched Wine](#building-the-patched-wine)  
  - 2.3 [Swapping the Wine Binaries into CrossOver](#swapping-the-wine-binaries-into-crossover)  
  - 2.4 [Code‑Signing, SIP & Quarantine](#code-signing-sip--quarantine)  
  - 2.5 [Common Installation Errors & Fixes](#common-installation-errors--fixes)  
3. [Configuration & Environment](#configuration--environment)  
  - 3.1 [Bottle Settings & Backend Selection](#bottle-settings--backend-selection)  
  - 3.2 [Graphics Backend Options](#graphics-backend-options)  
  - 3.3 [GPTK4 / D3DMetal Integration](#gptk4--d3dmetal-integration)  
  - 3.4 [Environment Variables & Runtime Flags](#environment-variables--runtime-flags)  
4. [Runtime Issues & Symptoms](#runtime-issues--symptoms)  
  - 5.1 [Launch Failures (Black/White Screens, Crashes)](#launch-failures)  
  - 5.2 [ACE Anti‑Cheat Errors](#ace-anti-cheat-errors)  
  - 5.3 [Graphics & Rendering Problems](#graphics--rendering-problems)  
  - 5.4 [Performance & Memory Pressure](#performance--memory-pressure)  
5. [Debugging & Log Analysis](#debugging--log-analysis)  
  - 5.5 [Capturing Logs](#capturing-logs)  
  - 5.6 [Log Interpretation Guide](#log-interpretation-guide)  
  - 5.7 [Common Log Patterns & Their Meaning](#common-log-patterns--their-meaning)  
6. [System Requirements & Hardware Troubleshooting](#system-requirements--hardware-troubleshooting)  
7. [Integration & Compatibility Issues](#integration--compatibility-issues)  
  - 7.1 [NotProton (Steam) Setup](#notproton-steam-setup)  
  - 7.2 [Compatibility with Other Anti‑Cheat Systems](#compatibility-with-other-anti-cheat-systems)  
  - 7.3 [Launcher & UI Issues](#launcher--ui-issues)  
7. [Escalation & Support](#escalation--support)  
8. [Appendices](#appendices)  
  - A. [Common Error Messages & Solutions](#appendix-a-common-error-messages--solutions)  
  - B. [Diagnostic Checklist](#appendix-b-diagnostic-checklist)  
  - C. [Log Analysis Cheat‑Sheet](#appendix-c-log-analysis-cheat-sheet)  
  - C. [Glossary](#appendix-c-glossary)  

---  

## 1. Prerequisites & System Requirements

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| **CPU** | Apple M1 / M2 (8‑core) | Apple M4 Pro (12‑core) or M5 (16‑core) | Rosetta 2 required for x86_64 Wine; native arm64 Wine is still experimental. |
| **GPU** | Apple M1 / M2 (integrated) | Apple M4 Pro / M5 (10‑core) with Metal 4 support | DXMT (D3D11→Metal) works best; D3DMetal adds CPU overhead. |
| **RAM** | 16 GB unified memory | 24 GB+ (32 GB recommended for 16 GB‑class Macs) | Memory pressure is the primary bottleneck on 16 GB machines. |
| **Storage** | 10 GB free | 20 GB+ (SSD) | Build artefacts (~5 GB) + game data (~10 GB). |
| **macOS** | macOS 15 (Sequoia) or newer | macOS 27 (Tahoe) | Rosetta 2 must be enabled (`softwareupdate --install-rosetta`). |
| **Rosetta 2** | Required (x86_64 Wine) | Enabled by default on Apple Silicon; verify with `defaults read /Library/Preferences/com.apple.diagnosticd.plist` → `RosettaEnabled = 1`. |
| **CrossOver** | 26.3 (or 27 Preview) | 27 (native arm64) | Must match the Wine base version used in the build. |
| **Apple Silicon** | M1/M2/M3/M4/M5 | M4 Pro (12‑core) or M5 (16‑core) | Native arm64 Wine is still experimental; use x86_64 under Rosetta 2 for now. |
| **Network** | Stable broadband (≥10 Mbps) | ≥25 Mbps | Needed for downloading Wine source, patches, and game updates. |

### 1.1 Known Hardware Limitations

| Device | Issue | Mitigation |
|--------|-------|------------|
| **MacBook Air** | No active cooling → severe thermal throttling, frequent stalls, possible kernel panic. | Use an actively cooled Mac (MacBook Pro, Mac mini, Mac mini Pro, external fan). |
| **Integrated GPU (M1/M2)** | Limited VRAM (shared) → memory pressure, shader stutter. | Lower in‑game texture/render scale, enable TAAU/FSR3, close background apps. |
| **Older Intel Macs** | No Rosetta 2 support → cannot run x86_64 Wine. | Upgrade to Apple Silicon. |

### 1.2 Minimum Software Stack

| Tool | Version | Install Command |
|------|---------|-----------------|
| **Homebrew** | 4.2+ | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Xcode Command Line Tools** | 15.0+ | `xcode-select --install` |
| **Git** | latest | `brew install git` |
| **Python 3.11** | 3.11+ | `brew install python@3.11` |
| **Clang/LLVM (patched)** | `gcenx/wine/cx-llvm` (if available) or compile from CrossOver source | See §2.2 |
| **Wine 11.0+** | 11.0‑11.21 | Built via `scripts/build-wine.sh` (see §2.2) |
| **CrossOver 26.3+** | 26.3 or 27 Preview | Download from <https://www.codeweavers.com/crossover> |
| **FineWine Patcher.app** | latest release | Download from <https://github.com/stoicswe/Endfield_FineWine/releases> |
| **Gryphline Launcher** | bundled with game install | No extra install needed |

---  

## 2. Installation & Setup

### 2.1 Software & Dependency Checklist

| Category | Item | Command / Source |
|--------|------|----------------|
| **Homebrew** | `brew` | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Xcode CLT** | Xcode 15.x | `xcode-select --install` |
| **Git** | latest | `brew install git` |
| **Python 3.11** | 3.11+ | `brew install python@3.11` |
| **Clang/LLVM (patched)** | `gcenx/wine/cx-llvm` (preferred) or compile from source | `brew tap gcenx/wine https://github.com/gcenx/wine` |
| **CrossOver** | 26.3+ | Download from <https://www.codeweavers.com/crossover> |
| **FineWine Patcher.app** | latest | GitHub releases page |
| **Gryphline Launcher** | bundled with game | No extra install |
| **Rosetta 2** | enabled | `softwareupdate --install-rosetta --agree-to-license` |
| **Rosetta 2 verification** | `defaults read /Library/Preferences/com.apple.diagnosticd.plist` → `RosettaEnabled = 1` | — |

### 2.2 Building the Patched Wine

1. **Clone the repo**  

   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
```bash

2. **Install build dependencies**  

   ```bash
   brew install bison mingw-w64 pkg-config freetype gnutls sdl2 meson ninja
```bash

3. **Configure & Build**  

   ```bash
   export CC="$(brew --prefix cx-llvm)/bin/clang"
   export CXX="${CC}++"
   export BISON="$(brew --prefix bison)/bin/bison"
   export MACOSX_DEPLOYMENT_TARGET=10.14
   export BUILDROOT="${PWD}/build"
   export INSTALLROOT="${PWD}/install"
   mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"
   ./configure --enable-win64 --with-vulkan --disable-tests \
       --without-alsa --without-capi --without-dbus --without-inotify \
       --without-oss --without-pulse --without-udev --without-usb \
       --without-v4l2 --without-gsm --without-quicktime --without-x
   make -j$(sysctl -n hw.ncpu)
```bash

   *If `bison` is too old, reinstall with `brew install bison@3.8` and ensure it is first on `$PATH`.*

4. **Apply the patch set**  

   ```bash
   git apply ../patches/x64/stage1-macos/*.patch
   git apply ../patches/x64/stage2-dwproton/*.patch
```bash

5. **Re‑build** (only if you changed patches)  

   ```bash
   make -j$(sysctl -n hw.ncpu)
```bash

6. **Package**  

   ```bash
   ./scripts/package.sh
```bash

### 2.3 Swapping the Wine Binaries into CrossOver

1. **Copy the patched CrossOver app**  

   ```bash
   ditto --noextattr --noqtn /Applications/CrossOver.app \
         /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Replace the Wine binaries** (the three core modules)  

   ```bash

# ntdll.so (Rosetta 2 fixes + NtDelayExecution)

   cp build/wine64/dlls/ntdll/ntdll.so \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/

# kernel32.dll (int3 hack)

   cp build/wine64/dlls/kernel32/kernel32.dll \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/

# ntoskrnl.exe (em‑backports)

   cp build/wine64/dlls/ntoskrnl.exe/ntoskrnl.exe \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/
```bash

3. **Patch the bundle identifier** (so launchers target the patched app)  

   ```bash
   defaults write /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist \
       CFBundleIdentifier -string com.codeweavers.CrossOvEF
```bash

4. **Re‑sign & strip quarantine**  

   ```bash
   codesign --force --deep --sign - \
            --preserve-metadata=entitlements \
            /Applications/CrossOver_Endfield_Patch.app
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```bash

5. **Verify**  

   ```bash
   spctl -a -vv /Applications/CrossOver_Endfield_Patch.app
   codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app
```bash

### 2.4 Code‑Signing, SIP & Quarantine

- **SIP does not protect user‑installed apps** – you do **not** need `csrutil disable`.  
- **Gatekeeper** may block the app on first launch; click **Open Anyway** or use the terminal command above to strip the quarantine flag.  
- **Ad‑hoc signing** is required for swapped binaries:  

  ```bash
  codesign --force --deep --sign - \
           --preserve-metadata=entitlements \
            /Applications/CrossOver_Endfield_Patch.app
```bash

- **If the app shows “damaged and can’t be opened”** after the first launch, re‑run the `xattr` and `codesign` commands. The first launch creates a `com.apple.provenance` xattr that blocks further edits.  

### 2.5 Common Installation Errors & Fixes

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is damaged and can’t be opened”** (repeated) | Quarantine flag (`com.apple.quarantine`) or missing ad‑hoc signature after binary swap. | `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then `codesign --force --deep --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **“Failed to load libgnutls.30.dylib”** (cxcompatdb error) | `ntdll.so` missing `@loader_path/../../../lib64` rpath. | Run `install_name_tool -add_rpath "@loader_path/../../../lib64" <path-to-ntdll.so>` then re‑sign. |
| **“Failed to create device and context (80004005)”** | Game
