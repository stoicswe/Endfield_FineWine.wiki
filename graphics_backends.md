# Steam‑Controlled Settings for FineWine Games (Exploration)

> **Status (2026‑12‑01):** Options A and B are built (`finewine-app/Sources/FineWineCore/SteamGameSettings.swift`, `SteamRun.settingValues`, `PrefixService.steamLaunchPrefix`, Settings > Steam status line; the plugin file comes with the Steam tool). Not yet hand‑checked in Steam; the “to be checked by hand” list at the end still applies.

---

## 1. Overview

Steam provides a **Compatibility** section for each game in the Steam client.  
When a game is launched through Steam, Steam injects a **compatibility tool** (e.g., NotProton, Bridgeplay, or a custom tool) into the game’s launch process.  

FineWine games are launched via a **Steam‑compatible wrapper** (`finewine-proton` or a custom NotProton build).  
The **Steam settings** are read by the wrapper and applied to the game’s **prefix** (the Wine bottle) before the game starts.  

The settings are:

- **Environment variables** (e.g., `FINEWINE_GRAPHICS`, `FINEWINE_VULKAN`, `FINEWINE_SYNC`)  
- **Launch options** (text after `%command%` in Steam’s *Launch Options* field)  
- **NotProton rows** (rows added to the Steam Compatibility page)  

All of these are ultimately **environment variables** that the game’s launcher reads, and they are stored in the prefix’s registry (Windows registry) or in the Steam launch options.

---

## 2. How Settings Are Saved

| Setting type | Where it is stored | How it is read by the game |
|--------------|-------------------|---------------------------|
| **Environment variables** (`FINEWINE_*`) | Steam launch options (`/usr/bin/env FINEWINE_* … %command%`) or the **Steam launch options** field. The wrapper reads them via `getenv()` before launching the game. | The game’s launcher (e.g., `runForSteam`) reads the environment, applies the values to the prefix settings, and logs each applied or rejected variable in `Logs/steam-tool.log`. |
| **NotProton rows** (rows on the Steam Compatibility page) | Stored in a **plugin file** (`~/Library/Application Support/notproton/plugins/50-finewine.conf`) that NotProton reads when the tool is installed. The file contains `env FINEWINE_* = value %command%` lines. | The wrapper parses the file, extracts the `env` lines, and adds them to the prefix settings. |
| **FineWine per‑game editor** (Option D) | Settings are written directly into the prefix’s registry (`HKCU\Software\Wine\…`) or into a JSON file (`finewine.json`). | The wrapper reads the prefix settings at launch (same as Option A) and applies them. |

### 2.1 Example: NotProton row file

```ini

# ~/Library/Application Support/notproton/plugins/50-finewine.conf

[NOTPROTON_ENV_FINEWINE_GRAPHICS]
label = Graphics (Automatic)
type = choice
tools = finewine-proton*
choice = automatic = MoltenVK
choice = kosmicrisp = KosmicKrisp (macOS 26)
choice = d3dmetal = D3DMetal 3.0
choice = dxmt = DXMT (D3D11)

[NOTPROTON_ENV_FINEWINE_SYNC]
label = MSync
type = choice
tools = finewine-proton*
choice = msync = 1
```bash

When NotProton is installed, the **Settings > Steam** page for a game shows the rows defined in this file, and the user can toggle them on/off. The values are saved as environment variables that the wrapper reads at launch.

---

## 3. How Values Reach the Game

1. **Steam launch options** → Steam launches the game with the command line:  

```javascript
   /usr/bin/env FINEWINE_GRAPHICS=kosmicrisp FINEWINE_VULKAN=kosmicrisp %command%
```javascript

2. The **wrapper** (`runForSteam` in `finewine-app/Sources/FineWineCore/SteamPlay.swift`) reads the environment, extracts the variables, and writes them into the prefix’s registry (or into a JSON file).  

3. The **prefix** (`~/Library/Application Support/Steam/steamapps/compatdata/<appid>/pfx/`) contains a `finewine.json` file that stores the final settings.  

4. The **game launcher** (`runForSteam`) reads the prefix settings, applies them to the game’s **runtime configuration**, and finally launches the game with the appropriate backend (`d3dmetal`, `dxmt`, `dxvk`, `wined3d`, etc.).

### 3.1 Example: Option A – `FINEWINE_*` in launch options

```bash

# Steam launch options (Properties → General → Launch Options)

/usr/bin/env FINEWINE_GRAPHICS=kosmicrisp FINEWINE_VULKAN=kosmicrisp %command%
```javascript

*Effect*: The wrapper reads `FINEWINE_GRAPHICS` and `FINEWINE_VULKAN`, writes them into the prefix’s `finewine.json`, and the game launches with the KosmicKrisp Vulkan backend.

### 3.2 Example: Option B – NotProton row

1. In Steam, right‑click the game → **Properties** → **Compatibility** → **Force the use of a specific Steam Play compatibility tool** → select **CrossOver 26.3 - Endfield FineWine - Rosetta**.  
2. In the **Compatibility** tab, enable **“Force the use of a specific Steam Play compatibility tool”** (if not already enabled).  
3. The NotProton tool reads the row `FINEWINE_GRAPHICS = kosmicrisp` from its plugin file and writes the same environment variable into the prefix.

---

## 4. Detailed Breakdown of the Options

### 4.1 Option A – `FINEWINE_*` in launch options

| Variable | Kind | Proposed name | How it is set |
|----------|------|---------------|---------------|
| `FINEWINE_GRAPHICS` | Launch (environment) | `FINEWINE_GRAPHICS` | Steam launch options (`/usr/bin/env FINEWINE_GRAPHICS=…`) |
| `FINEWINE_VULKAN` | Launch (environment) | `FINEWINE_VULKAN` | Steam launch options |
| `FINEWINE_SYNC` | Launch (environment) | `FINEWINE_SYNC` | Steam launch options |
| `FINEWINE_RENDER_SCALE` | Launch (environment) | `FINEWINE_RENDER_SCALE` | Steam launch options |
| `FINEWINE_D3D12` | Launch (environment) | `FINEWINE_D3D12` | Steam launch options |
| `FINEWINE_DLSS` | Launch (environment) | `FINEWINE_DLSS` | Steam launch options |
| `FINEWINE_NVIDIA` | Launch (environment) | `FINEWINE_NVIDIA` | Steam launch options |
| `FINEWINE_FULLSCREEN` | Launch (environment) | `FINEWINE_FULLSCREEN` | Steam launch options |
| `FINEWINE_GAME_MODE` | Launch (environment) | `FINEWINE_GAME_MODE` | Steam launch options |
| `FINEWINE_RAW_MOUSE` | Launch (environment) | `FINEWINE_RAW_MOUSE` | Steam launch options |

**How it works**

- The wrapper reads the environment at launch, validates that the variable name matches the expected list, and writes the value into the prefix’s `finewine.json` (or directly into the registry).  
- If the variable is missing, the wrapper falls back to the prefix’s default setting (as defined in `PrefixSettings.swift`).  

**Example** – setting Vulkan and MetalFX:

```bash
/usr/bin/env FINEWINE_GRAPHICS=kosmicrisp FINEWINE_VULKAN=kosmicrisp FINEWINE_DLSS=1 %command%
```bash

The game will launch with KosmicKrisp Vulkan, MetalFX upscaling, and the appropriate backend.

### 3.2 Option B – NotProton rows (the “developer” rows)

*Rows are defined in a plugin file (`50-finewine.conf`) that NotProton reads when installed.*  

**Example row (from `50-finewine.conf`):**

```ini
[NOTPROTON_ENV_FINEWINE_GRAPHICS]
label = Graphics (Automatic)
type = choice
tools = finewine-proton*
choice = automatic = MoltenVK
choice = kosmicrisp = KosmicKrisp (macOS 26)
choice = d3dmetal = D3DMetal 3.0
choice = dxmt = DXMT (D3D11)
```sql

When the user selects **KosmicKrisp** in the Steam Compatibility page, NotProton writes:

```ini
[NOTPROTON_ENV_FINEWINE_GRAPHICS]
label = Graphics (KosmicKrisp)
type = choice
tools = finewine-proton*
choice = kosmicrisp = KosmicKrisp (macOS 26)
```text

The variable becomes `FINEWINE_GRAPHICS=kosmicrisp` in the environment, which the wrapper reads and applies to the prefix.

### 3.3 Option C – Preset tools (one tool per variant)

*Each preset is a separate folder in the Steam Compatibility list (e.g., “FineWine (KosmicKrisp)”).*

*Advantages*:  
- One‑click switching between variants.  
- No need to edit launch options; the tool handles the environment variables internally.  

**Limitations**:  
- Only a few combinations are available (Vulkan driver + Direct3D 12 backend, etc.).  
- Combinations that require both a Vulkan driver and a D3D12 backend cannot be combined in a single preset.

### 3.3 Option D – FineWine per‑game editor

*FineWine* ships a **per‑game editor** (`Settings → Steam` in the app) that lets the user edit any of the `FINEWINE_*` variables directly in the prefix’s registry.  

*Advantages*:  
- Full control over every variable.  
- Settings are saved as part of the prefix, not just the launch options, so they survive Steam updates.  

*Limitations*:  
- Requires the user to open the FineWine app and edit the prefix manually.  
- Not visible in the Steam client UI (the Steam page still shows the default row).  

---

## 5. How Values Reach the Game

1. **Steam launch options** → Steam launches the game with the command line containing the environment variables.  
2. The **wrapper** (`runForSteam`) reads the environment, validates the variable names, and writes the values into the prefix’s `finewine.json` (or directly into the registry).  
3. The **prefix** reads `finewine.json` (or the registry) and applies the settings to the game’s runtime configuration (e.g., `CX_GRAPHICS_BACKEND`, `CX_VULKAN`, `CX_SYNC`).  
4. The **game launcher** (`runForSteam`) reads the runtime configuration, selects the appropriate backend, and launches the game.

### 3.1 Example Flow (Option A)

```bash

# 1. Steam launch options:

# /usr/bin/env FINEWINE_GRAPHICS=kosmicrisp FINEWINE_VULKAN=kosmicrisp %command%

# 2. Wrapper reads env:

# FINEWINE_GRAPHICS = kosmicrisp

# FINEWINE_VULKAN = kosmicrisp

# 3. Wrapper writes into prefix:

# finewine.json → {"graphics": "kosmicrisp", "vulkan": "kosmicrisp"}

# 4. Game launcher reads finewine.json → selects KosmicKrisp Vulkan backend

# 5. Game launches with the correct backend.

```javascript

### 3.2 Example Flow (Option B – NotProton)

1. User selects **CrossOver 26.3 - Endfield FineWine - Rosetta** in Steam Compatibility.  
2. NotProton reads the row `FINEWINE_GRAPHICS = kosmicrisp` from its plugin file.  
3. NotProton writes `FINEWINE_GRAPHICS=kosmicrisp` into the prefix’s `finewine.json`.  
4. Wrapper reads the variable, applies it, and launches the game with KosmicKrisp Vulkan.

---

## 5. Coexistence and Update Risks

| Risk | Description | Mitigation |
|------|-------------|------------|
| **NotProton version change** | A new NotProton version may change the plugin file format or drop support for a variable. | Keep a copy of the current `50-finewine.conf`; test after each NotProton update. |
| **Steam launch‑option changes** | Steam may reset launch options after a game update. | Use the **FineWine per‑game editor** (Option D) to store persistent settings, or add a **post‑update script** that re‑applies the variables. |
| **Variable name collisions** | A game may already use a `FINEWINE_*` variable that conflicts with a NotProton row. | The wrapper validates variable names against a whitelist; unknown names are ignored. |
| **NotProton removal** | If the user removes NotProton, the rows disappear and the game falls back to launch‑option values. | Ensure the user has a fallback (e.g., Option A) in the launch options. |
| **Steam client updates** | Steam may change the location of the launch‑options field. | Verify the field location after each Steam update; the wrapper works with both the *text* field and the *environment* form. |

---

## 5. Settings Coverage Table

| PrefixSetting | Kind | Proposed name | A (launch option) | B (NotProton row) | C (preset) | D (editor) |
|---------------|------|-------------|-------------------|-------------------|------------|------------|
| `metalHUD` | Launch | `FINEWINE_HUD` | yes | yes (toggle) | no | yes |
| `vulkanDriver` (MoltenVK / KosmicKrisp) | Launch, needs “prefix not running” | `FINEWINE_VULKAN` | yes | yes (list) | yes | yes |
| `direct3D12Backend` (vkd3d / vkd3d‑proton) | Launch | `FINEWINE_D3D12` | yes | yes (list) | yes | yes |
| `graphicsBackend` | Launch | `FINEWINE_GRAPHICS` | yes | yes (list) | possible | yes |
| `syncMode` (MSync) | Launch, needs “prefix not running” | `FINEWINE_SYNC` | yes | yes (list) | no | yes |
| `dlssThroughMetalFX` | Launch | `FINEWINE_DLSS` | yes | yes (toggle) |
