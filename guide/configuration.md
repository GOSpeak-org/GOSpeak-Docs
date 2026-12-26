# 配置项

GOSpeak 全部靠环境变量配置，没有独立的配置文件。改完重启进程生效。

推荐统一维护一份 **`deploy/.env`**（由 `deploy/.env.example` 复制或 `deploy/init.sh` 生成），但实际存在覆盖链：**进程环境变量（已设置则不覆盖）> `GOSPEAK_ENV_FILE` > 工作目录 `.env.<env>` / `.env` > 向上查找到的仓库根 `deploy/.env`**，逐文件仅填空缺键。

| 场景 | 怎么读到 |
|------|---------|
| Docker Compose | compose 变量替换 + 应用容器注入（变量来源 `deploy/.env`） |
| 本地开发 `cd server/server && go run main.go server` | 启动时自动向上查找仓库根的 `deploy/.env`，也读工作目录下的 `.env.<env>` / `.env` |
| 直接跑二进制 `server -e prod` | 同上；也可用 `GOSPEAK_ENV_FILE=/path/to/env` 显式指定 |

默认只需维护 `deploy/.env`；本地仍可在工作目录放 `.env.<env>` / `.env` 覆盖 `deploy/.env`（进程环境变量优先级最高）。

## 启动校验与必填项

服务启动时会校验配置：非法值直接拒绝启动；生产环境（`APP_ENV=prod`）额外强制以下安全项。

| 变量 | 要求 |
|------|------|
| `JWT_KEY` | 签发登录令牌的密钥。生产必须显式配置、至少 32 字符且不能是占位值（`change-me` / `default-secret` 等），用 `openssl rand -hex 32` 生成；开发默认 `default-secret` |
| `STORAGE_ENCRYPT_KEY` | 生产必填，64 位十六进制，用于加密存储 / OAuth 等敏感字段；非空但不是 64 位会拒绝启动 |
| `METRICS_TOKEN` | 生产必填，保护 `/metrics` 指标端点；开发留空时 `/metrics` 免鉴权 |
| `LIVEKIT_KEY` / `LIVEKIT_SECRET` | 启用语音时需要；两者必须同时配置，生产环境非空时强校验（Key ≥ 8 字符、Secret ≥ 32 字符、不能是占位值） |
| `LIVEKIT_HOST` | 启用语音时需要（后端访问 LiveKit 的地址）。容器部署 `ws://livekit:7880`，云服务 `wss://xxx.livekit.cloud` |
| `LIVEKIT_PUBLIC_URL` | **默认留空**。留空时应用按请求 Host 自动推导 `wss://<域名>/livekit`，信令走内置同源反代；Cloud 或独立域名时才显式填写 |
| `EMAIL_CODE_SECRET` | `EMAIL_ENABLED=true` 时必填 |
| `DB_HOST` | `DB_TYPE` 非 SQLite 且未配置 `DB_DSN` 时必填 |
| `COOKIE_SAMESITE=none` | 必须显式配置 `WS_ALLOWED_ORIGINS` 且不能包含 `*`，否则启动失败 |

补充说明：

- LiveKit 凭据允许 env 两项都留空：此时服务层回退到管理后台保存的 `sfu_configs`；若两边都没配，启动日志会给出 warning，签发房间 token 时失败
- `ACCESS_COOKIE_NAME` 与 `REFRESH_COOKIE_NAME` 不能同名；`COOKIE_PATH` 必须以 `/` 开头
- `SFU_PROVIDER` 目前仅支持 `livekit`；`STORAGE_TYPE` 仅支持 `local` / `s3`；`DB_TYPE` 仅支持 `SQLite` / `PostgreSQL` / `MySQL`

## 数据库

| 变量 | 默认 | 说明 |
|------|------|------|
| `DB_TYPE` | `SQLite` | `SQLite` / `PostgreSQL` / `MySQL` |
| `DB_PATH` | `db/app.db` | SQLite 文件位置，其他类型忽略 |
| `DB_WAL` | `false` | SQLite 开启 WAL 模式，提升并发读性能，建议开启 |
| `DB_HOST` | `localhost` | 非 SQLite 时必填（`DB_DSN` 为空时） |
| `DB_PORT` | — | 空则按 `DB_TYPE` 回退：PostgreSQL 5432 / MySQL 3306 |
| `DB_USER` | — | 空则按 `DB_TYPE` 回退：postgres / root |
| `DB_PASSWORD` | — | 数据库密码 |
| `DB_DSN` | — | 自定义完整连接串；优先于 `DB_PATH`，但 `TURSO_DATABASE_URL` 优先于本项 |
| `TURSO_DATABASE_URL` / `TURSO_AUTH_TOKEN` | — | Turso (libSQL) 远程库；使用 SQLite/libSQL 驱动，URL 优先于 `DB_DSN`；`TURSO_AUTH_TOKEN` 优先于 DSN 中的 `authToken` |

表结构由 GORM 自动迁移，启动时自动建表、加字段，无需手动执行 SQL。

## 语音

| 变量 | 默认 | 说明 |
|------|------|------|
| `SFU_PROVIDER` | `livekit` | 目前仅支持该值 |
| `LIVEKIT_HOST` | — | 后端访问 LiveKit 的地址，见上 |
| `LIVEKIT_PUBLIC_URL` | 空 | 留空 = 同源 `/livekit` 自动推导；仅独立域名 / LiveKit Cloud 时显式填 `wss://...` |
| `LIVEKIT_KEY` | — | LiveKit API Key |
| `LIVEKIT_SECRET` | — | LiveKit API Secret，须与 LiveKit 侧一致 |

亦可在管理后台「SFU」中修改并存入数据库；**非空的 `LIVEKIT_HOST` / `LIVEKIT_KEY` / `LIVEKIT_SECRET` 环境变量优先，数据库值仅在对应 env 留空时生效**。

## 存储

上传的头像、附件、表情图的存储位置。更详细说明见 [文件存储](/guide/storage)。

| 变量 | 默认 | 说明 |
|------|------|------|
| `STORAGE_TYPE` | `local` | `local` 存本机磁盘，`s3` 存对象存储 |
| `STORAGE_LOCAL_DIR` | `uploads` | `local` 模式的落盘目录 |
| `STORAGE_ENDPOINT` | — | S3 端点，如 RustFS、R2、MinIO |
| `STORAGE_BUCKET` | — | 桶名 |
| `STORAGE_REGION` | — | 区域，部分服务商需要 |
| `STORAGE_ACCESS_KEY` | — | Access Key |
| `STORAGE_SECRET_KEY` | — | Secret Key，加密存储 |
| `STORAGE_PATH_PREFIX` | `uploads/` | 对象键前缀；仅 `s3` 模式生效，`local` 模式忽略 |
| `STORAGE_PUBLIC_BASE_URL` | — | 使用 CDN 时填 CDN 地址 |
| `STORAGE_ENCRYPT_KEY` | — | 加密上述密钥，生产必填（64 位 hex） |

后台「存储」页保存的配置存于数据库，运行时优先于 env 中的存储项（`STORAGE_ENCRYPT_KEY` 除外）。

## 邮件

用于注册验证码与找回密码。未启用时相关功能不可用。

| 变量 | 默认 | 说明 |
|------|------|------|
| `EMAIL_ENABLED` | `false` | 总开关 |
| `SMTP_HOST` | — | SMTP 服务器 |
| `SMTP_PORT` | `587` | 端口 |
| `SMTP_USERNAME` | — | 账号 |
| `SMTP_PASSWORD` | — | 密码 |
| `SMTP_FROM` | — | 发件地址 |
| `SMTP_FROM_NAME` | `GoSpeak` | 发件人显示名 |
| `EMAIL_CODE_TTL` | `10m` | 验证码有效期 |
| `EMAIL_SEND_COOLDOWN` | `60s` | 同一邮箱两次发送的间隔 |
| `EMAIL_CODE_SECRET` | — | 验证码签名密钥，`EMAIL_ENABLED=true` 时必填 |

邮件配置也可在管理后台「邮箱」页维护。

## 服务

| 变量 | 默认 | 说明 |
|------|------|------|
| `SERVER_PORT` | `8998` | 后端监听端口 |
| `APP_ENV` | — | `dev` / `prod`（也接受 `development` / `production`）；`prod` 启用生产安全校验与 release 日志默认值 |
| `CORS_ORIGIN` | `*` | 允许的跨域来源，生产建议填前端域名 |
| `STATIC_DIR` | — | 外部前端静态目录。解析优先级：`STATIC_DIR` > `/app/static` > `./static` > 二进制内嵌前端 |
| `GIN_MODE` | — | 空：prod = release / dev = debug；显式设置则覆盖 |
| `WS_ALLOWED_ORIGINS` | — | WebSocket 来源白名单（空 = 同源）；多个 origin 用逗号分隔 |
| `TRUSTED_PROXIES` | — | 信任的代理 IP/CIDR（逗号分隔），用于 ClientIP 解析 |
| `TLS_CERT` / `TLS_KEY` | — | 同时配置时直跑 HTTPS + HTTP/2 |
| `OAUTH_AUTO_CREATE_USER` | `true` | OAuth 回调是否自动创建未绑定用户；`false` 时仅允许已绑定账号登录 |
| `ACCESS_COOKIE_NAME` | `gospeak_token` | access token cookie 名 |
| `REFRESH_COOKIE_NAME` | `gospeak_refresh_token` | refresh token cookie 名 |
| `COOKIE_DOMAIN` / `COOKIE_PATH` | — / `/` | Cookie 作用域 |
| `COOKIE_SECURE` | `auto` | `auto` / `true` / `false` |
| `COOKIE_SAMESITE` | `lax` | `lax` / `strict` / `none`；设为 `none` 时必须显式配置不含 `*` 的 `WS_ALLOWED_ORIGINS` |
| `METRICS_TOKEN` | — | `/metrics` 访问令牌；生产必填（留空启动即失败），dev 留空 = 免鉴权 |

## 日志

| 变量 | 默认 | 说明 |
|------|------|------|
| `LOG_LEVEL` | 空（dev=debug / prod=info） | `trace` / `debug` / `info` / `warn` / `warning` / `error` / `fatal` / `panic` |
| `LOG_FORMAT` | 空（dev=text / prod=json） | `json` 便于日志系统采集，`text` 便于人看 |
| `LOG_OUTPUT` | 空（等效 stdout） | `stdout` / `stderr` / `file` / `both` |
| `LOG_FILE` | 空（file/both 时等效 `logs/app.log`） | `LOG_OUTPUT=file/both` 时的日志路径 |
| `LOG_CALLER` | `false` | 日志里带文件名和行号 |

## 事件总线

内部事件、JWT 黑名单、密钥轮换、异步任务都跑在进程内的 NATS 上。**不需要也不能配外部 NATS。**

| 变量 | 默认 | 说明 |
|------|------|------|
| `NATS_SUBJECT_PREFIX` | `gospeak` | 主题与 KV 桶的前缀（内嵌 NATS 为单实例，通常保持默认） |
| `NATS_CONNECT_TIMEOUT` | `2s` | 连接超时 |
| `NATS_NAME` | — | 实例名（空 = 主机名-pid 自动生成） |
| `NATS_EMBEDDED_PORT` | — | 内嵌 NATS 端口（空 = 随机） |
| `NATS_WAL_PATH` | — | 断线事件磁盘 WAL 路径（空 = 禁用） |
| `NATS_STORE_DIR` | 空（回退 DB 同级 `nats/`） | 内嵌 NATS JetStream 数据目录，承载 JWT 签名密钥 / 黑名单 / refresh-family；compose 全档位部署设为 `/app/nats` 独立卷，精简版落在 DB 卷内 `/app/db/nats` |

## 令牌

| 变量 | 默认 | 说明 |
|------|------|------|
| `JWT_KEY` | `default-secret` | HMAC 签名密钥；生产禁止空值、占位值或短于 32 字符（启动校验拦截） |
| `JWT_KEY_TTL` | `24h` | 签名密钥轮换周期（NATS KV 可用时） |
| `JWT_ACCESS_TTL` | `15m` | access token 有效期（登录响应 `expires_in` 同源） |
| `JWT_REFRESH_TTL` | `168h` | refresh token 有效期 |
| `BCRYPT_COST` | `12` | 密码哈希工作因子 |

## 常见配置组合

### 本地开发，用本机 LiveKit

```ini
APP_ENV="dev"
DB_TYPE="SQLite"
DB_WAL="true"
JWT_KEY="dev-secret"
SFU_PROVIDER="livekit"
LIVEKIT_HOST="ws://localhost:7880"
LIVEKIT_KEY="devkey"
LIVEKIT_SECRET="devsecret"
STORAGE_TYPE="local"
```

本地启动 LiveKit 可只起 compose 中的 livekit 服务：

```bash
docker compose -f deploy/docker-compose.yml up -d livekit
```

### 小团队自建，单机

```ini
APP_ENV="prod"
DB_TYPE="SQLite"
DB_WAL="true"
JWT_KEY="<openssl rand -hex 32>"
SFU_PROVIDER="livekit"
LIVEKIT_HOST="ws://livekit:7880"   # 后端访问，走容器内网
LIVEKIT_PUBLIC_URL=""             # 留空 = 自动推导 wss://<你的域名>/livekit
LIVEKIT_KEY="<随机，至少 8 位>"
LIVEKIT_SECRET="<随机，至少 32 位>"
STORAGE_TYPE="local"
STORAGE_ENCRYPT_KEY="<64 位 hex>"
METRICS_TOKEN="<随机令牌>"
CORS_ORIGIN="https://voice.example.com"
```

再配上域名和内置 Caddy（全档位 compose）：

```ini
COMPOSE_PROFILES=app,livekit,edge
GOSPEAK_DOMAIN=voice.example.com
```

启动命令在仓库根目录执行：

```bash
docker compose -f deploy/docker-compose.standard.yml up -d
```

### 用 LiveKit 云服务

```ini
SFU_PROVIDER="livekit"
LIVEKIT_HOST="wss://your-project.livekit.cloud"
# Cloud 为外部服务，不经过应用的同源反代，须显式填写浏览器侧地址
LIVEKIT_PUBLIC_URL="wss://your-project.livekit.cloud"
LIVEKIT_KEY="APIxxxxxxxx"
LIVEKIT_SECRET="xxxxxxxx"
```

该方式本地无需运行 Docker，仅启动应用。

`LIVEKIT_PUBLIC_URL` 留空表示「走应用内置的同源 `/livekit` 反代」，适用于自建 LiveKit。使用 Cloud 时必须显式填写。

## 配置不生效的排查

- Docker 部署：`docker compose -f deploy/docker-compose.standard.yml up -d`（或使用精简版 `-f deploy/docker-compose.yml`）重建容器以读取新环境变量，仅 `restart` 无效；注意 `deploy/.env` 变更后需要重新 `up -d` 让容器环境更新
- 二进制运行：须重启进程；注意环境变量优先级高于 env 文件，已在 shell 中 `export` 的值不会被 `.env` 覆盖
- SFU 后台配置存 DB，但非空 env 优先（`LIVEKIT_*` 非空时 DB 仅作回退）；存储后台配置（DB）优先于 env

## 下一步

- [域与房间](/guide/domains) — 建域、建房间、邀请码与入域审核
- [权限](/guide/permissions) — 权限体系
- [文件存储](/guide/storage) — 上传文件存储
- [部署到服务器](/deploy/) — 生产环境配置建议