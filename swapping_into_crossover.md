# Swapping into CrossOver (Engineering Reference)

> **Purpose** – Deploy a custom‑patched Wine build into a copy of **CrossOver** so that the anti‑cheat patches (and any other low‑level changes) are used by the game.  
> This page explains the exact steps, the required code‑signing and SIP handling, and the bundle‑identifier adjustments that keep the launcher and bottle working correctly.

---

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [High‑level Overview](#high-level-overview)  
3. [Step‑by‑step Guide](#step-by-step-guide)  
  - 1. Prepare a copy of CrossOver  
  - 2. Build or obtain the patched Wine binaries  
  - 3. Swap the Wine binaries into the copy  
  - 4. Update the bundle identifier (`CFBundleIdentifier`)  
  - 5. Re‑sign the bundle and remove quarantine  
  - 6. Verify the bundle is usable  
4. [Detailed Explanations](#detailed-explanations)  
  - 5.1. Why SIP does **not** need to be disabled  
  - 5.2. Bundle identifier and launcher seed templates  
  - 5.3. Bottle configuration and graphics backend  
5. [Troubleshooting](#troubleshooting)  
6. [References & Further Reading](#references--further-reading)  

---

## Prerequisites

| Item | Minimum version / notes |
|------|------------------------|
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 and 26.5 |
| **CrossOver** | 26.3.x (the version whose `CrossOver_Endfield_Patch.app` you will create) |
| **Apple Silicon** | M‑series (M1/M2/M3/M4) – Rosetta 2 must be active for an x86_64 Wine build |
| **Rosetta 2** | Installed (`softwareupdate --install-rosetta --agree-to-license`) |
| **Patched Wine** | Either a pre‑built patched `wine64`/`wine64‑preloader` pair **or** a custom build using the DIY FOSS recipe (`scripts/build-wine.sh`) |
| **Code‑signing tools** | `codesign` (Apple‑provided) and a valid Apple Developer ID (or ad‑hoc signing) |
| **Homebrew** (optional) | For installing build dependencies (`bison`, `mingw-w64`, `meson`, …) |

> **Note** – The steps below assume you already have a working **CrossOver 26.3** installation (`CrossOver.app`). If you need to build the patched Wine yourself, see the [building‑crossover‑wine.md](04-building-crossover-wine.md) reference.

---

## High‑level Overview

1. **Copy** the original `CrossOver.app` to a new location (e.g. `CrossOver_Endfield_Patch.app`).  
2. **Replace** the Wine binaries (`wine64`, `wine64‑preloader`, `wineserver`, `wineloader`, etc.) with the patched versions.  
3. **Update** the bundle’s `CFBundleIdentifier` so that launchers and bottles target the patched app.  
4. **Re‑sign** the bundle (ad‑hoc signature) and **remove** the quarantine attribute.  
5. **Verify** that the bundle can be launched and that the bottle’s graphics backend is correctly applied.

All of these steps are scripted in `scripts/swap-into-crossover.sh`; the manual version is described in detail below.

---

## Step‑by‑step Guide

### 1. Prepare a copy of CrossOver

```bash

# Choose a location where you have write permission (e.g. /tmp or your home folder)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# Verify the copy

ls -l /Applications/CrossOver_Endfield_Patch.app
```html

> **Why?**  
> The original `CrossOver.app` is signed and protected by Gatekeeper. Working on a copy avoids breaking the original and lets you keep a pristine fallback.

---

### 2. Build or obtain the patched Wine binaries

You have two options:

#### 2.1. Use a pre‑built patched Wine (recommended for speed)

```bash

# Example: download a pre‑built patched wine64 from the repository

curl -L -o wine64-patched.tar.gz https://github.com/your‑repo/Endfield_FineWine/releases/download/v1.2.3/wine64-patched.tar.gz
tar -xzf wine64-patched.tar.gz -C /tmp

# The archive contains:

# /tmp/wine64-patched/bin/wine64

# /tmp/wine64-patched/bin/wine64-preloader

# /tmp/wine64-patched/lib/wine/x86_64-windows/...

```bash

#### 2.2. Build the patched Wine yourself (full control)

```bash

# Clone the repository and run the build script

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all   # deps → fetch → configure → build (≈20‑60 min on an M4)
```python

The script produces a **64‑bit‑only** Wine build under `build/wine64/`. The important binaries are:

```python
build/wine64/bin/wine64
build/wine64/bin/wine64-preloader
build/wine64/bin/wineserver
build/wine64/bin/wineloader
build/wine64/lib/wine/x86_64-windows/ntoskrnl.exe
build/wine64/lib/wine/x86_64-unix/ntdll.so
```bash

> **Tip** – If you use the DIY build, keep the `PROTON_ENABLE_INT3_HACK=1` environment variable set when you later run `swap-into-crossover.sh`; the script will honour it.

---

### 3. Swap the Wine binaries into the copy

```bash

# Define variables for readability

APP="/Applications/CrossOver_Endfield_Patch.app"
CX_ROOT="${APP}/Contents/SharedSupport/CrossOver"
BIN_DIR="${CX_ROOT}/bin"
LIB_DIR="${CX_ROOT}/lib/wine"
LIB64_DIR="${CX_ROOT}/lib64/wine"

# 1️⃣ Copy the patched binaries (replace the existing ones)

cp -f /tmp/wine64-patched/bin/wine64          "${BIN_DIR}/wine64"
cp -f /tmp/wine64-patched/bin/wine64-preloader "${BIN_DIR}/wine64-preloader"
cp -f /tmp/wine64-patched/bin/wineserver       "${BIN_DIR}/wineserver"
cp -f /tmp/wine64-patched/bin/wineloader       "${BIN_DIR}/wineloader"

# 2️⃣ Copy the patched DLLs / .so files

cp -f /tmp/wine64-patched/lib/wine/x86_64-windows/ntoskrnl.exe "${LIB_DIR}/x86_64-windows/ntoskrnl.exe"
cp -f /tmp/wine64-patched/lib/wine/x86_64-unix/ntdll.so "${LIB_DIR}/x86_64-unix/ntdll.so"

# (repeat for any other patched modules you need, e.g. kernel32.dll)

```python

> **Important** – Keep the original files as backups (`*.cxorig`) before overwriting, in case you need to revert.

---

### 4. Update the bundle identifier (`CFBundleIdentifier`)

CrossOver’s original identifier is `com.codeweavers.CrossOver`. Changing it prevents the **Gryphline launcher** and bottle launchers from being routed to the stock CrossOver app.

```bash

# Edit the Info.plist (use /usr/bin/plistutil or a text editor that preserves XML)

/usr/bin/plistutil -replace "CFBundleIdentifier" \
  "$APP/Contents/Info.plist" \
  "$APP/Contents/Info.plist" <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- other keys … -->
    <key>CFBundleIdentifier</key>
    <string>com.codeweavers.CrossOvEF</string>   <!-- note the trailing “EF” -->
</dict>
</plist>
EOF
```bash

> **Why?**  
> The Gryphline launcher creates its own `Menu Helper` and `Bottle Helper` binaries that embed the identifier. If they still point to `com.codeweavers.CrossOver`, they will launch the unpatched CrossOver and the anti‑cheat patches will be ignored.

---

### 5. Re‑sign the bundle and remove quarantine

```bash

# 5.1  Remove any quarantine attribute (required for ad‑hoc signing)

xattr -drs com.apple.quarantine "$APP"

# 5.2  Remove the existing CodeSignature (CXPatcher‑style) – this is optional but recommended

# because we will add our own ad‑hoc signature.

rm -rf "$APP/Contents/CodeSignature"
rm -f "$APP/Contents/CodeResources"

# 5.3  Re‑sign the bundle with an ad‑hoc signature (no certificate needed)

codesign --force --deep --sign - --preserve-metadata=entitlements "$APP"

# 5.4  Verify the signature

codesign --verify --deep --strict "$APP"
spctl -a -vv "$APP"   # should report “accepted”
```bash

> **Explanation**  
> - **Quarantine removal** (`xattr -drs`) tells Gatekeeper that the bundle is trusted.  
> - **Code signing** with `-` creates an *ad‑hoc* signature that is sufficient for a modified bundle on Apple Silicon. The bundle’s existing entitlements (e.g., `com.apple.security.cs.disable-library-validation`) are preserved via `--preserve-metadata=entitlements`.  
> - **No SIP disable** is required – SIP only protects Apple‑preinstalled apps; user‑installed apps like CrossOver are freely modifiable.

---

### 6. Verify the bundle is usable

```bash

# 6.1  Launch the patched app (first launch may take a few seconds)

open /Applications/CrossOver_Endfield_Patch.app

# 6.2  Verify the graphics backend inside a bottle

# (use the bottle you created for Arknights Endfield)

CX_LOG="$HOME/endfield-debug/$(date +%s)/cxlog.txt"
CXBIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine"
"$CXBIN" --bottle "Arknights Endfield" --debugmsg "+process,+module,+loaddll" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" >"$CX_LOG" 2>&1

# 6.3  Look for the backend line

grep "using" "$CX_LOG" | grep "graphics backend"

# Expected output: "using d3dmetal as the graphics backend"

```bash

If you see the expected backend line, the swap succeeded.

---

## Detailed Explanations

### 5.1. Why SIP does **not** need to be disabled

- System Integrity Protection (SIP) only restricts modifications to **Apple‑preinstalled** applications (Safari, Terminal, etc.).  
- `CrossOver.app` lives in `/Applications` but is **user‑installed**, so SIP’s filesystem protection does **not** apply.  
- The real barriers are **code‑signing** and **quarantine** attributes, both of which are handled in step 5 above.

> **Reference:** Apple’s official documentation – *System Integrity Protection* (https://support.apple.com/guide/mac-help/mh-mh001/mac).

### 5.2. Bundle identifier and launcher seed templates

- **CFBundleIdentifier** must be unique across all CrossOver instances. Changing it to `com.codeweavers.CrossOvEF` (or any other unique reverse‑DNS string) ensures that the **Gryphline launcher** and **bottle launchers** always target the patched app.  
- The **seed templates** (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) contain the identifier in their embedded `Info.plist`. After you change the bundle identifier, re‑sign the helper binaries (ad‑hoc) and re‑pack them, or simply let the **Automated Setup** wizard do it for you (it detects the new identifier automatically).  

> **Reference:** [05‑swapping-into-crossover.md](05-swapping-into-crossover.md) – “Launcher vs. direct wine path”.

### 5.3. Bottle configuration and graphics backend

After the bundle is ready, create (or reuse) the **Arknights Endfield** bottle:

```bash
./scripts/create-bottle.sh "Arknights Endfield"
```bash

The script sets the following defaults (editable via the GUI or `cxbottle.conf`):

| Setting | Key | Default |
|---------|-----|---------|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal` (D3DMetal) |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `0` (disable) |
| High‑Resolution Mode | `CX_HIGH_RES_MODE` | `0` (off) |

You can verify the backend with:

```bash
CX_LOG="$HOME/debug/$(date +%s)/cxlog.txt"
"$CXBIN" --bottle "Arknights Endfield" --debugmsg "+process,+module,+loaddll" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" 2>&1 | grep "using"
```bash

You should see `using d3dmetal as the graphics backend`.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | The bundle still carries a `com.apple.quarantine` xattr or the outer bundle signature is broken. | Run `xattr -drs com.apple.quarantine "$APP"` and re‑run the ad‑hoc `codesign` command. |
| **Exit code 137** (process killed) on launch | The bundle’s signature is invalid or the bundle was moved after signing. | Re‑sign the bundle (step 5) **
