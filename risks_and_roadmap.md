# Risks & Roadmap

> **Project History Section** — This document consolidates the risk register, implementation roadmap, and decision framework for the Endfield_FineWine project. It serves as the authoritative reference for project governance, milestone tracking, and go/no-go criteria.

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Risk Register](#risk-register)
- [Implementation Roadmap](#implementation-roadmap)
- [Decision Framework (Go/No-Go Criteria)](#decision-framework-gono-go-criteria)
- [Current Status & Progress](#current-status--progress)
- [Contradictions & Open Questions](#contradictions--open-questions)
- [Related Documentation](#related-documentation)

---

## Executive Summary

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project addresses three blocking layers:

1. **VMProtect/TenProtect ("tpshell") protector** — `EndfieldBase.dll`
2. **ACE (Anti-Cheat Expert) anti-cheat** — `ACE-BASE.sys` kernel driver + user-mode components
3. **Graphics translation pipeline** — Unity IL2CPP rendering via D3DMetal/DXMT

The Linux **dw-proton** project solved this for Proton/Wine on Linux with four Wine patches. Porting to macOS CrossOver introduces additional complexity: Rosetta 2 translation, `win32on64` architecture, code-signing constraints, and Apple Silicon timing characteristics.

> **Status (2026-10-15): ✅ WORKING** — The game launches, passes ACE, renders through D3DMetal/DXMT, and is playable. The ACE-CORE regression (Oct 2026) has been resolved via downstream fixes ported from `mary-ext/crossover-wine-endfield`.

---

## Risk Register

Risks are ranked by **likelihood × impact** (most likely to kill the project first). Each risk includes mitigation status and the milestone that resolves it.

| # | Risk | Likelihood | Impact | Status | Resolving Milestone |
|---|------|------------|--------|--------|---------------------|
| **1** | **ACE runs a macOS check no user-space Wine patch can satisfy** (kernel telemetry, Rosetta fingerprinting, categorical force-quit) | High | Critical | **DOWNGRADED** by Milestone 1 evidence | M1 (capture real failure) |
| **2** | **Linux fixes don't port to CrossOver's Wine** (rebase conflicts, `win32on64` fork divergence, arm64 transition) | High | Critical | **MITIGATED** — DIY x86_64 build satisfies `#ifdef __x86_64__` | M4 (pipeline proof) |
| **3** | **Build toolchain unavailable** (`cx-llvm` bottle gone, LLVM sources trimmed from tarballs) | Medium | Critical | **RESOLVED** — 64-bit-only build uses stock toolchain | M4 (pipeline proof) |
| **4** | **Rosetta 2 timing/sync mismatch** (QPC busy-wait + MSync validated only on Linux x86_64) | Medium | High | **OPEN** — needs play-session validation | M7 (timing tuning) |
| **5** | **macOS code-signing/hardened runtime blocks swapped binaries** | Medium | High | **RESOLVED** — outer-bundle re-seal recipe verified | M4 (pipeline proof) |
| **6** | **Graphics unplayable** (D3DMetal DX12 CPU overhead, Vulkan MoltenVK issues) | Low | Medium | **DEFERRED** — downstream of launch | M7 (graphics tuning) |

### Risk 1 Detail: ACE Categorical Force-Quit (Downgraded)

**Original concern:** CodeWeavers observed ACE force-quitting Endfield on CrossOver 25.1.1 after one launcher frame (~1 ms). This suggested a kernel-level anti-cheat wall.

**Milestone 1 evidence (2026-07-14):** The actual failure on stock CrossOver 26.3/27-Preview is **not** a categorical force-quit. It is an **exception-dispatch loop in `EndfieldBase.dll`** (VMProtect/TenProtect):
- Repeated `EXCEPTION_ACCESS_VIOLATION (c0000005)` at constant address `0x6CD268`
- Protector's SEH handler re-enters itself → `detected collided unwind` ×273
- `virtual_setup_exception stack overflow` → thread death → process relaunch
- **No ACE module loads**, **no `ntoskrnl` unimplemented-function abort**

This is a **user-space-fixable class** on the dw-proton path. Risk 1 is downgraded but not eliminated — the faithful launcher path and later ACE stages remain untested until stage 1 clears.

### Risk 2 Detail: Architecture Portability

The dw-proton int3 hack is guarded by `#ifdef __x86_64__` — it **only compiles into an x86_64 Wine build**.

| Configuration | int3 Hack | Status |
|---------------|-----------|--------|
| **DIY x86_64 CrossOver Wine (Rosetta 2)** | ✅ Compiles | **Current path** |
| Native arm64 CrossOver (future) | ❌ Compiles out | Would need ARM equivalent (`brk #0`) |
| CrossOver 27 (64-bit bottles only, no Intel Macs) | ❓ Unknown | Platform trend undermines compile path long-term |

**Mitigation:** Pin to x86_64 CrossOver base for now. The DIY FOSS build produces exactly the required x86_64-under-Rosetta configuration.

### Risk 3 Detail: Build Toolchain (Resolved)

- `gcenx/wine/cx-llvm` Homebrew bottle **unavailable** (GabLeRoux issue #51, May 2025)
- CrossOver 26.3 source tarball **does not bundle clang/LLVM** (~142 MB, no `clang`/`llvm` in `sources/`)
- **Resolution:** Endfield is **64-bit only** → `win32on64` **not needed** → standard toolchain (Apple/Homebrew clang + `mingw-w64`) suffices. This sidesteps the `cx-llvm` blocker entirely.

### Risk 5 Detail: Code-Signing (Resolved)

**Verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4):**

```bash

# Staging copy must NEVER be launched before verification

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # MUST pass before first launch
```text

**Key findings:**
- Stripping signature **fails** once `com.apple.provenance` xattr exists (macOS SIGKILLs all binaries, exit 137)
- Re-sealing **outer bundle only** preserves CodeWeavers' nested signatures and entitlements
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation` → load ad-hoc-signed `ntdll.so`
- GPTK's `D3DMetal.framework`/`libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`

---

## Implementation Roadmap

> **Milestones 0–1 are COMPLETE.** The roadmap below reflects the two-stage structure discovered during implementation.

```mermaid
flowchart TD
    M0[M0: Environment Inventory] --> M1[M1: Capture Real Failure ⭐]
    M1 -->|Kill gate: categorical force-quit| STOP[STOP PROJECT]
    M1 -->|Fixable protector loop| M4[M4: Pipeline Proof]
    M4 --> M6[M6: Port Patches ⭐]
    M6 --> M7[M7: Graphics + Timing Tuning]
    M7 --> DONE[✅ Playable]
    
    M2[M2: Free Spoofs] -.->|Narrows: env vs kernel| M1
    M3[M3: Linux Bisect] -.->|Produces: minimal patch set| M6
    M5[M5: Graphics Payload] -.->|Deferrable| M7
```bash

### Milestone 0 — Environment Inventory ✅ DONE (30 min)

Establish exact baseline before touching anything.

```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Wine binary architecture (decides int3 hack relevance)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64 2>/dev/null

# macOS + hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```html

**Recorded (2026-07-14):**
- Hardware: Apple M3, macOS 26.5.2 (arm64)
- CrossOver: 26.3.0 (release) + 27.0 Preview (`cxpreview-20260702-rc1`)
- Wine arch: **x86_64** (`wineserver` = Mach-O x86_64) → runs under **Rosetta 2** ✅
- Bottle: `Arknights Endfield`; `ProductName` spoofed to `Windows 11 Pro`

---

### Milestone 1 — Capture REAL Failure Signature ⭐ ✅ DONE

**Result:** [10-milestone-1-results.md](project-information/10-milestone-1-results.md) — The failure is a **protector (VMProtect/TenProtect) exception-dispatch loop**, not a kernel wall.

**Procedure (use `scripts/01-capture-failure.sh`):**

```bash

# Full log via CrossOver's CX_LOG mechanism

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children --cx-app "$TARGET"

# Lightweight: only requested channels on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```javascript

**Critical:** CrossOver's `bin/wine` is a Perl wrapper that **overwrites exported `WINEDEBUG`** — always use `--debugmsg` or `CX_LOG`.

**Decision Matrix:**

| Observed Signature | Interpretation | Action |
|--------------------|----------------|--------|
| `unimplemented function ntoskrnl.exe.<X>, aborting` | Fixable missing export | Proceed to M6; `<X>` names load-bearing patch |
| `unimplemented function msimg32.dll.AlphaBlend` | Co-occurring regression (GE-Proton #433) | Note; may be separate |
| ACE force-quits with **no** unimplemented abort | **Categorical kernel wall** | **KILL SIGNAL** — stop project |

**Follow-up (M1b):** Run faithful launcher path (`GRYPHLINK/Launcher.exe` → click Launch). Confirmed: identical `EndfieldBase.dll` loop, 4 retries, 1092 `c0000005`, 261k log lines. Launcher itself runs fine (full QtWebEngine/CEF stack).

---

### Milestone 2 — Free User-Space Spoofs (Deferred)

Isolate "environment detection" from "kernel-API surface" for free. **Lower value now** — bottle already spoofed to Windows 11, no Linux box for comparison.

```bash

# Set Windows version (already done via winecfg → Windows 11 Pro)

# Hide Wine exports

"$CXBIN/wine" reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# Or per-app:

"$CXBIN/wine" reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```bash

**Decision:** ACE gets further → blocker is environment detection. Aborts identically → blocker is kernel-API surface (need dw-proton patches).

---

### Milestone 3 — Linux Baseline + Patch Bisect (Deferred)

Prove fix on known-working platform, find **minimal load-bearing patch subset**. Requires x86_64 Linux box.

1. Install Endfield under prebuilt **dw-proton** (ProtonPlus/Heroic/Lutris). Confirm launch.
2. Bisect the 4 patches in commit `b816be489`:
  - Toggle int3 hack off (rename process, unset `PROTON_ENABLE_INT3_HACK`)
  - Remove em-backports subsets; identify reached `ntoskrnl` functions
  - Remove `NtDelayExecution` QPC patch; test timing

**Output:** Minimal patch set for M6.

---

### Milestone 4 — Toolchain + Swap + Sign Pipeline Proof ⭐ (First Build, No Patch Risk)

Validate entire build → swap → sign → load pipeline with **unmodified** Wine.

```bash

# 1. Obtain CrossOver winecx source matching installed Wine base version (M0)

# 2. Build 64-bit-only Wine (no win32on64 needed)

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j

# 3. Swap into CrossOver copy (scripted)

./scripts/swap-into-crossover.sh   # Creates /Applications/CrossOver_Endfield_Patch.app

# 4. Verify trivial app runs

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine notepad
```python

**Decision:** Trivial app runs → pipeline works. Fails to load/sign → resolve risks #3/#5 before patching.

---

### Milestone 5 — Graphics Payload Integration (Deferrable)

If Endfield needs GPTK4/D3DMetal 4 specifically ([graphics-performance.md](graphics-performance.md)), stage `/lib64/apple_gpt` payload swap CXPatcher-style. Usually deferrable until after launch.

```bash

# Scripted (recommended)

GPTK_DIR="/Volumes/<mounted GPTK>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or via FineWine Patcher.app → optional "GPTK4 / D3DMetal" step

```html

---

### Milestone 6 — Port Minimal Patch Subset ⭐ (First Real Integration)

Apply minimal load-bearing subset from M3 onto CrossOver Wine tree from M4.

**Patch families to port:**

| Family | Files | Purpose | Architecture Guard |
|--------|-------|---------|-------------------|
| **int3 hack** | `dlls/kernel32/module.c` | Spoof `KiUserApcDispatcher`/`KiUserCallbackDispatcher` GetProcAddress | `#ifdef __x86_64__` |
| **em-backports** | `dlls
