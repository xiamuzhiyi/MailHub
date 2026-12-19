# Windows 部署指南

## 1. 环境要求

- Windows 10 / 11 x64（或 Windows Server 2019+）
- Node.js 20 LTS 或更高版本（发布包 `runtime/` 已包含服务端与配置工具打包产物，仅需 Node.js 运行时）
- 可用端口：默认 HTTP `8080`、HTTPS `8443`（可在安装时自定义）

## 2. 使用发布包安装

1. 解压 `MailHub-Windows-x64.zip` 到目标目录（例如 `D:\MailHub`），路径可以包含空格与中文。
2. 打开命令提示符或 PowerShell 进入该目录，执行：

```bat
install.bat --silent --port 8080
```

常用安装参数：

| 参数 | 说明 |
| --- | --- |
| `--silent` | 静默安装，不询问是否注册自启动 |
| `--port 9527` | 自定义 HTTP 端口 |
| `--https-port 9443` | 自定义 HTTPS 端口（需配合证书配置） |
| `--host 127.0.0.1` | 监听地址；填写 `0.0.0.0` 开启局域网访问 |
| `--api-port 8081` / `--admin-port 8083` | API / 管理后台独立端口 |
| `--public-url https://mail.example.com` | 公开访问地址（反向代理 / Tunnel 场景） |
| `--no-start` | 仅完成初始化配置，不立即启动 |
| `--install-task` | 注册开机自启动计划任务（ONLOGON；管理员权限下为 ONSTART / SYSTEM） |
| `--root D:\MailHub` | 指定根目录（默认脚本所在目录） |

3. 安装完成后访问 `http://127.0.0.1:8080/setup` 创建超级管理员；填写默认域名会自动创建管理员邮箱。域名 DNS 验证通过后才能发信。
4. 运行 `test.bat` 进行运行自检（Node、入口、静态资源、配置、服务健康检查与初始化状态）。

> 若以管理员权限运行 `install.bat --install-task`，会创建 `ONSTART / SYSTEM` 计划任务；普通权限会退化为 `ONLOGON` 当前用户任务。

## 3. 日常运维脚本

所有 `.bat` 均为纯 ASCII，可双击或在 cmd / PowerShell 中运行；中文输出由同目录 PowerShell 脚本提供。

| 脚本 | 说明 |
| --- | --- |
| `install.bat` | 安装/初始化配置/可选启动与自启动 |
| `start.bat [--port 9527] [--save-config]` | 后台启动服务；`start.bat --show-config` 打印生效配置后退出 |
| `stop.bat [--task]` | 停止服务；`--task` 同时删除计划任务 `MailHub` |
| `restart.bat [参数]` | 停止后以相同参数启动 |
| `configure.bat` | 独立配置工具（22 项交互菜单），不依赖 WebUI |
| `backup.bat [备注]` | 创建一致性备份（SQLite 在线备份 + 存储文件 + manifest） |
| `restore.bat --latest` / `restore.bat --name mailhub-...` / `restore.bat` | 恢复备份（无参数时列出备份并交互选择）；`--start` 恢复后立即启动 |
| `update.bat --package <zip 或目录>` | 离线更新程序文件，自动备份、停止服务、保留 data/config/logs/backups、按需重启 |
| `test.bat` | 运行自检并输出 PASS/FAIL/SKIPPED |

`configure.bat` 菜单项：

```text
01 查看系统配置          02 修改HTTP端口          03 修改HTTPS端口
04 修改监听地址          05 配置局域网访问        06 设置HTTPS证书
07 设置API独立端口       08 设置管理后台端口      09 设置公开访问地址
10 检查本机端口          11 启动服务              12 停止服务
13 重启服务              14 查看运行日志          15 创建备份
16 查看备份              17 恢复上一次有效网络配置 18 恢复默认网络配置
19 Windows服务管理       20 系统运行诊断          21 打开WebUI
22 打开数据保存目录      00 退出
```

命令行等价用法：

```bat
configure.bat --show-config
configure.bat --silent --port 9527
configure.bat --silent --https-port 9443 --host 0.0.0.0
configure.bat --reset-network
configure.bat --restore-last-good
configure.bat --backup 升级前备份
configure.bat --diagnose
```

## 4. 数据与目录

| 目录 | 内容 |
| --- | --- |
| `config/network.json` | 网络配置（端口、监听地址、HTTPS、公开地址） |
| `config/network.last-good.json` | 上一次有效网络配置（启动失败自动回滚） |
| `data/mailhub.db` | SQLite 数据库（含邮件索引、用户、配置） |
| `data/.session_secret`、`data/.encryption_key` | 自动生成的会话密钥与数据加密密钥（请妥善保管） |
| `data/storage/` | 原始邮件、附件等对象存储 |
| `logs/` | 服务日志（`server.log`、`console.log`、`error.log`） |
| `backups/` | 备份目录（`mailhub-时间戳/`，含 `mailhub.db`、`storage/`、`manifest.json`） |

升级或迁移前请先执行 `backup.bat` 并复制整个 `data/` 与 `config/` 目录。

## 5. HTTPS 与反向代理

- 直接在 `configure.bat` 第 06 项配置 PEM 证书与私钥并启用 HTTPS；端口默认 `8443`，可用 `--https-port` 修改。
- 使用 Nginx / Caddy / Cloudflare Tunnel 反向代理时，建议保持服务仅监听 `127.0.0.1`，在 `configure.bat` 第 09 项设置公开访问地址（例如 `https://mail.example.com`），并在 `.env` 中设置 `MAILHUB_TRUST_PROXY=true`。前端仅使用相对路径 `/api/v1`，修改端口无需重新构建前端。
- 局域网访问：`configure.bat` 第 05 项或将监听地址设为 `0.0.0.0`，并在 Windows 防火墙允许对应 TCP 端口。

## 6. 排障

- 服务无法启动：查看 `logs/error.log` 与 `logs/console.log`；若为新改端口导致的占用，服务会自动尝试回滚 `network.last-good.json`，也可执行 `configure.bat --restore-last-good` 或 `--reset-network`。
- 端口被占用：`configure.bat` 第 10 项或第 20 项诊断；或 `netstat -ano | findstr :8080`。
- 启动脚本无输出：确认 `scripts/windows/*.ps1` 为 UTF-8 with BOM（发布包已保证），且 PowerShell 执行策略未被组策略强制拦截；可用 `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\windows\test.ps1` 手动运行。
- 浏览器打不开：确认 `test.bat` 显示服务进程 PASS 且 HTTP 健康检查 PASS；检查防火墙与监听地址。
- 发信被拒绝：确认域名状态为 `active`（DNS 验证通过）且邮箱 `send_enabled=1`、域名 `send_enabled=1`；检查 `.env` 中 `MAILHUB_SEND_DRIVER` 与 SMTP/服务商配置。
