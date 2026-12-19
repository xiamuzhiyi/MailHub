# Cloudflare Workers 部署指南

发布包：`release/MailHub-Cloudflare.zip`（含打包后的 `index.js`、`web/` 静态资源、`migrations/`、`wrangler.jsonc`、`.dev.vars.example` 与文档）。

## 1. 前置条件（需要外部授权）

- Cloudflare 账号与已登录的 Wrangler（`npx wrangler login`）
- 一个可管理的域名（接入 Cloudflare DNS）
- 服务商 API 发信密钥（可选，例如 Resend / Mailgun / Postmark / SendGrid）

## 2. 创建资源

```bash
npx wrangler d1 create mailhub
npx wrangler r2 bucket create mailhub-storage
npx wrangler r2 bucket create mailhub-storage-preview
npx wrangler queues create mailhub-inbound
npx wrangler queues create mailhub-outbound
```

将 `npx wrangler d1 create mailhub` 输出的 `database_id` 填入 `wrangler.jsonc` 的 `d1_databases[0].database_id`（替换 `REPLACE_WITH_YOUR_D1_DATABASE_ID`）。按需修改 `r2_buckets[0].bucket_name` 与队列名称。

## 3. 初始化数据库

```bash
npx wrangler d1 migrations apply mailhub --remote
```

迁移文件位于 `migrations/0001_init.sql`（30+ 张表、角色种子数据、唯一索引）。

## 4. 配置密钥（不要写进 wrangler.jsonc）

```bash
npx wrangler secret put SESSION_SECRET          # 至少 32 字节随机值，例如 openssl rand -hex 32
npx wrangler secret put DATA_ENCRYPTION_KEY     # 用于 AES-GCM 加密保存 Cloudflare/服务商令牌
npx wrangler secret put SETUP_SECRET            # 可选：首次 /setup 一次性安装口令
npx wrangler secret put PROVIDER_API_KEY        # 可选：服务商 API 发信密钥
```

非敏感变量在 `wrangler.jsonc` 的 `vars` 中设置：`APP_ENV`、`PROVIDER`、`PROVIDER_FROM`、`PROVIDER_DOMAIN`；可选 `PUBLIC_URL`。

本地开发可复制 `.dev.vars.example` 为 `.dev.vars` 填写。

## 5. 部署

```bash
npx wrangler deploy
```

检查：

```bash
npx wrangler tail
curl https://<your-worker>.workers.dev/api/v1/health
```

自定义域名：在 Cloudflare Dashboard → Workers → `mailhub` → Settings → Domains & Routes 添加 Custom Domain，并将 `PUBLIC_URL` 设为该域名。

## 6. 绑定与运行机制

Worker 入口按 `fetch` / `email` / `queue` / `scheduled` 四类事件工作：

| 绑定 | 类型 | 用途 |
| --- | --- | --- |
| `DB` | D1 | 业务数据库 |
| `MAIL_STORAGE` | R2 | 原始邮件、附件 |
| `ASSETS` | Static Assets | 前端 WebUI（`web/`，SPA 回退） |
| `INBOUND_QUEUE` | Queue | 收信异步处理（未绑定时 email 事件同步解析入库） |
| `OUTBOUND_QUEUE` | Queue | API 发信后入队，由 queue 消费者调用服务商 API 发送并更新投递状态 |

- `fetch`：`/api/v1/*` 复用同一套 Hono API；其余请求交给 `ASSETS`。
- `email`：读取原始邮件 → 存入 R2 → 入队 `INBOUND_QUEUE`（或同步处理）→ 解析收件人（邮箱 → 别名 → Catch-All）→ 幂等入库 → 应用规则。
- `scheduled`：Cron `* * * * *` 执行 `runDueTasks`（提升定时邮件、处理发信队列、清理会话与垃圾箱、回收陈旧任务）。
- 域名 DNS 检测在 Worker 中通过 DoH（`https://cloudflare-dns.com/dns-query`）查询 TXT / MX。

## 7. 接入 Cloudflare Email Routing 收信

1. 在 Cloudflare Dashboard → Email Routing 为域名启用 Email Routing 并配置 MX/SPF 记录（MailHub 后台「域名管理 → 查看 DNS 记录」提供参考）。
2. 添加 Catch-all 规则：Action 选择 **Send to a Worker**，目标选择已部署的 `mailhub` Worker。
3. 在 MailHub 后台添加该域名，将创建时显示一次的 TXT 验证令牌添加到 `_mailhub-verify.<domain>`，然后点击「检测 DNS」。
4. 为域名创建邮箱或别名，或启用 Catch-All 指向邮箱；向任意 `<name>@<domain>` 发信验证收件入库。
5. 发信需要配置 `PROVIDER_API_KEY` 等服务商信息，域名验证通过且邮箱/域名允许发信后，邮件进入 `OUTBOUND_QUEUE` 发送。

> 云端与本地数据是两套独立存储。如需从本地迁移到云端，请在本地创建备份（`backup.bat`），配合 `wrangler d1 execute` / `wrangler r2 object put` 导入；或在本地通过 IMAP 同步作为过渡。当前版本未提供自动云同步命令。

## 8. Cloudflare Tunnel（本地部署 + 云端收信）

若希望在 Windows 本地运行完整服务（SQLite 本地存储），同时通过 Cloudflare 收信：

1. 本地运行 `install.bat --silent --port 8080`，并完成初始化。
2. 部署本 Worker 仅用于接收 Email Routing 事件？推荐方式：使用 `cloudflared tunnel --url http://127.0.0.1:8080` 将本地 WebUI 暴露为 HTTPS，或使用 Cloudflare Tunnel 命名隧道绑定域名。
3. 收信 Cloudflare Email Routing 指向一个转发 Worker，将原始 MIME POST 到你的本地公网地址 `/api/v1/...` 并携带鉴权（当前版本未提供内置 HMAC 入站端点，可参考 Worker 的 `email()` 逻辑扩展）。**该混合模式需自行完成安全鉴权配置，属于未自动化验证的外部集成项。**

## 9. 常见问题

- `wrangler deploy` 报 D1 绑定错误：确认 `database_id` 已替换为真实 ID，而非占位符。
- 收信 500：查看 `wrangler tail`；确认 R2 绑定名 `MAIL_STORAGE` 与队列已创建。
- 发信一直 `queued`：确认 `OUTBOUND_QUEUE` 消费者已生效、`PROVIDER_API_KEY` 已设置、域名 `status=active` 且 `send_enabled=1`。
- 首次 /setup 提示缺少安装口令：检查是否设置了 `SETUP_SECRET`，若设置需在请求头 `x-mailhub-setup-secret` 或初始化页面入口提供。
- 自定义域名无法访问：确认 Custom Domain 已绑定，且 `PUBLIC_URL` 使用 `https://`。
