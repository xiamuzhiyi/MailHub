# MailHub 安装部署手册（图文版）

本目录是面向部署者的完整图文手册产物，随 `docs/` 一起打包进 `MailHub-Documents.zip`。

## 文件

| 文件 | 说明 |
| --- | --- |
| `MailHub-安装部署手册.html` | 单文件手册（截图以 base64 内嵌），双击即可用浏览器打开，支持目录跳转与打印 |
| `MailHub-安装部署手册.pdf` | 由上述 HTML 用 Chromium 导出的 A4 PDF（64 页，带页眉页脚页码） |
| `assets/*.jpg` | 11 张真实运行实例截图（1440×900 @1.5x），供 HTML 内嵌与单独引用 |

## 内容结构

- 第 1 章 产品概述与部署规划（四种部署形态对比、选型流程、部署前检查清单）
- 第 2 章 系统要求、端口与配置规则（端口拓扑、配置优先级链、目录数据文件）
- 第 3 章 Windows 本地部署完整演练（安装、初始化、登录、域名 DNS 验证、邮箱、发信通道、自检、运维、配置工具、备份恢复升级）
- 第 4 章 Cloudflare Workers 部署
- 第 5 章 Docker Compose 部署
- 第 6 章 高级配置参考（环境变量全表、系统设置、收发驱动矩阵、安全加固、反向代理）
- 第 7 章 验收、监控与故障排查
- 附录 A 命令速查卡 / B 端口与 DNS 记录速查 / C 发布包清单与校验 / D RC 版本外部验收项

## 重新生成

源文件位于仓库 `.tmp/manual/`（不进入发布包）：

```bash
# 1. 生成演示库并注入演示邮件（需要已构建的 server）
pnpm tsx scripts/seed-demo.ts --root .tmp/manual/root
pnpm tsx .tmp/manual/enrich.ts

# 2. 启动两个真实服务实例并用 Playwright 截图（输出到 docs/manual/assets/）
node .tmp/manual/capture.mjs

# 3. 合并 p1~p4.html 正文、内嵌截图并导出 HTML + PDF
node .tmp/manual/build.mjs

# 4. 目检用预览截图与横向溢出检查（输出到 .tmp/manual/preview/）
node .tmp/manual/preview.mjs
```

> 截图与命令输出均来自本机真实运行实例。手册中标注为 BLOCKED 的项目（Docker 实际构建、Cloudflare 实部署、真实收发信、公网 DNS 验收）属于外部授权/环境依赖，需要在目标环境中补验收。
