# Steam‑Controlled Settings for FineWine Games

*Exploration of how Steam‑driven settings can be leveraged to control FineWine games, how NotProton integrates those settings, and how FineWine itself provides its own per‑game editor.*

---  

## Table of Contents

1. [Overview: What Steam‑Controlled Settings Are](#overview)  
2. [NotProton: Adding Rows to Its Compatibility Page](#notproton)  
3. [FineWine’s Own Integration Paths](#finewine)  
  - 3.1 Launch‑Option Overrides (`FINEWINE_*` variables)  
  - 3.2 NotProton Plugin Rows (`env` entries)  
  - 3.3 FineWine’s Own Per‑Game Editor (`finewine.json`)  
4. [Full List of Settings (Table)](#full-list)  
5. [How Values Are Saved & Retrieved](#how-values-are-saved)  
6. [Step‑by‑Step: Enabling a Setting via Steam](#steam)  
6.1 [Via Steam Launch Options](#steam-launch-options)  
6.2 [Via NotProton Plugin Row](#steam-notproton)  
6.3 [Via FineWine’s Own Editor](#steam-finewine)  
7. [Testing & Debugging Settings](#testing)  
7. [Troubleshooting Common Issues](#troubleshooting)  
8. [Example Configurations](#examples)  
7. [Conclusion](#conclusion)  

---  

## Overview: What Steam‑Controlled Settings Are

Steam provides a **Compatibility** tab for each game (or shortcut) in its **Properties → General** tab.  
When a game is launched through Steam, the client injects a **launch option** string after the executable command (`%command%`).  
These strings are interpreted by the game’s launcher (e.g., the Gryphline launcher for Arknights: Endfield) and can:

- Set environment variables (`FINEWINE_*`, `STEAM_*`, etc.)  
- Force a specific graphics backend (`DXMT`, `D3DMetal`, `DXVK`, `Vulkan`)  
- Enable/disable features such as Metal HUD, DLSS, MSync, high‑resolution mode, etc.  

Because Steam injects these strings **before** the game’s launcher runs, the settings are **process‑wide** and affect every child process launched by the game (launcher, Unity, etc.).  

> **Key point:** The settings are **not** stored inside the game’s own files; they are supplied by Steam at launch time and are read by the game’s launcher (e.g., `Launcher.exe` → `Games.exe`).  

---  

## NotProton: Adding Rows to Its Compatibility Page

NotProton is a community‑maintained compatibility layer that wraps CrossOver Wine as a **Steam Play** compatibility tool.  
When a game is added to NotProton’s list, a **plugin file** (`notproton/plugins/<id>-finewine.conf`) is written to the user’s Steam compatibility folder (`~/Library/Application Support/Steam/compatibilitytools.d/`).  

### How NotProton Adds Rows

1. **Plugin file** contains INI‑style entries that map a setting name to a value.  
2. The file is parsed by NotProton’s `conf.c` and the resulting `env` entries are injected into the game’s launch options.  
3. The plugin file lives in the user’s `~/Library/Application Support/Steam/compatibilitytools.d/` directory, so it is **editable** by the user.  

#### Example Plugin (`50-finewine.conf`)

```ini

# FineWine settings for Arknights: Endfield

[NOTPROTON_ENV_FINEWINE_VULKAN]
label = Vulkan driver
type = choice
tools = finewine-proton*
choice = moltenvk = MoltenVK
choice = kosmickrisp = KosmicKrisp (macOS 26)

[NOTPROTON_ENV_FINEWINE_HUD]
label = Metal HUD
tools = finewine-proton*
env = FINEWINE_HUD=1
```sql

*What this does*:  

- When the user selects **FineWine** for Arknights: Endfield in NotProton, the plugin adds two rows to the game’s **Compatibility** tab:  

| Row | Setting | Value | Effect |
|-----|---------|-------|--------|
| 1 | `FINEWINE_VULKAN` | `moltenvk` / `kosmickrisp` | Forces the game to use the chosen Vulkan backend (MoltenVK or KosmicKrisp). |
| 2 | `FINEWINE_HUD` | `1` | Enables the Metal HUD overlay (the “Show Metal HUD / Hide Metal HUD” menu item). |

The rows are **read** by NotProton’s `conf.c` → `conf_parse()` → `conf_set()` → the final launch options string that Steam injects.  

> **Note:** NotProton’s plugin system is **opt‑in**; the user must enable the FineWine plugin in the NotProton settings before any rows are generated.  

---  

## FineWine’s Own Integration Paths

FineWine provides **three independent ways** to control settings for a given game. They can be used **independently** or **combined** (the last one wins).  

### 3.1 Launch‑Option Overrides (`FINEWINE_*` variables)

FineWine ships a **fixed table** of environment variables that it reads at launch. The table is hard‑coded in `RuntimeIntegrationTests` and includes:

| Variable | Kind | Default | Example |
|----------|------|---------|---------|
| `FINEWINE_GRAPHICS` | choice | `auto` | `d3dmetal` |
| `FINEWINE_VULKAN` | choice | `moltenvk` | `moltenvk` |
| `FINEWINE_D3D12` | choice | `vkd3d` | `vkd3d` |
| `FINEWINE_SYNC` | choice | `off` | `on` |
| `FINEWINE_HUD` | toggle | `0` | `1` |
| `FINEWINE_DLSS` | toggle | `0` | `1` |
| `FINEWINE_NVIDIA` | toggle | `0` | `1` |
| `FINEWINE_FULLSCREEN` | choice | `off` | `on` |
| `FINEWINE_RENDER_SCALE` | slider | 100% | 70% |
| `FINEWINE_FULLSCREEN` | choice | `off` | `on` |
| `FINEWINE_GAME_MODE` | choice | `off` | `on` |
| `FINEWINE_RAW_MOUSE` | toggle | `0` | `1` |

**How it works**  

- The variable name is **exactly** `FINEWINE_<NAME>` (case‑sensitive).  
- The value is parsed as a **string** and then **converted** to the appropriate type (bool, int, enum).  
- The variable is read **once** at process start, stored in the prefix’s `finewine.json`, and then **never** re‑read.  

**Example launch‑option line (Steam):**

```bash
/usr/bin/env FINEWINE_GRAPHICS=d3dmetal FINEWINE_VULKAN=moltenvk FINEWINE_D3D12=vkd3d FINEWINE_SYNC=on FINEWINE_HUD=1 FINEWINE_DLSS=1 FINEWINE_NVIDIA=1 FINEWINE_FULLSCREEN=on FINEWINE_RENDER_SCALE=70 FINEWINE_GAME_MODE=on FINEWINE_RAW_MOUSE=0 %command%
```javascript

*What happens:*  

- Steam injects the whole line after `%command%`.  
- The launcher reads the environment variables, writes them into the prefix’s `finewine.json`, and then launches the game.  

### 3.2 NotProton Plugin Rows (`env` Entries)

NotProton’s plugin files are **INI‑style** and are parsed into `env` entries that are appended to the launch options.  

#### Example: Adding a Vulkan Backend via NotProton

```ini
[NOTPROTON_ENV_FINEWINE_VULKAN]
label = Vulkan driver
type = choice
tools = finewine-proton*
choice = moltenvk = MoltenVK
choice = kosmickrisp = KosmicKrisp (macOS 26)
```text

*Effect*:  

- The row creates an entry `FINEWINE_VULKAN=moltenvk` (or `FINEWINE_VULKAN=kosmickrisp`) that is read by NotProton and appended to the launch options.  
- The game will then use the chosen Vulkan backend (MoltenVK or KosmicKrisp) regardless of the FineWine table.  

**How to enable:**  

1. Install NotProton (if not already).  
2. Open the **Compatibility** tab for the game in Steam.  
3. Click **Add a tool** → select **FineWine** → choose the **Vulkan** option.  
4. NotProton will automatically write the plugin file and the row will appear in the game’s Compatibility tab.  

### 3.3 FineWine’s Own Per‑Game Editor (`finewine.json`)

FineWine ships a **JSON configuration file** (`finewine.json`) that lives inside each game’s prefix (`~/Library/Application Support/CrossOver/Bottles/<prefix>/finewine.json`).  

#### Example `finewine.json`

```json
{
  "graphics": {
    "backend": "d3dmetal",
    "dlss": false,
    "dlss_metalfx": false,
    "render_scale": 100,
    "fullscreen": false,
    "fullscreen_mode": "windowed",
    "msync": true,
    "dlss_metalfx": false,
    "dlss_metalfx_enabled": false,
    "dlss_metalfx_scale": 1.0,
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
    "dlss_metalfx_mode": "temporal",
