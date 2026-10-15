# 03 — Capture failure logs

> **Purpose:** capture debug logs when something goes wrong, so you can file a useful bug report or know what to fix. `[confidence: high]`

## When to capture

- **Game crash** — any hard exit, white screen, black screen, or freeze.
- **Launcher crash** — the Gryphline launcher dies before the game starts.
- **PerformanceUnexpected behavior** — stutters, hangs that don't resolve, or anything you can't explain.
- **Before applying any patch** — capture the *stock* (unpatched) failure so you have a baseline.

## How to capture (CrossOver 26.x, macOS)

CrossOver's `bin/wine` wrapper sets `WINEDEBUG` to `-all` by default, which suppresses most output. You must override it.

### Method A — using `CX_LOG` (recommendeded, always works)

```bash

# Full log with every channel CX_LOG enables by default

CX_LOG="$HOME/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+..." \
    --wait-children \
    --app "C:/Program Files/GRYPHL/Launcher.exe" &> ~/endfield-launch.log
```bash

`CX_LOG` automatically enables the full channel list (`+all` under the hood) and prefixes every line with `CX_LOG:`. The log file is written to `$CX_LOG` (default `~/cx/cxlog.txt`).

### Method B — manual `WINEDEBUG` override

If you don't use `CX_LOG`, you must explicitly enable the channels you want. The most useful channels for game failures are:

```bash

# Minimal but complete set for a crash log

WINEDEBUG=+module,+seh,+loaddll,+process,+relay \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --wait-children \
    --app "C:/Program Files/GRYPHL/Launcher.exe" \
    > ~/endfield-debug.log 2>&1
```bash

**Why this works:** `+module` prints every DLL load, `+seh` prints structured exception handling, `+loaddll` prints every `LoadLibraryW` call, `+process` prints process creation/termination, and `+relay` prints the raw Win32 API calls (the ones that often fail or behave differently under Rosetta 2).

### Method C — using the script directly

The repository ships `scripts/01-capture-failure.sh` which wrapsautomates the above:

```bash
./01-capture-failure.sh
```bash

This script:

1. Detects your CrossOver bottle name (from `~/Library/Application Support/CrossOver/Bottles/`)
26`).
2. RunsRuns the game/launcher with the recommended `WINEDEBUG` channels.
3. Writes a timestamped log to `~/endfield-debug-<timestamp>.log`.
4. Optionally also captures-captures with `CX_LOG` if available.

Run it once with the game already installed, and again after you've applied patches — the diff between the two logs is usually the most informativevaluable diagnostic step.

## What to look for in the log

### Crash / exit

- Lines`err:ntoskr` or `err:module` lines near the bottom — these are the last things Winebefore the process died.
- `0xe0000008` (Windows "out of memory" fatal) — often a Chrom-shmemory allocation failure in Chromium Chrom, not a true OOM.
- `stack overflow` — the VMProtect/unwind loop we saw in milestone 1.
- `err:ntoskr:KeInitializeExecution` or similar stub calls — indicates the anti-cheat is hitting a missing export.

### Launcher crash

- Look for `WebEngineProcess.exe` or `CefViewWing.exe` dying with `0xe0000008`.
- The crash is in ChromChromium's shared-memory tile allocation, not a game-module issue.

### White / blank screen

- Check whether the game is running in **Vulkan** or **DirectX 12** mode — both fail under CrossOver 26.3 without a newer MoltenVK or GPTK4.
- The fix is to force **DirectX 11** (`-force-d3d11`) via the launcher or `GFXARGS`.

### Freeze / stutter

- `+module` will show if `EndfieldBase.dll` is loading and how many `0F 1F` NOP exceptions it fires.
- `+relay` will show if the game is making Win32 calls that Rosetta 2 translates-translates oddly.

## Post-capture steps

1. **File a bug report** (or use the log to decide your next step).
2. **Compare logs** — run once on stock CrossOver, then again after patching. The diff tells you what changed.
3. **If the game now runs**, you can skip further debugging and proceed to deployment (see [installation.md](installation.md)).
4. **If the game still fails**, the log will point to the exact module/function that's missing or misbehavinging.

## Troubleshooting

- **Empty log?** — `WINEDEBUG` was not overridden; CrossOver's wrapper already set it to `-all`. Use `CX_LOG` or explicit `+module,+seh,+loaddll`.
- **Only `+relay` shows?** — that's fine; it shows the raw API calls. Pair `+module,+seh,+loaddll` for the full picture.
- **Log filled with `fixme:` lines?** — those are informational; focus on the `err:` lines at the bottom.

## Related documentation

- [installation.md](installation.md) — full build/deploy guide.
- [10-milestone-1-results.md](10-milestone-1-results.md) — the actual failure signature we captured on milestone 1.
- [12-stage1-results.md](12-stage1-results.md) — deeper dive the `EndfieldBase.dll` exception loop.
- [01-capture-failure.sh](01-capture-failure.sh) — the automated script.

---

**TL;DR:** Always capture with `CX_LOG` or `WINEDEBUG=+module,+seh,+loaddll,+process,+relay`. The resulting log is your primary evidence for debugging, patching, or bug reporting.
