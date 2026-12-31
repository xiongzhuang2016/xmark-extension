# Privacy Policy / 隐私政策 — XMark

**Last Updated / 最后更新日期:** 2026-12-30

---

## English

### 1. Local-First Data Storage
**XMark - X Bookmark Manager & Video Downloader** is a 100% local-first Chrome extension. All bookmarks, folders, custom tags, personal notes, video download preferences (including the default-enabled "Always ask where to save each file" option), and local download history created or managed using XMark are stored **exclusively inside your browser's local storage (`chrome.storage.local`)** on your own device.

### 2. Zero Data Collection or Third-Party Sharing
- XMark **does NOT collect, transmit, sell, or share** any personal data, browsing history, credentials, bookmark contents, or download history to the developer or any third-party server.
- XMark contains **no analytics, no telemetry, no advertising trackers, and no remotely hosted executable code**.
- XMark does **NOT** use any third-party video parsing or relay servers; all video downloads are handled directly by your browser from the official X (Twitter) CDN.
- XMark does **NOT** request the `cookies` permission and never accesses your cookies.

### 3. Read-Only Access to X (Twitter)
- XMark only interacts with official X (Twitter) domains (`x.com`, `twitter.com`, `mobile.twitter.com`, `pro.x.com`, `lite.x.com`, `api.x.com`, `api.twitter.com`) using your existing signed-in browser session to **read** your own bookmarks when you initiate a sync or click the native Bookmark button.
- XMark operates strictly in **read-only mode**: it never posts tweets, likes, follows, unfollows, or deletes content on your X account.

### 4. Chrome Permissions & Host Access Compliance
XMark requests the following permissions in `manifest.json`, each with a clear and minimal purpose:

#### 4.1 `downloads`
- Used **only** when you actively trigger a video/GIF download or bookmark export.
- Invokes the browser's native download capability to save files directly to your local directory.
- The **"Always ask where to save each file"** option is **enabled by default**, and you can customize the file naming template.

#### 4.2 `declarativeNetRequestWithHostAccess`
- Used **only** for extension-background (`tabIds: [-1]`) requests to X's official Syndication endpoint (`cdn.syndication.twimg.com`) when resolving a user-initiated video download.
- Applies a **session-level rule** that strips the extension's `Origin` and `Referer` headers on those background requests so the official Syndication endpoint returns JSON metadata instead of HTTP 403 errors.
- Because the rule is strictly scoped to `tabIds: [-1]` and `cdn.syndication.twimg.com`, XMark **never intercepts, modifies, or logs** any regular web browsing traffic in your browser tabs.

#### 4.3 `storage` / `unlimitedStorage`
- Used to store your bookmarks, folders, tags, notes, preferences, and download history **locally** in `chrome.storage.local`.
- `unlimitedStorage` ensures your local library can grow without quota limitations.

#### 4.4 `tabs` / `scripting`
- Used to read the active tab's URL and inject content scripts **only** on official X (Twitter) domains to render the bookmark sync widget and video download controls.
- No cross-origin injection or remote code execution.

#### 4.5 Host Access (Official Domains Only)
- `https://x.com/*`, `https://mobile.x.com/*`, `https://m.x.com/*`, `https://twitter.com/*`, `https://mobile.twitter.com/*`, `https://pro.x.com/*`, `https://lite.x.com/*`, `https://api.x.com/*`, `https://api.twitter.com/*`, `https://*.twimg.com/*`, `https://cdn.syndication.twimg.com/*`
- These are used **exclusively** for read-only bookmark access and local video parsing/downloading from X's official CDN.

### 5. Data Export & Deletion
- You have full control over your data at all times. You can export your library to Markdown, CSV, or JSON locally, delete individual items in the Dashboard, clear your download history, or clear all data permanently by uninstalling the extension or clearing browser extension storage.

### 6. Contact
If you have any questions about this Privacy Policy, please open an issue on the extension's GitHub repository or contact the developer via the Chrome Web Store support tab.

---

## 中文

### 1. 本地优先存储
**XMark - X 书签管理与视频下载助手** 是一款 100% 本地优先的 Chrome 扩展。你通过 XMark 创建或管理的所有书签、文件夹、自定义标签、个人批注、视频下载偏好设置（含默认开启的「每次询问保存位置」选项）及本地下载历史，均**仅保存在你本机浏览器的本地存储空间（`chrome.storage.local`）** 中。

### 2. 零数据收集与零第三方共享
- XMark **不会**向开发者或任何第三方服务器收集、上传、出售或共享任何个人身份信息、浏览记录、账号凭证、书签内容或下载历史。
- XMark **不包含**任何统计埋点、遥测脚本、广告追踪器或远程加载的可执行代码。
- XMark **不使用**任何第三方视频解析或中转服务器；所有视频下载均由你的浏览器直接从 X（Twitter）官方 CDN 完成。
- XMark **不申请** `cookies` 权限，绝不访问你的 Cookie。

### 3. 对 X (Twitter) 的只读访问
- XMark 仅在你主动触发同步或点击 X 原生「书签」按钮时，复用你浏览器中已登录的会话，在官方 X（Twitter）域名（`x.com`、`twitter.com`、`mobile.twitter.com`、`pro.x.com`、`lite.x.com`、`api.x.com`、`api.twitter.com`）上**只读**获取你自己的书签数据。
- XMark 严格遵循**只读原则**：绝不会代表你发帖、点赞、关注、取关或删除你 X 账号上的任何内容。

### 4. Chrome 权限与域名访问合规说明
XMark 在 `manifest.json` 中申请以下权限，每项均有明确且最小化的用途：

#### 4.1 `downloads`（下载）
- **仅**在你主动触发视频/GIF 下载或书签导出时使用。
- 调用浏览器原生下载能力，将文件直接保存到你本地目录。
- **默认开启**「每次询问保存位置」，并支持自定义文件命名模板。

#### 4.2 `declarativeNetRequestWithHostAccess`（声明式网络请求）
- **仅**在扩展后台（`tabIds: [-1]`）向 X 官方 Syndication 接口（`cdn.syndication.twimg.com`）发起由用户主动触发的视频解析请求时使用。
- 通过**会话级规则**移除扩展后台请求携带的 `Origin` 和 `Referer` 请求头，使官方 Syndication 接口正常返回 JSON 元数据而不返回 HTTP 403 错误。
- 由于规则严格限定在 `tabIds: [-1]` 与 `cdn.syndication.twimg.com`，XMark **绝不**拦截、篡改或记录你浏览器标签页中的任何常规网页浏览流量。

#### 4.3 `storage` / `unlimitedStorage`（本地存储）
- 用于将你的书签、文件夹、标签、笔记、偏好设置及下载历史**本地**保存在 `chrome.storage.local` 中。
- `unlimitedStorage` 确保你的本地书签库可无配额限制地增长。

#### 4.4 `tabs` / `scripting`（标签页与脚本注入）
- 用于读取当前标签页 URL，并**仅**在官方 X（Twitter）域名上注入内容脚本，以渲染书签同步组件和视频下载控件。
- 不进行跨域注入或远程代码执行。

#### 4.5 域名访问（仅限官方域名）
- `https://x.com/*`、`https://mobile.x.com/*`、`https://m.x.com/*`、`https://twitter.com/*`、`https://mobile.twitter.com/*`、`https://pro.x.com/*`、`https://lite.x.com/*`、`https://api.x.com/*`、`https://api.twitter.com/*`、`https://*.twimg.com/*`、`https://cdn.syndication.twimg.com/*`
- 这些域名**仅**用于书签只读访问及从 X 官方 CDN 本地解析/下载视频。

### 5. 数据导出与删除
- 你对自己的数据拥有完全控制权：可随时在管理台将书签导出为 Markdown、CSV 或 JSON 本地文件，也可随时删除单条/批量书签、清空下载历史，或通过卸载扩展永久清除全部本地数据。

### 6. 联系方式
如对本隐私政策有任何疑问，请通过扩展的 GitHub 仓库 Issue 或 Chrome 应用商店支持页面联系开发者。
