# MailHub 构建报告

- 生成时间（UTC）：2026-12-19T08:16:53.570Z
- 发布目标：all
- 版本：1.0.0-rc.1
- Node：v22.23.4 / win32 x64
- 总体状态：PASS（含外部阻塞项）

## 1. 构建命令执行结果

| 步骤 | 命令 | 状态 | 耗时(ms) | 退出码 |
| --- | --- | --- | ---: | ---: |
| build:server | `pnpm build:server` | PASS | 2689 | 0 |
| build:web | `pnpm build:web` | PASS | 11589 | 0 |
| build:configurator | `pnpm build:configurator` | PASS | 2365 | 0 |
| worker:build | `pnpm worker:build` | PASS | 6196 | 0 |

## 2. 发布包

| 文件 | 文件数 | 大小 | SHA256 |
| --- | ---: | ---: | --- |
| MailHub-Windows-x64.zip | 65 | 2.27 MB | `c6d08e6927f85fe87db0eacdb6b6bcd0e38f483460213c4a689862ecbe5cd214` |
| MailHub-Cloudflare.zip | 13 | 360.3 KB | `adca6fecea0098d6565a8c402cd5d223a937ee683ef6671f5901d3a793a10409` |
| MailHub-Docker.zip | 128 | 282.8 KB | `da53215d2623b362f9dfba14b903fbf4ebcbe284ac45d734d188e4b3a4a2fe03` |
| MailHub-SourceCode.zip | 191 | 7.00 MB | `dfc5a6972dafc3dce8cbbd56a4794f54eb18e6d1181d4b9a63db9aa75b443e48` |
| MailHub-Documents.zip | 31 | 6.69 MB | `6fdf22bed2e220c6f8569773ddea4dfd95aee8994f718ed0d25d3fdb0e60ee41` |

禁止项检查：每个 ZIP 在写入前均经过敏感/禁止文件扫描（禁止 `.env`、`.dev.vars`、真实密钥、`network.json`、数据库、日志、data/backups、node_modules、.git 等），全部通过。

## 3. 目标平台与外部验证

| 验证项 | 状态 | 说明 |
| --- | --- | --- |
| 服务端打包产物 --show-config | PASS | 配置解析成功 |
| 配置工具打包产物 --show-config | PASS | 配置读取成功 |
| Docker 镜像实际构建 | BLOCKED | 当前环境未安装或未启动 Docker，无法执行 docker build；Dockerfile / docker-compose.yml 已打包并通过静态文本检查。 |
| Cloudflare 实际部署 | BLOCKED | 需要真实 Cloudflare 账号与域名授权；已通过 pnpm worker:build（wrangler deploy --dry-run）验证打包与绑定。 |
| 真实 SMTP/IMAP/服务商 API 收发信 | BLOCKED | 缺少真实邮箱/域名/服务商密钥授权；已通过 Noop 适配器与队列集成测试验证业务闭环。 |

## 4. 外部阻塞项

- Docker 镜像实际构建：环境未安装/未启动 Docker（BLOCKED）
- Cloudflare 实际部署：缺少真实账号/域名/D1/R2/Queues 授权（BLOCKED）
- 真实 SMTP/IMAP/服务商 API 收发信：缺少外部凭据授权（BLOCKED）

## 5. 测试报告

最新测试实际执行结果见 `TEST_REPORT.md`（由 `pnpm verify` 生成，状态仅使用 PASS / FAIL / BLOCKED / SKIPPED / NOT_RUN）。
