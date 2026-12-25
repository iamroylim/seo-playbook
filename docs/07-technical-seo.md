# 07｜Technical SEO 基建、生产代码片段与 12 大踩坑清单

Technical SEO 的核心目标只有一句话：**保证站点对搜索引擎可发现、可抓取、可渲染、可理解、可索引，且对真实用户足够快。** 只要确定 SEO 是长期渠道，基建就必须从第 1 天搭好——拖到中期再补，往往需要牵一发而动全身地重构路由、模板与多语言数据结构。

<p align="center">
  <img src="assets/07-index-pipeline.svg" alt="搜索引擎发现、抓取、渲染与索引四阶段工程流水线" width="960" />
</p>

---

## 1. 研发侧必须守住的 7 大技术不变量

| 领域 | 工程标准与验收红线 |
|---|---|
| **1. 渲染与可抓取性** | **首包 HTML 必须包含完整正文与 `H1`**（SSR / SSG，关掉浏览器 JS 仍可读），交互型小组件可客户端水合（CSR）；公开页不设置登录墙重定向链；**严禁在 `robots.txt` 中封禁渲染所需的 JS / CSS 资源**。 |
| **2. 性能与 Core Web Vitals（区分 Lab 与 Field）** | Google 实行**移动优先索引**，同时必须区分两套指标来源：<br>- **实验室诊断（Lighthouse / PSI Lab）**：测 **LCP / CLS / TBT**，用于上线前 CI 回归与本地排障（推荐 PC ≥ 90、Mobile ≥ 80，但发版硬门禁聚焦“无严重 Mobile LCP 回归 + 首屏可读”）；<br>- **真实用户字段指标（CrUX / RUM p75）**：Google 体验信号看真实用户 75 分位——**LCP < 2.5s**、**CLS < 0.1**、**INP < 200ms**（注意：INP 依赖真实用户交互，Lighthouse 实验室跑不出真实 INP，只能用 TBT 近似诊断）；<br>- 图片用 WebP/AVIF（单张 ≤ 200KB，首屏 ≤ 150KB），首屏 LCP 图 `fetchpriority="high"` + 预加载、其余懒加载；<br>- **CDN 排障常识**：如果 CDN 在部分地区无边缘节点，自建 RUM 看板需按目标海外市场分片，避免绕远路的地区长尾扭曲核心市场诊断。 |
| **3. URL 规范与状态码** | 全站强制统一：`https`、`www`（或裸域二选一）、尾部 `/`（本文统一带尾部 `/`），非规范形态 **单跳 301/308** 到规范态；<br>- 严禁 **Soft 404**（不存在路径返回 HTTP 200）；<br>- 内容替换用 **单跳 301**（在路由/配置层拒绝跳转链 `A→B→C`、环跳、自跳、跨语种跳）；<br>- 永久下线且无替代页返回 **HTTP 410 Gone**（或 404），前端展示带同站推荐链接的友好引导页。 |
| **4. Sitemap & Robots** | Sitemap **只包含返回 200、可索引、规范态 URL**，含真实 `lastmod`，体量大时按频道/语种分片；<br>- **Fail-Closed 原则**：Sitemap 生成遇到上游数据库/CMS 故障时，**严禁返回残缺或空的 `200` 文件**（会丢失 URL 发现信号并制造不必要的抓取抖动），应返回 **`503 Service Unavailable` + `Cache-Control: no-store` + `Retry-After`**，或回退提供**上一份已校验的完整静态快照**；<br>- 新站冷启动期推荐用**显式可控的白名单 Sitemap**，防止预览页、测试路由误提交；<br>- 需让 Google 退索引某批页面时，**严禁先在 `robots.txt` 里 `Disallow`**，否则爬虫无法抓取页面也就读不到 `noindex` / `410`。 |
| **5. Canonical 与分页** | 每个可索引页面在 `<head>` 输出完整 `https` 的 **`self-canonical`**；法务页（Privacy/Terms）与游客模式子路由（`/templates/` 等）绝不能误指首页；<br>- 带筛选/排序参数的 URL 指定规范态或设 `noindex`；<br>- **分页规范（红线）**：显式 `?page=1` 单跳 301 收敛到无参列表页；有效深分页（`?page=2` 及以后）使用 **`self-canonical`**（绝不指回第 1 页），提供可抓取的 `<a href>` 分页链；超范围空页返回不可缓存 `404` 或 `noindex, follow`。 |
| **6. 多语言（i18n / hreflang）** | 全站统一使用标准 BCP-47 语言码（如 `en`、`es`、`pt-BR`，**不混用** `en` 与 `en-US` 或大小写不一致）；<br>- **语种精简原则**：新站/中等站不要盲目铺十几个无人维护的机翻小语种，优先聚焦 **3–5 个核心转化语种**；<br>- **双向互指 + 统一 `x-default`**：同翻译组所有已发布语种互相声明 `hreflang`（含自引用），且 **`x-default` 必须全组统一锚定品牌主语言 URL**（严禁每页自指或按数组首元素误指，否则触发 GSC *Duplicate, Google chose different canonical*）；<br>- 非等价分页列表（如第 2 页以后各语种条目数不同）不输出误导性 `hreflang`；<br>- **5 步上线顺序（按目录曲线决定翻译优先级）**：① 默认英文版彻底定稿并过全量 Audit → ② **优先翻译近 90 天 GSC 曝光曲线向上的目录/页面**（如高增 `/models/` 与核心工具页，不因相邻页有译文就盲翻整个无流量目录）→ ③ 校验双向 `hreflang` 与统一 `x-default` → ④ 放开前端语言切换器 → ⑤ 纳入对应语种 Sitemap。 |
| **7. 结构化数据（2026 Schema 现状）** | 由页面模板按类型自动生成并与正文同步多语言化，所有标注内容必须与页面肉眼可见内容一致，Rich Results / Schema Validator **0 Error**：<br>- **核心推荐 Schema**：首页 `Organization` + `WebSite`（配合 `sameAs` 关联官方 GitHub / X / LinkedIn 等实体页）、文章 `BlogPosting` / `Article`、导航 `BreadcrumbList`、工具/产品 `SoftwareApplication`；<br>- **2026 关键现实（别白费力气）**：Google 已于 **2023 年 9 月下线 `HowTo` 富媒体结果**，并于 **2026 年 5 月全面停止 `FAQPage` 富媒体结果展示**。操作步骤与 FAQ 依然非常重要，但价值在于**清晰的可见 HTML 结构**（便于读者与 AI 搜索抽取），不再需要为了骗取 SERP 折叠卡片硬堆 `HowTo`/`FAQPage` JSON-LD；<br>- **`SoftwareApplication` 注意事项**：触发富媒体展示需要真实、肉眼可见的 `offers`（价格）与真实用户 `aggregateRating` / `review`——**没有真实评价系统时宁可不写评分字段，严禁编造假评分**。 |

---

## 2. 5 份生产可直接复用的代码片段

> 全部片段均以 `https://www.example.com`、统一尾部 `/` 及标准语言码（`en` / `es` / `pt-BR`）为准。

### 2.1 `<head>` Canonical + 双向 `hreflang` + 统一 `x-default`

```html
<!-- 示例页面：https://www.example.com/studio/tools/ai-product-demo-video-generator/ -->
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>AI Product Demo Video Generator | Acme Studio</title>
  <meta
    name="description"
    content="Turn product screenshots and feature notes into a 60-second demo video in 3 steps. Export 1080p with captions and no watermark on free trial."
  />

  <!-- 1. 完整 https self-canonical -->
  <link rel="canonical" href="https://www.example.com/studio/tools/ai-product-demo-video-generator/" />

  <!-- 2. 仅列出“确实已发布且翻译等价”的语种，双向互指 + 自引用 + 统一 x-default -->
  <link rel="alternate" hreflang="en" href="https://www.example.com/studio/tools/ai-product-demo-video-generator/" />
  <link rel="alternate" hreflang="es" href="https://www.example.com/es/studio/tools/ai-product-demo-video-generator/" />
  <link rel="alternate" hreflang="pt-BR" href="https://www.example.com/pt-br/studio/tools/ai-product-demo-video-generator/" />
  <link rel="alternate" hreflang="x-default" href="https://www.example.com/studio/tools/ai-product-demo-video-generator/" />

  <!-- 3. Open Graph & Twitter Card -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://www.example.com/studio/tools/ai-product-demo-video-generator/" />
  <meta property="og:title" content="AI Product Demo Video Generator | Acme Studio" />
  <meta property="og:description" content="Turn product screenshots and feature notes into a 60-second demo video in 3 steps." />
  <meta property="og:image" content="https://www.example.com/og/ai-product-demo-video-generator.png" />
  <meta name="twitter:card" content="summary_large_image" />
</head>
```

### 2.2 最小合规 JSON-LD（`Organization` + `SoftwareApplication` + `BreadcrumbList`）

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://www.example.com/#organization",
      "name": "Acme AI",
      "url": "https://www.example.com/",
      "logo": "https://www.example.com/assets/logo.png",
      "sameAs": [
        "https://github.com/YOUR-ORG-HANDLE",
        "https://x.com/YOUR-BRAND-HANDLE"
      ]
    },
    {
      "@type": "SoftwareApplication",
      "name": "Acme Studio — AI Product Demo Video Generator",
      "applicationCategory": "MultimediaApplication",
      "operatingSystem": "Web",
      "url": "https://www.example.com/studio/tools/ai-product-demo-video-generator/",
      "offers": {
        "@type": "Offer",
        "price": "0",
        "priceCurrency": "USD"
      }
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://www.example.com/" },
        { "@type": "ListItem", "position": 2, "name": "Acme Studio", "item": "https://www.example.com/studio/" },
        { "@type": "ListItem", "position": 3, "name": "Tools", "item": "https://www.example.com/studio/tools/" },
        { "@type": "ListItem", "position": 4, "name": "AI Product Demo Video Generator", "item": "https://www.example.com/studio/tools/ai-product-demo-video-generator/" }
      ]
    }
  ]
}
</script>
```

> 仅当你拥有**真实且页面可见**的评分系统时，再补充 `aggregateRating`；博客页将 `SoftwareApplication` 替换为 `BlogPosting`（带 `headline`、`datePublished`、`dateModified`、`author`、`publisher`）。

### 2.3 三段式 `robots.txt`（生产 / 测试 / 反例提醒）

```text
# === 1. 生产环境（https://www.example.com/robots.txt）===
# 原则：绝不封禁渲染必需的 JS/CSS；仅屏蔽站内搜索、登录态与私有接口。
# 重要（RFC 9309）：若为某个爬虫单独声明 User-agent 组，它【不会】继承 User-agent: * 中的 Disallow！
# 因此：允许 AI 检索爬虫抓取公开页、同时屏蔽私有路径的最简安全写法，是直接复用 * 组，
# 或在每个专属爬虫组内显式重复共享 Disallow 规则（如下所示）。
User-agent: *
Allow: /
Disallow: /api/
Disallow: /auth/
Disallow: /search
Disallow: /*?sort=
Disallow: /*?filter=

# 若需显式声明允许 AI 搜索检索爬虫（同时必须重复共享 Disallow，防止放开 /api/ 与 /auth/）
User-agent: OAI-SearchBot
User-agent: PerplexityBot
User-agent: Claude-SearchBot
Allow: /
Disallow: /api/
Disallow: /auth/
Disallow: /search
Disallow: /*?sort=
Disallow: /*?filter=

# 如法务/业务要求不参与大模型基座训练，可按需单独控制训练爬虫（不影响搜索引擎与 AI 搜索）
# User-agent: GPTBot
# User-agent: ClaudeBot
# User-agent: Google-Extended
# Disallow: /

Sitemap: https://www.example.com/sitemap.xml
```

```text
# === 2. 测试 / 预发环境（staging.example.com/robots.txt）===
# 注意：robots.txt 只是防抓取，不等于鉴权；生产级做法必须叠加 HTTP Basic Auth / VPN / X-Robots-Tag: noindex
User-agent: *
Disallow: /
```

> [!WARNING]
> **两大高频反例**：
> 1. **不要在 `robots.txt` 里写 `Noindex:` 指令**——Google 已于 2019 年 9 月起正式停止支持非标准的 `robots.txt Noindex`；退索引必须用 HTML `<meta name="robots" content="noindex">` 或 HTTP `X-Robots-Tag: noindex`，且**允许爬虫抓到该页面**。
> 2. **绝不要 `Disallow: /_next/static/` 或 `Disallow: /assets/*.js`**——封禁渲染所需的 JS/CSS 会直接导致 Googlebot 渲染失败、移动端判定异常。

### 2.4 HTTP 状态码与 Fail-Closed Sitemap 响应配方

```http
# 1. 正常可索引公开页
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

# 2. 需要保留访问但不进索引（如预览页、特定参数页、待退索引旧路径）
HTTP/1.1 200 OK
X-Robots-Tag: noindex, follow

# 3a. 规范态收敛（非 www → www、去重旧路由 → 规范详情页，必须单跳）
HTTP/1.1 301 Moved Permanently
Location: https://www.example.com/studio/tools/ai-product-demo-video-generator/

# 3b. 分页规范收敛（/blog/?page=1 → 无参列表基页，必须单跳）
HTTP/1.1 301 Moved Permanently
Location: https://www.example.com/blog/

# 4. 永久下线且无替代页（同步清理 6 处站内入口与 Sitemap）
HTTP/1.1 410 Gone
Cache-Control: public, max-age=3600

# 5. Fail-Closed Sitemap：上游数据库/CMS 故障时严禁吐残缺 200（否则回退上一份校验快照）
HTTP/1.1 503 Service Unavailable
Cache-Control: no-store
Retry-After: 300
```

### 2.5 `/docs/` 反向代理挂载片段（含缺译文安全规则）

```nginx
# 1. 尾部斜杠规范收敛（/docs → /docs/）
location = /docs {
    return 301 https://www.example.com/docs/;
}

# 2. 将独立部署的 HTTPS 文档站点挂载到主域子目录 https://www.example.com/docs/
location ^~ /docs/ {
    proxy_pass https://docs-origin.example.net/docs/;
    proxy_set_header Host docs-origin.example.net;
    proxy_set_header X-Forwarded-Host www.example.com;
    proxy_set_header X-Forwarded-Proto https;

    # HTTPS 上游必配：启用 SNI 与服务端证书校验（Nginx 默认两者均关闭！）
    # 注：请按宿主机系统替换为实际根证书路径（Debian/Ubuntu 常见为 /etc/ssl/certs/ca-certificates.crt）
    proxy_ssl_server_name on;
    proxy_ssl_name docs-origin.example.net;
    # 注：若上游证书链超过 2 级中间证书，请将 proxy_ssl_verify_depth 调高至 3–4 并实际验证握手
    proxy_ssl_verify on;
    proxy_ssl_verify_depth 2;
    proxy_ssl_trusted_certificate /etc/ssl/certs/ca-certificates.crt;

    proxy_redirect https://docs-origin.example.net/ https://www.example.com/;
}
```

> **多语言帮助中心缺译文硬规则**：假设访问 `/es/docs/getting-started/` 时西语译文尚未就绪，**严禁在 `/es/docs/...` 下返回英文正文却声明 `hreflang="es"` 和自身 canonical**（这会被判为多语种重复内容并污染 `es` 索引）。正确做法二选一：
> 1. **未翻译路径暂不放进西语 Sitemap 与 `hreflang`**，访问时 `302` 跳转到英文规范页 `/docs/getting-started/`（带页面顶部语言提示）；
> 2. 若产品体验要求留在 `/es/docs/...` 兜底显示英文，则必须将 `<html lang="en">`、`<link rel="canonical">` 明确指向英文规范页并移除 `hreflang="es"`（或加 `noindex`），直到真正翻译完成再独立开放索引。

### 2.6 语义化 HTML 表格（Technical GEO · 降低 AI 抽取错配）

在传统搜索富摘要与 AI 答案引擎（GEO）并存的环境下，**产品对比表、价格表、参数表与实测数据表**是最高价值的抽取源。核心原则只有一句话：**把“视觉上看得懂的表格”，变成“机器也能明确识别行列关系的数据表”**，减少「产品名 ↔ 价格 / 能力 / 限制」错配。

> **线上高频“半成品”盲区**：很多站点已经做到了横向滚动容器 + `<thead>` + `<th>` + `<tbody>`，但仍普遍漏掉 3 处关键语义——① 缺少 `<caption>`（标题只写在外部 `<h2>` 里未与表格绑定）；② 列头 `<th>` 缺 `scope="col"`；③ 首列产品名/属性名仍是普通 `<td>` 而非 `<th scope="row">`。

**HTML 标签规范改造对照：**

| 表格元素 | 常见低语义写法 | 推荐语义化写法 |
|---|---|---|
| 表格标题 | 外部 `<p><strong>`（未绑定表格） | `<caption>`（上方已有可见 `<h2>` 时可加 `.sr-only` 防视觉重复） |
| 表头区域 | 普通 `<tr>` | `<thead><tr>` |
| 列标题 | `<td><strong>` 或无属性 `<th>` | `<th scope="col">` |
| 行标题（产品名 / 对比维度） | `<td>` 或 `<td><strong>` | `<th scope="row">` |
| 数据主体区域 | 散落 `<tr>` | `<tbody>` |
| 普通数据格 | `<td>` | `<td>` |

**Before（仅靠样式让人眼看懂）vs After（原生 SSR + 完整语义，可直接作为 CMS / Markdown 表格组件输出模板）：**

```html
<!-- Before：缺少 thead / tbody / caption / scope，机器难以可靠绑定行列主体 -->
<table>
  <tr>
    <td><strong>Tool</strong></td>
    <td><strong>US Pricing</strong></td>
    <td><strong>Export Limits</strong></td>
  </tr>
  <tr>
    <td>Acme Workspace</td>
    <td>Free; Pro $16/mo</td>
    <td>PPTX included on free plan</td>
  </tr>
</table>
```

```html
<!-- After：外层保留原生滚动容器，表格补齐 caption + thead/tbody + scope="col|row" -->
<div class="table-scroll">
  <table>
    <caption class="sr-only">AI Presentation Makers Pricing and Export Comparison</caption>
    <thead>
      <tr>
        <th scope="col">Tool</th>
        <th scope="col">US Pricing</th>
        <th scope="col">Export Limits</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Acme Workspace</th>
        <td>Free; Pro $16/mo</td>
        <td>PPTX included on free plan</td>
      </tr>
    </tbody>
  </table>
</div>
```

*(前端样式提示：通过 CSS 将 `th[scope="row"]` 的对齐与字重与现有视觉对齐，并用 `overflow-x: auto` 包裹原生 `<table>`，避免移动端把表格拆成无语义的 `<div>` 卡片导致行列关系丢失。)*

**给研发的落地需求分级（可直接拆成 `Semantic HTML Table Optimization for GEO` 需求单）：**

| 优先级 | 工程改造项 |
|---|---|
| **P0** | CMS 编辑器 / Markdown 渲染器支持表头行与表头列，自动输出 `<thead>`、`<tbody>`、`<th>` 及 `scope="col"` / `scope="row"`；首包 SSR/SSG HTML 包含完整表格数据 |
| **P1** | 支持配置 `<caption>`；移动端保留原生 `<table>` DOM + 横向滚动；批量扫描存量对比文修正不规范表格；校验 HTML 转 Markdown 后表头与数据列精准对齐 |
| **P2** | 含多层分组表头的复杂数据表支持 `id` + `headers` 关联（常规对比表尽量避免复杂 `colspan`/`rowspan`） |

**4 条验收标准与灰度验证：**
1. 关闭浏览器 JavaScript 后，首包 HTML 仍包含完整表格数据；
2. 去掉全部 CSS 后，仍能清晰分辨列标题、行标题与对应数值；
3. 经常见爬虫管线转成 Markdown 后，表头与每一行数据精准对应不串列；
4. 改造前后页面视觉效果一致，移动端无撑破布局。
- **推荐灰度范围**：优先挑一批高意图 `Best`、`Alternatives`、`VS` 文章先行改造，对照观察 AI 问答引擎的数据抽取准确率与品牌引用率变化，再全站推开。

---

## 3. 多产线页面收口与内容协作架构

当网站同时存在“高定制营销页”“标准化功能/博客页”“批量 pSEO 页”“帮助中心文档”时，推荐按职责分层生产、统一收口到同一主域名下索引：

| 页面形态 | 推荐生产方式 | 为什么这样分（WHY） |
|---|---|---|
| **高定制首页 / 核心 Landing Page** | 前端仓库独立 SSR/SSG 项目（与登录态重业务解耦） | 支持复杂视觉、首屏交互组件与极速 LCP，且营销高频改版不拖垮主产品代码 |
| **80% 标准化 Feature / Blog 页** | **Headless CMS 或 Git Markdown 审稿流** + 统一页面模板 | 内部运营与外部写手按固定 Schema 提 PR/草稿，审核后原子发布；配合[全站关键词映射总表](templates/keyword-sheet-template.md)管死「URL + 主词唯一 + TDK」 |
| **活动页 / 独立服务挂载** | 统一边缘网关 / 反向代理路由表 | 把对外规范路径与底层部署解耦，切换上游实现不改已收录 URL |
| **帮助中心（`/docs/`）** | 成熟 SSR 文档引擎通过反向代理挂到主域 `/docs/` | 吃主站权重并反哺长尾搜索流量；遵守上文缺译文规范，避免把未登录文档站直接暴露高成本无鉴权 LLM 问答接口防刷算力 |

### 3.1 技术 SEO 推进顺序与多源发布所有权台账（研发协作防内耗）

1. **先收白名单，再优性能**：不要花两周时间给准备 `noindex` 的登录态/私有工作区页面优化 LCP；先锁定“可索引公开路由白名单”，再按**「首页单独治 + 其余页面在模板层一次性解决共性问题」**推进。运营向研发提技术 SEO 需求时，把零散发现攒成**单次按 P0/P1 分级的带解法体检报告**（`问题位置 + 截图 | 影响原因 | 建议修改方案`），远比每天零散甩链接高效。
2. **多内容源并存时的 URL 所有权发布清单**：当主站代码、Headless CMS 与独立活动页（如 `/campaign/`）共用同一域名时，必须维护一张统一的发布所有权清单：
   - 必填 5 列：**`公开路径 | 当前内容源 | 接管状态（Legacy / Migrated）| 已发布版本号 | 是否纳入 Sitemap`**；
   - 切换上游前后端同址核对正文、canonical 与状态码；迁移期**只有显式标记为未接管的 URL 才允许回落读旧源**，绝不靠“报错自动回退旧源”掩盖新内容源故障。
3. **草稿 V2 与线上 V1 隔离 + 异步译文防覆盖**：CMS 必须严格隔离已发布版本（V1）与编辑中草稿（V2），且后台异步机器翻译任务返回时，若检测到人工已修改目标语种译文，**必须拒绝覆盖人工版本**（详见 [09｜发布前检查](09-prepublish-checklist.md)）。

---

## 4. 一线实战踩过的 12 个技术 SEO 大坑

1. **移动端 LCP 飙到 20s–60s**：首页或游客模式加载了巨量未拆包 JS，外加“登录态检查 → 跳转默认工作区 → 跳转默认语言”多轮重定向，在移动爬虫眼里等同“页面不可用”。
2. **TDK 渲染跑出 `<head>` 或整页 CSR**：前端框架水合顺序出错导致 `<title>` 没落进 `<head>`，或因首屏全页等待登录态 Loading 导致连 `<h1>` 都是 CSR，Google 抓到空白骨架。
3. **测试子域名与预览链接外泄被收录**：`staging.example.com` 或预览 URL 未加鉴权/`noindex`，被爬虫抓走并与正式站形成重复内容。
4. **跨域/跨目录迁移漏改“五件套”**：页面虽迁到新路径，但 `canonical`、`hreflang`、`og:url`、JSON-LD 里的 `url` 和正文内链全指回老域，甚至出现新路径 307 跳回老域的死循环。
5. **游客模式子路由与法务页 Canonical 全指首页**：导致所有公开模板页、功能子页全部被 Google 合并进首页，永远无法独立收录。
6. **把前端编译产物或动态资源提交进 Sitemap**：每次发版哈希变化，直接制造上千条 404 刷爆 GSC 报错（正确做法是从 Sitemap 源头排除，绝不要用 `robots.txt` 封禁渲染 JS/CSS）。
7. **下线页面只改了状态码，没清 6 处入口**：下线旧目录后，必须同步清理①首页底部内链 ②Related/Explore More 推荐组件 ③Header 导航 ④Footer ⑤正文超链接 ⑥Sitemap，否则站内遍地死链。
8. **CMS 组件脱离 SEO 语义**：后台做了 H1/H2/H3 选择器但前端没消费；误用全局共享块导致全站底部文案一模一样；推荐卡片不支持配 `<a href>` 沦为死图；Footer 固定标题误用 `<h2>`。
9. **从富文本文档复制粘贴带入脏格式与旧域母模板**：把段落序号粘进图片 `alt`；换域名后没洗干净母模板里的旧域内链，导致之后每复刻一页都持续带毒。
10. **旧代理路径与主站合并产生“一文双 URL”**：独立构建路径（如 `/pages/xxx/`）合并进主站 `/{product}/features/xxx/` 后，两套 URL 同时在 Sitemap 被抓——合并稳定后必须将旧路径单跳 301 到新路径（或 `noindex`）并移出 Sitemap。
11. **盲信单一自动审计工具误报**：自动化爬虫工具偶发误报 Canonical/Meta 缺失或误判正常图片复用；排查必须以 **Chrome DevTools / 查看网页源代码 + Lighthouse + GSC URL Inspection 实时测试** 交叉验证。
12. **多语言未定稿就先批量翻译**：改一处原文返工 N 种语言；纪律永远是**先把默认英文版彻底改透、Audit 全绿，再按 5 步顺序上线其他语种**。

---

← 上一章：[06｜导航架构、内链引导与外链建设](06-linking-and-authority.md) · [返回目录](../README.md) · 下一章：[08｜数据埋点、收录治理与 Money Page 归因闭环](08-measurement-and-indexing.md) →
