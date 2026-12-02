# Eronia CF Manager 部署记录

核查日期 2026-12-02（UTC+8）。目标入口为 `https://console.eronia.one/admin/`，当前尚未上线。GitHub 已创建 [Nalongur/cf-manager](https://github.com/Nalongur/cf-manager) 和 [production Environment](https://github.com/Nalongur/cf-manager/settings/environments/29253319533/edit)。GitHub Actions 和专用部署标签已推送，Environment 已限制为 `eronia-prod-*` 标签并设置两个非秘密变量，部署 Secret 待保存。Cloudflare Zero Trust Free 已由用户开通。已创建 `Eronia CF Manager` 自托管 Access 应用及 `Eronia owner only` 规则，覆盖 `console.eronia.one` 整个主机，仅允许用户确认的一个邮箱。Pages、D1、KV 和目标 DNS 记录尚未创建。

## 版本和架构

- 基线是上游正式版 `2.4.4`，Commit `c931261fdc56c8d3783b4429e191f93b3b0430b8`。个人 Fork 的部署标签 `eronia-prod-2.4.4-1` 固定于 `ad7308868aca6891a9222a36faf4914d9aad344d`。[正式发行版](https://github.com/hefy2027/cf-manager/releases/tag/2.4.4) · [部署标签](https://github.com/Nalongur/cf-manager/tree/eronia-prod-2.4.4-1)
- 按上游方案使用 Cloudflare Pages Direct Upload，包含 Vue 前端、Hono Pages Functions、D1 `DB` 绑定和 Workers KV `KV` 绑定。Cloudflare Access 覆盖整个主机，CF Manager 使用独立 `API_SECRET` 进行应用级认证。计划为 Pages、D1、KV 分别采用专用资源名称 `eronia-cf-manager`，创建前核对同名资源，记录实际资源名和部署 ID。[上游部署说明](https://github.com/hefy2027/cf-manager/blob/2.4.4/docs/deploy.md)
- 仅允许业主身份进入。AI 和 Browser Rendering 模块保留，启动时仅给运行账户启用 DNS，且仅授予只读权限。无需外部 API 时对 `/v1` 和 `/api/v1` 路径及其子路径配置 Access Block，检查规则匹配顺序和应用现有 UI。敏感路径一律无 Bypass 或 Service Auth 策略。

## 账单与免费层

- Cloudflare「已订阅」列出三项，Workers Free、Zero Trust 的 Teams Free Base、`eronia.one` Free Plan。Teams Free Base 显示 2027-01-02 续订。Workers Paid 显示为可选升级，每月 5 美元另加用量。本次只读核对账单，没有调整付费订阅。
- 发票筛选为全部时显示 `No invoices`。当前月份的可计费使用量页只列 Spectrum，显示无数据。该用量页按日刷新，发票页面提示订单完成后可能要等 24 小时。支出限额页显示 Workers、Durable Objects 均为免费层，当前没有可调整的付费支出政策。
- 本项目保持 Workers Free、Zero Trust Free、Pages、D1 和 KV 的免费配置。管理 Token 初始仅授 DNS 只读权限。启用 Workers Paid、Zero Trust 付费计划、R2、外部 AI 服务、Browser Run 或网络加速附加项前，分别核对其订阅、超额规则及授权。预算通知提供提醒，支出限额只覆盖文档列出的产品与指标，不保证全账户账单上限。[Cloudflare 计费说明](https://developers.cloudflare.com/billing/understand/how-billing-works/) · [Workers 支出限额](https://developers.cloudflare.com/workers/platform/spend-management/)

## 凭据和工作流

1. 上线前核对 Workers、Pages 和 Zero Trust 的实际计划、配额及账户资源。Zero Trust 可用后建立覆盖整个 `console.eronia.one` 的 Self-hosted Access 应用，Allow 仅包含自己确认的登录身份。首个应用可使用 Cloudflare One-time PIN 或已配置的身份提供方。先创建空 Pages 项目，取得实际 `pages.dev` 主机名，分别保护生产主机和 `*.项目名.pages.dev`。待目标域证书生效后，也可将默认生产主机全路径重定向到受保护的自定义域，并分别检查 GET 和 API 请求、预览别名及部署哈希入口。[Pages Access 配置](https://developers.cloudflare.com/pages/platform/known-issues/#enable-access-on-your-pagesdev-domain) · [Pages 自定义域](https://developers.cloudflare.com/pages/configuration/custom-domains/)
2. 部署 Token 使用 7 天有效期，仅限目标 Account，先授 `D1:Edit`、`Workers KV Storage:Edit`、`Cloudflare Pages:Edit`。流水线显式指定 Account ID。若实测某个 API 明确返回权限不足，再按失败操作核实所需权限。DNS/Access 绑定与策略通过 Dashboard 单独处理，无需将此权限加入 CI Token。[Cloudflare API Tokens](https://dash.cloudflare.com/profile/api-tokens)
3. `ENCRYPTION_KEY` 和 `API_SECRET` 分别生成独立的 32 字节随机值并保存在密码管理器。`ENCRYPTION_KEY` 用于解开 D1 中存储的凭据，跨部署保持一致，备份与密钥分开保管。在限定给已审查部署引用的 `production` Environment 内配置 `ERONIA_CF_API_TOKEN`、`ERONIA_ENCRYPTION_KEY`、`ERONIA_API_SECRET`。专用命名避免误启动上游工作流时读取生产凭据，Pages 运行时仍使用原版变量名称。Token 直接从 Cloudflare 的创建结果录入 GitHub 环境，随机值从密码管理器录入相同环境。凭据不录入聊天、源码、命令参数或 Actions 手动输入。
4. 本地新增 `.github/workflows/deploy-eronia.yml`。工作流先在无生产凭据的 job 构建，再在独立 job 使用锁定的 Wrangler 及上游部署脚本。固定 GitHub Actions 完整 SHA，关闭生产构建缓存和 Wrangler 遥测，缩小凭据的作用范围。向 `production` 添加两个非秘密变量 `CF_ACCOUNT_ID` 和 `CF_ACCESS_TEAM_DOMAIN`，并用 Environment 的部署引用规则仅允许审查通过的 `eronia-prod-*` 标签。工作流仅对个人 Fork 上该模式的标签发布。先对审查过的标签运行 `operation=prepare` 创建空 Pages 项目。绑定自定义域并启用 Access 后，同一标签运行 `operation=publish`。在默认分支可运行 `operation=verify` 构建和测试。发布前自动检查自定义域及实际 `pages.dev` 生产主机的 Access 登录跳转。预览通配保护由 Cloudflare 单独配置，部署后另行验收。[GitHub Actions 安全指引](https://docs.github.com/en/actions/reference/security/secure-use)
5. 复用上游 D1 schema、版本化迁移和 Pages 上传流程。生产 `full_wipe=false`、`demo_mode=false`。`full_wipe` 分支会删除或清空数据，并将部署凭据加密写入应用账户。正常部署必须跳过这条路径，复用同一 D1/KV 绑定。部署后确认 `_migrations`、Pages 绑定和运行状况；故障重试前核对已创建资源及 schema 状态。
6. 添加单独的日常 Token。初始仅授 `User Details:Read`（上游通过 `/user` 验证）、目标账户的 `Account Settings:Read`（用于账户发现时），以及仅作用于 `eronia.one` 的 `Zone:Read`、`DNS:Read`。其余权限等有明确用途时逐项评估。上游保留多账户、DNS、Workers/Pages、D1/KV/R2、Tunnel、规则、用量、AI 和审计功能。

## 安全核查

- 上游公布的严重问题 GHSA-wmx3-qxcc-mh64 影响 `<1.1.2`，当前基线在公告列出的修复范围内。[项目安全公告](https://github.com/hefy2027/cf-manager/security/advisories/GHSA-wmx3-qxcc-mh64)
- 已更新 Worker、前端锁文件并固定 `vue-i18n` 为 `11.4.24`。对 Worker、前端和 Wrangler 工具分别执行 `npm audit --package-lock-only --omit=dev`，该次审计全部为零项。`cross-spawn` 已更新至修复范围。Worker 开发依赖中的旧 `vitest`、`tinypool` 仍需后续更新。生产 Pages 不包含测试工具，此工作流使用 `vitest run` 且未启动 Vitest UI 服务。保留单独的开发依赖审计记录。[Vue I18n 公告](https://github.com/advisories/GHSA-83rm-6c8r-g728) · [Vitest 公告](https://github.com/advisories/GHSA-5xrq-8626-4rwp)
- 源码确认空 `API_SECRET` 会跳过内部鉴权。`/admin/` 前端外壳由应用直接提供，应用级 bearer 校验覆盖管理 API、`/v1/*` 与 `/api/v1/*`。由 Access 在入口保护网页和 API；首个真实部署前就应配置边缘保护。
- 上游界面有 English、简体中文，`Follow System` / `Dark`、`Electric Blue`（中文「科技蓝」）、`Frosted Glass Effect` 开关。上线后从内置菜单设置，偏好存储于当前浏览器。DNS 左侧可按账户分组域名，源码未发现自定义 DNS 记录分组。可作为后续选项。

## 本地验证

- Node.js `24.16.0` 下使用锁文件安装依赖并执行上游 `worker/build.js`，成功构建前端、Worker 和 ZIP。Worker TypeScript 检查通过，5 个既有测试文件共 34 条测试通过。Vue I18n 升级后重新构建，并验证英语、简体中文词条可以切换。GitHub 上的常规 CI 与专用工作流的 `verify` 均成功，云端 Pages 准备、部署步骤尚未执行。[Verify 工作流](https://github.com/Nalongur/cf-manager/actions/runs/46820672367) · [CI](https://github.com/Nalongur/cf-manager/actions/runs/46820652622)
- 直接运行构建的 Worker 模块，使用进程内生成的临时随机密钥配置应用鉴权。无 bearer 请求访问 `/api/health`、`/api/accounts`、`/v1/models` 和 `/api/v1/models` 均得到 `401`。没有测试生产 Access，也没有接入 Cloudflare 凭据。
- 内存 SQLite 连续执行上游 `schema.sql` 两次，必要的数据表均存在。生产 D1 迁移、KV 绑定和重部署数据保留待实测。

## 验收和维护

- 上线后验证 DNS、证书主机名与证书链。用无 Access 会话分别检查自定义域、默认 `pages.dev`、哈希预览和分支别名，以及 `/admin/`、`/api/health`、`/api/accounts`、`/v1/models`、`/api/v1/models`。期望在边缘登录、拒绝或跳向受保护入口。使用已登录 Access 会话测试缺少应用凭据时 API 返回 `401`。再验收登录、语言和主题切换、D1/KV 绑定、账户连接和 DNS 只读。验收后重跑同一固定版本的非破坏性部署，比较账户设置和迁移记录。
- 已有站点基线，`eronia.one`、`mii.eronia.one`、`nacl.eronia.one`、`eronia-portal.onrender.com` HTTPS 均返回 200。`www.eronia.one` 经公网 DNS 解析所得地址以有效 TLS 返回 301 至 `https://eronia.one/`。目标主机 `console.eronia.one` 的公网 DNS 返回 NXDOMAIN。MX/SPF/DKIM 支持现有邮件路由。部署后以相同入口对照验证。
- 升级时先 `git fetch` 上游和标签，查发布记录、安全公告、工作流变更、依赖锁和 D1 迁移。以已审查提交构建，保存部署 ID、应用基线 SHA 和本地安全补丁 SHA。避免自动同步直接触发生产部署。关注 Pages Functions、KV、D1 和 Zero Trust 的实际配额与账户账单。[Workers 定价](https://developers.cloudflare.com/workers/platform/pricing/) · [D1 定价](https://developers.cloudflare.com/d1/platform/pricing/)
- 升级前从 D1 取 Time Travel bookmark 并定期导出到受保护的备份位置。Free 的 Time Travel 窗口为 7 天。KV 检查实际键用途，需要保留的配置另行导出。出现发布问题时先用上一 Pages 生产部署回滚应用并验证旧代码兼容当前 schema。需要回退数据时先判断会丢失哪些上线后写入，优先在隔离数据库演练恢复，再由用户明确授权生产恢复。[D1 Time Travel](https://developers.cloudflare.com/d1/reference/time-travel/) · [Pages 回滚](https://developers.cloudflare.com/pages/configuration/rollbacks/)

待完成项目包括配置 Secrets、创建 Pages 项目并保护默认域和预览域、创建 D1/KV 并执行迁移、校验自定义域及 TLS、实测登录和 DNS 只读、验证数据保留并对照上线后账单。
