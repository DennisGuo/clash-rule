# Clash Verge ChatGPT / Gemini / Meta 分流规则

> 通过 **Clash Verge Rev 的「全局扩展脚本」** 注入 ChatGPT / Gemini / Meta 规则集，一次配置，对所有订阅生效。
> 订阅更新不会覆盖规则；规则集由 Mihomo 内核每天自动拉取更新。

- 规则集文件：[`chatgpt.yaml`](./chatgpt.yaml)、[`gemini.yaml`](./gemini.yaml)、[`meta.yaml`](./meta.yaml)
- 规则行为：`classical`（Mihomo / Clash Meta rule-provider）
- 维护日期：**2026-12-11**

---

## 目录

- [特性](#特性)
- [文件说明](#文件说明)
- [为什么不再直接用 prepend-rule-providers](#为什么不再直接用-prepend-rule-providers)
- [快速开始](#快速开始)
- [全局扩展脚本（完整代码）](#全局扩展脚本完整代码)
- [自定义脚本](#自定义脚本)
- [规则覆盖范围](#规则覆盖范围)
- [验证是否生效](#验证是否生效)
- [常见问题与排查](#常见问题与排查)
- [规则更新与维护](#规则更新与维护)
- [附录 A：旧版 prepend-rule-providers 写法](#附录-a旧版-prepend-rule-providers-写法)
- [附录 B：ChatGPT 语音 UDP 3478 的 IP 兜底](#附录-bchatgpt-语音-udp-3478-的-ip-兜底)
- [数据来源](#数据来源)

---

## 特性

- **按 2026-11 最新请求情况维护**
  - ChatGPT：网页、API、Sora、Codex、ChatGPT Voice、ChatGPT Atlas、ChatGPT macOS / Windows / Android 客户端，以及登录、人机验证、支付、CDN、WebSocket 实时通道。
  - Gemini：Gemini 网页 / App、Gemini Live、AI Studio、Gemini API、NotebookLM、Jules、Flow（Veo）、Opal、Google Antigravity、Stitch、Gemini Code Assist / Gemini CLI、Workspace 侧边栏、DeepMind、Colab。
  - Meta：Meta Model API（`api.meta.ai`）、Muse Code 的安装 / 更新 / 登录 / 订阅。
  - Google 全量：搜索（含全部国家 / 地区域名）、YouTube、Gmail / Workspace、Drive、地图、Play、Android、Chrome、Google Cloud / Firebase、开发者工具等，与 Gemini 同组、同一出口。
- **等价于旧版的 `prepend-rule-providers` + `prepend-rules`**
  - 脚本会自动注入 `rule-providers`，并把三条 `RULE-SET` 规则放到规则列表最前面。
- **自动选择策略组**
  - 优先使用订阅里已有的 `ChatGPT` / `OpenAI` / `Gemini` / `谷歌服务` / `AI` 等策略组，找不到时回退到第一个 `select` 组。
- **只对指定订阅生效**
  - 可在脚本里填写订阅名称白名单。
- **规则集自动更新**
  - 默认每 24 小时更新一次；也可以手动刷新。
- **通用**
  - 规则集是标准 Mihomo YAML，也可以被其他 Mihomo 客户端直接引用。

---

## 文件说明

| 文件 | 行为 `behavior` | 覆盖内容 |
| --- | --- | --- |
| [`chatgpt.yaml`](./chatgpt.yaml) | `classical` | ChatGPT / OpenAI 网页与 API、Sora、Codex、ChatGPT Voice、ChatGPT Atlas、桌面客户端进程、登录验证（Cloudflare / Arkose / WorkOS）、支付（Stripe）、CDN（Azure / Cloudflare / Imgix） |
| [`gemini.yaml`](./gemini.yaml) | `classical` | Gemini 网页 / App、Gemini Live、AI Studio、Gemini API、NotebookLM、Jules、Flow、Opal、Antigravity、Stitch、Code Assist / Gemini CLI、Workspace 侧边栏、DeepMind、Colab；以及 Google 全量服务（搜索、YouTube、Gmail / Workspace、Drive、地图、Play、Android、Chrome、Google Cloud / Firebase 等） |
| [`meta.yaml`](./meta.yaml) | `classical` | Meta Model API（`api.meta.ai`）、Muse Code 的安装脚本 / 文档 / 后台（`dev.meta.ai`）、登录（`auth.meta.com`）、订阅（`accountscenter.meta.com`）、安装包下载（`lookaside.facebook.com`）；另含 Instagram（`instagram.com`）。不包含 Facebook、WhatsApp 等 Meta 其他服务 |

> ⚠️ **必须使用 `behavior: classical`**
>
> `chatgpt.yaml` 含 `PROCESS-NAME`、`DOMAIN-REGEX` 等混合规则；`gemini.yaml` 也用 `DOMAIN-REGEX` 收编 YouTube / Blogspot 的国家域名；`meta.yaml` 虽然只有域名规则，但写的是 `DOMAIN-SUFFIX,...` 完整格式，同样不能用 `behavior: domain`。
> `behavior: domain` 的规则集内容必须是「裸域名」，不能写 `DOMAIN-SUFFIX,...` 这种完整规则；写错会导致整个规则集加载失败。

---

## 为什么不再直接用 prepend-rule-providers

Clash Verge Rev 从 **v1.7** 开始重构了 Merge / Script：

- 「Merge 配置」改名为「扩展配置」，分全局 / 订阅两级；
- 「Script 配置」改名为「扩展脚本」，同样分全局 / 订阅两级；
- **扩展配置删除了 `prepend` / `append` 能力**，`prepend-rules` 被移到订阅右键菜单的「编辑规则 → prepend」；
- 想在全局同时注入 `rule-providers` 和前置规则，官方推荐的做法是 **全局扩展脚本**。

官方说明：[扩展配置与脚本](https://www.clashverge.dev/guide/extend.html)、[自定义脚本](https://www.clashverge.dev/guide/script.html)。

所以：

| 版本 | 推荐做法 |
| --- | --- |
| ≤ v1.6.x | 「全局扩展配置」里写 `prepend-rule-providers` + `prepend-rules`（见[附录 A](#附录-a旧版-prepend-rule-providers-写法)） |
| **v1.7+ / 2.x（推荐）** | **全局扩展脚本**（本文正文），脚本内完成 provider 注入 + 规则前置 |

脚本做的事情，本质上就是：

```js
// 等价于 prepend-rule-providers
config["rule-providers"] = { ...config["rule-providers"], ChatGPT: {...}, Gemini: {...}, Meta: {...} };

// 等价于 prepend-rules
config.rules = [
  "RULE-SET,ChatGPT,ChatGPT",
  "RULE-SET,Gemini,Gemini",
  "RULE-SET,Meta,Meta",
  ...config.rules,
];
```

---

## 快速开始

### 0. 准备工作

- Clash Verge Rev **v1.7 或更高版本**（建议使用最新 2.x），内核为 Mihomo。
- 订阅里至少有一个可用的策略组（`select` / `url-test` 等）。
- 设备能访问规则集 URL。
  - 默认使用 `raw.githubusercontent.com`；国内不稳定时，把脚本里的 `RULE_BASE` 换成 jsDelivr 或 ghfast 镜像（脚本内已给出注释）。
- 如果要用 `PROCESS-NAME` 进程分流，建议：
  - 开启 **TUN 模式**；
  - 在 Verge 设置中开启「查找进程」，或确保配置里 `find-process-mode` 为 `strict` / `always`。

### 1. 打开全局扩展脚本

在 Clash Verge Rev 中打开**订阅**页，找到 **「全局扩展脚本」** 卡片：

- 右键卡片 → **编辑文件 / 编辑脚本**（不同版本文案略有差异）；
- 部分 2.x 版本也可以从 **设置 → 扩展设置 → 全局扩展脚本** 进入。

### 2. 粘贴脚本并保存

把下方[完整脚本](#全局扩展脚本完整代码)整段粘贴进去，保存。

> 说明：脚本只修改内存中的最终配置，不会改动你的订阅文件，也不会被订阅更新覆盖。

### 3. 重新加载配置

保存后，右键当前订阅 → **重新启用**；或点击界面右上角的 **🔥** 重新加载配置。
如果界面没有反应，可在「设置 → 内核」里重启一次内核。

### 4. 确认注入成功

打开订阅的 **「当前配置（只读）」**，搜索 `ChatGPT`，应能看到：

```yaml
rule-providers:
  ChatGPT:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/DennisGuo/clash-rule/main/chatgpt.yaml
    path: ./ruleset/clash-rule/chatgpt.yaml
    interval: 86400
  Gemini:
    # ...
  Meta:
    # ...

rules:
  - RULE-SET,ChatGPT,ChatGPT
  - RULE-SET,Gemini,谷歌服务
  - RULE-SET,Meta,Meta
  # ... 订阅原有规则
```

### 5. 验证分流

打开 **连接** 页面，访问 `chatgpt.com` / `gemini.google.com`，查看对应连接的「规则」列：

- 应命中 `RULE-SET`（或 `ChatGPT` / `Gemini` 规则集）；
- 「代理」列应是你期望的策略组。

---

## 全局扩展脚本（完整代码）

```js
// ============================================================
// Clash Verge Rev 全局扩展脚本：ChatGPT / Gemini / Meta 分流
// 规则源：https://github.com/DennisGuo/clash-rule
// ============================================================

// ① 对应 prepend-rule-providers：声明三个远程规则集
const RULE_BASE = "https://raw.githubusercontent.com/DennisGuo/clash-rule/main/";

const prependProviders = {
  ChatGPT: {
    type: "http",
    behavior: "classical",   // 规则集含 PROCESS-NAME / DOMAIN-REGEX，必须 classical
    format: "yaml",
    url: RULE_BASE + "chatgpt.yaml",
    path: "./ruleset/clash-rule/chatgpt.yaml",
    interval: 86400,
  },
  Gemini: {
    type: "http",
    behavior: "classical",
    format: "yaml",
    url: RULE_BASE + "gemini.yaml",
    path: "./ruleset/clash-rule/gemini.yaml",
    interval: 86400,
  },
  Meta: {
    type: "http",
    behavior: "classical",   // 完整规则格式，必须 classical
    format: "yaml",
    url: RULE_BASE + "meta.yaml",
    path: "./ruleset/clash-rule/meta.yaml",
    interval: 86400,
  },
};

// ② 从订阅里挑一个真实存在的策略组，避免写死组名导致配置加载失败
function pickGroup(config, candidates) {
  const groups = config["proxy-groups"] || [];
  const names = groups.map(function (g) { return g.name; });
  for (let i = 0; i < candidates.length; i++) {
    if (names.indexOf(candidates[i]) !== -1) return candidates[i];
  }
  const first = groups.filter(function (g) { return g.type === "select"; })[0] || groups[0];
  return first && first.name ? first.name : "DIRECT";
}

// ③ Clash Verge 全局扩展脚本入口
function main(config) {
  const chatgptGroup = pickGroup(config, [
    "CHATGPT", "ChatGPT", "OpenAI", "AI", "人工智能",
    "节点选择", "🚀 节点选择", "PROXY",
  ]);
  const geminiGroup = pickGroup(config, [
    "Gemini", "Google", "谷歌服务", "AI", "节点选择", "🚀 节点选择", "PROXY",
  ]);
  const metaGroup = pickGroup(config, [
    "Meta", "META", "MetaAI", "Muse", "AI", "人工智能", "节点选择", "🚀 节点选择", "PROXY",
  ]);

  // 对应 prepend-rules：三条 RULE-SET 放到规则最前面
  const prependRules = [
    "RULE-SET,ChatGPT," + chatgptGroup,
    "RULE-SET,Gemini," + geminiGroup,
    "RULE-SET,Meta," + metaGroup,
  ];

  // 对应 prepend-rule-providers：注入 provider（同名时以本脚本为准）
  config["rule-providers"] = {
    ...(config["rule-providers"] || {}),
    ...prependProviders,
  };

  config.rules = prependRules.concat(config.rules || []);

  console.log("[clash-rule] ChatGPT -> " + chatgptGroup + ", Gemini -> " + geminiGroup + ", Meta -> " + metaGroup);
  return config;
}
```

> 脚本执行日志会出现在「全局扩展脚本」卡片或 Verge 日志里，例如：
> `[clash-rule] ChatGPT -> ChatGPT, Gemini -> 谷歌服务, Meta -> 节点选择`。
> 如果出现 `-> DIRECT`，说明没找到候选策略组，请手动指定组名；
> 如果保存后订阅直接加载失败，多半是 JavaScript 语法错误或组名不存在。

---

## 自定义脚本

### 换规则集镜像（国内网络）

```js
// 三选一：保留一行，注释掉其余两行
const RULE_BASE = "https://raw.githubusercontent.com/DennisGuo/clash-rule/main/";
// const RULE_BASE = "https://cdn.jsdelivr.net/gh/DennisGuo/clash-rule@main/";
// const RULE_BASE = "https://ghfast.top/https://raw.githubusercontent.com/DennisGuo/clash-rule/main/";
```

如果你 fork 了仓库，把 `DennisGuo` 换成你的 GitHub 用户名。

### 指定策略组

脚本用 `pickGroup()` 从订阅里按候选顺序找第一个存在的组：

| 规则 | 候选顺序（节选） |
| --- | --- |
| ChatGPT | `CHATGPT` → `ChatGPT` → `OpenAI` → `AI` → `节点选择` → `🚀 节点选择` → `PROXY` |
| Gemini | `Gemini` → `Google` → `谷歌服务` → `AI` → `节点选择` → `🚀 节点选择` → `PROXY` |
| Meta | `Meta` → `META` → `MetaAI` → `Muse` → `AI` → `人工智能` → `节点选择` → `🚀 节点选择` → `PROXY` |

想强制走某个组，把组名放到对应候选数组第一位，或把 `main()` 里的这一行直接换掉：

```js
// 原来是：const geminiGroup = pickGroup(config, [...]);
const geminiGroup = "谷歌服务";
```

> 组名必须和订阅里**完全一致**（区分大小写）。写死一个不存在的组名，Mihomo 会报 `proxy [xxx] not found` 并拒绝加载配置。

### 只让部分订阅生效

把入口改成带 `profileName` 的版本，并在开头加判断：

```js
function main(config, profileName) {
  if (profileName !== "机场A") return config;
  // ... 下面保持原来的逻辑
}
```

`profileName` 是当前处理的订阅名称（Clash Verge Rev v1.7.3+ 支持）。

### 额外前置规则

在 `prependRules` 数组里、三条 `RULE-SET` 之前加：

```js
const prependRules = [
  "DOMAIN-SUFFIX,example.com,DIRECT",
  "RULE-SET,ChatGPT," + chatgptGroup,
  "RULE-SET,Gemini," + geminiGroup,
  "RULE-SET,Meta," + metaGroup,
];
```

### 规则集下载走代理

给 provider 加 `proxy` 字段（填一个真实存在的策略组）：

```js
ChatGPT: {
  // ...
  proxy: "🚀 节点选择",
},
```

### 与订阅同名 provider 冲突

脚本的合并顺序是「订阅原有的在前，本仓库的在后」，所以同名 provider 会被本脚本覆盖。
如果订阅自己也有 `ChatGPT` / `Gemini` provider 且你想保留它，把 `prependProviders` 的 key 改名，例如：

```js
const prependProviders = {
  "ClashRule-ChatGPT": { /* ... */ },
  "ClashRule-Gemini": { /* ... */ },
};
```

同时把 `prependRules` 里的 `RULE-SET,ChatGPT,...` / `RULE-SET,Gemini,...` 改成新 key。

### 调整更新间隔

```js
interval: 86400   // 秒，86400 = 24 小时
```

---

## 规则覆盖范围

### ChatGPT / OpenAI

| 类别 | 主要规则 |
| --- | --- |
| 网页 / 主域 | `openai.com`、`chatgpt.com`、`chat.com`、`chatgpt.site`、`ai.com` |
| Sora | `sora.com` |
| API / Codex | `api.openai.com`、`auth.openai.com`、`chatgpt.com/backend-api`（均被上面的后缀覆盖） |
| 静态资源 / 上传 | `oaistatic.com`、`oaiusercontent.com`、`openaicom.imgix.net`、Azure Blob / Front Door |
| 登录 / 验证 | `challenges.cloudflare.com`、`*.arkoselabs.com`、WorkOS 相关主机 |
| 支付 | `stripe.com` |
| 语音 | `chatgpt.livekit.cloud`、`host.livekit.cloud`、`turn.livekit.cloud`、`*.webpubsub.azure.com`（正则） |
| 桌面客户端 | `ChatGPT`、`ChatGPT Helper*`、`ChatGPT Atlas*`、`Codex`、`codex`，含 Windows `.exe` 与 Android 包名 |

### Gemini / Google AI

| 类别 | 主要规则 |
| --- | --- |
| Gemini 网页 / App | `gemini.google`、`gemini.google.com`、`gemini.gstatic.com`、`bard.google.com`、`generativeai.google` |
| Gemini Live / 内部 API | `geminiweb-pa*`、`appsgenaiserver-pa*`、`jnn-pa.googleapis.com`、`waa-pa.clients6.google.com` |
| AI Studio / Gemini API | `ai.google.dev`、`ai.studio`、`aistudio.google.com`、`makersuite.google.com`、`generativelanguage.googleapis.com`、`geller-pa.googleapis.com` |
| Code Assist / Gemini CLI | `cloudaicompanion.googleapis.com`、`cloudcode-pa.googleapis.com`、`daily-cloudcode-pa.googleapis.com` |
| NotebookLM | `notebooklm.google.com`、`notebooklm.googleapis.com`、`notebooklm-pa.googleapis.com` |
| Jules | `jules.google.com` |
| Flow / Labs / Opal | `flow.google.com`、`labs.google.com`、`opal.google.com`、`aisandbox-pa.googleapis.com`、`labstailwind.pa.googleapis.com` |
| Antigravity | `antigravity.google`、`antigravity.googleapis.com`、`antigravity-pa.googleapis.com`、`antigravity-unleash.goog` |
| Stitch | `stitch.withgoogle.com` |
| DeepMind / Colab | `deepmind.com`、`deepmind.google`、`colab.research.google.com` |
| 通用 Google 依赖 | `accounts.google.com`、`oauth2.googleapis.com`、`www.gstatic.com`、`www.googleapis.com`、`apis.google.com`、`lh3/lh5.googleusercontent.com` 等 |

> 通用 Google 主机（`www.google.com`、`www.gstatic.com`、`www.googleapis.com` 等）同时服务其他 Google 产品。

### Google 全量服务

`gemini.yaml` 从 2026-11-26 起同时收编全部 Google 服务，让它们和 Gemini 走同一个策略组、同一个出口。写法以「Google 自有顶级域名 + 注册局级后缀」为主，今后新增的子域名自动覆盖。

| 类别 | 主要规则 |
| --- | --- |
| Google 自有顶级域名 | `.google`、`.goog`、`.gle`、`.gbiz`、`.gmail`、`.youtube`、`.chrome`、`.hangout`、`.dclk`、`.guge`、`.谷歌`、`.グーグル`（只有 Google 能注册，整站收编） |
| 搜索 / 账号 / 通用依赖 | `google.com`、`googleapis.com`、`gstatic.com`、`ggpht.com`、`googleusercontent.com`、`withgoogle.com`、`g.co`、`goo.gl`、`recaptcha.net` |
| 搜索国家 / 地区域名 | 官方 `supported_domains` 清单全部收录，如 `google.com.hk`、`google.co.jp`、`google.com.tw`、`google.de` |
| Gmail / Workspace / Drive | `gmail.com`、`googlemail.com`、`gsuite.com`、`docs.new`、`sheets.new`、`slides.new`、`meet.new`、`feedburner.com`、`googledrive.com` |
| YouTube | `youtube.com`、`youtu.be`、`youtube-nocookie.com`、`googlevideo.com`、`ytimg.com`、`1e100.net`，另有一条正则覆盖全部 `youtube.*` / `youtube.com.*` 国家域名 |
| Android / Play | `android.com`、`androidtv.com`、`googleplay.com`、`widevine.com` |
| Chrome / 软件更新 | `chrome.com`、`chromecast.com`、`chromium.org`、`gvt1.com`、`gvt2.com`、`gvt3.com`、`gvt5.com` 等 |
| Google Cloud / Firebase | `appspot.com`、`run.app`、`web.app`、`page.link`、`cloudfunctions.net`、`gcr.io`、`firebaseio.com`、`firebaseapp.com`、`apigee.com` |
| 开发者工具 | `go.dev`、`golang.org`、`dart.dev`、`pub.dev`、`flutter.dev`、`bazel.build`、`amp.dev`、`web.dev` |
| AI / 研究 | `deepmind.com`、`gemma.ai`、`tensorflow.org`、`tfhub.dev`、`kaggle.com` |
| 地图 / 相册 / 其他 | `googlemaps.com`、`googleearth.com`、`googlephotos.com`、`blogger.com`、`blogspot.com`、`nest.com`、`fitbit.com`、`waze.com`、`waymo.com`、`abc.xyz` |
| 广告 / 统计 | `doubleclick.net`、`google-analytics.com`、`googletagmanager.com`、`googlesyndication.com`、`googleadservices.com`、`admob.com`、`adsense.com` 等 |

> - `.app`、`.dev`、`.page`、`.nexus` 等顶级域名虽然也由 Google Registry 运营，但任何人都能注册，**没有**整站收编，只列了 Google 自己的域名。
> - 上游 `geosite:google` 与 blackmatrix7 Google 清单里其余的 Google 旗下域名收在 `gemini.yaml` 的「其他 Google 旗下域名」一段。
> - 广告 / 统计域名从 2026-11-27 起也走这个组，第三方网站上的 Google 广告会因此不再被订阅的「去广告」拦截，见[常见问题](#为什么-google-广告又出现了)。
> - 中国大陆专属域名（`google.cn`、`googleapis.cn`、`gstatic.cn` 等）默认**不接管**，放在 `gemini.yaml` 末尾的可选段里（保持注释），见[常见问题](#为什么-googlecngoogleapiscn-没有走-gemini-组)。
> - 本规则集排在订阅规则之前，所以订阅自带的「谷歌服务」「YouTube」规则不会再命中这些流量。想让 YouTube 继续走订阅的流媒体组，把 `gemini.yaml` 里 YouTube 那一段删掉即可。

### Meta Model API / Muse Code

`meta.yaml` 覆盖 Meta Model API、Muse Code 和 Instagram，不包含 Facebook、WhatsApp、Threads、Quest 等 Meta 的其他服务（这些继续交给订阅自带的规则）。

| 用途 | 主机 | 规则写法 |
| --- | --- | --- |
| 模型 API | `api.meta.ai`（`https://api.meta.ai/v1`）、启动器与版本清单 `api.meta.ai/muse-code/channels/` | `DOMAIN-SUFFIX,meta.ai` |
| 安装脚本 / 文档 / 后台 | `dev.meta.ai`（`install.sh`、`install.ps1`、API Key 与用量后台）、`research.meta.ai` | 同上 |
| 登录 | `auth.meta.com`（设备码接口 `/oidc/device/authorization/`，登录页 `/oauth/device/`） | `DOMAIN-SUFFIX,meta.com` |
| 订阅 / 付款 | `accountscenter.meta.com` | 同上 |
| 安装包下载 / 自动更新 | `lookaside.facebook.com`（各平台安装包 380–490 MB） | `DOMAIN,lookaside.facebook.com` |
| Instagram | `instagram.com`（含 `www.`、`api.` 等子域名） | `DOMAIN-SUFFIX,instagram.com` |

> - `lookaside.facebook.com` 是 `facebook.com` 下的单个主机，只做精确匹配，不会把 Facebook 其他流量带进 Meta 组。
> - 用第三方 agent（Codex、Claude Code、OpenCode 等）接 Model API 时同样只需要 `api.meta.ai`；Muse Code 改走 Google Cloud 的模型端点时走 `gemini.yaml`。
> - 安装包体积较大，首次安装和升级时下载速度取决于 Meta 组所选节点。

---

## 验证是否生效

### 1. 查看当前配置

订阅 → 当前配置（只读），确认：

- `rule-providers` 下有 `ChatGPT`、`Gemini`、`Meta`；
- `rules` 最前面有三条 `RULE-SET`。

### 2. 看连接日志

访问 ChatGPT / Gemini，在「连接」页按域名过滤：

| 域名 | 期望 |
| --- | --- |
| `chatgpt.com` | 命中 `RULE-SET`，走 ChatGPT 组 |
| `gemini.google.com` | 命中 `RULE-SET`，走 Gemini / 谷歌服务组 |
| `generativelanguage.googleapis.com` | 走 Gemini 组 |
| `www.google.com.hk`、`www.youtube.com` | 走 Gemini / 谷歌服务组（Google 全量服务） |
| `chatgpt.livekit.cloud` | 语音时出现，走 ChatGPT 组 |
| `api.meta.ai`、`dev.meta.ai` | Muse Code / Model API，走 Meta 组 |
| `auth.meta.com`、`lookaside.facebook.com` | Muse Code 登录 / 下载安装包时出现，走 Meta 组 |

### 3. 命令行验证（可选）

```bash
# 把 7897 换成你的 mixed-port
curl -x http://127.0.0.1:7897 -I https://chatgpt.com
curl -x http://127.0.0.1:7897 -I https://gemini.google.com
```

只要不是超时 / 连接失败，就说明出口链路是通的（具体命中规则以 Verge 连接日志为准）。

---

## 常见问题与排查

### 规则集下载失败 / 规则集为空

**现象**：当前配置里有 `RULE-SET`，但连接日志里 ChatGPT 仍走 `MATCH`；或 Verge 日志出现 provider 下载失败。

**处理**：

1. 把 `RULE_BASE` 换成 jsDelivr / ghfast 镜像；
2. 或给 provider 加 `proxy: "🚀 节点选择"`，让规则集走代理下载；
3. 检查 `path` 是否有写权限（默认 `./ruleset/clash-rule/`）；
4. 规则集下载成功前，`RULE-SET` 可能暂时不命中；下载完成后重载配置即可。

### 保存脚本后订阅无法启用

脚本是 JavaScript，语法错误会导致配置加载失败。

- 查看「全局扩展脚本」卡片日志；
- 把脚本回滚到上一版；
- 常见错误：少了 `}`、字符串引号不匹配、逗号位置不对。

### 规则没有前置，ChatGPT 仍走直连

- 确认脚本已启用（不是只保存）；
- 保存后必须重新启用订阅或重载配置；
- 查看「当前配置」里 `rules` 第一条是不是 `RULE-SET,ChatGPT,...`；
- 如果订阅里还有别的全局脚本把它改回去了，注意执行顺序：全局扩展配置 → 全局扩展脚本 → 订阅扩展配置 → 订阅扩展脚本。

### ChatGPT 登录反复人机验证

Arkose / Cloudflare 验证对出口敏感：

- 确认 `client-api.arkoselabs.com`、`openai-api.arkoselabs.com`、`challenges.cloudflare.com` 都走代理；
- 不要让 `openai.com` / `chatgpt.com` 一部分直连、一部分代理；
- 换一个干净的出口节点重试。

### ChatGPT 能聊天，但上传文件 / 生成图片失败

- 检查 `oaiusercontent.com`、`oaistatic.com`、`openaicom.imgix.net` 是否命中；
- 清一次 DNS 缓存 / 重启内核；
- 如果是 TUN + fake-ip，确认这些域名没有被直连规则提前抢走。

### ChatGPT Voice 没有声音 / 频繁断线

语音走 **LiveKit + UDP 3478**：

- 系统代理（HTTP）通常不带 UDP，建议开启 **TUN**；
- 确认 `chatgpt.livekit.cloud`、`host.livekit.cloud`、`turn.livekit.cloud` 走代理；
- 节点需要支持 UDP 转发；
- 仍有问题时，按[附录 B](#附录-bchatgpt-语音-udp-3478-的-ip-兜底)补充 IP 兜底。

### Codex / ChatGPT Atlas 没走代理

这两者优先靠 `PROCESS-NAME` 分流：

- 开启 TUN；
- 开启「查找进程」/ `find-process-mode: strict`；
- 在连接日志里看真实进程名，按需在 `chatgpt.yaml` 里补充；
- 即使进程规则不命中，Codex 访问的 `api.openai.com` / `chatgpt.com` 仍会被域名规则覆盖。

### Muse Code 安装慢 / 登录卡住

Muse Code 的安装、登录、请求分别落在 `meta.yaml` 的三个主机上，按现象在连接日志里对号入座：

- **安装或更新没反应、下载很慢**：安装包（380–490 MB）和版本清单都从 `lookaside.facebook.com` 下载，确认它命中 `RULE-SET` 并走 Meta 组，必要时给 Meta 组换一个带宽好的节点；
- **停在「Press Enter to open it in your browser」或登录后终端没反应**：登录接口和浏览器里的登录页都是 `auth.meta.com`，确认它走 Meta 组；
- **请求报未授权 / 需要订阅**：模型请求发往 `api.meta.ai`。未授权时用 `muse auth set` 或 `export META_API_KEY=...` 重新配置凭证；订阅和付款在 `accountscenter.meta.com`。

### Gemini 提示「流量异常 ip xxx != yyy」

Gemini 会校验它用到的 Google 域名是否走同一个出口 IP。

- `gemini.yaml` 已包含全部 Google 服务域名，正常情况下 Google 流量都会先命中它。如果仍有 Google 域名走了别的组，先确认它是不是落在默认不接管的可选段里（中国大陆专属）；
- 让 `Gemini` 组与「谷歌服务」组选择**同一节点/同一组**；
- 或把 `pickGroup(config, [...])` 里的 `谷歌服务` 放到候选数组最前面；
- 不要出现 `gemini.google.com` 走美国节点、`www.gstatic.com` / `accounts.google.com` 走日本节点的情况。

### Gemini 页面白屏 / 一直转圈

- 检查 `gemini.gstatic.com`、`www.gstatic.com`、`www.googleapis.com`、`accounts.google.com` 是否命中；
- 清 DNS 缓存，确认 fake-ip 没有把 Google 域名错误直连；
- 确认节点支持 HTTP/2 或 QUIC（Gemini 对长连接较敏感）；
- 如果只想要最小集合，可只保留 Gemini 专用主机，把通用 Google 主机交给订阅自带的「谷歌服务」规则；出现白屏时再把通用主机加回来。

### Gemini 提示「Gemini isn't currently supported in your country」

先分清两件事：

- **`manifest.json (blocked:csp)` 可以忽略**。控制台报的是 `manifest-src 'none'`，这是 Gemini 前端自己的 CSP 配置（[已知问题](https://discuss.ai.google.dev/t/gemini-loading-a-manifest-from-https-gemini-google-com-bardchatui-manifest-json-violates-the-following-content-security-policy-directive-manifest-src-none-the-action-has-been-blocked/196589)），只影响把网页安装成 PWA，不影响对话和地区判定，也不是 Clash 规则造成的。
- **地区提示不只看 IP**。Google 会综合账号关联地区、登录历史、Cookie、浏览器语言/时区、WebRTC/IPv6 泄漏等判断。

按下面顺序排查：

1. **看真实命中，而不是只看 ip.me**：在 Clash 连接日志里确认 `gemini.google.com`、`accounts.google.com`、`www.google.com`、`ogs.google.com`、`www.gstatic.com` 都命中 `RULE-SET` 且走**同一个美国节点**。如果 Gemini 走美国、Google 账号域走日本/香港，出口不一致会被判定为地区异常。
2. **查账号关联地区**：打开 <https://policies.google.com/terms>，页面会显示当前账号的国家/地区版本。如果显示中国大陆/香港，仅换 IP 不会生效；需要到 <https://policies.google.com/country-association-form> 申请改区（有次数限制，先把网络切到目标国家），或使用地区正确的账号。
3. **无痕/退出登录对比**：退出登录能打开、登录后提示不支持，基本是账号地区或账号历史问题；两者都不行，再查网络环境。
4. **清 Cookie**：清空 `google.com`、`gemini.google.com` 的所有 Cookie 和缓存（选「全部时间」），或换一个全新的 Chrome Profile。旧的地区 Cookie 会持续影响判断。
5. **对齐环境**：浏览器语言设为 English (United States) 并置顶；系统时区改成美国时区；检查 WebRTC / IPv6 是否泄漏真实地址（必要时关闭 IPv6）。
6. **换节点**：换一个美国节点（优先非机房/住宅 IP）再试。机房 IP、频繁跨国家切换都容易触发地区限制。

> 如果账号关联地区是中国大陆，Gemini 官方本身不向该地区提供服务。改区、换号请遵守 Google 服务条款。

### Antigravity 登录报 TLS handshake failure / loadCodeAssist 失败

现象：浏览器授权成功（日志里已经 `code_exchanged`），但 Antigravity 报：

```text
Post "https://cloudcode-pa.googleapis.com/v1internal:loadCodeAssist":
remote error: tls: handshake failure
```

这通常不是账号问题，而是 `language_server` 到 `cloudcode-pa` 的 TLS 被代理节点改写了。

1. **确认 TUN 已开**：`language_server` 是 Go 进程，不读 macOS 系统代理；只开系统代理时它会直连。TUN 下用
   `curl -x http://127.0.0.1:7890 -sv https://cloudcode-pa.googleapis.com/ -o /dev/null` 验证。
2. **重点看 AI 组当前节点**：`url-test` 组可能自动选中 `lite` / `直连` 这类节点，它们会改写
   `cloudcode-pa.googleapis.com` 的 SNI；Google 返回 `upload.video.google.com` 的证书，客户端就报 handshake failure。
3. **验证当前节点有没有改写 SNI**：

   ```bash
   echo | openssl s_client -proxy 127.0.0.1:7890 \
     -connect cloudcode-pa.googleapis.com:443 \
     -servername cloudcode-pa.googleapis.com -alpn h2 -tls1_2 2>&1 \
     | grep -E "subject=|ALPN"
   ```

   正常应该看到 `cloudcode-pa.googleapis.com` 的证书（或包含它的 Google 证书）；
   如果看到 `subject=CN = upload.video.google.com`，说明当前节点在改写 SNI，换节点。

4. **把 AI 组改成手动选择**：将 `CHATGPT` / `Gemini` 组的 `type` 从 `url-test` 改成 `select`，
   手动选 `pro-家庭宽带` / `pro-美国` 节点；或从 `url-test` 的 `proxies` 里删掉 `lite-*`、`直连-*` 节点。
5. 如果所有节点都返回 `upload.video.google.com`，说明该机场屏蔽了 Code Assist，换机场或换支持 Google API 的节点。
6. 换节点后先跑一次上面的 `openssl` / `curl`，TLS 正常再重试 Antigravity。

> `gemini.yaml` 已包含 `cloudcode-pa.googleapis.com` 和
> `*.cloudcode-pa.sandbox.googleapis.com`；如果连接日志里根本看不到这些域名，说明 `language_server`
> 没有走 TUN，而不是规则没写。

### 为什么 Google 广告又出现了？

`gemini.yaml` 从 2026-11-27 起接管了广告 / 统计域名：`doubleclick.net`、`googlesyndication.com`、`google-analytics.com`、`googletagmanager.com`、`admob.com`、`adsense.com` 等，让它们和其他 Google 流量走同一个出口。

- 这些域名被大量其他网站共用，而规则集是**前置**的，所以第三方网站上的 Google 广告与统计请求会从订阅的「去广告 REJECT」变成走代理；
- 它们只影响广告 / 统计 / 嵌入内容，不影响 Gemini 对话、登录或地区判定。

想恢复去广告，把 `gemini.yaml` 里「广告 / 统计」那一段整段注释掉即可。只想放行 `www.google-analytics.com`、`www.googletagmanager.com` 这类统计脚本、继续拦截广告投放时，可以只保留统计相关后缀（`google-analytics.com`、`googletagmanager.com`、`app-measurement.com`、`googleanalytics.com` 等），把 `doubleclick.net`、`2mdn.net`、`googlesyndication.com`、`googletagservices.com`、`googleadservices.com` 注释掉。

### 为什么 google.cn、googleapis.cn 没有走 Gemini 组？

这些是 Google 专供中国大陆直连的域名，上游 v2fly 规则也是单独标记（`geosite:google@cn`）、默认直连。走代理没有收益，所以放在 `gemini.yaml` 末尾的「可选 B」里，默认注释，交给订阅自带的大陆直连规则处理；需要时取消注释即可。

### 想让某个域名不经过 AI 组

在 `prependRules` 数组最前面加一条 DIRECT 规则：

```js
const prependRules = [
  "DOMAIN-SUFFIX,example.com,DIRECT",
  "RULE-SET,ChatGPT," + chatgptGroup,
  "RULE-SET,Gemini," + geminiGroup,
  "RULE-SET,Meta," + metaGroup,
];
```

### 规则集会不会被订阅更新覆盖？

不会。脚本和规则集都在订阅文件之外：

- 全局扩展脚本保存在 Verge 的配置里；
- 规则集是远程文件，由 Mihomo 按 `interval` 更新。

订阅更新只会替换订阅本身，不会动这两者。

---

## 规则更新与维护

1. 修改本仓库的 `chatgpt.yaml` / `gemini.yaml` / `meta.yaml` 并推送；
2. 等 Mihomo 自动更新（默认 24 小时），或在 Verge 里手动刷新规则集 / 重载配置；
3. 使用 jsDelivr 时注意 CDN 缓存（通常十几分钟到几小时），急用可换回 raw 或加版本号。

维护建议：

- 优先以 OpenAI / Google 官方文档为准，社区规则集作为补充；
- 新增条目时写清楚用途和来源日期；
- `gemini.yaml` 现在是 Google 全量规则集：新增 Google 域名时优先写注册局级的 `DOMAIN-SUFFIX`（如 `googleapis.com`），第三方共用的域名才用精确 `DOMAIN`；
- 广告 / 统计域名目前是启用的，会盖过订阅自带的去广告规则；想去掉广告时把 `gemini.yaml` 里那一段注释掉。大陆专属域名继续留在可选段里；
- 定期检查 `PROCESS-NAME` 是否随客户端版本改名。

---

## 附录 A：旧版 prepend-rule-providers 写法

仅适用于 **Clash Verge Rev ≤ v1.6.x**（v1.7+ 的扩展配置已不支持 `prepend-*`）。
把下面内容放进「全局扩展配置」：

```yaml
prepend-rule-providers:
  ChatGPT:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/DennisGuo/clash-rule/main/chatgpt.yaml
    path: ./ruleset/clash-rule/chatgpt.yaml
    interval: 86400
  Gemini:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/DennisGuo/clash-rule/main/gemini.yaml
    path: ./ruleset/clash-rule/gemini.yaml
    interval: 86400
  Meta:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/DennisGuo/clash-rule/main/meta.yaml
    path: ./ruleset/clash-rule/meta.yaml
    interval: 86400

prepend-rules:
  - RULE-SET,ChatGPT,ChatGPT
  - RULE-SET,Gemini,Gemini
  - RULE-SET,Meta,Meta
```

> `prepend-rules` 里的策略组名必须真实存在；没有 `ChatGPT` / `Gemini` / `Meta` 组时，改成你的组名（如 `节点选择`）。

v1.7+ 如果只想对单个订阅生效，也可以用订阅右键菜单的「编辑规则 → prepend」；但 `rule-providers` 的全局注入仍建议使用全局扩展脚本。

---

## 附录 B：ChatGPT 语音 UDP 3478 的 IP 兜底

OpenAI 官方会持续更新语音服务器 IP 段：

- <https://openai.com/chatgpt-voice.json>
- 截至 2026-11-16，约 411 条 IPv4 `/32`。

大多数情况下域名规则（LiveKit）已经够用；如果语音仍然断断续续，可以生成一个 IP 规则集做兜底。
在仓库根目录执行：

```bash
curl -sL https://openai.com/chatgpt-voice.json \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print("payload:"); [print("  - IP-CIDR,%s,no-resolve" % p["ipv4Prefix"]) for p in d["prefixes"] if "ipv4Prefix" in p]' \
  > chatgpt-voice.yaml
```

把生成的 `chatgpt-voice.yaml` 提交到你的规则仓库（本仓库用的就是 `RULE_BASE` 根目录），
然后在全局扩展脚本里做两处修改（仍然使用 `classical`）：

1）把 provider 追加到 `prependProviders`：

```js
// 追加到 prependProviders 对象中，与 ChatGPT、Gemini 同级
"ChatGPT-Voice": {
  type: "http",
  behavior: "classical",
  format: "yaml",
  url: RULE_BASE + "chatgpt-voice.yaml",
  path: "./ruleset/clash-rule/chatgpt-voice.yaml",
  interval: 86400,
},
```

2）在 `main()` 的 `prependRules` 里加一条规则：

```js
const prependRules = [
  "RULE-SET,ChatGPT," + chatgptGroup,
  "RULE-SET,Gemini," + geminiGroup,
  "RULE-SET,Meta," + metaGroup,
  "RULE-SET,ChatGPT-Voice," + chatgptGroup,
];
```

`IP-CIDR` 规则需要 `no-resolve`，生成命令里已经带上。

> 如果不想提交到仓库，也可以把 provider 的 `type` 改成 `file`，用 `path` 指向本地文件；
> 但这样需要自己保证文件存在且可读。

> 注意：这些 IP 会变化，建议把它当作临时兜底，不要代替域名规则。

---

## 数据来源

- [OpenAI：Network recommendations for ChatGPT errors on web and apps](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)（2026-11 更新，含 WebSocket、WorkOS、Stripe、CDN 等白名单）
- [OpenAI：chatgpt-voice.json](https://openai.com/chatgpt-voice.json)（语音 UDP 3478 IP 段）
- [Google Workspace：Gemini App firewall settings](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/gemini-app-firewall-settings)（2026-11-10 更新）
- [Google：supported_domains](https://www.google.com/supported_domains)（搜索国家 / 地区域名清单）
- [v2fly/domain-list-community：google](https://github.com/v2fly/domain-list-community/blob/master/data/google)
- [blackmatrix7/ios_rule_script：Google](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Clash/Google)
- [Meta Model API / Muse Code 官方文档](https://dev.meta.ai/docs/muse-code)（2026-12-11 核对）
- [Meta Muse Code 安装脚本](https://dev.meta.ai/install.sh) 与[启动器](https://api.meta.ai/muse-launcher.sh)（登录、更新、下载所用的主机均出自这里）
- [v2fly/domain-list-community：openai](https://github.com/v2fly/domain-list-community/blob/master/data/openai)
- [v2fly/domain-list-community：google-deepmind](https://github.com/v2fly/domain-list-community/blob/master/data/google-deepmind)
- [MetaCubeX/meta-rules-dat：geosite](https://github.com/MetaCubeX/meta-rules-dat)
- [Clash Verge Rev：扩展配置与脚本](https://www.clashverge.dev/guide/extend.html)
- [Clash Verge Rev：自定义脚本](https://www.clashverge.dev/guide/script.html)
- [Mihomo：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)
- [Mihomo：路由规则](https://wiki.metacubex.one/config/rules/)

---

## 免责声明

本项目仅用于学习与网络路由配置交流。请遵守所在地区法律法规以及 OpenAI、Google 的服务条款，不要用于任何未授权的用途。
