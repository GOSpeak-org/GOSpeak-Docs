# 权限说明

GOSpeak 的权限分两层，这两层经常被混淆：

- **平台角色**：管理整个实例的后台，例如查看用户列表、修改 OAuth 配置
- **域角色**：只管理某一个域内部，例如在该域内踢人、审核入域申请

两层互不影响。在 A 域拥有管理员身份，不代表能进入 B 域，也不代表能访问平台后台。

## 平台角色

启动时自动写入三个内置角色：

| 角色 | 默认权限范围 | 说明 |
|------|-------------|------|
| `admin` | 除 `audit:read` 外的全部权限码 | 平台管理员；`audit:read` 需手工授予 |
| `user` | `room:create` `room:read` `message:send` `message:read` `announcement:read` | 普通用户，占绝大多数；**不含 `domain:create`** |
| `ban` | 无任何权限 | 被封禁，登录与受保护接口都会被拦截 |

首次启动会自动创建默认 `admin` 账号（密码 `admin123`）。用默认密码登录时前端会弹出强制修改密码流程，部署后应立即修改。

### 普通用户的默认权限

```
room:create         建房间
room:read           看房间
message:send        发消息
message:read        看消息
announcement:read   看公告
```

`domain:create` **默认不授予普通用户**，新建域属于管理动作，仅 `admin` 默认持有；需要时可在「管理 → 角色权限」中显式授予。旧版本曾把 `domain:create` 授予 `user`，启动种子时会按迁移名单从存量 `user` 角色中收回。

也特别注意**没有** `user:read` 和 `role:read`：一旦授予，侧栏会出现更多「管理」入口。

### 全部权限码

| 权限码 | 管理范围 |
|--------|--------|
| `room:create` / `room:read` / `room:update` / `room:delete` | 房间增删改查 |
| `user:read` / `user:update` / `user:delete` | 用户查询、改角色、封禁与删号 |
| `role:read` / `role:manage` | 平台角色与权限关联的读写 |
| `message:read` / `message:send` / `message:delete_others` | 消息读取、发送、删除他人消息 |
| `mute:manage` | 用户级全局禁言 |
| `signal:kick` | 从信令层踢人下线 |
| `sfu:manage` | 查看 / 修改 SFU 配置 |
| `storage:read` / `storage:manage` / `storage:delete` | 存储配置读写与删除对象 |
| `email_config:read` / `email_config:manage` | 邮件配置读写 |
| `oauth:read` / `oauth:manage` | 第三方登录配置读写 |
| `domain:create` / `domain:read` / `domain:manage` / `domain:delete` | 域的创建、后台列表与查看、修改、删除 |
| `domain:invite` | 邀请码权限码，仍保留在权限目录与默认域角色中；当前邀请码路由只校验 `domain:invite:manage`，该码不单独生效 |
| `domain:invite:manage` | 邀请码管理（创建、列表、停用、查看使用记录） |
| `domain:member:review` | 审批入域申请 |
| `domain:kick` | 从域内移除成员 |
| `domain:role:manage` | 管理域内角色与成员域角色 |
| `domain:room-layout:manage` | 配置域内房间分组与排序 |
| `announcement:read` / `announcement:manage` | 系统公告读取 / 管理 |
| `audit:read` | 查看审计日志（**默认不授予任何角色**，需手动授权） |

### 修改角色权限

通过接口（需要 `role:manage`）：

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/v1/role/list` | 平台角色列表 |
| POST | `/api/v1/role/create` | 新建平台角色 |
| POST | `/api/v1/role/update` | 修改平台角色 |
| POST | `/api/v1/role/delete` | 删除平台角色 |
| POST | `/api/v1/permission/list` | 全部权限码 |
| POST | `/api/v1/permission/role` | 某角色已分配的权限 |
| POST | `/api/v1/permission/sync` | 同步某角色的权限集合 |

前端在「管理 → 角色权限」页面勾选也能完成相同修改，效果一致。

## 域角色

每个域内部维护一套独立角色，与平台角色无关。建域时自动初始化三个系统角色：

| 域角色 | 默认权限 | 说明 |
|--------|----------|------|
| `owner` | 全部域权限（不存权限行） | 建域的人，拥有最高权限；不能被踢出，也不能直接退出域 |
| `admin` | 域管理、邀请与邀请码管理、审核申请、踢人、域角色管理、房间布局，以及房间 CRUD、消息收发与删除他人消息 | 域管理员 |
| `member` | `room:create` `room:read` `message:send` `message:read` | 普通成员 |

域还支持**自定义角色**：通过 `/api/v1/domain/roles/create|update|delete` 创建角色并分配可授权的域权限码。可分配给域角色的权限码包括：

```
domain:manage domain:invite domain:invite:manage domain:member:review
domain:kick domain:role:manage domain:room-layout:manage
room:create room:read room:update room:delete
message:send message:read message:delete_others
```

`domain:create` / `domain:read` / `domain:delete` 属于平台级权限，不在域角色可分配范围内。

一个人在不同域可以是不同角色。在自建域中是 owner，在其他人的域中可能是 member；某成员在域内的实际权限 = 其域角色绑定的权限码（owner 视为全量），平台管理员/持有对应平台权限的用户也可执行部分管理操作（具体按接口校验）。

## 鉴权流程

每个请求依次经过以下几层：

```
请求
 ├─ JWTAuth()          从 Cookie 或 Authorization: Bearer 取令牌，验签、验过期、验令牌版本、验黑名单
 ├─ BanCheck()         封禁判定（ban 角色 / 封禁记录）直接 403
 ├─ RequirePermission  按 role → 权限 映射查有没有（平台权限）
 ├─ RequireDomainMember  域相关接口额外校验当前用户是否属于该域
 └─ Handler            域内操作再按域角色权限 / owner 校验
```

部分接口不需要权限码，但要求「是资源本人或持有某权限」，使用的是 `RequireOwnerOrPermission`——例如修改自己的资料任何用户都可以，修改他人的资料则需要 `user:update`。

域相关接口分两类校验：

- 平台权限：如 `domain:create`（`RequirePermission`）
- 域内权限：如 `domain:kick`、`domain:invite:manage`，由域角色权限或对应平台权限任一满足（handler 内通过 `HasDomainPermission` 或平台权限校验）

## 改密码与旧令牌的关系

改密码或重置密码会使旧令牌失效。`users.token_version` 存在于 JWT 中，改密 / 重置密码会将该值加一，之前签发的所有令牌随之立即作废。

登出是另一套机制：将该次令牌的 JTI 写入内嵌 NATS 的 KV 黑名单，到期自动清理。

## 排查权限问题

**看不到「管理」入口**
平台角色不是 admin，或者角色缺少对应的 `read` 权限（如 `user:read` / `role:read` / `domain:read` 等）；管理后台各板块按权限单独显隐。

**接口返回 403 但角色配置无误**
查看返回的 code：`1013` 表示权限不足；`1001`-`1017` 范围内的认证类错误说明令牌本身有问题（过期、被吊销、版本不匹配）。

**域内管理操作全部不可用**
域角色是 `member`，未被授予管理权限；可在「管理 → 域 → 域角色」或域设置里调整域角色权限。

**被封禁账号的登录行为**
被封禁账号在登录、刷新令牌、OAuth 回调时都会被直接拒绝（返回用户被封禁错误），已持有的有效令牌在受保护接口会被 `BanCheck` 拦截返回 403。

## 下一步

- [API 参考](/reference/api) — 每个接口的权限要求
- [OAuth 登录](/guide/oauth) — 第三方登录的配置方法