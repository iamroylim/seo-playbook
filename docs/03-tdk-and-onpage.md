# 03｜TDK、H1/H2 与品牌名露出规范

TDK（Title / Description / Keywords）和 Heading 层级看似基础，却是团队里最常出现口径打架、把意图写偏、或者上线后才发现被 Google 截断改写的地方。本章讲清**精确规范、好坏对照以及 6 个底层 WHY**。

<p align="center">
  <img src="assets/03-serp-tdk-anatomy.svg" alt="Google SERP 预览解剖与 TDK 好坏对照" width="960" />
</p>

---

## 1. 先分清三者的角色：`<title>`、`H1` 与 `og:title`

| 字段 | 展示位置 | 核心目标 | 写法特点 |
|---|---|---|---|
| **SEO Title (`<title>`)** | Google 搜索结果页（SERP） | **准确匹配查询意图 + 吸引点击（CTR）** | 主词靠前、表达具体结果或卖点、英文参考 ≤ 60 字符（桌面约 600px 宽） |
| **页面主标题 (`H1`)** | 页面首屏视觉大标题 | **让进站用户 3 秒确认来对地方** | Feature/Tool 页须简短清爽（不受长句撑爆 Hero 排版）；短页 Title 与 H1 自然一致完全可以，不必为了“不同”硬改别扭 |
| **分享标题 (`og:title`)** | X / Slack / 微信等社交分享卡片 | **社媒点击与品牌识别一致** | 与 `<title>` 一致或更精简；若模板自动给 `<title>` 拼 `\| Brand`，注意同步策略保持一致 |

---

## 2. 全页面类型 TDK 与品牌名露出矩阵

> **统一格式约定（英文可索引营销页）**：分隔符全站统一用英文半角竖线 `|`（连字符 `-` 只用在句子或复合词内部），冒号 `:` 与引号均用英文半角输入法；字符数（Title ≤ 60、Description 145–160）为**英文编辑参考上限**（短而完整的标题如 37 字符完全可以发布，不是必须凑满 50 字符）。

| 页面类型 | `<title>` 规范句式与品牌名位置 | 可用示例 | Description 规范（英文参考 145–160 字符） | H1 与首屏要点 |
|---|---|---|---|---|
| **主品牌首页** (`/`) | **品牌名在前**：`Brand \| 一句话品类定位` | `Acme AI \| AI Platform for Teams and Agents` | 说明“你是谁 + 适合谁 + 解决什么问题”，不堆词 | 全站唯一允许「品牌词 + 1 个核心品类大词」双承载的页面；禁止只写抽象口号不带品类词 |
| **主域子产品支柱页** (`/{product}/`) | `SubBrand \| 生态角色 in MainBrand` | `Acme Workspace \| Collaboration Hub in Acme AI` | 强调该产品在主品牌中的角色及跨产品协同价值 | 讲清品牌关系、分工与协同案例，不与独立应用入口页重复 |
| **应用 / 工作台入口页** (`app.example.com/`) | `品类定位 \| SubBrand` 或 `SubBrand \| 品类定位` | `AI Workspace for Teams \| Acme Workspace` | 直白传达核心能力与立即可用价值 | 旧品牌名彻底清零，首屏清晰说明归属与核心功能 |
| **Feature / Tool / Model / Use Case 页** | **主词靠前、产品名放末尾**（二选一）：<br>① `A \| Product`<br>② `A: B \| Product` | ① `Free AI Video Generator \| Acme Studio`<br>② `Turn Product Photos into Videos \| Acme Studio` | 1–2 句完整话写**具体产出、输入方式与使用边界**（如免费额度/导出限制），与实际能力完全一致；不写 `Download NOW!` 这类硬推口号 | **恰好 1 个 H1**，紧贴主词；首屏有可用输入框或明确 CTA，首段前 100 词自然出现主词 |
| **Blog / Guide / Listicle 页** | **主词靠前**；是否加 `\| Brand` 参考目标市场 SERP 前 10；分隔符统一用 `\|` | `10 Best AI Video Generators in 2026 \| Acme` | 概括评测维度、真实对比发现或读者能带走的结论，减少 Google 随意截取正文拼摘要的概率 | 可比功能页长；**Title 可带年份 `2026`，URL Slug 严禁带年份** |
| **Alternative / Comparison 页** | 明确替代/对比对象与年份（如需）：<br>`Best {X} Alternatives in 2026`<br>`{A} vs {B}: Pricing, Features & Real Tests` | `Best CapCut Alternatives for Marketing Teams (2026)`<br>`Tool A vs Tool B for AI Video Editing` | 亮明对比维度（价格核对、画质、适用团队）与核心结论，不一开始硬推自己 | 客观亮明比较对象与统一评测标准 |
| **Pricing 页** (`/pricing/`) | `Pricing \| Brand`（多产品各自有独立套餐时写 `{Product} Pricing: Plans & Limits`） | `Acme Studio Pricing: Plans and Export Limits` | 写明免费额度、套餐梯度与适用团队，绝不直接复用首页描述 | 独立 URL 承接 `{Brand} pricing` 商业搜索词 |
| **Case Study 案例页** | `{Outcome/Metric} with {Brand}: {Industry} Case Study` | `How Team X Cut Video Editing Time by 60% \| Acme Studio` | 概括客户行业、痛点、落地方案与可验证结果 | 基于真实可核验事实，严禁编造虚构客户数据 |

---

## 3. TDK 好 vs 坏真实对照表（一眼避开 6 大高频翻车）

| 页面类型 | ❌ 较差写法 | ✅ 可用写法 | 为什么差（核心问题） |
|---|---|---|---|
| **工具页 Title** | `Best Free AI Video Generator, AI Video Maker 2026 \| Acme Studio \| Acme AI` | `AI Video Generator: Turn Photos into Clips \| Acme Studio` | ① `Best` 把工具意图篡改成了榜单意图；② 堆砌同义词触发 Google 改写；③ 重复拼双品牌且超 600px 被截断 |
| **主品牌首页 Title** | `The Future of Work Starts Here` | `Acme AI \| AI Platform for Teams and Agents` | 既没有品牌名，也没有任何品类词，搜索用户与引擎都看不懂你是做什么的 |
| **工具页 Description** | `The best AI video solution for everyone. Fast, easy, free! Download NOW!!!` | `Upload a product photo, preview a 1080p clip in seconds, and check free export limits before signing up.` | 假大空 + 硬推口号 + 不说具体产出与限制，CTR 低且容易误导用户跳出 |
| **Blog Title 与 URL** | URL: `/blog/best-ai-video-generators-2026/`<br>Title: `Best AI Video Generators 2026` | URL: `/blog/best-ai-video-generators/`<br>Title: `10 Best AI Video Generators in 2026` | 年份写进 URL 后，跨年更新要么顶着旧年份掉点击，要么改 URL 做 301 |
| **多产品 Pricing 页** | 3 个产品全复用同一条 `Pricing \| Acme` | `Acme Code Pricing: Free Tier & Team Plans` | 全站重复 Title，无法区分不同产品线套餐搜索意图 |
| **符号与排版污染** | `AI Video Generator：Make Videos｜Acme — The #1 Tool` | `AI Video Generator: Make Videos \| Acme Studio` | 混用中文全角冒号/竖线，且带无依据的 `#1` 夸大宣称 |

---

## 4. 为什么这样定 TDK？（6 大底层 WHY）

1. **为什么首页品牌名在前，而 Feature / Tool 页品牌名放末尾？**
   - 搜功能/工具页的用户是在找**任务解法**而不是找你的品牌；把主词放在前 30 个字符内，用户在手机和桌面 SERP 扫一眼就能确认匹配，绝不会被 600px 截断吃掉主词；末尾的 `| Product` 起到品牌信任背书作用。
   - 首页则主要承接品牌导航搜索，品牌名前置让用户 0.5 秒确认官方入口。
2. **为什么品牌名 ≠ “天然排第一”？（附新子品牌/更名 3 步抢第 1 实操）**
   - 如果品牌名本身是常见英文通用词（如 `Spark`、`Focus`、`Flow`），单搜该词面对的是海量词典、维基与老牌大站，自然排名极难第一。策略上需要用「母品牌 + 子产品」或「品牌 + 品类」组合词（如 `Acme Flow`、`Flow AI`）建立清晰实体关联，并用品牌词付费搜索守住官方入口。
   - **新子品牌 / 更名后快速把 `{MainBrand} {SubBrand}` 推到第 1 的 3 步法**：
     1. 在目标支柱页的 Title、Description 与**首屏第一段**显式写出归属定义句（`{SubBrand} is the {category} by {MainBrand}...`），上线后立即在 GSC 触发重抓；
     2. 把主站导航、卡片、Footer 里的旧品牌名彻底清零，避免新旧名称并存导致实体分裂；
     3. 在官方发布渠道、社媒主页与合作伙伴页统一使用一致的品牌组合词提及。
3. **为什么严禁在工具页 Title 顺手加 `Best` 或改词形？**
   - 一词之差会直接改变搜索意图归类：`AI Video Generator` 是交易工具页，加上 `Best` 就变成商业对比榜单页；同理 `model x` 与 `model x api` 对应两群完全不同的用户，不可混写。
4. **为什么截断本质看像素宽，而不是死磕字数？**
   - Google 桌面端 Title 显示上限约 **580–600px**（大写的 `W/M` 占宽远大于 `i/l`），Description 约 920px。控制英文 Title ≤ 60 字符、Description 145–160 字符（CMS 硬上限建议设 170 防超长失控），只是为了让文案大概率完整露出；**如果 `<title>` 过度堆词、不匹配正文或过长，Google 可能自动改写标题链接（例如采用 `H1`、页面显著标题或站内锚文本）**（参见 [Google Title Links 文档](https://developers.google.com/search/docs/appearance/title-link)）。
5. **为什么 Google 不看 `<meta name="keywords">`，但系统必须锁死“页面主词”？**
   - Google 早已忽略 `<meta name="keywords">`，写满它既不加分又容易在 Audit 里报重复词；但内部 CMS / 词表必须为每张可索引页面登记唯一的 **Primary Keyword**，它是防止多团队、多页面互抢同一个词（Keyword Cannibalization）的核心防线。
6. **为什么建议克制英文长破折号 `—`（em-dash）与空泛开篇？**
   - U+2014（`—`）本身是合法英文标点（不是中文双倍破折号 `——`），Google 也从未将其列为垃圾信号；但 LLM 生成稿件极易高频滥用 `—` 以及 `In today's fast-paced world...` 这类空泛套话。将其列为**文风检查项**（减少 em-dash、开头 100 词直接给答案），能显著提升文章自然度与专业感。

---

## 5. URL Slug 与 Heading（H1 / H2 / H3）规范

### 5.1 URL Slug 与 CMS 表单 3 条工程契约
- 全小写、英文连字符 `-`、简短直白表达主词（3–6 个词），如 `/studio/tools/ai-product-demo-video-generator/`；
- 省掉虚词（`a` / `the` / `and` / `of`）、数字 ID 和日期年份；
- **CMS / 后台研发必守的 3 条工程契约（一线高频踩坑）**：
  1. **防双重品牌尾缀**：若模板层自动拼接 `| Brand`，表单保存与渲染层必须做去重校验，杜绝拼出 `... | Acme Studio | Acme Studio`，并同步 `og:title` 拼接策略；
  2. **Slug 从主词生成且首次发布后锁定**：编辑器默认根据 `Primary Keyword` 生成 Slug，**严禁把整句长标题直接连字符化塞进 URL**；首次发布后锁定 Slug，确需改址必须走显式单跳 `301` 迁移流；
  3. **验收“TDK 写进了哪个后台”**：多内容源并存时，运营修改 TDK 后必须按 **`确认字段归属 → 保存重开 → 匿名访问生产 HTML 查 <title>`** 三步验真，避免改在未接管线上渲染的旧后台里白忙一场。
- **新概念词缺长尾词时的语义覆盖法**：若新主词太新导致第三方工具查不到下属长尾词，用**同义动作变体**（`builder / generator / creator`）配合美区 SERP Top 10 常见行业术语（Jargon）自然补齐 H2 语义覆盖。

### 5.2 Heading 层级与关键词自然布置
- **自然布置四位置**：主词自然出现在 **`Title`、`Description`、`H1`、以及正文首段前 100 词内**（不需要机械硬凑正文出现 4 次）。
- **严格树状层级（不跳级、不丢级）**：
  - 全页**恰好 1 个 `H1`**（严禁 Logo、导航或输入框占位文案占用 H1；前端禁止在复用组件中写死 `<h1>`，应由模板/CMS 显式控制）；
  - 独立章节用 **`H2`**（长文通常 4–10 节，每节直白回答一个问题，禁 `Introduction` 等空标题；严禁页脚标题误用 `<h2>`）；
  - 子卡片、步骤项、FAQ 提问用 **`H3`**，尽量不用 `H4`。
- **H2 / H3 怎么规划**：先提取美区 SERP Top 10（尤其低 DR 排名页）的共性大纲，再结合 **Google PAA**、**Reddit / Quora 高频追问**与 **Bing Webmaster AI Performance 的 grounding queries** 补充差异化子标题。

---

← 上一章：[02｜多产品架构、Entity 与域名策略](02-architecture-and-domains.md) · [返回目录](../README.md) · 下一章：[04｜关键词研究与“农村包围城市”蓝海挖词](04-keyword-research.md) →
