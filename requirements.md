# Requirements

> **Page:** `Getting Started → Requirements`
> **Project:** Endfield_FineWine — running **Arknights: Endfield** (and other Windows games) on Apple Silicon macOS.

This page lists everything you need before installing or building **Endfield_FineWine**. The project ships **two independent products** with different requirements, so start by choosing your path, then work through the checklists below.

---

## 1. Choose your path

Endfield_FineWine provides two ways to play, plus an experimental native-ARM route:

| | **FineWine Patcher** | **FineWine (standalone)** | **CrossOver ARM** *(experimental)* |
|---|---|---|---|
| What it is | Patches a copy of a CrossOver **you own** | Its own app **and** Wine runtime | Patches the CrossOver ARM preview |
| Needs CrossOver | **Yes** — 26.3, licensed | No | Yes — ARM preview, licensed |
| Needs Rosetta 2 | **Yes** (x64 variant) | No — x64 runs through FEX | No |
| Minimum macOS | **15** (Sequoia) | **26** | 26.5+ |
| State | ✅ The established way to play | Beta | 🔄 Experimental |
| Best for | Most users; highest FPS | A self-contained app, no CrossOver | Native ARM without Rosetta |

> [!TIP]
> **New to the project?** Use **FineWine Patcher**. It is the most tested path and delivers the documented ~120 FPS result. The standalone app is newer (Beta), and CrossOver ARM is still experimental (ACE's kernel drivers do not load on ARM).

Details for each product live in their own READMEs: **[finewine-app/README.md](https://github.com/stoicswe/Endfield_FineWine/blob/main/finewine-app/README.md)** and **[patcher-app/README.md](https://github.com/stoicswe/Endfield_FineWine/blob/main/patcher-app/README.md)**.

---

## 2. Hardware requirements

### 2.1 Mac (Apple Silicon only)

| Requirement | Detail |
|---|---|
| **Chip** | Apple Silicon (M-series). **Intel Macs are not supported.** |
| **Tested chips** | M1, M2, M3, M4, M3 Pro, M4 Pro, M4 Max |
| **Baseline** | A base M1–M4 with 16 GB reaches ~45–60 FPS on Medium/Low |

### 2.2 Memory (RAM)

Unified memory is shared between the system and the GPU, so RAM — not the GPU — is usually the limiting factor.

| RAM | Expected experience |
|---|---|
| **16 GB** | Playable at mostly Low settings. Memory is the constraint; quit background apps before playing. See [14 — Performance on 16 GB Macs](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/14-performance-on-16gb-macs.md). |
| **24 GB+** | **Recommended.** Comfortable at higher settings (reference machine: M4 Pro, 24 GB). |

> [!NOTE]
> The game's GPU allocations (5–6 GB) come out of the same unified pool as everything else. A PC with 16 GB of RAM *plus* an 8 GB graphics card has effectively half again as much.

### 2.3 Cooling

> [!WARNING]
> **A MacBook Air is not recommended.** Airs have no active cooling fan. Sustained CPU translation generates continuous heat, causing severe thermal throttling, stuttering, and freezes. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for a good experience. Expect the chip to reach ~90 °C under sustained play — this is normal.

---

## 3. Software requirements

### 3.1 macOS version

| Product | Minimum | Tested |
|---|---|---|
| FineWine Patcher (x64) | macOS **15** (Sequoia) | macOS 26.5, 27.0 |
| FineWine standalone | macOS **26** | macOS 27.x |
| CrossOver ARM | macOS **26.5+** | macOS 27.x |

Check your version with **Apple menu → About This Mac**, or:

```bash
sw_vers
```bash

### 3.2 Rosetta 2

Required **only** for the x86_64 variants (FineWine Patcher x64, and building the patched Wine from source). The standalone app and CrossOver ARM do **not** need it.

Install it with:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

> [!NOTE]
> AVX and AVX2 are advertised through Rosetta on macOS 15+ (CrossOver's `wine` wrapper exports `ROSETTA_ADVERTISE_AVX=1`). AVX-512 is still unsupported. You do not need to configure this manually.

### 3.3 CrossOver (FineWine Patcher only)

| Requirement | Detail |
|---|---|
| **Version** | **26.3 specifically.** The swapped Wine modules must match the build's Wine 11.0 ABI. Other versions produce a *"CrossOver.app is version X, expected 26.3"* error. |
| **License** | A **licensed** install from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **ARM variant** | CrossOver **Preview ARM** (preview 20261111, build 27.0.0.41303) for the experimental native-ARM path. |

> [!IMPORTANT]
> Your **original** CrossOver is never modified. The patcher works on a **copy** (`/Applications/CrossOver_Endfield_Patch.app`).

### 3.4 The game

| Requirement | Detail |
|---|---|
| **Game** | A licensed copy of **Arknights: Endfield**. |
| **Launcher** | Installed via the **Gryphline launcher** (Windows) into a CrossOver bottle. Download from [endfield.gryphline.com](https://endfield.gryphline.com). |
| **Renderer** | Must run in **DirectX 11** (`-force-d3d11`) or **Vulkan**. DirectX 12 does not work under CrossOver. |

---

## 4. Optional & recommended components

### 4.1 GPTK4 / D3DMetal 4 (highly recommended for the Patcher)

Apple's **Game Porting Toolkit 4** upgrades the D3DMetal backend (DirectX 12 → Metal 4, MetalFX frame generation, HDR) for the fastest graphics path.

> [!IMPORTANT]
> **GPTK4 is optional and evaluation-only.** You must download it yourself from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit) — it may **not** be redistributed, so this project cannot bundle it. It targets **macOS 27** and Apple Silicon only.

- On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.
- **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal.

See [graphics-performance.md](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/graphics-performance.md) for install steps.

### 4.2 Steam + NotProton (optional integration)

To launch Endfield through Steam using [NotProton](https://github.com/NotProtonNot/NotProton):

| Component | Requirement |
|---|---|
| Steam for macOS | Installed (default `~/Library/Application Support/Steam`) |
| NotProton | Installed (default `~/Library/Application Support/notproton`) |
| Patched CrossOver | Built via `scripts/swap-into-crossover.sh` or the Patcher app |

See [notproton.md](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/notproton.md).

---

## 5. Building from source — additional requirements

Only needed if you build the patched Wine yourself instead of using the Patcher app.

| Requirement | Command / Detail |
|---|---|
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) — Apple Silicon, `/opt/homebrew` |
| **Build dependencies** | Installed by `./scripts/build-wine.sh deps` (bison, mingw-w64, meson, pkg-config, …) |
| **Disk space** | ~5 GB for the build tree |
| **Build time** | ~20–60 minutes |

> [!NOTE]
> Endfield is 64-bit only, so the build produces a **64-bit-only Wine** using the **standard toolchain** — no patched CrossOver clang (`cx-llvm`) is required.

```bash

# One shot: deps → fetch source → apply patches → configure → build

./scripts/build-wine.sh all
```bash

See [installation.md](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/installation.md) for the full build and deploy walkthrough.

---

## 6. Requirements summary matrix

| Requirement | FineWine Patcher | FineWine standalone | CrossOver ARM |
|---|:---:|:---:|:---:|
| Apple Silicon Mac | ✅ | ✅ | ✅ |
| Intel Mac | ❌ | ❌ | ❌ |
| macOS 15+ | ✅ | — | — |
| macOS 26+ | — | ✅ | ✅ (26.5+) |
| Rosetta 2 | ✅ (x64) | ❌ | ❌ |
| Licensed CrossOver 26.3 | ✅ | ❌ | — |
| CrossOver ARM preview | — | — | ✅ |
| The game (licensed) | ✅ | ✅ | ✅ |
| GPTK4 | ⭐ Recommended | N/A | N/A |
| Xcode CLT + Homebrew | Only to build from source | Only to build from source | Only to build from source |
| Active cooling | ✅ Required | ✅ Required | ✅ Required |

---

## 7. Pre-installation checklist

Run through this before installing:

- [ ] **Mac is Apple Silicon** (M-series). Confirm with `uname -m` → `arm64`.
- [ ] **macOS version** meets your chosen product's minimum (`sw_vers`).
- [ ] **RAM** is 16 GB or more (24 GB+ recommended).
- [ ] **Active cooling** — using a MacBook Pro / Mac Studio / Mac mini, not a MacBook Air.
- [ ] **Rosetta 2** installed if using the Patcher (`softwareupdate --install-rosetta --agree-to-license`).
- [ ] **CrossOver 26.3** installed and licensed (Patcher only).
- [ ] **The game** is owned and the Gryphline launcher is downloaded.
- [ ] **GPTK4** DMG downloaded (optional, Patcher only).
- [ ] **Disk space** available (~5 GB extra if building from source).
- [ ] **Background apps** will be closed before playing (browsers, Discord, etc.).

Verify your environment quickly:

```bash
sw_vers                          # macOS version
uname -m                         # arm64 = Apple Silicon
sysctl -n machdep.cpu.brand_string   # chip name
/pgrep -q oahd && echo "Rosetta installed" || echo "Rosetta not detected"
ls /Applications/CrossOver.app >/dev/null 2>&1 && echo "CrossOver present"
```html

---

## 8. Troubleshooting requirements issues

| Symptom | Likely cause | Fix |
|---|---|---|
| *"CrossOver.app is version X, expected 26.3"* | Wrong Cross
