# 部署到服务器

本页说明如何在 Linux 服务器上部署 GOSpeak。前提：一台可 SSH 登录的 Linux 机器，已安装 Docker 与 Compose v2。

## 部署要点

部署只涉及三个决策：

1. **是否有域名** —— 有域名则填 `GOSPEAK_DOMAIN`，内置 Caddy 自动 HTTPS
2. **是否有现成反向代理** —— 有则不启用 `edge` 档位，反代指向 `8998`
3. **防火墙** —— 放行 80/443 与媒体端口（7882 tcp/udp、3478/udp）

**只需要一个域名、一个上游。** LiveKit 不需要第二个域名、单独证书或单独的反代规则——信令走应用内置的同源反代 `/livekit`。官方镜像是多架构的（`linux/amd64` / `linux/arm64`），默认从 GHCR 拉取，无需本地构建。

## 部署前评估

**1. 用户规模**
- 10 人以内：单机 + SQLite
- 几十人：单机 + PostgreSQL，或将数据库独立部署
- 上百人：LiveKit 独立部署、对象存储、PostgreSQL（单实例纵向扩展）

**2. 语音自建还是云服务？**
自建 LiveKit 成本低但需自行运维；LiveKit Cloud 免运维但按量计费。详见 [语音服务](/sfu/)。

**3. 域名与 HTTPS**
浏览器仅在 HTTPS（或 localhost）下允许使用麦克风。**无 HTTPS 时浏览器无法语音。** 有域名时交由内置 Caddy 处理证书；纯局域网测试可用 self-signed 证书或 SSH 端口转发到 `localhost`。

## 推荐路线：Docker Compose

`deploy/` 下有**两个入口文件**，共用 `deploy/docker-compose.base.yml`：

| 文件 | 包含服务 | 适用场景 |
|------|----------|----------|
| `deploy/docker-compose.standard.yml` | 按 `COMPOSE_PROFILES` 启用 app / livekit / edge / postgres / rustfs / observability | 生产推荐 |
| `deploy/docker-compose.yml` | 固定 app + livekit（SQLite + 本机存储），不读 profiles | 精简起步 |

### 第一步：获取代码

monorepo 使用 Git submodule，克隆时必须带 `--recursive`：

```bash
git clone --recursive https://github.com/GOSpeak-org/GOSpeak.git
cd GOSpeak
```

已有仓库拉齐子模块：

```bash
git submodule update --init --recursive
```

### 第二步：生成配置

```bash
cd deploy
./init.sh --domain voice.example.com     # 无域名时去掉 --domain
```

`./init.sh --domain voice.example.com` 会写入域名并将 `edge` 加入 `COMPOSE_PROFILES`（已有 `app,livekit` 时追加为 `app,livekit,edge`）。档位只对全档位版 `docker-compose.standard.yml` 生效，所以生产请显式使用 `-f deploy/docker-compose.standard.yml`。

该脚本执行以下操作：

- 以 `deploy/.env.example` 为模板生成 `deploy/.env`（已有 `.env` 时加 `--force` 才会覆盖）
- 随机生成 JWT 密钥、LiveKit 密钥、存储加密密钥、`METRICS_TOKEN`
- 归一 `deploy/livekit/livekit.yaml`，使密钥仅保留在 `.env` 一处
- 校验 `.env` / `livekit.yaml` / `Caddyfile` 一致性（`--check` 只校验不写文件）

密钥统一由 compose 从 `deploy/.env` 注入。

**不启用 `edge` 的场景**：已有反向代理（Nginx / Traefik / Dokploy / 宝塔），或纯局域网无域名时，**不传 `--domain`**（或手动将 `edge` 从 `COMPOSE_PROFILES` 中移除），反代指向宿主机 `8998`。

### 第三步：确认档位

上一步传了 `--domain`，`deploy/.env` 中应为：

```ini
COMPOSE_PROFILES=app,livekit,edge
```

未传 `--domain`（已有反代 / 局域网）则为 `app,livekit`，不含 `edge`。

### 第四步：启动

在**仓库根目录**执行：

```bash
docker compose -f deploy/docker-compose.standard.yml up -d
```

默认使用 GHCR 发布镜像 `ghcr.io/gospeak-org/gospeak:latest`，首次会拉取镜像，无需构建。需要最新代码或自建镜像时见下文「从源码构建镜像」。

### 第五步：验证

```bash
curl -s http://localhost:8998/ping        # 应用自身（GOSPEAK_PORT 默认 8998）
curl -s http://localhost:8998/readyz      # 就绪探针（会检查数据库）
curl -s https://voice.example.com/ping    # 经 Caddy（有域名时）
```

返回成功表示服务已启动。浏览器打开 `https://域名`（或 `http://服务器IP:8998`）应可见界面。首次登录使用 `admin` / `admin123`，按提示立即修改密码。

## 三种场景

### 场景一：有域名，使用内置 Caddy（推荐）

```bash
cd deploy && ./init.sh --domain voice.example.com && cd ..
docker compose -f deploy/docker-compose.standard.yml up -d
```

Caddy 自动申请并续期证书、将 HTTP 重定向到 HTTPS、处理 WebSocket 升级。域名 A 记录指向本机公网 IP，防火墙放行 80/443。

### 场景二：已有反向代理

**不传 `--domain`**（或手动将 `edge` 从 `COMPOSE_PROFILES` 移除）：

```bash
cd deploy && ./init.sh && cd ..
```

此时 `deploy/.env` 中为：

```ini
COMPOSE_PROFILES=app,livekit
GOSPEAK_DOMAIN=
GOSPEAK_PORT=8998
```

将现有反代指向 `http://<宿主机>:8998` 这**一个上游**，`/api`、`/ws`、`/uploads`、`/livekit` 全部同源经过它。反代侧需保留 `Host` 与 `X-Forwarded-Proto` 头，并放行 WebSocket 升级。

**无需为 LiveKit 编写任何 location。** 详见 [反代与 HTTPS](/deploy/reverse-proxy)。

### 场景三：局域网 / 无域名测试

**不传 `--domain`**：

```bash
cd deploy && ./init.sh && cd ..
```

保持 `app,livekit`，浏览器访问 `http://<服务器IP>:8998`。

若使用内置 Caddy 统一到 80 端口，手动将 `edge` 加入档位（未传 `--domain` 时不会被自动追加）：

```ini
COMPOSE_PROFILES=app,livekit,edge
GOSPEAK_DOMAIN=
```

`GOSPEAK_DOMAIN` 留空时 Caddy 仅监听 `:80`，纯 HTTP，不申请证书。浏览器打开 `http://<服务器IP>`。

> 麦克风需要安全上下文：仅 localhost 或 HTTPS 下授权。`http://<局域网IP>` 可进入页面，但浏览器无法使用语音。局域网验证语音可通过 SSH 端口转发至 `http://localhost:8998`，或使用桌面 / Android 客户端并信任自签证书。

## 档位选择

`deploy/.env` 中的 `COMPOSE_PROFILES` 决定启动哪些组件（仅 `docker-compose.standard.yml` 生效）。修改该行后重新 `up -d` 即可，无需 `--profile`。

| 场景 | 配置值 |
|------|--------|
| 局域网 / 已有反代 | `app,livekit` |
| 有域名，自动 HTTPS | `app,livekit,edge` |
| 使用 PostgreSQL | `app,livekit,edge,postgres` |
| 使用对象存储 | `app,livekit,edge,postgres,rustfs` |
| 使用监控面板 | `app,livekit,edge,postgres,rustfs,observability` |

从 SQLite 迁移至 PostgreSQL 时，除改档位外还需修改数据库配置：

```ini
DB_TYPE=PostgreSQL
DB_HOST=postgres
DB_PORT=5432
DB_USER=gospeak
DB_PASSWORD=<强密码>
POSTGRES_PASSWORD=<同一密码>
```

**注意**：切换数据库不会自动迁移数据，SQLite 中已有数据需手动导出导入。

## 端口

| 端口 | 协议 | 服务 | 是否开放公网 |
|------|------|------|-------------|
| 80 / 443 | TCP | Caddy 或自有反代 | 必须（无域名反代时仅 80） |
| 443 | UDP | Caddy（HTTP/3） | 可选 |
| 7882 | UDP | LiveKit 媒体（主通道） | 必须 |
| 7882 | TCP | LiveKit 媒体（UDP 不通时兜底） | 必须 |
| 3478 | UDP | TURN 中继 | 建议开放 |
| 8998 | TCP | 应用 | 仅自有反代 / 局域网直连需要，不直接暴露公网 |
| 5432 | TCP | PostgreSQL | 禁止开放 |

**7880 / 7881 均无需对公网开放。** 两个入口共用 `docker-compose.base.yml`：LiveKit 的 `7880` 只绑定宿主机回环 `127.0.0.1:7880`，供后端访问与宿主机调试；`7881` 不发布。浏览器经应用同源的 `/livekit` 访问信令，无需为 LiveKit 单独开端口。

防火墙示例（Ubuntu）：

```bash
ufw allow ssh
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 443/udp
ufw allow 7882/tcp
ufw allow 7882/udp
ufw allow 3478/udp
```

**媒体端口未开放是语音不通的最常见原因。** 页面可打开、可登录、可进房间但听不到声音，通常由此导致。云服务器除系统防火墙外还有安全组，两层均需放行。

## 从源码构建镜像

仅在需要改动代码或使用未发布版本时需要。构建上下文必须是**仓库根**且子模块已初始化：

```bash
git submodule update --init --recursive
docker build -f deploy/Dockerfile -t gospeak:local .
```

在 `deploy/.env` 中指定本地镜像并关闭自动拉取：

```ini
GOSPEAK_IMAGE=gospeak:local
GOSPEAK_PULL_POLICY=never
```

然后重新启动：

```bash
docker compose -f deploy/docker-compose.standard.yml up -d
```

`deploy/Dockerfile` 会先构建 Web 前端（`client/web`），再把 `dist` 放进 `server/server/internal/webui/dist` 一起编译进镜像；镜像内已内嵌前端，无需再挂静态目录。

## 服务器配置

| 人数 | CPU | 内存 | 说明 |
|------|-----|------|------|
| 10 人内 | 1 核 | 1G | 可运行 |
| 几十人 | 2 核 | 4G | 推荐起点 |
| 上百人 | 4 核+ | 8G+ | LiveKit 建议独立部署 |

资源消耗主要来自音频转发。带宽随人数增长——每个说话者约需 40-60 kbps 上行，收听者按人数累加。

## 备份

**SQLite**：`gospeak-db` 卷包含 `/app/db`（SQLite 文件 + 默认的内嵌 NATS KV 目录 `/app/db/nats`）：

```bash
docker run --rm -v gospeak_gospeak-db:/data -v $(pwd):/backup alpine \
  tar czf /backup/db-$(date +%F).tar.gz -C /data .
```

**PostgreSQL**：

```bash
docker compose -f deploy/docker-compose.standard.yml exec -T postgres \
  pg_dump -U gospeak gospeak | gzip > backup-$(date +%F).sql.gz
```

**内嵌 NATS JetStream**（JWT 签名密钥 / 登出黑名单 / refresh-token 重放保护）：

- **全档位部署**：独立卷 `gospeak_gospeak-nats`，挂载到 `/app/nats`。备份前先停应用：

```bash
docker compose -f deploy/docker-compose.standard.yml stop gospeak
docker run --rm -v gospeak_gospeak-nats:/data -v $(pwd):/backup alpine \
  tar czf /backup/nats-$(date +%F).tar.gz -C /data .
docker compose -f deploy/docker-compose.standard.yml start gospeak
```

- **精简版部署**：`NATS_STORE_DIR` 未改，KV 落在 `gospeak-db` 卷的 `/app/db/nats`，随 SQLite 卷一起备份即可。

> 务必在**应用停止**时整体拷贝。丢失该卷 / 目录会重新生成签名密钥，导致**全体用户被强制登出**，且已吊销 token 在过期前可能重新可用。

**上传文件**：`gospeak-uploads` 卷或对象存储桶；**日志**：`gospeak-logs` 卷（`/app/logs`）。

建议配置为定时任务。

## 升级

**使用预构建镜像（推荐）：**

```bash
git pull --recurse-submodules
git submodule update --init --recursive
docker compose -f deploy/docker-compose.standard.yml pull
docker compose -f deploy/docker-compose.standard.yml up -d
```

**修改了源码后本地重构建：**

```bash
git pull --recurse-submodules
git submodule update --init --recursive
docker build -f deploy/Dockerfile -t gospeak:local .
docker compose -f deploy/docker-compose.standard.yml up -d
```

数据库表结构自动迁移，无需手动执行 SQL。升级前先备份。

## 不使用 Docker

服务端二进制发布在 [`GOSpeak-Server` Releases](https://github.com/GOSpeak-org/GOSpeak-Server/releases)，资产名为 `gospeak-server-v<版本>-<target>`（10 个平台，见 [单二进制部署](/deploy/binary)）。

**注意当前发布链现状**：

- server 发布流水线**暂未把 Web 前端嵌入二进制**（`internal/webui/dist` 只有占位符），仅下载二进制会看到占位页 / 404。需要单独下载 Web 端产物 `gospeak-web-v<版本>-dist.tar.gz` 解压，并通过 `STATIC_DIR` 指向解压出的 `dist` 目录（或放到 `/app/static`、`./static`）
- `deploy/install-binary.sh` 目前查询根仓 `GOSpeak` 的 `gospeak-server-v*` Release，而二进制实际发布在 `GOSpeak-Server` 仓，脚本尚未接通（直接运行会报找不到发行版）；在脚本修复前请手动下载二进制 + Web dist 部署

**手动启动示例：**

```bash
# 二进制
chmod +x gospeak-server-v<VERSION>-linux-amd64

# 前端 dist
mkdir -p web && tar -xzf gospeak-web-v<VERSION>-dist.tar.gz -C web

STATIC_DIR=./web/dist ./gospeak-server-v<VERSION>-linux-amd64 server -e prod
```

配合 systemd 实现开机自启与崩溃重启。此方式下 LiveKit 需单独运行；本页方案不含内置 Caddy，HTTPS 需自备反代或配置 `TLS_CERT` / `TLS_KEY`。

详见 [单二进制部署](/deploy/binary)。

## 单容器部署

不使用 compose 时，可用 `docker run`（镜像内已内嵌前端，但**不含 LiveKit**）：

```bash
docker run -d \
  --name gospeak \
  --restart unless-stopped \
  -p 8998:8998 \
  --env-file deploy/.env \
  -v gospeak-db:/app/db \
  -v gospeak-logs:/app/logs \
  -v gospeak-uploads:/app/uploads \
  -v gospeak-nats:/app/nats \
  -e NATS_STORE_DIR=/app/nats \
  ghcr.io/gospeak-org/gospeak:1
```

`LIVEKIT_HOST` 须指向一个外部可用的 LiveKit 实例。`/app/nats` 承载 JetStream 状态，生产环境必须持久化，否则每次重建容器都会令全体登录态失效。

上面的 `:1` 是版本线标签，只指向主版本 1 的最新**正式版**；若想始终拿到最近一次发布（包括 `-rc` 预发布）则用 `:latest`，需要固定不复变的版本就写全 `:1.1.0`。

详见 [单容器部署](/deploy/docker)。

## 上公网前检查

- [ ] `JWT_KEY` 非默认值（≥32 字符）
- [ ] `LIVEKIT_KEY` / `LIVEKIT_SECRET` 非默认值（Key ≥8 字符、Secret ≥32 字符）
- [ ] `STORAGE_ENCRYPT_KEY` 已设置（64 位 hex）
- [ ] `METRICS_TOKEN` 已设置（生产必填）
- [ ] 管理员密码已修改（默认 `admin123`）
- [ ] 数据库密码已修改（PostgreSQL / MySQL 部署）
- [ ] HTTPS 已配置（有域名时 `GOSPEAK_DOMAIN` 已填且档位含 `edge`）
- [ ] 已有反代时档位**不含** `edge`
- [ ] 媒体端口已在防火墙与安全组放行（7882 tcp/udp、3478/udp）
- [ ] 已配置定时备份（数据库、NATS、上传目录）
- [ ] `CORS_ORIGIN` 设为实际域名，非 `*`
- [ ] 未把 7880 / 5432 等内部端口暴露到公网

## 下一步

- [Docker Compose 详解](/deploy/compose) — 各档位说明
- [反代与 HTTPS](/deploy/reverse-proxy) — 内置 Caddy 与已有反代
- [监控](/deploy/monitoring) — Prometheus + Grafana
- [故障排查](/deploy/troubleshooting) — 问题诊断