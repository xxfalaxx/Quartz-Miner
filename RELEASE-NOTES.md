# Quartz Miner 2.3.2 · Windows x64

The public build declares a 1% developer fee. Download the ZIP and SHA256SUMS.txt from [v2.3.2](https://github.com/xxfalaxx/Quartz-Miner/releases/tag/v2.3.2). Extract the ZIP to a new folder. Back up your settings before migrating.

## What changed since 2.3.1

### Improvements

- **New "Cristal" panel.** Side menu with live card, top bar with status and Start/Stop, shortcuts (Ctrl+L GPU/overclock, Ctrl+M market, Ctrl+P OC profiles, Ctrl+R log).
- **Pearl + NEB Dual runs in one process by default** and shares one CUDA context. Pearl waits about 170 ms for its turn in lab windows. In continuous use from the panel the pair keeps about 93% of the solo rates (NEB drops from about 101 to about 89 MH/s after the first block change). Pearl turns are 8 matrices long. Force two processes with `QUARTZ_DUAL_ONE_PROCESS=0`.
- **Dual split.** The NEB share of GPU time is adjustable under *Pools and destinations → Pearl in the dual → NEB quota in the dual* (3.0 by default, 2.5 or 2.0). It applies from the next Dual start. Lower values give Pearl more time and NEB less.
- **Quantus and NOID share one worker** with a larger, wave-aligned batch. Both coins run as separate processes started by the panel.
- **NEB** uses a new cost-filter kernel that skips expensive candidates.

### Changes

- **Pearl V4 (FP8), testnet only, experimental.** Kernel R75. The selector under *Pearl in the dual* defaults to Pearl V3 and stays disabled until you enter a Pearl testnet wallet. The V4 gateway excluded from 2.3.1 stays excluded: this package ships no gateway or prover, so V4 is a testnet and bench selector only and produces no real V4 shares.
- **Pearl V3** keeps the B24 kernel, unchanged.
- The Security section and the Calculator are removed from the panel.
- If the combined Dual host is missing, fails its file check or does not report ready within 30 seconds, the panel logs the reason and falls back to two processes.

### Fixes

- **NEB backup server.** HeroMiners (Pool and Solo) is now in the NEB pool list, so a HeroMiners backup server no longer stops NEB with "NEB backup does not belong to the selected pool and mode".
- **NOID on HeroMiners.** The worker no longer stops on the session nonce prefix check.
- **Log text.** 24 log lines that showed broken characters (for example `Â·`) are corrected.
- **NEB TESS accelerator.** The log reports when the accelerator is published, or unavailable, with the memory it needs and the memory free.

## Measured results

All numbers are local measurements on **one RTX 4070 Ti**, 2640–2655 MHz core, 910–920 mV, fan 90%, memory 405 MHz for Pearl, NOID and Quantus and 10251 MHz for NEB and Dual, on 22 December 2026. Lab windows last 20–120 seconds, so ±1–2% is noise; the panel short tests last a few minutes. The figures were measured with the same engines as this edition, without the developer fee. "Efficiency" is the sum of each coin's fraction of its own solo rate on the same host (1.0 means no loss from sharing the GPU). Pool tests used HeroMiners.

### Measured from the panel

Every run had **0 rejected shares**.

| Route | Result from the panel | Accepted shares |
| --- | --- | --- |
| Pearl V3 alone (B24) | 150.0–151.6 TH/s at 147–150 W (about 1.01 TH/J), about 4 minutes | 8 (short sample) |
| Pearl V3 + NEB Dual (one process, NEB quota 3.0) | Pearl 38 TH/s + NEB about 89 MH/s at 205 W, continuous use | 22 |
| Quantus | 530 MH/s at 168 W | 4 (short sample) |
| NOID | 93.4 MH/s at 196 W | 14 |

In the Dual, NEB starts near 101 MH/s and settles near 89 MH/s after the first block change. We give the lower, continuous figure. This drop is a known limitation under investigation.

### Lab windows

| Route | Result | Test |
| --- | --- | --- |
| Dual, one process, quota 3.0 | 38.1 TH/s + 101.2 MH/s at 222 W, Pearl wait 168 ms mean, 188 ms max, efficiency 1.018 | 20 s windows, real pool, 0 rejected. Do not read it as a sustained rate |
| Dual, two processes, quota 3.0 | 37.5 TH/s + 100.8 MH/s, efficiency 1.011 | Same test |
| Dual, quota 2.5 | 44.5 TH/s + 94.3 MH/s, Pearl wait 137 ms | Same test |
| Dual, quota 2.0 | 52.0 TH/s + 88.0 MH/s at 215 W, Pearl wait 110 ms | Same test |
| Pearl V4 R75 (FP8, testnet) | 3.523 M attempts/s at 171.9 W | Bench, exact against the CPU reference. No accepted V4 share on a real pool has been tested |
| Quantus, earlier worker | 475.8 MH/s at 170 W | Different session. The new worker is about +11% in rate |
| NOID, earlier worker | about 88.8 MH/s at 184 W | Different session |

Pool round trip of an accepted share, as reported in the panel log of these runs: 44–51 ms for NEB, NOID and Quantus; 88–257 ms for Pearl because a Pearl share carries a proof that the pool verifies. The search does not wait for it.

## Requirements

- Windows x64 and an NVIDIA GPU with a compatible driver. The Windows runtime is bundled; no .NET installation is needed. Extract the whole archive to a new folder.
- Measured only on an RTX 4070 Ti. Other cards are untested.
- Hardware controls may need administrator privileges. Do not run other clock controllers at the same time.
- Pearl V4 needs a Pearl testnet wallet and the testnet stratum address.

## Developer fee

The public edition budgets **1% of mining time for each coin**: 30 seconds of developer mining for every 2,970 seconds of your own work (30 seconds in every 3,000 seconds in total). The fee is shown in the panel and in the log. Pool fees are separate. Individual sessions and share counts can differ from the 1% long-run ratio. The fee goes to the same developer destinations as 2.3.1.

## Not tested

- **Developer fee on a real pool.** The fee code was checked on CPU only, with a simulated host and fake pools. Collection in each coin, the worker restart that Quantus and NOID use for their fee slice, and the Pearl fee inside the one-process Dual have not been confirmed on real pools.
- The final packaged public build on a GPU with a real pool. The panel figures above come from the build without the fee.
- Pearl V4 on a real pool: no accepted V4 share, long sessions, reconnects, or the automatic V3/V4 switch against a V4 pool.
- The two-process Dual fallback with the final files.
- Quantus and NOID: pool reconnection, difficulty changes and a session prefix change mid-session.
- Dual sessions longer than a few minutes.
- Microsoft Defender or other antivirus scans of this build.

NEB and Dual remain experimental, and Pearl V4 is testnet only. The security note is in the [README](README.md).
