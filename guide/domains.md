# 域、房间与邀请

## 域的概念

一个「域」（Domain）是一个独立的语音空间，定位类似 Discord 的一个服务器，或者一个公会。

每个域里包含：

- 若干**语音房**——进入后即为语音/音视频房间
- 若干**文字房**——发送文字消息、回复与表情回应的场所
- 一套**成员和角色**——归属于该域自身，与其他域无关
- 可选的**房间布局**——由管理员配置分组与排序
- 可选的**入域审核**与**邀请码**

一个人可以加入多个域，在每个域中的身份相互独立：在自建域中可以是 owner，在其他域中可能是普通成员或管理员。加入的域会出现在最左图标栏中，可拖拽排序或归入个人域分组。

## 建域

登录后在「发现」页右上角（或「管理 → 域」页右上角）点击**新建域**：

- 创建者自动成为该域的 `owner`，拥有域内最高权限
- 新建时可设置域名称、简介、图标与是否公开（公开展示在发现页）
- 接口层对建域限流 **10 次/分钟**

> 建域需要平台权限 `domain:create`，**普通用户默认不持有该权限**（默认只包含房间、消息、公告读取相关权限）。需要使用由管理员在「角色权限」中授予，或直接由管理员/域主创建。

## 发现与加入

「发现」页提供：

- **搜索公开域**：调用 `/domain/list-public`，只返回公开域
- **邀请码加入**：输入邀请码或打开邀请链接 `https://你的域名/invite/d/<邀请码>`
- **我的域**：当前用户已加入的域
- **分享链接**：按域创建、复制、停用邀请码，并查看使用记录
- **我的申请**：查看自己提交的入域申请，可撤回待审核申请

### 邀请码与入域审核

邀请码由拥有 `domain:invite:manage` 权限的域管理员在域内创建：

1. 未注册用户打开邀请链接，先通过邀请码完成注册（公开注册接口限流 20 次/小时）
2. 已登录用户凭邀请码直接提交加入
3. 域开启「入域审核」时，提交会进入待审核队列，由拥有 `domain:member:review` 权限的管理员审批通过或拒绝
4. 未开启审核时直接成为域成员

邀请码可以停用——停用后邀请码立即失效，适用链接外泄场景。邀请码使用记录与入域审核配置都在域管理端维护。

## 房间（频道）

### 新建房间

进入域后，在房间列表右上角点击「新建房间」（或在「管理 → 域 → 域详情」中新建）。表单字段：

| 字段 | 说明 |
|------|------|
| 房间类型 | `语音房` 或 `文字房` |
| 房间名称 | 必填 |
| 房间密码 | 选填；留空为公开房间，进入需输入密码 |
| 人数上限 | 仅语音房可设置；文字房不限制人数 |
| 仅语音模式 | 语音房可关闭，关闭后允许音视频 |
| 允许旁听 | 开启后未上麦成员可旁听；关闭后仅成员加入 |
| 创建后进入域页 | 控制创建后的跳转行为 |
| 房间说明 | 选填；编辑房间时可修改，密码不在编辑页修改 |

### 房间布局

管理员可以在「管理 → 域 → 域详情」的房间布局面板（界面标题「分组与排序」）中配置该域所有成员看到的房间分组与顺序：

- 新建 / 重命名 / 删除房间分组
- 拖拽调整分组顺序
- 将房间拖入分组、在分组内排序或移回未分组
- 保存后对所有成员生效（接口 `/domain/room-layout/get` 与 `/domain/room-layout/save`）

> 不要与**个人域分组**混淆：最左图标栏里的「域分组」保存在当前用户自己的布局里（`/domain/layout/get|save`），只影响本人侧栏，别人看不到。

需要权限 `domain:room-layout:manage`（域内角色或平台权限均认可）。

### 房间和 LiveKit 的关系

界面上呈现的是「房间」，底层对应 LiveKit 的 Room。一个语音房在同一时间对应一个 LiveKit 房间，所有成员加入后处于同一个房间；文字房不使用 LiveKit，只走消息与 WebSocket。

## 成员管理

### 域角色

每个域内部维护独立的角色体系：

| 角色 | 说明 |
|------|------|
| `owner` | 建域的人。拥有最高权限，无法被移出域，可删除域 |
| `admin` | 域管理员，默认拥有域内管理权限（成员审核、邀请、踢人、角色、房间布局等） |
| `member` | 普通成员，可正常收听和发言 |

域内支持自定义角色（`/domain/roles/list|create|update|delete`，均需要 `domain:role:manage`），每个角色携带一组域权限码。建域时默认初始化 `owner` / `admin` / `member` 三个角色。

### 成员管理操作

- **查看成员**：`/domain/members`，返回域内成员及其域角色
- **踢出**：`/domain/kick`，需要 `domain:kick`（域角色或平台权限）
- **改角色**：`/domain/members/update-role`，需要 `domain:role:manage`
- **角色 CRUD**：`/domain/roles/*`，需要 `domain:role:manage`
- **修改域信息**：`/domain/update`，需要域主、`domain:manage` 域角色或平台权限
- **删除域**：`/domain/delete`，需要域主或平台 `domain:delete`，删除后不可恢复
- **退出域**：`/domain/leave`，owner 需先转移或删除域（实现上禁止 owner 直接退出）
- **禁言**：平台级 `mute:manage`，是用户级全局禁言，禁止其发布本地音轨、仍可收听；不是域内单独禁言
- **封禁**：平台级封禁，加入黑名单后禁止登录

## 相关接口

所有接口前缀为 `/api/v1`，除特别说明外都需要登录（HttpOnly Cookie 或 `Authorization: Bearer`）。

### 域

| 方法 | 路径 | 权限 / 说明 |
|------|------|-------------|
| POST | `/domain/create` | `domain:create`，限流 10 次/分钟 |
| POST | `/domain/get` | 域成员，按 `domain_uuid` 获取域详情 |
| POST | `/domain/list` | `domain:read`，管理端域列表 |
| POST | `/domain/list-public` | 登录即可，公开域搜索/列表 |
| POST | `/domain/my-domains` | 当前用户已加入的域 |
| POST | `/domain/update` | 域主 / `domain:manage`，修改名称、简介、图标、公开状态 |
| POST | `/domain/delete` | 域主 / `domain:delete` |
| POST | `/domain/leave` | 域成员，退出域 |
| POST | `/domain/kick` | `domain:kick` |
| POST | `/domain/members` | 域成员，成员列表 |
| POST | `/domain/my-permissions` | 域成员，返回当前用户在域内的角色与权限 |
| POST | `/domain/roles/list` | `domain:role:manage`，域角色列表 |
| POST | `/domain/roles/create` | `domain:role:manage`，新建域角色 |
| POST | `/domain/roles/update` | `domain:role:manage`，更新域角色权限 |
| POST | `/domain/roles/delete` | `domain:role:manage`，删除域角色 |
| POST | `/domain/members/update-role` | `domain:role:manage`，调整成员域角色 |
| POST | `/domain/layout/get` | 登录用户，读取个人域侧栏布局（排序与域分组） |
| POST | `/domain/layout/save` | 登录用户，保存个人域侧栏布局 |
| POST | `/domain/room-layout/get` | 域成员，读取该域房间分组与排序 |
| POST | `/domain/room-layout/save` | `domain:room-layout:manage`，保存房间布局 |

### 邀请与加入审核

| 方法 | 路径 | 权限 / 说明 |
|------|------|-------------|
| POST | `/invite/preview` | 公开，按邀请码预览域，限流 20 次/小时 |
| POST | `/invite/register` | 公开，凭邀请码注册，限流 20 次/小时 |
| POST | `/invite/join` | 登录用户凭码加入（或提交审核） |
| POST | `/invite/my-request` | 登录用户，查询某域的申请状态 |
| POST | `/invite/my-requests` | 登录用户，自己的全部入域申请 |
| POST | `/invite/cancel-request` | 登录用户，撤回待审核申请 |
| POST | `/domain/invites/list` | `domain:invite:manage`，邀请码列表 |
| POST | `/domain/invites/create` | `domain:invite:manage`，创建邀请码 |
| POST | `/domain/invites/disable` | `domain:invite:manage`，停用邀请码 |
| POST | `/domain/invites/redemptions` | `domain:invite:manage`，邀请码使用记录 |
| POST | `/domain/join-requests/list` | `domain:member:review`，加入申请列表 |
| POST | `/domain/join-requests/review` | `domain:member:review`，审批申请 |
| POST | `/domain/join-approval/config` | `domain:manage` 或 `domain:member:review`，读取/修改审核配置 |

完整请求与响应字段见 [API 参考](/reference/api) 与 Swagger（仅非生产环境，`/swagger/index.html`）。

## 下一步

- [权限说明](/guide/permissions) — 平台角色和域角色的区别
- [界面导览](/guide/tour) — 这些功能在界面中的位置
- [房间与消息](/reference/api) — 房间、消息、私聊接口