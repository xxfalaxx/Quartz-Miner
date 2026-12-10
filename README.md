# Quartz Miner 2.1

<img src="images/logo.png" alt="Quartz-Miner logo" width="30%">

Quartz Miner is a Windows x64 NVIDIA CUDA miner for **Pearl V3 (PRL)**, **Parano1d (NOID)** and **Quantus (QTC)**. The Titanium panel supports separate GPU groups. Legacy Neural Engine Byte (NEB) and Dual controls remain in the interface but are not compatible with current NEB jobs. The fixed developer fee is 1% of connected mining time.

**[Download the Windows x64 ZIP](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.1/Quartz-Miner-v2.1-win-x64.zip)** · [SHA-256](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.1/SHA256SUMS.txt) · [Release notes](https://github.com/xxfalaxx/Quartz-Miner/releases/tag/v2.1) · [User manual](USER-MANUAL.md)

## What's new in 2.1

- **Parano1d on HeroMiners:** Pool and Solo on port 1115, with TCP or TLS. In a live HeroMiners session the operator reported that NOID continued mining after a block change. HeroMiners wallet statistics show effective hashrate for the selected mode and pool balances when reported.
- **Transport and backup:** filter servers by TCP, TLS or both on compatible destinations. The backup selector opens below the primary server on supported destinations. NOID backup stays in the same pool, mode and transport, and the Mining view shows standby or active backup.
- **Accepted-share RTT:** on supported paths, the log reports the time from share submission to its matching Stratum acknowledgment. This is separate from network ping and GPU time.

- **Hashrate charts:** solid lines for the miner's local rate, dashed lines for the pool's effective wallet rate, and dots for accepted shares. In Dual, Pearl and NEB/TESS have separate charts.
- **Pool dashboards:** NOID on RPlant distinguishes Pool and SOLO wallet rates. Where a pool does not provide a wallet rate, Quartz leaves it unavailable instead of substituting the pool total.
- **GPU controls:** create and name OC profiles without the old five-profile limit. VRAM temperatures are green below 85 °C, yellow from 85 to 95 °C inclusive, and red above 95 °C. These colors do not change the thermal cutoff.
- **Mining engines are unchanged.** This release makes no hashrate or efficiency improvement claim.

> **NEB network upgrade:** Quartz 2.1 does not support combined Kepler+TESS jobs from NEB block **30,420**. From that height, use Pearl-only or another supported coin instead of NEB-only or Pearl + NEB Dual until a compatible build is available. The listed HeroMiners NEB endpoints (port 1120, TCP/TLS, Pool/Solo) do not change this limit.

## Quartz 2.1 screenshots

The screenshots below use demonstration data, not live wallets or benchmarks.

![Quartz 2.1 Dual dashboard showing the two local and effective pool hashrate charts](images/quartz-2.1-dual-dashboard.png)

| First-time setup | GPU and OC profiles |
| --- | --- |
| [![First-time setup wizard and pool configuration](images/quartz-2.1-first-setup.png)](images/quartz-2.1-first-setup.png) | [![GPU settings, saved OC profiles and thermal controls](images/quartz-2.1-gpu-oc.png)](images/quartz-2.1-gpu-oc.png) |

| Dual setup editor | Applied Dual destinations |
| --- | --- |
| [![Separate pool, server and wallet fields for Pearl and NEB](images/quartz-2.1-dual-setup.png)](images/quartz-2.1-dual-setup.png) | [![Saved Pearl and NEB destinations shown separately](images/quartz-2.1-dual-destinations.png)](images/quartz-2.1-dual-destinations.png) |

## Historical: Pearl + NEB/TESS setup

> These instructions are retained as a reference for the legacy NEB job format. Do not start NEB-only or Pearl + NEB Dual on the upgraded NEB network with v2.1.

1. In **Pools & destinations**, select **Dual · Pearl V3 + NEB/TESS…** and select one supported SM89 GPU. Leave separate Multicoin groups off for this mode.
2. Enter your Pearl wallet or supported pool identity and your NEB wallet. Select a separate server for each coin. Each coin can use a different pool operator and mining mode.
3. Select **Apply destinations** to save both routes. Then select **Start** in Mining, or **Start dual** in Pools & destinations. The panel shows each coin's connection, shares and hashrate separately.
4. Select **Stop** to end both workers.

The two workers share one GPU. NEB works on TESS jobs and Pearl uses the board during Kepler or when no eligible NEB work is available. The NEB dual efficiency reading uses its work and total sampled board energy over the same window, including standby. Rates in TH/s and MH/s describe different work and should be read independently.

<details>
<summary>Historical Quartz 2.0 screenshots from a live dual session</summary>

These Quartz 2.0 screenshots were taken during a Pearl + NEB/TESS session on an RTX 4070 Ti. They show the earlier interface, not the current 2.1 layout.

![Quartz Miner showing Pearl and NEB marked Mining](images/quartz-2.0-live-dual-coins.png)

Both coins are enabled. When NEB is waiting for its next TESS job, its card retains the last active rate.

![Dual destination editor with HeroMiners Pool selected for Pearl and Rabid Pool Solo selected for NEB](images/quartz-2.0-live-dual-pool-editor.png)

In **Pools & destinations → Edit dual destinations**, choose a pool and a mode separately for each coin. This session uses HeroMiners in Pool mode for PRL and Rabid Pool in SOLO mode for NEB.

![Connected pools with separate PRL and NEB difficulties and pings](images/quartz-2.0-live-dual-connections.png)

Check the sidebar for both connections, each pool's assigned share difficulty and its current ping.

</details>

## Built-in pools by coin

| Coin | Selectable pools |
| --- | --- |
| Pearl V3 (PRL) | LuckyPool, 2Miners, HeroMiners, Kryptex, PearlHash, PearlFortune, Peryn.ai |
| Quantus (QTC) | HeroMiners, Kryptex, 2Miners, Suprnova, Qelvpool, InnovLab, LuckyPool |
| Parano1d (NOID) | RPlant, Suprnova, InnovLab, TazMining, LuckyPool, HeroMiners |
| Neural Engine Byte (NEB, legacy only) | 2Miners, AethelBlock, BaikalMine, Cryo Pool, FoglePool, HeroMiners, HimPool, InnovLab, ION Pool, KoboldPool, LuckyPool, PearlHash, Rabid Pool, Rellik Pool (beta), Suprnova, VeinPool |

Pool and Solo availability varies by provider. Legacy Dual let each coin use a separate pool, regional server and payout address; it is not supported on current NEB jobs.

## Upgrade from an earlier version

Stop mining and close the previous version. Extract 2.1 into a separate folder. To keep your destinations, wallets and overclock profiles, copy only the **user-settings** folder alongside the new **Quartz-Miner.Panel.exe** before opening it. For clean settings, leave it empty. Launch the new panel and approve Windows administrator access.

## Mining and validation

- **Pearl V3** uses B24 on eligible Ada cards. Existing native compatibility routes for eligible RTX 30, RTX 50, Hopper and Blackwell cards remain available. Pearl V4/FP8 is a local development path.
- **NOID and Quantus** keep their existing launch routes. Pool or Solo can be selected where a provider supports it.
- **NEB and Dual** hardware figures describe legacy or experimental testing, not current mainnet compatibility in v2.1. [RTX 4070 Ti measurements and conditions](rtx-4070-ti.md).
- **GPU controls and telemetry** depend on the card and driver. The automatic fan target is configurable, and the core safety cutoff is above 80 °C. SmartTune remains in the Autotuning tab.

[Project website](https://xxfalaxx.github.io/Quartz-Miner/) · [Netlify mirror (2.0)](https://pearl-noid-quantus-miner.netlify.app/) · [Report an issue](https://github.com/xxfalaxx/Quartz-Miner/issues/new/choose)
