# 常见问题

## 部署相关

### 服务器需要什么配置？

| 人数 | 配置 | 备注 |
|------|------|------|
| 10 人内 | 1 核 1G | 可以运行，余量有限 |
| 几十人 | 2 核 4G | 推荐起点 |
| 上百人 | 4 核 8G+ | LiveKit 建议部署在独立服务器 |

资源消耗主要来自音频转发和带宽，而非 CPU。每个发言者约占用 40-60 kbps 上行带宽，收听侧按人数累加。

### 是否必须使用 Docker？

不是必须，但**推荐 Docker 部署**：官方镜像在构建时从源码构建前端并内嵌进 Go 二进制，开箱即用，同时支持 `linux/amd64` 与 `linux/arm64`。

裸二进制方式当前有两点需要注意：

- server 发布链**暂未嵌入 Web 前端**（`internal/webui/dist` 只有占位符），需要单独下载 `gospeak-web-v<版本>-dist.tar.gz` 解压后，通过 `STATIC_DIR` 指向该目录（或放到 `/app/static`、`./static`）
- `deploy/install-binary.sh` 目前从根仓 `GOSpeak` 查询 `gospeak-server-v*` Release，而服务端二进制资产发布在 `GOSpeak-org/GOSpeak-Server` 的 Release 上，脚本尚未接通该仓，直接执行会找不到发行版；在脚本修复前请按 [单二进制部署](/deploy/binary) 手动下载二进制并配置前端目录



### 没有域名时能否使用？

可以使用，但语音功能不可用。浏览器仅在 HTTPS 或 localhost 环境下授予麦克风权限。

内网测试可以使用 `http://localhost`，或采用自签名证书；对外提供服务必须使用正规 CA 签发的证书。

### 需要开放哪些端口？

对外最少需要开放：

- `80/tcp` + `443/tcp` 用于网页访问（内置 Caddy 或自行部署的反向代理）
- `7882/udp` 媒体主通道
- `7882/tcp` 媒体兜底
- `3478/udp` TURN

媒体端口未开放时语音无法正常工作。**7880 / 7881 不需要也不应该对公网开放**：

- 精简版（`deploy/docker-compose.yml`）与全档位（`deploy/docker-compose.standard.yml`）共用 `docker-compose.base.yml`，LiveKit 的 7880 均只绑定宿主机 `127.0.0.1:7880`，供后端访问与宿主机调试
- 7882 与 3478 由 compose 发布到宿主机，需在防火墙和安全组放行
- 7881 未在 compose 中发布；LiveKit 信令对浏览器走应用内置的同源反向代理 `/livekit`，无需单独域名/端口
- 如果自行部署 LiveKit，请确保不把 7880 直接暴露到公网

云服务器上需要在系统防火墙和云厂商安全组中同时放行媒体端口。

### 能否部署到群晖 NAS？

可以，使用 Docker 部署。ARM 机型拉取 `linux/arm64` 镜像。NAS 的 CPU 性能较弱，人数较多时可能出现卡顿。

### 是否支持 ARM？

支持。Docker 镜像提供 `linux/amd64` 和 `linux/arm64`；server 发布资产覆盖 10 个目标：Linux（amd64 / arm64 / armv7）、macOS（amd64 / arm64）、FreeBSD（amd64 / arm64）、OpenBSD amd64、Windows（amd64 / arm64）。

## 使用相关

### 用户数是否存在上限？

软件层面没有硬性限制，实际上限取决于以下因素：

- 数据库：SQLite 约 50 人以内同时在线较为稳定
- 带宽：实际的主要瓶颈
- LiveKit 所在服务器性能

### 能否同时进入多个语音房间？

不支持。同一用户同一时间只能位于一个语音房间，切换房间时会自动退出上一个房间。

### 关闭浏览器后语音会断开吗？

会断开。浏览器方案下关闭标签页即断开连接。

需要保持常驻连接时使用[桌面客户端](/guide/desktop)（关闭行为可设为「隐藏到托盘」，语音连接保持不断）或 [Android 客户端](/guide/mobile)（支持后台音频与锁屏播放）。

### 支持手机端吗？

支持。Android 客户端以 APK 形式随 `gospeak-mobile-v<版本>` Release 发布，见 [移动客户端](/guide/mobile)；iOS 已有原生工程但当前没有正式发布包与 CI。手机浏览器也可访问 Web 端，但后台音频与系统级能力有限。

### 是否支持视频？

当前版本面向语音场景：支持语音通话与**屏幕共享**，暂不支持摄像头视频通话。房间数据模型中保留 `audio_only`（仅语音模式）与接入策略字段，创建语音房时默认开启 `audio_only=true`。

### 消息能否编辑和删除？

支持。用户可以随时编辑和删除自己的消息；删除他人消息需要 `message:delete_others` 权限。

### 是否支持私聊？

支持。左侧栏「聊天」面板即为私聊会话。

### 数据存储在哪里？

- 用户、域、房间、消息、公告、审计日志、NATS JetStream 状态等 → 数据库（SQLite / PostgreSQL / MySQL，或通过 `TURSO_DATABASE_URL` 使用 Turso/libSQL）
- 头像、附件、表情图 → 所配置的存储（本机 `uploads/` 目录、S3 兼容对象存储）
- 语音与屏幕共享 → 不落盘，经 LiveKit 实时转发

除使用 LiveKit Cloud、第三方 OAuth、邮件 SMTP 或你自己配置的对象存储外，不会有数据发送到第三方。

## 语音相关

### 听不到声音问题排查

按以下顺序排查：

1. 浏览器是否已授予麦克风权限
2. 服务器是否已放行 `7882/tcp`、`7882/udp`、`3478/udp`
3. 页面使用 HTTPS 时，`/api/v1/signal/token` 返回的 `serverUrl` 是否为 `wss://<你的域名>/livekit`
4. LiveKit 容器是否正常运行：`docker compose ps livekit`

详细步骤见[故障排查](/deploy/troubleshooting)。

### 回声问题排查

外放状态下扬声器声音会被麦克风拾取形成回声，佩戴耳机可以避免。

### 声音断续问题排查

带宽不足或 UDP 丢包所致。检查服务器出网带宽是否已达到上限。

### 能否调节单个成员的音量？

支持。在成员列表中点击对应成员，弹出卡片中包含音量条，音量按成员独立调节。

### 「静音」与「禁言」的差异

- **静音**：仅影响本地听到的声音，其他成员不受影响
- **禁言**：用户级全局禁言，由服务端用户策略强制执行（能力支持时经 LiveKit 媒体层尽力 hard mute，`enforcement` 取 `hard` / `degraded` / `soft`），被禁言者无法发送声音但仍可收听

## 配置相关

### LiveKit 是否需要 Redis？

不需要。单节点 LiveKit 不依赖 Redis，多节点集群才需要，该场景需自行按 LiveKit 文档配置，不在 GOSpeak 的部署清单范围内。

### 是否需要外部 NATS 服务？

不需要，也无法配置。NATS 为进程内嵌运行，负责内部事件、JWT 黑名单、密钥轮换、异步任务。

### 如何修改端口？

```ini
SERVER_PORT=9000
```

Docker 部署还需要修改 `deploy/docker-compose.base.yml` 中的端口映射（应用默认 8998，LiveKit 7880/7882/3478）。

### 配置修改后不生效的排查

Docker 部署需要使用 `docker compose -f deploy/docker-compose.standard.yml up -d`（或精简版 `-f deploy/docker-compose.yml`），不能使用 `restart`——后者不会重新读取环境变量。

存储 / 邮件 / OAuth 为数据库配置优先（邮件首次启动会把 env 写入数据库，之后以数据库为准）；SFU 相反——非空的 `LIVEKIT_HOST` / `LIVEKIT_KEY` / `LIVEKIT_SECRET` 环境变量优先，数据库值仅在对应 env 留空时生效。

### 能否修改界面文字？

可以。Web 前端在 monorepo 的 `client/web`，多语言文案在 `client/packages/i18n/src/locales/`（`zh-CN.json` / `en-US.json`），修改对应词条后重新构建前端或 Docker 镜像。界面右上角内置中文 / English 切换，不依赖第三方服务。

### 能否调整侧栏的域分组？

最左图标栏的域图标可以拖拽排序、拖入个人域分组；域分组只影响当前用户，数据由 `/domain/layout/get|save` 保存。域内所有成员看到的房间分组与排序则由管理员在「管理 → 域 → 域详情 → 分组与排序」配置（需要 `domain:room-layout:manage`）。

## 账号相关

### 默认管理员账号是什么？

`admin` / `admin123`。首次启动时若数据库中不存在 `admin` 账号则自动创建。**对外网开放前必须修改默认密码。**

### 管理员密码找回方法

使用服务端自带的 `reset-password` 命令直接改密（无需旧密码，且会递增 `token_version` 让所有旧令牌失效）：

```bash
# Docker 部署
docker compose -f deploy/docker-compose.standard.yml exec gospeak \
  /app/gospeak reset-password admin <新密码> -e prod

# 裸二进制（在服务器上运行）
gospeak reset-password admin <新密码> -e prod
```

该命令会按 `-e` 指定的环境加载 env 文件（`GOSPEAK_ENV_FILE` / `.env.*` / `deploy/.env`），定位到与服务器相同的数据库后更新密码。注意：`gospeak` 命令必须在与运行环境相同的配置和数据库路径下执行，若使用 SQLite 需指向同一个 DB 文件。

### 如何封禁用户？

在「管理 → 用户管理」或「禁言 / 封禁」入口将用户设为封禁 / `ban` 角色。被封禁账号登录、刷新令牌、OAuth 回调都会直接被拒绝；其已持有的令牌在后续受保护接口会被 `BanCheck` 拦截返回 403。

### 邀请码和注册用户的关系

邀请码用于注册并加入域，所有用户都是注册用户。开启「入域审核」的域，注册后还需管理员审批才能成为成员。

## 升级相关

### 如何升级？

**使用预构建镜像（推荐）：**

```bash
git pull --recurse-submodules
git submodule update --init --recursive
docker compose -f deploy/docker-compose.standard.yml pull
docker compose -f deploy/docker-compose.standard.yml up -d
```

**从源码构建镜像：**

```bash
git pull --recurse-submodules
git submodule update --init --recursive   # Dockerfile 构建需要 client/server 子模块内容
docker build -f deploy/Dockerfile -t gospeak:local .
# deploy/.env 中设置 GOSPEAK_IMAGE=gospeak:local、GOSPEAK_PULL_POLICY=never
docker compose -f deploy/docker-compose.standard.yml up -d --force-recreate gospeak
```

**二进制部署：** 下载新的 `gospeak-server-v<版本>-<target>` 并替换二进制；若前端有更新，同时替换 Web dist 并保持 `STATIC_DIR` 指向。配合 LiveKit 独立运行时同时替换其二进制。

数据库表结构由 GORM 自动迁移，升级前应先备份。

### 升级是否会丢失数据？

不会。数据保存在数据卷中，重建容器不影响数据。

但执行 `docker compose down -v` 时，`-v` 会删除数据卷——该操作不可逆。

### 能否从旧版本直接升级到最新版？

跨多个版本升级时建议先备份再执行，中途可能存在不兼容的迁移；单个版本之间一般没有问题。

## 仍未解决

- [故障排查](/deploy/troubleshooting) — 按症状查
- 在 [GitHub](https://github.com/GOSpeak-org/GOSpeak/issues) 提交 issue，附上版本号、容器状态、相关日志
