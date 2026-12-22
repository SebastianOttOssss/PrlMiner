# PrlMiner CLI 2.2.0

[Windows](README.en.md) · [Linux](LINUX.md) · [HiveOS](HIVEOS.md)

[Русский](README.ru.md) · Run `PrlMiner.exe --lang ru --help` for Russian help.

PrlMiner 自有部分采用 [MITNC-1.0](LICENSE.txt)。Third-party components retain [their own terms](THIRD-PARTY-NOTICES.md).

请在完整解压后的目录运行。示例中的地址和账号均为占位符。Use a public address or an account that belongs to you. The examples contain no real payout credentials.

### Linux x64

```bash
./PrlMiner --check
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
.\PrlMiner.exe YOUR_PRL_ADDRESS --worker rig01
.\PrlMiner.exe --pool stratum+ssl://pool.example:1234 --wallet YOUR_PRL_ADDRESS --worker rig01 --devices 0,2
.\PrlMiner.exe --pool f2pool --account YOUR_ACCOUNT --worker rig02
.\PrlMiner.exe --pool stratum+tls://pool.example:1234 --account YOUR_ACCOUNT --pass-stdin --duration 300
```

### Options · Параметры · 参数

| 参数 / Option | 含义 / Behavior |
|---|---|
| `--lang ru`, `--lang zh`, `--lang auto` | 俄语、中文或跟随系统（默认）。Also works with standalone commands. |
| `--tui` | 交互终端默认启用实时面板。Tab switches between mining and hardware. PgUp/PgDn change pages. Q stops mining. |
| `--no-tui` | 滚动日志。Use scrolling logs for scripts and redirected output. |
| `--help`, `--version` | 显示说明或版本后退出。No mining. |
| `--verify-package` | 校验程序文件。Check program files. |
| `--check`, `--list-devices` | 检查本地文件和兼容设备，不登录矿池。Device checks can load GPU drivers. |
| `--wallet` | PRL 主网公开地址，也可作为首个位置参数。Public payout address. |
| `--account` | 指定矿池账号。Account login can also use `--wallet YOUR_ACCOUNT --account-login`. |
| `--pool` | `kryptex` 为默认值。Use `f2pool` or one custom endpoint. Plain host:port and TCP use no encryption. |
| `--worker` | 1–32 个英文字母、数字、下划线或连字符。Defaults to PrlMiner. |
| `--devices` | 使用本次设备列表中从 0 开始的序号，逗号分隔。Default all supported cards. |
| `--pass-stdin` | 从标准输入读一行，交互式输入不回显。Use for a private pool password only. |
| `--pass` | 默认 x。Only for public options such as d=1000. Visible in the command line and shell history. |
| `--duration` | 开挖后最多运行 1–86400 秒。Omit to run until Ctrl+C. |

A/R/S — Accepted / Rejected / Stale · Принятые / отклонённые / устаревшие шары · 接受 / 拒绝 / 过期

**Ctrl+C** — Stop mining · Остановить майнинг · 停止挖矿

Developer fee is 2% of completed work. Pool fees are separate.

Комиссия разработчика — 2% от объёма выполненной работы. Комиссия пула взимается отдельно.

开发费按已完成工作量的 2% 收取，矿池费用另计。

[Privacy](PRIVACY.md) · [MITNC-1.0](LICENSE.txt)
