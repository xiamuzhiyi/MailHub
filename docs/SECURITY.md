# 安全说明

## 认证与会话

- 密码策略：至少 12 位，必须同时包含大写字母、小写字母与数字；注册/创建用户/重置密码均校验
- 密码哈希：PBKDF2-HMAC-SHA256，随机盐，210,000 次迭代；校验支持常量时间比较；哈希参数变化时提示重新哈希
- 会话：随机令牌仅存 SHA-256 摘要；Cookie `mailhub_session` 为 `HttpOnly`、`SameSite=Lax`，HTTPS 下自动 `Secure`；支持会话列表、单设备注销、全部注销、过期清理
- CSRF：双提交 Cookie `mailhub_csrf` + 请求头 `x-mailhub-csrf`，写操作强制校验，登录/初始化等入口豁免并校验 Origin/Host
- 登录限流：15 分钟窗口内失败次数超过 8 次触发 `RATE_LIMITED`，记录于 `login_events`
- 双因素：WebCrypto TOTP（RFC 6238），支持启用/验证/关闭，恢复码表已建
- 密码找回：生成一次性恢复令牌；生产环境需接入真实发信通道投递重置链接，开发环境 API 返回 `devToken` 仅用于本地调测

## 权限与多租户隔离

- 角色：`super_admin`、`admin`、`domain_admin`、`user`、`read_only`，权限定义集中在 `packages/shared` 与 `packages/permissions`
- API 层使用 `requirePermission` 强制校验（例如 `domain.manage`、`mailbox.manage`、`user.manage`、`admin.access`）
- 邮箱访问通过 `assertMailboxAccess` 校验所有者或共享成员；普通用户 `mailbox.manage_own` 仅管理自己的邮箱，不能修改他人邮箱（集成测试覆盖）
- 管理员可以查看邮箱元数据（用于管理）但不能读取其他用户私人邮件正文/附件；全部邮件访问会校验归属
- 私有草稿、联系人、规则、签名、模板、通知按用户隔离

## 邮件内容安全

- HTML 邮件使用 DOMPurify 清洗后在 sandbox iframe（`srcdoc`）中渲染，禁止脚本执行与顶层跳转
- iframe CSP 默认 `img-src data: cid:`，默认阻止远程图片追踪；用户点击「显示远程图片」后才放行 http/https 图片
- 附件下载强制 `Content-Disposition: attachment` 与安全文件名编码；MIME 解析限制消息大小与附件总大小
- 原始邮件仅存储于数据目录/对象存储，下载需通过邮箱访问校验

## 密钥与数据保护

- `data/.session_secret`、`data/.encryption_key` 首次启动自动生成（32 字节随机值）并设置受限权限；也可通过环境变量提供
- Cloudflare API 令牌使用 AES-GCM 加密存储（密钥由数据加密密钥派生），接口不回显明文
- 备份包含完整数据库与存储对象，应视为敏感数据妥善保管；恢复前自动创建 `restore-pre-*` 安全备份
- 发布包、源码仓库与构建产物不包含真实 `.env`、`.dev.vars`、数据库、日志、备份、私人邮件或任何开发密钥（`.gitignore` 与 `scripts/release.mjs` 白名单双重排除）

## 部署安全建议

- 默认仅监听 `127.0.0.1`；对外提供服务时置于 HTTPS 反向代理 / Cloudflare Tunnel 后，并设置 `MAILHUB_PUBLIC_URL` 与 `MAILHUB_TRUST_PROXY=true`
- 生产环境保持 `MAILHUB_ALLOW_REGISTRATION=false`、`MAILHUB_ENV=production`，并配置 `SETUP_SECRET` 限制初始化入口
- 定期执行备份并离线保存 `data/.encryption_key` 与 `data/.session_secret`（丢失后将无法解密已保存的服务商令牌）
- 邮件协议标准端口（25/587/465/143/993/110/995）与 Web 端口分离；邮箱地址永远不带 Web 端口
- 配置修改失败自动回滚上次有效配置，避免因错误端口导致服务不可达

## 已知边界

- 当前版本未内置垃圾邮件机器学习/病毒扫描；`is_spam` 与垃圾箱状态可由用户手动移动、规则或后续扩展实现
- 本地 IMAP 同步适配器已提供接口类型，但本地服务默认未启用定时 IMAP 拉取循环（需在后续版本或自定义任务中接入）
- Cloudflare 部署依赖 Cloudflare 账号与外部授权，相关端到端验证记录为外部阻塞项
- 密码找回在未配置真实发信通道时无法完成邮件投递，属于部署配置依赖
