# PrlMiner 2.3.3 · Windows x64

增加了 GZIP v2 功能。 增加了自定义份额难度功能。

[Linux 命令行版](LINUX.md#中文) · [HiveOS](HIVEOS.md#中文)

**PrlMiner 仅支持 Pearl 硬分叉后的 V4 FP8 挖矿。** 请选择下发 V4 FP8 任务的矿池。

NVIDIA GeForce RTX 50 · Intel Arc A770 / A750

**开发费为已完成工作量的 2%**。矿池费用另计。

应用调频方案时，RTX 5060 Ti 及以下型号的显存频率设为 7001 MHz，RTX 5070 及以上设为 810 MHz。开挖时若 Windows 提示授权提高挖矿优先级，取消后仍可挖矿。

## 快速开始

在「收益优化」中选中 RTX 50 并打开开关。支持原生比例的卡可输入 0.05 至 1.00 的联动比例，其他兼容卡显示 XBAR 和 SYS 两条滑块，各可设置 −1000 至 0 MHz。点击「应用比例」或「应用偏移」并确认 Windows 授权。各卡开关默认关闭，最小化到托盘时继续生效。关闭开关或退出时尝试恢复原设置。

图形版打开后按向导选择显卡，填写 PRL 公开收款地址或创建本机钱包。请在开始挖矿和升级前备份钱包。可在左侧栏底部选择界面语言，保存后重启生效。

命令行版将 PrlMiner.zip 解压到单独的文件夹，在该目录打开 PowerShell。把 YOUR_PRL_ADDRESS 替换为你的 PRL 公开收款地址。

```powershell
.\PrlMiner.exe --list-devices
.\PrlMiner.exe YOUR_PRL_ADDRESS --worker rig01
```

兼容的终端默认显示实时面板。按 **Tab** 切换挖矿统计与硬件监控，**PgUp/PgDn** 翻页，**Q** 停止挖矿。添加 `--no-tui` 可使用滚动日志。

[命令行参数](CLI.md) · [隐私说明](PRIVACY.md) · [文件校验](SECURITY.md)

[MITNC-1.0](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.md)
