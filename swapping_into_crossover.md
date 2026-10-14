# swapping_into_crossover

**Engineering Reference – Endfield_FineWine**  
*How to replace the Wine binaries inside a copy of CrossOver with the patched modules, re‑sign the bundle, and launch Arknights: Endfield.*

---

## Overview

Arknights: Endfield runs on macOS only when the **CrossOver** Wine environment is patched with three specific modules:

| Module | Purpose |
|--------|---------|
| `ntdll.so` | Rosetta 2 signal‑handling fixes (NOP‑skip, QPC timing) |
| `kernel32.dll` | `KiUser*Dispatcher` int3 stub (defeats ACE’s tpshell probe) |
| `ntoskrnl.exe` | 17 `ntoskrnl.exe` em‑backports required by ACE |

The **stock** CrossOver.app ships its own Wine binaries. To make Endfield work we must:

1. **Copy** the original CrossOver.app (so the stock version stays untouched).  
2. **Swap** the three patched modules into the copy’s `Contents/SharedSupport/CrossOver/lib/wine/` directory.  
3. **Add the required `LC_RPATH`** to `ntdll.so` so that `cxcompatdb.so` can locate `libgnutls.30.dylib`.  
4. **Re‑sign** the bundle with an ad‑hoc signature (macOS will otherwise flag it as “damaged”).  
5. **Move** the patched bundle into place (or keep it where you built it) and launch Endfield through it.

The steps below are the **verified recipe** that has been tested on an Apple M4 Pro (macOS 27.0, CrossOver 26.3) and on an M3 (macOS 26.5).

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **CrossOver version** | **26.3** (or any 26.x release that bundles Wine 11.0). Earlier versions may have a different Wine ABI. |
| **macOS** | 15 (Sequoia) or newer. Rosetta 2 must be enabled (`softwareupdate --install-rosetta --agree-to-license`). |
| **Rosetta 2** | Required because the patched Wine is built for **x86_64** and runs under Rosetta on Apple Silicon. |
| **Build tools** | `git`, `brew`, `xcode-select` (CLT), `make`, `clang`/`llvm` (if you need to rebuild Wine). |
| **Signed CrossOver** | A licensed CrossOver installation (26.3) from <https://www.codeweavers.com/crossover>. |
| **Disk space** | ~5 GB for the build tree; the patched bundle itself is ~6 GB after signing. |
| **Time** | Building the patched Wine takes ~20 min on an M4 (10‑core) – longer on fewer cores. |

> **NOTE** – The patched Wine is **x86_64** (Rosetta‑translated). A native arm64 CrossOver (dropping Rosetta) would not contain the `#ifdef __x86_64__` int3 hack, so the swap would not work.

---

## Step‑by‑step guide

### 1. Verify you have a compatible CrossOver

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected output: wine-11.0 (Wine 11.0)

# Verify Rosetta is active (x86_64 binary)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64

# Should show: Mach-O x86_64

```text

If the version is older than 26.3, upgrade via the CrossOver UI or reinstall.

---

### 2. (Optional) Build the patched Wine yourself

If you already have a pre‑built patched Wine you can skip this step. Otherwise:

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build deps → fetch → apply → configure → build

./scripts/build-wine.sh all
```bash

The resulting binaries appear in `build/wine64/`. Keep the path handy – you’ll need it for the swap.

---

### 3. Copy the original CrossOver.app

```bash

# Make a safe copy – never edit the stock app directly

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
```bash

> **Why copy?**  
> The original CrossOver must stay untouched so you can always revert, and the bottle configuration (`cxbottle.conf`) will still point to the unpatched app unless you change it.

---

### 4. Swap the three patched modules

The patched modules live in the Wine build directory (`build/wine64/`). Copy them into the patched app:

```bash

# Paths (adjust if you built Wine elsewhere)

PATCHED_WINE="../build/wine64"          # directory that contains the patched Wine
PATCHED_APP="/Applications/CrossOver_Endfield_Patch.app"

# 4.1 ntdll.so (Rosetta 2 fixes + QPC timing)

cp -a "$PATCHED_WINE/dlls/ntdll/unix/x86_64-unix/ntdll.so" \
      "$PATCHED_APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"

# 4.2 kernel32.dll (int3 spoof)

cp -a "$PATCHED_WINE/dlls/kernel32/x86_64-windows/kernel32.dll" \
      "$PATCHED_APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll"

# 4.3 ntoskrnl.exe (em‑backports)

cp -a "$PATCHED_WINE/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" \
      "$PATCHED_APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"
```javascript

> **What each file does**  
> *`ntdll.so`* – fixes the Rosetta 2 NOP‑fault and makes `NtDelayExecution` use high‑resolution QPC.  
> *`kernel32.dll`* – returns a naked `int3` (`0xCC`) for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` when the process name matches `Endfield.exe` or `EM-Win64-Shipping.exe`.  
> *`ntoskrnl.exe`* – provides the 17 kernel functions ACE expects (mutexes, process info, token handling, etc.).

---

### 5. Add the required `LC_RPATH` to `ntdll.so`

`cxcompatdb.so` (the bottle’s backend selector) loads `libgnutls.30.dylib` from `lib64/`. The patched `ntdll.so` must have an **rpath** that points to that directory.

```bash

# Add the rpath (relative to the bundle)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$PATCHED_APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
```bash

> **Why?**  
> Without the rpath, `cxcompatdb.so` cannot resolve `libgnutls.30.dylib` and the graphics backend (`d3dmetal`) fails to initialise, resulting in a white screen or “cannot create device” errors.

---

### 6. Re‑sign the bundle (ad‑hoc signature)

macOS will block a bundle whose **inner Mach‑O files are unsigned**. The easiest way is to give the whole bundle an **ad‑hoc signature** (no Apple Developer ID needed).

```bash

# Remove any existing quarantine attributes (they can interfere with signing)

xattr -drs com.apple.quarantine "$PATCHED_APP"

# Strip the original signature (CXPatcher does this automatically)

# If you have manually edited the bundle, ensure the signature is gone:

codesign --force --deep --remove-signature "$PATCHED_APP"

# Apply an ad‑hoc signature (the '-' means “no certificate”)

codesign --force --sign - --preserve-metadata=entitlements "$PATCHED_APP"

# Verify the signature

codesign --verify --deep --strict "$PATCHED_APP" && echo "✅ Patched bundle verifies"
```bash

**What this does**

- `--force` – overwrites any existing signature.  
- `--deep` – signs all nested binaries (the Wine PE files, the bundled D3DMetal payload, etc.).  
- `--preserve-metadata=entitlements` – keeps CrossOver’s original entitlements (camera, microphone, etc.) intact.  
- `--sign -` – creates an **ad‑hoc** signature that macOS accepts for unsigned‑loadable code.

> **Pitfall** – If you edited files inside the bundle manually, the signature may be broken. Run the `codesign` command **after** you have finished all manual edits.

---

### 7. Move the patched bundle into place (or keep it where you built it)

```bash

# Option A – replace the stock app (recommended for a clean setup)

sudo mv /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
sudo mv /Applications/CrossOver_Endfield_Patch.app /Applications/CrossOver.app

# Option B – keep both apps side‑by‑side (useful for testing)

# The patched app is already at /Applications/CrossOver_Endfield_Patch.app

# Launch it directly from Finder or via the command line:

open /Applications/CrossOver_Endfield_Patch.app
```python

> **Important** – The **stock** CrossOver.app must stay untouched. If you ever need to revert, just delete the patched copy.

---

### 8. Launch Endfield through the patched CrossOver

1. Open **CrossOver_Endfield_Patch.app** (or the newly moved `CrossOver.app`).  
2. In the **Bottles** list, select **Arknights Endfield**.  
3. Click **Launch** (or use the **“Launch with DirectX 11”** dropdown next to the Start button).  
4. The game should reach the login screen and become playable.

> **Debug tip** – If the game crashes immediately, run with increased Wine debug output:  

```bash
CX_LOG=~/endfield-debug/$(date +%s) \
CX_DEBUG=1 \
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```text

The log file (`~/endfield-debug/.../cxlog.txt`) will contain the exact point of failure.

---

## Verified recipe (2026‑09‑21)

The following one‑liner reproduces the exact steps that have been validated on an M4 Pro (macOS 27.0, CrossOver 26.3):

```bash

# 1. Copy stock CrossOver

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Copy patched modules (adjust paths if your build lives elsewhere)

cp -a build/wine64/dlls/ntdll/unix/x86_64-unix/ntdll.so \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
cp -a build/wine64/dlls/kernel32/x86_64-windows/kernel32.dll \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
cp -a build/wine64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe \
      /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# 3. Add rpath to ntdll.so

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# 4. Re‑sign the bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app

# 5. Verify

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && \
  echo "✅ Patched bundle verified"

# 6. Launch

open /Applications/CrossOver_Endfield_Patch.app
```bash

If every command succeeds and the game reaches the login screen, the swap is successful.

---

## Common pitfalls & troubleshooting

| Symptom | Likely cause | Fix |
|-----------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | The bundle’s **code signature is broken** (e.g., you edited files inside the app after signing). | Re‑run the **re‑sign step** (`codesign --force --sign - …`) **after** any manual edit. Ensure the quarantine attribute is removed (`xattr -drs com.apple.quarantine …`). |
| **Exit 137** (process killed) | The bundle’s **quarantine** or **SIP** protection is still active, or the inner Wine binaries are unsigned. | Remove quarantine (`xattr -drs com.apple.quarantine …`), re‑sign the bundle, and verify with `codesign --verify`. |
| **ACE “driver error 13” returns** | Patched `ntdll.so`/`kernel32.dll` not loaded, or the bottle’s `CX_GRAPHICS_BACKEND` is not set to `d3dmetal`/`dxmt`. | Verify the three modules are in the correct `lib/wine/` sub‑directory, and that the bottle’s `CX_GRAPHICS_BACKEND` is `d3dmetal` or `dxmt`. |
| **White / blank screen after a game update** | The game reset its renderer to **Vulkan** or **DirectX 12**; the patched CrossOver only supports **DirectX 11** under the `-force-d3d11` flag. | Launch via the Gryphline launcher’s **“Launch with DirectX 11”** option, or start `Endfield.exe` with `-force-d3d11`. Do **not** enable NVIDIA DLSS – it causes a black screen. |
| **Vulkan mode black screen after FPS/V‑Sync change** | CrossOver’s bundled MoltenVK (≤ 1.4.1) cannot handle swap‑chain recreation. | Upgrade MoltenVK to **1.4.2** (the `swap-into-crossover.sh` script does this automatically) or stay in DirectX 11 mode. |
| **Vulkan pipeline cache stale after module change** | The game re‑uses `vulkan_pso_cache.bin` compiled against the old `ntdll.so`. | Delete the cache file (`rm …/vulkan_pso_cache.bin`) and let the game rebuild it on the next launch. |
| **High RAM usage / memory‑pressure freeze** | Unified memory is exhausted (5‑6 GB GPU allocation + OS + other apps). | Close browsers, Discord, Creative Cloud, and any other heavy apps before launching. Use **Low** or **Very Low** graphics settings on 16 GB machines. |

---

## References & Further Reading

- **Installation & setup** – see **[installation.md](installation.md)**.  
- **Graphics & performance** – see **[graphics-performance.md](graphics-performance.md)** for backend choices, GPTK4, and DXMT usage.  
- **Troubleshooting** – see **[troubleshooting.md](troubleshooting.md)** for detailed error‑code explanations.  
- **Performance on 16 GB Macs** – see **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** for measured memory/CPU/GPU behaviour.  
- **Technical deep‑dive** – **[docs/09-implementation-roadmap.md](09-implementation-roadmap.md)** and **[docs/12-stage1-protector-fault.md](12-stage1-protector-fault.md)** cover the Rosetta 2 NOP‑fault investigation and the dw‑proton ACE patches.  

---

*End of documentation.*
