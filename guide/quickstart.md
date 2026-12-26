# 五分钟跑起来

本页说明如何在本地启动 GOSpeak，完成语音与文字功能的验证。

## 前置依赖

| 工具 | 版本 | 用途 |
|------|------|------|
| Go | 1.27.5+ | 编译后端 |
| Node.js | 24+ | 编译前端（根仓与 client 的 engines 要求 `>=24`） |
| pnpm | 10.11+ | 安装各端依赖 |
| Docker | 最新 | 运行 LiveKit 语音服务 |

SQLite 使用纯 Go 驱动（`glebarez/sqlite`），**不需要 gcc / CGO**，没有 C 编译器的机器也能构建。未安装 Docker 时仍可启动，文字功能不受影响，语音房间无法使用。

## 第一步：获取代码并安装依赖

仓库是 monorepo 结构：根仓只放部署与发版编排，`client/`、`server/`、`docs/` 是三个子模块，**克隆时必须带 `--recursive`**。

```bash
git clone --recursive https://github.com/GOSpeak-org/GOSpeak.git
cd GOSpeak

# 根仓工具链（commitlint / release 校验等）
pnpm install

# 前端工作区（web / desktop / mobile / packages）
cd client && pnpm install --frozen-lockfile && cd ..
```

## 第二步：生成配置文件

```bash
cd deploy && ./init.sh && cd ..
```

`init.sh` 以 `.env.example` 为模板生成 `deploy/.env`，并随机填充 `JWT_KEY`、`STORAGE_ENCRYPT_KEY`、`LIVEKIT_KEY`、`LIVEKIT_SECRET` 等密钥。本地开发只需确认（`LIVEKIT_PUBLIC_URL` 保持留空）：

```ini
DB_TYPE=SQLite
SFU_PROVIDER=livekit
LIVEKIT_HOST=ws://localhost:7880
LIVEKIT_KEY=<init.sh 生成>
LIVEKIT_SECRET=<init.sh 生成>
```

服务端启动时会自动向上查找仓库根的 `deploy/.env`，无需把配置再复制到 `server/server/` 下。

## 第三步：启动语音服务

只用 Docker 启动 LiveKit（精简版 compose 只包含 `gospeak` 与 `livekit`，不读 `COMPOSE_PROFILES`）：

```bash
docker compose -f deploy/docker-compose.yml up -d livekit
```

检查状态：

```bash
docker compose -f deploy/docker-compose.yml ps livekit
```

`Up` 表示 LiveKit 已运行。7880 信令端口只绑定宿主机回环 `127.0.0.1:7880`，本机后端可以通过 `ws://localhost:7880` 访问，公网不可见；浏览器信令统一经应用同源的 `/livekit` 反代进入。精简版与全档位版在端口绑定上一致，不要额外把 7880 暴露到公网。

## 第四步：启动后端与前端

仓库没有统一的 `pnpm dev`，需要在两个终端分别启动：

```bash
# 终端 1：后端（读取仓库根 deploy/.env）
cd server/server
go run main.go server
```

```bash
# 终端 2：前端（Vite dev server，代理 /api/v1、/ws、/uploads 到 8998）
cd client
pnpm --filter @gospeak/web dev
```

就绪后：

- 界面地址 `http://localhost:3000`
- 后端地址 `http://localhost:8998`
- 接口文档 `http://localhost:8998/swagger/index.html`（仅非生产环境注册；`APP_ENV=prod` 下不暴露）

> 只跑后端 / 只跑 `go run main.go server` 时，API 可用但前端页面需要前端 dev server 或 `STATIC_DIR` 指向构建产物。

## 第五步：登录

首次启动自动创建管理员账号：

| 用户名 | 密码 |
|--------|------|
| `admin` | `admin123` |

在登录页填入即可。首次以默认密码登录后会弹出修改密码提示，可先「跳过，暂不修改」；该默认账号仅在库中不存在 `admin` 时创建一次，**公网部署前必须修改密码**。

## 第六步：验证语音

1. 左侧栏点「首页」进入发现页，创建（或进入）一个域
2. 在域中创建一个语音房间
3. 进入房间，浏览器请求麦克风权限，允许
4. 头像亮起、说话时显示发言光环，表示语音已接通

验证多人效果时，另开一个无痕窗口使用其他账号登录并进入同一房间。

## 常见问题

**界面白屏 / 接口全 404**
后端未启动，或前端代理没有连上 `8998`。查看后端终端输出，常见原因是 `deploy/.env` 的数据库或端口配置有误。如需直接访问构建后的前端，可把 `STATIC_DIR` 指向 `client/web/dist`。

**能登录但进语音房间没有声音**
LiveKit 未运行或无法连接。执行 `docker compose -f deploy/docker-compose.yml ps` 与 `logs livekit` 查看状态；`LIVEKIT_PUBLIC_URL` 保持留空，由应用自动推导同源的 `/livekit` 地址。

**端口被占用**
后端默认 8998，前端默认 3000。通过 `SERVER_PORT` 修改后端端口；前端 dev server 的端口在 `client/web/vite.config.ts` 中固定配置。

**Swagger 页面 404**
`/swagger` 只在非生产环境注册，确认启动时没有设置 `APP_ENV=prod` / `GIN_MODE=release`。

## 下一步

- 只想把服务跑起来、不想装工具链 → [Docker Compose 部署](/deploy/compose)
- 局域网或公网部署 → [部署到服务器](/deploy/)
- 桌面客户端安装与使用 → [桌面客户端](/guide/desktop)
- Android 客户端 → [移动客户端](/guide/mobile)
- 服务端配置项 → [配置项](/guide/configuration)
- 界面各区域说明 → [界面导览](/guide/tour)