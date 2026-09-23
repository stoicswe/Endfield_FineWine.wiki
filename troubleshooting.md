# Endfield_FineWine – Comprehensive Troubleshooting Guide

> **Purpose** – This document gathers every known failure mode when running **Arknights: Endfield** on an Apple Silicon Mac through a custom‑patched **CrossOver** Wine build. It is organized as a series of problem‑solution tables, diagnostic steps, and log‑analysis instructions so you can quickly identify the root cause and apply the appropriate fix.  

---  

## Table of Contents

1. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
2. [Installation & Setup](#installation--setup)  
3. [Common Installation Errors](#common-installation-errors)  
4. [Runtime & Launch Errors](#runtime--launch-errors)  
5. [Graphics & Rendering Problems](#graphics--rendering-problems)  
6. [Performance & Memory‑Pressure Issues](#performance--memory‑pressure-issues)  
7. [Configuration & Environment Issues](#configuration--environment-issues)  
8. [Debugging & Log Capture](#debugging--log-capture)  
9. [Log Analysis & Common Messages](#log-analysis--common-messages)  
10. [Integration & Compatibility Issues](#integration--compatibility-issues)  
10. [Escalation & Support](#escalation--support)  

---  

## 1. System Requirements & Prerequisites

| Requirement | Details | Verification |
|-------------|---------|--------------|
| **Mac hardware** | Apple Silicon (M‑series) – M1, M2, M3, M4, etc. Intel Macs are **not supported**. | `sysctl -n machdep.cpu.brand_string` → contains “Apple”. |
| **macOS** | macOS 15 (Sequoia) or newer. Tested on 26.5 and 27.0. | `sw_vers -productVersion`. |
| **CrossOver** | **26.2** (exact version). Licensed copy from CodeWeavers. | `defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString`. |
| **Rosetta 2** | Required for the x86_64‑under‑Rosetta Wine build. | `defaults read /usr/libexec/rosetta2` (should be present). Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **Xcode Command‑Line Tools** | `xcode-select --install`. | `xcode-select -p`. |
| **Homebrew** | Apple Silicon Homebrew (`/opt/homebrew`). | `brew --version`. |
| **Disk space** | ~5 GB for the build tree; ~20–60 min for a full build. | `df -h`. |
| **Game** | Licensed **Arknights: Endfield** (downloaded from Gryphline). | N/A. |

> **Note** – The patched Wine is **x86_64** and runs under Rosetta 2. The int3‑hack (`#ifdef __x86_64__`) only compiles for this architecture; a native arm64 CrossOver would not contain it.  

---  

## 2. Installation & Setup

### 2.1 Clone & Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One‑shot build (recommended)

./scripts/build-wine.sh all
```bash

If you prefer a step‑by‑step approach:

```bash
./scripts/build-wine.sh deps          # install Homebrew deps (bison, mingw-w64, meson, …)
./scripts/build-wine.sh fetch         # download CrossOver 26.2 source (~142 MB)
./scripts/build-wine.sh apply         # apply all 24 patches
./scripts/build-wine.sh configure     # 64‑bit only, under `arch -x86_64`
./scripts/build-wine.sh build         # make -j (≈20‑60 min)
```yaml

**Key points**

- The build produces an **x86_64** Wine (Rosetta‑translated) – no `win32on64` compiler is needed because Endfield is 64‑bit only.  
- Required Homebrew packages: `bison`, `mingw-w64`, `meson`, `pkg-config`, `freetype`, `gnutls`, `molten-vk`, `sdl2`, `gphoto2`, `gst-plugins-base`, `krb5`, `sane-backends`.  
- Verify `bison` version: `which bison` → must be **≥ 3.0** (Homebrew’s `bison` is fine).  

### 2.2 Deploy the Patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies the **stock** `CrossOver.app` to a staging folder.  
2. Replaces the three critical modules:  
  - `x86_64-unix/ntdll.so` (Rosetta signal fixes + QPC timing)  
  - `x86_64-windows/kernel32.dll` (int3‑stub for `KiUser*Dispatcher`)  
  - `x86_64-windows/ntoskrnl.exe` (em‑backports for ACE)  
3. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
4. Removes quarantine attributes (`xattr -drs com.apple.quarantine`).  

**If you edit files manually**, re‑seal the bundle:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```bash

> **Why re‑seal?** macOS will refuse to launch a bundle whose inner code signature is broken; stripping the seal and re‑signing restores execution.

### 2.3 Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

- Bottle name: **Arknights Endfield**  
- Settings applied automatically: Windows 11 64‑bit, **D3DMetal** backend, **DLSS** enabled, **MSync** enabled.  

You can also create a bottle manually via CrossOver’s GUI → *New Bottle* → *Windows 11 64‑bit* → *Advanced → Graphics → D3DMetal* → *DLSS* → *MSync*.

### 2.4 Install the Game

1. Open **CrossOver_Endfield_Patch.app**.  
2. Select the **Arknights Endfield** bottle.  
3. Click **Install Application into Bottle** → point to the Gryphline launcher (`GRYPHLINK_<ver>.exe`).  
4. Follow the in‑game login flow.  

> **Do NOT** use the stock CrossOver app – its unpatched Wine will abort before ACE loads.  

### 2.5 Launch the Game

- **Recommended** – Use the **Gryphline launcher** and select **“Launch with DirectX 11”** from the dropdown next to the **Start** button.  
- **Alternative** – Run `Endfield.exe` directly with the `-force-d3d11` flag (see `scripts/launch-endfield.sh`).  

---  

## 3. Common Installation Errors

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Bundle signature broken after manual edits or after the swap script. | Run `./scripts/swap-into-crossover.sh` again (it re‑seals the bundle). If you edited files by hand, re‑sign: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **“cannot be opened because the developer cannot be verified”** | macOS 15+ Gatekeeper blocks unsigned or improperly signed apps. | Remove quarantine: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`. Then re‑sign as above. |
| **Build fails with “Your bison version is too old”** | System `bison` (2.3) is on PATH before Homebrew’s `bison`. | Ensure Homebrew’s `bison` is first: `export PATH="/opt/homebrew/opt/bison/bin:$PATH"` or use `which bison` to verify. |
| **Configure step aborts with “cannot find wine64”** | CrossOver version mismatch (e.g., using 27‑Preview with 26.2 source). | Use CrossOver 26.2 (the version whose source matches the patched Wine). |
| **“cannot find libgnutls.30.dylib”** after swap | `ntdll.so` missing the required `@loader_path/../../../lib64` rpath. | Run `install_name_tool -add_rpath "@loader_path/../../../lib64" <path>/ntdll.so` then re‑sign. The swap script does this automatically. |
| **“Failed to load library libgnutls.30.dylib”** (dyld error) | The patched `ntdll.so` does not carry the required rpath; the loader can’t resolve its dependency. | Same as above – ensure the rpath is added and the bundle is re‑signed. |

---  

## 4. Runtime & Launch Errors

| Error / Symptom | Description | Root Cause | Solution |
|-----------------|-------------|------------|----------|
| **White / blank screen** (very common after a game update) | Game defaults to Vulkan or DirectX 12; CrossOver 26.2 cannot handle those renderers. | Vulkan → MoltenVK fails; DX12 → `vkd3d` cannot compile DXIL shaders. | **Force DirectX 11** – use the launcher’s “Launch with DirectX 11” option or launch with `-force-d3d11`. |
| **“unityplayer.dll missing or corrupt (error 1114)”** | DLL‑initialisation failure, usually from swapping graphics DLLs or launching the exe directly without proper working directory. | Wrong `d3d11/d3d12/dxgi.dll` or missing working directory. | Restore the default CrossOver DLLs (`lib/wine/x86_64-windows/*`). Launch via the Gryphline launcher (it sets the correct cwd). |
| **ACE “driver error 13” returns** | Patched `ntdll.so`/`ntoskrnl.exe` not loading; launching the **stock** CrossOver app instead of the patched one. | Verify you are running `CrossOver_Endfield_Patch.app`, not the regular CrossOver. | Double‑check the app bundle you start; ensure the bottle is the patched one. |
| **Two copies of the game running** | Direct `launch-endfield.sh` + launcher both start the game → file‑lock conflicts. | Quit both processes, then start only one. | Use the launcher only, or kill the extra process (`killall Endfield.exe`). |
| **Freeze with sound still playing on a 16 GB Mac** | Memory‑pressure freeze (see §7). | Force‑quit, free memory, relaunch. | Close heavy apps, run `sudo purge` (if available) or free swap, then restart. |
| **“Something else?”** | Any other crash not covered above. | Capture a failure log (see §8). | Run `./scripts/01-capture-failure.sh` and open an issue with the log. |

---  

## 5. Graphics & Rendering Problems

### 5.1 Renderer Selection

| Desired Path | How to set it | Why it works |
|--------------|---------------|--------------|
| **DirectX 11 (recommended)** | Launcher → **Launch with DirectX 11** (dropdown next to Start). | DX11 → D3DMetal → Metal; the mature translation path works reliably. |
| **DirectX 12** | Set in‑game graphics → **DX12** (if available). | Requires GPTK 4 (D3DMetal 4) and a recent CrossOver build; otherwise you’ll hit `vkd3d` compilation errors. |
| **Vulkan** | Not recommended on macOS via CrossOver; will white‑screen. | MoltenVK cannot translate the game’s DXIL shaders. |
| **DXMT (DXMT backend)** | Enable in **Advanced Settings → Graphics → DXMT**. | Good for DX11 titles; supports DLSS/MetalFX toggle. |

### 5.2 D3DMetal / GPTK4

- **CrossOver 26.2** ships **D3DMetal 3.0** (GPTK 3). This is sufficient for Endfield when forced to DX11.  
- **GPTK 4** (released June 2026) upgrades D3DMetal to version 4, adds MetalFX frame generation, and improves DX12 → Metal 4 translation.  
- To use GPTK 4:  

  1. Download the **Evaluation environment for Windows games 4.x** DMG from Apple’s developer site.  
  2. Mount the DMG, note the volume name (e.g., `GPTK_4`).  
  3. Run the swap script with the volume path:  

     ```bash
     GPTK_DIR="/Volumes/GPTK_4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

  4. Re‑sign and re‑quarantine the patched bundle.  

- **Caveats** – GPTK 4 requires macOS 27 (beta) and Metal 4; on macOS 26 stay with the bundled D3DMetal 3.0.  

### 5.3 Common Graphics Pitfalls

| Issue | Cause | Fix |
|-------|-------|-----|
| **White screen after a game update** | Game reset renderer to Vulkan/DX12. | Re‑select **DirectX 11** in the launcher. |
| **Black screen on later launches** | Corrupted in‑game settings/registry. | Delete `HKCU\Software\Gryphline\Endfield` and `…\sdk_data\…` via CrossOver → *Run Command* → `regedit`. Then log in again. |
| **High‑Resolution Mode (192 DPI) white screen** | Known bug – disables pixel doubling. | Keep **High Resolution Mode** **off** (see issue #2). |
| **Overwriting `d3d11/d3d12/dxgi.dll` with Apple GPTK copies** | Breaks `unityplayer.dll` init → Windows error 1114. | **Never** replace those DLLs manually. Restore defaults from a clean CrossOver install if needed. |
| **Launcher not listed in bottle** | Shortcuts not registered with CrossOver’s menu system. | Re‑register: `./scripts/create-bottle.sh` (re‑runs) or run `cxmenu --bottle "Arknights Endfield" --install`. |

---  

## 6. Performance & Memory‑Pressure Issues

### 6.1 Measured Behaviour (16 GB Mac)

| Metric | Typical Value (16 GB M4) | Remarks |
|--------|--------------------------|---------|
| **Game memory (Endfield.exe)** | 7.7 – 11 GB (depends on settings) | Unified memory – GPU allocations share the same pool. |
| **GPU memory in use** | 5.3 – 6.2 GB | GPU is the bottleneck only when memory is abundant. |
| **CPU usage (main thread)** | ~100 % of one core (Rosetta‑translated) | Main render loop is the primary CPU consumer. |
| **Swap usage** | 2.4 GB at launch → 4.9 GB in play | Swap grows as textures and areas load. |
| **Memory‑pressure freeze** | Occurs when free memory < ~20 MB and swap > 6 GB. | Force‑quit, free memory, relaunch. |

### 6.2 Settings that Play Well on 16 GB

| Setting | Recommended Value | Impact |
|---------|-------------------|--------|
| **Graphics Quality** | **Very Low** → **Medium** (lower first) | Reduces texture memory. |
| **Resolution** | 1800 × 1169 (More Space) or **Default** (1512 × 982) | Lower pixel count saves GPU/CPU. |
| **FPS cap** | 120 (or 60) | Keeps main thread from over‑working. |
| **Texture Quality** | **Medium** (or Low) | Main memory consumer. |
| **Shadow / Scene Details / Vegetation** | **Very important
: "theating"" ( the "ofe""" be a bit of a... The. [, being,,, e,,, e,,, exerci,,,, exercians,,, elxerciansus,, exercians<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>
