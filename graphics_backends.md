# Graphics Backends — Endfield_FineWine

> **Project:** *Arknights: Endfield* (Endfield_FineWine)  
> **Section:** Engineering Reference → Graphics Backends  

This page explains the different graphics backends available inside CrossOver’s Wine layer for running Arknights: Endfield on Apple Silicon macOS, how to pick the right one, why certain choices matter, and the technical details behind them.

---

## Table of Contents

1. [Why Graphics Backends Matter](#why-graphics-backends-matter)  
2. [Available Backends Inside CrossOver Wine](#available-backends-inside-crossover-wine)  
3. [Recommended Configuration (October 2026)](#recommended-configuration-october-2026)  
4. [Selecting a Backend in the Bottle](#selecting-a-backend-in-the-bottle)  
5. [Mod Loading & Chain Ordering (`proxy_d3d11`)](#mod-loading--chain-ordering-proxy_d3d11)  
6. [The Graphics Translation Pipeline](#the-graphics-translation-pipeline)  
7. [DLSS Support](https://github.com/3Shain/dxmt/pull/235)  
8. [GPTK4 / D3DMetal 4 Upgrade](https://developer.apple.com/games/game-porting-toolkit/)  
9. [Vulkan Renderer via MoltenVK](https://github.com/KhronosGroup/MoltenVK)  
10. [Performance Benchmarks](https://github.com/3Shain/dxmt/discussions/19)  
11. [Common Issues & Fixes](#common-issues--fixes)  

---

## 1. Why Graphics Backends Matter

CrossOver ships several possible graphics backends inside its Wine distribution:

- **`Auto`** – default, uses system `wined3d`.
- **`DXMT`** – DirectX 11→Metal thin translation layer (best).
- **`D3DMetal`** – full D3D11→Metal direct (Apple proprietary shim).
- **`DXVK`** – DirectX 10/11 → Vulkan → MoltenVK (two-hop, heavy).
- **`Wine (wined3d)`** – pure Wine builtin, often broken.

Each backend changes how DirectX calls are routed to Metal, affects shader compilation, memory usage, and whether mods like EFMI work. Choosing the wrong one leads to black screens, low frame rates, or missing features.

---

## 2. Available Backends Inside CrossOver Wine

Measured inside the patched app (`CrossOver_Endfield_Patch.app`), four distinct `d3d11.dll` files coexist:

| # | Path (inside patched app) | Size | What it is |
|---|---------------------------|------|------------|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425 KB | Wine **wined3d** D3D11 (stock) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114 KB | **D3DMetal/GPTK shim** (forwarder to framework) |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4.77 MB | **DXMT** – full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3.17 MB | **DXVK** – full native D3D11→Vulkan→MoltenVK |

These same four-way splits apply to `dxgi.dll`, `d3d12.dll`, etc. The **backend selection** is applied per process by `cxcompatdb.so` reading the bottle’s `CX_GRAPHICS_BACKEND` value.

### Bottle defaults (current state)

```ini
$BP/cxbottle.conf:
  "CX_GRAPHICS_BACKEND" = "d3dmetal"
  "DXMT_ENABLE_NVEXT" = "1"
  "CX_ACTIVE_GRAPHICS_BACKEND" = "d3dmetal"
  "WINEMSYNC" = "0"
```bash

> ⚠️ **Do NOT overwrite `system32/d3d11.dll` with apple_gpt copies.** That breaks `unityplayer.dll` init (**error 1114**). Backend switching is done via **bottle config**, not file swaps.

---

## 3. Recommended Configuration (October 2026)

For smooth play on an Apple M4 Pro / M3 Mac with macOS 27.0+:

| Setting | Value | Reason |
|---|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Most-tested, fastest, supports DLSS via MetalFX when NGX fix present. |
| **Launch Flag** | `-force-d3d11` | Forces DirectX 11 instead of default Vulkan/DX12 (which fails under CrossOver). |
| **GPTK Patch** | **v4 (Game Porting Toolkit 4)** – highly recommended | Improves Metal shader compilation + resource management (~50% less RAM, 120 FPS). |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix | Avoid black screen on CrossOver 26.3’s bundled DXMT 0.80. |
| **MSync** | ✅ Enabled | Prevents stalls during synchronization. |

> **Important:**  
> - On **CrossOver 26.3’s bundled DXMT 0.80**, use **TAAU** or **AMD FSR3**.  
> - If you want **DLSS**, ensure your DXMT build contains the **NGX resource-parameter fix** (see §7).  
> - **DirectX 12 fails** under CrossOver (`vkd3d` can’t compile DXIL). Always run via **DirectX 11**.

See [graphics-performance.md](graphics-performance.md) for detailed backend comparisons and tuning.

---

## 4. Selecting a Backend in the Bottle

After building the patched Wine and creating the bottle named `Arknights Endfield`:

1. Open `/Applications/CrossOver_Endfield_Patch.app`.
2. Go to **Advanced Settings → Graphics**.
3. Choose one of:
  - **DXMT** – Default for most users.
  - **D3DMetal** – Full D3D11→Metal, higher CPU overhead.
  - **DXVK** – Two-hop via Vulkan; experimental.
4. Save and close.

> **Note:** Starting `Endfield.exe` directly without the Gryphline launcher is **not supported** and may stop at a black window on recent builds. Always use the **Gryphline launcher** with the dropdown next to **Start → Launch with DirectX 11**.

---

## 5. Mod Loading & Chain Ordering (`proxy_d3d11`)

### The Problem

When using EFMI/3DMigoto mods, the game needs `d3d11.dll` injected first, then the backend module loaded. However, **3DMigoto resolves its “original” as a full path to `C:\Windows\system32\d3d11.dll`** (Wine’s builtin `wined3d`). Under CrossOver, that path serves the **stock wined3d copy**, so the chain silently terminates at `wined3d` instead of the backend. Result: mods don’t get hooked properly.

### Solution: `proxy_d3d11` Chain Target

Edit the `[System]` section of `d3dx.ini` in the EFMI folder:

```ini
[System]
;proxy_d3d11=d3d11_cx.dll   ; ← points to backend d3d11.dll inside the bottle
;proxy_d3d11=d3d11_helix.dll ; ← alternative (copy next to EFMI)
load_library_redirect = 2
```html

- **Chain target table** (resolved from the patched app):
  | Bottle backend | Chain target (in-bottle form) |
  |---|---|
  | `d3dmetal` | `Z:\\Applications\\<App>.app\\Contents\\SharedSupport\\CrossOver\\lib64\\apple_gpt\\wine\\x86_64-windows\\d3d11.dll` |
  | `dxmt` | `Z:\\Applications\\<App>.app\\Contents\\SharedSupport\\CrossOver\\lib\\dxmt\\x86_64-windows\\d3d11.dll` |
  | `dxvk` | `Z:\\Applications\\<App>.app\\Contents\\SharedSupport\\CrossOver\\lib\\dxvk\\x86_64-windows\\d3d11.dll` |

- **How it works:**  
  - `proxy_d3d11` tells 3DMigoto to load the **mod’s own `d3d11.dll`** by full path while itself being loaded as `d3d11.dll` from the game dir.  
  - Because full-path loads dedupe by **file identity**, the chain attaches to the already-loaded backend module rather than loading a second copy.  
  - This requires **no Wine patch**—just a line in `d3dx.ini`.

### Detection Steps

1. Locate EFMI folder (`~/Library/Application Support/XXMI Launcher/EFMI`).
2. Verify `d3dx.ini` exists.
3. Backup `d3dx.ini` → `d3dx.ini.cxorig`.
4. Edit only the `[System]` section: set `proxy_d3d11` and leave other lines untouched.
5. Write a marker line: `; FineWine chain: <backend> <target-hash8> <date>` in `[System]`.
6. Create a state file `EFMI/d3dx.ini.finewine-chain:` with `{ app_path, backend, target, target_sha256, mode: "path"|"copy", applied_at }`.
7. Verify: `d3dx.ini` contains marker + `proxy_d3d11` line; copied DLL matches source size if mode="copy".

> **Idempotency:** Running again with same app/backend → no-op except refreshing marker date. Revert restores original file exactly.

---

## 6. The Graphics Translation Pipeline

### Recommended Flow

```python
Endfield Engine (Unity IL2CPP)
        │
        ▼
DXMT (CrossOver's D3D11→Metal layer)
        │ (thin, direct mapping)
        ▼
Metal Framework / Apple Silicon GPU
```python

- **DXMT** maps D3D11 API calls almost 1:1 to Metal, avoiding heavier abstraction.
- It is independent of the D3DMetal/GPTK payload, so GPTK4 does **not** affect DXMT FPS.
- Requires **`-force-d3d11`** launch flag (or select “Launch with DirectX 11” in the launcher).

### Why DXMT Wins

1. Thinner translation layer → fewer stutters.
2. GPTK4 synergy improves Metal shader compilation more than D3DMetal’s internal pipeline.
3. EFMI’s 3DMigoto `proxy_d3d11` chain works cleanly with DXMT.
4. Stable frame pacing, consistent FPS.

> ⚠️ **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend; it is **not** loaded by DXMT. Keep `-force-d3d11` and optionally enable **DLSS via MetalFX** with the NGX fix below.

---

## 7. DLSS Support

- **Stock CrossOver 26.3 / DXMT 0.80** has a **resource-parameter bug** causing a black screen when trying DLSS.  
- **Fix:** Apply the NGX resource-pointer conversion proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).  
- **FineWine 1.2.3 alone does not install this fix.** You must have the **patched DXMT** containing the fix, or use **TAAU/AMD FSR3** with the stock build.

### How to Enable DLSS (MetalFX)

Set `DXMT_ENABLE_NVEXT=1` in the bottle’s `cxbottle.conf` and enable **DLSS (MetalFX)** in-game.
