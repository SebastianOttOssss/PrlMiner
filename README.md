# PrlMiner 2.3.3

[English](#english) · [Русский](#русский) · [简体中文](#简体中文)

**Pearl (PRL) · V4 FP8 · Windows 10 / 11 x64 · Linux x64 · HiveOS**

[Windows GUI](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner.exe) · [Windows CLI](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner.zip) · [Linux CLI](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner-linux-x64-2.3.3.tar.gz) · [HiveOS](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/prlminer-2.3.3.tar.gz) · [SHA-256](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/SHA256SUMS.txt)

## English

- Added GZIP v2 support.
- Added custom share difficulty.

**PrlMiner supports only the Pearl V4 FP8 algorithm introduced by the hard fork.** Choose a pool that serves V4 FP8 jobs.

### Supported GPUs

- **NVIDIA GeForce RTX 50 Series** — RTX 5090, RTX 5080, RTX 5070 Ti, RTX 5070, RTX 5060 Ti, RTX 5060, RTX 5050
- **Intel Arc** — A770, A750

**On RTX 5060 Ti and lower models in the RTX 50 series, set the memory clock to 7001 MHz to prevent a drop in hashrate. On RTX 5070 and higher models, you can set the memory clock to 810 MHz.**

You can mix NVIDIA and Intel cards in one rig, assign a worker to each GPU in the desktop app and monitor individual GPUs and rig totals in the terminal.

### Fees and pools

**Developer fee — 2% of completed work.** Pool fees are separate.

Kryptex is the default pool. For F2Pool, replace the wallet address with `--pool f2pool --account YOUR_ACCOUNT`, or pass a custom Stratum URL with `--pool`.

### Windows · Hashrate and power

| GPU series | Hashrate (TH/s) | Power (W) | Efficiency (TH/J) | % of theoretical peak | Tuning |
|---|---:|---:|---:|---:|---|
| RTX 5090 | 279.58 | 280.46 | 0.9963 | 99.14% | Core +350 MHz (1620 MHz), memory 810 MHz, XBAR ratio 0.6 |
| RTX 5060 Ti | 98.19 | 117.5 | 0.8357 | 98.94% | Core +400 MHz (2692 MHz), memory 7001 MHz, XBAR −1000 MHz, SYS −1000 MHz |
| Arc A770 | 34.10 | 210 | 0.1624 | 54.77% | Intel overclocking slider at 40%, measured core clock 1900 MHz |

### Download and start

- **Windows GUI** · [`PrlMiner.exe`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner.exe) — Run the installer, choose a payout address or create a local wallet, select your GPUs and start mining.
- **Windows CLI** · [`PrlMiner.zip`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner.zip) — Extract the ZIP and open PowerShell in the extracted folder.
- **Linux CLI** · [`PrlMiner-linux-x64-2.3.3.tar.gz`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner-linux-x64-2.3.3.tar.gz) — Extract the archive and open a terminal in the `PrlMiner` folder. [Linux guide](LINUX.md)
- **HiveOS** · [`prlminer-2.3.3.tar.gz`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/prlminer-2.3.3.tar.gz) — Select **Custom miner** in your Flight Sheet and use `prlminer` as the miner name. [HiveOS setup](HIVEOS.md)

Replace `YOUR_PRL_ADDRESS` with your public PRL mainnet address.

```powershell
# Windows
.\PrlMiner.exe YOUR_PRL_ADDRESS --worker rig01
```

```bash
# Linux
./PrlMiner YOUR_PRL_ADDRESS --worker rig01
```

The live dashboard opens automatically in supported terminals. Press **Tab** to switch between mining and hardware metrics, **PgUp/PgDn** to change pages and **Q** to stop. Use `--no-tui` for scrolling logs.

[English guide](README.en.md) · [CLI options](CLI.md) · [SHA-256 verification](SECURITY.md)

---

## Русский

- Добавлена поддержка GZIP v2.
- Добавлена возможность задавать сложность шар.

**PrlMiner поддерживает майнинг Pearl только по алгоритму V4 FP8, введённому при хардфорке.** Выберите пул, который выдаёт задания V4 FP8.

### Поддерживаемые видеокарты

- **NVIDIA GeForce RTX 50** — RTX 5090, RTX 5080, RTX 5070 Ti, RTX 5070, RTX 5060 Ti, RTX 5060, RTX 5050
- **Intel Arc** — A770, A750

**Для RTX 5060 Ti и младших моделей серии RTX 50 установите частоту видеопамяти на 7001 МГц, чтобы избежать снижения хешрейта. Для RTX 5070 и старших моделей можно установить частоту видеопамяти на 810 МГц.**

В одном риге можно использовать NVIDIA и Intel. В графической версии каждой видеокарте можно назначить отдельного воркера. В консоли доступны показатели всего рига и каждой видеокарты.

### Комиссия и пулы

**Комиссия разработчика — 2% от объёма выполненной работы.** Комиссия пула взимается отдельно.

По умолчанию выбран пул Kryptex. Для F2Pool вместо адреса кошелька укажите `--pool f2pool --account YOUR_ACCOUNT`. Для другого пула передайте адрес Stratum через `--pool`.

### Windows · Хешрейт и энергопотребление

| Серия | Хешрейт (TH/s) | Мощность (Вт) | Энергоэффективность (TH/J) | Доля от теоретического пика | Настройки |
|---|---:|---:|---:|---:|---|
| RTX 5090 | 279,58 | 280,46 | 0,9963 | 99,14% | Ядро +350 МГц (1620 МГц), память 810 МГц, коэффициент XBAR 0,6 |
| RTX 5060 Ti | 98,19 | 117,5 | 0,8357 | 98,94% | Ядро +400 МГц (2692 МГц), память 7001 МГц, XBAR −1000 МГц, SYS −1000 МГц |
| Arc A770 | 34,10 | 210 | 0,1624 | 54,77% | Ползунок разгона в утилите Intel — 40%, фактическая частота ядра 1900 МГц |

### Загрузка и запуск

- **Windows с графическим интерфейсом** · [`PrlMiner.exe`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner.exe) — Запустите установщик, укажите адрес для выплат или создайте локальный кошелёк, выберите видеокарты и начните майнинг.
- **Консольная версия для Windows** · [`PrlMiner.zip`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner.zip) — Распакуйте ZIP-архив и откройте PowerShell в папке с программой.
- **Консольная версия для Linux** · [`PrlMiner-linux-x64-2.3.3.tar.gz`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner-linux-x64-2.3.3.tar.gz) — Распакуйте архив и откройте терминал в каталоге `PrlMiner`. [Руководство для Linux](LINUX.md#русский)
- **HiveOS** · [`prlminer-2.3.3.tar.gz`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/prlminer-2.3.3.tar.gz) — В полётном листе выберите **Custom miner** и укажите имя майнера `prlminer`. [Настройка HiveOS](HIVEOS.md#русский)

Вместо `YOUR_PRL_ADDRESS` укажите свой публичный адрес в основной сети PRL.

```powershell
# Windows
.\PrlMiner.exe YOUR_PRL_ADDRESS --lang ru --worker rig01
```

```bash
# Linux
./PrlMiner YOUR_PRL_ADDRESS --lang ru --worker rig01
```

В совместимом терминале панель открывается автоматически. **Tab** переключает статистику майнинга и параметры видеокарт, **PgUp/PgDn** меняют страницу, **Q** останавливает майнинг. Для построчного журнала добавьте `--no-tui`.

[Руководство на русском языке](README.ru.md) · [Параметры CLI](CLI.md) · [Проверка SHA-256](SECURITY.md)

---

## 简体中文

- 增加了 GZIP v2 功能。
- 增加了自定义份额难度功能。

**PrlMiner 仅支持 Pearl 硬分叉后的 V4 FP8 挖矿。** 请选择下发 V4 FP8 任务的矿池。

### 支持的显卡

- **NVIDIA GeForce RTX 50 系列** — RTX 5090、RTX 5080、RTX 5070 Ti、RTX 5070、RTX 5060 Ti、RTX 5060、RTX 5050
- **Intel Arc** — A770、A750

**RTX 50 系列中，RTX 5060 Ti 及以下型号需将显存频率设为 7001 MHz，以防算力下降。RTX 5070 及以上型号可将显存频率设为 810 MHz。**

支持 NVIDIA 和 Intel 显卡混插。图形版可以为每张显卡单独设置设备名（worker），命令行版可以在同一个终端查看整机和单卡数据。

### 开发费与矿池

**开发费为已完成工作量的 2%**。矿池费用另计。

默认矿池为 Kryptex。使用 F2Pool 时，用 `--pool f2pool --account YOUR_ACCOUNT` 替换钱包地址，自定义矿池通过 `--pool` 指定 Stratum 地址。

### Windows 算力与功耗

| 显卡系列 | 算力 (TH/s) | 功耗 (W) | 能效 (TH/J) | 理论峰值达成率 | 调频方式 |
|---|---:|---:|---:|---:|---|
| RTX 5090 | 279.58 | 280.46 | 0.9963 | 99.14% | 核心偏移 +350 MHz（1620 MHz），显存 810 MHz，XBAR 比例 0.6 |
| RTX 5060 Ti | 98.19 | 117.5 | 0.8357 | 98.94% | 核心偏移 +400 MHz（2692 MHz），显存 7001 MHz，XBAR −1000 MHz，SYS −1000 MHz |
| Arc A770 | 34.10 | 210 | 0.1624 | 54.77% | Intel 官方超频 40%，实测核心 1900 MHz |

### 下载与启动

- **Windows 图形安装版** · [`PrlMiner.exe`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner.exe) — 运行安装程序，填写收款地址或创建本机钱包，选择显卡后开始挖矿。
- **Windows 命令行版** · [`PrlMiner.zip`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner.zip) — 完整解压，在程序目录打开 PowerShell。
- **Linux 命令行版** · [`PrlMiner-linux-x64-2.3.3.tar.gz`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/PrlMiner-linux-x64-2.3.3.tar.gz) — 解压后在 `PrlMiner` 目录打开终端。[Linux 使用说明](LINUX.md#中文)
- **HiveOS** · [`prlminer-2.3.3.tar.gz`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/prlminer-2.3.3.tar.gz) — 在飞行表中选择 **Custom miner**，矿工名称填 `prlminer`。[HiveOS 设置指南](HIVEOS.md#中文)

将 `YOUR_PRL_ADDRESS` 替换为自己的 PRL 主网公开地址。

```powershell
# Windows
.\PrlMiner.exe YOUR_PRL_ADDRESS --worker rig01
```

```bash
# Linux
./PrlMiner YOUR_PRL_ADDRESS --worker rig01
```

兼容的终端默认显示实时面板。按 **Tab** 切换挖矿统计与硬件监控，**PgUp/PgDn** 翻页，**Q** 停止挖矿。添加 `--no-tui` 可使用滚动日志。

[中文使用说明](README.zh-CN.md) · [命令行参数](CLI.md) · [SHA-256 校验](SECURITY.md)

---

[MITNC-1.0](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.md) · [Privacy](PRIVACY.md)
