# 第三方登录

支持 GitHub、Google、QQ 三个平台。配置完成后，登录页会自动出现对应的登录按钮。

## 工作流程

1. 用户点击「用 GitHub 登录」
2. 跳转到 GitHub 授权页
3. 用户同意后 GitHub 跳回服务器回调地址
4. 服务器使用 code 换取用户信息，查找或创建本地账号并签发令牌
5. 回调响应通过 **HttpOnly Cookie**（`gospeak_token` / `gospeak_refresh_token`，名字可配置）写入登录态，与账号密码登录保持一致

全部配置在后台完成，无需修改代码，也无需重启服务。

## 第一步：在第三方平台创建应用

三个平台都需要填写「回调地址」，格式固定：

```
https://你的域名/api/v1/oauth/callback/<provider>
```

`<provider>` 只能是 `github`、`google`、`qq` 之一。

示例如下：

| 平台 | 回调地址 |
|------|---------|
| GitHub | `https://voice.example.com/api/v1/oauth/callback/github` |
| Google | `https://voice.example.com/api/v1/oauth/callback/google` |
| QQ | `https://voice.example.com/api/v1/oauth/callback/qq` |

应用创建完成后会获得 `Client ID` 和 `Client Secret`，供下一步配置使用。

> 本地调试同样支持 OAuth，回调地址填写 `http://localhost:8998/api/v1/oauth/callback/github`。GitHub 只接受已备案的域名或者 localhost，其他 IP 地址无法使用。

## 第二步：在后台填写配置

使用管理员账号登录，进入「管理 → OAuth」，选择平台、粘贴 Client ID / Secret，保存。

也可以通过接口配置：

```bash
curl -X POST https://voice.example.com/api/v1/oauth/admin/providers \
  -H "Authorization: Bearer <你的令牌>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "github",
    "client_id": "你的-client-id",
    "client_secret": "你的-client-secret",
    "redirect_url": "https://voice.example.com/api/v1/oauth/callback/github",
    "enabled": true
  }'
```

各平台的授权地址、换 token 地址、用户信息地址均为内置值，无需填写。仅当接入其他平台时才需要自行提供完整配置。

为了隔离本地开发与生产，环境变量与回调流程还涉及：

| 变量 / 行为 | 说明 |
|-------------|------|
| `OAUTH_AUTO_CREATE_USER` | 默认 `true`：OAuth 登录遇到未绑定的第三方身份时自动新建本地账号；设为 `false` 时**拒绝自动建号**，仅允许已绑定账号通过该平台登录（未绑定用户需先用账号密码登录并在「设置 → 账户」完成绑定） |
| `STORAGE_ENCRYPT_KEY` | 生产必填，用于加密保存 OAuth provider 的 `client_secret` |

OAuth 回调成功后与普通登录一样写 HttpOnly Cookie，同时 API 也支持 `Authorization: Bearer <access_token>` 用于脚本调用。

## 第三步：验证

退出登录并回到登录页，页面上应出现「使用 GitHub 登录」的按钮。

点击按钮完成一次完整的授权流程，登录成功即表示配置生效。

## 用户关联机制

首次使用某个平台登录时，系统按「平台 + 平台用户 ID」查找已有绑定关系：

- 已绑定 → 直接登录对应账号
- 未绑定且 `OAUTH_AUTO_CREATE_USER=true` → 新建本地账号，用户名取平台昵称（重名自动追加后缀）
- 未绑定且 `OAUTH_AUTO_CREATE_USER=false` → 拒绝登录，提示先登录原账号后绑定该第三方账号

同一用户通过 GitHub 与 Google 两个平台登录时，默认会产生**两个独立账号**。账号合并需要手动处理，当前版本没有自动合并机制。

### 已登录用户绑定与解绑

登录后进入「设置 → 账户」可以管理第三方账号：

- 「已绑定」区域列出当前账号关联的所有第三方登录方式，可点击解除绑定
- 「可绑定」区域列出当前系统启用的其他平台，点击后在弹窗中完成授权绑定
- 绑定使用弹窗触发 `GET /api/v1/oauth/bind/:provider`（需携带当前登录 Cookie），回调写入绑定关系后关闭弹窗
- 解绑后该第三方登录方式无法再登录此账号；最后一个登录方式存在时允许解绑第三方（账号仍可用密码登录）

## 常见问题排查

**点击按钮报 400 / 500**
多数情况下是回调地址与平台上填写的地址不一致。协议（http/https）、域名、末尾斜杠都必须完全相同。

**QQ 登录失败率高**
QQ 互联要求域名已备案，且回调地址必须与申请时填写的完全一致，端口也不能有差异。

**Google 报 redirect_uri_mismatch**
Google Cloud Console 中的「已获授权的重定向 URI」需要一字不差地添加回调地址。

**配置已修改但按钮未出现**
登录页的按钮数据来自 `/api/v1/oauth/providers`，该接口存在缓存。硬刷新页面即可看到最新配置。

**需要临时停用某个平台**
将该 provider 的 `enabled` 改为 `false`，配置会保留，之后随时可以重新启用。

## 相关接口

| 方法 | 路径 | 权限 | 用途 |
|------|------|------|------|
| GET | `/api/v1/oauth/providers` | 公开 | 登录页获取已启用平台列表（只返回名称等公开字段） |
| GET | `/api/v1/oauth/login/:provider` | 公开 | 发起授权跳转 |
| GET | `/api/v1/oauth/callback/:provider` | 公开 | 平台回调，建立登录态或绑定关系 |
| GET | `/api/v1/oauth/bind/:provider` | 登录即可 | 为当前账号发起绑定授权 |
| GET | `/api/v1/oauth/accounts` | 登录即可 | 当前账号已绑定的第三方账号列表 |
| DELETE | `/api/v1/oauth/accounts/:provider` | 登录即可 | 解除指定平台绑定 |
| GET | `/api/v1/oauth/admin/providers` | `oauth:read` | 后台 provider 列表（不含密钥明文） |
| POST | `/api/v1/oauth/admin/providers` | `oauth:manage` | 新增 provider |
| PUT | `/api/v1/oauth/admin/providers` | `oauth:manage` | 修改 provider（id 在请求体中） |
| DELETE | `/api/v1/oauth/admin/providers/:id` | `oauth:manage` | 删除 provider |

## 下一步

- [邮件配置](/guide/email) — 注册验证码和找回密码
- [权限说明](/guide/permissions) — 谁能改这些配置
