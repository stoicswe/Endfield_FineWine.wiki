# Executive Summary — Project History

> **⚠️ Historical document** — written during the research/planning phase (2026-07-14) before implementation. The project has since **succeeded**. What actually worked is documented in [13-working-solution.md](13-working-solution.md), and the observed failure signature is in [10-milestone-1-results.md](10-milestone-1-results.md). Known correction: Endfield is **Unity IL2CPP**, not Unreal Engine 5 as stated below.

---

## The Problem

*Arknights: Endfield* (Gryphline / Tencent) uses **ACE — Anti-Cheat Expert**, Tencent's kernel-level anti-cheat (a rebrand of TenProtect "TP"). On macOS through CrossOver, the game fails to launch:

- CodeWeavers rates it **"Installs, Will Not Run"**
- The Gryphlink launcher renders **one ~1 ms frame**, then ACE force-quits the app
- The community consensus was that CrossOver + Endfield was impossible

---

## Why Linux Solved It — The dw-proton Fix

On Linux, **dw-proton** (Dawn Winery, the "gacha games" Proton fork) makes Endfield launch with four Wine patches (commit `b816be489…`):

| # | Patch | Location | Purpose |
|---|---|---|---|
| 1 | **int3-stub hack** | `dlls/kernel32/module.c` | Return `int3` (`0xCC`) for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to defeat ACE's dispatcher probe |
| 2 | **ntoskrnl.exe em-backports** | `dlls/ntoskrnl.exe/` | Implement/stub 18 kernel functions ACE calls (e.g. `PsGetProcessImageFileName`, `KeAcquireGuardedMutex`) |
| 3 | **NtDelayExecution via QPC** | `dlls/ntdll/unix/sync.c` | Relative waits via `QueryPerformanceCounter` + busy-select for timing-sensitive ACE |
| 4 | ~~wintrust bypass~~ | — | **Removed** from current tree; macOS-irrelevant anyway (targets `winex11.drv`, CrossOver uses `winemac.drv`) |

> **Key insight:** ACE ships a real Windows kernel driver (`ACE-BASE.sys`), but Endfield's live ACE runs in a **user-mode-capable path** — so the game is launchable if the user-mode code's kernel API calls and environment probes are satisfied.

---

## Why macOS Is Harder

CrossOver's Wine on Apple Silicon adds layers the Linux fix never had to survive:

| Challenge | Impact |
|---|---|
| **x86_64 under Rosetta 2** | The int3 hack is `#ifdef __x86_64__` — it only compiles into an x86_64 Wine build. A future native arm64 CrossOver would exclude it. |
| **`win32on64` compiler** | Building 32-bit-on-64 requires CodeWeavers' patched clang/LLVM, which may be unavailable (GabLeRoux issue #51). |
| **Timing sensitivity** | ACE is timing-sensitive; QPC busy-wait validated on Linux x86_64, but Rosetta 2 translation could perturb timing. |
| **Environment fingerprinting** | Rosetta adds `VirtualApple` CPUID brand string, missing AVX-512 — vectors that don't exist on Linux. |

---

## The Single Most Important Open Question

**Nobody has captured the *actual* failure signature of Endfield on stock CrossOver/macOS.** The only documented stock-Proton abort (GE #433) was `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So it is *not yet proven* that the ntoskrnl backports are even the relevant fix on macOS.

> ⚠️ **This must be resolved first** (it's free) before any build effort.

---

## Decision Framework (Go / No-Go)

Run the cheap experiments **in order**; each is a gate:

### Milestone 0 — Environment Inventory (30 min, no risk)

```bash

# CrossOver version + Wine version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Is the bundled Wine x86_64 or arm64? (decides whether int3 __x86_64__ hack applies)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64 2>/dev/null

# macOS + hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```bash

### Milestone 1 — Capture the Real Failure Signature ⭐

```bash

# Use the capture script (CX_LOG + --wait-children; plain WINEDEBUG is overwritten by CrossOver's wrapper)

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "+seh,+virtual,+loaddll" --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```javascript

**Decision:**
- `unimplemented function ntoskrnl.exe.<X>` → **fixable**; proceed to port patches
- `unimplemented function msimg32.dll.AlphaBlend` → note it; may be co-occurring
- **ACE force-quit with no abort** → likely categorical; this is the **kill signal** (risk #1)

### Milestone 2 — Free User-Space Spoofs (no rebuild)

```bash

# Set Windows 10/11 for the bottle

<CrossOver winecfg>  # GUI → Windows Version → Windows 10 (or 11)

# Hide Wine exports

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# or per-app:

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```python

**Decision:** ACE gets further → environment detection (spoofs help). Aborts identically → kernel-API surface (need [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) patches).

### Milestone 3 — Linux Baseline + Patch Bisect (no macOS compilation)

On an x86_64 Linux box, install Endfield under prebuilt dw-proton, then bisect the 4 patches in `b816be489` to find the **minimal load-bearing subset** to port.

### Milestone 4 — Toolchain + Swap + Sign Pipeline Proof

Build **unmodified** `wine64` then `wine32on64` (x86_64, under Rosetta), swap into a copy of CrossOver, re-sign, and launch a trivial app (notepad/winecfg). Validates the whole plumbing before adding patch risk.

### Milestone 5 — Integrate Graphics Payload (if needed)

Stage the `/lib64/apple_gpt` GPTK4/D3DMetal swap CXPatcher-style. Usually deferrable until after launch.

### Milestone 6 — Port the Minimal Patch Subset ⭐

Apply the minimal load-bearing subset from Milestone 3 onto the CrossOver Wine tree from Milestone 4:
- int3 `kernel32` hack (resolve conflicts with CrossOver's `win32on64` module.c)
- Required `em-backports` ntoskrnl functions
- `NtDelayExecution` QPC patch

**Decision:** launcher survives past the 1-frame crash → major milestone. Still force-quit → revisit risk #1/#4.

### Milestone 7 — Graphics + Timing Tuning (only after it launches)

Try backends in order: **DXMT (force DX11)** → **D3DMetal (DX12)** → **DXVK** → MoltenVK/Vulkan. Verify timing stability under Rosetta.

---

## Kill Criteria

| Condition | Action |
|---|---|
| Step 1 shows ACE force-quitting categorically with no fixable abort | **STOP** — project likely a dead end |
| Step 3 shows the fix depends on `#ifdef __x86_64__` int3 hack *and* your only viable CrossOver base is native-arm64 | **STOP** — the platform trend undermines the compile path |

---

## Honest Assessment

**Theoretically possible, practically hard, and not yet proven viable.**

- ✅ The Linux fixes prove the missing kernel functions can be stubbed and the dispatcher probe can be defeated
- ⚠️ Wildcard (a): whether ACE's macOS behavior is a fixable abort or a categorical force-quit
- ⚠️ Wildcard (b): whether an x86_64-under-Rosetta CrossOver Wine behaves like Linux under ACE's timing checks

The roadmap is designed to answer both cheaply and early.

---

## Related Documentation

| Doc | Covers |
|---|---|
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here** — the two Rosetta fixes, full patch set, deploy, and graphics/rpath lessons |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux-vs-macOS log comparison; why dw-proton was necessary-but-not-sufficient |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault: root cause (Rosetta rejects a plain NOP) |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Ranked risk register and source contradictions |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | Original ordered milestone plan (milestones 0–1 done) |

---

## Project Status

| Milestone | Status |
|---|---|
| 0 — Environment inventory | ✅ Done (Apple M3, macOS 26.5, CrossOver 26.3 + 27-Preview, x86_64/Rosetta) |
| 1 — Capture real failure signature | ✅ Done — protector exception-dispatch loop in `EndfieldBase.dll` (user-space-fixable) |
| 2 — Free user-space spoofs | 🔲 Deferred (OS-version spoof already applied; no Linux box for bisect) |
| 3 — Linux baseline + patch bisect | 🔲 Deferred (no Linux box) |
| 4 — Toolchain + swap + sign pipeline | 🔲 Ready to attempt |
| 5 — Graphics payload | 🔲 Deferred |
| 6 — Port minimal patch subset | 🔲 Blocked on 4 |
| 7 — Graphics + timing tuning | 🔲 Blocked on 6 |

> **Note:** This page documents the research phase. For the current working solution, see [13-working-solution.md](13-working-solution.md). For user-facing setup, see [installation.md](installation.md).
