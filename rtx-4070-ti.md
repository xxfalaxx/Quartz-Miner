# Quartz Miner performance examples on one NVIDIA GeForce RTX 4070 Ti

Each row identifies its measurement window. Actual rates depend on the block, GPU settings and pool difficulty. The NEB network alternates Kepler and TESS. Quartz dual switches GPU work between Pearl and TESS while keeping both destinations configured.

| Workload | Observed throughput | Measurement |
| --- | ---: | --- |
| Pearl V3 (B24) | 155.65 TH/s | Local panel reading while mining on HeroMiners. One share was subsequently accepted. |
| NOID | 91.30 MH/s | Local panel reading on RPlant. One accepted share in the functional test. |
| Quantus | 464.37 MH/s | Local panel reading on HeroMiners. One accepted share in the functional test. |
| NEB, Kepler | 324.60 MH/s, 139.18 W | New kernel. Matched offline GPU replay, including preparation and verification. Baseline 314.91 MH/s at 136.97 W. |
| NEB, TESS | 2,817.93 MH/s, 150.32 W | New kernel. Matched offline GPU replay, including preparation and verification. Baseline 2,771.53 MH/s at 149.69 W. |
| NEB, previous kernel on 2Miners | 173.17 MH/s Kepler, 2,855.42 MH/s TESS | Each rate uses the time its network slot was active. Five-minute pool trial, 146.69 W overall. |
| Dual Pearl + NEB TESS | 145.26 TH/s Pearl over the full session; 2,758.89 MH/s during the TESS slot | Earlier kernel, 300 s, 150.52 W overall. The pool supplied 4.84 s of TESS work. |

NEB replay profile: median 2,610 MHz core, 10,251 MHz memory and 895 mV, fan target 90%. The GPU checked the same work in A–B–B–A order. All winning nonces matched the independent CPU verifier. Measured full-window efficiency changed from 2.299 to 2.332 MH/J on Kepler and from 18.515 to 18.746 MH/J on TESS.
