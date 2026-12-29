# PrlMiner CLI 2.3.3

[Windows · English](README.en.md) · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [Linux](LINUX.md) · [HiveOS](HIVEOS.md)

## English

Extract the entire archive and run the commands from that directory. Replace the sample address or account with your own public payout details.

## Русский

Полностью распакуйте архив и выполняйте команды из полученного каталога. Вместо примеров укажите свой публичный адрес для выплат или учётную запись пула.

## 简体中文

完整解压后，在解压目录中运行命令。请把示例中的占位符换成自己的公开收款地址或矿池账号。

### Linux x64

```bash
./PrlMiner --check
./PrlMiner --xbar-status
./PrlMiner YOUR_PRL_ADDRESS --devices 2,0,1 --xbar-ratio 0.6,off,0.4
./PrlMiner YOUR_PRL_ADDRESS --devices 0,1 --xbar-ratio 0.6,off --xbar-offset off,-300 --sys-offset off,-450
./PrlMiner YOUR_PRL_ADDRESS --worker rig01
./PrlMiner --lang ru --help
```

### Windows x64

```powershell
.\PrlMiner.exe --help
.\PrlMiner.exe --version
.\PrlMiner.exe --verify-package
.\PrlMiner.exe --check
.\PrlMiner.exe --list-devices
.\PrlMiner.exe --xbar-status
.\PrlMiner.exe YOUR_PRL_ADDRESS --devices 2,0,1 --xbar-ratio 0.6,off,0.4
.\PrlMiner.exe YOUR_PRL_ADDRESS --devices 0,1 --xbar-ratio 0.6,off --xbar-offset off,-300 --sys-offset off,-450
.\PrlMiner.exe YOUR_PRL_ADDRESS --worker rig01
.\PrlMiner.exe --pool stratum+ssl://pool.example:1234 --wallet YOUR_PRL_ADDRESS --worker rig01 --devices 0,2
.\PrlMiner.exe --pool f2pool --account YOUR_ACCOUNT --worker rig02
.\PrlMiner.exe --pool stratum+tls://pool.example:1234 --account YOUR_ACCOUNT --pass-stdin --duration 300
```

### Options · Параметры · 参数

| Option · Параметр · 参数 | English | Русский | 简体中文 |
|---|---|---|---|
| `--lang ru`, `--lang zh`, `--lang auto` | Russian, Chinese or system default | Русский, китайский или язык системы | 俄语、中文或跟随系统 |
| `--xbar-status` | Read ratio or offsets and clocks | Просмотр частот, коэффициента или смещений | 只读查询联动比例或偏移与频率 |
| `--xbar-ratio` | Off by default. One value for all selected RTX 50 GPUs or a list in device order. Use `off` to skip a card. | По умолчанию выключено. Одно значение для всех выбранных RTX 50 или список в порядке выбора. Для пропуска укажите `off`. | 默认关闭。单值作用于所选 RTX 50，列表按选卡顺序填写，用 `off` 跳过。 |
| `--xbar-offset`, `--sys-offset` | Cards without native ratios. Each offset accepts −1000 to 0 MHz or `off`. | Без штатного коэффициента. Для каждого смещения от −1000 до 0 МГц или `off`. | 无原生比例时分别设置 −1000 至 0 MHz，填 `off` 保持原样。 |
| `--tui` | Live dashboard. Tab switches views, PgUp/PgDn turn pages, Q stops mining. | Панель мониторинга. Tab меняет вид, PgUp/PgDn листают страницы, Q останавливает майнинг. | 实时面板。Tab 切换视图，PgUp/PgDn 翻页，Q 停止挖矿。 |
| `--no-tui` | Scrolling logs for scripts | Построчный журнал для скриптов | 脚本使用滚动日志 |
| `--help`, `--version` | Show help or version and exit | Показать справку или версию и выйти | 显示帮助或版本后退出 |
| `--verify-package` | Verify local files | Проверить локальные файлы | 校验本地文件 |
| `--check`, `--list-devices` | Check hardware or list devices without logging in to a pool | Проверить оборудование или вывести список карт без входа на пул | 检查硬件或列出设备，不登录矿池 |
| `--wallet` | Public PRL payout address, also accepted as the first argument | Публичный адрес PRL, можно указать первым аргументом | PRL 公开收款地址，也可用作首个位置参数 |
| `--account` | Pool account | Учётная запись пула | 矿池账号 |
| `--pool` | `kryptex` by default, `f2pool` or one custom URL. Plain TCP is unencrypted. | По умолчанию `kryptex`, также `f2pool` или один URL. Обычный TCP без шифрования. | 默认 `kryptex`，也可用 `f2pool` 或自定义地址。普通 TCP 不加密。 |
| `--worker` | 1–32 Latin letters, digits, underscores or hyphens. Default PrlMiner. | 1–32 латинские буквы, цифры, знаки подчёркивания или дефисы. По умолчанию PrlMiner. | 1–32 个英文字母、数字、下划线或连字符，默认 PrlMiner。 |
| `--devices` | Comma-separated indexes starting at 0. Defaults to all supported GPUs. | Номера карт с нуля через запятую. По умолчанию все поддерживаемые карты. | 编号从 0 开始，用逗号分隔，默认使用全部兼容显卡。 |
| `--pass-stdin` | Read a private pool password from standard input | Ввести пароль пула через стандартный ввод | 从标准输入读取私密矿池密码 |
| `--pass` | Public options only. Visible in command history. Default x. | Только для открытых параметров. Значение видно в истории команд. По умолчанию x. | 仅用于公开参数，命令历史可见，默认 x。 |
| `--duration` | 1–86400 seconds. Omit to run until stopped. | 1–86400 секунд. Без параметра работает до остановки. | 运行 1–86400 秒，省略则持续运行至手动停止。 |

A/R/S — Accepted / Rejected / Stale · Принятые / отклонённые / устаревшие шары · 接受 / 拒绝 / 过期

**Ctrl+C** — Stop mining · Остановить майнинг · 停止挖矿

Developer fee is 2% of completed work. Pool fees are separate.

Комиссия разработчика — 2% от объёма выполненной работы. Комиссия пула взимается отдельно.

开发费按已完成工作量的 2% 收取，矿池费用另计。

[Privacy · Конфиденциальность · 隐私](PRIVACY.md) · [MITNC-1.0](LICENSE.txt) · [Third-party notices · Лицензии · 第三方声明](THIRD-PARTY-NOTICES.md)
