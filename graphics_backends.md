# Graphics Backends — Endfield_FineWine (Engineering Reference)

**Page:** `graphics_backends`  
**Project:** *Endfield_FineWine* – Arknights: Endfield on Apple Silicon  

---

## 1. Overview

Arknights: Endfield runs on **Apple Silicon macOS** inside a custom-patched CrossOver Wine environment. After pasting the VMProtect/TenProtect protector and passing ACE anti‑cheat, the game renders through Apple’s **D3DMetal** or **DirectX 11 → Metal** pipelines. This page describes the four main graphics backends supported by CrossOver 26.x, how they are selected, which one to pick today, and how to tune them.

> ⚠️ All patches below are provided as‑is. Running the game may violate its Terms of Service; you take on the associated risks.

---

## 2. Available Graphics Backends

CrossOver exposes five per‑bottle options via the `cxcompatdb.so` selector. Only three are used for rendering:

| Backend | What it does | Typical flags | Notes |
|---|---|---|---|
| **Auto** (default) | Uses whatever CrossOver chooses per process | N/A | Often falls back to Vulkan/MoltenVK and causes black screens after an update. |
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | DirectX 11 → Metal translation layer (thin, fast) | `-force-d3d11` launch flag | Best overall for playability and low memory (~8–12 GB RAM). |
| **D3DMetal** (`CX_GRAPHICS_BACKEND=d3dmetal`) | DirectX 11/12 → Metal (full native implementation) | `-force-metal` | Slower (≈16 GB RAM), higher CPU sync overhead. |
| **DXVK** (`CX_GRAPHICS_BACKEND=dxvk`) | DirectX 9/10/11 → Vulkan → MoltenVK | `-force-vulkan` | Works but adds extra hop; no DLSS. |
| **Wine (wined3d)** | Builtin Wine D3D11 | none | Not suitable for modern games. |

> **Important:** On Apple Silicon the whole stack runs **under Rosetta 2** (x86_64 → arm64). A native arm64 Wine would break the `#ifdef __x86_64__` int3 hack that makes Endfield launch (see §08).

---

## 3. Recommended Configuration (October 2026)

The current “best practice” setting is:

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DLSS_ENABLE_NVEXT"    = "1"   ; MetalFX upscaler
"MSYNC"                = "0"    ; disable MSync for smoother frame pacing
"METAL_HUD"            = "1"   ; optional metal overlay
```bash

**Full command line for launching:**

```bash
scripts/launch-endfield.sh   # appends "-force-d3d11"

# OR directly:

"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" -force-d3d11
```bash

### Key tuning knobs

| Setting | Value | Effect |
|---|---|---|
| **Backend** | `dxmt` | Most-tested, smooth, ~120 fps on M4 Pro. |
| **Launch flag** | `-force-d3d11` | Forces DirectX 11 instead of default DX12/Vulkan. |
| **GPTK patch** | v4 (Game Porting Toolkit 4) | **Highly recommended** – gives ~50% less RAM, better shader compilation. Optional but strongly advised. |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT); **DLSS via MetalFX** with the NGX fix (see §5) | DLSS on stock DXMT 0.80 crashes because of a resource‑parameter bug. |
| **MSync** | `1` (on) | Keeps Mach semaphores; speeds mutex waits 23×. Turn off (`0`) for more stable frame pacing on base M3. |
| **High Res Mode** | Off (disable RetinaMode) | Prevents white/screen‑scale artifacts. |

---

## 4. Backend Comparison

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max Settings FPS** | Playable but lower | **~120 fps** (M4 Pro) |
| **Shader stutters** | Occasional | Occasional (less frequent) |
| **Memory pressure freeze risk** | Higher (more VRAM share) | Lower (half the memory) |
| **CPU cores used** | ~4 | ~4 |
| **DLSS support** | Via MetalFX (needs D3DMetal 4) | Through MetalFX (with NGX fix) |

> **Note:** On a 16 GB Mac the game becomes **memory‑limited**, not GPU‑limited. Unified memory shares GPU VRAM (5–6 GB) with everything else. Quit background apps before playing.

---

## 5. How Graphics Translation Works

```text
Endfield.exe (Unity IL2CPP)
   │
   ▼
Armor (VMProtect/TenProtect) ──► Rosetta signal handling fixes ──► ACE Anti‑Cheat
   │
   ▼
Unity Engine Renderer
   │
   ├── DXMT (DirectX 11 → Metal)          ← recommended
   ├── D3DMetal (direct DX→Metal)         ← heavier
   └── DXVK → Vulkan → MoltenVK           ← fallback
```json

- **DXMT** is a thin mapping layer that converts DirectX 11 API calls almost 1:1 into Metal. It is independent of the GPTK4/D3DMetal payload.
- **GPTK4** updates the separate D3DMetal backend; it does **not** affect DXMT.
- **DLSS** upscaling goes through MetalFX. On stock DXMT 0.80 a parameter‑conversion bug breaks it → use TAAU/FSR3 or the NGX fix (see §5).

---

## 6. Selecting a Backend

### 6.1 Default recommendation

- **Renderer:** DirectX 11 (set in-game to “Force DirectX 11”).
- **Backend:** `dxmt`.
- **Launch flag:** `-force-d3d11`.

### 6.2 When to switch

| Situation | Choose | Reason |
|---|---|---|
| Game defaults to Vulkan/DX12 | Force **DX11** (`-force-d3d11`) or run via **MoltenVK** | DX12 fails under CrossOver (`vkd3d` cannot compile DXIL/SM6 shaders → white screen). |
| Need maximum FPS on M4 Pro | **DXMT** + TAAU/FSR3 | Highest sustained 120 fps. |
| Want DLSS super resolution | Enable **DLSS (MetalFX)** with the NGX resource‑fix (see §5) | Requires MetalFX; stock DXMT 0.80 lacks it. |
| Memory constrained (16 GB Mac) | **DXMT** (uses ~½ RAM) | Avoids memory‑pressure freezes. |
| Using EFMI character mods | Keep **DXMT**; load mods via 3DMigoto chain (see §7) | Works well. |
| Testing Vulkan path | Set `GFXARGS=-force-vulkan scripts/launch-endfield.sh` | Renders through MoltenVK, but slower. |

> **Never** set `CX_GRAPHICS_BACKEND=wined3d` unless debugging. That serves Wine’s builtin D3D11 and breaks Unity engine init (**error 1114**).

---

## 7. Build & Deploy Workflow

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install.

### Step 1 – Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps → fetch → apply patches → configure → build
./scripts/swap-into-crossover.sh     # deploy patched modules into a copy of CrossOver
./scripts/create-bottle.sh           # create "Arknights Endfield" bottle (win11 64-bit, D3DMetal+DLSS+MSync)
open /Applications/CrossOver_Endfield_Patch.app   # run game – NOT stock CrossOver
```bash

### Step 2 – Install the Gryphline launcher

Download the Windows launcher from **endfield.gryphline.com**.  
Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*, or run:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" -force-d3d11
```bash

### Step 3 – Create the bottle & install the game

Run `./scripts/create-bottle.sh UPDATE=1` to set backend/upscaler/MSync. Then install the Gryphline launcher into the bottle and log in.

### Manual alternative (auditable)

```bash
cp -a /Applications/CrossOver.app build/CrossOver_patched.app
mv "$CXR/lib/wine/x86_64-unix/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so.cxorig"
cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## 8. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **Black/grey screen immediately** | Missing `-force-d3d11` or running **DirectX 12** (default) | Launch with the **Launch with DirectX 11** option in the Gryphline dropdown, or add `-force-d3d11`. |
| **Stock DXMT 0.80 + DLSS turns scene black** | Resource‑parameter bug in bundled DXMT | Use **TAAU** or **AMD FSR3**; or install the NGX fix (see §5). |
| **Game crashes with exit code 11 after installer** | Wine‑side crash during install, often `msync:` lines truncated | Run the same program via terminal: `"$CXR/bin/wine"
