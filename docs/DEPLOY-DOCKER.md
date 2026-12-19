# Docker 部署指南

## 1. 构建并启动

```bash
cp .env.example .env    # 按需修改
docker compose up -d --build
docker compose logs -f mailhub
```

访问 `http://127.0.0.1:8080/setup` 完成初始化。

> 当前仓库开发环境未安装 Docker，`docker build` / `docker compose up` 未在本机实际执行；Dockerfile 采用多阶段构建，运行阶段只携带服务端/配置工具打包产物、前端静态资源与 `better-sqlite3` 原生模块及其依赖。首次在目标机器构建时如遇镜像拉取或原生模块编译问题，请检查网络与构建日志。

## 2. 数据卷

`docker-compose.yml` 声明了三个命名卷：

| 卷 | 容器路径 | 内容 |
| --- | --- | --- |
| `mailhub-data` | `/data` | SQLite 数据库、密钥、原始邮件、附件 |
| `mailhub-backups` | `/backups` | 备份目录 |
| `mailhub-logs` | `/logs` | 运行日志 |

备份：

```bash
docker compose exec mailhub node runtime/cli.js backup --root /app --label docker-backup
docker compose exec mailhub node runtime/cli.js list --root /app
```

恢复（先停止服务，或恢复后重启）：

```bash
docker compose stop mailhub
docker compose run --rm mailhub node runtime/cli.js restore --root /app --name mailhub-YYYYMMDD-HHmmss
docker compose start mailhub
```

> 容器中 `MAILHUB_DATA_DIR=/data`、`MAILHUB_BACKUP_DIR=/backups`，CLI 通过环境变量解析相同目录。

## 3. 环境变量

在 `.env` 中设置（Compose 会读取）：

- `MAILHUB_PUBLIC_URL`：公开访问地址，例如 `https://mail.example.com`
- `MAILHUB_SEND_DRIVER`：`none | smtp | provider_api`，配合 `MAILHUB_SMTP_*` 或 `MAILHUB_PROVIDER_*`
- `MAILHUB_RECEIVE_DRIVER`：`none | cloudflare | imap`
- `MAILHUB_SESSION_SECRET`、`MAILHUB_DATA_ENCRYPTION_KEY`：不设置时容器会在 `/data` 自动生成并持久化
- 端口映射：修改 `docker-compose.yml` 中 `ports` 左侧宿主机端口（例如 `"18080:8080"`）；容器内监听端口由 `MAILHUB_HTTP_PORT` 控制

## 4. HTTPS 与反向代理

推荐在 Docker 前置 Nginx / Caddy / Traefik 或 Cloudflare Tunnel 终止 TLS，并设置：

- `MAILHUB_PUBLIC_URL=https://mail.example.com`
- `MAILHUB_TRUST_PROXY=true`（Compose 已默认开启）
- 如直接启用容器内 HTTPS：挂载证书到 `/certs`，设置 `MAILHUB_HTTPS_ENABLED=true`、`MAILHUB_HTTPS_PORT=8443`、`MAILHUB_TLS_CERT=/certs/fullchain.pem`、`MAILHUB_TLS_KEY=/certs/privkey.pem`，并开放 `8443` 端口与持久化挂载 `/app/config/network.json`。

## 5. 健康检查与故障排查

镜像内建 `HEALTHCHECK` 调用 `/api/v1/health`。也可手动检查：

```bash
curl http://127.0.0.1:8080/api/v1/health
docker compose ps
docker compose logs --tail=200 mailhub
```

- 修改了 `config/network.json` 但配置不合法时，容器入口脚本会尝试回退 `network.last-good.json`，否则删除损坏配置并使用环境变量/默认网络配置启动。
- 如宿主机端口被占用，请修改 `docker-compose.yml` 的映射端口。
- 数据持久化在命名卷中；升级镜像前请执行备份并保留卷。
