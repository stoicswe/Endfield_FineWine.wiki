# the_working_solution

> **Status:** ✅ Working (2026‑07‑14) – Endfield: Endfield reaches the login screen on Apple Silicon macOS under a custom‑patched CrossOver Wine build.

---

## Overview

The **the_working_solution** page documents the complete workflow that makes **Arknights: Endfield** runnable on Apple Silicon macOS using a **custom‑patched CrossOver Wine** build.

- **FineWine** – a standalone menu‑bar app that creates its own Wine prefixes and runs Windows programs without any CrossOver installation.  
- **FineWine Patcher** – a SwiftUI app that patches a copy of **CrossOver** (the CodeWeavers Wine distribution) so that the anti‑cheat (ACE) and the VMProtect/TenProtect protector (`EndfieldBase.dll`) can be bypassed.

The two components work together:

1. **FineWine** creates a Wine prefix, installs the game, and launches it.  
2. **FineWine Patcher** patches the CrossOver app, swaps the required Wine modules, re‑signs the bundle and removes quarantine so the patched CrossOver can be launched.

Together they give a **fully functional, playable** Endfield experience on Apple Silicon macOS.

---

## Table of Contents

1. [Overview](#overview)  
2. [FineWine (standalone)](#finewine-standalone)  
3. [FineWine Patcher](#finewine-patcher)  
4. [Building the patched CrossOver](#building-the-patched-crossover)  
5. [Deploying the patched app](#deploying-the-patched-app)  
6. [Using the solution](#using-the-solution)  
7. [Troubleshooting](#troubleshooting)  
8. [References & further reading](#references--further-reading)  

---

## Overview

Arknights: Endfield was originally marked **“Installs, Will Not Run”** on macOS because:

- The **VMProtect/TenProtect** anti‑tamper (`EndfieldBase.dll`) raises execute‑fault exceptions that Wine on macOS cannot handle.  
- The **ACE** (Anti‑Cheat Expert) kernel driver (`ACE‑BASE.sys`) cannot load under Wine.

The solution consists of two complementary fixes:

| Component | What it does | Where it lives |
|-----------|--------------|----------------|
| **FineWine** (standalone) | Creates a Wine prefix, installs Endfield, runs the game. | `finewine-app/` (SwiftUI app) |
| **FineWine Patcher** | Patches a copy of **CrossOver**, swaps the required Wine modules, re‑signs the bundle and removes quarantine. | `patcher-app/` (SwiftUI app) + `scripts/` (build & swap scripts) |

The workflow is:

```text
FineWine → creates a Wine prefix → installs Endfield → launches via its menu bar
FineWine Patcher → patches CrossOver → swaps Wine modules → re‑signs → removes quarantine
FineWine → launches the patched CrossOver → Endfield runs under the patched Wine
```text

---

## FineWine (standalone)

### What it is

FineWine is a **stand‑alone menu‑bar app** that:

- Manages **Wine prefixes** (similar to CrossOver bottles).  
- Installs Windows programs (including Endfield) into those prefixes.  
- Provides a **menu‑bar UI** to create, run, and manage prefixes.  

FineWine does **not** require a pre‑installed CrossOver installation; it bundles its own minimal Wine build (x86_64 under Rosetta 2) and uses the same patches that the Patcher applies to CrossOver.

### Quick start

```bash

# 1. Download the latest FineWine zip from the releases page

# 2. Unzip and move FineWine.app to /Applications

# 3. Open FineWine.app → “New Prefix” → give it a name (e.g. “Endfield”) → “Standard” profile

# 4. Right‑click the prefix → “Run Installer…” → select the Endfield Windows installer

# 5. When the game appears in the prefix list, click “Launch” from the menu bar.

```sql

FineWine automatically sets the correct graphics backend (`d3dmetal` by default) and applies the required launch flags (`-force-d3d11`).

### Key features

| Feature | Description |
|---------|-------------|
| **Prefix management** | Create, rename, delete, and switch between Wine prefixes. |
| **Built‑in installer** | Runs the official Endfield Windows installer inside the prefix. |
| **Menu‑bar UI** | All actions are reachable from the macOS menu bar. |
| **No CrossOver required** | Works on a fresh macOS install; only the Apple‑silicon hardware and macOS 15+ are needed. |
| **Supports DirectX 11** | Endfield defaults to Vulkan; FineWine forces `-force-d3d11` so the game uses the mature D3DMetal/DXMT path. |

---

## FineWine Patcher

### What it is

FineWine Patcher is a **SwiftUI app** that:

- Copies a **licensed CrossOver** installation (the user must own a licensed copy).  
- Patches the **Wine modules** required for the anti‑cheat bypass (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
- Re‑signs the bundle and removes the quarantine flag so macOS will allow it to launch.  
- Optionally patches the **GPTK4** graphics stack for better performance.

The patched CrossOver can then be launched **exactly like a normal CrossOver bottle**, but with the anti‑cheat and protector issues resolved.

### Quick start (using the Patcher app)

```bash

# 1. Install CrossOver 26.3 (or newer) – licensed copy.

# 2. Download the latest FineWine Patcher zip from the releases page.

# 3. Unzip and move FineWine Patcher.app to /Applications.

# 4. Open FineWine Patcher.app → “Patch CrossOver”.

# 5. Choose the CrossOver.app you own (e.g. /Applications/CrossOver.app).

# 6. The app creates /Applications/CrossOver_Endfield_Patch.app.

# 7. Launch the patched app → it appears in the menu bar.

# 8. Open the patched CrossOver → create a new bottle (or use an existing one) → install Endfield.

# 8. Launch Endfield from the patched CrossOver → login screen appears.

```text

The Patcher app also offers an **Automated Setup** button that performs steps 4‑6 automatically (creates the patched app, patches CrossOver, and creates a ready‑to‑use bottle).

### Key features

| Feature | Description |
|---------|-------------|
| **CrossOver patching** | Swaps the three core Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with patched versions that contain the Rosetta‑2 and ACE fixes. |
| **Code‑signing & quarantine removal** | Uses `codesign --force --sign -` and `xattr -drs com.apple.quarantine` so macOS treats the bundle as trusted. |
| **GPTK4 optional** | If enabled, the Patcher also installs Apple’s Game Porting Toolkit 4 (D3DMetal 4) for better performance. |
| **Cross‑platform** | Works on Apple Silicon (M1‑M4) and Intel Macs (via Rosetta 2). |
| **No CrossOver source required** | Only a **licensed** CrossOver installation is needed; the Patcher does not redistribute any proprietary binaries. |

---

## Building the patched CrossOver

The patched CrossOver is built from the **CrossOver source** (v26.3) with a **custom Wine build** that includes the required patches. The steps are:

1. **Clone the CrossOver source** (v26.3) and the **Wine source** (v11.0).  
2. **Apply the patch set** (`patches/x64/stage1-macos/`, `patches/x64/stage2-dwproton/`, `patches/runtime/`).  
3. **Build Wine** with the required compiler flags (`-arch arm64`, `-enable-win64`, `-enable-win32on64`, `-enable-archs=arm64ec,aarch64`).  
4. **Compile the patched Wine binaries** (`wine64`, `wine32on64`, `wineserver`).  
5. **Patch the CrossOver bundle** (swap the binaries, copy the `lib64/apple_gptk` payload, adjust `cxbottle.conf`).  
6. **Re‑sign the bundle** (`codesign --force --sign -`) and remove the quarantine flag (`xattr -drs com.apple.quarantine`).  

Full details are in **[04‑building-crossover-wine.md](04-building-crossover-wine.md)** and the **`scripts/`** directory.

---

## Deploying the patched app

1. **Patch CrossOver** with FineWine Patcher (see above).  
2. **Create a bottle** in the patched CrossOver (`CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/Bottles/Arknights Endfield`).  
3. **Launch the patched CrossOver** → the game’s installer runs inside the patched Wine prefix.  
4. **Launch Endfield** from the patched CrossOver → the login screen appears and the game is playable.

> **Note:** The patched CrossOver **must** be launched from the **menu bar** (the Patcher app creates a new app bundle with the correct bundle identifier). Launching the original CrossOver.app will bypass the patches and the game will still fail.

---

## Using the solution

### 1. Launch via FineWine (standalone)

*Open FineWine → New Prefix → “Endfield” → “Standard” → “Run Installer” → “Launch”.*  
FineWine automatically applies the required graphics backend (`d3dmetal`) and the `-force-d3d11` flag, so the game runs under the mature D3DMetal/DXMT path.

### 2. Launch via FineWine Patcher (patched CrossOver)

1. Launch **FineWine Patcher.app** → “Patch CrossOver”.  
2. Choose the **licensed** CrossOver.app → the patched app is created.  
3. Launch **CrossOver_Endfield_Patch.app** → the patched CrossOver appears in the menu bar.  
4. Create a **new bottle** (or reuse an existing one) → install Endfield → launch.

### 5. Common launch flags

| Flag | Meaning |
|------|---------|
| `-force-d3d11` | Forces DirectX 11 (the recommended backend). |
| `-dxmt` | Uses DXMT (D3D11 → Metal) backend – works with the patched modules. |
| `-dxvk` | Uses DXVK (Vulkan → MoltenVK) – not recommended for Endfield. |
| `-force-metal` | Forces D3DMetal (DX12) – not needed for Endfield. |

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver is damaged and can’t be opened”** | Quarantine flag still present or bundle not re‑signed. | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` and re‑sign with `codesign --force --sign -`. |
| **Game crashes immediately after launch** | Missing or mismatched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`). | Re‑run the Patcher → ensure “Patch CrossOver” completes without errors. |
| **White/blank screen** | Wrong graphics backend (e.g., DX12 instead of DX11). | In the game’s graphics settings, select **DirectX 11** (or use the launcher’s “Launch with DirectX 11”). |
| **Game launches but ACE shows “driver error 13”** | Anti‑cheat still sees the original Wine modules. | Verify that the patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` are present in `lib/wine/...` and that the bundle is re‑signed. |
| **Launcher window disappears instantly** | The Gryphline launcher’s Chromium renderer crashes under Wine. | Use the **direct `wine` command** launch path (see [installation.md §5](installation.md#5-run-the-game)). |
| **Performance is low (≤30 FPS)** | Memory pressure on a 16 GB Mac. | Close browsers, Discord, and other heavy apps; lower texture/render‑scale settings; enable **MSync** in the bottle’s Advanced Settings. |
| **“EndfieldBase.dll” crashes with execute‑fault** | Rosetta 2 NOP‑handling bug (plain `0F 1F` NOP). | Ensure the **stage‑1 patch** (`patches/x64/stage1-macos/`) is applied to the Wine build; rebuild Wine and re‑patch CrossOver. |

### Common log locations

- **`~/endfield-debug/<timestamp>/cxlog.txt`** – full Wine debug log (use `CX_LOG` env var).  
- **`~/Library/Application Support/CrossOver/Bottles/<bottle>/finewine-run.log`** – Patcher‑specific logs.  
- **`~/Library/Logs/DiagnosticReports/`** – system crash reports (if the process is killed).

---

## References & further reading

| Document | What it covers |
|----------|----------------|
| **[installation.md](installation.md)** | Full requirements, building the patched Wine, creating bottles, and running the game. |
| **[graphics-performance.md](graphics-performance.md)** | Backend selection, performance targets, and tuning notes. |
| **[14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** | Measured memory/CPU/GPU behaviour on 16 GB Macs and the memory‑pressure freeze. |
| **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** | Detailed analysis of the VMProtect/TenProtect protector fault and its fix. |
| **[14-ace-core-regression.md](14-ace-core-regression.md)** | The ACE‑Core regression (Oct 2026) and its fix. |
| **[13-working-solution.md](13-working-solution.md)** | The complete, step‑by‑step solution that got Endfield to the login screen. |
| **[04-building-crossover-wine.md](04-building-crossover-wine.md)** | Detailed build instructions for the patched Wine. |
| **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** | How to patch CrossOver, re‑sign, and remove quarantine. |
| **[07-load-ordering-and-chaining.md](07-load-ordering-and-chaining.md)** | How Wine resolves DLL loads and why the `proxy_d3d11` chain works. |
| **[08-patcher-integration-plan.md](08-patcher-integration-plan.md)** | How the mod‑chain support is wired into the patcher tools. |

---

*All information on this page reflects the state of the project as of **2026‑09‑23**. Future updates may modify steps or requirements.*
