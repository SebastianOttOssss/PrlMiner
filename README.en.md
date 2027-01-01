# PrlMiner 2.3.3 · Windows x64

Added GZIP v2 support. Added custom share difficulty.

[Linux CLI](LINUX.md) · [HiveOS](HIVEOS.md)

**PrlMiner supports only the Pearl V4 FP8 algorithm introduced by the hard fork.** Choose a pool that serves V4 FP8 jobs.

NVIDIA GeForce RTX 50 · Intel Arc A770 / A750

**Developer fee — 2% of completed work.** Pool fees are separate.

Windows tuning profiles set memory to 7001 MHz on the RTX 5060 Ti and below, and 810 MHz on the RTX 5070 and above. If Windows asks to raise mining priority, you can decline and still mine.

## Getting started

In GPU tuning, select an RTX 50 and turn on its switch. Cards with native ratio control accept a GPC → XBAR ratio of 0.05–1.00. Other compatible cards show separate XBAR and SYS sliders from −1000 to 0 MHz. Click Apply and approve the Windows prompt. Each switch starts off. Minimizing keeps the setting active. Turning the switch off or exiting attempts to restore the previous values.

Open the desktop app, select your GPUs and enter your public PRL payout address or create a local wallet. Back up your wallet before mining or upgrading. The interface supports Chinese and Russian.

For the portable CLI, extract PrlMiner.zip to its own folder. Open PowerShell there and replace YOUR_PRL_ADDRESS with your public PRL address.

```powershell
.\PrlMiner.exe --list-devices
.\PrlMiner.exe YOUR_PRL_ADDRESS --worker rig01
```

The live dashboard opens automatically in supported terminals. Press **Tab** to switch between mining and hardware metrics, **PgUp/PgDn** to change pages and **Q** to stop. Use `--no-tui` for scrolling logs.

[CLI options](CLI.md) · [Privacy](PRIVACY.md) · [File verification](SECURITY.md)

[MITNC-1.0](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.md)
