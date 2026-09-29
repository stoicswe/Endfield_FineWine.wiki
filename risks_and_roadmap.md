# Risks and Roadmap

> ⚠️ **Historical document.** This was the plan of record during the research phase; milestones 0–1 are done ([10-milestone-1-results](10-milestone-1-results.md)) and the two-stage plan it forked into has been **completed** — see [13-working-solution](13-working-solution.md). Kept as the record of how the project was de-risked.

> This is the ordered, de-risking plan. Each milestone is a **gate**: it produces evidence that decides whether the next (more expensive) milestone is worth starting.

## Current Status (as of 2026-07-14)

Milestones 0–1 (and 1b) are **done** ([10-milestone-1-results](10-milestone-1-results.md), [11-linux-vs-macos-comparison](11-linux-vs-macos-comparison.md)). The failure is **two stages**, and the roadmap now reflects that:

- **STAGE 1 — the `EndfieldBase.dll` `0x6CD268` protector fault (CRITICAL PATH, unsolved).** macOS-specific; not fixed by dw-proton. Investigation + experiments: [12-stage1-protector-fault](12-stage1-protector-fault.md). Everything below (milestone 4 build platform) exists to enable this.
- **STAGE 2 — the dw-proton port (deferred).** Milestones 3/6 apply the staged patches ([patches/stage2-dwproton](../patches/)) — but only *after* stage 1 is cleared, since we never reach the ACE stage today.

**Immediate next actions:** Milestone 4 (build + swap a vanilla 64-bit CrossOver Wine, prove parity) → then the stage-1 experiments in [12-stage1-protector-fault](12-stage1-protector-fault.md). Milestones 2 (free spoofs) and 3 (Linux bisect) are **lower value now**: OS-version spoof is already applied (bottle = Windows 11 Pro), and the user has no Linux box. Skip/defer them.

The original milestone list is preserved below for reference.

---

## Milestone 0 — Environment Inventory (30 min, no risk) — ✅ DONE

Establish exactly what you're working with before touching anything.

```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Is the bundled Wine x86_64 or arm64? (dec
