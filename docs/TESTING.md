# 测试指引

## 统一入口

```bash
pnpm verify
```

`scripts/verify.mjs` 依次执行以下步骤，并生成 `TEST_REPORT.md` 与 `.project/TEST_REPORT.md`：

| 步骤 | 命令 | 说明 |
| --- | --- | --- |
| lint | `pnpm lint` | ESLint 9 + typescript-eslint 检查 `packages/ apps/ tests/` |
| typecheck | `pnpm typecheck` | 服务端/包、Web、Worker 三套 tsconfig |
| test | `pnpm test` | Vitest 单元测试（`tests/unit`） |
| test:integration | `pnpm test:integration` | Vitest 集成测试（`tests/integration`） |
| build:web | `pnpm build:web` | Vite 生产构建 |
| build:server | `pnpm build:server` | tsup 打包服务端（仅 better-sqlite3 保持外部依赖） |
| build:configurator | `pnpm build:configurator` | tsup 打包配置工具 |
| worker:build | `pnpm worker:build` | wrangler dry-run 构建 Worker 并校验绑定 |
| test:e2e | `pnpm test:e2e` | Playwright Chromium 端到端测试 |

状态仅使用 `PASS / FAIL / BLOCKED / SKIPPED / NOT_RUN`。任何步骤失败都会使 `pnpm verify` 以非零退出码结束。

## 测试分层

### 单元测试 `tests/unit/core.test.ts`

- 密码哈希与校验、邮箱地址校验（拒绝带端口地址）、默认网络配置（8080/8443/127.0.0.1）
- 保留邮件端口不可用、端口冲突检测、自定义端口
- 中文 MIME 主题/正文解析、去重键稳定性
- 高级搜索条件解析、默认文件夹初始化

### 集成测试 `tests/integration/api.test.ts`

通过 `createApiApp` 以真实 HTTP 语义（Cookie + CSRF）验证：

- `/health`、`/setup/status`、未登录 401、未知接口 JSON 404
- 初始化 → 登录态 → CSRF 拒绝/放行 → 标签 → 草稿版本冲突 409 → 管理后台概览 → 用户列表 → 网络配置修改（9527）与回滚（8080）→ 邮箱地址始终不带端口
- 退出登录后会话失效
- 普通用户创建域名 / 访问管理后台 / 用户管理 / 读取或修改他人邮箱 / 删除用户均返回 403

### 集成测试 `tests/integration/core-flow.test.ts`

直接在 `:memory:` SQLite + 内存存储 + Noop 发信适配器上验证核心业务：

- 初始化创建超级管理员、默认域名与管理员邮箱；禁止二次初始化
- 登录成功/失败/退出后会话失效；连续失败触发 `RATE_LIMITED`
- 多用户隔离：管理员不能读取 Bob 的私人邮件；普通用户权限矩阵
- 域名 DNS：仅 TXT 时域名激活但整体检测未通过；补齐 MX/SPF 后全部通过
- 邮箱 → 别名 → Catch-All 解析；重复地址 `CONFLICT`
- 收信幂等、收件箱/未读/垃圾箱/恢复生命周期、过滤规则自动归档并打星标
- 发信入队 → 队列处理后 `accepted` 且 Noop 适配器收到邮件；未验证域名/禁发邮箱被拒；回复/转发主题前缀；草稿版本冲突；定时邮件到期提升到已发送
- 后台统计（用户/邮箱/域名/7 天趋势）与审计日志、高级搜索解析

### 端到端测试 `tests/e2e/mailhub.spec.ts`

通过 Playwright 驱动真实 Chromium 与独立数据目录（`.tmp/e2e-data`，端口 `19100`）：

1. 首次访问跳转 `/setup` → 填写初始化表单 → 进入 `/mail/inbox`；管理员激活默认域名
2. 写邮件并发送 → 在「已发送」看到邮件
3. 保存草稿 → 草稿箱可见
4. 全部邮件中搜索 `E2E` 命中主题
5. 设置页加载「个人资料」
6. 管理后台仪表盘加载
7. 未登录访问受保护页面跳转登录页；错误密码显示错误提示；正确密码登录成功

Playwright 配置会自动探测本机 `ms-playwright/chromium-*/chrome-win64/chrome.exe`，也可用环境变量 `PLAYWRIGHT_CHROMIUM_EXECUTABLE` 指定浏览器路径。E2E 前需先 `pnpm build:web && pnpm build:server`（`pnpm verify` 已按顺序构建）。

## 发布包验证

```bash
pnpm release:all
```

生成 `release/` 下各 zip、报告与 `SHA256SUMS.txt`，并可用以下命令校验：

```bash
cd release
sha256sum -c SHA256SUMS.txt   # Git Bash / Linux / macOS
certutil -hashfile MailHub-Windows-x64.zip SHA256   # Windows
```
