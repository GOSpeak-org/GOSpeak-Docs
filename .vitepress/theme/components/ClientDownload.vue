<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { withBase } from 'vitepress'

const REPO = 'GOSpeak-org/GOSpeak-Client'
const RELEASES_URL = `https://github.com/${REPO}/releases`
const DESKTOP_RELEASES_URL = `${RELEASES_URL}?q=gospeak-desktop-v`
const MOBILE_RELEASES_URL = `${RELEASES_URL}?q=gospeak-mobile-v`
// 一组件一 Release 后 /releases/latest 指向 server Release，里面没有客户端安装包。
// 拉列表后按 gospeak-desktop-v* / gospeak-mobile-v* 前缀分别筛选最新稳定版。
const RELEASES_API = `https://api.github.com/repos/${REPO}/releases?per_page=50`

interface AssetEntry {
  url: string
  size: number
}

interface AssetMap {
  darwinArm?: AssetEntry
  darwinIntel?: AssetEntry
  windows?: AssetEntry
  linuxDeb?: AssetEntry
  linuxTar?: AssetEntry
  linuxArmDeb?: AssetEntry
  linuxArmTar?: AssetEntry
}

const tag = ref('')
const publishedAt = ref('')
const assets = ref<AssetMap | null>(null)
const failed = ref(false)

const mobileApk = ref<AssetEntry | null>(null)
const mobileTag = ref('')

const isMac = ref(false)
const isWindows = ref(false)
const isLinux = ref(false)
const isAndroid = ref(false)
const macArch = ref<'arm' | 'x86' | null>(null)

function detectPlatform() {
  const ua = navigator.userAgent
  const platform = navigator.platform ?? ''
  isMac.value = /Mac|iPhone|iPad/i.test(ua) || /Mac/i.test(platform)
  isWindows.value = /Win/i.test(ua) || /Win/i.test(platform)
  isAndroid.value = /Android/i.test(ua)
  isLinux.value = !isMac.value && !isWindows.value && !isAndroid.value && /Linux|X11/i.test(ua)
  const uad = (navigator as { userAgentData?: { getHighEntropyValues?: (hints: string[]) => Promise<{ architecture?: string }> } }).userAgentData
  if (!isMac.value || !uad?.getHighEntropyValues) return
  uad.getHighEntropyValues(['architecture'])
    .then(({ architecture }) => {
      if (architecture) macArch.value = /arm|aarch/i.test(architecture) ? 'arm' : 'x86'
    })
    .catch(() => {})
}

function formatSize(size?: number) {
  if (!size) return ''
  const mb = size / 1024 / 1024
  if (mb >= 1) return `${mb.toFixed(1)} MB`
  return `${Math.round(size / 1024)} KB`
}

function button(label: string, ext: string, entry?: AssetEntry, fallback = DESKTOP_RELEASES_URL) {
  return {
    label,
    ext,
    href: entry?.url ?? fallback,
    size: formatSize(entry?.size),
    available: Boolean(entry),
  }
}

const rows = computed(() => {
  const a = assets.value
  return [
    {
      os: 'macOS',
      subtitle: isMac.value && macArch.value === 'x86' ? 'Intel 芯片推荐' : 'Apple Silicon 或 Intel',
      recommended: isMac.value,
      buttons: [
        button('Apple Silicon', '.dmg', a?.darwinArm),
        button('Intel 芯片', '.dmg', a?.darwinIntel),
      ],
    },
    {
      os: 'Windows',
      subtitle: 'x64 安装包',
      recommended: isWindows.value,
      buttons: [button('安装包', '.exe', a?.windows)],
    },
    {
      os: 'Linux',
      subtitle: 'x64 / ARM64 · deb 或便携包',
      recommended: isLinux.value,
      buttons: [
        button('x64 · deb', '.deb', a?.linuxDeb),
        button('x64 · 便携包', '.tar.gz', a?.linuxTar),
        button('ARM64 · deb', '.deb', a?.linuxArmDeb),
        button('ARM64 · 便携包', '.tar.gz', a?.linuxArmTar),
      ],
    },
    {
      os: 'Android',
      subtitle: mobileTag.value ? `最新构建 ${mobileTag.value} · Android 7.0+` : 'Android 7.0+ · 官方 APK',
      recommended: isAndroid.value,
      buttons: [button('下载 APK', '.apk', mobileApk.value ?? undefined, MOBILE_RELEASES_URL)],
    },
  ]
})

const dateText = computed(() => {
  if (!publishedAt.value) return ''
  return new Date(publishedAt.value).toLocaleDateString('zh-CN')
})

const guideUrl = withBase('/guide/desktop')
const mobileGuideUrl = withBase('/guide/mobile')

function collectDesktopAssets(release: { assets?: { name?: string; browser_download_url?: string; size?: number }[] }): AssetMap | null {
  const map: AssetMap = {}
  for (const asset of release.assets ?? []) {
    const name = asset.name ?? ''
    if (!name.startsWith('gospeak-desktop-')) continue
    if (!asset.browser_download_url) continue
    const entry = { url: asset.browser_download_url, size: asset.size ?? 0 }
    if (name.includes('darwin-arm64')) map.darwinArm = entry
    else if (name.includes('darwin-amd64')) map.darwinIntel = entry
    else if (name.includes('windows-amd64')) map.windows = entry
    else if (name.includes('linux-amd64.deb')) map.linuxDeb = entry
    else if (name.includes('linux-amd64.tar.gz')) map.linuxTar = entry
    else if (name.includes('linux-arm64.deb')) map.linuxArmDeb = entry
    else if (name.includes('linux-arm64.tar.gz')) map.linuxArmTar = entry
  }
  return map.darwinArm || map.darwinIntel || map.windows || map.linuxDeb || map.linuxTar || map.linuxArmDeb || map.linuxArmTar
    ? map
    : null
}

function pickMobileRelease(releases: ReleaseSummary[]): ReleaseSummary | null {
  let best: ReleaseSummary | null = null
  let bestVer = ''
  for (const r of releases) {
    if (r.draft || r.prerelease) continue
    const name = r.tag_name ?? ''
    if (!name.startsWith('gospeak-mobile-v')) continue
    const ver = name.slice('gospeak-mobile-v'.length)
    if (!best || compareVer(ver, bestVer) > 0) {
      best = r
      bestVer = ver
    }
  }
  return best
}

// 优先正式包（不含 debug），没有时回退该 Release 里的任意 APK（当前发布条目可能是 -debug.apk）。
function pickAndroidApk(release: ReleaseSummary): AssetEntry | null {
  const apks = (release.assets ?? []).filter((a) => a.name?.endsWith('.apk') && a.browser_download_url)
  const stable = apks.find((a) => !a.name?.includes('debug'))
  const chosen = stable ?? apks[0]
  return chosen ? { url: chosen.browser_download_url!, size: chosen.size ?? 0 } : null
}


interface ReleaseSummary {
  tag_name?: string
  published_at?: string
  prerelease?: boolean
  draft?: boolean
  assets?: { name?: string; browser_download_url?: string; size?: number }[]
}

// pickDesktopRelease 从 Release 列表里挑最新的稳定 desktop 发布。
function pickDesktopRelease(releases: ReleaseSummary[]): ReleaseSummary | null {
  let best: ReleaseSummary | null = null
  let bestVer = ''
  for (const r of releases) {
    if (r.draft || r.prerelease) continue
    const name = r.tag_name ?? ''
    if (!name.startsWith('gospeak-desktop-v')) continue
    const ver = name.slice('gospeak-desktop-v'.length)
    if (!best || compareVer(ver, bestVer) > 0) {
      best = r
      bestVer = ver
    }
  }
  return best
}

// compareVer 简化版 SemVer 比较（只处理 x.y.z 与 -pre 后缀）。
function compareVer(a: string, b: string): number {
  const pa = a.split('-')[0].split('.').map(Number)
  const pb = b.split('-')[0].split('.').map(Number)
  for (let i = 0; i < 3; i += 1) {
    const x = pa[i] ?? 0
    const y = pb[i] ?? 0
    if (x !== y) return x > y ? 1 : -1
  }
  const apre = a.includes('-')
  const bpre = b.includes('-')
  if (apre !== bpre) return apre ? -1 : 1
  return 0
}
async function fetchLatestRelease() {
  const controller = new AbortController()
  const timer = setTimeout(() => controller.abort(), 8000)
  try {
    const res = await fetch(RELEASES_API, {
      headers: { Accept: 'application/vnd.github+json' },
      signal: controller.signal,
    })
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    const list = (await res.json()) as ReleaseSummary[]
    const release = pickDesktopRelease(list)
    if (!release) {
      failed.value = true
      return
    }
    const map = collectDesktopAssets(release)
    if (!map) {
      failed.value = true
      return
    }
    tag.value = release.tag_name ?? ''
    publishedAt.value = release.published_at ?? ''
    assets.value = map

    const mobile = pickMobileRelease(list)
    if (mobile) {
      mobileTag.value = mobile.tag_name ?? ''
      mobileApk.value = pickAndroidApk(mobile)
    }
  } catch {
    failed.value = true
  } finally {
    clearTimeout(timer)
  }
}

onMounted(() => {
  detectPlatform()
  fetchLatestRelease()
})
</script>

<template>
  <section id="download" class="client-download">
    <div class="head">
      <h2 class="title">下载客户端</h2>
      <p class="release" :class="{ failed }">
        <template v-if="failed">
          未能获取最新版本，请<a :href="DESKTOP_RELEASES_URL" target="_blank" rel="noreferrer">前往 Releases 页面</a>下载。
        </template>
        <template v-else-if="!assets">正在获取最新版本…</template>
        <template v-else>
          最新版本
          <a class="tag" :href="DESKTOP_RELEASES_URL" target="_blank" rel="noreferrer">{{ tag }}</a>
          <template v-if="dateText"> · 发布于 {{ dateText }}</template>
        </template>
      </p>
    </div>

    <div class="grid">
      <article
        v-for="row in rows"
        :key="row.os"
        class="card"
        :class="{ recommended: row.recommended }"
      >
        <header class="card-head">
          <h3 class="os">{{ row.os }}</h3>
          <span v-if="row.recommended" class="badge">当前系统</span>
        </header>
        <p class="subtitle">{{ row.subtitle }}</p>
        <div class="actions">
          <a
            v-for="btn in row.buttons"
            :key="btn.label"
            class="dl"
            :class="{ pending: !btn.available }"
            :href="btn.href"
            target="_blank"
            rel="noreferrer"
          >
            <span class="label">{{ btn.label }}</span>
            <span class="meta">{{ btn.ext }}<template v-if="btn.size"> · {{ btn.size }}</template></span>
          </a>
        </div>
      </article>
    </div>

    <ul class="notes">
      <li>
        安装包未签名：macOS 首次打开需在「系统设置 → 隐私与安全性」中点击「仍要打开」，提示已损坏时执行
        <code>xattr -cr /Applications/GOSpeak.app</code>；Windows 选择「更多信息 → 仍要运行」。
      </li>
      <li>
        首次启动需填写服务器地址，见<a :href="guideUrl">桌面客户端指南</a>与<a :href="mobileGuideUrl">移动客户端指南</a>；纯浏览器访问无需下载。
      </li>
      <li>
        Android 安装包需在系统中允许安装未知来源应用；若某条 Release 仅有 <code>-debug.apk</code>，则为未正式签名的测试包。iOS 暂无发布包。
      </li>
      <li>
        查找历史版本：<a :href="RELEASES_URL" target="_blank" rel="noreferrer">全部 Releases →</a>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.client-download {
  margin: 56px 0 24px;
}

.title {
  margin: 0 0 8px;
  font-size: 26px;
  font-weight: 600;
  line-height: 1.3;
}

.release {
  margin: 0;
  font-size: 14px;
  color: var(--vp-c-text-2);
}

.release .tag {
  font-weight: 600;
  color: var(--vp-c-brand-1);
}

.release.failed {
  color: var(--vp-c-text-1);
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 16px;
  margin-top: 24px;
}

.card {
  display: flex;
  flex-direction: column;
  padding: 18px 20px;
  background: linear-gradient(180deg, var(--vp-c-bg-soft), var(--vp-c-bg));
  border: 1px solid var(--vp-c-divider);
  border-radius: 14px;
  transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 36px -14px rgba(0, 0, 0, 0.2);
}

.dark .card:hover {
  box-shadow: 0 14px 36px -14px rgba(0, 0, 0, 0.55);
}

.card.recommended {
  border-color: var(--vp-c-brand-1);
}

.card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.os {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 2px 10px;
  font-size: 12px;
  color: var(--vp-c-brand-1);
  background: var(--vp-c-brand-soft);
  border-radius: 999px;
}

.badge::before {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: currentColor;
}

.subtitle {
  margin: 4px 0 14px;
  font-size: 13px;
  color: var(--vp-c-text-2);
}

.actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.dl {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  padding: 9px 14px;
  font-size: 14px;
  font-weight: 500;
  color: var(--vp-button-brand-text);
  background-color: var(--vp-button-brand-bg);
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.16), rgba(255, 255, 255, 0) 55%);
  border-radius: 10px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.12), inset 0 1px 0 rgba(255, 255, 255, 0.12);
  transition: transform 0.2s ease, box-shadow 0.2s ease, background-color 0.25s ease, color 0.25s ease;
}

.dl:hover {
  color: var(--vp-button-brand-hover-text);
  background-color: var(--vp-button-brand-hover-bg);
  transform: translateY(-1px);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.2);
}

.dl.pending {
  color: var(--vp-c-text-1);
  background-color: var(--vp-c-bg-3);
  background-image: none;
  box-shadow: none;
}

.meta {
  font-size: 12px;
  font-weight: 400;
  opacity: 0.85;
}

.notes {
  margin: 24px 0 0;
  padding-left: 20px;
  font-size: 13px;
  line-height: 1.8;
  color: var(--vp-c-text-2);
}

.notes code {
  font-size: 12px;
}
</style>
