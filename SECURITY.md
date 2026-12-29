# File verification · Проверка файлов · 文件校验

Download [`SHA256SUMS.txt`](https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/SHA256SUMS.txt) and your package to the same directory. Run the command for your platform and check the filename and SHA-256 value.

Скачайте `SHA256SUMS.txt` и выбранный пакет в один каталог. Выполните команду для вашей системы и проверьте имя файла и контрольную сумму SHA-256.

将 `SHA256SUMS.txt` 和所选安装包下载到同一目录，运行对应系统的命令，核对文件名和 SHA-256 校验值。

### Windows

PrlMiner 2.3.3 for Windows is unsigned. · Версия 2.3.3 для Windows поставляется без подписи издателя. · Windows 2.3.3 版未使用发布者签名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\PrlMiner.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\PrlMiner.zip
```

### Linux · HiveOS

```bash
sha256sum --check --ignore-missing SHA256SUMS.txt
```

Keep Windows security protections enabled. Stop if the checksums differ. Keep wallet secrets and personal information out of public reports.

Оставьте защиту Windows включённой. При несовпадении контрольных сумм остановите установку. Храните данные кошелька и личную информацию в тайне.

请保持 Windows 安全防护开启。校验值不一致时停止安装。反馈问题时请勿公开钱包凭据和个人信息。
