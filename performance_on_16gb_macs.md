# Performance on 16 GB Macs

> **Tested machine:** MacBook Pro 14″, Apple **M4** (10-core CPU), **16 GB** unified memory, macOS 27.0, CrossOver 26.2.0 with the FineWine modules, **Arknights: Endfield 1.5.3** in DirectX 11 mode, display set to "More Space" (1800×1169).
>
> Two play sessions on 2026-09-23: one on CrossOver's bundled **D3DMetal 3.0** (with everyday apps open), one on **GPTK 4.0b2** (browsers and chat closed). The repository's main test machine is an M4 Pro with 24 GB; this page is specifically about the tighter 16 GB case.

This guide explains what to expect from Endfield on a 16 GB Apple Silicon Mac, which settings play well, how to recognise the memory-pressure freeze, and how to read your own machine's numbers. For the general hardware/thermal picture, see [Hardware specs & performance](performance). For backend selection and GPTK, see [Graphics & performance](graphics_performance).

---

## TL;DR

- **Endfield runs on a 16 GB Mac, and at mostly Low settings it is very playable — but memory is the limit, not the GPU.** Unified memory means the game's 5–6 GB of GPU allocations come out of the *same* 16 GB as everything else. A PC with 16 GB of RAM *plus* an 8 GB graphics card has effectively half again as much to work with.
- **Quit other apps before playing** — browsers, chat, Creative Cloud, AI assistants. With them open, the machine was deep in swap before the game even got going.
- **The frame-rate limit is the Unity main thread under Rosetta** (~100% of one core); the GPU sat at 55–65% busy. Spend spare GPU capacity on image quality, not on settings that add draw calls or memory.

> [!TIP]
> The single most effective zero-risk action is to **quit everything you are not using** before launching. Every gigabyte another app holds is a gigabyte the memory compressor has to juggle.

---

## Is a 16 GB Mac viable?

Yes — with caveats. Endfield is a large Unity IL2CPP title running through Rosetta 2 and a D3D→Metal translation layer, and all of that competes for one unified memory pool.

| Question | Answer |
|---|---|
| Does it run? | ✅ Yes, verified on a base M4 / 16 GB. |
| Is it fast? | Playable at mostly Low settings; ~45–60 FPS is a realistic target. |
| What limits it? | **RAM capacity / bandwidth and the single-threaded Unity main thread** — not the GPU. |
| MacBook Air? | ❌ **Off-limits** — no active cooling; sustained Rosetta load thermal-throttles it into stutters. See [Hardware specs & performance](performance). |

If you have a choice, 24 GB removes most of the juggling described below. If 16 GB is what you have, this page will get you a stable session.

---

## What was measured

Two sessions on the same 16 GB M4, one on D3DMetal 3.0 with other apps open, one on GPTK 4.0b2 with browsers and chat closed:

| | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|---|---|---|
| `Endfield.exe` memory (`top` MEM) | 8.9 GB | 7.7 GB → 11 GB as areas loaded and settings rose |
| GPU memory in use (AGX "In use system memory") | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (AGX "Device Utilization %") | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB (1.1 M swap-outs); compressor holding 8.9 GB in 4.8 GB | 2.4 GB at launch → 4.9 GB |
| Free memory (`memory_pressure`) | ~23% reported, ~80 MB of truly free pages | 70% at launch → 20–30% in play |
| Busiest game threads (`ps -M`) | one at ~100% | ~100%, 27–36%, 20–26% |
| `kernel_task` (includes the memory compressor) | 47% CPU | not measured |
| Outcome | stutter; **froze** after teleporting into a large area | "seriously very playable", no freeze |

Other large memory users in Session 1: Chrome ~2.1 GB, the game's own