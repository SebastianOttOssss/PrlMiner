# PrlMiner 2.3.2 · Linux x64

**Pearl (PRL) · V4 FP8**

[`PrlMiner-linux-x64-2.3.2.tar.gz`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.2/PrlMiner-linux-x64-2.3.2.tar.gz) · [SHA-256](SECURITY.md) · [HiveOS](HIVEOS.md)

| NVIDIA GeForce | Intel Arc |
|---|---|
| RTX 5090, 5080, 5070 Ti, 5070, 5060 Ti, 5060, 5050 | A770, A750 |

```bash
tar -xzf PrlMiner-linux-x64-2.3.2.tar.gz
cd PrlMiner
```

## English

PrlMiner supports post-fork FP8 mining only. The developer fee is **2% of completed work**. Pool fees are separate.

Use Ubuntu 22.04 or 24.04 x64 with a compatible GPU driver. Install the NVIDIA driver with CUDA 13 support for RTX cards, or Intel Compute Runtime with OpenCL for Arc. Keep the extracted directory together. Run the commands below from that directory. Replace `YOUR_PRL_ADDRESS` with your public address. The default pool is Kryptex Hong Kong over TLS.

## Русский

PrlMiner поддерживает только майнинг FP8 после хардфорка. Комиссия разработчика составляет **2% от объёма выполненной работы**. Комиссия пула взимается отдельно.

Используйте Ubuntu 22.04 или 24.04 x64. Для RTX нужен драйвер NVIDIA с поддержкой CUDA 13, для Arc — Intel Compute Runtime с поддержкой OpenCL. Сохраните структуру распакованного каталога. Выполните в нём команды ниже. Вместо `YOUR_PRL_ADDRESS` укажите свой публичный адрес. По умолчанию используется пул Kryptex в Гонконге с подключением по TLS.

## 中文

仅支持分叉后的 FP8 挖矿。开发费为**已完成工作量的 2%**，矿池费用另计。

使用 Ubuntu 22.04 或 24.04 x64。RTX 需安装支持 CUDA 13 的 NVIDIA 驱动，Arc 需安装带 OpenCL 的 Intel Compute Runtime。保留完整的解压目录，在该目录中运行下列命令。将 `YOUR_PRL_ADDRESS` 替换为自己的公开地址。默认连接 Kryptex 香港 TLS 矿池。

## CLI

```bash
./PrlMiner --verify-package
./PrlMiner --check
./PrlMiner --help
./PrlMiner YOUR_PRL_ADDRESS --worker rig01
```

```bash
./PrlMiner --wallet YOUR_PRL_ADDRESS --pool stratum+ssl://hk.pool.peryn.ai:3443 --devices 0 --tui
./PrlMiner --pool f2pool --account YOUR_ACCOUNT --worker rig02 --no-tui
./PrlMiner --lang ru --help
```

| Option | English | Русский | 中文 |
|---|---|---|---|
| `--list-devices` | Show GPU numbers | Номера видеокарт | 查看显卡编号 |
| `--devices 0,1` | Select GPUs | Выбор видеокарт | 选择显卡 |
| `--xbar-status` | Read ratio or offsets and clocks | Просмотр частот, коэффициента или смещений | 只读查询比例或偏移及频率 |
| `--xbar-ratio 0.6,off` | Per selected GPU | По порядку выбранных карт | 按选卡顺序配置 |
| `--duration 120` | Stop after 120 seconds | Остановка через 120 секунд | 120 秒后停止 |
| `--pass-stdin` | Read pool password | Ввод пароля пула | 从标准输入读取矿池密码 |
| `--lang ru`, `--lang zh` | Russian or Chinese | Русский или китайский | 俄语或中文 |
| `--no-tui` | Scrolling log | Построчный журнал | 滚动日志 |
| Tab · PgUp/PgDn | Switch view · Change page | Смена вида · Перелистывание | 切换面板 · 翻页 |
| Q · Ctrl+C | Stop mining | Остановить майнинг | 停止挖矿 |

## GPC → XBAR · RTX 50

```bash
./PrlMiner --list-devices
./PrlMiner --xbar-status
./PrlMiner YOUR_PRL_ADDRESS --devices 2,0,1 --xbar-ratio 0.6,off,0.4
./PrlMiner YOUR_PRL_ADDRESS --devices 0,1 --xbar-ratio 0.6,off --xbar-offset off,-300 --sys-offset off,-450
```

Off by default. List values in device order, including Intel placeholders. Use `--xbar-ratio` (0.05–1.00) on cards with native ratio control. On other compatible RTX 50 cards, set `--xbar-offset` and `--sys-offset` independently from −1000 to 0 MHz in whole MHz. Omit a setting or use `off` to leave it unchanged. Zero sets the offset to 0 MHz. The miner uses only the supported mode on each card and attempts to restore the previous settings on exit.

По умолчанию выключено. Список следует порядку выбранных карт, включая Intel. На картах со штатным коэффициентом используйте `--xbar-ratio` (0.05–1.00). На остальных совместимых RTX 50 задайте `--xbar-offset` и `--sys-offset` отдельно, целыми числами от −1000 до 0 МГц. Пропуск параметра или `off` сохраняет текущее значение. Ноль обнуляет смещение. Майнер выбирает поддерживаемый режим для каждой карты и при выходе пытается восстановить прежние настройки.

默认关闭。列表按选卡顺序填写，含 Intel 占位。支持原生比例的卡使用 `--xbar-ratio`（0.05～1.00）。其他兼容的 RTX 50 可用 `--xbar-offset` 和 `--sys-offset` 分别设置整数偏移，范围为 −1000 至 0 MHz。省略参数或填 `off` 表示不改，填 `0` 表示设为 0 MHz。每张卡只应用支持的模式，退出时尝试恢复原设置。

### Permissions · Права · 权限

The helper needs root. A root service uses the bundled helper. For a regular user, an administrator can install the matching binary below and authorize noninteractive sudo for this helper only. The miner never prompts for a password. If both processes crash, the next explicit tuning request checks the saved value. To recover manually, stop the miner and use the second command with the full GPU UUID and PCI address.

Помощнику нужен root. Служба root использует файл из комплекта. Для обычного пользователя администратор может установить ту же версию и разрешить sudo без запроса пароля только для помощника. После аварии обоих процессов сохранённое значение проверяется при следующей явной настройке. Для ручного восстановления остановите майнер и укажите полный UUID и PCI-адрес во второй команде.

辅助程序需要 root 权限。以 root 运行的服务使用随包程序。普通用户由管理员安装同版辅助程序，仅为该程序授权非交互 sudo，矿工不会请求输入密码。若两个进程都被强制结束，下次显式设置比例或偏移时会检查本次开机保存的原值。手动恢复前先停矿，第二条命令中的参数替换为完整 GPU UUID 和 PCI 地址。WSL 缺少原生 RM 时只能跳过。

```bash
sudo install -D -o root -g root -m 0755 PrlMiner.Xbar /usr/local/libexec/PrlMiner.Xbar
sudo /usr/local/libexec/PrlMiner.Xbar GPU-UUID 0000:01:00.0 recover
```

## Privacy · Конфиденциальность · 隐私

Mining connects to your pool and may also connect to a separate pool for the developer fee. Each pool sees the IP address, login, worker name and shares for its connection. Use TLS and `--pass-stdin` for a private pool password. Keep private keys and recovery phrases out of the miner.

Во время майнинга возможно подключение к отдельному пулу для комиссии разработчика. Каждый пул видит IP-адрес, логин, имя воркера и шары своего соединения. Для ввода пароля пула используйте TLS и `--pass-stdin`. Никогда не вводите закрытый ключ или сид-фразу.

挖矿期间会连接用户矿池，也可能连接单独的开发费矿池。各矿池可见对应连接的 IP 地址、登录名、矿机名和份额。私密矿池密码请配合 TLS 和 `--pass-stdin` 使用。请勿输入私钥或助记词。
