# Quartz Miner 2.3.2

Windows x64 · NVIDIA CUDA · Public edition · **1% developer fee (declared)**

[Download the Windows ZIP](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.3.2/Quartz-Miner-v2.3.2-win-x64.zip) · [SHA-256](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.3.2/SHA256SUMS.txt) · [Release notes](RELEASE-NOTES.md) · [User manual](https://github.com/xxfalaxx/Quartz-Miner/blob/main/USER-MANUAL.md)

Quartz groups cards by model or by individual GPU. The panel shows local rates, pool readings and accepted shares separately. Select the destination, confirm the wallet and check which cards are selected before starting.

![Quartz 2.3.2 dashboard with demonstration data](quartz-2.3.2-dashboard.png)

## What changed in 2.3.2

### Improvements

- **New "Cristal" panel.** Side menu with a live card (session time, rate, shares and GPU telemetry), top bar with status and Start/Stop, and shortcuts (Ctrl+L GPU and overclock, Ctrl+M market, Ctrl+P OC profiles, Ctrl+R log).
- **Pearl + NEB Dual in one process.** Both coins share one CUDA context by default. Pearl waits about 170 ms for its turn in lab windows (it was above 500 ms in earlier builds). In continuous use from the panel the pair keeps about 93% of the solo rates, because NEB drops from about 101 to about 89 MH/s after the first block change.
- **Adjustable Dual split.** *Pools and destinations → Pearl in the dual → NEB quota in the dual* sets how GPU time is divided: 3.0 by default, 2.5 or 2.0. Lower values give Pearl more time and NEB less. It applies from the next Dual start.
- **Quantus** runs a new worker with a larger batch: 530 MH/s at 168 W on the test card, up from about 475 MH/s.
- **NOID** uses the same worker with a wave-aligned batch: 93.4 MH/s on the test card, up from about 88.8 MH/s. HeroMiners now accepts its shares.
- **NEB** uses a new cost-filter kernel.

### Changes

- **Pearl V4 (FP8)** appears as a **testnet-only, experimental** option next to Pearl V3. Pearl V3 stays the default and V4 needs a testnet wallet. This package ships no gateway or prover, so V4 is for testing only.
- **Pearl V3** keeps the B24 kernel, unchanged.
- The Security section and the Calculator are removed from the panel.
- If the combined Dual host is missing, fails its file check or is not ready within 30 seconds, the panel logs the reason and falls back to two processes.

### Fixes

- NEB accepts a HeroMiners backup server. Earlier builds stopped NEB with "backup does not belong to the selected pool and mode".
- NOID no longer stops on the HeroMiners session prefix check.
- Log lines that showed broken characters (for example `Â·`) are corrected.
- The log now reports whether the NEB TESS accelerator was published or is unavailable, with the memory it needs.

### Measured on one RTX 4070 Ti (22 December 2026)

| Route | Local result |
| --- | --- |
| Pearl V3 | 150.0–151.6 TH/s at 147–150 W (about 1.01 TH/J), from the panel; 8 accepted shares in about 4 minutes, 0 rejected (a short sample) |
| Pearl + NEB Dual (one process, quota 3.0) | 38 TH/s + about 89 MH/s at 205 W, continuous use from the panel. NEB starts near 101 MH/s and settles lower after the first block change |
| Quantus | 530 MH/s at 168 W, from the panel (a short sample) |
| NOID | 93.4 MH/s at 196 W, from the panel |
| Pearl V4 R75 | 3.523 M attempts/s in the bench; testnet only, no accepted V4 share on a real pool yet |

Every panel run had 0 rejected shares. Test conditions, sources and limits are in [the release notes](RELEASE-NOTES.md). The figures were measured with the same engines as this edition, without the developer fee.

## NVIDIA GPU compatibility

Windows x64 and a compatible NVIDIA driver are required. The Windows runtime is bundled. Support varies by algorithm, card and driver. The measurements apply to the RTX 4070 Ti only.

| Route | Status in this build |
| --- | --- |
| Pearl V3 | B24 on eligible Ada GPUs. |
| Pearl V4 FP8 | Experimental, testnet and bench selector only. No gateway or prover is included. |
| NEB and Pearl + NEB Dual | Experimental. Verify accepted work for each coin separately. |
| Quantus | Shares the common worker with NOID. |
| NOID | Shares the common worker with Quantus. Tested on HeroMiners only. |

## Developer fee

The public edition budgets 1% of active mining time for developer work, for each coin: 30 seconds of developer mining for every 2,970 seconds of your own work (30 seconds in every 3,000 seconds in total). The panel shows the fee in its interface and in the log. Pool fees are separate. Individual sessions and share counts can differ from this long-run ratio.

The fee code was verified on CPU with a simulated host and fake pools. It has not yet been checked against a real pool on a GPU, and the Pearl fee inside the one-process Dual is unconfirmed.

![Quartz 2.3.2 GPU and overclock controls with demonstration data](quartz-2.3.2-gpu-oc.png)

## Security note

This distribution omits the experimental Pearl V4 gateway and its launch path, as 2.3.1 did. Microsoft Defender flagged the gateway in a pre-release build. Its classification remains under review. Use a fresh folder, keep antivirus protection enabled and do not restore quarantined files.

## Install or upgrade

1. Stop mining, check GPU restoration and close the previous version. Back up your settings.
2. Compare the output of `Get-FileHash .\Quartz-Miner-v2.3.2-win-x64.zip -Algorithm SHA256` with the release checksum. Extract the entire archive into a fresh folder.
3. To migrate your settings, copy only the previous `user-settings` folder next to `Quartz-Miner.Panel.exe` before launch. Skip this step for a clean setup.
4. Open `Quartz-Miner.Panel.exe`. The package ships with empty settings: enter your wallet for each coin and pick the pool and server from the drop-down lists. Review the wallet, pool, mode, GPU selection and clocks. Hardware controls may require administrator privileges. Avoid simultaneous clock controls from other applications.

![Quartz 2.3.2 pools and destinations with demonstration data](quartz-2.3.2-pools.png)

Both screenshots use demonstration data. [Project website](https://xxfalaxx.github.io/Quartz-Miner/) · [Report an issue](https://github.com/xxfalaxx/Quartz-Miner/issues)
