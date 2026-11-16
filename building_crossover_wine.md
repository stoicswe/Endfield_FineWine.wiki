# Building CrossOver Wine from Source

> **Engineering Reference** — how Endfield_FineWine builds its patched Wine from CrossOver's published source, what the build produces, and how to reproduce or debug it.
>
> **Audience:** contributors, CI maintainers, and anyone auditing the patch set. If you only want to *use* the patched app, see [Installation & setup](../installation.md) instead — the [FineWine Patcher.app](../../patcher-app/README.md) does all of this for you.

---

## 1. Why build Wine at all?

CrossOver ships a **stock** Wine that cannot run Arknights: Endfield. Three independent layers block it:

1. **VMProtect / TenProtect ("tpshell")** in `EndfieldBase.dll` — needs two Rosetta 2 signal-handling fixes.
2. **ACE (Anti-Cheat Expert)** — needs `ntoskrnl.exe` backports, a `KiUser*Dispatcher` int3 spoof, and QPC-based `NtDelayExecution`.
3. **The late-2026 `ACE-CORE*.sys` driver** — needs a `DriverInit` return-address fix, an `lsass.exe` stub, and MDL/section-view implementations.

None of these can be delivered by dropping a DLL into a bottle. They live in Wine's own modules, so the only route is to **build a patched Wine** and swap the affected modules into a copy of `CrossOver.app`. The full architectural story is in [Technical Architecture](../technical.md) and [13 — The working solution](../project-information/13-working-solution.md).

> **What this build is *not*:** it is not a full replacement for CrossOver. It is a **minimal 64-bit-only Wine** whose only job is to produce the handful of patched modules that get swapped in. Everything else (graphics, audio, fonts, TLS, window management) stays as CodeWeavers shipped it.

---

## 2. Design decisions that shape the build

| Decision | Why |
|---|---|
| **64-bit only** (`--enable-win64`) | Endfield is 64-bit only (`Endfield.exe` loads at `0x140000000`). No 32-bit guest code ever runs. |
| **No `win32on64`, no `cx-llvm`** | `win32on64` exists only to run 32-bit guest code, and it requires CodeWeavers' patched Clang/LLVM — which is no longer distributed (`gcenx/wine/cx-llvm` was removed; see [04 — Building CrossOver's Wine](../project-information/04-building-crossover-wine.md)). A 64-bit-only build uses the **standard toolchain**. |
| **Built under `arch -x86_64`** | The patched Wine must be **x86_64** so it runs under Rosetta 2. This is also what makes the `#ifdef __x86_64__` int3 hack compile in. |
| **Minimal build** (no fonts, TLS, graphics libs) | We swap only a few modules into CrossOver, which already provides everything else. A minimal build is faster and has fewer moving parts. |
| **Surgical module swap** | Replacing the whole CrossOver app would break its proprietary components, custom Clang builds, and graphics runtimes. See [§7](#7-what-the-build-produces). |

---

## 3. Prerequisites

| Requirement | Notes |
|---|---|
| **Apple Silicon Mac** | Intel is not supported. |
| **macOS 15 (Sequoia) or newer** | Tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) — Apple Silicon prefix `/opt/homebrew` |
| **CrossOver 26.3** (licensed) | The swapped modules must match the build's Wine 11.0 ABI. Get it from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Disk** | ~5 GB for the build tree |
| **Time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

### Toolchain dependencies

The build script installs these via Homebrew:

```bash
brew install bison mingw-w64 meson pkg-config
```python

> [!IMPORTANT]
> **`bison` must be ≥ 3.0 and ahead of macOS's system `bison` (2.3) on `PATH`.** If it isn't, `configure` fails with *"Your bison version is too old"* — often *after* a multi-hour build. Verify with `which bison` (it must **not** be `/usr/bin/bison`).

`pkg-config`, `git`, `make`, and `flex` are normally already present.

---

## 4. Quick start (scripted)

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all
```python

The script renders a **live terminal dashboard** (step checklist, progress bars, a scrolling tail of each step's log). Full logs land in `build/<step>.log`. Piped output and CI get the plain log instead; set `NO_UI=1` to force it.

### Running the steps individually

Useful when something needs attention:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply the full patch series
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

Each step is idempotent — re-running `apply` after a failed `configure` is safe.

---

## 5. Step-by-step: what each stage does

### 5.1 `deps` — install the toolchain

Installs the Homebrew formulae listed in [§3](#toolchain-dependencies) and verifies `bison` is the Homebrew copy, not the system one.

### 5.2 `fetch` — download CrossOver's Wine source

Downloads the **CrossOver 26.3.0** source tarball:

```html
https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz
```html

(~142 MB). The tarball's `sources/` directory contains `wine/` plus a handful of other components; only `wine/` is used. The extracted tree is `git init`-ed so the patch series can be applied with `git apply` and inspected with `git diff`.

> [!NOTE]
> The CrossOver source page (`codeweavers.com/crossover/source`) returns HTTP 403 to automated fetchers. The tarball URL above works directly. If CodeWeavers publishes a newer 26.3.x point release, the URL pattern is `crossover-sources-<VERSION>.tar.gz`.

### 5.3 `apply` — apply the patch series

Applies every patch in `patches/x64/` in order. The series is organised by stage:

| Directory | What it contains |
|---|---|
| `patches/x64/stage1-macos/` | The two Rosetta 2 signal fixes (`0F 1F` NOP skip, `mov cr3` privileged-instruction classification), the `winemac` alpha patch for the launcher's black margin, and the swapchain-recreation fix. |
| `patches/x64/stage2-dwproton/` | The dw-proton port: `ntoskrnl.exe` backports, the `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC timing. |
| `patches/x64/stage2-dwproton/ace-core/` | The late-2026 `ACE-CORE*.sys` fixes: `DriverInit` return-address kernel bits, `lsass.exe` stub, MDL/section-view implementations, `ObRegisterCallbacks`, notify routines. |

The exact count grows as new ACE builds are handled — see [patches/README.md](../../patches/README.md) for the authoritative inventory and licensing notes. The series is verified to apply cleanly on a fresh CrossOver 26.3 tree.

> [!WARNING]
> **Patches are LGPL-2.1-or-later** (they modify Wine) and cannot be relicensed. The `stage2-dwproton/` patches originate from the [dw-proton (Dawn Winery)](https://dawn.wine/) project and retain their upstream authors' rights. See [patches/README.md](../../patches/README.md).

### 5.4 `configure` — 64-bit-only, under Rosetta

```bash
arch -x86_64 ./configure \
  --enable-win64 \
  --with-vulkan \
  --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --without-quicktime --without-x
```json

Key points:

- **`arch -x86_64`** forces the whole build to target x86_64, so the resulting binaries run under Rosetta 2.
- **`--enable-win64`** builds the 64-bit tree only. No `--enable-win32on64`, no `--enable-archs`.
- **`--without-*`** strips optional backends we don't need (audio, DBus, USB, X11, …). CrossOver provides these at runtime.
- **`--with-vulkan`** is kept because the minimal build needs `SONAME_LIBVULKAN` resolved; a small patch (`dlls/win32u/vulkan.c`) adds a fallback so the build compiles even without a system Vulkan loader.

> [!TIP]
> If `configure` complains about a missing `wine/include/distversion.h`, create it by hand. The exact macro body is not captured here — check the build log for the expected symbols.

### 5.5 `build` — compile

```bash
make -j$(sysctl -n hw.ncpu)
```bash

The build is intentionally minimal. Expect ~10 minutes on a 10-core M4. The CI runner (3 vCPUs) takes 1.5–2.5 hours cold.

---

## 6. The patch series in detail

The patches fall into three groups. Each is documented in depth elsewhere; this section is the map.

### 6.1 Stage 1 — Rosetta 2 signal fixes

Both live in `dlls/ntdll/unix/signal_x86_64.c` and fix how Rosetta 2 delivers CPU faults for x86_64 instructions:

| Fix | Problem | Solution |
|---|---|---|
| **`0F 1F` NOP skip** | VMProtect emits multi-byte `0F 1F` NOPs by the hundred-thousand. Rosetta raises an illegal-instruction fault on some forms, triggering Wine's SEH handler and an infinite "collided unwind" loop. | Decode the NOP's length (mod/rm, SIB, displacement) and advance `RIP` past it. A `0F 1F /0` NOP has zero side effects, so skipping is semantically exact. |
| **`mov cr3` privileged-instruction classification** | ACE's driver reads `CR3` as an anti-VM probe. On real hardware this is a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it arrives as an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`, and ACE aborts with "driver error 13". | Call Wine's `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` on the Rosetta path. |

Both are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference). Details: [12 — Stage 1 protector fault](../project-information/12-stage1-protector-fault.md).

### 6.2 Stage 2 — dw-proton port

| Patch | File | Purpose |
|---|---|---|
| `ntoskrnl.exe` backports (17 functions) | `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | Implement/stub the kernel exports ACE's driver calls: guarded mutexes, process/session metadata, token references, bug-check callbacks, memory/thread tracking. |
| `KiUser*Dispatcher` int3 spoof | `dlls/kernel32/module.c` | Return a naked `int3` stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` when the process is `Endfield.exe` (or `EM-Win64-Shipping.exe`). Defeats tpshell's dispatcher probe. |
| `NtDelayExecution` via QPC | `dlls/ntdll/unix/sync.c` | Replace relative waits with high-resolution QueryPerformanceCounter spin loops. ACE is timing-sensitive. |

Full inventory
