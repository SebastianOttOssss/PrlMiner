# PrlMiner 2.3.2 · Windows x64 · Linux x64 · HiveOS

**Pearl (PRL) · V4 FP8 · NVIDIA GeForce RTX 50 · Intel Arc A770 / A750**

| Windows GUI | Windows CLI | Linux x64 CLI | HiveOS |
|---|---|---|---|
| [`PrlMiner.exe`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.2/PrlMiner.exe) | [`PrlMiner.zip`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.2/PrlMiner.zip) | [`PrlMiner-linux-x64-2.3.2.tar.gz`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.2/PrlMiner-linux-x64-2.3.2.tar.gz) | [`prlminer-2.3.2.tar.gz`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.2/prlminer-2.3.2.tar.gz) |

### English

PrlMiner 2.3.2 adds per-GPU power tuning for NVIDIA GeForce RTX 50 cards. You can adjust the native GPC → XBAR ratio where available. Other compatible cards offer separate XBAR and SYS frequency offsets. Tuning is off by default.

#### Windows · Power tuning comparison

| GPU series | Setting | XBAR (MHz) | SYS (MHz) | Hashrate (TH/s) | Power (W) | Efficiency (TH/J) |
|---|---|---:|---:|---:|---:|---:|
| RTX 5090<br>Core 1620 MHz | Ratio 1.0 → **0.6** | 1627 → **975** | 1635 → **990** | 279.64 → **279.47**<br>−0.17 TH/s | 287.79 → **283.82**<br>−3.97 W | 0.9717 → **0.9847** |
| RTX 5060 Ti<br>v2.3.1 baseline | Offsets | **−1000** | **−1000** | **98.19**<br>unchanged | 118.50 → **117.50**<br>−1.00 W | 0.8286 → **0.8357** |

### Русский

В PrlMiner 2.3.2 появились настройки энергопотребления для NVIDIA GeForce RTX 50. Для каждой совместимой карты можно задать штатный коэффициент GPC → XBAR или, если он недоступен, отдельные смещения частот XBAR и SYS. По умолчанию настройка выключена.

#### Windows · Сравнение энергопотребления

| Серия | Настройка | XBAR (МГц) | SYS (МГц) | Хешрейт (TH/s) | Мощность (Вт) | Энергоэффективность (TH/J) |
|---|---|---:|---:|---:|---:|---:|
| RTX 5090<br>Ядро 1620 МГц | Коэффициент 1,0 → **0,6** | 1627 → **975** | 1635 → **990** | 279,64 → **279,47**<br>−0,17 TH/s | 287,79 → **283,82**<br>−3,97 Вт | 0,9717 → **0,9847** |
| RTX 5060 Ti<br>База — v2.3.1 | Смещения | **−1000** | **−1000** | **98,19**<br>без изменений | 118,50 → **117,50**<br>−1,00 Вт | 0,8286 → **0,8357** |

### 简体中文

PrlMiner 2.3.2 新增 NVIDIA GeForce RTX 50 系列显卡功耗优化功能。每张卡可单独设置，默认关闭。支持原生比例的卡可调整 GPC → XBAR 联动比例，其他兼容卡可分别设置 XBAR 和 SYS 频率偏移。

#### Windows 功耗优化对比

| 显卡系列 | 调节方式 | XBAR (MHz) | SYS (MHz) | 算力 (TH/s) | 功耗 (W) | 能效 (TH/J) |
|---|---|---:|---:|---:|---:|---:|
| RTX 5090<br>核心 1620 MHz | 联动比例 1.0 → **0.6** | 1627 → **975** | 1635 → **990** | 279.64 → **279.47**<br>−0.17 TH/s | 287.79 → **283.82**<br>−3.97 W | 0.9717 → **0.9847** |
| RTX 5060 Ti<br>基准 v2.3.1 | 频率偏移 | **−1000** | **−1000** | **98.19**<br>不变 | 118.50 → **117.50**<br>−1.00 W | 0.8286 → **0.8357** |
