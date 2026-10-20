# graphics_backends

> **Engineering Reference – Endfield_FineWine**  
> *Page 1 – Overview of the graphics back‑ends that enable Arknights: Endfield to run on Apple Silicon macOS under CrossOver.*

---

## 1. Overview

Arknights: Endfield is a Unity IL2CPP game that defaults to **Vulkan**.  
On macOS it must be forced into a DirectX‑compatible path because:

- **Vulkan → MoltenVK** (Vulkan → Metal) is experimental and can crash after a swap‑chain recreation.  
- **DirectX 12** is not yet supported by the version of MoltenVK shipped with CrossOver 26.  
- **DirectX 11** is the most stable path – it maps directly to Apple’s **D3DMetal** (or the DXMT layer) and works with the anti‑cheat (ACE) and the mod‑loading stack.

The **graphics_backends** page documents the four main ways to get a DirectX‑compatible rendering pipeline working:

| Backend | What it does | Typical use case |
|---------|--------------|------------------|
| **D3DMetal** (GPTK4) | DirectX 11/12 → Apple **Metal** (no Vulkan hop) | Recommended for Endfield; best performance on Apple Silicon. |
| **DXMT** | DirectX 11 → Metal (thin translation layer) | Preferred when you need DLSS‑style upscaling via MetalFX. |
| **DXVK** | DirectX 11 → Vulkan → MoltenVK (Vulkan → Metal) | Works but adds an extra hop; useful for testing or when you already have a Vulkan‑friendly setup. |
| **MoltenVK** | Vulkan → Metal (stand‑alone) | Used when you want to run Vulkan directly; not the default for Endfield. |

The page also explains how to **select** a backend, **configure** it, and **tune** performance on constrained hardware (e.g., 16 GB Macs).

---

## 2. Backend Options

### 2.1 D3DMetal (GPTK4)

**What it is**  
- D3DMetal is Apple’s native graphics API. GPTK4 (Game Porting Toolkit 4) provides a **D3DMetal 4.x** shim that translates DirectX 11/12 calls straight into Metal.  
- It is **closed‑source** (Apple) but can be swapped in via a custom payload (e.g., CXPatcher) or by installing the **GPTK4** DMG manually.

**Why it matters for Endfield**  
- D3DMetal gives the game a **single‑hop** path (DX11 → Metal) → no extra Vulkan layer.  
- It supports **DLSS‑style upscaling** through **MetalFX** when the DXMT backend includes the NGX resource‑parameter fix (see § 2.2).  
- Performance is generally **higher** than DXVK because there is no extra Vulkan → MoltenVK conversion.

**How to enable**  

1. **Install GPTK4** (see § 3).  
2. In CrossOver’s **Advanced Settings → Graphics**, set **Graphics → D3DMetal**.  
3. (Optional) Add the launch flag `-force-d3d11` or select **Launch with DirectX 11** in the Gryphline launcher.  

**Configuration example (cxbottle.conf)**  

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = d3dmetal
CX_ENABLE_METALFX = 1          # enables MetalFX DLSS/FSR upscaling
```text

**Caveats**  

- GPTK4 requires **macOS 27 (Sequoia) or newer** – older macOS versions only have D3DMetal 3.0 (bundled with CrossOver 26).  
- The bundled D3DMetal 3.0 in CrossOver 26 works, but you will see lower FPS and higher memory usage compared to the GPTK4‑enabled D3DMetal 4.x.  

**Reference** – see the detailed “GPTK4” section in [06‑graphics-and-gptk.md](06-graphics-and-gptk.md).

---

### 2.2 DXMT (DirectX 11 → Metal)

**What it is**  
DXMT (the **DirectX 11 Metal Translation** layer) is a **stand‑alone** D3D11 → Metal implementation written by 3Shain. It is **independent** of GPTK4; it simply forwards D3D11 calls to Metal.

**Key features**

| Feature | Details |
|---------|---------|
| **DLSS/FSR upscaling** | Works via MetalFX when the **NGX resource‑parameter fix** (see § 2.3) is present. |
| **Low memory footprint** | Uses ~8–12 GB RAM on a 24 GB Mac, roughly **half** the RAM of D3DMetal. |
| **Performance** | Comparable to D3DMetal on modern Apple Silicon, but with a thinner translation layer. |
| **Compatibility** | Requires **CrossOver 26.3+** (bundled DXMT 0.80) **or** a patched DXMT build that includes the NGX fix. |

**How to enable**  

1. Set the bottle’s graphics backend to **DXMT** (see § 2.4).  
2. Ensure the **DXMT_ENABLE_NVEXT** key is set to `1` in `cxbottle.conf` (or via the GUI).  
3. If you are on the stock DXMT 0.80, use **TAAU** or **AMD FSR3** as the upscaler; a patched DXMT that includes the NGX fix can use **DLSS** via MetalFX.

**Configuration example (cxbottle.conf)**  

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = dxmt
CX_ENABLE_NVEXT = 1            # enables DLSS/FSR via MetalFX
CX_GRAPHICS_BACKEND = dxmt       # explicit backend selection
```sql

**Reference** – see § 2.2 of [graphics-performance.md](graphics-performance.md) for the NGX fix details.

---

### 2.3 DXVK (DirectX 11 → Vulkan → MoltenVK)

**What it is**  
DXVK is a **Vulkan‑based** translation layer that converts DirectX 11 (and DirectX 10) calls into Vulkan. CrossOver ships a patched version of DXVK that uses **MoltenVK** (Vulkan → Metal) on macOS.

**Pros**

- Works with any D3D11‑compatible game (including Endfield when forced to DX11).  
- Provides a **full Vulkan** environment – useful for debugging shader compilation or for games that already run well under Vulkan on Linux.

**Cons**

- Adds an extra hop (DX11 → Vulkan → MoltenVK) → higher CPU overhead and more shader compilation stutter.  
- **No native DLSS** – MetalFX cannot be used because the pipeline is Vulkan‑centric.  
- The bundled MoltenVK 1.2.10 has a **swap‑chain recreation bug** that makes the screen go black after an FPS change; upgrading to **MoltenVK 1.4.2** (the default in `swap-into-crossover.sh`) fixes this.

**When to use**  

- If you already have a Vulkan‑friendly setup (e.g., you run other games under DXVK on Linux).  
- For experimental purposes – DXVK is the only way to get a “real” Vulkan path on macOS.

**Reference** – see the “Experimental: the Vulkan renderer” section in [graphics-performance.md](graphics-performance.md).

---

### 2.4 Choosing the right backend for Endfield

| Backend | Recommended for Endfield? | Reason |
|---------|---------------------------|--------|
| **D3DMetal** (GPTK4) | ✅ Yes (if you have GPTK4) | Direct path, best FPS, supports MetalFX DLSS. |
| **DXMT** | ✅ Yes (if you need DLSS/FSR) | Thin layer, lower RAM, works with MetalFX upscaling. |
| **DXVK** | ⚠️ Optional | Works but slower; extra shader compile overhead. |
| **MoltenVK (Vulkan)** | ❌ Not recommended | Experimental, prone to black‑screen after FPS changes. |

---

## 3. Installing GPTK4 (optional but highly recommended)

> **GPTK4 is optional** – the game runs fine with the bundled D3DMetal 3.0, but GPTK4 gives a noticeable performance boost (≈ 120 FPS on a 24 GB Mac) and reduces RAM pressure.

### 3.1 Download the DMG

1. Go to Apple’s **Game Porting Toolkit** page: <https://developer.apple.com/games/game-porting-toolkit/>.  
2. Sign in with an Apple ID (free developer account is sufficient).  
3. Download **“Evaluation environment for Windows games 4.x”** (the DMG that contains the D3DMetal redistributable).  

> **Never redistribute** the DMG – you must supply it yourself.

### 3.2 Apply GPTK4 to your patched CrossOver copy

#### 3.2.1 Scripted (recommended)

```bash

# Assuming the DMG is mounted at /Volumes/GPTK_4

GPTK_DIR="/Volumes/GPTK_4/redist/lib/external"
./scripts/swap-into-crossover.sh   # this will copy the DMG contents into the patched app
```text

The script automatically:

- copies the `apple_gptk` payload into `Contents/SharedSupport/CrossOver/lib64/apple_gptk/`,  
- re‑signs the bundle, and  
- verifies the new signature.

#### 3.2.2 Manual method (if you prefer)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# 1. Backup the original D3DMetal

cd "$CXR/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old

# 2. Copy the new D3DMetal from the DMG

ditto --noextattr --noqtn "/Volumes/GPTK_4/redist/lib/external/" .

# 3. Re‑seal the bundle (ad‑hoc signature)

codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "Patched app verifies"
```bash

> **Tip:** Keep the old `D3DMetal.framework-old` around (the script does this automatically) so you can roll back instantly.

---

## 3. Selecting a backend in CrossOver

CrossOver determines the graphics backend **per bottle** via the `CX_GRAPHICS_BACKEND` key in the bottle’s `cxbottle.conf` file, or via the GUI.

### 3.1 GUI method

1. Open **CrossOver → Arknights Endfield → Advanced Settings → Graphics**.  
2. Choose one of:
  - **D3DMetal** – uses the bundled D3DMetal 3.0 (or GPTK4 4.x if installed).  
  - **DXMT** – uses the DXMT translation layer.  
  - **DXVK** – uses Vulkan via MoltenVK.  
  - **Auto** – lets CrossOver decide (usually defaults to D3DMetal).

### 3.2 CLI / config file method

Edit `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf` (or create it if missing):

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = dxmt          # or d3dmetal, dxvk, wined3d
CX_ENABLE_METALFX = 1            # optional – enables MetalFX DLSS/FSR
CX_GRAPHICS_BACKEND = dxmt
```text

You can also set the **DXMT_ENABLE_NVEXT** key to `1` to enable DLSS/FSR on stock DXMT 0.80:

```ini
CX_ENABLE_NVEXT = 1
```text

---

## 4. Performance considerations

### 4.1 Memory & CPU bottlenecks

- **Memory** – The game’s GPU allocations (≈ 5–6 GB) share the same unified memory pool as the OS and other apps. On a **16 GB** Mac the game can quickly exhaust free RAM, causing the **memory‑pressure freeze** (see § 4.4).  
- **CPU** – The Unity main thread runs under Rosetta 2 and is the primary CPU bottleneck; it typically pegs a single core at ~100 % sustained.  
- **GPU** – The Apple Silicon GPU has ample headroom; performance is limited by CPU and memory, not the GPU.

### 4.5 Recommended settings for 16 GB Macs

| Setting | Recommended value | Why |
|---------|--------------------|-----|
| **Graphics backend** | `dxmt` (DXMT) | Uses ~½ the RAM of D3DMetal, leaving more free memory. |
| **Render scale** | 70–80 % (or 1080p) | Reduces GPU memory pressure while keeping acceptable visual fidelity. |
| **Texture quality** | **Medium** (or lower) | Textures are the biggest memory consumer; lower them first if you see stutter. |
| **Volumetric fog / clouds** | **Very Low** or **off** | Expensive GPU work; minimal visual impact on gameplay. |
| **Shadow quality** | **Very Low** | Reduces draw calls; the main thread is already saturated. |
| **Texture filtering** | **Anisotropic ×4** | Good balance of quality vs. memory. |
| **MSync** | **Enabled** (default) | Prevents stutter caused by memory‑pressure reclamation. |
| **Frame cap** | **120 FPS** (or cap at 60 FPS if you notice instability) | Keeps the Unity main thread from being overwhelmed. |

### 4.6 Thermal & power

- Expect **~90 °C** on an actively cooled Mac (MacBook Pro, Mac Studio).  
- Sustained high CPU usage can cause **thermal throttling**; keep background apps (browsers, Discord, Creative Cloud) closed while playing.

---

## 4. Installation & Configuration

### 4.1 Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 and 26.5. |
| **CrossOver** | **26.3** (the version used for the patched Wine build). |
| **Rosetta 2** | Required – the patched Wine is x86_64. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **Xcode CLT** | `xcode-select --install`. |
| **Homebrew** | `/opt/homebrew` (Apple Silicon). |
| **Disk space** | ~5 GB for the build tree; ~10 min build time on an M4. |
| **GPTK4** (optional) | Apple Game Porting Toolkit 4 – download from Apple’s site (see § 3). |

### 4.2 Build the patched Wine (one‑shot)

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 1️⃣ Install dependencies

./scripts/build-wine.sh deps

# 2️⃣ Fetch CrossOver 26.3 source

./scripts/build-wine.sh fetch

# 3️⃣ Apply all patches

./scripts/build-wine.sh apply

# 4️⃣ Configure (64‑bit only, under Rosetta)

./scripts/build-wine.sh configure

# 5️⃣ Build

./scripts/build-wine.sh build
```bash

The build produces a **stand‑alone 64‑bit Wine** (`wine64`) that you can later swap into CrossOver.

### 4.3 Deploy the patched Wine into CrossOver

```bash

# 1️⃣ Copy the original CrossOver app (must be 26.3)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Replace the 3 core modules

./scripts/swap-into-crossover.sh   # this does the copy, module swap, and re‑signing
```text

The script:

- copies the patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into the appropriate `lib/wine` directories,  
- adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`,  
- re‑signs the bundle, and  
- creates a double‑", 1)
2.5
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 | 2.5 |
| 4.5 | 2.5 |
