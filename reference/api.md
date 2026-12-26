# API 参考

本页按资源列出全部 HTTP 接口、认证方式与权限要求。所有接口均以 `/api/v1` 为前缀（健康检查与 `/uploads/*` 除外）；除 `GET` 与文件上传外，请求体均为 JSON。

## 基本约定

### 响应格式

成功：

```json
{ "code": 0, "msg": "success", "data": { ... } }
```

失败时 `data` 恒为 `null`：

```json
{ "code": 1011, "msg": "user not found", "data": null }
```

### 认证：Cookie 与 Bearer 二选一

浏览器端登录成功后，服务端以 **HttpOnly Cookie** 写入登录态，后续请求自动携带，无需前端拼接请求头：

| Cookie | 默认名 | 说明 |
|--------|--------|------|
| access token | `gospeak_token` | 默认 15 分钟 |
| refresh token | `gospeak_refresh_token` | 默认 7 天 |

Cookie 名称、作用域、`Secure` 与 `SameSite` 可通过 `ACCESS_COOKIE_NAME` / `REFRESH_COOKIE_NAME` / `COOKIE_*` 配置。`SameSite=none` 时必须显式配置不含 `*` 的 `WS_ALLOWED_ORIGINS`，否则启动校验直接失败。

同时支持 API 客户端使用的标准请求头：

```
Authorization: Bearer <access_token>
```

`/auth/login`、`/auth/refresh_token`、`/auth/refresh` 等接口的响应 `data` 中仍会返回 `access_token`、`refresh_token`、`expires_in`、`user`（可用于 CLI / 移动端 / 脚本）。两种方式取其一即可；同时存在时以认证中间件解析到的令牌为准。

令牌缺失、过期、被吊销或签名版本不匹配时，返回认证类错误码（`1001`-`1017`）。

### 限流

按客户端 IP 的限流（触发返回限流错误）：

| 接口组 | 限制 |
|--------|------|
| `/auth/login`、`/auth/register`、`/auth/reset_password` | 10 次/分钟 |
| `/auth/refresh_token` | 60 次/分钟 |
| `/email/send_code`、`/email/verify_code` | 5 次/分钟（同一组） |
| `/invite/preview`、`/invite/register` | 20 次/小时 |
| `/domain/create` | 10 次/分钟 |
| `/system/update/check` | 30 次/分钟 |

### 权限列说明

- **登录**：任意已登录用户（未封禁）
- **公开**：无需登录
- **admin 角色**：平台 `admin` 角色（`RequireRole("admin")`），不是域内 `admin`
- **权限码**：平台权限（如 `user:read`）；域内权限（如 `domain:kick`）由平台权限或该域角色同名权限任一满足

## 认证

| 方法 | 路径 | 认证 | 说明 |
|------|------|------|------|
| POST | `/auth/login` | 公开 | 用户名密码登录（限流 10 次/分钟）；返回令牌并 Set-Cookie |
| POST | `/auth/register` | 公开 | 注册（限流 10 次/分钟） |
| POST | `/auth/refresh_token` | 公开 | 使用 refresh token 换新令牌（限流 60 次/分钟，优先读 Cookie） |
| POST | `/auth/reset_password` | 公开 | 邮箱验证码重置密码（限流 10 次/分钟） |
| POST | `/auth/logout` | 登录 | 登出，当前 access token JTI 写入 NATS 黑名单并清 Cookie |
| POST | `/auth/refresh` | 登录 | 刷新当前会话令牌 |
| POST | `/auth/change_password` | 登录 | 修改当前账号密码（递增 `token_version`，旧令牌全部失效） |
| POST | `/auth/first_change_password` | 登录 | 首次登录 / 默认密码改密（同样使旧令牌失效） |

登录请求：

```json
{ "username": "demo", "password": "123456" }
```

登录响应 `data` 包含 `access_token`、`refresh_token`、`expires_in`、`user`（可能含 `need_change_password` 提示前端引导修改默认密码），并通过 `Set-Cookie` 写入 HttpOnly Cookie。默认管理员 `admin` / `admin123` 仅用于首次启动。

## 用户

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/user/profile` | 登录 | 当前用户资料 |
| POST | `/user/info` | 登录 | 按用户名查询公开资料 |
| GET / POST | `/user/preset-avatars` | 登录 | 预置头像列表；POST 更新头像配置（管理） |
| POST | `/user/update-profile` | 登录 | 更新当前用户昵称、头像、简介等 |
| POST | `/user/push-token` | 登录 | 上报移动端推送令牌（APNs / FCM） |
| POST | `/user/list` | `user:read` | 用户列表 |
| POST | `/user/get` | `user:read` | 按 UUID 查询用户 |
| POST | `/user/delete` | `user:delete` | 删除用户 |
| POST | `/user/update-role` | `user:update` | 修改平台角色（含封禁 `ban`） |

头像没有独立上传接口：先经存储预签名流程上传拿到 URL，再传给 `/user/update-profile`。

## 域

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/domain/create` | `domain:create` | 创建域（限流 10 次/分钟）；创建者为 owner |
| POST | `/domain/get` | 域成员 | 域详情 |
| POST | `/domain/list` | `domain:read` | 管理端全部域列表 |
| POST | `/domain/list-public` | 登录 | 公开域列表 / 搜索 |
| POST | `/domain/my-domains` | 登录 | 当前用户已加入的域 |
| POST | `/domain/update` | 域主 / `domain:manage` | 修改名称、简介、图标、公开状态等 |
| POST | `/domain/delete` | 域主 / `domain:delete` | 删除域（不可恢复） |
| POST | `/domain/leave` | 域成员 | 退出域（owner 不能直接退出） |
| POST | `/domain/kick` | `domain:kick` | 移出成员 |
| POST | `/domain/members` | 域成员 | 成员列表 |
| POST | `/domain/my-permissions` | 域成员 | 当前用户的域角色与权限 |
| POST | `/domain/members/update-role` | `domain:role:manage` | 调整成员域角色 |
| POST | `/domain/roles/list` | `domain:role:manage` | 域角色列表 |
| POST | `/domain/roles/create` | `domain:role:manage` | 新建域角色 |
| POST | `/domain/roles/update` | `domain:role:manage` | 修改域角色权限 |
| POST | `/domain/roles/delete` | `domain:role:manage` | 删除域角色 |
| POST | `/domain/layout/get` | 登录 | 读取当前用户的个人域侧栏布局（域排序与域分组） |
| POST | `/domain/layout/save` | 登录 | 保存个人域侧栏布局 |
| POST | `/domain/room-layout/get` | 域成员 | 读取该域的房间分组与排序 |
| POST | `/domain/room-layout/save` | `domain:room-layout:manage` | 保存房间布局（分组增删改、房间排序） |

## 邀请与入域审核

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/invite/preview` | 公开 | 邀请码预览域信息（限流 20 次/小时） |
| POST | `/invite/register` | 公开 | 凭邀请码注册（限流 20 次/小时） |
| POST | `/invite/join` | 登录 | 凭邀请码加入域（或提交审核） |
| POST | `/invite/my-request` | 登录 | 查询某域的申请状态 |
| POST | `/invite/my-requests` | 登录 | 当前用户的全部入域申请 |
| POST | `/invite/cancel-request` | 登录 | 撤回待审核申请 |
| POST | `/domain/invites/list` | `domain:invite:manage` | 域邀请码列表 |
| POST | `/domain/invites/create` | `domain:invite:manage` | 创建邀请码 |
| POST | `/domain/invites/disable` | `domain:invite:manage` | 停用邀请码 |
| POST | `/domain/invites/redemptions` | `domain:invite:manage` | 邀请码使用记录 |
| POST | `/domain/join-requests/list` | `domain:member:review` | 入域申请列表 |
| POST | `/domain/join-requests/review` | `domain:member:review` | 审核入域申请（通过 / 拒绝） |
| POST | `/domain/join-approval/config` | `domain:manage` | 读取 / 修改入域审核配置 |

## 平台角色与权限

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/role/list` | `role:read` | 平台角色列表 |
| POST | `/role/create` | `role:manage` | 新建平台角色 |
| POST | `/role/update` | `role:manage` | 修改平台角色 |
| POST | `/role/delete` | `role:manage` | 删除平台角色 |
| POST | `/permission/list` | `role:read` | 全部权限码 |
| POST | `/permission/role` | `role:read` | 指定角色已分配的权限 |
| POST | `/permission/sync` | `role:manage` | 同步角色权限集合 |

权限码与默认角色见 [权限说明](/guide/permissions)。

## 房间

房间（Room）归属于某个域，`domain_uuid` 必填。`voice` 房间同一时间对应一个 LiveKit Room；`text` 房间不使用 LiveKit。

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/room/create` | 域成员 + `room:create` | 创建房间 |
| POST | `/room/list` | 域成员 + `room:read`（传 `domain_uuid` 时）或平台管理员 | 房间列表，可分页与按类型筛选 |
| POST | `/room/get` | 域成员 + `room:read` | 房间详情 |
| POST | `/room/update` | `room:update` 或创建者 | 更新房间设置 |
| POST | `/room/delete` | `room:delete` 或创建者 | 删除房间 |

创建房间请求字段：

| 字段 | 说明 |
|------|------|
| `domain_uuid` | 所属域，必填 |
| `name` | 房间名，必填 |
| `type` | `voice`（默认）或 `text` |
| `password` | 进房密码（可选） |
| `description` | 房间说明（可选） |
| `limit` | 人数上限（语音房有效） |
| `audio_only` | 是否仅语音模式，默认 `true` |
| `allow_audience` | 是否允许旁听，默认 `true` |

## 消息

房间消息**发送**经 WebSocket（见 [信令事件](/reference/events)），HTTP 接口提供历史查询、增量同步、未读与表情回应：

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/room/messages/list` | `message:read` | 历史消息（游标 / 分页） |
| POST | `/room/messages/search` | `message:read` | 关键词搜索 |
| POST | `/room/messages/since` | `message:read` | 按游标拉取增量消息（重连补拉） |
| POST | `/room/messages/mark-read` | 登录 | 标记已读（更新已读游标） |
| POST | `/room/messages/unread` | 登录 | 未读数 / 未读摘要 |
| POST | `/room/messages/react` | `message:send` | 添加 / 切换表情反应 |

权限校验按房间所属域进行：平台权限或域角色权限任一满足即可。

## 私聊

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/conversation/list` | 登录 | 会话列表（含未读） |
| POST | `/conversation/messages` | 登录 | 会话消息（游标分页） |
| POST | `/conversation/send` | 登录 | 发送私聊消息（HTTP 接口） |
| POST | `/conversation/mark-read` | 登录 | 标记会话已读 |

## 公告

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/announcement/list` | 登录 | 当前用户可见的公告列表（平台 + 已加入域） |
| POST | `/announcement/unread-count` | 登录 | 未读公告数 |
| POST | `/announcement/mark-read` | 登录 | 标记已读 |
| POST | `/announcement/admin/list` | `announcement:manage`（平台公告）或 `domain:manage` | 管理端公告列表 |
| POST | `/announcement/admin/create` | 平台公告需 `announcement:manage`；域公告需该域 `domain:manage` | 创建公告 |
| POST | `/announcement/admin/update` | 同上（按公告范围校验） | 修改公告 |
| POST | `/announcement/admin/delete` | 同上（按公告范围校验） | 删除公告 |

## 禁言

用户级全局禁言（非域内禁言）：

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/mute/create` | `mute:manage` | 创建禁言（可设时长 / 永久） |
| POST | `/mute/cancel` | `mute:manage` | 取消禁言 |
| POST | `/mute/status` | `mute:manage` | 查询某用户禁言状态 |
| POST | `/mute/list` | `mute:manage` | 禁言列表 |

## 信令与语音

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/signal/token` | 登录 | 获取进房令牌与 `serverUrl`（`/livekit` 或显式 `LIVEKIT_PUBLIC_URL`） |
| GET | `/signal/ws-endpoint` | 登录 | 获取信令地址 |
| GET | `/signal/rooms` | admin 角色 | 列出当前 LiveKit 房间（`RequireRole("admin")`） |
| GET | `/signal/participants` | admin 角色 | 列出房间成员（`RequireRole("admin")`） |
| POST | `/signal/webhook` | 公开（LiveKit 签名校验） | 接收 LiveKit 房间 / 成员 / 轨道事件 |

## SFU 配置

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/sfu/config` | `sfu:manage` | 当前激活 provider 的配置 |
| POST | `/sfu/config/:provider` | `sfu:manage` | 指定 provider 的配置 |
| POST | `/sfu/update-config` | `sfu:manage` | 修改配置并激活 |
| POST | `/sfu/providers` | `sfu:manage` | 列出已配置的 provider |
| POST | `/sfu/effective-config` | `sfu:manage` | 实际生效配置（标注 env / DB 来源） |

## 存储

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/storage/presign` | 登录 | 获取上传地址（`local` 模式返回后端直传地址） |
| POST | `/storage/confirm` | 登录 | 确认上传完成并登记对象 |
| POST | `/storage/upload` | 登录 | 直接上传文件（multipart） |
| POST | `/storage/delete` | `storage:delete` | 删除对象 |
| POST | `/storage/config` | `storage:read` | 读取存储配置（密钥不回显） |
| POST | `/storage/update-config` | `storage:manage` | 修改配置并重建 provider |
| POST | `/storage/test-config` | `storage:read` | 用表单值测试连通性 |

本机存储模式下文件通过 `GET /uploads/*` 提供访问（挂在根路径，不在 `/api/v1` 下）。

## 邮件

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/email/send_code` | 公开 | 发送邮箱验证码（限流 5 次/分钟） |
| POST | `/email/verify_code` | 公开 | 校验验证码（同一限流组） |
| POST | `/email/config` | `email_config:read` | 读取邮件配置（密码不回显） |
| POST | `/email/update-config` | `email_config:manage` | 修改邮件配置（保存即生效） |

## OAuth

用户侧：

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/oauth/providers` | 公开 | 已启用的第三方登录方式 |
| GET | `/oauth/login/:provider` | 公开 | 发起授权跳转 |
| GET | `/oauth/callback/:provider` | 公开 | 平台回调；登录成功写 HttpOnly Cookie，绑定成功写关联关系 |
| GET | `/oauth/bind/:provider` | 登录 | 为当前账号发起第三方绑定授权 |
| GET | `/oauth/accounts` | 登录 | 当前账号已绑定的第三方账号列表 |
| DELETE | `/oauth/accounts/:provider` | 登录 | 解除指定平台绑定 |

管理端（需 `oauth:read` / `oauth:manage`）：

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/oauth/admin/providers` | `oauth:read` | provider 列表（不含密钥明文） |
| POST | `/oauth/admin/providers` | `oauth:manage` | 新增 provider |
| PUT | `/oauth/admin/providers` | `oauth:manage` | 修改 provider（`id` 在请求体中） |
| DELETE | `/oauth/admin/providers/:id` | `oauth:manage` | 删除 provider |

## 用户组（遗留接口）

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/user-group/list` | 登录 | 当前用户的命名分组列表 |
| POST | `/user-group/create` | 登录 | 创建名称分组 |
| POST | `/user-group/update` | 登录 | 更新名称分组 |
| POST | `/user-group/delete` | 登录 | 删除名称分组 |

该组接口只做用户级名称 CRUD，与「域」「侧栏域分组」均无关，当前前端没有界面入口，保留用于兼容旧客户端。个人侧栏分组请使用 `/domain/layout/get|save`。

## 审计、系统与运维

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/audit/list` | `audit:read` | 审计日志列表（默认不授予任何角色，需手动授权） |
| GET | `/system/stream` | admin 角色 | 服务状态 SSE 流（在线房间、连接数等） |
| GET | `/system/update/current` | 登录 | 当前服务端版本 |
| GET | `/system/update/check` | 登录 | 检查是否有新版本（限流 30 次/分钟） |

`/system/update/*` 返回的是用户可见的版本信息，因此对所有已登录用户开放，不需要 admin 角色。

## 健康检查与静态资源

挂在根路径，不在 `/api/v1` 下：

| 路径 | 说明 |
|------|------|
| `GET /ping` | 进程存活即返回 200，不访问数据库 |
| `GET /readyz` | 实际 ping 数据库，失败返回 503；负载均衡 / 容器健康检查使用 |
| `GET /metrics` | Prometheus 指标；生产必填 `METRICS_TOKEN`，需 `Authorization: Bearer <token>`（dev / 未生产模式未设置时公开） |
| `GET /uploads/*` | 本机存储模式下上传文件的静态访问 |

## WebSocket

实时事件经由 `/ws` 的 WebSocket 连接承载（另有一个仅服务端内部使用的 worker 端点，桌面 / 移动端本地反代按白名单转发 `/wsworker`）。事件列表见 [信令事件](/reference/events)。

## 交互式文档（Swagger）

仅**非生产环境**注册 `/swagger/index.html`（生产环境返回 404，避免暴露内部接口形状与调试入口）。Swagger 由代码注解生成，只覆盖部分接口（例如 domain layout、OAuth 绑定、邮箱配置等未必全部收录），**以本页文档与实际路由为准**。

## 下一步

- [错误码](/reference/errors) — 完整错误码表
- [信令事件](/reference/events) — WebSocket 事件
- [权限说明](/guide/permissions) — 权限码含义
- [域与房间](/guide/domains) — 域相关业务流程