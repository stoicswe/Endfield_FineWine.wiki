# FineWine Runtime Description (`runtime.json`)

## Overview

FineWine uses a **runtime description file** named `runtime.json` to describe a Wine build that can be used to create prefixes.  
The file tells FineWine:

- **What** the build is (ID, name, version, architecture)  
- **Where** the Wine binaries are located (`root`)  
- **How** the runtime should be started (`loader`, `server`)  
- **Which libraries** are needed (`libraryPath`)  
- **Which environment variables** the runtime provides (`environment`)  
- **Which FineWine capabilities** the runtime supports (`capabilities`)  
- **How** the prefix should be set up (`prefixSetup`)

The file is **JSON**, versioned, and placed at the root of the Wine build directory.

---

## 1. File Structure & Required Fields

### 1.1 `formatVersion`

- **Type:** `number`  
- **Purpose:** Indicates the version of the JSON schema the file uses.  
- **Default:** `1` (if omitted).  
- **Usage:** FineWine checks that the file’s `formatVersion` is ≤ the version it knows. A higher number means newer features.

```json
{
  "formatVersion": 2
}
```javascript

### 1.2 `id`

- **Type:** `string`  
- **Required:** Yes  
- **Rules:** Unique identifier, letters, digits, `.`, `-`, `_` only. Used as the folder name.  
- **Example:** `"arknights-endfield"`

### 1.3 `name`

- **Type:** `string`  
- **Required:** Yes  
- **Description:** Human‑readable name shown in the FineWine UI.  
- **Example:** `"Arknights: Endfield"`

### 1.4 `version`

- **Type:** `string`  
- **Description:** Human‑readable version of the runtime (e.g., `1.2.3`).  
- **Example:** `"1.2.3"`

### 1.4 `wineVersion`

- **Type:** `string`  
- **Description:** The Wine release this runtime is based on (e.g., `11.21`).  
- **Example:** `"11.21"`

### 1.4 `architecture`

- **Type:** `string`  
- **Description:** The CPU architecture the Wine build targets.  
- **Possible values:** `arm64`, `x86_64`, `i386`  
- **Example:** `"arm64"`

### 1.4 `root`

- **Type:** `string`  
- **Required:** Yes  
- **Description:** Absolute or `~`‑prefixed path to the Wine build directory.  
- **Examples:**  
  - `~/wine/arknights-endfield`  
  - `/opt/wine/arknights-endfield`  

```json
"root": "~/wine/arknights-endfield"
```javascript

### 1.4 `loader`

- **Type:** `string`  
- **Required:** Yes  
- **Description:** Relative path (relative to `root`) of the executable that launches Wine.  
- **Typical values:** `bin/wine`, `bin/wine64`, `bin/wine32`  
- **Example:** `"bin/wine64"`

### 1.4 `server`

- **Type:** `string`  
- **Required:** Yes  
- **Description:** Relative path (relative to `root`) of the Wine server binary.  
- **Example:** `"bin/wineserver"` or `"bin/wineserver-arm64"`

### 1.4 `libraryPath`

- **Type:** `list[string]`  
- **Description:** List of directories (relative to `root`) that contain additional Wine libraries (e.g., DXVK, DXMT, MoltenVK).  
- **Example:** `["lib/dxvk", "lib/mtld3d"]`

### 1.4 `environment`

- **Type:** `object`  
- **Description:** Dictionary of environment variables that will be set for every Wine process started from this runtime.  
- **Placeholders:** `${root}`, `${folder}`, `${prefix}` are supported.  
- **Example:**

```json
"environment": {
  "FINEWINE_GRAPHICS_BACKEND": "dxmt",
  "FINEWINE_DLSS": "1",
  "FINEWINE_METALFX": "1"
}
```bash

### 1.4 `capabilities`

- **Type:** `list[string]`  
- **Description:** List of FineWine capabilities that this runtime provides. If a capability is missing, the corresponding setting in a prefix will be disabled (greyed out).  
- **Common capabilities:** `upscaling`, `dlss`, `gpuIdentity`, `fullScreenModes`, `roundedWindows`, `gameMode`, `steamStandIn`, `metalHUD`, `msync`, `emulator`, `zeroPages`, `macIcons`, `macFileDialogs`, `macControls`, `macMessageBoxes`, `macMenus`, `macShell`, `macPickers`, `liveControls`, `starRailWorkarounds`, `compatSwitches`, `rawMouse`, `audioDevicePeriod`, `restoreGamma`, `nativeDisplayMode`, `dualSense`, `trustFineWineNVNGX`

### 1.4 `prefixSetup`

- **Type:** `list[string]`  
- **Description:** Arguments passed to the loader when a new prefix is created. Placeholders (`${prefix}`) are allowed.  
- **Example:** `["wineboot", "--init"]`

---

## 2. Description‑Only Runtime

A runtime can also be described **by its description alone** (no Wine binaries are copied). The folder contains only `runtime.json` and the placeholders are respected.

### 2.1 Example

```json
{
  "formatVersion": 2,
  "id": "example-description-only",
  "name": "Example Runtime (description only)",
  "version": "1.0",
  "wineVersion": "11.21",
  "architecture": "arm64",
  "root": "~/wine/example-description-only",
  "loader": "bin/wine64",
  "server": "bin/wineserver",
  "libraryPath": ["lib"],
  "environment": {
    "FINEWINE_GRAPHICS_BACKEND": "dxmt"
  },
  "capabilities": [],
  "prefixSetup": ["wineboot", "--init"]
}
```javascript

FineWine will copy the whole folder into its `Runtimes` directory, but **will not** copy any Wine binaries into it. The runtime will be usable only after a user manually copies the Wine build into the described location.

---

## 3. How to Add a Runtime

1. **Create the folder** containing the Wine build (e.g., `~/wine/arknights-endfield`).  
2. **Create `runtime.json`** at the root of that folder and fill in the required fields (see Section 1).  
3. **Optionally add additional libraries** in sub‑folders referenced by `libraryPath`.  
4. **Add the runtime to FineWine**:  
  - Open FineWine → **Settings → Add Runtime…** → select the folder you just created.  
  - FineWine will copy the folder into its `Runtimes` directory and make it selectable for new prefixes.

> **Tip:** If you already have a Wine build that you want to reuse, just copy the folder and edit `runtime.json` accordingly.

---

## 3. Example: Full Runtime Description

Below is a complete example for a **DXMT‑based** runtime that supports MetalFX upscaling and DLSS via MetalFX.

```json
{
  "formatVersion": 2,
  "id": "arknights-endfield-dxmt",
  "name": "Arknights Endfield (DXMT + MetalFX)",
  "version": "1.0",
  "wineVersion": "11.21",
  "architecture": "arm64",
  "root": "~/wine/arknights-endfield",
  "loader": "bin/wine64",
  "server": "bin/wineserver",
  "libraryPath": [
    "lib/dxvk",
    "lib/dxmt",
    "lib/mtld3d"
  ],
  "environment": {
    "FINEWINE_GRAPHICS_BACKEND": "dxmt",
    "FINEWINE_DLSS": "1",
    "FINEWINE_METALFX": "1",
    "FINEWINE_METALFX_AUTO": "1",
    "FINEWINE_RENDER_SCALE": "75%"
  },
  "capabilities": [
    "upscaling",
    "dlss",
    "gpuIdentity",
    "fullScreenModes",
    "roundedWindows",
    "gameMode",
    "steamStandIn",
    "metalHUD",
    "msync",
    "emulator",
    "zeroPages",
    "macIcons",
    "macFileDialogs",
    "macControls",
    "macMessageBoxes",
    "macMenus",
    "macShell",
    "macPickers",
    "liveControls",
    "starRailWorkarounds",
    "compatSwitches",
    "rawMouse",
    "audioDevicePeriod",
    "restoreGamma",
    "nativeDisplayMode",
    "dualSense",
    "trustFineWineNVNGX"
  ],
  "prefixSetup": [
    "wineboot",
    "--init",
    "wineboot --reset"
  ]
}
```text

**Explanation of key fields**

| Field | Meaning |
|-------|---------|
| `loader` | `bin/wine64` – 64‑bit Wine executable. |
| `server` | `bin/wineserver` – the Wine server binary. |
| `libraryPath` | Additional libraries (DXVK, DXMT, mtld3d) are placed on `WINEDLLPATH`. |
| `environment` | Sets graphics backend (`dxmt`), enables DLSS and MetalFX upscaling, and sets a 75 % render scale. |
| `capabilities` | Enables many FineWine features, including MetalFX, DLSS, GPU identity, and macOS‑specific UI features. |
| `prefixSetup` | Starts with a clean prefix (`wineboot --init`) and also provides a reset command. |

---

## 4. Capability Details

Below is a concise description of each capability and the settings it influences.

| Capability | Settings Affected | Description |
|------------|-------------------|-------------|
| `upscaling` | `FINEWINE_METALFX_AUTO`, `FINEWINE_RENDER_SCALE` | Enables automatic MetalFX upscaling (spatial or temporal). |
| `dlss` | `FINEWINE_DLSS`, `FINEWINE_METALFX` | Enables DLSS via MetalFX (requires MetalFX support). |
| `gpuIdentity` | `FINEWINE_GPU_VENDOR_ID`, `FINEWINE_GPU_DEVICE_ID`, `FINEWINE_GPU_VENDOR_ID` | Allows the runtime to report an NVIDIA GPU to the game (useful for DLSS). |
| `fullScreenModes` | `FINEWINE_FULLSCREEN` | Enables full‑screen mode handling (windowed, borderless, exclusive). |
| `roundedWindows` | `FINEWINE_ROUNDED_WINDOWS` | Rounds window corners to match macOS aesthetics. |
| `gameMode` | `FINEWINE_GAME_MODE` | Enables Game Mode (priority on GPU/CPU, disables background apps). |
| `steamStandIn` | `FINEWINE_STEAM_STANDIN` | Allows HoYoverse games to start via the Steam stand‑in. |
| `metalHUD` | `FINEWINE_METAL_HUD` | Shows Metal’s developer HUD (FPS, frame time, etc.). |
| `msync` | `WINEMSYNC` | Enables MSync for smoother frame pacing and lower latency. |
| `emulator` | `FINEWINE_EMULATOR`, `FEX_HIDEHYPERVISORBIT` | Controls FEX translation options (hide hypervisor bit, compact block records). |
| `zeroPages` | `FINEWINE_ZERO_PAGES` | Enables zero‑page memory handling (reduces memory pressure). |
| `macIcons` | `FINEWINE_MAC_ICONS` | Uses macOS‑style icons for windows and dialogs. |
| `macFileDialogs` | `FINEWINE_NATIVE_FILE_DIALOGS` | Uses macOS native file dialogs instead of Wine’s. |
| `macControls` | `FINEWINE_MAC_CONTROLS` | Draws Win32 controls with AppKit (buttons, sliders, etc.) instead of Wine’s theme. |
| `macMessageBoxes` | `FINEWINE_NATIVE_MESSAGE_BOXES` | Shows macOS‑style alert dialogs. |
| `macMenus` | `FINEWINE_MAC_MENUS` | Draws macOS‑style menus (menu bar, pop‑ups). |
| `macShell` | `FINEWINE_MAC_SHELL` | Shows progress in the Dock and sends macOS notifications. |
| `macPickers` | `FINEWINE_NATIVE_PICKERS` | Shows macOS colour/font panels for dialogs. |
| `liveControls` | `FINEWINE_LIVE_CONTROLS` | Experimental live AppKit controls (experimental). |
| `starRailWorkarounds` | `FINEWINE_STARRAIL_WORKAROUNDS` | Workarounds for Honkai: Star Rail start‑up issues. |
| `compatSwitches` | `FINEWINE_COMPAT_SWITCHES` | Proton‑style compatibility switches (e.g., `WINE_HEAP_*`). |
| `rawMouse` | `FINEWINE_RAW_MOUSE` | Enables raw mouse input (no cursor warping). |
| `audioDevicePeriod` | `FINEWINE_AUDIO_DEVICE_PERIOD` | Matches audio device buffer size. |
| `restoreGamma` | `FINEWINE_RESTORE_GAMMA` | Restores game brightness after switching apps. |
| `nativeDisplayMode` | `FINEWINE_NATIVE_DISPLAY_MODE` | Full‑screen at the display’s native resolution. |
| `dualSense` | `FINEWINE_DS_*` | DualSense controller settings. |
| `trustFineWineNVNGX` | `FINEWINE_TRUST_FINEWINE_NVNGX` | Allows FineWine’s DLSS implementation to be trusted by Streamline. |

---

## 5. Adding a Runtime – Step‑by‑Step

```bash

# 1. Create the folder for the Wine build

mkdir -p ~/wine/arknights-endfield

# 2. Copy the Wine build into that folder (or clone it)

cp -r /path/to/wine-build ~/wine/arknights-endfield

# 3. Create runtime.json inside the folder

cat > ~/wine/arknights-endfield/runtime.json <<'EOF'
{
  "formatVersion": 2,
  "id": "arknights-endfield-dxmt",
  "name": "Arknights Endfield (DXMT + MetalFX)",
  "version": "1.0",
  "wineVersion": "11.21",
  "architecture": "arm64",
