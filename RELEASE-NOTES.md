# Quartz Miner 2.1 for Windows x64

## Dashboard and configuration

- Local hashrate is a solid line for each coin, including separate Pearl and NEB/TESS charts in Dual. Short report gaps no longer look like dots; long gaps are left blank. The effective pool rate stays dashed and accepted shares remain small markers.
- The GPU table marks VRAM temperature green below 85 °C, yellow from 85 to 95 °C inclusive, and red above 95 °C. These colors do not set thermal limits.
- Add and name new overclock profiles without the old five-profile limit. Existing user profiles are retained when migrating settings.
- NOID's RPlant adapter distinguishes effective wallet hashrate for pooled and SOLO destinations. Some providers do not publish a wallet-specific rate; Quartz does not substitute the pool total.

The mining engines are unchanged by this dashboard release. No higher hashrate or improved efficiency is claimed.

**NEB network upgrade:** this build does not support combined Kepler+TESS jobs from NEB block **30,420**. From that height, use Pearl-only or another supported coin, not NEB-only or Pearl + NEB dual, until an updated miner is available.

## Install

Stop and close the previous version, then extract the full 2.1 ZIP into a separate folder. To migrate your own wallets, destinations and profiles, copy only the entire user-settings folder next to Quartz-Miner.Panel.exe. Do not mix executable or DLL files between versions. See the bundled [manual](README.md).
