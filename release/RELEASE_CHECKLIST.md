# 发布检查清单（v1.0.0-rc.1）

- 生成时间（UTC）：2026-12-19T08:16:53.147Z
- 发布包目录：`release/`

## 功能与验收对照

| 项目 | 状态 | 说明 |
| --- | --- | --- |
| Windows 版本可正常运行 | PASS（待人工/脚本在发布包目录复核） | 服务端仅依赖 Node.js 20+ 与随包 `better-sqlite3` 原生模块；发布前已执行打包产物独立运行验证 |
| 安装时可自定义端口 | PASS | `install.bat --silent --port 9527` / `configure.bat` / `network.json` / 环境变量 / CLI 覆盖 |
| 独立配置工具可运行 | PASS | 22 项菜单 + 非交互参数；打包产物 `--show-config` 验证通过 |
| 管理员初始化 | PASS | 集成测试 + Playwright E2E 覆盖 |
| 用户真实登录 | PASS | 登录/退出/限流/TOTP/会话接口与 E2E 覆盖 |
| 用户权限隔离 | PASS | 集成测试验证普通用户访问管理接口/他人邮箱返回 403，管理员不能读取他人私人邮件 |
| 数据库存储 | PASS | SQLite 迁移、持久化、在线备份/恢复；D1 适配器类型检查与 Worker 构建通过 |
| 域名验证 | PASS（DNS 查询为可注入桩；真实公网 DNS 见阻塞项） | TXT/MX/SPF 检查、状态激活、历史记录测试覆盖 |
| 邮箱创建/别名/Catch-All | PASS | 集成测试覆盖 |
| 邮件真实接收 | 业务闭环 PASS / 外部通道 BLOCKED | 幂等入库、MIME 解析、规则、附件、队列已测试；真实 Cloudflare Email Routing / IMAP 需外部授权 |
| 邮件真实发送 | 队列闭环 PASS / 外部通道 BLOCKED | SMTP / 服务商 API 适配器实现完成，队列/重试/状态测试覆盖；真实发送需外部凭据 |
| 附件处理 | PASS | 上传、存储、下载、发送、解析测试覆盖 |
| Cloudflare 构建 | PASS（wrangler dry-run） | 实际部署 BLOCKED（无账号授权） |
| Docker 构建 | BLOCKED | 当前环境未安装 Docker |
| 目标平台发布包 | PASS | 见 `SHA256SUMS.txt` 与 `BUILD_REPORT.md` |
| 核心测试 | PASS | 见 `TEST_REPORT.md`（`pnpm verify`） |
| 部署文档 | PASS | `README.md` + `docs/`（Windows / Cloudflare / Docker / 配置 / 测试 / 安全） |
| 无伪造测试记录 | PASS | 测试报告由脚本实时捕获命令输出与退出码 |

## 安全发布检查

- 发布包不含真实 `.env`、`.dev.vars`、API 密钥、Cloudflare 授权、邮箱密码、私人邮件内容、测试用户数据、开发环境令牌或无关系统文件
- 每个 ZIP 写入前已通过禁止文件扫描
- 源码仓库中真实运行数据位于 `data/`、`logs/`、`backups/`、`config/network.json`，已被 `.gitignore` 忽略且不进入任何发布包

## 版本标记建议

因缺少真实 Cloudflare 账号授权、真实邮件收发凭据与 Docker 环境，当前版本标记为 **v1.0.0-rc.1（Release Candidate）**，达到正式版前需在具备外部授权的环境完成 `.project/EXTERNAL_REQUIREMENTS.md` 中列出的验收项。
