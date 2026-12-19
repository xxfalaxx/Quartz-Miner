# Quartz Miner 2.3.1

Windows x64 · NVIDIA CUDA · Public edition · **1% developer fee**

[Download the Windows ZIP](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.3.1/Quartz-Miner-v2.3.1-win-x64.zip) · [SHA-256](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v2.3.1/SHA256SUMS.txt) · [Release notes](RELEASE-NOTES.md) · [User manual](https://github.com/xxfalaxx/Quartz-Miner/blob/main/USER-MANUAL.md)

Quartz groups cards by model or by individual GPU. The panel shows local rates, pool readings and accepted shares separately. Select the destination, confirm the wallet and check which cards are selected before starting.

![Quartz 2.3.1 dashboard with demonstration data](quartz-2.3.1-dashboard.png)

## What changed in revision 2026121901

- **Pearl V3** retains B24 with 12 matrices. Proof tree preparation is enabled on eligible single-GPU HeroMiners SOLO jobs. `Pearl-R63.cmd` also enables phase logging. Submissions start in serial mode.
- **Accepted shares** show the target difficulty and effort when reported by the host. Effort compares local work with the expected work at that target. It does not predict the next share.
- **Session history** marks reconnects and keeps gaps between sessions. HeroMiners 6 h and 24 h rates use the selected mining mode and matching periods. A dash means that the data cannot be established.
- **Updates** use `quartz-update-v1.json` to identify the public revision and SHA-256 checksums of the panel and ZIP. Download the ZIP to install Quartz. You do not need to copy the JSON file.
- **GPU controls** include selection by model and individual card, live adjustments, separate memory and fan resets, and a full factory reset. Check the log for driver or permission errors and verify the resulting clocks under load.
- **NEB** includes the two-slot supervisor, Warp8 and the Warp2 fallback. Keep memory at factory settings for NEB and Dual.

### Public Pearl V3 chart

The public edition budgets 30 seconds of developer mining for 2,970 seconds of connected primary work. Unused credit carries across sessions. A restart can temporarily lower the first local rate because the worker prepares a new job. A gold marker identifies that return. By default the local line separates the first positive sample received within 60 seconds of the return. Select **Include fee restarts** (Spanish **Incluir retornos de comisión**) to see it in the line. An empty interval means there is no plotted measurement. Zeros, ordinary reconnects and later drops remain visible. The log, the session average and the effective wallet rate remain unchanged. The chart option has no effect on work allocation or fees.

### Earlier local test of preparation after a job change

On one RTX 4070 Ti, the median time from a simulated job announcement to the first completed local submission fell from **122.05 to 113.39 ms**. Search throughput was essentially unchanged at **149.13 and 149.17 TH/s**. The test used the same B24 kernel and a low synthetic target. See [test details and limitations](RELEASE-NOTES.md). Pool latency, earnings and block probability remain unmeasured for R63.

## NVIDIA GPU compatibility

Windows x64 and a compatible NVIDIA driver are required. The Windows runtime is bundled. Support varies by algorithm, card and driver. The R63 measurement applies to the RTX 4070 Ti only.

| Route | Status in this build |
| --- | --- |
| Pearl V3 | B24 on eligible Ada GPUs. Single-GPU preparation on eligible SOLO jobs. |
| Quantus | Existing search kernel retained. |
| Parano1d | Check your provider. HeroMiners SOLO failed the local nonce compatibility check in the last trial. |
| NEB and Pearl + NEB Dual | Experimental. Verify accepted work for each coin separately. |
| Pearl V4 FP8 | Excluded from this distribution. See the security note below. |

## Security note

This distribution omits the experimental Pearl V4 gateway and its launch path. Microsoft Defender flagged the gateway in a pre-release build. Its classification remains under review. Use a fresh folder, keep antivirus protection enabled and do not restore quarantined files.

## Install or upgrade

1. Stop mining, check GPU restoration and close the previous version. Back up your settings.
2. Compare the output of `Get-FileHash .\Quartz-Miner-v2.3.1-win-x64.zip -Algorithm SHA256` with the release checksum. Extract the entire archive into a fresh folder.
3. To migrate your settings, copy only the previous `user-settings` folder next to `Quartz-Miner.Panel.exe` before launch. Skip this step for a clean setup.
4. Open `Quartz-Miner.Panel.exe` or the optional phase logging launcher. Review the wallet, pool, mode, GPU selection and clocks. Hardware controls may require administrator privileges. Avoid simultaneous clock controls from other applications.

The public edition budgets 1% of active mining time for developer work. Pool fees are separate. Individual sessions and share counts can differ from this long-run ratio.

![Quartz 2.3.1 GPU selection and overclock controls with demonstration data](quartz-2.3.1-gpu-oc.png)

Both screenshots use demonstration data. [Project website](https://xxfalaxx.github.io/Quartz-Miner/) · [Report an issue](https://github.com/xxfalaxx/Quartz-Miner/issues)
