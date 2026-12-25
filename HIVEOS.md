# PrlMiner 2.2.1 · HiveOS

**Installation URL · Ссылка для установки · 安装地址**

```text
https://github.com/SebastianOttOssss/PrlMiner/releases/download/v2.2.1/prlminer-2.2.1.tar.gz
```

## English

Select **Custom miner** in the Flight Sheet. Use a direct download URL ending in `/prlminer-2.2.1.tar.gz`. Keep the archive name unchanged. Choose **Configure in miner** for the pool and enter one pool URL. Apply the Flight Sheet and check the hashrate and accepted shares for each rig. The developer fee is **2% of completed work**. Pool fees are separate.

## Русский

В полётном листе выберите **Custom miner**. Укажите прямую ссылку на архив с окончанием `/prlminer-2.2.1.tar.gz`. Сохраните имя архива. Для пула выберите **Configure in miner** и укажите один адрес пула. Примените полётный лист и проверьте хешрейт и количество принятых шар на каждом риге. Комиссия разработчика составляет **2% от объёма выполненной работы**. Комиссия пула взимается отдельно.

## 中文

在飞行表中选择 **Custom miner**，使用以 `/prlminer-2.2.1.tar.gz` 结尾的直链，保留压缩包原名。矿池选择 **Configure in miner**，填写一个矿池地址。应用飞行表后，核对各台矿机的算力和接受份额。开发费为**已完成工作量的 2%**，矿池费用另计。

| Field · Поле · 字段 | Example · Пример · 示例 |
|---|---|
| Miner name | `prlminer` |
| Hash algorithm | `pearl` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `stratum+ssl://hk.pool.peryn.ai:3443` |
| Pass | `x` |
| Extra config arguments | `--devices 0,1` |

## Options · Параметры · 选项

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
