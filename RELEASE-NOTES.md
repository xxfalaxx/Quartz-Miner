# Quartz Miner 1.0

Windows x64 release for NVIDIA CUDA, with Pearl V3 (PRL), Parano1d (NOID) and Quantus (QTC) in the Titanium panel. Each coin keeps its own destination. The developer fee is 1% of connected mining time.

## What's new in Quartz Miner 1.0

- Titanium opens maximized and can be restored to a resizable window.
- Enter core, VRAM, power, fan and voltage in GPU / Overclock. The stopped and live apply buttons use the fields shown. **Apply to all compatible GPUs** also supports live application when all targeted cards are active. GPU model selection, named profiles, thermal controls, and Start and Stop remain available.
- Confirmed field readings blink briefly. Orange means pending verification or a reported power limit. Green confirms the measurement, and red indicates a rejected or out-of-range value.
- When NVIDIA reports a user-applied power cap, Quartz shows the actual core frequency and keeps the mining session running. Voltage and thermal protection still apply.
- On the RTX 4070 Ti with NVIDIA Studio 621.40, the panel can use native V/F settings at 405 MHz memory for the qualified 890 and 900 mV profiles. NVIDIA clock bins can round the request; a 2600 MHz request ran at 2595 MHz without a restrictive cap.

### Validation

The clean Windows ZIP passed the three coin selectors, package integrity, log copying, per-coin profiles, saved OC settings, and blank first-start settings. The RTX 4070 Ti completed Pearl V3 B24 local checks at 120 W before start and after a live core change, with 405 MHz memory and factory restoration. The exact panel and engines also passed cold start, a 120 W live change, stop and restart in the three pool routes on the RTX 4070 Ti. RPlant accepted a NOID share and HeroMiners accepted a Quantus share in the short sessions. Pearl V3 passed the live work and offline verification checks. The latest captures are from the clean panel and use isolated demonstration data. The engine binaries are the same as in the previous public ZIP. RTX 50 hardware qualification is pending.

## Download and verify

Extract the full archive and run **Quartz-Miner.Panel.exe**. Windows administrator approval is required for GPU tuning. Fresh installs start with blank mining identities and no saved destinations or tuning profiles. Keep the installation's `user-settings` folder when updating in place.

Windows ZIP SHA-256 `cb2836e8ef15859a21dad602f04cf4d46b16810f39f22fa62eb5de0992709d64`

[Download Windows ZIP](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.0.12/Quartz-Miner-v1.0.12-win-x64-FIX.zip) · [SHA-256](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.0.12/SHA256SUMS.txt) · [Project website](https://xxfalaxx.github.io/Quartz-Miner/) · [Report a bug](https://github.com/xxfalaxx/Quartz-Miner/issues/new/choose)
