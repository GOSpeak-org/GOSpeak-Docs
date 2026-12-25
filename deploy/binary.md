# 单二进制部署

GOSpeak 服务端可以编译为单个 Go 二进制运行。但请注意当前发布链的现状：

- **Docker 镜像（推荐）**在构建时从 `client/web` 构建前端并内嵌进二进制，开箱即用
- **服务端 Release 二进制目前不包含 Web 前端**：`server/server/internal/webui/dist` 只有占位符，发布流水线里「嵌入 Web 前端」仍是待实现项（TODO）。裸二进制部署时需要**单独下载 Web 端产物** `gospeak-web-v<版本>-dist.tar.gz`，解压后通过 `STATIC_DIR` 指向其中的 `dist` 目录（或放到 `/app/static`、`./static`）
- `deploy/install-binary.sh` 尚未接通服务端 Release 所在仓库（见下文「一键安装脚本现状」），当前请按手动步骤部署

## 适用场景

- 裸机部署，且未安装 Docker
- 树莓派、NAS、软路由等资源有限的小型设备
- 无法安装容器的内网机器
- 需要注册为 systemd 服务

## 不适用场景

单二进制**只包含应用本身**，不含 LiveKit。因此：

- 仅文字聊天 → 单二进制已可满足需求
- 需要语音 → 另行部署 LiveKit，并通过 `LIVEKIT_HOST` 指向该实例

若希望减少部署步骤，可使用 [Docker Compose](/deploy/compose)，该方案会一并管理 LiveKit 与前端资源。

## 一键安装脚本现状

仓库中的 `deploy/install-binary.sh` 设计的流程是：自动识别平台 → 从 GitHub Releases 拉取 `gospeak-server-v*` 二进制与 LiveKit → 校验 SHA256 → 安装到 `/opt/gospeak` 并生成 `.env` 与 systemd 服务。

**但当前有两处未接通，直接执行会失败：**

1. 脚本里的 `GOSPEAK_REPO="GOSpeak-org/GOSpeak"` 在根仓查询 `gospeak-server-v*` Release，而服务端二进制实际发布在 [`GOSpeak-org/GOSpeak-Server`](https://github.com/GOSpeak-org/GOSpeak-Server/releases) 的 Release 上
2. 脚本假定二进制已内嵌前端，但当前 server 发布二进制不含前端，也不下载 Web dist

在脚本修复前，请使用下面的**手动下载 + `STATIC_DIR`** 步骤。脚本本身留在 `deploy/install-binary.sh`，修复点只需把仓库指向拆成 server / web 两个并补 Web dist 下载。

## 手动下载

### 服务端二进制

从 [GOSpeak-Server Releases](https://github.com/GOSpeak-org/GOSpeak-Server/releases) 下载 `gospeak-server-v<版本>` 条目中的二进制（位于 Release 的 Assets）：

| 文件 | 平台 |
|------|------|
| `gospeak-server-v<VERSION>-linux-amd64` | Linux x86_64 |
| `gospeak-server-v<VERSION>-linux-arm64` | Linux ARM64（ARM 服务器、部分 NAS） |
| `gospeak-server-v<VERSION>-linux-armv7` | Linux ARMv7（树莓派 2/3） |
| `gospeak-server-v<VERSION>-darwin-amd64` | macOS Intel |
| `gospeak-server-v<VERSION>-darwin-arm64` | macOS Apple Silicon |
| `gospeak-server-v<VERSION>-windows-amd64.exe` | Windows x64 |
| `gospeak-server-v<VERSION>-windows-arm64.exe` | Windows on ARM |
| `gospeak-server-v<VERSION>-freebsd-amd64` / `-freebsd-arm64` | FreeBSD |
| `gospeak-server-v<VERSION>-openbsd-amd64` | OpenBSD |

同一 Release 还提供 `SHA256SUMS-gospeak-server-v<VERSION>.txt`（括号内兼容旧命名 `SHASUMS-...`）校验和：

```bash
sha256sum -c SHA256SUMS-gospeak-server-v<VERSION>.txt --ignore-missing
```

### Web 前端产物

从 [Releases](https://github.com/GOSpeak-org/GOSpeak-Client/releases) 找到对应的 `gospeak-web-v<版本>` 条目，下载：

```
gospeak-web-v<VERSION>-dist.tar.gz
```

解压到部署目录，例如 `/opt/gospeak/web/`，确认压缩包内的 `index.html` 所在目录（下文假设为 `/opt/gospeak/web/dist`，以实际解压结果为准）。

## 运行

```bash
chmod +x gospeak-server-v<VERSION>-linux-amd64
mv gospeak-server-v<VERSION>-linux-amd64 /opt/gospeak/gospeak

# 前端解压目录
mkdir -p /opt/gospeak/web
tar -xzf gospeak-web-v<VERSION>-dist.tar.gz -C /opt/gospeak/web

# 启动（生产环境）
cd /opt/gospeak
STATIC_DIR=/opt/gospeak/web/dist ./gospeak server -e prod
```

服务默认监听 8998 端口，浏览器访问 `http://服务器IP:8998` 即进入 Web 界面。

### 参数

| 参数 | 作用 |
|------|------|
| `server` | 启动服务（未指定 `-e` 时默认 `dev` 环境；生产需显式 `server -e prod`） |
| `server -e dev` | 开发环境，读 `.env.dev` |
| `reset-password <username> <new-password> -e prod` | 直接重置某用户密码并使旧令牌失效 |
| `version` | 打印版本号 |

### 环境变量加载

`server -e prod` 会按以下优先级加载配置（已存在的进程环境变量不会被覆盖）：

1. 进程环境变量
2. `GOSPEAK_ENV_FILE` 指定的文件
3. 当前工作目录下的 `.env.prod` / `.env`
4. 从当前工作目录逐级向上查找到的 `deploy/.env`

因此可以 `cd /opt/gospeak` 后放一份 `/opt/gospeak/.env`，或在 systemd 中用 `EnvironmentFile` 显式提供。

## 生产必填配置

`server -e prod` 会做生产配置校验，缺项直接拒绝启动。最小 `.env` 示例：

```ini
APP_ENV=prod
SERVER_PORT=8998
DB_TYPE=SQLite
DB_PATH=/opt/gospeak/data/app.db
DB_WAL=true

# 必须替换为随机值（openssl rand -hex 32 生成）
JWT_KEY=<至少 32 字符的随机字符串>
STORAGE_ENCRYPT_KEY=<64 位十六进制>
METRICS_TOKEN=<随机令牌>

STORAGE_TYPE=local
STORAGE_LOCAL_DIR=/opt/gospeak/data/uploads

SFU_PROVIDER=livekit
LIVEKIT_HOST=ws://127.0.0.1:7880
LIVEKIT_PUBLIC_URL=
LIVEKIT_KEY=<LiveKit API Key，至少 8 字符>
LIVEKIT_SECRET=<LiveKit API Secret，至少 32 字符>

NATS_STORE_DIR=/opt/gospeak/data/nats
```

说明：

- `NATS_STORE_DIR` 留空时默认回退到数据库文件同级目录的 `nats/`；无论如何，该目录必须可写且随数据库一起备份，否则丢失后全体登录态失效
- LiveKit 凭据也可留空，改为在管理后台「SFU」中配置；但启用语音时两者必须有一处配置
- `STATIC_DIR` 是前端目录；若把前端放在 `/opt/gospeak/static`（二进制工作目录下的 `static/`）或 `/app/static`，可省略该变量

## 配置 systemd 服务

systemd 方式提供开机自启、崩溃自动重启与 journald 日志管理。

`/etc/systemd/system/gospeak.service`：

```ini
[Unit]
Description=GOSpeak
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=gospeak
Group=gospeak
WorkingDirectory=/opt/gospeak
EnvironmentFile=/opt/gospeak/.env
Environment=STATIC_DIR=/opt/gospeak/web/dist
ExecStart=/opt/gospeak/gospeak server -e prod
Restart=always
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

准备目录与用户：

```bash
sudo useradd -r -s /sbin/nologin gospeak
sudo mkdir -p /opt/gospeak/data /opt/gospeak/web
sudo cp gospeak-server-v<VERSION>-linux-amd64 /opt/gospeak/gospeak
sudo tar -xzf gospeak-web-v<VERSION>-dist.tar.gz -C /opt/gospeak/web
sudo chown -R gospeak:gospeak /opt/gospeak
sudo chmod 600 /opt/gospeak/.env
```

启动：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gospeak
sudo systemctl status gospeak
```

查看日志：

```bash
journalctl -u gospeak -f
```

## 外部前端目录

前端目录解析优先级：

```
STATIC_DIR > /app/static > ./static（相对工作目录） > 二进制内嵌前端
```

- 当前官方发布的 server 二进制没有内嵌前端（只有占位符），所以**必须**通过前三者之一提供 Web dist
- Docker 镜像内已内嵌前端，Docker 部署无需设置 `STATIC_DIR`
- 更新前端时只需替换目录内容，无需重新编译二进制
- 外部目录必须包含 `index.html`，否则视为无效并继续向下回退

## 自行编译

在 monorepo 中编译（`server/server` 为 Go 模块根）：

```bash
# 编译前端并放到 server 的内嵌目录（可选；不内嵌则部署时用 STATIC_DIR 指定）
cd client
pnpm install --frozen-lockfile
pnpm --filter @gospeak/web build
mkdir -p ../server/server/internal/webui/dist
cp -R web/dist/. ../server/server/internal/webui/dist/

# 编译服务端
cd server/server
go build -trimpath -ldflags="-s -w" -o build/gospeak main.go
```

交叉编译示例：

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o build/gospeak-linux-amd64 main.go
```

产物位于 `server/server/build/`（目录被 gitignore，不会入库）。`deploy/Dockerfile` 是官方二进制的构建参考：它从 `client/web` 构建前端并放入 `internal/webui/dist` 后，再 `CGO_ENABLED=0` 编译。

## 常见问题

**启动报配置校验失败**
生产模式（`server -e prod` 或 `APP_ENV=prod`）强制要求强 `JWT_KEY`、`STORAGE_ENCRYPT_KEY`（64 位 hex）、`METRICS_TOKEN`；任何一项缺失或为占位值都会拒绝启动。检查 `.env` 是否被读到了正确的工作目录 / `GOSPEAK_ENV_FILE`。

**访问页面显示占位页或 404**
二进制没有内嵌真实前端，且没有找到可用的外部前端目录。下载 `gospeak-web-v<版本>-dist.tar.gz` 并设置 `STATIC_DIR` 指向含 `index.html` 的目录。

**SQLite 报权限错误**
运行用户对 `DB_PATH` 所在目录没有写权限，需通过 `chown` 修正目录属主。

**修改 .env 后未生效**
重启进程即可生效；systemd 部署下执行 `sudo systemctl restart gospeak`。如果同名键已存在于 systemd 的 `Environment=` 或 shell 环境中，它的优先级高于 `.env`。

**内存占用持续增长**
Go 运行时的正常现象，内存占用会趋于稳定。若持续增长且不回落，可在项目中提交 issue。

**更换端口**
使用 `SERVER_PORT=9000 ./gospeak server -e prod` 启动，或将变量写入 `.env` / systemd 配置。

## 下一步

- [部署到服务器](/deploy/) — Docker 方案（推荐）
- [配置项](/guide/configuration) — 全部环境变量
- [故障排查](/deploy/troubleshooting) — 按症状排查