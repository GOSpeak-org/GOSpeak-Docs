# 架构

## 整体架构

```
┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│ 浏览器 / Web 前端  │   │ 桌面端（Go+WebView）│   │ Android / iOS    │
└────────┬─────────┘   └────────┬─────────┘   └────────┬─────────┘
         │                       │ 本地反代 47000-47099  │ 本地反代 47900-47919
         │                       └──────────┬───────────┘
         │                                  │
         ├──── HTTPS ─────► Go 应用 :8998 ───┴─► 数据库（SQLite / PostgreSQL / MySQL / Turso）
         │                    │
         ├──── WebSocket ─────┘  （信令：成员进出、发言状态、消息、通知）
         │                    │
         │                    └── /livekit ──► LiveKit :7880（同源反代）
         │
         └──── WebRTC ──────► LiveKit :7882  （音频与屏幕共享，UDP 直连 / TCP 兜底）
```

系统由三部分组成：

- **Go 应用**：业务逻辑、权限控制、数据存储、WebSocket 信令、内嵌 NATS 事件总线，并提供前端静态资源与 `/livekit` 同源反代
- **LiveKit**：只负责媒体转发（语音与屏幕共享），不涉及业务逻辑
- **数据库**：SQLite / PostgreSQL / MySQL，或 Turso（libSQL 远程库）

**媒体不经过 Go 应用。** 应用只负责签发令牌、下发地址和维护状态；浏览器与桌面 / 移动端直接连接 LiveKit。这使应用不会因音频或屏幕共享流量过载，两者可独立扩容。

客户端形态有三种，共用 `client/web` 的页面代码：

| 形态 | 宿主 | 访问服务端的方式 |
|------|------|------------------|
| 浏览器 | — | 直接访问部署域名（或本地 Vite 3000 代理到 8998） |
| 桌面端 | Go + MyGo 系统 WebView | 本机反代 `127.0.0.1:47000-47099`，首次填写服务器地址 |
| 移动端 | Capacitor 8 Android / iOS WebView | 本机反代 `127.0.0.1:47900-47919`，首次填写服务器地址 |

## Monorepo 结构

根仓 `GOSpeak` 只做编排层，应用代码位于三个 **git submodule**：

```
GOSpeak/                        根仓：编排层，不放应用代码
├── .gitmodules                 三条子模块声明
├── .github/
│   ├── versions/               四端版本声明（server / web / desktop / mobile）
│   └── workflows/              CI 与统一发版入口
├── deploy/                     根自有：compose · Dockerfile · init.sh · Caddyfile · livekit · observability
├── scripts/release/            根自有：发版脚本与版本校验
├── client/  → GOSpeak-Client   submodule
├── server/  → GOSpeak-Server   submodule
└── docs/    → GOSpeak-Docs     submodule（VitePress 文档站）
```

硬约束：

- 根仓不接收 `client/`、`server/`、`docs/` 的文件，改代码进子仓，根仓只提交子模块指针
- 根仓没有 pnpm workspace；各子仓管理自己的依赖与锁文件
- `git clone --recursive` 与 CI `actions/checkout`（`submodules: recursive`）是硬要求
- 版本真源位于根仓 `.github/versions/{server,web,desktop,mobile}.yaml`，子仓派生文件只读校验，不手改

### 发布链

- 统一发版入口为根仓 `version-bump.yml`：对账根 tag 后跨仓 `workflow_call` 调用子仓 release，tag 形如 `gospeak-<component>-v<version>`
- 产物命名 `gospeak-<component>-v<version>-<target>[.ext]`，附 `SHA256SUMS-gospeak-<component>-v<version>.txt`
- 根仓还会生成聚合 Release `GOSpeak-YYYYMMDD`，用于汇总各组件链接
- `client` 仓产出 web dist 与客户端安装包；`server` 仓产出 10 平台服务端二进制与校验和
- Docker 镜像由根仓 `docker.yml` 构建并推送 `ghcr.io/gospeak-org/gospeak`（`latest`、`1`、`1.x`、精确版本），**镜像构建时才把前端构建并粘入 `server/webui/dist`，因此 Docker 镜像内嵌前端**
- 当前 `server` 仓 release workflow 暂未嵌入 Web 前端（保留 TODO），裸二进制需配外部 `STATIC_DIR` 指向单独下载的 Web dist
- 文档站由 `docs/.github/workflows/docs.yml` 在 push release 时 `pnpm install --frozen-lockfile && pnpm build` 构建，生产 base 为 `/GOSpeak-Docs/`

## 后端结构

```
server/server/
├── main.go                  入口（cobra：server / version / reset-password）
├── server/gin.go            依赖注入与会话装配
└── internal/
    ├── config/              环境变量与生产校验
    ├── model/               GORM 实体
    ├── repository/          数据访问（保持单包，跨包测试辅助与迁移基础设施耦合）
    ├── service/             业务逻辑
    │   ├── account/         账号、认证、邮箱、OAuth
    │   ├── domain/          域、成员、域角色、邀请、加入审核、布局
    │   ├── chat/            消息、私聊、公告、禁言
    │   ├── room/            房间、SFU 配置、信令 token
    │   ├── infra/           存储、监控、系统更新、审计、推送令牌等
    │   └── events/ shared/ testutil/
    ├── handler/             HTTP 控制器
    │   ├── account/ domain/ chat/ room/ infra/
    │   └── shared/ integration/（参数绑定、Cookie、邮件发送等横切）
    ├── router/              路由注册：router.go + routes/<域>/
    ├── middleware/          认证、BanCheck、权限、域成员、限流
    ├── signal/              WebSocket Hub（保持单包：25 文件共享含多把锁的 Hub）
    ├── ws/                  WebSocket 连接封装
    ├── sfu/                 SFU Provider 接口与 LiveKit 实现
    ├── livekitproxy/        /livekit 同源 WebSocket 反代
    ├── storage/             本机 / S3 兼容对象存储 provider
    ├── bus/                 NATS 嵌入式事件总线封装
    ├── events/ jobs/ notify/ 事件主题、后台任务与通知分发
    ├── authstate/ authverify/ 签名密钥轮换、令牌黑名单、邮箱验证
    ├── permcode/            平台权限码与域权限码常量
    ├── policy/              权限判定策略
    ├── protocol/            前后端协议事件定义
    ├── metrics/ health/     Prometheus 指标与健康检查
    ├── logger/ audit/       日志与审计
    ├── webui/               内嵌前端占位（embed.go），Docker 构建时注入 dist
    └── pkg/                 AppError、响应封装、JWT 等
```

分层规则：

- 每层原则上只调用相邻的下一层
- Service 层返回 `*AppError`，Handler 层通过 `pkg.HandleError` 转换
- `internal/service` 与 `internal/handler` 已按域垂直拆分；`router/routes/` 按模块分组，避免跨域直接 import
- 两个明确不拆的包：`internal/signal`（Hub 共享锁与方法集）与 `internal/repository`（迁移与测试辅助紧耦合）

## 语音抽象层

`internal/sfu/provider.go` 通过 `sfu.Provider` 接口抽象语音服务：

```go
type Provider interface {
    ProviderName() string
    Capabilities() Capabilities
    GenerateToken(room, identity string) (string, error)
    GenerateTokenWithPublish(room, identity string, canPublish bool) (string, error)
    ListRooms() ([]RoomSummary, error)
    ListParticipants(room string) ([]ParticipantSummary, error)
    MuteParticipant(room, identity, trackSid string, muted bool) error
    MuteParticipantTimed(room, identity, trackSid string, muted bool, ttlSeconds int) error
    RemoveParticipant(room, identity string) error
    DeleteRoom(room string) error
    GetHost() string
    SupportsStream() bool
    StreamName(room, identity string) string
    StreamInfo(room, identity string) (stream, token string, err error)
    ClientInfo() map[string]interface{}
}
```

- 能力方法（`GenerateTokenWithPublish`、`MuteParticipantTimed`、`Stream*`）不支持时返回 `ErrSFUNotSupported`，调用方按 `errors.Is` 降级，禁止散落类型断言
- 当前仅有 LiveKit 一个实现；`sfu.NewDynamicProvider()` 按配置指纹重建 LiveKit 实例，不支持运行时切换到第二个 provider
- 屏幕共享使用 LiveKit 视频 track，不另建流媒体服务

## 数据模型

GORM 启动时自动 `AutoMigrate`（只增不删）。当前主要数据表：

### 用户与权限

| 表 | 存储内容 |
|----|----------|
| `users` | 用户账号、角色、`token_version`、默认密码标记、头像资料 |
| `roles` / `permissions` / `role_permissions` | 平台角色（`admin` / `user` / `ban`）、权限码与关联 |
| `user_groups` | 用户级命名分组（遗留 CRUD，无界面入口，区别于域和个人域布局） |

### 域与布局

| 表 | 存储内容 |
|----|----------|
| `domains` | 域信息、公开标记、审核开关、owner |
| `domain_members` | 域成员与域角色关系 |
| `domain_roles` / `domain_role_permissions` | 域角色与域权限 |
| `domain_join_requests` | 入域申请（pending / approved / rejected） |
| `domain_invites` / `domain_invite_redemptions` | 邀请码与使用记录 |
| `domain_room_groups` / `domain_room_layouts` | 域内房间分组与成员共享的房间排序布局 |
| `user_domain_groups` / `user_domain_layout_items` | 个人侧栏域分组与排序（仅本人可见） |

### 房间与消息

| 表 | 存储内容 |
|----|----------|
| `room`（表名单数） | 房间：`domain_uuid`、类型 voice/text、密码、`audio_only`、人数上限、接入策略等 |
| `messages` / `message_reactions` / `message_mentions` | 房间与私聊消息（软删除）、表情回应、@ 提及 |
| `room_read_cursors` | 房间已读游标 |
| `conversation_participants` | 私聊会话参与人关系（会话与消息按 UUID 关联在消息表） |

### 其他

| 表 | 存储内容 |
|----|----------|
| `mutes` | 用户级全局禁言（原因、到期时间、媒体层强制级别） |
| `announcements` / `announcement_reads` | 平台 / 域公告（草稿、置顶、过期）与已读记录 |
| `audit_logs` | 审计日志 |
| `oauth_providers` / `oauth_accounts` | 第三方登录配置（密钥加密）与账号绑定 |
| `email_configs` / `email_verification_codes` | 邮件配置（首次由 env 初始化）与验证码 |
| `storage_configs` | 存储配置（密钥加密） |
| `sfu_configs` / `sfu_active_provider` | 语音服务配置与当前激活 provider |
| `push_tokens` | 移动端上报的 APNs / FCM 设备令牌 |
| `startup_markers` | 启动迁移去重标记（确保历史数据修正只跑一次） |

## 状态的存储位置

| 内容 | 存储位置 | 原因 |
|------|----------|------|
| 用户、域、房间、消息、配置、审计 | 数据库 | 持久化 |
| 签名密钥、JWT 黑名单、refresh family | 内嵌 NATS JetStream KV | 高频读写、过期自动清理；持久化在 `NATS_STORE_DIR`（默认 DB 同级 `nats/`，全档位 compose 用 `/app/nats` 卷） |
| 房间成员 / 在线状态 | 内存 + LiveKit webhook 事件 | 实时性要求高，可由事件重建 |
| 前端偏好（主题、音量、服务器地址等） | localStorage + 原生存储 | 每端独立 |
| 上传文件 | 本机 `uploads/` 或 S3 兼容对象存储 | 体积大 |

**NATS 内嵌于应用进程**（`internal/bus`），不是外部服务；负责内部事件、KV 与异步任务，随进程启停，不要也不能配置外部 NATS 集群。丢失其持久目录会导致签名密钥重建、全体登录态失效。

## 前端结构

`client/`（submodule `GOSpeak-Client`）：

```
client/
├── web/                      应用前端（React 19.3 + Vite 8.4）
│   ├── src/pages/            文件路由（TanStack Router routeTree.gen.ts）
│   ├── src/layouts/          AppLayout（顶栏 / 侧栏 / 移动底栏 / 域菜单）
│   ├── src/components/       房间、聊天、管理、设置等业务组件
│   ├── src/stores/           zustand 客户端状态
│   ├── src/socket/           WebSocket 客户端
│   ├── src/access/           权限码与前端能力判断
│   └── src/hooks/ utils/ types/
├── packages/                 工作区共享包（无环 DAG）
│   ├── protocol/             事件、错误码、权限码等协议常量
│   ├── api-client/           HTTP 客户端
│   ├── realtime/             WS 连接与重连
│   ├── voice/                音频会话、设备与音量逻辑
│   ├── sfu-client/           LiveKit 封装与房间连接
│   ├── platform-core/        平台无关核心
│   ├── platform/             平台抽象与能力探测
│   ├── components/           UI 组件库（Radix + Tailwind）
│   ├── desktop/              桌面能力 SDK（WebView 原生桥）
│   ├── mobile-capabilities/  移动原生能力（音频会话、推送、深链、服务器配置）
│   ├── i18n/                 中英文文案（zh-CN / en-US）
│   └── diagnostics/          客户端日志与诊断
├── desktop/                  桌面宿主（Go + MyGo）与系统 WebView 集成
├── mobile/                   移动宿主（Capacitor 8 + Android / iOS 原生工程）
├── proxyrules/               原生端本地反代共享规则（Go，Android AAR / iOS XCFramework）
└── scripts/                  构建与协议同步 / 桌面命令校验等脚本
```

前端约定：

- React 19 + TanStack Router（类型安全文件路由）+ TanStack Query（服务端状态）+ zustand（客户端状态）；zod 4 做边界校验
- 样式用 Tailwind 4；主题有 4 个浅色家族（Acid / Aurora / Ember / Forest）与 4 个深色家族（Dark / Midnight / Cinder / Grove）
- 桌面 / 移动能力通过构建目标（`GOSPEAK_TARGET=web|desktop|mobile`）条件编译；Web 构建会剔除原生桥代码
- 错误边界三层：组件 `ErrorBoundary`、页面 `PageErrorBoundary`、路由 `RouteErrorComponent`；异步错误由 HTTP 拦截器 toast 与全局 `error` / `unhandledrejection` 兜底

### 桌面端与移动端本地反代

原生宿主在启动时从本机回环端口范围选一个可用端口起反代：

| 平台 | 端口范围 | 转发的路径 |
|------|----------|-----------|
| 桌面端 | `127.0.0.1:47000-47099` | `/api/v1`、`/ws`、`/uploads`、`/livekit`、`/wsworker`、`/healthz` |
| 移动端 | `127.0.0.1:47900-47919` | 同上 |

- 页面与接口同源，HttpOnly Cookie 正常；切换服务器只改代理目标并清除旧登录态
- `/wsworker` 仅允许后端下发的白名单地址，防止变成开放代理
- 规则与地址校验由 `client/proxyrules` 统一维护，两端共享
- 桌面端另含托盘、单实例、深链、全局快捷键、游戏浮层、自更新与崩溃窗；移动端另含后台音频会话、音频路由、锁屏媒体控制、推送令牌与深链

## 部署形态

```
             公网
               │
          ┌────▼─────────┐
          │ Caddy / 反代  │  HTTPS 终结（可选 edge 档位）
          └────┬─────────┘
               │  唯一上游 gospeak:8998
          ┌────▼────┐
          │ Go 应用 │ ── /livekit 同源反代 ──┐
          └────┬────┘                        │
               │                        ┌────▼────┐
          ┌────▼────┐                   │ LiveKit │
          │ 数据库  │                   └────▲────┘
          └─────────┘                        │
                                  WebRTC（客户端直连，不经过反代）
                                             │
                                      浏览器 / 桌面 / 移动
```

反代层只面对一个上游，`/api`、`/ws`、`/uploads`、`/livekit` 全部由 `:8998` 提供。LiveKit 无需独立域名、证书或反代规则；媒体流量（7882 tcp/udp、3478/udp）由客户端直连。小规模可全部组件同机，规模扩大后 LiveKit 与数据库可独立部署。

`deploy/` 有两个 compose 入口，共用 `docker-compose.base.yml`：

- `docker-compose.standard.yml`：由 `COMPOSE_PROFILES` 选择 `app` / `livekit` / `edge` / `postgres` / `rustfs` / `observability`
- `docker-compose.yml`：固定 `app + livekit` 的精简入口，不读 profiles

## 技术选型

| 层 | 采用技术 | 选型理由 |
|----|---------|--------|
| 后端语言 | Go 1.27 | 编译为静态二进制、并发与内存表现好 |
| HTTP 框架 | Gin | 生态成熟、中间件机制清晰 |
| ORM | GORM | 自动迁移，SQLite / PostgreSQL / MySQL 通用 |
| 数据库 | SQLite / PostgreSQL / MySQL / Turso | 渐进式选型，覆盖从单机到托管远程库 |
| 事件总线 | 内嵌 NATS JetStream | 不引入外部依赖，同时提供 KV 与事件队列 |
| 语音与屏幕共享 | LiveKit | 支持自建与 Cloud，同源反代简单 |
| 前端 | React 19.3 + Vite 8.4（Rolldown） | 生态成熟、构建快 |
| 路由 / 状态 | TanStack Router 1.x + TanStack Query + zustand 5 | 类型安全路由、服务端状态与轻量客户端状态分离 |
| 样式 / 组件 | Tailwind 4.3 + Radix 自建组件 | 主题切换方便，可访问性有保障 |
| 桌面宿主 | Go + MyGo + 系统 WebView | 产物小、无 Electron 运行时 |
| 移动宿主 | Capacitor 8 + Android / iOS 原生工程 | 复用 Web 前端，接入原生音频与推送能力 |
| 文档站 | VitePress | 静态生成，站内搜索，与代码同仓维护 |

## 下一步

- [API 参考](/reference/api) — 接口细节
- [权限说明](/guide/permissions) — 鉴权流程说明
- [部署到服务器](/deploy/) — 部署形态与编排
- [客户端下载与指南](/guide/desktop) — 桌面端功能