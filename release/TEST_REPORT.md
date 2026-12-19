# MailHub 测试报告

- 生成时间（UTC）：2026-12-19T05:45:44.981Z
- 运行环境：win32 10.0.28000 / Node v22.23.4 / CPU 12 核 / 内存 15.9 GB
- 测试入口：`pnpm verify`（`scripts/verify.mjs`）
- 总体结果：**PASS**（PASS 9 / FAIL 0 / BLOCKED 0 / SKIPPED 0 / NOT_RUN 0）
- 耗时：62.3 秒

> 状态只使用 PASS / FAIL / BLOCKED / SKIPPED / NOT_RUN，未将跳过或阻塞记为通过。

## 汇总

| 步骤 | 命令 | 说明 | 状态 | 耗时(ms) | 退出码 |
| --- | --- | --- | --- | ---: | ---: |
| lint | `pnpm lint` | ESLint 静态检查 | PASS | 4670 | 0 |
| typecheck | `pnpm typecheck` | 服务端/前端/Worker/测试 TypeScript 类型检查 | PASS | 13090 | 0 |
| test | `pnpm test` | 单元测试（Vitest） | PASS | 3839 | 0 |
| test:integration | `pnpm test:integration` | 集成测试（Vitest，含 API 端到端） | PASS | 7442 | 0 |
| build:web | `pnpm build:web` | 前端生产构建 | PASS | 8892 | 0 |
| build:server | `pnpm build:server` | 服务端打包 | PASS | 2270 | 0 |
| build:configurator | `pnpm build:configurator` | 独立配置工具打包 | PASS | 1874 | 0 |
| worker:build | `pnpm worker:build` | Cloudflare Worker 构建与 dry-run 校验 | PASS | 5539 | 0 |
| test:e2e | `pnpm test:e2e` | Playwright 浏览器端到端测试 | PASS | 14690 | 0 |

## 各步骤输出摘要

### lint — PASS

```text
> mailhub@0.1.0 lint D:\Projects\MailHub
> eslint "{packages,apps,tests}/**/*.{ts,tsx}"
```

### typecheck — PASS

```text
> mailhub@0.1.0 typecheck D:\Projects\MailHub
> tsc -p tsconfig.json --noEmit && tsc -p apps/web/tsconfig.json --noEmit && tsc -p apps/worker/tsconfig.json --noEmit
```

### test — PASS

```text
> mailhub@0.1.0 test D:\Projects\MailHub
> vitest run --config vitest.config.ts tests/unit


 RUN  v2.1.8 D:/Projects/MailHub

 ✓ tests/unit/core.test.ts (9 tests) 276ms

 Test Files  1 passed (1)
      Tests  9 passed (9)
   Start at  13:45:02
   Duration  1.98s (transform 463ms, setup 0ms, collect 1.15s, tests 276ms, environment 0ms, prepare 128ms)
```

### test:integration — PASS

```text
> mailhub@0.1.0 test:integration D:\Projects\MailHub
> vitest run --config vitest.config.ts tests/integration


 RUN  v2.1.8 D:/Projects/MailHub

 ✓ tests/integration/core-flow.test.ts (19 tests) 2469ms
   ✓ 初始化与认证 > 登录失败次数过多触发限流 640ms
 ✓ tests/integration/api.test.ts (5 tests) 778ms
   ✓ API 端到端流程 > 普通用户访问管理与他人邮箱接口返回 403 331ms

 Test Files  2 passed (2)
      Tests  24 passed (24)
   Start at  13:45:06
   Duration  5.41s (transform 555ms, setup 0ms, collect 1.38s, tests 3.25s, environment 0ms, prepare 173ms)
```

### build:web — PASS

```text
> mailhub@0.1.0 build:web D:\Projects\MailHub
> pnpm --filter @mailhub/web build


> @mailhub/web@0.1.0 build D:\Projects\MailHub\apps\web
> vite build

vite v6.0.5 building for production...
transforming...
✓ 2013 modules transformed.
rendering chunks...
computing gzip size...
dist/index.html                   0.53 kB │ gzip:   0.37 kB
dist/assets/index-D6Jl1jXi.css   37.38 kB │ gzip:   6.94 kB
dist/assets/index-C6FA-R5d.js   754.56 kB │ gzip: 218.04 kB
✓ built in 6.57s
```

### build:server — PASS

```text
> mailhub@0.1.0 build:server D:\Projects\MailHub
> tsup --config apps/server/tsup.config.ts

CLI Building entry: {"index":"apps/server/src/index.ts","cli":"apps/server/src/cli.ts"}
CLI Using tsconfig: tsconfig.json
CLI tsup v8.3.5
CLI Using tsup config: D:\Projects\MailHub\apps\server\tsup.config.ts
CLI Target: node20
CLI Cleaning output folder
ESM Build start
ESM apps\server\dist\index.js     2.63 MB
ESM apps\server\dist\cli.js       2.14 MB
ESM apps\server\dist\index.js.map 3.72 MB
ESM apps\server\dist\cli.js.map   3.07 MB
ESM ⚡️ Build success in 441ms
```

### build:configurator — PASS

```text
> mailhub@0.1.0 build:configurator D:\Projects\MailHub
> tsup apps/configurator/src/index.ts --format esm --platform node --target node20 --out-dir apps/configurator/dist --sourcemap --clean

CLI Building entry: apps/configurator/src/index.ts
CLI Using tsconfig: tsconfig.json
CLI tsup v8.3.5
CLI Target: node20
CLI Cleaning output folder
ESM Build start
ESM apps\configurator\dist\index.js     39.25 KB
ESM apps\configurator\dist\index.js.map 64.00 KB
ESM ⚡️ Build success in 129ms
```

### worker:build — PASS

```text
> mailhub@0.1.0 worker:build D:\Projects\MailHub
> pnpm --filter @mailhub/worker build


> @mailhub/worker@0.1.0 build D:\Projects\MailHub\apps\worker
> wrangler deploy --config wrangler.jsonc --dry-run --outdir dist

Proxy environment variables detected. We'll use your proxy for fetch requests.

 ⛅️ wrangler 3.99.0 (update available 4.176.0)
----------------------------------------------

Total Upload: 607.37 KiB / gzip: 120.17 KiB
Your worker has access to the following bindings:
- Queues:
  - INBOUND_QUEUE: mailhub-inbound
  - OUTBOUND_QUEUE: mailhub-outbound
- D1 Databases:
  - DB: mailhub (00000000-0000-0000-0000-000000000000)
- R2 Buckets:
  - MAIL_STORAGE: mailhub-storage
- Vars:
  - APP_ENV: "production"
  - PROVIDER: "resend"
  - PROVIDER_FROM: ""
  - PROVIDER_DOMAIN: ""
--dry-run: exiting now.
[33m▲ [43;33m[[43;30mWARNING[43;33m][0m [1mThe version of Wrangler you are using is now out-of-date.[0m

  Please update to the latest version to prevent critical errors.
  Run `npm install --save-dev wrangler@4` to update to the latest version.
  After installation, run Wrangler with `npx wrangler`.
```

### test:e2e — PASS

```text
...(已截断)...
"1.0.0-rc.1","webDir":"D:\\Projects\\MailHub\\apps\\web\\dist","urls":{"primary":"http://127.0.0.1:19100","api":"http://127.0.0.1:19100/api/v1","admin":"http://127.0.0.1:19100/admin"},"database":"D:\\Projects\\MailHub\\.tmp\\e2e-data\\mailhub.db","setupRequired":true,"networkSource":"cli"}
[2m[WebServer] [22m2026-12-19T05:45:34.444Z [INFO] 监听 HTTP {"host":"127.0.0.1","port":19100}
[2m[WebServer] [22m  ➜ http://127.0.0.1:19100
[2m[WebServer] [22m  ➜ 首次使用请打开 /setup 完成初始化

Running 2 tests using 1 worker

  ok 1 mailhub.spec.ts:13:1 › 首次初始化 → 写邮件 → 草稿 → 搜索 → 设置 → 管理后台 (4.1s)
  ok 2 mailhub.spec.ts:101:1 › 未登录访问受保护页面跳转登录页，错误密码给出提示 (1.4s)

  2 passed (11.9s)
[2m[WebServer] [22m(node:21716) Warning: The 'NO_COLOR' env is ignored due to the 'FORCE_COLOR' env being set.
[2m[WebServer] [22m(Use `node --trace-warnings ...` to show where the warning was created)
(node:11884) Warning: The 'NO_COLOR' env is ignored due to the 'FORCE_COLOR' env being set.
(Use `node --trace-warnings ...` to show where the warning was created)
(node:11884) Warning: The 'NO_COLOR' env is ignored due to the 'FORCE_COLOR' env being set.
(Use `node --trace-warnings ...` to show where the warning was created)
```
