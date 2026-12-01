# Quartz Miner 1.1

<img src="images/logo.png" alt="Quartz-Miner logo" width="30%">

Quartz Miner 1.1 is a Windows x64 NVIDIA CUDA miner for Pearl V3 (PRL), Parano1d (NOID) and Quantus (QTC). The Titanium panel keeps each coin's wallet and server separate. The developer fee is 1% of connected mining time.

**[Download the Windows x64 ZIP](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.1/Quartz-Miner-1.1-Windows-x64.zip)** · [SHA-256](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.1/SHA256SUMS.txt) · [Release notes](https://github.com/xxfalaxx/Quartz-Miner/releases/tag/v1.1) · [Project website](https://xxfalaxx.github.io/Quartz-Miner/)

| Coin | Public mining route | Hardware validation |
| --- | --- | --- |
| Pearl V3 | B24 on RTX 40; compatible NVIDIA models use their own native image | RTX 4070 Ti and RTX 4080 SUPER, including Rust and accepted pool shares in earlier tests |
| NOID | RPlant, Suprnova, InnovLab, TazMining, GB Pool and LuckyPool | RTX 4070 Ti, Rust-checked work and accepted pool shares |
| Quantus | HeroMiners, Kryptex, 2Miners, Suprnova, Qelvpool, InnovLab and LuckyPool | RTX 4070 Ti, Rust-checked work and accepted pool shares |

Other native targets for NOID and Quantus have offline build coverage. Tests on additional physical GPU models, including RTX 50, are pending.

## Pearl V4 / FP8 development status

The ZIP includes an optional offline V4 search tool and a regtest job under v4-local/. Its README gives the command for a verified 512-candidate run on the RTX 4070 Ti. Quartz integrates experimental V4 job and GPU routing. In local PearlGateway tests, a factory-profile RTX 4070 Ti computed fresh FP8 tickets for V4 jobs. Rust verified each proof before submission and the receiving service verified the same bytes. When the job changed during CUDA execution, Quartz withheld the superseded proof and sent only the current one.

**For Pearl, the public ZIP mines V3.** B24 remains the production engine for eligible Ada GPUs. FP8 Ada is disabled in production pending Pearl profile admission and validation with a compatible testnet pool. Local gateway results do not establish mainnet or pool support. RTX 50 hardware testing is pending.

## NVIDIA GPU compatibility

The table below covers Pearl V3.

| GPU family | Engine in 1.1 | Validation |
| --- | --- | --- |
| **RTX 4070 Ti and RTX 4080 SUPER** | Optimized B24 (Ada SM 8.9) | Both models tested on hardware with Rust-verified work and accepted Pearl V3 pool shares |
| **Other RTX 40 and Ada workstation GPUs** | Optimized B24 (Ada SM 8.9) | Physical testing on other models is pending. Quartz checks each unqualified card locally before pool mining |
| **Ampere RTX 30 and Ampere workstation GPUs** | Native CUDA compatibility mode | Driver and device checks apply. Physical Ampere testing is pending |
| **RTX 50 and Blackwell workstation GPUs** | V3 native CUDA compatibility mode | Driver and device checks apply. RTX 50 has not been tested on hardware. V4 on RTX 50 is not qualified |
| **NVIDIA H100 and H200 (Hopper SM 9.0)** | Pearl V3 CUDA compatibility mode | Reported working in V3. Per-model driver and pool receipts are pending |
| **Other Hopper and Blackwell data center GPUs** | Pearl V3 CUDA compatibility mode with a supported Windows driver | Device qualification is pending |
| **RTX 2050 and RTX 3050 Laptop GPUs reporting 8.6** | Ampere compatibility | Local Rust preflight required; physical and pool tests pending |
| **RTX 3050 A Laptop GPU reporting 8.9** | Native Ada B24 | Local Rust preflight required; physical and pool tests pending |
| **Turing RTX 20 (7.5), GTX, AMD and Intel** | Unsupported in this release | The packaged engine requires an Ampere-class CUDA device or later |

Quartz selects the CUDA image by each GPU’s PCI address. In a mixed rig, Ada GPUs keep the optimized B24 kernel while eligible Ampere, Hopper and Blackwell GPUs use the compatibility image. The panel verifies work from each compatibility GPU against Rust before starting pool mining. GPUs in a Pearl group share its Stratum connection. NOID and Quantus groups keep their own sessions.

**Mixed-rig test coverage.** A local Stratum test loaded both images on two physical Ada cards. The RTX 4080 SUPER ran B24 and the RTX 4070 Ti was deliberately assigned the compatibility image. An independent Rust verifier accepted 12 distinct proofs across the two cards. Physical rigs combining different GPU generations are still awaiting testing. [NVIDIA GPU compute capabilities](https://developer.nvidia.com/cuda/gpus)

Autotuning is available on the two qualified models. Clock, fan, voltage and power controls depend on the individual card and driver.

## Multicoin mining and expanded pool support

- In **Pools & destinations**, enable **Multicoin**, then configure and apply one destination per coin.
- Assign each GPU to one coin group. Select one or more groups to start or stop. First unassign a GPU from its current group if you plan to move it.
- The dashboard shows active coin badges and per-GPU hashrate and efficiency. Manual pools and named destination profiles are available for each coin. SOLO remains opt-in where supported.
- First-job decoding was verified for the added built-in pools. Accepted-share tests for this ZIP covered Pearl and Quantus on HeroMiners and NOID on RPlant.

The current 1.1 ZIP passed clean-start, accepted-share, Stop and restart checks on a single **RTX 4070 Ti** with NVIDIA driver **621.47**. Pearl V3 B24 and Quantus received accepted shares on HeroMiners. NOID received an accepted share on RPlant. Each session displayed rate and efficiency, cleared live readings after Stop and restored automatic fan control. The test used factory clocks and power, with temporary fan targets of 70% for Pearl and 90% for NOID and Quantus. Physical multi-GPU and RTX 50 qualification are pending. [Release notes](https://github.com/xxfalaxx/Quartz-Miner/releases/tag/v1.1)

## What's new in Quartz Miner 1.1

- The performance chart plots local and effective pool hashrate with separate peaks and averages.
- The HeroMiners Pearl PPS+ wallet card shows credited share earnings and maturing rounds.

- The Titanium dashboard displays local hashrate on each active coin card, including simultaneous mining groups. Pearl V3 uses TH/s. Quantus and NOID use MH/s.
- The Quantus CPU verifier reuses the prepared header and nonce prefix when checking candidates from the same job. The exact verifier matched 4,288 differential cases. The timings apply to CPU verification.
- An optional local Pearl V4/FP8 diagnostic for the RTX 4070 Ti includes resident GPU quantization, a reproducible job fixture and Rust verification. On the recorded regtest workload the local search improved from 9,847 to 16,956 candidates/s and from 611 to 925 candidates per GPU board joule. CPU power and certificate generation are outside that measurement. See v4-local/README.md. Public-pool V4 qualification and native Ada consensus approval remain pending.
- The existing Pearl V3 B24 path, pool identities, fixed 1% developer fee and user-settings directory retain the public 1.0 behavior. New physical performance checks cover the RTX 4070 Ti. RTX 50 physical qualification remains pending.

The offline FP8 diagnostic reuses the authenticated B operand and fixed noise within one job. In eight matched RTX 4070 Ti regtest windows at 810 MHz memory, the prepared verifier processed 19,863 candidates/s at 24.11 W of GPU board power, up from 16,733 candidates/s at 22.97 W. Efficiency rose from 728 to 824 candidates per board joule. Rust checked every winner, the audited outputs matched, and a fresh local node accepted the resulting certificate. These figures describe the offline V4 diagnostic.

The local V4 diagnostic prepares at most one batch ahead and discards a prepared batch whenever the requested seed no longer matches. On the RTX 4070 Ti at 810 MHz memory, eight matched windows produced identical tickets, raising throughput from 19,308 to 20,391 candidates/s and efficiency from 809 to 840 candidates per GPU board joule.

### GPU controls from 1.0

- Titanium opens maximized and can be restored to a resizable window.
- Enter core, VRAM, power, fan and voltage in GPU / Overclock. The stopped and live apply buttons use the fields shown. **Apply to all compatible GPUs** also supports live application when all targeted cards are active. GPU model selection, named profiles, thermal controls, and Start and Stop remain available.
- Confirmed field readings blink briefly. Orange means pending verification or a reported power limit. Green confirms the measurement, and red indicates a rejected or out-of-range value.
- When NVIDIA reports a user-applied power cap, Quartz shows the actual core frequency and keeps the mining session running. Voltage and thermal protection still apply.
- On the RTX 4070 Ti with NVIDIA Studio 621.40, the panel can use native V/F settings at 405 MHz memory for the qualified 890 and 900 mV profiles. NVIDIA clock bins can round the request; a 2600 MHz request ran at 2595 MHz without a restrictive cap.

### Validation

The packaged 1.1 panel passed clean-start, saved profile, manual pool, per-coin rate and selective-stop checks with simulated GPU groups. On one physical RTX 4070 Ti the local V4 tool found five hits in 512 candidates. The fast and audited runs selected seed 488454 and produced the same witness as the certified local fixture. The three compiled fee destinations authorized over TLS and supplied compatible work. This connectivity check did not submit fee shares.

The preceding 1.0 release passed the three coin selectors, package integrity, log copying, per-coin profiles, saved OC settings, and blank first-start settings. The RTX 4070 Ti completed Pearl V3 B24 local checks at 120 W before start and after a live core change, with 405 MHz memory and factory restoration. The previous public build also passed cold start, a 120 W live change, stop and restart in the three pool routes on the RTX 4070 Ti. RPlant accepted a NOID share and HeroMiners accepted a Quantus share in the short sessions. Pearl V3 passed the live work and offline verification checks. The latest captures are from the clean panel and use isolated demonstration data. RTX 50 hardware qualification is pending.

## Download Quartz Miner for Windows

1. Download [Quartz Miner 1.1](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.1/Quartz-Miner-1.1-Windows-x64.zip) and [SHA256SUMS.txt](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.1/SHA256SUMS.txt). Compare the archive hash with the published SHA-256. The current ZIP is `b789972475771848ae04411f1fef27cfad8cda4c6037e82c2f8dc75912774b75`.
2. Extract the entire ZIP to a local folder and open `Quartz-Miner.Panel.exe`. The package includes its .NET and Visual C++ runtimes. When Windows requests elevation, GPU controls use the administrator context.
3. Open **Mining destination**, select a pool and server, and enter the receiving address for the selected coin or a supported Pearl mining username. Apply the destination and give it a name if you want to save it. A fresh installation starts with blank account fields and no saved destinations or GPU profiles.
4. Choose your GPUs on the **Dashboard**. For Pearl, run **Local test**, then **Start**. Use **GPU / Overclock** for per-card settings, model groups and thermal limits. With mining stopped, use **Reset GPU** to restore the selected card's factory settings. Saved profiles remain available.
5. Use **Stop** before closing the panel. The panel attempts to restore settings it applied for the mining session.

Windows x64 and a supported NVIDIA display driver are required. The current 1.1 package was validated on driver 621.47. NVIDIA driver branch R620 or later is recommended for the included CUDA 13.5 images. Normal mining uses the bundled runtimes and requires no CUDA Toolkit, Python, Rust, or separate .NET installation. The optional external voltage-curve control requires a compatible MSI Afterburner installation on cards without native calibrated voltage controls. [CUDA driver requirements](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/)

## Create a Pearl wallet

1. Download the Windows installer from [Pearl Research Labs' official desktop wallet release](https://github.com/pearl-research-labs/pearl/releases/tag/pearl-wallet-v3.0.0).
2. Open the wallet, create a new wallet, and follow the official guide to [back up your recovery phrase](https://help.pearlresearch.ai/hc/en-us/articles/49188981821457-Backing-up-your-wallet). Keep the phrase offline.
3. Copy a Pearl mainnet receiving address (typically `prl1p…`) and paste only that public address into **Mining destination**. If your pool uses a mining account instead, use the account format it specifies.

Use the [official Pearl block explorer](https://explorer.pearlresearch.ai/) to check a public address or block. Quartz-Miner never needs your recovery phrase or private keys.

## Pearl spot markets

- [SafeTrade · PEARL/USDT](https://safetrade.com/exchange/PEARL-USDT)
- [BigONE · PEARL/USDT](https://big.one/en/trade/PEARL-USDT)
- [Gate · PEARL/USDT](https://www.gate.com/trade/PEARL_USDT)

Look for Pearl Research Labs' **PEARL** asset. Some exchanges previously used **PRL**, which can also refer to a different asset. Check native Pearl deposit and withdrawal availability for your account before transferring.

## Developer fee

The panel shows **1% Dev-Fee**. Quartz schedules up to 30 seconds of developer mining after accruing 49 minutes 30 seconds of connected primary mining. Pool charges are separate. The developer fee applies to connected pool mining. Local tests carry no fee.

## Titanium panel

The first two images show the published 1.1 panel with simulated readings.

![Titanium 1.1 dashboard with local and effective pool hashrate](images/titanium-1.1-performance.png)

![Pearl PPS+ wallet display showing pending payout and share earnings](images/titanium-1.1-pearl-pps.png)

### Additional panel views

![Multicoin GPU assignments and manual pool configuration](images/pools-multicoin.png)

![Titanium dashboard with Pearl V3, NOID and Quantus, per-GPU hashrate and efficiency](titanium-dashboard.png)

The two detail images use simulated data to show the current Mining indicator and the compact public balance sidebar.

![Quantus with the active Mining indicator](titanium-active-coin.png)

![Compact public balances with confirmed and pending readings for the three coins](titanium-public-balances.png)

![GPU and overclock controls for cards and model groups](titanium-overclock.png)

![NOID mining destination on RPlant over TLS](titanium-rplant.png)

![Quantus mining destination on HeroMiners over TLS](titanium-herominers.png)

## Report a problem

Use [Issues → New issue](https://github.com/xxfalaxx/Quartz-Miner/issues/new/choose) and select **Bug report**. Include the release version, GPU model, NVIDIA driver and the steps to reproduce. Remove mining accounts, wallet addresses, credentials and private paths from attachments.


## MSI Afterburner voltage curve and overclocking

1. In MSI Afterburner, select the GPU, adjust its voltage/frequency (V/F) curve, **apply it and save the profile**.
2. In Quartz-Miner, select the same GPU and apply the desired overclock values. Use the stopped or live apply button as appropriate.
3. While mining, verify actual core and memory clocks, voltage, power and temperature. Entering a target does not guarantee the voltage under load.

Use MSI Afterburner for external curve editing when the native profile is unavailable. Apply the requested settings from GPU / Overclock and confirm measured voltage under load.


