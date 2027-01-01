# PrlMiner 2.3.3 · HiveOS

**Installation URL · Ссылка для установки · 安装地址**

```text
https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.3.3/prlminer-2.3.3.tar.gz
```

## English

Select **Custom miner** in the Flight Sheet. Use a direct download URL ending in `/prlminer-2.3.3.tar.gz`. Keep the archive name unchanged. Choose **Configure in miner** for the pool and enter one pool URL. Apply the Flight Sheet and check the hashrate and accepted shares for each rig. The developer fee is **2% of completed work**. Pool fees are separate.

## Русский

В полётном листе выберите **Custom miner**. Укажите прямую ссылку на архив с окончанием `/prlminer-2.3.3.tar.gz`. Сохраните имя архива. Для пула выберите **Configure in miner** и укажите один адрес пула. Примените полётный лист и проверьте хешрейт и количество принятых шар на каждом риге. Комиссия разработчика составляет **2% от объёма выполненной работы**. Комиссия пула взимается отдельно.

## 中文

在飞行表中选择 **Custom miner**，使用以 `/prlminer-2.3.3.tar.gz` 结尾的直链，保留压缩包原名。矿池选择 **Configure in miner**，填写一个矿池地址。应用飞行表后，核对各台矿机的算力和接受份额。开发费为**已完成工作量的 2%**，矿池费用另计。

| Field · Поле · 字段 | Example · Пример · 示例 |
|---|---|
| Miner name | `prlminer` |
| Hash algorithm | `pearl` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `stratum+ssl://hk.pool.peryn.ai:3443` |
| Pass | `x` |
| Extra config arguments | `--devices 0,1` |

## Options · Параметры · 选项

| Extra config arguments | Result · Результат · 效果 |
|---|---|
| `--xbar-ratio 0.6` | All selected RTX 50 cards · Все выбранные RTX 50 · 所选 RTX 50 统一使用 0.6 |
| `--devices 2,0,1 --xbar-ratio 0.6,off,0.4` | GPU2 → 0.6, GPU0 → off, GPU1 → 0.4 |
| `--xbar-offset -300 --sys-offset -450` | XBAR −300 MHz · SYS −450 MHz |

Off by default. Use `--xbar-ratio` (0.05–1.00) on cards with native ratio control. On other compatible RTX 50 cards, set `--xbar-offset` and `--sys-offset` independently from −1000 to 0 MHz in whole MHz. Omit a setting or use `off` to leave it unchanged. Zero sets the offset to 0 MHz. The miner uses only the supported mode on each card and attempts to restore the previous settings on exit. See [LINUX.md](LINUX.md) for driver requirements, permissions and recovery.

По умолчанию выключено. На картах со штатным коэффициентом используйте `--xbar-ratio` (0.05–1.00). На остальных совместимых RTX 50 задайте `--xbar-offset` и `--sys-offset` отдельно, целыми числами от −1000 до 0 МГц. Пропуск параметра или `off` сохраняет текущее значение. Ноль обнуляет смещение. Майнер выбирает поддерживаемый режим для каждой карты и при выходе пытается восстановить прежние настройки. Требования к драйверу, права и восстановление описаны в [LINUX.md](LINUX.md).

默认关闭。列表按选卡顺序填写。支持原生比例的卡使用 `--xbar-ratio`（0.05～1.00）。其他兼容的 RTX 50 可用 `--xbar-offset` 和 `--sys-offset` 分别设置整数偏移，范围为 −1000 至 0 MHz。省略参数或填 `off` 表示不改，填 `0` 表示设为 0 MHz。每张卡只应用支持的模式，退出时尝试恢复原设置。驱动要求、权限及恢复方法见 [LINUX.md](LINUX.md)。

- For all supported GPUs, leave extra arguments empty. Use `./PrlMiner --list-devices` to see the GPU indexes. For pool account login use `ACCOUNT.%WORKER_NAME%` and add `--account-login`. For Russian logs add `--lang ru`. Use the Pass field for the pool password.
- Чтобы задействовать все поддерживаемые видеокарты, оставьте поле дополнительных аргументов пустым. Номера карт можно посмотреть командой `./PrlMiner --list-devices`. Для входа по имени аккаунта на пуле укажите `ACCOUNT.%WORKER_NAME%` и добавьте `--account-login`. Для журнала на русском языке добавьте `--lang ru`. Пароль пула укажите в поле Pass.
- 使用全部兼容显卡时，额外参数留空。运行 `./PrlMiner --list-devices` 查看编号。按矿池账号登录时，模板填 `ACCOUNT.%WORKER_NAME%`，将 ACCOUNT 换成账号，并添加 `--account-login`。俄语日志添加 `--lang ru`。矿池密码填在 Pass 字段。

## GPU check · Проверка видеокарт · 显卡检查

```bash
cd /hive/miners/custom/prlminer
./PrlMiner --check
```

- RTX 50 requires a CUDA 13 compatible NVIDIA driver. Intel Arc needs the Intel OpenCL runtime, including the Intel Graphics Compiler. Wait for driver installation to finish before starting.
- Для RTX 50 нужен драйвер NVIDIA с поддержкой CUDA 13. Для Intel Arc требуется среда выполнения Intel OpenCL с компилятором Intel Graphics Compiler. Дождитесь завершения установки драйвера.
- RTX 50 需要支持 CUDA 13 的 NVIDIA 驱动。Intel Arc 需要完整的 Intel OpenCL 运行时和 Intel Graphics Compiler。请等驱动安装完成后再启动。
