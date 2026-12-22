# File verification · Проверка файлов · 文件校验

Download `SHA256SUMS.txt` alongside your chosen package. Compare its entry with the PowerShell output for that file. PrlMiner 2.2.0 is distributed without a Windows publisher signature.

Скачайте `SHA256SUMS.txt` вместе с выбранным файлом и сравните контрольную сумму с результатом команды PowerShell. Версия 2.2.0 поставляется без подписи издателя Windows.

下载所选安装包或压缩包及 `SHA256SUMS.txt`，在下载目录运行对应的 PowerShell 命令，核对同名文件的校验值。2.2.0 未使用 Windows 发布者签名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\PrlMiner.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\PrlMiner.zip
```

Keep Windows security protections enabled. Stop if the checksums differ. Keep wallet secrets and personal information out of public reports.

Оставьте защиту Windows включённой. При несовпадении контрольных сумм остановите установку. Храните данные кошелька и личную информацию в тайне.

请保持 Windows 安全防护开启。校验值不一致时停止安装。反馈问题时请勿公开钱包凭据和个人信息。
