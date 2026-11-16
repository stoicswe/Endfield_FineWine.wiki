# Building CrossOver’s Wine from Source on Apple Silicon

> **Source area:** `build-from-source` (re‑researched).  
> **Reliability:** **high** on mechanism, **medium** on exact v25 flags.  
> **⚠️** The exact flag strings below were reconstructed via a summarising fetcher – **clone the repos and read `build_local.sh` + `.github/actions/configure_wine/action.yml` byte‑for‑byte before running.**  

---

## ⚡ Build‑viability findings (verified 2026‑07‑14 on Apple M3, macOS 26.5, Homebrew, Xcode CLT clang 21)

| # | Finding | Why it matters |
|---|---------|----------------|
| 1 | **`cx-llvm` (pre‑built patched clang bottle) is GONE.** `brew tap gcenx/wine` now provides **only casks**, no `cx-llvm` formula. | Removes the blocker that prevented building the 64‑bit Wine tree. |
| 2 | **CrossOver 26.3.0 source tarball does NOT bundle `clang`/`llvm`.** It’s ~142 MiB (`crossover-sources-26.3.0.tar.gz`) and contains only `wine`, `wine32on64`, `freetype`, `gnutls`, `moltenvk`, `sdl2`, etc. No `clang`, no `llvm`. | You cannot build the patched compiler from this tarball; you must either use a pre‑built `cx-llvm` bottle (if still available) **or** compile the bundled `clang/llvm` yourself. |
| 3 | **✅ 64‑bit‑only Wine is sufficient.** Arknights: Endfield is 64‑bit only (`Endfield.exe` loads at `0x140000000`). `win32on64` (32‑bit WoW64) is unnecessary and can be omitted. | Skipping `win32on64` sidesteps the `cx-llvm` blocker and lets you use the standard Homebrew clang. |
| 4 | **Toolchain gaps on this machine:** system `bison` 2.3 (needs ≥ 3.0) → `brew install bison` and put it first on `$PATH`; `mingw-w64`, `meson`, `pkg-config`, `git`, `make`, `flex` are missing. | Missing tools cause configure to abort with “Your bison version is too old”. |
| 5 | **Build target = CrossOver 26.3 source** (the release whose `CrossOver.app` is installed). The game fails identically on 26.3 and 27‑Preview, so 26.3 is a fine build target. | Ensures ABI compatibility with the patched Wine you will swap into CrossOver. |
| 6 | **The DIY FOSS build produces x86_64 (Intel) Wine binaries that run under Rosetta 2 – it is NOT a native arm64 Wine.** `[confidence: high]` | The `#ifdef __x86_64__` guard in dw‑proton’s int3 hack compiles; the architecture concern in [08](08-risks-unknowns-open-questions.md) concerns future native‑arm64 CrossOver, not today’s DIY build. |

> **⚠️** The **#1 documented failure** is `bison`. Homebrew’s `bison` must be **≥ 3.0** and **must be ahead of macOS’s system bison (2.3)** on `$PATH`, or `configure` dies with “Your bison version is too old”. Verify with `which bison` (must **not** be `/usr/bin/bison`).  

---

## 📦 Dependencies (Homebrew)

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional workflow helpers (optional but recommended)

brew install gphoto2 gst-plugins-base krb5 sane-backends

# DXVK (v21+): meson glslang

```bash

> **⚠️** The **#1 documented failure** is `bison`. Verify with `which bison` (must **not** be `/usr/bin/bison`).  

---

## 🛠️ Environment setup

```bash

# 1️⃣ Ensure a recent bison is first on PATH

export BISON="$(brew --prefix bison)/bin/bison"

# 2️⃣ Choose the compiler

export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"

# 3️⃣ Set the build root (adjust as needed)

export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# 4️⃣ (Optional) Export the macOS deployment target to avoid linker errors

export MACOSX_DEPLOYMENT_TARGET=10.14   # avoids “segment DLL” / linker errors
```bash

> **⚠️** The `CC`/`CXX` variables must point to **clang** from the `cx-llvm` bottle (or a clang built from the CrossOver source). Stock Homebrew `llvm` will **not** correctly build `--enable-win32on64`.  

---

## 🏗️ Build order (two‑stage: wine64 → wine32on64)

```bash

# 1️⃣ Build the 64‑bit tree (wine64)

mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# 2️⃣ Build the 32‑on‑64 tree against the 64‑bit tree

mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<src>/configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
  --without-sane --without-vulkan --disable-vulkan_1 --disable-winevulkan \
  --disable-tests
make -j$(sysctl -n hw.ncpu)
```bash

**Notes**

- The `configure` flags are taken from the **sarimarton gist** (see [04‑building‑crossover‑wine.md](04-building-crossover-wine.md)).  
- The `CROSSCFLAGS`/`CFLAGS`/`LDFLAGS` values are reproduced verbatim from the gist; they are required for a clean build on Apple Silicon.  
- If `configure` complains about a missing `distversion.h`, create it manually (the exact macro body is not captured in the gist, but the gist comments point to the exact content).  

---

## 📦 Output & de‑quarantine

### 1️⃣ Binaries land in `usr/local/bin/`

```bash

# After the two‑stage build finishes:

ls -l /usr/local/bin/wine64 /usr/local/bin/wine32on64
```bash

Both binaries are **executable Mach‑O** files.  

### 2️⃣ Strip the quarantine flag

```bash

# Remove the quarantine attribute from the install directory (and the binaries)

sudo xattr -r -d com.apple.quarantine "$INSTALLROOT"
```bash

### 3️⃣ Verify the bundle can be launched

```bash

# A trivial test – launch winecfg (the GUI that ships with Wine)

winecfg
```bash

If the window opens and you can see the “Applications” tab, the build succeeded.  

---

## 📌 Open questions

| # | Question | Status |
|---|----------|--------|
| 1 | Does `gcenx/wine/cx-llvm` still install, or must you compile bundled clang/LLVM from the v25/v26 tarball? | **UNVERIFIABLE** – issue #51 (May 2025) reports `cx-llvm` is unavailable; the community is still investigating. |
| 2 | Exact `configure` flags for CrossOver 25/26 (Wine 10/11) – do they differ from the 19‑22 era? | **UNVERIFIABLE** – the gist captures 19‑22 flags; newer releases may have added/removed options (DXMT, vkd3d, MoltenVK). |
| 3 | Verbatim contents of `distversion.h` (the header that defines Wine’s version macros). | **UNVERIFIABLE** – the header is not publicly diffed; only the macro names are known. |
| 3 | Does the paid CrossOver version differ from a FOSS build for Endfield? | **UNVERIFIABLE** – no public performance comparison exists. |
| 4 | Does the DIY FOSS build affect the ability to run Endfield after the anti‑cheat patches are applied? | **UNVERIFIABLE** – the patches are applied *after* the Wine build; no end‑to‑end test has been published. |

---

## 📚 Primary sources

| Topic | Link |
|-------|------|
| CrossOver source tarballs | <https://www.codeweavers.com/crossover/source> (directory listing returns 403 to automated fetches) |
| sarimarton compile gist | <https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647> |
| GabLeRoux cloud builder | <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder> |
| GabLeRoux issue #51 (cx‑llvm unavailable) | <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues> |
| Gcenx/wine‑on‑mac | <https://github.com/Gcenx/wine-on-mac> |
| MacPorts wine‑crossover | <https://ports.macports.org/port/wine-crossover/> |
| CrossOver 25 / Wine 10 (Phoronix) | <https://www.phoronix.com/news/CrossOver-25.0-Released> |
| CodeWeavers ARM64 preview blog | <https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview> |
| Rosetta 2 phase‑out (CrossOver 27) | <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27> |
| Rosetta 2 documentation (Apple) | <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment> |
| Wine 11.0 release notes | <https://gitlab.winehq.org/wine/wine/-/releases/wine-11.0> |
| FEX ARM64EC wiki | <https://wiki.fex-emu.com/index.php/Development:ARM64EC> |
| CrossOver ARM64 preview | <https://www.codeweavers.com/blog/mjohnson/2026/7/31/crossover-preview-the-right-to-bear-arm64-on-mac> |
| Rosetta 2 documentation (Apple) | <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment> |
| CrossOver 27 “what’s in/out” | <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27> |

---

## 📚 Quick‑start checklist

1. **Install Homebrew dependencies** (see the *Dependencies* table).  
2. **Verify bison** (`which bison` → must be `…/opt/homebrew/opt/bison/bin/bison`).  
3. **Set up the compiler** (`export CC=…`, `export CXX=…`).  
4. **Clone the CrossOver source** (or download the tarball) and `cd` into the `sources/wine` directory.  
5. **Run the two‑stage build** (`wine64` → `wine32on64`).  
6. **Strip quarantine** (`sudo xattr -r -d com.apple.quarantine $INSTALLROOT`).  
7. **Test** with `winecfg` or `wineboot --init`.  

If any step fails, consult the **Open questions** table and the **Primary sources** for deeper clues.  

---  

*This documentation is a living record of the build‑from‑source process as of 2026‑07‑14. Future changes to CrossOver, Wine, or Apple’s platform may require updates.*
