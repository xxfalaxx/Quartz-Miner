# Quartz-Miner v1.0.12 FIX

## Latest FIX â€” live dashboard and GPU recovery

- The card for the coin currently mining shows a steady Mining badge. Stopping or disconnecting clears the affected live readings.
- Public balances for PRL, NOID and QTC use compact labels for confirmed and pending amounts. Hover for full labels. The panel preserves the amounts when you switch languages.
- The panel lets the driver settle after Stop before confirming GPU restoration. Per-GPU hashrate, board power and efficiency are refreshed from the running session.
- Windows users should run Quartz-Miner.Panel.exe as administrator. For external voltage control, apply and save the GPU's V/F curve in MSI Afterburner first and confirm the measured voltage under load.

### Validation and limits

The fresh ZIP passed CPU panel checks in English, Spanish, Portuguese, Russian and Chinese. A short RTX 4070 Ti test with the same packaged engines received one accepted share per coin (Pearl V3 and Quantus on HeroMiners, NOID on RPlant) and restored GPU settings after each stop. RTX 50 physical testing, independent simultaneous mining of different coins, arbitrary live voltage changes and long-duration qualification are pending. Pearl V4/FP8 Ada remains experimental and disabled for public mining.

Extract the Windows x64 ZIP into its own folder. New installations start with blank mining identities and no saved destinations or GPU profiles. Keep `user-settings` when updating in place. The developer fee is 1% of connected primary mining time.

**Windows ZIP SHA-256:** `1f935276e5a28a467ee05889820d321d0e2e813ed8e3e03e10f9089f2668a430`

[Download ZIP](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.0.12/Quartz-Miner-v1.0.12-win-x64-FIX.zip) Â· [SHA256SUMS.txt](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.0.12/SHA256SUMS.txt) Â· [Project website](https://xxfalaxx.github.io/Quartz-Miner/)
