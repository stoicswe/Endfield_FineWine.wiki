# Graphics & Performance

> **Arknights: Endfield on Apple Silicon — Graphics Backends, GPTK4, and Performance Tuning**
>
> The anti-cheat patches get Endfield past ACE; this page is about making it *render well*. Once the game launches, the practical question is which graphics backend to use, whether to install Apple's Game Porting Toolkit 4 (GPTK4), and how to tune settings for your specific Mac.

---

## 📌 Quick Summary

| Question | Recommendation |
|---|---|
| **Best graphics backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) + **DirectX 11** (`-force-d3d11`) |
| **Do I need GPTK4?** | **Highly recommended** — enables D3DMetal 4, MetalFX frame generation, and ~50% RAM reduction |
| **Upscaling** | **TAAU** or **AMD FSR3** — ⚠️ **Never use NVIDIA DLSS** (black screen under DXMT) |
| **Renderer** | **DirectX 11** — the game defaults to Vulkan/DX12, which fail under CrossOver 26.3 |
| **Minimum RAM** | 16 GB (playable at Low/Medium); 24 GB+ recommended for Max settings |
| **MacBook Air** | ❌ **Not recommended** — no active cooling; severe thermal throttling |

> [!NOTE]
> **You may not need GPTK4.** CrossOver 26.3 already bundles **D3DMetal 3.0** (= GPTK 3.0), and that is what Endfield renders on out of the box — it runs well on the tested Apple M4 Pro / macOS 27.0 setup with no extra graphics work. GPTK4 is an **optional, advanced** upgrade for the newest/fastest path.

---

## 1. The DirectX 11 Rule (Read This First)

**For Endfield specifically: set the game's own renderer to DirectX 11.** Endfield defaults to Vulkan/DX12.

- **DX12 fails** under CrossOver: `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library` → **white screen**.
- **Vulkan needs a newer MoltenVK** than CrossOver ships (see [Experimental: the Vulkan renderer](#experimental-the-vulkan-renderer)).
- **Setting the CrossOver *backend* to D3DMetal is NOT enough** to reroute the game's DX12 off `vkd3d` — the game itself must run in **DirectX 11**.

### How to force DirectX 11

**From the Gryphline launcher (recommended):**
1. Open **`CrossOver_Endfield_Patch`** — *not* the stock `CrossOver`.
2. Select the **Arknights Endfield** bottle, double-click **GRYPHLINK**.
3. Use the **dropdown next to the Start button → "Launch with DirectX 11"**.
  - That item starts the game with `-force-d3d11`.
  - The plain **Start** button launches the game's default Vulkan renderer (experimental).

**Or launch `Endfield.exe` directly:**
```bash
./scripts/launch-endfield.sh
```bash
This script handles wineserver cleanup, graphics args, and debug logging. You can also invoke Wine directly:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> [!WARNING]
> **A game update can reset the renderer back to Vulkan/DX12** → the white screen "comes back." Re-select DirectX 11. This is the usual cause when the white screen returns after an update ([troubleshooting.md](troubleshooting.md)).

---

## 2. Graphics Backends Explained

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**. There are five per-bottle backends: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

| Backend | Flag | Rendering Path | Upscaling | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | DX11 → Metal (direct) | TAAU / FSR3 | ⭐ **Best** | Recommended. Smooth, fast, with GPTK4 |
| **D3DMetal** | `-force-metal` | DX11/12 → Metal 4 | DLSS (MetalFX) | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | DX11 → Metal 4 | DLSS (MetalFX) | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | DX11 → Vulkan → MoltenVK | TAAU / FSR3 | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **wined3d** | *(no flag)* | DX11 → Wine's Vulkan | None | ❌ Broken | Black/grey screen — no 3D rendering |

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction that D3DMetal introduces.
2. **GPTK4 synergy:** The Game Porting Toolkit v4 patch improves Metal shader compilation and resource management, which benefits DXMT's direct pipeline more than D3DMetal's internal pipeline.
3. **Mod compatibility:** EFMI's 3DMigoto `d3d11.dll` wrapper correctly chains through DXMT's D3D11 implementation.
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK), and frame times are consistent.
5. **Dramatically lower memory usage:** DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to a **50% reduction** — making the game viable on 16 GB machines.

### The Four D3D11 Implementations Inside CrossOver

Measured in the patched app (`CrossOver_Endfield_Patch.app`):

| # | `d3d11.dll` | Size | What it is |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425 KB | Wine **wined3d** D3D11 (stock) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114 KB | **D3DMetal / GPTK shim** — thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4.7 MB | **DXMT** — full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3.2 MB | **DXVK** — full native D3D11→Vulkan implementation |

**Consequence:** a *real*, full D3D11 implementation exists as a normal PE DLL for DXMT and DXVK — the same kind of file 3DMigoto/ReShade hook on Windows and Linux. The D3DMetal path is a **shim**, not a full implementation.

> [!NOTE]
> The backend is chosen **per process** from the bottle's `CX_GRAPHICS_BACKEND`, applied by `cxcompatdb.so`. The bottle's `system32/d3d11.dll` is **NOT rewritten** — hash comparison confirms it's identical to stock wined3d. The backend is applied by redirecting the *load*, not by copying files into the prefix.

---

## 3. ⚠️ Critical: NVIDIA DLSS Causes Black Screen

> **Do NOT enable NVIDIA DLSS in the in-game graphics settings.**
>
> Selecting NVIDIA DLSS as the upscaling method completely breaks 3D rendering under DXMT, resulting in a full black screen. This is because DLSS requires actual NVIDIA hardware tensor cores — the MetalFX "spoof" that D3DMetal provides is not available through the DXMT code path.

**Safe upscaling options:**
- **TAAU** (Temporal Anti-Aliasing Upscaling) — built into the engine, zero external dependencies
- **AMD FSR3** (FidelityFX Super Resolution 3) — shader-based, works on any GPU

---

## 4. Installing GPTK4 (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it. These steps target **macOS 27 (beta)** for GPTK4. On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

### Why GPTK4 is Recommended

The 120 FPS benchmark and ~50% RAM reduction (~8–12 GB) were achieved with the GPTK4 patch installed. Without GPTK4, you may experience:
- Severe stuttering
- Lower framerates
- Shader translation bottlenecks

### 1. Download from Apple

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → the Downloads list.
2. Sign in with an Apple ID (a free Apple Developer account has historically been enough).
3. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x").
4. Mount the `.dmg` (it appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name).

### 2. Apply it to your **patched** CrossOver copy

Apply it to the patched copy, so you keep both the anti-cheat fixes **and** GPTK4.

**Scripted (recommended)** — point the swap script at the DMG's `redist/lib/external` and it rebuilds the patched app with D3DMetal replaced, Apple's signatures intact, and the bundle re-sealed:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

(Copy that folder to `~/Downloads/GPTK_4/redist/lib/external` — the script's default `GPTK_DIR` — and later rebuilds pick it up without the DMG.)

**Manual** — replace the two D3DMetal libraries (keep the `-old` backups), then re-seal the bundle:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"   # editing the app broke its seal
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path, which builds a fresh copy.

> [!TIP]
> **[FineWine Patcher.app](patcher-app/README.md) can do this for you:** mount the *"Evaluation environment for Windows games …"* DMG and the patcher's optional **GPTK4 / D3DMetal** step installs it into the copy it creates (only `lib64/apple_gptk/external/` is replaced). It is never bundled or redistributed — the app reads the DMG you supplied.

### Caveats

- **GPTK4 wants macOS 27 (beta)** + Metal 4. On **macOS 26, stay on the bundled D3DMetal 3.0.**
- Keep the `-old` / `external.cxorig` backups and be ready to revert (`SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with the stock 3.0).
- Apple Silicon only; Rosetta 2 required.

---

## 5. Performance Benchmarks

### Reference Machine

| Spec | Value |
|---|---|
| **Hardware** | Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E) |
| **Memory** | **24 GB Unified Memory** |
| **OS** | macOS 27.0 |
| **CrossOver** | 26.2.0 / 26.3.0 |
| **Also tested** | M3 / macOS 26.5; base M4 with 16 GB |

### Frame Rate & Quality Settings

> **Optimal Backend:** **DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`** with **GPTK4 (highly recommended)**. This drops RAM usage from ~16 GB down to ~8–12 GB (~50% reduction) and dramatically boosts FPS.

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + GPTK4 | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + GPTK4 | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — see below | — |

### Measured Performance (DX11, October 2026)

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM Usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max Settings FPS** | Playable but lower | **120 fps** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS spoof (MetalFX) | TAAU / FSR3 only |
| **Mod Support** | ✅ | ✅ |
| **CPU Cores Used** | ~4 cores | ~4 cores |

> [!NOTE]
> Occasional shader compilation stutters may occur during first-time encounters with new effects or areas. These diminish over time as DXMT's shader cache warms up.

---

## 6. Thermal & CPU Behaviour

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal for this workload; Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.
- **Swap Pressure:** Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU. Unified memory means GPU VRAM allocations (5–6 GB) and system RAM share the same pool. Even an M4 Pro experiences significant swap pressure under sustained play. **Quit background applications** (browsers, Discord, heavy apps) before launching.

### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; tpshell's VMProtect obfuscation dramatically increases the number of unique instruction blocks that must
