# swapping_into_crossover

> **Purpose** – Replace the Wine binaries inside a copy of **CrossOver.app** with a custom‑built Wine (or a patched version) so that Endfield can run under the same CrossOver environment.  
> This page documents the **full workflow**: building a custom Wine, swapping the modules, re‑signing the bundle, handling macOS SIP/quarantine, and using the provided scripts.  

---

## Table of Contents

1. [Overview](#overview)  
2. [Prerequisites](#prerequisites)  
3. [Step‑by‑step workflow](#step‑by‑step-workflow)  
  - 3.1 [Build a custom Wine (or use a patched one)](#build-a-custom-wine)  
  - 3.2 [Swap the Wine modules into CrossOver](#swap-the-wine-modules-into-crossover)  
  - 3.3 [Re‑sign and de‑quarantine the bundle](#re‑sign-and-de‑quarantine-the-bundle)  
  - 3.4 [Verify the swap](#verify-the-swap)  
4. [Using the provided scripts](#using-the-provided-scripts)  
5. [Common pitfalls & troubleshooting](#common-pitfalls--troubleshooting)  
6. [References & further reading](#references--further-reading)  

---

## Overview

CrossOver is a commercial Wine distribution. Its `CrossOver.app` bundle contains a **64‑bit Wine** binary (`wine64`) and a **32‑bit Wine** binary (`wine32on64`) that run under Rosetta 2 on Apple Silicon.  

The **custom‑Wine swap** replaces only the Wine **modules** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`, …) while keeping the rest of the bundle (D3DMetal, GPTK, fonts, etc.) untouched. After the swap the bundle must be **re‑signed** and **quarantine‑removed** so that macOS will allow it to run.

> **Key point:** The swap is **bottle‑agnostic** – you can apply it to any CrossOver bottle (e.g. `Arknights Endfield`) or to the main CrossOver app itself.

---

## Prerequisites

| Item | Why you need it |
|------|----------------|
| **Apple Silicon Mac** (M1/M2/M3/M4) | Required for Rosetta 2 and for the `win32on64` scheme. |
| **CrossOver 26.3** (or newer) installed | The script expects the exact version that ships the `win32on64` loader. |
| **Homebrew** (or another package manager) | To install `bison`, `mingw-w64`, `meson`, `clang`, etc. |
| **Xcode Command Line Tools** (`xcode-select --install`) | Provides the C/C++ toolchain needed for building Wine. |
| **Git** | To clone the Wine source or the dw‑proton patch set. |
| **`scripts/swap-into-crossover.sh`** (from the repository) | The official, tested script that automates the swap, re‑signs, and de‑quarantines. |
| **A clean copy of `CrossOver.app`** (e.g. `CrossOver_Endfield_Patch.app`) | The script works on a *copy* of the app; the original must stay untouched. |
| **Ad‑hoc signing certificate** (optional) | If you want to keep the original signature, use `codesign --force --deep --sign -` (ad‑hoc) as described below. |

> **Tip:** Keep a backup of the original `CrossOver.app` before you start. The script will create a new bundle (`CrossOver_Endfield_Patch.app`) and leave the original untouched.

---

## Step‑by‑step workflow

### 3.1 Build a custom Wine (or use a patched one)

You have two options:

| Option | Description | When to use |
|--------|-------------|-------------|
| **A – Build a custom Wine** | Clone the Wine source, apply the dw‑proton patches (or any custom patches), build with the standard toolchain. | You need a specific Wine version, want to add custom modules, or want to keep the bundle size minimal. |
| **B – Use a pre‑patched Wine** | Clone the dw‑proton fork (`dawn-winery/wine-dwproton`) and build it directly. | You want the exact patch set that already fixes the ACE‑related issues. |

#### A. Building a custom Wine (minimal example)

```bash

# 1️⃣  Clone the Wine source (Wine 11.0 is the base for CrossOver 26.3)

git clone https://github.com/wine-mirror/wine.git
cd wine

# 2️⃣  Apply the dw‑proton patch set (the minimal set that fixes Endfield)

git apply ../patches/x64/stage2-dwproton/ace-core/0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch
git apply ../patches/x64/stage2-dwproton/ace-core/0002-ntoskrnl-Implement-ACE-CORE-new-imports.patch

# …apply the remaining patches from the dw‑proton series…

# 3️⃣  Install the required build tools (Homebrew example)

brew install bison mingw-w64 meson pkg-config clang

# 4️⃣  Build the 64‑bit Wine (the one CrossOver uses)

mkdir -p build/wine64 && cd build/wine64
CC=clang CXX=clang++ CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../configure --enable-win64 --with-vulkan --disable-tests --without-alsa --without-capi --without-dbus --without-inotify --without-oss --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# 5️⃣  Install the binaries into a temporary directory

mkdir -p ~/wine-build && cp -a wine64/* ~/wine-build/
```bash

> **Note:** The script `scripts/build-wine.sh` in the repository automates the above steps and also adds the required `CX_GRAPHICS_BACKEND` flag for DXMT.

### 3.2 Swap the Wine modules into CrossOver

The **official script** does everything for you:

```bash

# 1️⃣  Make a copy of the CrossOver app (so the original stays untouched)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣  Run the swap script (it will handle the module copy, re‑signing and quarantine removal)

./scripts/swap-into-crossover.sh \
  --app /Applications/CrossOver_Endfield_Patch.app \
  --bottle "Arknights Endfield" \
  --app-identifier com.codeweavers.CrossOvEF   # optional, see §3.4
```text

The script does the following internally:

1. **Copies the three patched modules** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into  
   `Contents/SharedSupport/CrossOver/lib/wine/`.
2. **Updates the bundle identifier** (`CFBundleIdentifier`) to a unique value (`com.codeweavers.CrossOvEF`) so that the launcher always routes to the patched bundle.
3. **Re‑signs the outer bundle** with an ad‑hoc signature (`codesign --force --deep --sign -`).
4. **Removes the quarantine flag** (`xattr -drs com.apple.quarantine`).
5. **Verifies** that the new bundle loads without “damaged” warnings.

> **Important:** The script works only on **CrossOver 26.3** (or newer) because earlier versions lack the `win32on64` loader needed for the 64‑bit Wine binaries.

### 3.3 Re‑sign and de‑quarantine the bundle

If you prefer to do the signing manually (e.g. after a manual copy of the modules), follow these steps:

```bash

# 1️⃣  Remove any existing quarantine flag

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app

# 2️⃣  Re‑sign the bundle (ad‑hoc signature – works on Apple Silicon)

codesign --force --deep --sign - \
  --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app

# 3️⃣  Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

**Why this works**

- macOS treats a signed bundle as a single executable. When you replace binaries inside the bundle, the **code signature** becomes invalid, causing the loader to kill every process (exit 137).  
- Stripping the quarantine flag (`com.apple.quarantine`) removes the “damaged” warning that macOS shows for unsigned or improperly signed apps.  
- The ad‑hoc signature (`-`) tells the system that you accept responsibility for the bundle’s integrity; it is the only way to keep the original CodeWeavers signatures on the swapped binaries.

### 3.4 Verify the swap

1. **Launch the game** from the CrossOver bottle (`Arknights Endfield`) using the **Gryphline launcher**.  
2. **Check the log** (`CX_LOG` environment variable) for any `wine: Call from … to unimplemented function …` messages – they should be gone.  
3. **Run a quick sanity test** (e.g., `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`). The game should reach the login screen and be playable.  

If you see a crash, re‑run the script with `--debug` to get a more verbose log, or inspect the `cxlog.txt` file in the bottle’s log directory.

---

## Using the provided scripts

### 3.4.1 `swap-into-crossover.sh`

| Option | Description |
|--------|-------------|
| `--app <path>` | Path to the **CrossOver.app** you want to patch (must be a copy). |
| `--bottle <name>` | Name of the CrossOver bottle (e.g. `Arknights Endfield`). |
| `--app-identifier <id>` | Optional custom bundle identifier (defaults to `com.codeweavers.CrossOvEF`). |
| `--skip-app-patch` | Run only the module‑swap step (useful for debugging). |
| `--bottles-root <path>` | Override the default bottle location (`~/Library/Application Support/CrossOver/Bottles`). |
| `--bottle-id <id>` | Use a specific bottle ID instead of the default name. |

**Example – full workflow**

```bash

# 1️⃣  Make a copy of the CrossOver app

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣  Build a custom Wine (or use a patched one) – see §3.1

# (the script will automatically pick up the Wine you built)

# 3️⃣  Swap the modules and re‑sign

./scripts/swap-into-crossover.sh \
  --app /Applications/CrossOver_Endfield_Patch.app \
  --bottle "Arknights Endfield" \
  --app-identifier com.codeweavers.CrossOvEF
```bash

The script will exit with a non‑zero status if any step fails (e.g., missing quarantine flag, missing module, or failed re‑sign).

### 3.4.2 Manual re‑signing (alternative)

If you prefer to do the signing manually after copying the modules:

```bash

# Remove quarantine

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app

# Re‑sign the bundle (ad‑hoc signature)

codesign --force --deep --sign - \
  --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app

# Verify

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```html

> **Note:** The `-` after `--sign` means “use the current user’s certificate”. If you have a dedicated Developer ID, replace `-` with that identifier.

---

## Common pitfalls & troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch.app is damaged and can’t be opened”** | The bundle’s code signature is broken (e.g., you overwrote a binary without re‑signing). | Remove the quarantine flag (`xattr -drs …`) and re‑sign with `codesign --force --deep --sign -`. |
| **Wine crashes with “cannot find ntdll.so”** | The patched `ntdll.so` was not copied into the correct `lib/wine/` directory, or the script failed to copy it. | Verify the copy with `ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/`. |
| **Game launches but shows a black screen** | The graphics backend is still set to Vulkan (`CX_GRAPHICS_BACKEND=dxvk`) while the game expects DirectX 11. | Set `CX_GRAPHICS_BACKEND=dxmt` (or `d3dmetal`) in the bottle’s `cxbottle.conf` and re‑run the game. |
| **Launcher crashes immediately** | The Gryphline launcher uses a Chromium renderer that crashes under Wine. | Use the **direct wine path** workaround: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` (see § 5 of the installation guide). |
| **“Operation not permitted” when running `codesign`** | The bundle still carries the `com.apple.quarantine` flag or the file is inside a read‑only location. | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` **before** re‑signing. |
| **Modules not loaded (missing export errors)** | The `win32on64` loader is missing or the `win64` bottle is not active. | Ensure the bottle is **win64** (not arm64) and that `wine64` is the loader used (`file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine64`). |

### Debugging tips

- **Enable verbose logging**: `CX_LOG=~/debug.log CX_DEBUGMSG=+loaddll,+seh,+process ./scripts/swap-into-crossover.sh …`
- **Inspect the module copy**: `diff -u /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/ntdll.so ~/wine-build/ntdll.so` to verify the exact bytes.
- **Check the bundle identifier**: `defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info CFBundleIdentifier`. It must be unique (e.g., `com.codeweavers.CrossOvEF`) or the launcher will route to the original CrossOver bundle.

---

## References & further reading

| Topic | Link |
|-------|------|
| CrossOver source & bundle layout | <https://www.codeweavers.com/crossover/source> |
| dw‑proton patch set (ACE fixes) | <https://dawn.wine/dawn-winery/wine-dwproton> |
| `swap-into-crossover.sh` script | <https://github.com/stoicswe/Endfield_FineWine/blob/main/scripts/swap-into-crossover
