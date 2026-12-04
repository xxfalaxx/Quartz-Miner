# Quartz Miner 2.0 for Windows x64

Quartz Miner provides a Windows panel for Pearl V3 (PRL), Parano1d (NOID), Quantus (QTC) and Neural Engine Byte (NEB). The ZIP includes the desktop runtime. It requires an eligible NVIDIA GPU and driver.

## Install or upgrade

1. Stop the miner and close the previous version.
2. Extract the entire 2.0 ZIP into a new writable folder and keep the old installation as a backup.
3. For an upgrade, copy the **entire `user-settings` folder** from the old installation next to the new `Quartz-Miner.Panel.exe` before first launch. A clean installation starts with empty identities, destinations and overclock profiles.
4. Open **Quartz-Miner.Panel.exe**, approve the Windows administrator prompt and check the settings you carried over.

## Mine one coin or assign GPUs to separate coins

1. Open **Pools & destinations**, select the coin, and choose a pool, region and supported payment mode. Enter your own wallet or the identity required by the pool.
2. Give the destination a name, save it and apply it. Use the ping shown in milliseconds to compare servers in the same pool. The node with the lowest recent ping is a good starting point.
3. Select the GPU and choose **Start**. Check the connection, work receipt and accepted shares in the log. Choose **Stop** to end the session.
4. For different coins on different GPUs, turn on **Multicoin**. Apply a destination for each coin, assign GPUs to its group, and check the groups to start or stop.

The NEB runtime targets NVIDIA SM89. The built-in catalog lists the available servers and mining modes for each selectable operator. A manual endpoint must use a supported Stratum dialect. NEB alternates Kepler and TESS work. Expect distinct rate ranges for those jobs.

## Dual mining on one GPU

1. Stop any running session. In **GPU / Overclock**, select one compatible SM89 GPU in the mining selection and leave **Multicoin** off in **Pools & destinations**.
2. Open **Pools & destinations** and choose **Dual · Pearl V3 + NEB/TESS…** from the coin list.
3. In the **Pearl** column, pick a supported Pearl pool, its server and mode. Enter your Pearl wallet or mining identity. In the **NEB** column, choose the NEB pool, server and supported mining mode and enter your NEB wallet. The two identities are saved separately.
4. Choose **Save both destinations** to keep the setup for later, or **Start dual** to save and launch it.
5. The Dashboard shows Pearl in TH/s and NEB/TESS in MH/s. The active badge and caption follow reported work. Pearl works when TESS work is unavailable, including Kepler blocks. Quartz directly verifies NEB candidates before submission. Watch the separate NEB/TESS share counts next to the Pearl session counters.
6. Use **Stop** in the Dashboard or **GPU / Overclock** to end both workers. Wait for the stop and restoration message before changing GPU settings or starting again.

## GPU settings and Extra commands

Apply the ordinary cells with the existing overclock buttons. Review readbacks under load because NVIDIA can round clocks and voltages, and low power limits can reduce core frequency. Use the driver or MSI Afterburner path surfaced by the panel for your hardware and profile. **SmartTune** runs full qualification, including confirmation of the resulting profile.

In **GPU / Overclock**, set a temperature target between 45 and 75 °C. Quartz automatic fan control adjusts toward that target. The temperature warning also works with a manual fan setting. Mining stops when the temperature reading exceeds 80 °C. A missing temperature reading prevents safe monitoring and stops the session.

The **Extra commands** cell runs one of the following commands on the GPU selected for overclock. Enter one command and select **Run**.

| Command | Result |
| --- | --- |
| `show-state` | Shows the latest voltage, core and memory clock, board power and fan readbacks. |
| `show-limits` | Reads NVIDIA's current and factory power limit and supported range in watts. |
| `fan=auto` | Returns the selected GPU's fan channels to NVIDIA automatic mode and checks each control policy. Disable Quartz automatic thermal control for that GPU first if you want NVIDIA to manage it. |
| `power=default` | Applies the factory power limit and checks the value NVIDIA reports. |
| `memory=default` | Releases the VRAM clock lock and restores any recorded Quartz low-memory state. Effective VRAM clocks vary with load. |

Run the three commands that change settings with the GPU idle. They apply immediately to the selected card. The normal named overclock profiles remain separately editable. Check the result below the command cell and in the log.

## PowerShell commands

Run these from the extracted folder. The diagnostics read files and do not start mining.

```powershell
.\Quartz-Miner.Tools.ps1 -Action Help
.\Quartz-Miner.Tools.ps1 -Action Version
.\Quartz-Miner.Tools.ps1 -Action SettingsPath
.\Quartz-Miner.Tools.ps1 -Action Verify
```

`Version` prints the installed panel version. `SettingsPath` prints the path to the user-settings folder. `Verify` reads the included file manifest and reports mismatched or missing files. To check a downloaded ZIP before extraction, run `Get-FileHash -Algorithm SHA256` on the ZIP and compare the result with the SHA-256 accompanying the download.

To open the elevated panel and immediately start with saved dual destinations and an existing named manual GPU profile:

```powershell
Start-Process .\Quartz-Miner.Panel.exe -Verb RunAs -ArgumentList '--start-saved-dual --oc-profile "Named profile"'
```

This command explicitly applies the saved core and voltage. In this launch mode, an empty VRAM value requests the default memory clock policy.

See [Release notes](RELEASE-NOTES.md) for what changed and [RTX 4070 Ti measurements](RTX-4070-Ti.md) for measured examples. Quartz displays its fixed 1% developer fee in the panel.

## Dashboard readings

The estimated gross income table includes NEB. Quartz uses the averaged address rate reported by 2Miners or Rabid Pool, the NEB network rate and block reward, and the selected EUR or USD price. This avoids applying an instantaneous TESS speed to all day. A missing pool reading leaves the estimate blank.

In dual mode, the sidebar reports how many of the two user pool sessions are connected and lists each server independently. The total wallet panel shows Pearl and NEB in separate blocks. For NEB the sidebar and wallet panel identify the balance as a 2Miners pool balance, with confirmed unpaid and maturing amounts.

The top dashboard cards show local, peak and average hashrate for both legs in dual mode. Pearl uses TH/s and NEB/TESS uses MH/s. The NEB peak and average are based on reported TESS samples in the last hour of the current session.

The dual pool hashrate card shows each pool's total. The Performance chart's effective pool series shows the selected address. The GPU table reports VRAM temperature separately when NVIDIA exposes that sensor. An em dash means the memory sensor is unavailable.

## Built-in pools by coin

| Coin | Selectable pools |
| --- | --- |
| Pearl V3 (PRL) | LuckyPool, 2Miners, HeroMiners, Kryptex, PearlHash, PearlFortune, Peryn.ai |
| Quantus (QTC) | HeroMiners, Kryptex, 2Miners, Suprnova, Qelvpool, InnovLab, LuckyPool |
| Parano1d (NOID) | RPlant, Suprnova, InnovLab, TazMining, LuckyPool |
| Neural Engine Byte (NEB) | 2Miners, AethelBlock, BaikalMine, Cryo Pool, FoglePool, HimPool, InnovLab, ION Pool, KoboldPool, LuckyPool, PearlHash, Rabid Pool, Rellik Pool (beta), Suprnova, VeinPool |

In dual mode, choose the pool, regional server, payout address and mining mode independently for each coin. For example, run PRL in Pool mode on HeroMiners and NEB in SOLO mode on Rabid Pool (neb.rabidmining.com:3471). Open Edit dual destinations to change the active setup. Pool and SOLO availability varies by provider.

