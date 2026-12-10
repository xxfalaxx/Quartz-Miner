# Quartz Miner 2.1 for Windows x64

## Dashboard and configuration

- Local hashrate is a solid line for each coin, including separate Pearl and NEB/TESS charts in Dual. Short report gaps no longer look like dots; long gaps are left blank. The effective pool rate stays dashed and accepted shares remain small markers.
- The GPU table marks VRAM temperature green below 85 °C, yellow from 85 to 95 °C inclusive, and red above 95 °C. These colors do not set thermal limits.
- Add and name new overclock profiles without the old five-profile limit. Existing user profiles are retained when migrating settings.
- NOID's RPlant adapter distinguishes effective wallet hashrate for pooled and SOLO destinations. Some providers do not publish a wallet-specific rate; Quartz does not substitute the pool total.

The mining engines are unchanged by this dashboard release. No higher hashrate or improved efficiency is claimed.

**NEB network upgrade:** this build does not support combined Kepler+TESS jobs from NEB block **30,420**. From that height, use Pearl-only or another supported coin, not NEB-only or Pearl + NEB dual, until an updated miner is available. HeroMiners is listed for NEB on port 1120 (TCP/TLS, Pool/Solo), but the endpoints do not make the legacy engine compatible.

## Share RTT correction

Quartz now logs **Stratum RTT for accepted shares** on the supported mining paths. This fixes the blank RTT on Pearl with LuckyPool and on Pearl in Dual mode, and adds per-share RTT reporting to NOID and Quantus (QTC). Existing PearlHash and legacy NEB reporting is retained.

RTT measures the time from submitting a share to receiving that share's matching pool acknowledgment, not server ping or GPU computation time. Validated with local CPU loopback tests. This update does not change mining fees, GPU kernels or post-fork NEB compatibility.

## NOID and Quantus pool transports

- Added HeroMiners for Parano1d (NOID), in both Pool and Solo modes, with TCP or TLS on port 1115.
- Added documented TCP alternatives for Suprnova (NOID and QTC) and for HeroMiners, Kryptex and 2Miners (QTC). Existing TLS routes remain selectable; TLS failover stays on TLS.
- Validated route selection offline and the NOID HeroMiners Stratum subscription over both transports. No live shares were submitted. GPU engines and developer-fee destinations are unchanged.

## Pearl: selectable TCP and TLS

- Added TCP and TLS choices for HeroMiners and Kryptex in Pool and Solo, and for Peryn in Pool, on verified regions. Saved profiles keep their original effective transport and backups stay on the selected transport.
- LuckyPool Pearl remains on TCP; TLS certificate validation was not disabled. NEB routes and all mining engines are unchanged. Verified with offline routing, package-integrity and loopback failover tests; no live shares were submitted.

## TCP / TLS server filter

The server menu now shows TCP, TLS and both choices only where the selected pool and mode offer both transports. Filtering keeps the selected region when available and never applies a different destination automatically. Existing catalogs and mining engines are unchanged.

## HeroMiners NOID statistics

Quartz now reads Parano1d mining statistics and wallet balances from the HeroMiners API. The effective hashrate chart uses the selected mining mode instead of combining Pool and Solo. Pending rewards are shown in NOID; confirmed balance is displayed when the API reports it. Missing values are not treated as zero. Mining engines, fees and pool choices are unchanged.

## Backup servers in the panel

The backup selector is open by default below the main server on supported destinations. NOID backup choices preserve the selected pool, Solo/Pool mode and TCP/TLS protocol. The mining view distinguishes a standby backup from an active backup. Pool options, telemetry, fees and compute engines remain unchanged.

## Live NOID block transition

In a HeroMiners session, the operator reported that Parano1d (NOID) continued mining after a block change. This is not a NEB compatibility test.

## Install

Stop and close the previous version, then extract the full 2.1 ZIP into a separate folder. To migrate your own wallets, destinations and profiles, copy only the entire user-settings folder next to Quartz-Miner.Panel.exe. Do not mix executable or DLL files between versions. See the bundled [manual](https://github.com/xxfalaxx/Quartz-Miner/blob/main/USER-MANUAL.md).


Validation on one RTX 4070 Ti: Pearl pool accepted a share. A separate legacy Dual session was confirmed by the operator; it does not validate Dual after NEB block 30,420. Board idle and a cleared recovery journal were checked after Stop.
