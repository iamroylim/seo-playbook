# 02｜多产品架构、Entity 树与域名策略

多产品线或平台型 SaaS 最容易在早期埋下架构债：每个新产品随手开一个独立域名或子域，URL 规则各写各的、外链各买各的、主站空空如也，后期合并迁移成本极高。

<p align="center">
  <img src="assets/02-domain-architecture.svg" alt="多产品 Entity 架构与 URL 迁移分流图" width="960" />
</p>

---

## 1. 全站唯一 URL 结构真源（Single Source of Truth）

在建站第 1 天先定好全站统一的 URL 树，后续的导航、内链、Sitemap、埋点 Pattern、关键词映射表全部对齐这一棵树。以下以虚构多产品 AI 套件 **`Acme AI`**（使用 RFC 2606 保留示例域 `example.com` / `example.org`）为标准范例：

```text
https://www.example.com/                           主品牌首页（平台定位 + 子产品矩阵入口）
https://www.example.com/{product}/                 子产品支柱页（如 /workspace/ /code/ /studio/）
https://www.example.com/{product}/features/{slug}/ 产品核心功能页（Top 3-5 亮点功能）
https://www.example.com/{product}/tools/{slug}/    SEO 获客小工具页（单点高频操作意图）
https://www.example.com/{product}/models/{slug}/   AI 模型聚合页与模型详情页（AI 产品一等页面）
https://www.example.com/{product}/use-cases/{slug}/ 行业/角色/场景页（统一命名，不与 solutions 混用）
https://www.example.com/{product}/blog/{slug}/     子产品垂类博客（可选：跨垂类多产线按 Silo 隔离时启用）
https://www.example.com/blog/{slug}/               全站 / 平台级博客（Alternative / Best / Comparison / Guide）
https://www.example.com/pricing/                   统一定价页
https://www.example.com/docs/{slug}/               帮助中心（主域反向代理挂载）

https://app.example.com/                           产品应用 / 工作台（登录态，非 SEO 主战场）
https://play.example.org/                          独立泛娱乐子站（不同 ICP，独立 Entity 隔离，自带独立 /blog/）
```

*(单产品站点可省略 `{product}` 一层，直接使用 `/features/{slug}/`、`/tools/{slug}/`、`/use-cases/{slug}/`；多产品站点统一采用带 `{product}` 前缀的结构，避免不同产品抢路径。多语言站点默认主语 `en` 落在无前缀根路径 `/`，其余已发布语种加小写 BCP-47 前缀，如 `/es/...`、`/pt-br/...`，详见 [07｜多语言与 hreflang](07-technical-seo.md)。)*

### 1.1 多产品博客怎么放：全站统一 `/blog/` vs 子产品筒仓 `/{product}/blog/`

多产品线团队最容易在博客目录上摇摆——到底全站只放一个 `/blog/{slug}/`，还是每个子产品下面各自放 `/{product}/blog/{slug}/`？这两种都是业界正规架构，按**垂类跨度与团队边界**二选一即可：

| 模式 | URL 形态 | 适用场景 | 优势 | 必须守住的防坑纪律 |
|---|---|---|---|---|
| **模式 A：全站统一博客** | `www.example.com/blog/{slug}/` | 子产品同属一个大垂类、强耦合、跨产品文章多、由统一团队运营 | URL 最短；天然强制全站 Slug 唯一防抢词；产品改名/合并不用动博客 URL；列表页持续活跃不冷清 | 靠 Category/标签分产线（动态筛选参数如 `?tag=` 设 `noindex`），正文内链与 CTA 精准导流回对应 `/{product}/`；埋点用文章元数据 `product_line` 拆产线转化 |
| **模式 B：子产品内容筒仓（Topical Silo）** | `www.example.com/{product}/blog/{slug}/`<br>（根级 `/blog/` 或 `/guides/` 放平台级文章） | 同主域下多条子产线**跨不同垂类**（如办公协作 / AI 编程 / 视频创意），各自独立运营排期、独立接 CMS/发布流 | 目录树与子 Entity 强绑定，主题筒仓清晰；GSC 与 GA4 按 `/{product}/blog/` 路径前缀即可直切单产线盘子 | ① **目录名上线即锁死**：子产品改名会触发整批博客 1:1 301 与 canonical 迁移，切忌用临时项目代号；<br>② **目录分开 ≠ 不会抢词**：同一主域下依然必须共用**全站主词唯一查重表**，严禁 `/workspace/blog/best-ai-agents/` 与 `/code/blog/best-ai-agents/` 互抢；<br>③ **跨产品/母品牌文章归口根级**，不要硬塞进单个子产品下 |
| **独立域名多品牌** | `brand-a.example/blog/{slug}/`<br>`play.example.org/blog/{slug}/` | 客群/ICP 不同或品牌独立的站点 | 各独立域名在 Google 眼里本身就是独立站点（独立 Entity、GSC、Sitemap），每个独立 SEO 域名各自维护 1 套 `/blog/` | 避免在不同独立域名间批量搬运雷同文章造成跨站重复内容 |

> **一句话选型口诀**：产线同属一个垂类、强耦合 → 优先**全站统一 `/blog/{slug}/`**；同主域下多产线跨不同垂类且分团队自治 → 用 **`/{product}/blog/{slug}/`**，同时全站死守「同一主词全域唯一」的查重闸门。

---

## 2. 子目录 vs 子域名：按 Entity 与运维成本决策

不要把“子域名一定隔离、子目录一定暴涨”当成死教条——Google 并未保证子域永远等同全新站点，而是会结合链接和站点关系综合判断。实战中真正的工程决策依据是 **Entity 一致性、导航/内链统一性、数据归因与运维成本**：

1. **优先放主域子目录（`/workspace/`、`/code/`、`/studio/`）的情况**：
   - 多个子产品共享同一主品牌 Entity、同一目标 ICP（如均服务于 B 端团队/开发者）；
   - 需要共用统一 Header/Footer 导航、跨产品内链互通、同一套分析口径与主站信任信号，避免每个新产品重复经历新站抓取与信任爬坡。
2. **应保留独立子域或独立域（如 `play.example.org`）的情况**：
   - 客群与主题显著割裂（例如主站主打 To B 生产力平台，而某个子产品是 To C 泛娱乐小游戏）；强行塞进主域导航既破坏 B 端品牌心智，也限制娱乐向内容的发挥；
   - 或应用层本身是重登录态工作台（如 `app.example.com`），与公开营销官网解耦部署更安全；
   - **子域连坐风险提示（Subdomain Blast Radius）**：不要误以为把高风险重 UGC 或实验性批量页放到 `sub.example.com` 就与 `www.example.com` 绝对隔离——同一根域下子域触发严重垃圾内容治理时仍可能波及根域信誉；真正需要风险与主题物理隔离的业务，应使用**独立根域名**（如 `play.example.org`）。

### 2.1 主题所有权表与防主题污染（先画边界，再挖词）

多产品共用同一主域前，必须先划清目录主题归属并把无关方向标为 `Zero`（直接拒写）：
- **母品牌首页防主题污染**：首页只承担「主品牌词 + 1 个平台级品类词」，绝不把某个窄工具词（如单点视频生成、单一模型页）硬扛到母站首页，避免把平台讲成单一小工具；
- **目录边界互不越界**：共享平台能力页不抢子产品核心功能词；跨产品工作流页只写“必须两个子产品协作才能交付的结果”；指南博客只回答问题，不与交易型 Tool / Use Case 抢同一意图簇；纯产品操作 FAQ 若非面向搜索需求，留在应用域并设 `noindex`；
- **主题相关度评级（`High / Medium / Zero`）**：提前把消费级泛娱乐聊天、无关硬件、纯大模型刷榜栏目等标为 `Zero` 写入淘汰红线，省下无意义的写稿与工程排期。

---

## 3. 同一产品的双形态分工：应用入口 vs 主域产品支柱页

当应用工作台独立部署在 `app.example.com`（或 `workspace.example.com`），而公开 SEO 介绍页落在 `www.example.com/workspace/` 时，**绝不能把两页文案写成一模一样**，否则会造成重复内容与内部抢词：

| 维度 | 应用入口页（如 `app.example.com/`） | 主域子产品支柱页（如 `www.example.com/workspace/`） |
|---|---|---|
| **角色定位** | 直接进入工作台 / 游客模式体验 / 独立投放落地页 | 主品牌生态内的 **子 Entity Pillar 页（One-Page）** |
| **内容重点** | **只讲自身**：立即开始任务、快速进入工具，不铺陈兄弟产品 | **讲生态分工与跨产品协同**：我在 `Acme AI` 平台中承担什么角色，如何与 Code / Studio 串联工作流（配齐“品牌关系 / 产品分工 / 协作案例”三个模块） |
| **承接词类** | 独立产品登录与品牌直达词 | `母品牌 + 子产品` 组合导航词，并作为下级 `/features`、`/tools`、`/use-cases` 的内链父节点 |

---

## 4. 域名迁移、改版与降权止损：三类场景精准处置

很多团队在换域名或治理历史低质内容时容易走极端——要么盲目整站 301 把垃圾页全搬去新站，要么误以为“任何域名迁移都不能 301”白白丢掉老站权重。**正确做法是严格区分三种场景**：

| 场景 | 标准处置方案 | 核心要点与官方依据 |
|---|---|---|
| **1. 健康站点换域 / 目录合并**（老站内容健康、有稳定自然流量） | **必须做逐 URL 单跳 `301/308` 映射** | 按 [Google 网站迁移指南](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes) 将每个旧 URL 单跳重定向至语义等价的新 URL；同步更新全站 canonical、hreflang、内链、Sitemap，并在 GSC 提交 Change of Address（同域改目录只需更新 Sitemap 并监控）。 |
| **2. 页面永久移除且无等价替代**（下线废页、无价值空壳页） | **直接返回 `404` 或 `410 Gone`** | 绝不要为了“避免 404”把大批无关旧页全部 301 指向首页（Google 会将其视为 Soft 404）。若旧页仍需向广告投放或已有外链访问者开放展示，才使用 **`200 + noindex`** 并移出 Sitemap。 |
| **3. 疑似遭受惩罚 / 算法大幅降权后的治理或重启** | **先查根因，再精准隔离，不盲目迁移垃圾页** | ① 第一时间查 GSC **Manual Actions（手动处置）** 与近期技术变更（robots / canonical / 性能 / 误改版）；**若确实存在手动处置，彻底整改后在 GSC 提交复审请求（Reconsideration Request）**；<br>② 定位违规或低质源头（如大批空壳页、意图错配页）彻底清理；<br>③ 若确需启用全新干净域名重启：仅迁移经人工重写达标的核心优质页，老域上的低质垃圾页**绝不批量 301 到新域**（老域保留访问页加 `noindex` + 撤 Sitemap，废页直接 `404/410`；退索引期间**不要先在老域 `robots.txt` 里 `Disallow: /`**，否则爬虫读不到 `noindex`/`410`）。 |

> [!CAUTION]
> **关于跨站跳转与新域残余旧链的合规红线**：
> 1. 从公开官网（`www.example.com`）跳往应用登录或工作台（`app.example.com`），**应保留正常的 `<a href>` 链接**（保证右键新开、键盘无障碍访问、不触发浏览器拦截弹窗）。严禁用 `button + window.open` 刻意对搜索引擎隐藏用户可见的跳转关系；若确需在跨站链接上弱化权重传递，使用标准公开的 **`rel="nofollow noopener"`**，并确保对用户与 Googlebot 输出完全一致的 HTML。
> 2. **干净新域上线前的出站旧链审计**：迁移或重建新域时，用脚本扫描全站生成三列表 **`[当前页 URL | 锚文本 | 旧域出链]`**；若对应目标页在新域尚未上线，**对所有访客与 Googlebot 统一先降级为纯文本**，等新站页面验收上线后再批量恢复为站内链接，杜绝新功能页残留指向旧域或 404 的毒链接。

---

## 5. 首页形态选型与游客模式防 Cloaking 铁律

### 5.1 传统 Landing Page vs Workspace 游客模式
- **底层能力复杂、对话框里看不全的产品**（如全栈应用构建平台）：适合用**独立 Landing Page** 讲清架构、集成与部署，首页同时承接品牌词 + 1 个核心品类大词。
- **任务清晰、高频迭代的交互型 Agent**：首页可直接呈现 **Workspace 游客模式**（免登录浏览精选模板与输入框，点击执行消耗算力时再拉起登录，并把用户输入无缝带入登录后对话流），路径更短、转化更高；具体功能/场景词交由独立的 `/features/`、`/tools/` 单页承接。

### 5.2 登录前后动态显隐 SEO 文本（合法范式与 Cloaking 红线）
- **成熟范式**：同一工具页 URL，**未登录状态** 首屏展示可用交互工具、下方完整渲染功能说明、步骤、案例与 FAQ；**已登录状态** 自动隐藏底部营销文案与冗余导航，呈现纯净工作台。
- **⛔ 防 Cloaking（伪装）硬红线**：
  1. **未登录的真实人类访客与 Googlebot 看到的 HTML/DOM 必须 100% 一致**——严禁按 `User-Agent` 判断是否输出 SEO 文本；
  2. 严禁一进页就弹出不可关闭的全屏登录墙遮罩、却在底层塞上千字隐藏文案；
  3. 游客模式下所有可索引子路由（如 `/templates`、`/tools/...`）必须有各自独立的规范 URL 与 `self-canonical`，绝不能把所有子路由 canonical 全指回首页。

---

← 上一章：[01｜底层心法与术语速查](01-foundations.md) · [返回目录](../README.md) · 下一章：[03｜TDK、H1/H2 与品牌名露出规范](03-tdk-and-onpage.md) →
