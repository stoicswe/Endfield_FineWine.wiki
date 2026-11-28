# Running the Game: *Arknights: Endfield* on Apple Silicon Mac

*(Getting Started section)*  

This page explains how to get **Arknights: Endfield** (and other Windows games) running smoothly on an Apple Silicon Mac using **FineWine** and the custom‑patched CrossOver Wine. It covers the two main products:

| Product | What it is | Needs CrossOver |
|---|---|---|
| **FineWine (standalone)** | A menu‑bar app with its own Wine runtime. No CrossOver required. | None |
| **FineWine Patcher** | Patches a copy of your licensed CrossOver 26.3 so the game’s protection and **ACE anti‑cheat** run uninterrupted. Your original CrossOver stays untouched. | Yes (CrossOver 26.3 + licensed) |

Both are provided as‑is; neither bypasses anti‑cheat. Use them at your own risk.

---

## 1. Project overview

- **Name**: `Endfield_FineWine`  
- **Description**: Runs *Arknights: Endfield* and other Windows games on Apple Silicon Macs via Wine compatibility layers built by the project.  
- **GitHub**: [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)  
- **Project website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)

> ⚠️ Both projects are compatible work (same category as Valve’s Proton on Linux). They do **not** give any in‑game advantage, nor circumvent DRM. Running a game in an unsupported configuration may violate its Terms of Service.

---

## 2. Quick start – FineWine (standalone)

A self‑contained menu‑bar application that manages Wine prefixes, runs programs installed in them, and creates a Mac app for each one.

1. **Download the newest FineWine zip** from the releases page:  
   <https://github.com/stoicswe/Endfield_FineWine/releases>
2. Unzip it and move `FineWine.app` to `/Applications`.
3. Open FineWine. FineWine lives in the menu bar; its manager window opens automatically.
4. Choose **New Prefix**, pick a profile (`Standard` or `Arknights: Endfield`) and give it a name.
5. Right‑click the prefix → **Run Installer…** → select the game’s Windows installer. Programs appear in the prefix’s list.
6. Start a program from the list or from the menu bar. **Make Shortcut App** puts it in `~/Applications/FineWine`.

> **Important note (32‑bit)**: 32‑bit Windows programs were tried, but 32‑bit games have not yet been tested. See the detailed README.

---

## 3. FineWine Patcher (patched CrossOver)

An app that turns a copy of **CrossOver 26.3** into a patched build that runs *Arknights: Endfield*. Your original CrossOver is never changed.

### Quick start (high‑level)

> **IMPORTANT** – Order matters!  
> 1. Install CrossOver 26.3 (licensed) and Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`.  
> 2. Download the latest **FineWine Patcher** from the releases page and open it.  
> 3. Choose **Automated Setup…**. It creates the patched copy (`/Applications/CrossOver_Endfield_Patch.app`), optionally installs Apple’s GPTK4/D3DMetal 4, asks for the Gryphline installer, creates the bottle and starts the installer.  
> 4. Create “Patched Copy…” (only does the first step).  
> 5. Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**.

Full requirements, manual deployment, bottle setup and launch options: [docs/installation.md](docs/installation.md).

#### Step‑by‑step (shell commands)

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all          # 1. build the patched Wine

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # 2. swap modules into a copy of CrossOver

# 3. Create the bottle and install the launcher

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle, then install the launcher into it

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```text

For GUI users, the **Patcher app** (`patcher-app/README.md`) does everything automatically.

---

## 4. Running the game

### 4.1 Via the Gryphline launcher (recommended)

1. Open the **Gryphline launcher** (`Launcher.exe` from `Program Files/GRYPHLINK/`).
2. Click **Start**.
3. In the dropdown next to **Start**, choose **Launch with DirectX 11** (this passes `-force-d3d11`).
4. The game launches normally.

If the launcher’s window closes immediately, **start the game through the `wine` command** instead (see below).

### 4.2 Direct game launch (unsupported)

> **Not supported.** Starting `Endfield.exe` directly without the Gryphline launcher can stop at a black window on recent game builds. Keep the launcher path.

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

where `$CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"`.

### 4.3 Debug logging

Add `--debugmsg` to the `wine` command above (e.g. `--debugmsg err+all`).  
- Light mode (`DEBUG=light …`) keeps only Wine errors.  
- Full mode (`DEBUG=1 …`) writes the complete CrossOver log (heavy).  

Calling `bin/wine` yourself? Pass channels with `--debugmsg` (not `WINEDEBUG`); CrossOver’s wrapper overwrites exported `WINEDEBUG`.

---

## 5. Common failures & fixes

| Symptom | Cause / Fix |
|---|---|
| **Black screen / game crashes on start** | • Ensure you launched via the **Gryphline launcher** (not direct `Endfield.exe`).<br>• Check that the patched cross‑over has all three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).<br>• If you see `KeBugCheckEx 0x65636157`, apply the downstream fix (port makedown). |
| **Game stops after teleporting into a large area** (memory pressure freeze) | Close background apps before launching. Lower resolution/texture quality. Cap frame rate to 60 FPS. Enable MSync. Free RAM. |
| **Launcher window closes instantly** | The Chromium/QtWebEngine renderer crashes when started from the GUI path. Workaround: start the launcher via the `wine` command (see §4.2). |
| **“Uninstall GRYPHLINK”** | The launcher shortcuts weren’t registered with CrossOver’s menus. Re‑register them, then reopen the bottle’s page: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install`. |
| **White/blank screen after update** | Reset the renderer to **DirectX 11** (`Launch with DirectX 11` in the dropdown) or launch Unity with `-force-d3d11`. Vulkan works out of the box via patched MoltenVK. |
| **Gryphlink launcher draws black margin** | Fixed by `patches/x64/stage1-macos/0009` and `0010` (transparent corners/shadow). See [16-launcher-black-margin.md](16-launcher-black-margin.md). |

Capture failure logs with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh) using `WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh,+process,+module,+dxgi,+d3d,+d3d11,+wgl,+opengl,warn+all,fixme-all`.

---

## 6. Performance highlights

- **Patched CrossOver** on an Apple **M4 Pro** (24 GB, macOS 27.0, CrossOver 26.2/26.3): ~120 FPS at Max settings with **DXMT + `-force-d3d11`**, ~8–12 GB RAM.  
- **Base M1/M2/M3/M4 (16 GB)** reaches ~45–60 FPS on Medium/Low.  
- **MacBook Air** is **not recommended** (no active cooling; thermal throttling). Expect ~90 °C.  
- Memory is the primary bottleneck on constrained machines; close unused apps before playing.

See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for measured numbers on 16 GB Macs.

---

## 7. Technical architecture (under the hood)

Before running the game, understand why it works:

1. **VMProtect/TenProtect (“tpshell”) protector layer** (`EndfieldBase.dll`) runs before ACE.  
2. **ACE Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`).  
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11).

Key novel discoveries (Rosetta 2 signal handling fixes, anti‑cheat port, module swaps):

- Two Rosetta 2 bug fixes in `dlls/ntdll/unix/signal_x86_64.c`.  
- Port of Linux dw-proton anti‑cheat patches to CrossOver’s Wine 11.0.  
- Surgical swapping of three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) inside CrossOver.  

Detailed: [technical.md](docs/technical.md), [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md), [13-working-solution.md](13-working-solution.md).

---

## 8. Building & deploying from the shell (optional)

```bash

# Dependencies

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply     # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j

# Swap modules into CrossOver

./scripts/swap-into-crossover.sh

#
