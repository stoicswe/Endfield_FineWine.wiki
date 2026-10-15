# Swapping into CrossOver

*Engineering Reference – Endfield_FineWine*  

This page describes how to **swap a custom‑patched Wine build into a copy of CrossOver** so that Arknights: Endfield can run with the anti‑cheat and graphics fixes that are otherwise impossible on macOS.  

The process involves:

1. Building a minimal 64‑bit Wine binary that contains the required patches.  
2. Deploying the patched binaries into a copy of **CrossOver.app**.  
3. Re‑signing the bundle and removing macOS quarantine attributes so the system will allow it to run.  

> **⚠️** The steps below assume you already have a working CrossOver installation (v 26.3 or newer) and that you have built the patched Wine according to the instructions in **[04‑building‑crossover‑wine.md](04-building-crossover-wine.md)**.  

---  

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [Build the patched Wine (quick recap)](#build-the-patched-wine)  
3. [Deploy the patched Wine into CrossOver](#deploy-the-patched-wine-into-crossover)  
4. [Code‑signing & quarantine handling](#code-signing--quarantine-handling)  
5. [Verification & launch](#verification--launch)  
6. [Troubleshooting](#troubleshooting)  
7. [References & further reading](#references--further-reading)  

---  

## Prerequisites

| Item | Why it’s needed | How to obtain |
|------|----------------|---------------|
| **CrossOver 26.3+** | The patched Wine must match the ABI of the bundled CrossOver (v 26.3 is the current supported version). | Download from <https://www.codeweavers.com/crossover> or use the App Store. |
| **Apple Silicon macOS 15 (Sequoia) or newer** | SIP and code‑signing behave differently on older macOS releases. | Verify with `sw_vers`. |
| **SIP (System Integrity Protection) enabled** | SIP protects the bundle’s signature; we must either keep SIP on and strip the quarantine attribute, or temporarily disable SIP (not recommended). | `csrutil status` – should show **“enabled”**. |
| **Homebrew (or equivalent) + Xcode Command Line Tools** | Required for building the patched Wine and for `codesign`. | `brew install --cask cross-over` (or download the .dmg). |
| **Signed, licensed CrossOver** | The patched Wine will be placed inside the CrossOver bundle; you must own a valid license. | Purchase from CodeWeavers or use a licensed copy you already have. |
| **`arch -x86_64`** (Rosetta 2) | The patched Wine is built for x86_64 and runs under Rosetta 2 on Apple Silicon. | `softwareupdate --install-rosetta --agree-to-license` if not already present. |

> **Note:** The build scripts (`scripts/build-wine.sh`, `scripts/swap-into-crossover.sh`) assume you are using **Rosetta 2** (x86_64) on Apple Silicon. A native arm64 CrossOver build would require a different approach and is not covered here.  

---  

## Build the patched Wine (quick recap)

The patched Wine is built with the same toolchain that CrossOver uses, but with the additional anti‑cheat and Rosetta‑2 fixes.  

```bash

# 1️⃣ Clone the repository (your fork or the official Endfield_FineWine repo)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Install build dependencies (Homebrew)

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# 3️⃣ Build the Wine (64‑bit only, under Rosetta 2)

./scripts/build-wine.sh all
```yaml

The script will:

- download the CrossOver 26.3 source tarball,  
- configure the build for **64‑bit only** (`--enable-win64 --disable-tests`),  
- apply all patches (including the Rosetta‑2 NOP‑skip and privileged‑instruction fixes),  
- compile the binaries, and  
- place the resulting `wine64` and `wine32on64` executables in `build/wine64/` and `build/wine32on64/`.  

> **Tip:** If you need to rebuild only the patched modules (e.g., after a change to `patches/stage2-dwproton`), you can run `./scripts/build-wine.sh apply` followed by `./scripts/build-wine.sh build`.  

---  

## Deploy the patched Wine into CrossOver

CrossOver ships its own Wine binaries inside `Contents/SharedSupport/CrossOver/bin`. The deployment script copies the freshly built binaries into a **copy** of the CrossOver app, then re‑signs the bundle.

```bash

# 1️⃣ Make a copy of the original CrossOver.app (so you keep the original untouched)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Run the deployment script (it does the heavy lifting)

./scripts/swap-into-crossover.sh
```text

### What the script does

| Step | Action | Why it matters |
|------|--------|--------------|
| **Copy** | `cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app` | Keeps the original CrossOver untouched; you can always revert. |
| **Swap binaries** | Copies `wine64`, `wine32on64`, `wineserver`, `wineloader`, and the three patched DLLs (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into `Contents/SharedSupport/CrossOver/lib/wine/`. | Only the required modules are replaced; the rest of CrossOver’s graphics stack (D3DMetal, DXMT, DXVK) remains unchanged. |
| **Patch the bundle identifier** | Updates `CFBundleIdentifier` to `com.codeweavers.CrossOvEF` and seeds the launcher archives (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`). | Guarantees that any bottle launched from the patched app will use the correct Wine path. |
| **Re‑sign the bundle** | `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` | macOS requires a valid signature for any app that runs under SIP. The ad‑hoc signature (`-`) is sufficient because the bundle’s entitlements are already present. |
| **Remove quarantine** | `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` | Strips the quarantine flag that would otherwise block execution of the bundle. |
| **Verify** | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` | Confirms the signature is valid before the first launch. |

> **⚠️** The script **does not** modify the original CrossOver.app. If you ever need to revert, simply delete the patched copy and launch the original app.  

---  

## Code‑signing & quarantine handling

### 1. Why we need to re‑sign

macOS enforces **System Integrity Protection (SIP)** and **code‑signing**. After we replace the Wine binaries, the bundle’s original signature is no longer valid because the embedded PE files (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are not signed by Apple.  

If you try to launch the patched app **without** re‑signing, you will see:

```bash
CrossOver_Endfield_Patch is damaged and can't be opened.
```bash

### 2. Re‑signing the bundle

```bash

# Re‑sign the entire patched bundle (ad‑hoc signature)

codesign --force --deep --sign - \
         --preserve-metadata=entitlements \
         /Applications/CrossOver_Endfield_Patch.app
```bash

- `--deep` – signs all nested components (including the copied Wine binaries).  
> `--sign -` – uses an **ad‑hoc** signature; no Apple Developer ID is required, only that the bundle is signed.  

### 3. Remove the quarantine attribute

macOS marks any file that was downloaded from the Internet (or otherwise “untrusted”) with the `com.apple.quarantine` extended attribute. Even though the bundle is now signed, the quarantine flag can still cause the system to block execution.

```bash

# Remove the quarantine flag from the patched bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```bash

If you see a message like *“the app is damaged and can’t be opened”*, run the `xattr` command **again** after re‑signing; macOS sometimes re‑adds the flag on subsequent launches.

---  

## Verification & launch

### 1. Verify the bundle

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Should output: "verified"

```bash

If verification fails, double‑check that the `codesign` command used `--deep` and that the bundle’s entitlements were preserved (`--preserve-metadata=entitlements`).

### 2. Launch the game

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

- The app will appear in Launchpad and the Dock.  
- Click **Launch** (or double‑click the app). The **Gryphline launcher** should start, and the game should reach the login screen.  

If the game launches but immediately crashes, run a debug capture:

```bash
CX_LOG=~/endfield-debug/$(date +%s)/cxlog.txt \
CX_DEBUG=1 ./scripts/launch-endfield.sh
```bash

The log will contain the exact point of failure (e.g., a missing `ntoskrnl` export, a missing `lsass.exe`, or a protector exception).  

---  

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Quarantine flag still present or bundle not re‑signed. | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` **after** re‑signing. |
| **“Operation not permitted”** when running `codesign` | The bundle is still marked as **read‑only** (e.g., created by a non‑admin user). | `chmod -R u+w /Applications/CrossOver_Endfield_Patch.app` then re‑run `codesign`. |
| **`wine: cannot find ‘wine64’`** | The patched Wine binaries were not copied into the bundle. | Re‑run `swap-into-crossover.sh` and verify that `Contents/SharedSupport/CrossOver/bin/wine64` exists. |
| **Game crashes with “white screen”** | Wrong graphics backend (e.g., DX12 instead of DX11). | Ensure the game is launched with `-force-d3d11` or select **Launch with DirectX 11** in the Gryphline launcher. |
| **`0xe0000008` crash (renderer OOM)** | Chromium/QtWebEngine renderer inside the launcher fails. | Use the **direct wine path** (`scripts/launch-endfield.sh`) or the **double‑clickable `Arknights Endfield.app`** that bypasses the GUI launcher. |
| **`KeBugCheckEx 0x65636157`** (driver error) | Missing `lsass.exe` stub or ACE‑CORE driver not loading. | Ensure `lsass.exe` is present (the `ace-core/0007` patch adds it) and that the bottle’s `cxbottle.conf` has `CX_GRAPHICS_BACKEND=d3dmetal`. |
| **`0x6CD268` execute‑fault loop** (protector) | The Rosetta‑2 NOP‑skip fix is missing or the patched `ntdll.so` was not copied. | Verify that `Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so` contains the `0F 1F` NOP‑skip logic (see [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)). |

### Common “gotchas”

- **SIP‑protected bundle** – If you see “resource fork, Finder information, or similar detritus not allowed” when running `codesign`, the bundle still carries a `com.apple.provenance` xattr. Delete the attribute with `xattr -cr /Applications/CrossOver_Endfield_Patch.app` **before** re‑signing.  
- **Changing the bundle identifier** – The script changes `CFBundleIdentifier` to `com.codeweavers.CrossOvEF`. If you later edit the Info.plist manually, the signature will break again. Keep the identifier as‑is.  
- **Running the patched app from Launchpad** – Launchpad may still try to use the original CrossOver.app. Use the **direct app** (`/Applications/CrossOver_Endfield_Patch.app`) or the **custom launcher app** created by `scripts/make-launcher-app.sh`.  

---  

## References & Further Reading

- **Building the patched Wine** – see **[04‑building‑crossover‑wine.md](04-building-crossover-wine.md)**.  
- **Full deployment guide** – **[05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)** (includes manual steps).  
- **Code‑signing & quarantine** – see **[08‑risks‑unknowns‑open‑questions.md](08-risks‑unknowns‑open‑questions.md)** for the underlying macOS security model.  
- **Graphics & backend selection** – **[06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md)**.  
- **Troubleshooting** – **[troubleshooting.md](troubleshooting.md)**.  

---  

### Quick cheat‑sheet (copy‑paste)

```bash

# 1️⃣ Build patched Wine (if not already done)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2
./scripts/build-wine.sh all

# 2️⃣ Deploy into CrossOver

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
./scripts/swap-into-crossover.sh

# 3️⃣ Re‑sign & strip quarantine

codesign --force --deep --sign - \
         --preserve-metadata=entitlements \
         /Applications/CrossOver_Endfield_Patch.app
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app

# 4️⃣ Verify

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 5️⃣ Launch

open /Applications/CrossOver_Endfield_Patch.app
```text

If anything goes wrong, consult the **troubleshooting** section above or the linked docs.  

---  

*End of documentation.*
