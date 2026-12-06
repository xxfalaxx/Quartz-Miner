# Quartz Miner 2.1

<img src="images/logo.png" alt="Quartz-Miner logo" width="30%">

Quartz Miner is a Windows x64 NVIDIA CUDA miner for **Pearl V3 (PRL)**, **Parano1d (NOID)**, **Quantus (QTC)** and **Neural Engine Byte (NEB)**. The Titanium panel supports separate GPU groups and Pearl + NEB/TESS dual mining on one supported Ada GPU. The fixed developer fee is 1% of connected mining time.

**[Download the Windows x64 ZIP](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.1/Quartz-Miner-v2.1-win-x64.zip)** · [SHA-256](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.1/SHA256SUMS.txt) · [Release notes](https://github.com/xxfalaxx/Quartz-Miner/releases/tag/v2.1) · [User manual](USER-MANUAL.md)

Version 2.1 draws solid local hashrate lines and dashed effective pool rates, with separate charts for Pearl and NEB/TESS in Dual.

> **NEB compatibility: this build cannot mine combined Kepler+TESS jobs from NEB block 30,420. From that height, use Pearl-only or another supported coin until a compatible build is available.**

[GPU and OC profiles](images/quartz-2.1-gpu-oc.png)

![Quartz Miner 2.1 dual Dashboard with simulated data](images/quartz-2.1-dual-dashboard.png)

## How to start Pearl + NEB/TESS

[Dual setup screenshot](images/quartz-2.1-dual-setup.png)

1. In **Pools & destinations**, select **Dual · Pearl V3 + NEB/TESS…** and select one supported SM89 GPU. Leave separate Multicoin groups off for this mode.
2. Enter your Pearl wallet or supported pool identity and your NEB wallet. Select a separate server for each coin. Each coin can use a different pool operator and mining mode.
3. Select **Start dual**. The Pool sidebar displays both connections. Shares, difficulties, pings, charts and candidate counts are labeled by coin.
4. Select **Stop** to end both workers.

The two workers share one GPU. NEB works on TESS jobs and Pearl uses the board during Kepler or when no eligible NEB work is available. The NEB dual efficiency reading uses its work and total sampled board energy over the same window, including standby. Rates in TH/s and MH/s describe different work and should be read independently.

## Live dual mining and pool settings

These screenshots were taken during a Pearl + NEB/TESS session on an RTX 4070 Ti.

![Quartz Miner showing Pearl and NEB marked Mining](images/quartz-2.0-live-dual-coins.png)

Both coins are enabled. When NEB is waiting for its next TESS job, its card retains the last active rate.

![Dual destination editor with HeroMiners Pool selected for Pearl and Rabid Pool Solo selected for NEB](images/quartz-2.0-live-dual-pool-editor.png)

In **Pools & destinations → Edit dual destinations**, choose a pool and a mode separately for each coin. This session uses HeroMiners in Pool mode for PRL and Rabid Pool in SOLO mode for NEB.

![Connected pools with separate PRL and NEB difficulties and pings](images/quartz-2.0-live-dual-connections.png)

Check the sidebar for both connections, each pool's assigned share difficulty and its current ping.

## Built-in pools by coin

| Coin | Selectable pools |
| --- | --- |
| Pearl V3 (PRL) | LuckyPool, 2Miners, HeroMiners, Kryptex, PearlHash, PearlFortune, Peryn.ai |
| Quantus (QTC) | HeroMiners, Kryptex, 2Miners, Suprnova, Qelvpool, InnovLab, LuckyPool |
| Parano1d (NOID) | RPlant, Suprnova, InnovLab, TazMining, LuckyPool |
| Neural Engine Byte (NEB) | 2Miners, AethelBlock, BaikalMine, Cryo Pool, FoglePool, HimPool, InnovLab, ION Pool, KoboldPool, LuckyPool, PearlHash, Rabid Pool, Rellik Pool (beta), Suprnova, VeinPool |

In dual mode, choose the pool, regional server, payout address and mining mode independently for each coin. For example, run PRL in Pool mode on HeroMiners and NEB in SOLO mode on Rabid Pool (neb.rabidmining.com:3471). Open Edit dual destinations to change the active setup. Pool and SOLO availability varies by provider.

## Upgrade from 1.1

Stop mining and close the previous version. Extract 2.1 into a separate folder. To keep your destinations, wallets and overclock profiles, copy only the **user-settings** folder alongside the new **Quartz-Miner.Panel.exe** before opening it. For clean settings, leave it empty. Launch the new panel and approve Windows administrator access.

## Mining and validation

- **Pearl V3** uses B24 on eligible Ada cards. Existing native compatibility routes for eligible RTX 30, RTX 50, Hopper and Blackwell cards remain available. Pearl V4/FP8 is a local development path.
- **NOID and Quantus** keep their existing launch routes. Pool or Solo can be selected where a provider supports it.
- **NEB and dual mode** require an SM89 GPU in this release. The RTX 4070 Ti is the physical reference. [Observed rates and measurement conditions](rtx-4070-ti.md).
- **GPU controls and telemetry** depend on the card and driver. The automatic fan target is configurable, and the core safety cutoff is above 80 °C. SmartTune remains in the Autotuning tab.

[Project website](https://xxfalaxx.github.io/Quartz-Miner/) · [Netlify mirror](https://pearl-noid-quantus-miner.netlify.app/) · [Report an issue](https://github.com/xxfalaxx/Quartz-Miner/issues/new/choose)
