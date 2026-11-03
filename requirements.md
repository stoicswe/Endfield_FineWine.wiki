# Requirements — Endfield_FineWine (Getting Started)

This page lists every hardware, software, and dependency requirement for running **Arknights: Endfield** on Apple Silicon macOS through the FineWine-patched CrossOver Wine. Use it as a pre-flight checklist before beginning the [installation](installation.md).

> [!TIP]
> If you just want to get the game running with the fewest manual steps, use the **FineWine Patcher.app** (see [patcher-app/README.md](../patcher-app/README.md)). It automates most of the requirements below. The manual path documented here is for builders, auditors, and advanced users.

---

## 1. Overview

FineWine is not a standalone game or emulator. It is a set of **patches to CrossOver's Wine**, plus scripts to build and deploy them. You must supply:

- A licensed copy of **CrossOver** (from CodeWeavers)
- A licensed copy of **Arknights: Endfield** (via the Gryphline launcher)
- Optionally, Apple's **Game Porting Toolkit 4 (GPTK4)** for best performance

The patched Wine is **x86_64** and runs under Apple's **Rosetta 2** translation layer. Everything below is required unless marked optional.

---

## 2. Hardware Requirements

| Requirement | Minimum | Recommended | Notes |
|-------------|---------|-------------|-------|
| **Processor** | Apple Silicon M1 | M4 Pro / M3 Pro / M4 Max | Intel Macs are **not supported** |
| **Memory (RAM)** | 16 GB unified | 24 GB+ unified | Endfield shares unified memory between CPU and GPU |
| **Storage** | 20 GB free | 50 GB+ free | ~5 GB for the build tree, plus the game (~30–50 GB) |
| **Cooling** | Active (fans) | MacBook Pro / Mac Studio / Mac mini | **MacBook Air is off-limits** — see below |

### ⚠️ MacBook Air — Not Supported

MacBook Air models have **no active cooling fans**. Sustained Rosetta 2 x86_64 translation generates intense, continuous heat, causing severe thermal throttling, stuttering, freezes, and stalls very quickly.

> **An actively cooled Mac (MacBook Pro, Mac Studio, or Mac mini) is required** for this workload.

### Memory Reality Check

Endfield is **CPU and RAM bound**, not GPU bound. On Apple Silicon, GPU VRAM allocations (5–6 GB) compete directly with the OS and game for the same unified memory pool. A PC with 16 GB of RAM plus a discrete 8 GB graphics card effectively has more memory available than a 16 GB Mac.

- **16 GB Macs:** Playable at Low/Medium settings, but memory is the limit. See [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md).
- **24 GB+ Macs:** Comfortable headroom for Max settings at ~120 FPS on M4 Pro/M3 Pro.

---

## 3. Software Requirements

| Component | Required Version | Source / Install Command |
|-----------|------------------|--------------------------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **CrossOver** | **26.3** (licensed) | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest (Apple Silicon) | [brew.sh](https://brew.sh) — installs to `/opt/homebrew` |
| **Arknights: Endfield** | Licensed copy | Via the [Gryphline launcher](https://endfield.gryphline.com) |
| **GPTK4** *(optional, highly recommended)* | Game Porting Toolkit 4 | [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) |

### CrossOver Version Pinning

The swapped Wine modules must match CrossOver 26.3's Wine 11.0 ABI exactly. Do **not** use CrossOver 25, 27, or point releases unless you have verified module compatibility.

> The patched app is built as `/Applications/CrossOver_Endfield_Patch.app`. You keep the stock `CrossOver.app` intact and run the game from the patched copy only.

---

## 4. Build Dependencies (Manual Path Only)

If you are building the patched Wine from source rather than using the Patcher.app, you need the following:

| Dependency | Purpose | Install Command |
|------------|---------|-----------------|
| **bison** (≥ 3.0) | Parser generator for the build | `brew install bison` |
| **mingw-w64** | Windows cross-compilation toolchain | `brew install mingw-w64` |
| **meson** | Build system for some dependencies | `brew install meson` |
| **pkg-config** | Library compile/link flags | `brew install pkg-config` |
| **flex** | Lexical analyzer generator | Usually preinstalled |
| **git** | Source control | Usually preinstalled |
| **make** | Build execution | Usually preinstalled |

> [!IMPORTANT]
> Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or `configure` fails with "Your bison version is too old." Verify with `which bison` — it must **not** be `/usr/bin/bison`.

### What You Do NOT Need

- **cx-llvm / custom Clang:** Not required. Endfield is 64-bit only, so FineWine builds a 64-bit-only Wine with the standard toolchain.
- **win32on64:** Not required. This exists only to run 32-bit Windows code; Endfield is 64-bit only.
- **Apple's GPTK4:** Optional for DXMT (the recommended path). Required only if you want the D3DMetal 4 backend.

---

## 5. Version Compatibility Matrix

| Chip | macOS | CrossOver | Backend | Expected Result |
|------|-------|-----------|---------|-----------------|
| M4 Pro / M4 Max / M3 Pro | 27.0 / 26.5 | 26.3 | DXMT + `-force-d3d11` | ~120 FPS, Max settings |
| M4 / M3 (base) | 27.0 / 26.5 | 26.3 | DXMT + `-force-d3d11` | ~45–60 FPS, Medium/Low |
| M1 / M2 | 26.5+ | 26.3 | DXMT + `-force-d3d11` | ~45–60 FPS, Low |
| Any Intel | Any | Any | Any | **Not supported** |
| MacBook Air (any chip) | Any | Any | Any | **Not recommended** (thermal) |

---

## 6. Prerequisites Checklist

Run these commands in Terminal to verify your environment before starting:

### 1. Confirm Apple Silicon

```bash
uname -m

# Expected: arm64

```bash

If this returns `x86_64`, you are on an Intel Mac and FineWine will not work.

### 2. Confirm Rosetta 2 is installed

```bash
softwareupdate --install-rosetta --agree-to-license

# Or check status:

pgrep oahd  # Rosetta daemon should be running
```bash

### 3. Confirm CrossOver 26.3 is installed and licensed

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Expected: 26.3

```bash

Launch CrossOver once and complete any license activation before patching.

### 4. Confirm Xcode Command Line Tools

```bash
xcode-select -p

# Expected: /Library/Developer/CommandLineTools

```bash

If missing:

```bash
xcode-select --install
```bash

### 5. Confirm Homebrew is installed (Apple Silicon path)

```bash
/opt/homebrew/bin/brew --version
```bash

If missing, install from [brew.sh](https://brew.sh).

### 6. Check available disk space

```bash
df -h /

# Ensure at least 20 GB free (5 GB build tree + game + overhead)

```bash

### 7. Confirm you own a licensed copy of Endfield

You need a Gryphline account and the game installed or ready to install via the [Gryphline launcher](https://endfield.gryphline.com).

---

## 7. Disk Space & Build Time Estimates

| Item | Size / Time | Notes |
|------|-------------|-------|
| Source clone | ~150 MB | Git repository |
| Build tree | ~5 GB | Intermediate build artifacts |
| Patched CrossOver app | ~2–3 GB | Deployed copy in `/Applications` |
| Arknights: Endfield | ~30–50 GB | Via Gryphline launcher |
| **Total** | **~40–60 GB** | Depends on game assets |
| Build time (10-core M4) | ~10–20 min | `./scripts/build-wine.sh all` |
| Build time (fewer cores / CI) | 1.5–2.5 h | Cold build on 3-vCPU CI runner |

---

## 8. Optional but Highly Recommended: GPTK4

Apple's **Game Porting Toolkit 4 (GPTK4)** upgrades CrossOver's bundled D3DMetal 3.0 to D3DMetal 4, improving Metal shader compilation and resource management.

- **Not required** for DXMT (`-force-d3d11`) — DXMT has its own D3D11→Metal path and does not load GPTK4.
- **Recommended** if using the D3DMetal backend.
- **macOS 27-era software** — treat as optional/advanced on macOS 26.
- **Never bundled** by FineWine — you must download it yourself from Apple and accept the evaluation license.

```bash

# Example: apply GPTK4 to your patched CrossOver copy

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

See [graphics-performance.md](docs/graphics-performance.md#installing-gptk4-optional) for full instructions.

---

## 9. Verifying Your Setup (One-Liner Summary)

Copy and paste this block to check the most common failure points at once:

```bash
echo "=== Architecture ===" && uname -m
echo "=== macOS Version ===" && sw_vers -productVersion
echo "=== CrossOver Version ===" && defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
echo "=== Rosetta 2 ===" && pgrep oahd && echo "Rosetta daemon running" || echo "Rosetta NOT running"
echo "=== Xcode CLT ===" && xcode-select -p
echo "=== Homebrew ===" && /opt/homebrew/bin/brew --version
echo "=== Free Disk ===" && df -h / | awk 'NR==2{print $4" available"}'
```bash

---

## 10. Troubleshooting Requirements

| Problem | Likely Cause | Fix |
|---------|--------------|-----|
| `uname -m` returns `x86_64` | Intel Mac | FineWine does not support Intel. Use a different compatibility solution. |
| `softwareupdate` fails | Rosetta not available | Ensure you are on macOS 15+ and signed in with an Apple ID if required. |
| CrossOver version is not 26.3 | Wrong CrossOver installed | Download CrossOver 26.3 from CodeWeavers. Do not use betas unless documented. |
| `xcode-select -p` returns error | CLT not installed | Run `xcode-select --install`. |
| `brew: command not found` | Homebrew missing or not in PATH | Install from [brew.sh](https://brew.sh) or add `/opt/homebrew/bin` to PATH. |
| "CrossOver is damaged" after patching | Broken code signature | Re-seal with `scripts/swap-into-crossover.sh` (see [installation.md](installation.md#2-deploy-into-crossover-scripted-recommended)). |
| Build fails on `bison` | System bison too old | Ensure `brew install bison` and that `/opt/homebrew/bin` precedes `/usr/bin` in PATH. |

---

## 11. Related Documentation

| Document | Relevance |
|----------|-----------|
| [README](../README.md) | Project overview, quick start, and license |
| [installation.md](installation.md) | Full build, deploy, bottle, and launch instructions |
| [graphics-performance.md](docs/graphics-performance.md) | Backend selection, GPTK4 installation, and performance tuning |
| [troubleshooting.md](docs/troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) | Memory-constrained Mac guidance |
| [technical.md](docs/technical.md) | Architecture deep dive |
| [scripts/README.md](../scripts/README.md) | Build, swap, bottle, and launch script reference |

---

## 12. Next Steps

Once all requirements above are satisfied, proceed to:

1. **[Build the patched Wine](installation.md#1-build-the-patched-wine)** — `./scripts/build-wine.sh all`
2. **[Deploy into CrossOver](installation.md#2-deploy-into-crossover-scripted-recommended)** — `./scripts/swap-into-crossover.sh`
3. **[Create the bottle and install the game](installation.md#4-create-the-bottle-and-install-the-game)** — `./scripts/create-bottle.sh`
4. **[Run the game](installation.md#5-run-the-game)** — via the
