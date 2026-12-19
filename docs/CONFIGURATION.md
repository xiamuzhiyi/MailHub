# 配置说明

## 1. 配置优先级

```text
CLI 参数  >  环境变量  >  .env 文件  >  config/network.json  >  默认值
```

- CLI 示例：`node apps/server/dist/index.js --port 9527 --host 0.0.0.0 --save-config`
- `.env` 位于项目根目录（Compose 部署时通过 `env_file` 或环境变量传入）
- `config/network.json` 由 `configure.bat` / API `/api/v1/network` 维护
- 启动成功且带 `--save-config` 时写回 `network.json`；启动失败自动尝试 `network.last-good.json`

## 2. 网络默认值

| 项 | 默认 | 说明 |
| --- | --- | --- |
| HTTP | `127.0.0.1:8080` | 可自定义端口与监听地址 |
| HTTPS | `8443`（默认关闭） | 启用需提供 PEM 证书与私钥 |
| API / WebSocket / 管理后台 | 共用 WebUI 端口 | 可按需启用独立端口（默认候选 8081/8082/8083） |
| 反向代理 | 关闭 | `trustProxy` / `PUBLIC_URL` 配合 |
| 局域网访问 | 关闭 | 监听地址改为 `0.0.0.0` 或设置 `allowLanAccess=true` |
| 重定向 HTTPS | 关闭 | `redirectToHttps=true` 开启 |

固定邮件协议端口（不可修改、不参与 Web 端口冲突检测）：SMTP 25、SMTP Submission 587、SMTP TLS 465、IMAP STARTTLS 143、IMAPS 993、POP3 STARTTLS 110、POP3S 995。邮箱地址永远不包含 Web 服务端口。

配置校验规则：端口为 1–65535 整数；同机监听端口不得冲突；保留邮件端口不可作为 Web 端口；HTTPS 启用时证书/私钥路径必须存在；非法配置会被拒绝保存/启动。

## 3. CLI 参数

### 服务端（`apps/server/dist/index.js` / `runtime/index.js`）

| 参数 | 说明 |
| --- | --- |
| `--port, -p <端口>` | 覆盖 HTTP 端口 |
| `--host, -H <地址>` | 覆盖监听地址 |
| `--https` / `--https-port <端口>` | 启用 HTTPS / 覆盖端口 |
| `--cert <路径>` / `--key <路径>` | HTTPS 证书与私钥 |
| `--config, -c <路径>` | 指定 network.json 路径 |
| `--root <目录>` | 根目录（默认自动探测） |
| `--data-dir <目录>` | 数据目录（默认 `<root>/data`） |
| `--save-config` | 启动成功后将本次网络配置写回 network.json |
| `--show-config` | 打印最终生效配置后退出 |
| `--no-scheduler` | 禁用内置 60 秒调度器 |
| `--trust-proxy` | 信任反向代理头 |
| `--help, -h` | 帮助 |

### 配置工具（`configure.bat` / `apps/configurator/dist/index.js`）

交互式 22 项菜单，另支持：`--show-config`、`--silent --port <p>`、`--https-port <p>`、`--host <addr>`、`--api-port <p>`、`--admin-port <p>`、`--public-url <url>`、`--save-config`、`--reset-network`、`--restore-last-good`、`--start`、`--stop`、`--restart`、`--status`、`--backup [备注]`、`--diagnose`、`--help`。环境变量 `MAILHUB_ROOT` 可指定根目录（bat 自动设置）。配置工具不绕过认证读取邮件。

### 维护 CLI（`runtime/cli.js` / `apps/server/dist/cli.js`）

- `backup --root <根> [--label <备注>]`
- `list --root <根>`
- `restore --root <根> --name <备份目录名>`（恢复前自动创建安全备份；完成后需重启服务）

## 4. 环境变量

见根目录 `.env.example`。主要变量：

| 变量 | 说明 |
| --- | --- |
| `MAILHUB_HTTP_PORT` / `MAILHUB_BIND_ADDRESS` | 网络覆盖 |
| `MAILHUB_HTTPS_ENABLED` / `MAILHUB_HTTPS_PORT` / `MAILHUB_TLS_CERT` / `MAILHUB_TLS_KEY` | HTTPS |
| `MAILHUB_PUBLIC_URL` | 公开访问地址（用于生成 DNS 记录提示、Cookie Secure 判定等） |
| `MAILHUB_DATA_DIR` / `MAILHUB_BACKUP_DIR` / `MAILHUB_LOG_DIR` | 目录 |
| `MAILHUB_SESSION_SECRET` / `MAILHUB_DATA_ENCRYPTION_KEY` | 密钥（不设置则自动生成到 data 目录） |
| `MAILHUB_ALLOW_REGISTRATION` / `MAILHUB_ENABLE_MFA` / `MAILHUB_TRUST_PROXY` | 安全开关 |
| `MAILHUB_SESSION_TTL_HOURS` / `MAILHUB_REMEMBER_ME_DAYS` | 会话时长 |
| `MAILHUB_RECEIVE_DRIVER` / `MAILHUB_SEND_DRIVER` | `none | cloudflare | imap` / `none | smtp | provider_api` |
| `MAILHUB_SMTP_*` | SMTP 发信配置 |
| `MAILHUB_PROVIDER` / `MAILHUB_PROVIDER_API_KEY` / `MAILHUB_PROVIDER_FROM` / `MAILHUB_PROVIDER_DOMAIN` / `MAILHUB_PROVIDER_ENDPOINT` | 服务商 API 发信 |
| `MAILHUB_MAX_ATTACHMENT_MB` / `MAILHUB_MAX_MESSAGE_MB` | 大小限制 |

系统设置（后台「系统设置」可修改并持久化到数据库）：`system.name`、`system.locale`、`system.timezone`、`security.allow_registration`、`security.require_approval`、`branding.primary_color`、`branding.logo_text`。

## 5. 配置备份与恢复

- 每次保存 `network.json` 前，旧的有效配置写入 `config/network.last-good.json`
- 服务启动失败自动回退 last-good 并重试；再次失败则退出并记录日志
- 手动恢复：`configure.bat --restore-last-good`；恢复默认：`configure.bat --reset-network`
- 数据备份：`backup.bat` / 后台「备份」页 / 配置工具第 15 项；恢复前会自动创建 `restore-pre-*` 安全备份
