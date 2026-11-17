# Swapping into CrossOver

> **Purpose** – Replace CrossOver’s stock Wine modules with the patched Wine modules that enable **Arknights: Endfield** to run on Apple Silicon macOS.  
> This page documents the **scripted** and **manual** methods, the required prerequisites, verification steps, and common pitfalls.

---

## Table of Contents

1. [Why Swap?](#why-swap)  
2. [Prerequisites](#prerequisites)  
3. [Scripted Method](#scripted-method)  
  - [Running `swap-into-crossover.sh`](#running-swap-into-crossoversh)  
  - [What the script does](#what-the-script-does)  
4. [Manual Method](#manual-method)  
  - [Copying the patched modules](#copying-the-patched-modules)  
  - [Re‑signing the patched bundle](#re‑signing-the-patched-bundle)  
  - [De‑quarantining the bundle](#de‑quarantining-the-bundle)  
5. [Verification](#verification)  
  - [Check the log for backend selection](#check-the-log-for-backend-selection)  
  - [Verify the graphics backend is D3DMetal](#verify-the-graphics-backend-is-d3dmetal)  
6. [Common Pitfalls & Troubleshooting](#common-pitfalls--troubleshooting)  
7. [Reverting the Changes](#reverting-the-changes)  
8. [Additional Notes](#additional-notes)  
9. [See Also](#see-also)  

---

## 1. Why Swap? <a name="why-swap"></a>

CrossOver ships a **stock Wine 11.0** build that:

- Uses **wined3d** as the D3D11 backend (the “wined3d” DLL in `system32`).  
- Does **not** load the patched `ntdll.so`, `kernel32.dll`, or `ntoskrnl.exe` that fix the Rosetta‑2 exception handling and ACE anti‑cheat issues.  

Because the game’s **ACE anti‑cheat** and **VMProtect/TenProtect** protector (`EndfieldBase.dll`) rely on Rosetta‑2 signal handling, the game aborts with a stack‑overflow loop before ACE can load.  

Swapping the three patched modules into a copy of `CrossOver.app` gives the game the exact Wine environment that the Linux dw‑proton patches provide, while still letting CrossOver supply D3DMetal, MetalFX, and the rest of its graphics stack.

---

## 2. Prerequisites <a name="prerequisites"></a>

| Item | Requirement | How to verify |
|------|-------------|---------------|
| **CrossOver version** | **26.3** (or 27.0 Preview) – the Wine ABI must match the patched Wine build. | `defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString` |
| **Patched Wine** | Built from the **Endfield_FineWine** source tree, using the **`win32on64`** toolchain (Rosetta 2). | `file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64` → should be **x86_64** (Rosetta) |
| **Patched modules** | `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` from the `patches/x64/stage1-macos/` directory (or the `scripts/build-wine.sh` build). | Verify file hashes against the upstream `patches/` directory. |
| **Code‑signing & SIP** | The patched bundle must be **ad‑hoc signed** (no Apple Developer ID needed). | `codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app` |
| **Quarantine flag** | The bundle must **not** carry the `com.apple.quarantine` xattr (otherwise macOS will kill the process on launch). | `xattr -l /Applications/CrossOver_Endfield_Patch.app` → should show no `com.apple.quarantine` entry. |
| **Bottle configuration** | The bottle must have `CX_GRAPHICS_BACKEND=d3dmetal` (or `dxmt`) set in `cxbottle.conf`. | `cat ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf` |

> **Note** – The **scripted** method (`swap-into-crossover.sh`) automates all of the above. The **manual** method is useful for learning or for environments where the script cannot be executed (e.g., CI pipelines).

---

## 3. Scripted Method <a name="scripted-method"></a>

### 3.1 Running `swap-into-crossover.sh` <a name="running-swap-into-crossoversh"></a>

```bash

# From the repository root:

./scripts/swap-into-crossover.sh
```python

**Optional flags** (useful for CI or custom bottles):

| Flag | Description |
|------|-------------|
| `--app <path>` | Path to a *different* patched CrossOver.app (e.g. a copy you created yourself). |
| `--bottle <name>` | Use a bottle other than the default `Arknights Endfield`. |
| `--importer <path>` | Point to a custom EFMI importer folder (useful for testing). |
| `--chain-mode <path|copy>` | Choose how the `proxy_d3d11` target is supplied (`path` = absolute `Z:\` path, `copy` = copy next to EFMI). |
| `--skip-app-patch` | Skip the app‑bundle copy step – useful if you already have a patched app. |
| `MOD_CHAIN=1` | Enable the mod‑chain step (default is `0`). |

### 3.2 What the script does (high‑level) <a name="what-the-script-does"></a>

1. **Detects** the CrossOver app bundle (`CrossOver_Endfield_Patch.app`) and the target bottle.  
2. **Copies** the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into `Contents/SharedSupport/CrossOver/lib/wine/`.  
3. **Ensures** the `CX_GRAPHICS_BACKEND` backend is set to `d3dmetal` (or `dxmt`) in the bottle’s `cxbottle.conf`.  
4. **Adds** a marker line in the EFMI `d3dx.ini` file (`; FineWine chain: …`) and writes a state file (`EFMI/d3dx.ini.finewine-chain`).  
5. **Re‑signs** the outer bundle (`codesign --force --sign -`) and removes the quarantine flag (`xattr -drs com.apple.quarantine`).  
6. **Verifies** that the patched modules are present and that the `d3dx.ini` marker is present.  

If any step fails, the script exits with a clear error message and prints the relevant log path.

### 3.3 Example command

```bash

# Use the default bottle, enable the mod‑chain step, and point to a custom app bundle:

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh --app /Users/me/CrossOver_Endfield_Patch.app --bottle "Arknights Endfield"
```bash

The script will:

- Print progress messages (e.g., “Copying ntdll.so…”, “Re‑signing bundle…”).  
- Write a log file to `~/endfield-debug/<timestamp>/cxlog.txt`.  
- Exit with status `0` on success, non‑zero on failure.

---

## 4. Manual Method <a name="manual-method"></a>

> **When to use** – You need full control, want to understand each step, or the script cannot be executed (e.g., on a restricted CI runner).

### 4.1 Copying the patched modules <a name="copying-the-patched-modules"></a>

```bash

# 1️⃣  Make a copy of the CrossOver app (preserve the original!)

APP="/Applications/CrossOver.app"
DEST="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn "$APP" "$DEST"

# 2️⃣  Locate the patched modules (adjust paths if you built them elsewhere)

PATCHED_ROOT="$(pwd)/build/wine-build64"   # <-- adjust to where you built Wine

# ntdll.so (Rosetta 2 signal fixes + NtDelayExecution)

cp "$PATCHED_ROOT/dlls/ntdll/ntdll.so" \
   "$DEST/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"

# kernel32.dll (int3‑stub KiUser*Dispatcher)

cp "$PATCHED_ROOT/dlls/kernel32/kernel32.dll" \
   "$DEST/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll"

# ntoskrnl.exe (em‑backports)

cp "$PATCHED_ROOT/dlls/ntoskrnl.exe/ntoskrnl.exe" \
   "$DEST/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

> **Tip:** Keep the original files (`*.cxorig`) as backups; the script does this automatically.

### 4.2 Re‑signing the patched bundle <a name="re‑signing-the-patched-bundle"></a>

```bash

# 1️⃣  Remove any quarantine flag that may have been set by a previous launch

xattr -drs com.apple.quarantine "$DEST"

# 2️⃣  Strip the existing code signature (CXPatcher style)

# – this removes the CodeResources and _CodeSignature directories

rm -rf "$DEST/Contents/CodeResources"
rm -rf "$DEST/Contents/_CodeSignature"

# 3️⃣  Re‑sign the bundle ad‑hoc (required on Apple Silicon)

codesign --force --deep --sign - --preserve-metadata=entitlements "$DEST"

# 4️⃣  Verify the signature

codesign --verify --deep --strict "$DEST"
```bash

> **Why ad‑hoc?**  
> The patched binaries are **not** signed by Apple, and the bundle’s original signature is invalidated once you replace the Wine binaries. An ad‑hoc signature (`-`) tells macOS “this bundle is trusted for this developer only” and allows the ad‑hoc‑signed binaries to load.

### 4.3 De‑quarantining the bundle <a name="de‑quarantining-the-bundle"></a>

```bash

# Remove the quarantine flag (if it is still present)

xattr -drs com.apple.quarantine "$DEST"

# Optional: also clear the FinderInfo extended attribute (prevents “resource fork” warnings)

xattr -rd com.apple.FinderInfo "$DEST"
```bash

After these steps the bundle should launch without the “damaged” dialog.

---

## 5. Verification <a name="verification"></a>

### 5.1 Check the log for backend selection <a name="check-the-log-for-backend-selection"></a>

The script (or manual steps) writes a detailed log to `~/endfield-debug/<timestamp>/cxlog.txt`.  
Search for the line:

```bash
set_graphics_backend using d3dmetal as the graphics backend
```bash

If you see this line, the backend has been applied correctly.

### 5.2 Verify the graphics backend is D3DMetal <a name="verify-the-graphics-backend-is-d3dmetal"></a>

```bash

# Inside the bottle (e.g. via the CrossOver GUI → Advanced → Graphics)

# or via the command line:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+process" --wait-children \
    "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-debug/$(date +%s)/cxlog.txt
```bash

Then grep:

```bash
grep "using d3dmetal" ~/endfield-debug/*/cxlog.txt
```bash

You should see a line similar to:

```bash
set_graphics_backend using d3dmetal as the graphics backend
```bash

If you see `using wined3d` instead, the backend is still the stock wined3d and the swap failed.

### 5.3 Verify the game actually runs past the login screen

```bash

# Launch via the Gryphline launcher (recommended)

open /Applications/CrossOver_Endfield_Patch.app

# In the launcher, click **Launch** → **Launch with DirectX 11**

# The game should reach the login screen and then the main menu.

```html

If the game crashes immediately after the launcher, re‑run the verification steps and ensure the `d3dx.ini` marker is present.

---

## 6. Common Pitfalls & Troubleshooting <a name="common-pitfalls--troubleshooting"></a>

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened.”** | Quarantine flag (`com.apple.quarantine`) still present or bundle signature missing. | `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then re‑sign with `codesign --force --deep --sign -`. |
| **Game launches but shows a white/blank screen.** | Wrong graphics backend (still using wined3d). | Verify `CX_GRAPHICS_BACKEND` in `cxbottle.conf`; re‑run the script or manually set `CX_GRAPHICS_BACKEND=dxmt` or `d3dmetal`. |
| **Log shows “failed to create device and context (80004005)”.** | `ntdll.so` missing the `@loader_path/../../../lib64` rpath. | Run `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` then re‑sign. |
| **`CX_LOG` is empty** | You used a plain `WINEDEBUG` redirect instead of `CX_LOG`. | Use the script’s `--debugmsg` flag or set `CX_LOG` manually; do **not** rely on `WINEDEBUG`. |
| **Game crashes with `EXCEPTION_ACCESS_VIOLATION` at `0x6CD268`.** | The Rosetta 2 NOP‑skip fix (`0F 1F`) is missing from `ntdll.so`. | Re‑run the script (or manually copy `ntdll.so` from the patched build) – the script includes the NOP‑skip fix. |
| **`codesign` fails with “resource fork, Finder information, or similar detritus not allowed”.** | The bundle still carries the `com.apple.FinderInfo` xattr. | Run `xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app`. |
| **`wineboot` fails to start the prefix.** | The bottle’s `cxbottle.conf` points to a non‑existent path or the bottle name is misspelled. | Verify the bottle path in `cxbottle.conf` and re‑run `swap-into-crossover.sh` with `--bottle` flag. |

### 6.1 Re‑signing after a manual copy (common pitfall)

If you
