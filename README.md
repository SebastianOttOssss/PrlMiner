# PrlMiner 2.2.0

[English](#english) · [Русский](#русский) · [简体中文](#简体中文)

**Pearl (PRL) · V4 FP8 · Windows 10 / 11 x64**

## English

**PrlMiner supports only the Pearl V4 FP8 algorithm introduced by the hard fork.** Choose a pool that serves V4 FP8 jobs.

### Supported GPUs

- **NVIDIA GeForce RTX 50 Series** — RTX 5090, RTX 5080, RTX 5070 Ti, RTX 5070, RTX 5060 Ti, RTX 5060, RTX 5050
- **Intel Arc** — A770, A750

You can mix NVIDIA and Intel cards in one rig, assign a worker to each GPU in the desktop app and monitor individual GPUs and rig totals in the terminal.

### Fees and pools

**Developer fee — 2% of completed work.** Pool fees are separate.

Kryptex is the default pool. For F2Pool, replace the wallet address with `--pool f2pool --account YOUR.POOL.ACCOUNT`, or pass a custom Stratum URL with `--pool`.

### Suprnova testnet benchmarks

| GPU | Hashrate (TH/s) | Power (W) | Efficiency (TH/J) | % of theoretical peak | Tuning |
|---|---:|---:|---:|---:|---|
| RTX 5090 | 278.55 | 290 | 0.9605 | 96.98% | Core +350 MHz, measured at 1650 MHz, memory locked at 810 MHz |
| RTX 5060 Ti | 98.18 | 123.02 | 0.7981 | 98.93% | Core +400 MHz, measured at 2692 MHz, memory at 7001 MHz |
| Arc A770 | 34.10 | 210 | 0.1624 | 54.77% | Intel overclocking slider at 40%, measured core clock 1900 MHz |

The RTX 5090 and Arc A770 ran together for 120 seconds. The table shows median readings after a 20-second warm-up. The RTX 5060 Ti result is the average over two full scans. Efficiency uses GPU board power. Theoretical peak is calculated at the measured core clock.

### Download and start

Open [**Releases**](https://github.com/SebastianOttOssss/PrlMiner/releases/latest) and select the Windows x64 package.

- **Desktop** · `PrlMiner.exe` — Choose a payout address or create a local wallet, select your GPUs and start mining. The app includes clock controls and hashrate history.
- **Portable CLI** · `PrlMiner.zip` — Extract the ZIP and open PowerShell in the extracted folder. Replace `YOUR_PRL_ADDRESS` with your public PRL mainnet address.

```powershell
.\PrlMiner.exe --list-devices
.\PrlMiner.exe YOUR_PRL_ADDRESS --worker rig01
```

The live dashboard opens automatically in supported terminals. Press **Tab** to switch between mining and hardware metrics, **PgUp/PgDn** to change pages and **Q** to stop. Use `--no-tui` for scrolling logs.

[English guide](README.en.md) · [CLI options](CLI.md) · [SHA-256 verification](SECURITY.md)

---

## Русский

**PrlMiner поддерживает майнинг Pearl только по алгоритму V4 FP8, введённому при хардфорке.** Выберите пул, который выдаёт задания V4 FP8.

### Поддерживаемые видеокарты

- **NVIDIA GeForce RTX 50** — RTX 5090, RTX 5080, RTX 5070 Ti, RTX 5070, RTX 5060 Ti, RTX 5060, RTX 5050
- **Intel Arc** — A770, A750

В одном риге можно использовать NVIDIA и Intel. В графической версии каждой видеокарте можно назначить отдельного воркера. В консоли доступны показатели всего рига и каждой видеокарты.

### Комиссия и пулы

**Комиссия разработчика — 2% от объёма выполненной работы.** Комиссия пула взимается отдельно.

По умолчанию выбран пул Kryptex. Для F2Pool вместо адреса кошелька укажите `--pool f2pool --account YOUR.POOL.ACCOUNT`. Для другого пула передайте адрес Stratum через `--pool`.

### Замеры в тестовой сети Suprnova

| Видеокарта | Хешрейт (TH/s) | Мощность (Вт) | Энергоэффективность (TH/J) | Доля от теоретического пика | Настройки |
|---|---:|---:|---:|---:|---|
| RTX 5090 | 278,55 | 290 | 0,9605 | 96,98% | Смещение частоты ядра +350 МГц, фактическая частота 1650 МГц, память зафиксирована на 810 МГц |
| RTX 5060 Ti | 98,18 | 123,02 | 0,7981 | 98,93% | Смещение частоты ядра +400 МГц, фактическая частота ядра 2692 МГц, память 7001 МГц |
| Arc A770 | 34,10 | 210 | 0,1624 | 54,77% | Ползунок разгона в утилите Intel — 40%, фактическая частота ядра 1900 МГц |

RTX 5090 и Arc A770 работали одновременно в течение 120 секунд. В таблице приведены медианные значения после 20 секунд прогрева. Для RTX 5060 Ti указан средний хешрейт за два полных прохода. Энергоэффективность рассчитана по потребляемой мощности видеокарты, а теоретический пик — по фактической частоте ядра.

### Загрузка и запуск

В разделе [**Releases**](https://github.com/SebastianOttOssss/PrlMiner/releases/latest) выберите пакет для Windows x64.

- **Графическая версия** · `PrlMiner.exe` — Выберите русский язык при установке. Укажите адрес для выплат или создайте локальный кошелёк, выберите видеокарты и запустите майнинг. В приложении доступны настройка частот и история хешрейта.
- **Консольная версия** · `PrlMiner.zip` — Распакуйте архив и откройте PowerShell в папке с программой. Замените `YOUR_PRL_ADDRESS` своим публичным адресом в основной сети PRL.

```powershell
.\PrlMiner.exe --lang ru --list-devices
.\PrlMiner.exe --lang ru --wallet YOUR_PRL_ADDRESS --worker rig01
```

В совместимом терминале панель открывается автоматически. **Tab** переключает статистику майнинга и параметры видеокарт, **PgUp/PgDn** меняют страницу, **Q** останавливает майнинг. Для построчного журнала добавьте `--no-tui`.

[Руководство на русском языке](README.ru.md) · [Параметры CLI](CLI.md) · [Проверка SHA-256](SECURITY.md)

---

## 简体中文

**PrlMiner 仅支持 Pearl 硬分叉后的 V4 FP8 挖矿。** 请选择下发 V4 FP8 任务的矿池。

### 支持的显卡

- **NVIDIA GeForce RTX 50 系列** — RTX 5090、RTX 5080、RTX 5070 Ti、RTX 5070、RTX 5060 Ti、RTX 5060、RTX 5050
- **Intel Arc** — A770、A750

支持 NVIDIA 和 Intel 显卡混插。图形版可以为每张显卡单独设置设备名（worker），命令行版可以在同一个终端查看整机和单卡数据。

### 开发费与矿池

**开发费为已完成工作量的 2%**。矿池费用另计。

默认矿池为 Kryptex。使用 F2Pool 时，用 `--pool f2pool --account YOUR.POOL.ACCOUNT` 替换钱包地址，自定义矿池通过 `--pool` 指定 Stratum 地址。

### Suprnova 测试网实测

| 显卡 | 算力 (TH/s) | 功耗 (W) | 能效 (TH/J) | 理论峰值达成率 | 调频方式 |
|---|---:|---:|---:|---:|---|
| RTX 5090 | 278.55 | 290 | 0.9605 | 96.98% | 核心偏移 +350 MHz，实测核心 1650 MHz，显存锁定 810 MHz |
| RTX 5060 Ti | 98.18 | 123.02 | 0.7981 | 98.93% | 核心偏移 +400 MHz，实测核心 2692 MHz，显存 7001 MHz |
| Arc A770 | 34.10 | 210 | 0.1624 | 54.77% | Intel 官方超频 40%，实测核心 1900 MHz |

RTX 5090 和 Arc A770 同时运行 120 秒，取预热 20 秒后的稳态中位数。RTX 5060 Ti 取两轮完整扫描的平均算力。能效按整卡功耗计算，理论峰值按实测核心频率计算。

### 下载与启动

在 [**Releases**](https://github.com/SebastianOttOssss/PrlMiner/releases/latest) 页面选择 Windows x64 版本。

- **图形安装版** · `PrlMiner.exe` — 按向导填写收款地址或创建本机钱包，选择显卡后开始挖矿。支持显卡调频和历史算力查询。
- **命令行免安装版** · `PrlMiner.zip` — 完整解压，在程序目录打开 PowerShell，将 `YOUR_PRL_ADDRESS` 替换为自己的 PRL 主网公开地址。

```powershell
.\PrlMiner.exe --list-devices
.\PrlMiner.exe YOUR_PRL_ADDRESS --worker rig01
```

兼容的终端默认显示实时面板。按 **Tab** 切换挖矿统计与硬件监控，**PgUp/PgDn** 翻页，**Q** 停止挖矿。添加 `--no-tui` 可使用滚动日志。

[中文使用说明](README.zh-CN.md) · [命令行参数](CLI.md) · [SHA-256 校验](SECURITY.md)

---

[MITNC-1.0](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.md) · [Privacy](PRIVACY.md)
