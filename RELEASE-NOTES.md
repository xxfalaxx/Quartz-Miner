# Quartz-Miner v1.0.12 FIX

## Latest FIX — native NVIDIA overclock on the RTX 4070 Ti

- On the validated NVIDIA Studio 621.40 driver, keep MSI Afterburner closed and enter **900 mV**, **405 MHz** memory and **2500, 2550, 2580 or 2600 MHz** core. Use the normal stopped or live apply button.
- Quartz uses NVIDIA's core lock and frequency-offset controls. Loaded voltage is checked against **890–910 mV**. The test card reported **895 mV** at all four profiles, with actual core bins of **2505, 2550, 2580 and 2595 MHz**.
- The extracted panel was checked on the RTX 4070 Ti in Pearl V3, NOID and Quantus for cold apply, live change, a second cold start, and GPU restoration. The local Pearl B24 qualification also checked 18 exact Rust digests with MSI Afterburner closed.
- For the MSI curve editor, Quartz replaces the previous temporary point when the core or voltage changes. After a successful curve update it closes the editor and minimizes Afterburner.
- Clean installations use empty accounts, destinations and saved profiles. Run the panel as administrator for GPU controls.

Windows ZIP SHA-256: ffed613b889a85410314a7a20fffd0e1ad0f2c7142b61f9aa8fe8278286dacfd

[Download the ZIP](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.0.12/Quartz-Miner-v1.0.12-win-x64-FIX.zip) · [SHA-256](https://github.com/xxfalaxx/Quartz-Miner/releases/download/v1.0.12/SHA256SUMS.txt)
