# Requirements

The **Getting Started** section of the Endfield_FineWine wiki outlines everything you need to successfully run **Arknights: Endfield** on an Apple Silicon Mac using a custom‑patched CrossOver Wine. This page details the hardware, operating‑system, software, and resource requirements, plus practical steps to verify you have everything before attempting the build and deployment.

---

## Hardware Specs & Real‑World Performance

> **Tested Machine:** Apple **M4 Pro** (12‑core CPU: 8P + 4E), **24 GB** unified memory, macOS **27.0**, CrossOver **26.3**.  
> **Typical FPS:** ~60 FPS on **Medium** settings at 100 % render scale.  
> **CPU‑bound:** Performance is driven by CPU single‑core strength and RAM bandwidth, not the GPU.  

| Mac Tier | Recommended Settings | Expected FPS |
|----------|----------------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Medium, 100 % render scale | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Low / Very Low | 30–45 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** – no active cooling | — |

> **⚠️ MacBook Air is OFF‑LIMITS** – sustained CPU translation without active cooling leads to severe thermal throttling, frequent stalls, and potential hardware damage. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

For detailed performance numbers on 16 GB machines, see **[14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)**.

---

## macOS Requirements

| Requirement | Details |
|-------------|---------|
| **CPU Architecture** | Apple Silicon (M‑series). Intel Macs are **not supported**. |
| **macOS Version** | **15 (Sequoia) or newer** – tested on macOS 27.0 and macOS 26.5. |
| **Rosetta 2** | Required because the patched Wine is built for **x86_64** and runs under Rosetta 2. Install with: <br>`softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver Version** | **26.3** (licensed). Earlier or later versions may not match the Wine ABI used by the patched modules. |
| **Game** | A **licensed copy** of **Arknights: Endfield**. You must provide your own copy; the repository does **not** contain or redistribute the game. |
| **Disk Space** | ~5 GB for the build tree. |
| **Build Time** | ~20–60 minutes on a 10‑core M4; longer on machines with fewer cores (1.5–2.5 h on a 3‑vCPU CI runner). |

---

## Dependencies

CrossOver’s patched Wine requires a specific set of system tools and libraries. Below is a concise checklist with installation commands where applicable.

| Dependency | Minimum Version / Note | Installation Command |
|------------|-----------------------|----------------------|
| **macOS** | Apple Silicon (M‑series) | – |
| **CrossOver** | **26.3** (licensed) – obtain from <https://www.codeweavers.com/crossover> | – |
| **Rosetta 2** | Required for x86_64 Wine | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Latest available | `xcode-select --install` |
| **Homebrew** | Apple Silicon, `/opt/homebrew` | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **bison** | ≥ 3.0 (macOS ships 2.3) | `brew install bison` |
| **mingw‑w64** | – | `brew install mingw-w64` |
| **meson** | – | `brew install meson` |
| **pkg-config** | – | `brew install pkg-config` |
| **freetype** | – | `brew install freetype` |
| **gnutls** | – | `brew install gnutls` |
| **molten‑vk** | – | `brew install molten-vk` |
| **sdl2** | – | `brew install sdl2` |
| **gphoto2** | – | `brew install gphoto2` |
| **gst-plugins-base** | – | `brew install gst-plugins-base` |
| **krb5** | – | `brew install krb5` |
| **sane-backends** | – | `brew install sane-backends` |
| **Optional – GPTK 4** | Apple Game Porting Toolkit 4 (requires macOS 27) | Download from <https://developer.apple.com/games/game-porting-toolkit/> (sign‑in required) |

> **Tip:** Verify your `bison` version after installation: `bison --version`. If it reports 2.3 (the macOS default), ensure the Homebrew `bison` binary is first on your `$PATH` (`which bison` should point to `/opt/homebrew/bin/bison`).

---

## Disk Space & Time

- **Build Tree:** ~5 GB (includes source, intermediate files, and the patched Wine).  
- **Build Duration:**  
  - **10‑core M4:** ~20–60 minutes (depends on core count and system load).  
  - **3‑vCPU CI runner:** 1.5–2.5 hours (cold start).  

> **Performance Note:** The build is **CPU‑bound**, not GPU‑bound. Ensure your machine is not throttling and that background processes are minimized during the build.

---

## Quick Verification Steps

Run the following commands to confirm you meet the core requirements before starting the build:

```bash

# 1. Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license
softwareupdate --list | grep rosetta

# 2. Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# 3. Confirm you have the required Homebrew packages

brew list --formula | grep -E 'bison|mingw-w64|meson|pkg-config|freetype|gnutls|molten-vk|sdl2|gphoto2|gst-plugins-base|krb5|sane-backends'

# 4. Verify you are on an Apple Silicon Mac

uname -m   # should output arm64
sysctl -n machdep.cpu.brand_string   # should show M‑series (e.g., Apple M4)
```text

If any of the above checks fail, address the missing piece before proceeding.

---

## Related Documentation

- **Installation & deployment** – full step‑by‑step guide: **[docs/installation.md](docs/installation.md)**  
- **Troubleshooting** – common failures and fixes: **[troubleshooting.md](troubleshooting.md)**  
- **Performance tuning** – especially for 16 GB machines: **[14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)**  
- **Graphics & backend options** – D3DMetal, DXMT, DXVK, GPTK4: **[06‑graphics-and-gptk.md](06-graphics-and-gptk.md)**  

---

### ✅ You’re ready!

Once you have verified all the requirements above, you can move on to the **Quick Start** steps (cloning, building, swapping, and launching) as outlined in **[docs/installation.md](docs/installation.md)**. Good luck, and enjoy a near‑native Arknights: Endfield experience on your Apple Silicon Mac!
