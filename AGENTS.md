# GOSpeak-Docs — VitePress 文档站

面向**部署与使用用户**的文档站（`@gospeak/docs`），是 monorepo 根仓的 `docs/` 子模块（独立 git 仓库）。与仓库根 `AGENTS.md`（面向开发者）分工不同。

## 结构

```
guide/        快速开始、界面导览、桌面客户端、移动客户端、配置、域与房间、权限、存储、邮件、OAuth、FAQ
deploy/       部署总览、compose、单容器、单二进制、反代 HTTPS、数据库、监控、排障
sfu/          语音后端总览、自托管、云
reference/    api.md、errors.md、events.md
architecture/ 架构（monorepo、后端分包、数据表、客户端、部署与发布链）
public/       logo、favicon、screenshots/
.vitepress/   config.ts（nav + sidebar）、theme/（含 ClientDownload.vue）
```

## 命令

文档站是独立 pnpm 项目（不在根仓 pnpm workspace 中），需在 `docs/` 目录执行：

```bash
pnpm install --frozen-lockfile   # 首次安装依赖
pnpm dev                         # 本地预览
pnpm build                       # 构建静态站（含死链检查）
pnpm preview                     # 预览构建产物
```

CI：`docs/.github/workflows/docs.yml` 在 push release 时执行 `pnpm install --frozen-lockfile && pnpm build`。

## 约定

- `base`：开发 `/`，生产 `/GOSpeak-Docs/`（GitHub Pages 子路径，与 `.vitepress/config.ts` 一致）。
- **新增页面必须同时改 `.vitepress/config.ts` 的 sidebar**，否则页面不可达。
- 截图放 `public/screenshots/`，引用用绝对路径；新增或改动 UI 后检查文案与截图是否一致。
- `reference/` 是对代码的镜像（错误码、事件、接口），**改代码要同步更新**；错误码以 `server/server/internal/pkg/errors.go` 与 `pkg/response.go` 为准，事件以 `internal/protocol/events.go` 为准，接口以 `internal/router/routes/` 为准。
- 部署细节的**唯一权威是 monorepo 根目录的 `deploy/DEPLOY.md`**；本站只做面向用户的转述，出现冲突以 DEPLOY.md 为准。
- 不要把旧仓库名（`GOSpeak-Server` / `GOSpeak-Client` 的旧目录结构、`pnpm dev` 等旧命令）当作当前事实；客户端安装包仍发布在 `GOSpeak-org/GOSpeak-Client` 的 Releases，服务端二进制发布在 `GOSpeak-org/GOSpeak-Server` 的 Releases。
- 语言 zh-CN；不写与当前版本不符的历史方案。