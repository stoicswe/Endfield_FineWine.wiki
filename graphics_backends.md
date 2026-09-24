# Graphics Backends

> **Engineering Reference** — how Arknights: Endfield renders on Apple Silicon through CrossOver's Wine, and how to select, tune, and troubleshoot the graphics backend.

---

## 1. Why graphics backends matter

Arknights: Endfield is a **Unity IL2CPP** title that ships with three renderer choices: **Vulkan** (default), **DirectX 12**, and **DirectX 11**. On macOS, Wine cannot talk to a real GPU directly — it must translate the game's DirectX or Vulkan calls into **Metal**, Apple's graphics API. The *graphics backend* is the translation layer that performs this job.

CrossOver 26 ships with four backend options, each with different trade‑offs:

| Backend | Source | API path | Best for |
|---|---|---|---|
| **D3DMetal** | Apple GPTK (closed source) | DX11/DX12 → Metal directly | Fastest DX12 path; DLSS via MetalFX |
| **DXMT** | `3Shain/dxmt` (open source) | DX11 → Metal | DX11 titles; also DLSS/MetalFX |
| **DXVK** | Open source | DX10/11 → Vulkan → MoltenVK → Metal | Broad DX9‑11 support; no DLSS |
| **Wine (wined3d)** | Wine built‑in | DX11 → OpenGL → MoltenVK (experimental) | Fallback only; not recommended |

> **Key fact:** For Endfield specifically, the game **must** run in DirectX 11 mode. Vulkan and DX12 both fail under CrossOver 26.2 (see §4).

---

## 2. The macOS graphics stack (simplified)

```text
Arknights: Endfield
        │
   ┌────┴────┐
   │         │
 DX11      Vulkan
   │         │
   ├─ D3DMetal ──→ Metal
   ├─ DXMT ────→ Metal
   ├─ DXVK ───→ Vulkan ─→ MoltenVK ─→ Metal
   └─ vkd3d ──→ Vulkan ─→ MoltenVK ─→ Metal
```sql

- **D3DMetal** and **DXMT** translate DirectX **directly** to Metal — one hop.
- **DXVK** and **vkd3d** translate to Vulkan first, then MoltenVK converts Vulkan to Metal — two hops, more overhead.
- GPTK (Game Porting Toolkit) is Apple's closed‑source D3DMetal distribution. CrossOver 26 bundles **D3DMetal 3.0**; GPTK4 (D3DMetal 4) is an optional upgrade for macOS 27+.

---

## 3. Selecting a backend

### 3.1 Via CrossOver's GUI

1. Open **CrossOver** (or the patched `CrossOver_Endfield_Patch.app`).
2. Select the **Arknights Endfield** bottle.
3. Click **Advanced Settings** → **Graphics**.
4. Choose a backend from the dropdown: `Auto`, `DXMT`, `D3DMetal`, `DXVK`, `Wine (wined3d)`.
5. (Optional) Enable **DLSS‑powered‑by‑MetalFX** and **MSync**.

### 3.2 Via `cxbottle.conf` (scripted / auditable)

The GUI stores its settings in the bottle's config file at  
`~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf`.  
You can also write them directly:

```ini
[EnvironmentVariables]

# Graphics backend: d3dmetal | dxmt | dxvk | wined3d

# (key absent = Auto)

CX_GRAPHICS_BACKEND=d3dmetal

# DLSS / MetalFX (D3DMetal path)

D3DM_ENABLE_METALFX=1

# DLSS / MetalFX (DXMT path)

DXMT_ENABLE_NVEXT=1

# MSync (Mach‑semaphore sync)

WINEMSYNC=1
```python

> These keys were verified against CrossOver 26.2.0. Older environment variables (`WINED3DMETAL`, `WINEDXVK`, `WINEESYNC`) are still migrated automatically by CrossOver's bottle templates.

---

## 4. Arknights: Endfield — the DirectX 11 rule

**This is the single most important graphics setting for this game.**

Endfield defaults to **Vulkan**. Under CrossOver 26.2:

- **Vulkan** → MoltenVK fails to render (white/blank screen).
- **DirectX 12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders (`Cannot load DXIL conversion library`), also white screen.
- **DirectX 11** → uses the mature D3DMetal/DXMT path and renders correctly.

### 4.1 Forcing DirectX 11

**Through the Gryphline launcher (recommended):**

In the launcher's main window, use the dropdown next to the **Start** button and select **"Launch with DirectX 11"**. This passes `-force-d3d11` to the game.

**Through a direct launch:**

```bash

# Use the provided helper script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

> ⚠️ A game update can reset the renderer back to Vulkan/DX12. If the white screen returns, re‑select DirectX 11.

### 4.2 What *not* to do

Do **not** "fix" a white screen by manually overwriting CrossOver's  
`lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` copies.  
Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism. Dropping them in as defaults breaks `unityplayer.dll` init (**Windows error 1114**).

---

## 5. GPTK4 — optional advanced upgrade

Apple's **Game Porting Toolkit 4** (released June 2026) bundles **D3DMetal 4**, which translates DirectX 12 → Metal 4 (Apple's newest graphics API) and adds MetalFX frame generation and HDR.

- CrossOver 26.2 ships **D3DMetal 3.0**. Endfield runs well on 3.0.
- GPTK4 is **macOS 27‑era software** and is an **optional, advanced** upgrade.

### 5.1 Download

From [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)  
→ "Evaluation environment for Windows games 4.x"  
→ The DMG holds the D3DMetal redistributable in `redist/lib/external/`.

### 5.2 Apply to the patched CrossOver copy

**Scripted (recommended):**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

Or copy that folder to `~/Downloads/GPTK_4/redist/lib/external` (the script's default `GPTK_DIR`) and later rebuilds pick it up automatically.

**Manual:**

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/<mounted GPTK volume>"   # check with: ls /Volumes/

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null

# Re‑seal the bundle (editing the app breaks its signature)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **CXPatcher / Procyon** can also drop a GPTK DMG's D3DMetal into a CrossOver copy automatically. These tools patch **graphics only**; you still need this project's Wine‑module swap for the anti‑cheat. Apply **both** to the same CrossOver copy.

---

## 6. Performance tuning

### 6.1 In‑game settings that matter

The game's own graphics settings (set in the launcher or in‑game) are the primary levers. On a 16 GB Mac, memory is the limit, not the GPU. Key settings:

| Setting | Effect on a Mac |
|---|---|
| **Texture Quality** | Main *memory* lever — textures live in unified memory. Low or Medium on 16 GB. |
| **Resolution** | GPU work. The GPU usually has headroom. |
| **DLSS / DLAA** | Works via MetalFX (D3DMetal presents as NVIDIA). DLAA looks sharpest; Quality if you need frames. |
| **Shadow Quality, Scene Details, Vegetation** | Add draw calls → work for the main thread (the bottleneck under Rosetta). |
| **Volumetric Fog / Clouds** | Off or Very Low. |
| **High Resolution Mode** (CrossOver bottle setting) | Renders a white screen — **leave it off**. |

A proven starting point on a 16 GB M4: Graphics Quality *Very Low*, Resolution 1800×1169, FPS 120, DLSS → DLAA, Reflex on.

### 6.2 CrossOver backend choices

- **D3DMetal** (recommended) — fastest DX12 path, DLSS via MetalFX.
- **DXMT** — good for DX11 titles, also supports DLSS/MetalFX.
- **DXVK** — extra hop, no DLSS. Fallback only.

Enable **DLSS (MetalFX)** and **MSync** in the bottle's Advanced Settings, or set the `cxbottle.conf` keys as shown in §3.2.

### 6.3 Monitoring

```bash

# Swap usage (watch for >6 GB)

sysctl vm.swapusage

# System‑wide free percentage

memory_pressure | tail -1

# Per‑thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# GPU utilization (AGX)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

---

## 7. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **White / blank screen** | Game reset to Vulkan or DX12 by an update | Force DirectX 11 (launcher dropdown or `-force-d3d11`) |
| **`unityplayer.dll` error 1114** | Overwrote graphics DLLs with GPTK copies, or launched `Endfield.exe` directly without the launcher's working directory | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`; launch via the Gryphline launcher |
| **Black screen on later launches** | Game's registry data is corrupt | Delete `HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…` via `regedit`, then log in again |
| **DX11 device creation fails (`80004005`)** | `ntdll.so` missing `lib64` rpath → `cxcompatdb.so` fails to load → backend not applied | Re‑run `./scripts/swap-into-crossover.sh` (it adds the rpath and re‑seals) |
| **"CrossOver_Endfield_Patch is damaged"** | Bundle seal broken | Re‑run `./scripts/swap-into-crossover.sh` (re‑seals it) or manually `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |

> Full troubleshooting: [troubleshooting.md](troubleshooting.md)  
> Memory‑pressure freeze on 16 GB Macs: [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

---

## 8. Reference architecture

```sql
CrossOver 26.2 graphics stack
─────────────────────────────
Wine 11.0 · Wine Mono 10.4.1 · vkd3d 1.18 (D3D12→Vulkan)
DXMT v0.72 · D3DMetal 3.0 (or GPTK4's D3DMetal 4)
MSync (Mach semaphores)
```sql

**Backend selection flow:**

```sql
Game requests DX11
      │
      ▼
CrossOver bottle's CX_GRAPHICS_BACKEND
      │
      ├─ d3dmetal ──→ D3DMetal.framework → Metal
      ├─ dxmt    ──→ DXMT → Metal
      ├─ dxvk    ──→ DXVK → Vulkan → MoltenVK → Metal
      └─ (absent) ──→ Auto: D3DMetal for DX11/12, wined3d for older
```text

---

## 9. Further reading

- **Graphics research background:** [06-graphics-and-gptk.md](06-graphics-and-gptk.md)
- **Performance on 16 GB Macs:** [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)
- **Troubleshooting:** [troubleshooting.md](troubleshooting.md)
- **The working solution (anti‑cheat + graphics):** [13-working-solution.md](13-working-solution.md)
- **Installation guide:** [installation.md](installation.md)
- **Consolidated references:** [references.md](references.md)
