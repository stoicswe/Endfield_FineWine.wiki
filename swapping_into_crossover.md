# swapping_into_crossover

> **Engineering Reference** – How to replace CrossOver’s Wine modules with the patched versions required for **Arknights: Endfield** to run on Apple Silicon macOS.

---

## Overview

Arknights: Endfield uses **ACE (Anti‑Cheat Expert)**, a kernel‑driver + user‑mode anti‑cheat that cannot be loaded under stock CrossOver Wine. The solution is to **swap three core Wine modules** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with patched versions that:

1. Fix Rosetta 2 signal‑handling bugs (NOP‑skip, privileged‑instruction handling).  
2. Spoof the `KiUser*Dispatcher` int3 stubs used by the anti‑cheat.  
3. Provide the missing `ntoskrnl.exe` kernel exports that ACE expects.

Swapping these modules into a copy of **CrossOver.app** lets the game run under the patched Wine while keeping the rest of CrossOver (graphics, fonts, TLS, etc.) untouched.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **CrossOver** | **26.3** (exact ABI match). A licensed copy from <https://www.codeweavers.com/crossover>. |
| **macOS** | 27.0 (Sequoia) or newer. Rosetta 2 must be installed (`softwareupdate --install-rosetta --agree-to-license`). |
| **Hardware** | Apple Silicon (M‑series). Intel Macs are **not** supported. |
| **Disk / time** | ~5 GB for the build tree; the build itself takes ~10 min on an M4, longer on fewer cores. |
| **Patched Wine** | Built with `./scripts/build-wine.sh all` (or step‑by‑step) – produces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`). |
| **Xcode CLT / Homebrew** | `xcode-select --install` and `brew install` (bison, mingw‑w64, meson, pkg‑config, …). |
| **Rosetta 2** | Required for the x86_64‑only Wine build; verify with `file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64`. |

> **Note:** The patched Wine is **x86_64‑only** (run under Rosetta 2). A native arm64 CrossOver would not contain the `#ifdef __x86_64__` int3 hack that dw‑proton uses.

---

## Scripted deployment – `swap-into-crossover.sh`

The repository ships a helper script that automates the entire swap process.

### How to run it

```bash

# From the Endfield_FineWine root directory:

./scripts/swap-into-crossover.sh
```bash

The script performs the following steps (see `scripts/README.md` for full details):

1. **Copies** the installed CrossOver.app into a staging folder (`CrossOver_patched.app`).  
2. **Swaps** the three patched modules into the bundle’s `lib/wine` directory.  
3. **Adds the required `LC_RPATH`** to `ntdll.so` so that `cxcompatdb.so` can locate `libgnutls.30.dylib`.  
4. **Re‑signs** the bundle ad‑hoc (`codesign --force --sign -`).  
5. **Removes quarantine** (`xattr -drs com.apple.quarantine`).  
6. **Verifies** the bundle with `codesign --verify --deep --strict`.  

### Environment variables (optional)

| Variable | Meaning |
|----------|---------|
| `MOD_CHAIN` | Enable the “mod‑chain” step (full path to the backend `d3d11.dll`). |
| `MOD_BOTTLE` | Name of the CrossOver bottle (default: `Arknights Endfield`). |
| `MOD_APP` | Path to the patched CrossOver bundle (default: `$DEST_APP`). |
| `MOD_IMPORTER` | Explicit path to the EFMI importer folder (optional). |
| `MOD_CHAIN_MODE` | `"path"` (absolute `Z:\…`) or `"copy"` (stage next to EFMI). |
| `SKIP_APP_PATCH` | Run only the mod‑chain step, skipping the app copy/signing. |

> **Tip:** The script is safe to re‑run; it is idempotent for the module swap and will only re‑sign the bundle if the signature is missing or broken.

---

## Manual deployment (step‑by‑step)

If you prefer to do it by hand (e.g., for auditability), follow these steps.

### 1. Copy the CrossOver app

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
```bash

*Why?* The original `CrossOver.app` must stay untouched so you can always revert.

### 2. Swap the three patched modules

```bash
CXR="$APP/Contents/SharedSupport/CrossOver"
BUILD_ROOT="$(pwd)/build/wine-build64"

# ntdll.so (Unix side)

mv "$CXR/lib/wine/x86_64-unix/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so.cxorig"
cp "$BUILD_ROOT/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Add the rpath so cxcompatdb can find libgnutls.30.dylib

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# kernel32.dll (Windows side)

mv "$CXR/lib/wine/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll.cxorig"
cp "$BUILD_ROOT/dlls/kernel32/x86_64-windows/kernel32.dll" \
   "$CXR/lib/wine/x86_64-windows/kernel32.dll"

# ntoskrnl.exe (Windows side)

mv "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe" \
   "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe.cxorig"
cp "$BUILD_ROOT/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" \
   "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 3. Re‑sign the bundle

```bash

# Remove any existing quarantine / Finder info attributes

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re‑sign the whole bundle (ad‑hoc signature)

codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched bundle verifies"
```bash

### 4. Verify the swap

```bash

# Quick sanity check – the three modules should now be the patched ones

file "$CXR/lib/wine/x86_64-unix/ntdll.so"
file "$CXR/lib/wine/x86_64-windows/kernel32.dll"
file "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

If the files report the expected sizes and you see no “Mach‑O 64-bit” errors, the swap succeeded.

---

## Verified recipe (2026‑09‑28)

| Item | Value |
|------|-------|
| **CrossOver** | 26.3 (exact ABI match) |
| **macOS** | 27.0 (Sequoia) |
| **Hardware** | Apple M4 Pro (12‑core) |
| **Steps** | 1️⃣ Build patched Wine (`./scripts/build-wine.sh all`)  <br>2️⃣ Run `./scripts/swap-into-crossover.sh` (or manual steps) <br>3️⃣ Verify with `codesign --verify` <br>4️⃣ Launch `CrossOver_Endfield_Patch.app` → game reaches login screen |
| **Known issues** | - Bundle signature broken → exit 137 (fixed by re‑signing) <br>- ACE “driver error 13” → verify that `ntoskrnl.exe` and `kernel32.dll` are the patched versions |

> **⚠️** Do **not** edit files inside the patched bundle manually; the script handles signing and quarantine removal automatically.

---

## Common pitfalls & troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is damaged and can’t be opened”** (repeated) | Bundle signature missing or corrupted after swap. | Re‑run the script (it re‑signs) or manually re‑sign: `codesign --force --sign - "$APP"` and remove quarantine (`xattr -drs com.apple.quarantine "$APP"`). |
| **Exit 137** (process killed) | Bundle still carries a `com.apple.quarantine` xattr or the outer bundle is unsigned. | Remove quarantine (`xattr -drs com.apple.quarantine "$APP"`), then re‑sign (`codesign --force --sign - "$APP"`). |
| **ACE “driver error 13”** returns after swap | Patched `ntoskrnl.exe` or `kernel32.dll` not loaded (wrong path, wrong architecture). | Verify the modules are in the correct `lib/wine` sub‑directory and that they match the CrossOver Wine ABI (x86_64). |
| **White / blank screen** after a game update | Renderer reset to Vulkan/DX12. | Launch with **DirectX 11** (`-force-d3d11` or “Launch with DirectX 11” in the Gryphline launcher). |
| **Log files are empty** | Using a plain `WINEDEBUG` without `--debugmsg`. | Use `DEBUG=1 ./scripts/launch-endfield.sh` (full log) or `DEBUG=light` for lighter output. |
| **“The process cannot access the file…”** | Two instances of the game running (same bottle). | Quit both instances, then start one. |

### Debug logging

To capture a detailed log:

```bash
DEBUG=1 ./scripts/launch-endfield.sh   # full CrossOver log (heavy)
DEBUG=light ./scripts/launch-endfield.sh # only Wine errors (lighter)
```bash

You can also add `--debugmsg "+process,+seh,+module"` to the wine command to filter specific channels.

---

## Links to related documentation

- **[installation.md](installation.md)** – Full requirements, building the patched Wine, and bottle creation.  
- **[troubleshooting.md](troubleshooting.md)** – Common failures, log‑capture instructions, and fixes.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – Memory‑constrained Mac performance notes (useful after the swap).  
- **[13-working-solution.md](13-working-solution.md)** – The complete end‑to‑end story of how the game finally launched.  

---

## Additional notes

- **GPTK4** (Apple’s Game Porting Toolkit 4) is **optional**. It upgrades the bundled D3DMetal 3.0 to D3DMetal 4.0b2 and is recommended for higher FPS and lower RAM usage on macOS 27+. Install it via the “Evaluation environment for Windows games” DMG and let `swap-into-crossover.sh` pick it up automatically.  
- **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) is the preferred graphics backend for Endfield; it works with the patched modules and the `-force-d3d11` flag.  
- **Do NOT enable NVIDIA DLSS** in‑game; it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.  

---

## Summary

Swapping the three patched Wine modules into a copy of CrossOver.app is the core mechanism that enables **Arknights: Endfield** to run on Apple Silicon macOS. The process is fully scripted (`swap-into-crossover.sh`) and also reproducible manually. Follow the **verified recipe** (CrossOver 26.3, macOS 27.0, M4 Pro) and watch out for the common pitfalls listed above. Once the bundle is correctly signed and the modules are in place, launch the game through `CrossOver_Endfield_Patch.app` and you should see the login screen and be ready to play.  

For deeper engineering details, see the linked documentation pages (installation, troubleshooting, performance).
