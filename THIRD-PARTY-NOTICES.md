# Third-party notices · Уведомления о сторонних компонентах · 第三方软件声明

## English

[MITNC-1.0](LICENSE.txt) covers only PrlMiner's own work. It grants no additional rights to third-party components. Each package includes applicable third-party grants and notices under `licenses`. References to third-party names identify the respective components and do not imply endorsement.

For Linux and HiveOS, see `THIRD-PARTY-NOTICES.md` and `licenses/` in the downloaded package.

## Русский

Лицензия [MITNC-1.0](LICENSE.txt) распространяется только на собственные разработки PrlMiner. Сторонние компоненты сохраняют свои лицензии. Упоминание компонентов не означает одобрения продукта их авторами. Применимые тексты лицензий находятся в каталоге `licenses`. Для Linux и HiveOS см. также `THIRD-PARTY-NOTICES.md` в соответствующем архиве.

## 简体中文

PrlMiner 自有部分采用 [MITNC-1.0](LICENSE.txt)，不改变第三方组件的授权范围。第三方组件适用各自的许可条款。版权和完整文本在二进制分发包的 `licenses` 目录中。Linux 和 HiveOS 的声明见各自压缩包内的 `THIRD-PARTY-NOTICES.md` 和 `licenses/` 目录。 提及第三方组件不代表其作者为本产品背书。

## Windows

| Scope · Область · 范围 | Components · Компоненты · 组件 | Files · Файлы · 许可文件 |
|---|---|---|
| GUI + CLI | [mldsa-native 2.1.0](https://github.com/pq-code-package/mldsa-native/tree/v2.1.0) | `mldsa-native.txt` |
| GUI + CLI | Microsoft .NET runtime 10.0.13, Microsoft.Data.Sqlite, System.Drawing.Common, SystemEvents, QRCoder 1.6.0, SQLitePCLRaw 2.1.13 and SQLite | `dotnet/` |
| GUI + CLI | Microsoft VC143 CRT and OpenMP app-local runtimes, Copyright Microsoft Corporation | [Visual Studio redistribution terms](https://learn.microsoft.com/en-us/visualstudio/releases/2022/redistribution) |
| GUI + CLI | CPython, standard library, Expat, libffi, SQLite, zlib, libmpdec, liblzma and Cython | `Python-3.13.13.txt`, `python/`, `Cython.txt` |
| GUI + CLI | OpenSSL 3.0.19. Copyright 1998-2026 The OpenSSL Authors. All rights reserved. | Apache 2.0 in `python/OpenSSL-3.0.19.txt` |
| GUI + CLI | CUDA Toolkit 13.0 static runtime, NVIDIA CUTLASS 4.4.2, NVML headers | `CUDA.txt`, `CUTLASS.txt`, `go-nvml.txt` |
| GUI + CLI | Intel oneAPI OpenCL loader, OpenCL headers, Intel notices | `intel/` |
| GUI + CLI | Pearl, Plonky2, Rust standard library and runtime dependencies, BLAKE3 | `Pearl*.txt`, `Plonky2-*.txt`, `rust/` |
| GUI | Windows Desktop runtime, Inno Setup and [Simplified Chinese translation](https://jrsoftware.org/files/istrans/) maintained by Zhenghan Yang | `dotnet/WindowsDesktop-LICENSE.txt`, `dotnet/WPF-notices.txt`, `dotnet/WinForms-notices.txt`, `Inno-Setup.txt`, `Inno-Setup-Chinese-MIT.txt` |
| GUI | Oyster 1.5.0, Pearl wallet, Go 1.26.6, Go modules and Rust bindings | `oyster/`, `Go.txt`, `rust/Wallet-components.txt` |

This software contains source code provided by NVIDIA Corporation. NVIDIA SDK redistributables are provided only as part of the application under the applicable [CUDA distribution terms](https://docs.nvidia.com/cuda/archive/13.0.0/eula/index.html). Device drivers, the standalone Pearl Wallet installer, development tools and third-party mining applications are not included. SQLite core is [public domain](https://www.sqlite.org/copyright.html). The Rust notice collection covers the Windows engine and the Windows wallet binding dependency sets. Some notices also cover optional features excluded from these packages.

Это программное обеспечение содержит исходный код NVIDIA Corporation. Компоненты NVIDIA SDK распространяются только в составе приложения на условиях лицензии CUDA. Драйверы, отдельный установщик Pearl Wallet, инструменты разработки и сторонние майнеры не входят в комплект. Ядро SQLite находится в общественном достоянии. Уведомления Rust охватывают зависимости вычислительного модуля и кошелька для Windows, включая некоторые необязательные функции, отсутствующие в поставке.

本软件包含 NVIDIA Corporation 提供的源代码。NVIDIA SDK 可再分发组件仅作为应用的一部分按 CUDA 许可分发。软件包不含驱动、独立的 Pearl Wallet 安装程序、开发工具或第三方挖矿程序。SQLite 核心属于公有领域。Rust 声明涵盖 Windows 计算组件和钱包绑定的依赖，部分声明也涉及未随包分发的可选功能。
