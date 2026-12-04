# Quartz Miner 2.0

<img src="images/logo.png" alt="Quartz-Miner logo" width="30%">

Quartz Miner is a Windows x64 NVIDIA CUDA miner for **Pearl V3 (PRL)**, **Parano1d (NOID)**, **Quantus (QTC)** and **Neural Engine Byte (NEB)**. The Titanium panel supports separate GPU groups and Pearl + NEB/TESS dual mining on one supported Ada GPU. The fixed developer fee is 1% of connected mining time.

**[Download the Windows x64 ZIP](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.0/Quartz-Miner-v2.0-win-x64.zip)** · [SHA-256](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.0/SHA256SUMS.txt) · [Release notes](https://github.com/xxfalaxx/Quartz-Miner/releases/tag/v2.0) · [User manual](USER-MANUAL.md)

![Quartz Miner 2.0 dual Dashboard with simulated data](images/quartz-2.0-dual-dashboard.png)

## How to start Pearl + NEB/TESS

[Dual setup screenshot](images/quartz-2.0-dual-setup.png)

1. In **Pools & destinations**, select **Dual · Pearl V3 + NEB/TESS…** and select one supported SM89 GPU. Leave separate Multicoin groups off for this mode.
2. Enter your Pearl wallet or supported pool identity and your NEB wallet. Select a separate server for each coin. Each coin can use a different pool operator and mining mode.
3. Select **Start dual**. The Pool sidebar displays both connections. Shares, difficulties, pings, charts and candidate counts are labeled by coin.
4. Select **Stop** to end both workers.

The two workers share one GPU. NEB works on TESS jobs and Pearl uses the board during Kepler or when no eligible NEB work is available. The NEB dual efficiency reading uses its work and total sampled board energy over the same window, including standby. Rates in TH/s and MH/s describe different work and should be read independently.

## Built-in pools by coin

| Coin | Selectable pools |
| --- | --- |
| Pearl V3 (PRL) | LuckyPool, 2Miners, HeroMiners, Kryptex, PearlHash, PearlFortune, Peryn.ai |
| Quantus (QTC) | HeroMiners, Kryptex, 2Miners, Suprnova, Qelvpool, InnovLab, LuckyPool |
| Parano1d (NOID) | RPlant, Suprnova, InnovLab, TazMining, LuckyPool |
| Neural Engine Byte (NEB) | 2Miners, AethelBlock, BaikalMine, Cryo Pool, FoglePool, HimPool, InnovLab, ION Pool, KoboldPool, LuckyPool, PearlHash, Rabid Pool, Rellik Pool (beta), Suprnova, VeinPool |

In dual mode, choose the pool, regional server, payout address and mining mode independently for each coin. For example, run PRL in Pool mode on HeroMiners and NEB in SOLO mode on Rabid Pool (neb.rabidmining.com:3471). Open Edit dual destinations to change the active setup. Pool and SOLO availability varies by provider.

## Upgrade from 1.1

Stop mining and close 1.1. Extract 2.0 into a separate folder. To keep your destinations, wallets and overclock profiles, copy only the **user-settings** folder alongside the new **Quartz-Miner.Panel.exe** before opening it. For clean settings, leave it empty. Launch the new panel and approve Windows administrator access.

## Mining and validation

- **Pearl V3** uses B24 on eligible Ada cards. Existing native compatibility routes for eligible RTX 30, RTX 50, Hopper and Blackwell cards remain available. Pearl V4/FP8 is a local development path.
- **NOID and Quantus** keep their existing launch routes. Pool or Solo can be selected where a provider supports it.
- **NEB and dual mode** require an SM89 GPU in this release. The RTX 4070 Ti is the physical reference. [Observed rates and measurement conditions](rtx-4070-ti.md).
- **GPU controls and telemetry** depend on the card and driver. The automatic fan target is configurable, and the core safety cutoff is above 80 °C. SmartTune remains in the Autotuning tab.

[Project website](https://xxfalaxx.github.io/Quartz-Miner/) · [Netlify mirror](https://pearl-noid-quantus-miner.netlify.app/) · [Report an issue](https://github.com/xxfalaxx/Quartz-Miner/issues/new/choose)
