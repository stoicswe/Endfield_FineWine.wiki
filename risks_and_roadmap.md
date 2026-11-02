# Risks & Roadmap

> **Project History — Endfield_FineWine**
> Last updated: 2026-10-15

This page consolidates the **risk register** and the **implementation roadmap** for the Endfield_FineWine project. It exists to show where the project has been de-risked, where the remaining hazards lie, and what the next steps are. Many of the original risks were resolved during the research and implementation phases — those are marked as such below.

---

## 1. The Risk Register

Risks are ranked by how likely they were to kill the project first. Each one carries its current status.

### Risk 1 — ACE runs a macOS check no user-space Wine patch can satisfy

**Status: ⚠️ DOWNGRADED (not eliminated)**

This was the existential risk: that Tencent's ACE anti-cheat would detect the macOS/Rosetta environment and force-quit the game categorically, with no user-space fix possible.

**What happened:** Milestone 1 captured the real failure signature on stock CrossOver (M3, macOS 26.5). The actual blocker was **not** a categorical ACE force-quit and **not** a missing-function abort. It was an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper layer** — repeated execute-faults (`c0000005`) at a constant address (`0x6CD268`) → collided unwind → stack overflow — occurring *before* ACE even loaded. This is a **user-space-fixable class** of problem, squarely on the dw-proton path.

**Resolution:** The root cause was identified as a Rosetta 2 bug: Apple's translation layer raises an illegal-instruction fault on multi-byte `0F 1F` NOPs (which VMProtect emits by the hundreds of thousands). Wine's existing `handle_cet_nop` had a case for `0F 1E` (CET-space NOPs) but not for `0F 1F`. Adding the missing case — decoding the NOP length and advancing RIP past it — cleared the protector fault entirely. ACE then loaded fully.

**Residual:** The faithful Gryphline launcher path and later ACE stages remain less tested than the direct-launch path. The ACE-CORE regression (October 2026) introduced a new, harder wall — see Risk 1a below.

**Verdict:** Downgraded. The existential risk is not eliminated, but the first decisive observation pointed to "fixable protector-compat" rather than "kernel wall."

---

### Risk 1a — The ACE-CORE kernel driver wall (October 2026)

**Status: 🔴 ACTIVE (cosmetic for gameplay)**

A late-2026 Endfield update replaced the ACE kernel driver `ACE-BASE.sys` with a new hardened `ACE-CORE<version>.sys`. This driver:

- Bugchecks with `KeBugCheckEx 0x65636157` ("Wace") during `DriverEntry` if the return address is not a kernel address (bits 48–63 clear = user space)
- Requires a running `lsass.exe` process (absent from stock CrossOver)
- Performs kernel-image integrity checks (signature-scans `MmGetVirtualForPhysical`, parses `ntoskrnl.exe`, reads `KeServiceDescriptorTableShadow`, reads the IDT `KiPageFault` entry)

**What was done:** The downstream fork `mary-ext/crossover-wine-endfield` solved this with two load-bearing patches:

1. **`dwproton/0004`** — Sets bits 48–63 of the `DriverInit` return address on the stack so ACE-CORE's kernel-vs-user check passes
2. **`macos/0007`** — Adds a stub `lsass.exe` and starts it from `wineboot`

These were ported into this repo as `patches/x64/stage2-dwproton/ace-core/0001–0014`. Hardware testing confirmed: **the `0x65636157` bug check is gone, `lsass.exe` starts, and the game is playable.**

**The remaining "Tace" wall:** The ACE-CORE drivers still raise `KeBugCheckEx 0x65636154` ("Tace") from a background watchdog thread ~1 second after init. Extensive investigation (process/thread create notifications, Ob callbacks cross-process, load-image notifications, device IRP paths — every deliverable Wine kernel event mechanism) showed this is a **VMProtect-virtualized internal timing/consistency watchdog** that cannot be satisfied by delivering kernel events to it. The Service Control Manager reports both services `STOPPED` (exit 1067), but **gameplay is unaffected** because the user-mode ACE path runs in its own process.

**Verdict:** Cosmetic. The kernel component is non-functional, but the game plays. This is a known, documented residual — see [`14-ace-core-regression.md`](project-information/14-ace-core-regression.md).

---

### Risk 2 — The Linux fixes don't port to CrossOver's Wine

**Status: ✅ RESOLVED**

The dw-proton int3 hack is `#ifdef __x86_64__` (only compiles into an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork.

**Resolution:** The DIY FOSS build produces an **x86_64 (Intel) Wine binary that runs under Rosetta 2** — it is NOT a native arm64 Wine. The `#!/usr/bin/env arch -x86_64 bash` shebang in `build_local.sh` hard-forces this. This means the `#ifdef __x86_64__` guard is satisfied and the int3 hack compiles. The architecture concern was about CrossOver's *future* native-arm64 direction, not the build path used here.

**Rebase conflicts** between dw-proton's Wine fork and CrossOver's `winecx` were a real concern, but the patch set was successfully rebased onto CrossOver 26.3 / Wine 11.0. The full series (31 patches) applies cleanly.

---

### Risk 3 — Build-toolchain unavailability

**Status: ✅ RESOLVED**

`win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` Homebrew bottle was reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1.

**Resolution — two findings changed everything:**

1. **`cx-llvm` is gone.** `brew tap gcenx/wine` now provides only casks, no `cx-llvm` formula.
2. **The CrossOver 26.3.0 source tarball does NOT bundle `clang`/`llvm`.** It's ~142 MB and its `sources/` contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — no `clang`, no `llvm`.
3. **We almost certainly don't need `win32on64` at all.** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, all game DLLs at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run 32-bit guest code. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), no custom compiler.

**Verdict:** The recommended build path sidesteps the `cx-llvm` blocker entirely.

---

### Risk 4 — Rosetta 2 timing / sync mismatch

**Status: ⚠️ MITIGATED (not fully resolved)**

ACE is explicitly timing-sensitive. The QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 Rosetta 2 translation, timing may diverge.

**What was done:** The `NtDelayExecution` QPC patch (ported from dw-proton) replaces relative waits with high-resolution `QueryPerformanceCounter` spin loops. This has been validated on Apple Silicon hardware with the game running at 120 FPS on max settings. MSync (Mach-semaphore synchronization) is enabled by default in the bottle.

**Residual:** Exact timing parity with native x86_64 Linux is not proven, but the game is playable. If ACE trips intermittently on timing checks during extended play, this is the area to investigate first.

---

### Risk 5 — macOS code-signing / hardened runtime / library validation

**Status: ✅ RESOLVED**

Editing binaries inside a signed `.app` invalidates the bundle seal. Under hardened runtime + library validation, replacement dylibs not signed by Apple or the same Team ID won't load.

**Resolution:** The verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4) is:

```bash

# On a fresh copy that has never been launched:

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```text

Key findings:
- **Stripping the signature alone fails** once the copy carries a `com.apple.provenance` xattr — every binary inside gets SIGKILLed
- **Re-sealing only the outer bundle** (ad-hoc) works: nested binaries keep CodeWeavers' Developer ID signatures; `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature — stock CrossOver's PE files have none
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`

---

### Risk 6 — Graphics (lowest priority, downstream of launch)

**Status: ✅ MOSTLY RESOLVED**

Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied, the game might be unplayable.

**Resolution:**
- **DirectX 11 (`-force-d3d11`) is the recommended renderer** — tested and working
- **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) is the recommended backend: ~120 FPS on max settings, ~8–12 GB RAM, 50% less memory than D3DMetal
- **GPTK4** (D3DMetal 4) is highly recommended for best performance but is optional
- **Vulkan** works through the patched MoltenVK bundled by the Patcher
- **DirectX 12 fails** under CrossOver 26.3 (`vkd3d` can't compile its DXIL shaders → white screen)

---

## 2. The Implementation Roadmap

The original roadmap was a de-risking plan where each milestone was a gate. Milestones 0–1 are done. The plan forked into two stages, both of which are now complete.

### Dependency Graph (original)

```python
M0 inventory ─┐
M1 real failure ⭐ ── (kill gate: categorical force-quit → STOP)
M2 free spoofs ──── narrows: env-detection vs kernel-API
M3 linux bisect ─── produces: minimal patch set
                          │
M4 pipeline proof ─── (gate: build/swap/sign works)
                          │
M6 port patches ⭐ ─── (gate: launches past 1-frame crash)
                          │
M7 graphics/timing ── playable
```python

### Milestone status

| Milestone | Description | Status |
|---|---|---|
| M0 | Environment inventory (30 min, no risk) | ✅ DONE |
| M1 | Capture the REAL failure signature ⭐ | ✅ DONE — see `10-milestone-1-results.md` |
| M1b | Launcher path (faithful, not direct `Endfield.exe`) | ✅ DONE — identical `EndfieldBase.dll` loop |
| M2 | Free user-space spoofs (no rebuild) | ✅ DONE — Windows 11 Pro spoof already applied |
| M3 | Linux baseline + patch bisect | ✅ DONE — minimal patch set identified |
| M4 | Toolchain + swap + sign pipeline proof | ✅ DONE — verified on M3/M4/M4 Pro |
| M5 | Graphics payload integration (GPTK4) | ✅ DONE — optional, scripted |
| M6 | Port the minimal patch subset ⭐ | ✅ DONE — 31 patches, game launches |
| M7 | Graphics + timing tuning | ✅ DONE — DXMT + `-force-d3d11`, 120 FPS |

---

## 3. What Was Learned: The Two-Stage Model

The project's central discovery was that the failure has **two independent stages**, and the macOS blocker was an *earlier* stage that no public Linux report showed.

```bash
STAGE 1 — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES on dw-proton (PATCHED, not vanilla)
           └─ macOS:  FAILS HERE on stock CrossOver
                      → Execute-fault at 0x6CD268 → collided-unwind loop → stack overflow
                      → ROOT CAUSE: Rosetta 2 rejects multi-byte 0F 1F NOPs
                      → FIX: decode NOP length and skip it in signal_x86_64.c

STAGE 2 — ACE init (ace-base.sys / ace-core.sys + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine → dw-proton b816be489 fixes it
           └─ macOS:  REACHED after Stage 1 fix
                      → dw-proton patches ported: int3 spoof, em-backports, QPC timing
                      → ACE-CORE regression (Oct 2026): ported mary-ext fix
                      → "Tace" bug check: cosmetic, gameplay unaffected
```text

### The two novel Rosetta 2 bug fixes

Both reside in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case):

1. **`0F 1F` NOP-skip:** When Rosetta raises an illegal-instruction fault on a multi-byte `0F 1F` NOP, decode the instruction length (mod/rm, SIB byte, displacement) and increment `RIP` past it. VMProtect emits these NOPs pervasively (~23,000 fire in one launch).

2. **Privileged-instruction mis-classification:** ACE's driver reads `mov rbx, cr3` as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE expects. Under Rosetta 2 it arrives as an *invalid-opcode* fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE failed with driver-error-13. Fix: on the Rosetta path, call Wine's existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`.

**Both are general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## 4. Current State (October 2026)

### What works

- ✅ VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`)
- ✅ ACE anti-cheat — `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe` all load
- ✅ ACE-CORE kernel drivers load past `DriverEntry` (the `0x65636157` bug check is fixed)
- ✅ Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ Graphics via Apple D3DMetal or DXMT
- ✅ Login screen renders and gameplay is playable
- ✅ 120 FPS on max settings (M4 Pro, 24 GB, DXMT + `-force-d3d11`)
- ✅ Playable on 1
