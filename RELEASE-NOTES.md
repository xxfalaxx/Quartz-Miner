# Quartz Miner 2.3.1 · Windows x64

The public build includes a 1% developer fee. Download the ZIP and SHA256SUMS.txt from [v2.3.1](https://github.com/xxfalaxx/Quartz-Miner/releases/tag/v2.3.1). Extract the ZIP to a new folder. Back up your settings before migrating.

## Pearl V3

B24 with 12 matrices remains the default. The optional `Pearl-R63.cmd` launcher enables proof tree preparation and phase logging for one compatible GPU on HeroMiners SOLO. Close Quartz and reopen the standard panel to return to the default. The number of in-flight submissions starts at one.

A local A/B test of the Pearl engine used one RTX 4070 Ti, a 2640 MHz target, 910 mV, 405 MHz memory and a 95% fan target. Both versions ran the same work in forward and reverse order. A simulated Stratum endpoint and a low target produced frequent solutions. All 77 distinct proof hashes matched across the tested configurations.

| Local measurement | R58, 12 matrices | R63, 12 matrices |
| --- | ---: | ---: |
| Job change to first batch, median | 110.97 ms | 110.99 ms |
| Job change to first completed write, median | 122.05 ms | 113.39 ms |
| Solution to completed write, median | 10.80 ms | 2.33 ms |
| Search rate | 149.13 TH/s | 149.17 TH/s |
| Estimated energy efficiency | 1.054 TH/J | 1.049 TH/J |

The first-write comparison covers 12 job changes per configuration in the test build. The measurements predate the removal of the experimental V4 gateway. The final public package has been checked offline. Short power windows and sensor lag leave the efficiency change unresolved. Smaller batches reduced throughput. These results do not establish an improvement in network RTT, effective pool rate or blocks found.

## Panel and other routes

- Select cards individually or group matching models. Check the per-card status after applying or resetting clocks, memory or fan control.
- The NEB package includes a two-slot supervisor and Warp8 with a Warp2 fallback. NEB and Dual remain experimental. Use factory memory clocks on both.
- Quantus keeps the established kernel. Parano1d on HeroMiners SOLO still needs a compatible session nonce prefix. The experimental Pearl V4 package and its launch path have been removed from this distribution. Microsoft Defender flagged the pre-release gateway as Trojan:Win32/Bearfoos.A!ml. The cause remains unconfirmed. Keep protection enabled and install in a new directory.
- The public fee is time-based. Live transitions for all providers and hardware combinations have not been independently verified.

See [the setup guide](README.md) for the controls and screenshots.
