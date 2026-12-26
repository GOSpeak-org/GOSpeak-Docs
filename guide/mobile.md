# 移动客户端

移动客户端基于 Capacitor 8 原生壳，与 Web 端共用同一套前端代码（`GOSPEAK_TARGET=mobile` 构建产物），补充原生音频会话、锁屏媒体控制、系统推送、深链接与本地反代。当前仓库同时包含 Android 与 iOS 原生工程，**正式发布只提供 Android APK，iOS 尚无 CI 发布链**。

## 下载安装

打开 [Releases](https://github.com/GOSpeak-org/GOSpeak-Client/releases) 页面，找到 `gospeak-mobile-v<版本>` 条目：

| 平台 | 文件 | 说明 |
|------|------|------|
| Android | `gospeak-mobile-v<VERSION>.apk` | 正式签名包，最低 Android 7.0（API 24） |
| iOS | 暂无发布包 | 原生工程在 `client/mobile/ios`，需自行用 Xcode 构建 |

若某条 Release 只提供 `gospeak-mobile-v<VERSION>-debug.apk`，那是调试包，未使用正式发布密钥签名，仅用于测试。

Android 安装步骤：

1. 下载 APK 到手机
2. 在系统设置中允许当前文件管理器 / 浏览器安装未知来源应用
3. 点击 APK 安装并打开

## 首次启动配置服务器地址

移动端不预置默认服务器，首次打开登录页时在「服务器地址」输入框填写部署地址：

```
https://voice.example.com
```

保存后原生层会切换反代目标并重载页面，之后所有请求发往该服务器。

> **正式包只应填写 HTTPS 地址。** Android release 变体不放行明文 HTTP；只有 debug 包允许连接局域网 `http://<开发机IP>:3000` 做热重载。自签名证书需先安装并信任。

### 本地反代机制

与桌面端一致，移动端在本机 `127.0.0.1` 的 `47900–47919` 端口范围内选择一个可用端口启动本地反代：

```
移动 WebView ──► 127.0.0.1:479xx（原生本地反代）
                      ├─ 内嵌前端页面
                      ├─ /api/v1   ──► 所配置的服务器
                      ├─ /ws       ──► 所配置的服务器
                      ├─ /uploads  ──► 所配置的服务器
                      ├─ /livekit  ──► 所配置的服务器
                      └─ /wsworker ──► 仅允许服务器下发的可信地址
```

- 页面与接口同源，HttpOnly Cookie 登录态与浏览器一致
- 服务器地址由原生 `ServerConfig` 插件持久化；更换地址后清除旧登录态并重载
- 地址校验、Cookie 重写、代理路径白名单与 worker 可信来源与桌面端共用 `client/proxyrules`（纯 Go，无平台依赖）

## 原生能力

| 能力 | 说明 |
|------|------|
| 后台音频 | 声明后台音频模式（iOS `UIBackgroundModes: audio`、Android 前台服务），息屏或切到其他应用后可继续语音通话 |
| 音频路由 | 支持在听筒 / 扬声器 / 蓝牙 / 有线耳机之间切换与查看当前路由 |
| 锁屏媒体控制 | 在锁屏 / 通知中心显示当前房间，可执行静音、挂断等媒体操作 |
| 推送与通知 | 可请求系统通知权限、获取 APNs / FCM 设备令牌并通过 `POST /user/push-token` 上报；支持点击通知后的路由处理与本地通知。服务端当前只保存令牌，未内置推送发送任务 |
| 深链接 | 支持 `gospeak://invite/d/<邀请码>` 与 HTTPS 邀请链接直接打开邀请落地页 |
| 返回键 | Android 物理返回键与页面导航栈联动 |
| 键盘与安全区 | 处理软键盘顶起输入框、刘海屏安全区内缩与深色主题键盘留白 |

## 与浏览器 / 桌面端的差异

- 移动端没有「桌面端」设置标签：不包含托盘、游戏浮窗、全局快捷键
- 界面按窄屏适配：底栏与抽屉式导航、单栏房间 / 消息视图
- 首次登录需先填写服务器地址；桌面端与移动端的服务器地址各自独立保存
- 移动端不提供 `pnpm dev` 浏览器式热更新，真机调试需用局域网地址加载 Vite

## 从源码构建

### 环境要求

- Node 24+、pnpm 10.11+
- Go 1.26+（用于构建共享的 `proxyrules` 原生绑定），Android 构建需 JDK 21
- Android SDK：platform 36、build-tools 36.0.0、NDK 27.2.12479018
- iOS 构建需 macOS + Xcode（当前无 CI）

以下命令在 `client/` 目录执行。

### 开发模式

```bash
# 1. 安装依赖
pnpm install

# 2. 终端 1：启动移动目标 Vite（监听 0.0.0.0:3000）
pnpm --filter @gospeak/web dev:mobile:android

# 3. 终端 2：真机热重载（手机与开发机同一局域网，替换为开发机 IP）
GOSPEAK_MOBILE_DEV_URL=http://192.168.1.10:3000 pnpm --filter @gospeak/mobile run:android
```

`GOSPEAK_MOBILE_DEV_URL` 仅影响 WebView 加载地址；dev 模式仍建议在登录页填写开发机后端地址，或使用同一台开发机上的反向代理。

### 构建与同步

```bash
pnpm --filter @gospeak/mobile sync          # 构建 android + ios 前端、绑定 proxyrules、cap sync 两端
pnpm --filter @gospeak/mobile sync:android  # 只同步 Android
pnpm --filter @gospeak/mobile sync:ios      # 只同步 iOS
pnpm --filter @gospeak/mobile run:android   # sync:android 后用 Gradle 安装运行
pnpm --filter @gospeak/mobile run:ios       # sync:ios 后用 Xcode 安装运行
pnpm --filter @gospeak/mobile open:android  # 在 Android Studio 中打开
pnpm --filter @gospeak/mobile open:ios      # 在 Xcode 中打开
```

`sync` 已把 `proxyrules` 绑定串入链路，会先执行 `node scripts/mobile-bind-proxyrules.mjs` 产出 Android AAR / iOS XCFramework（`gomobile bind` 缺少 Xcode / Android SDK 时会降级并打印提示；`gobind` 部分仍会校验导出函数是否完整）。

> 修改 `web/` 代码后必须重新执行对应平台的 `build:mobile:android` / `build:mobile:ios` + `cap sync`，否则真机看到的仍是旧包。移动端前端产物在 `web/dist-mobile-android` 与 `web/dist-mobile-ios`，与 Web 的 `dist` 分开。

### 发布 Android 包

正式 APK 由 `assembleRelease` 产出，资产名为 `gospeak-mobile-v<version>.apk`，必须使用发布密钥签名。Gradle 读取以下 4 个环境变量，缺任一直接失败，不会回退 debug 签名：

| 环境变量 | 说明 |
|----------|------|
| `ANDROID_KEYSTORE_PATH` | keystore 路径（CI 从 secret `ANDROID_KEYSTORE_BASE64` 解码到 runner 临时目录） |
| `ANDROID_KEYSTORE_PASSWORD` | keystore 密码 |
| `ANDROID_KEY_ALIAS` | 密钥别名 |
| `ANDROID_KEY_PASSWORD` | 密钥密码 |

根仓 GitHub Actions 需要配置 4 个 secrets：`ANDROID_KEYSTORE_BASE64`、`ANDROID_KEYSTORE_PASSWORD`、`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`。跨仓 reusable workflow 只能用调用方根仓的 secrets，配在 `GOSpeak-Client` 仓无效。

本地打 release 包：

```bash
cd mobile/android
ANDROID_KEYSTORE_PATH=/path/to/release.keystore \
ANDROID_KEYSTORE_PASSWORD=... \
ANDROID_KEY_ALIAS=... \
ANDROID_KEY_PASSWORD=... \
./gradlew assembleRelease
```

产物位于 `mobile/android/app/build/outputs/apk/release/`。keystore 与明文密码禁止入库。

### 发布链现状

- **Android**：由 `client/.github/workflows/release.yml` 的 `mobile` job 在 `ubuntu-latest` 构建；唯一触发是根仓 `version-bump.yml` 跨仓 `workflow_call`（tag + `source_sha`）。版本真源为根仓 `.github/versions/mobile.yaml`
- **iOS**：无 CI，修改 `mobile/ios/` 不会被流水线拦截；发布前需人工用 Xcode 构建并完成真机验证

## 常见问题

**安装后打不开或白屏**
先确认下载的是否为 release 签名包，并检查服务器地址是否为受信任的 HTTPS。debug 包连接局域网 HTTP 时确保手机与开发机在同一网段、防火墙未拦截 3000 端口。

**锁屏或切后台后语音断掉**
检查系统电池优化 / 后台限制是否将 GOSpeak 限制；Android 需允许后台运行并保持前台服务通知；iOS 需确认未开启低电量模式下对后台音频的限制。同时检查是否连接了蓝牙耳机导致音频路由被切换。

**收不到推送通知**
Android 13+ 需在系统设置中授予通知权限；首次启动或进入推送注册流程时会请求权限。当前服务端只负责保存 `/user/push-token` 上报的设备令牌，尚未内置 APNs / FCM 发送链，系统级推送投递需接入自有推送网关；应用内消息与房间提醒仍通过 WebSocket 实时到达并触发本地通知。

**键盘挡住输入框**
确认已安装 `@capacitor/keyboard`（仓库依赖已包含）并在 iOS 上命中 `Keyboard.resize: native`；若自行修改了原生工程配置，需要恢复该插件配置。

**想重新填写服务器地址**
清除应用数据（Android：系统设置 → 应用 → GOSpeak → 存储 → 清除数据）后重新打开，或在登录页的服务器地址入口更换。

## 下一步

- [界面导览](/guide/tour) — 界面各区域说明
- [桌面客户端](/guide/desktop) — 桌面端能力与本地代理
- [配置项](/guide/configuration) — 服务端配置