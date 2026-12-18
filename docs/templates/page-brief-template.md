# SEO 页面创作 Brief 模板

> 动笔或交给 AI / 外部写手之前，先填完这份 1 页 Brief。**没有明确主词、搜索意图、页型归属与可核验信息增量的页面，不要开工。**

## 1. 基础定位（防撞词 & 锁意图）

- **Primary Keyword（唯一主词）**：`________________`
- **Secondary Cluster（5–10 个次词）**：`________________`
- **Target Market & Locale**：`US / en`（统一 BCP-47 语种码；默认英文版彻底定稿后再翻译其他语种）
- **Search Intent**：`Transactional（工具/落地页） / Commercial（对比/替代/榜单） / Informational（深度教程） / Navigational（品牌）`
- **Page Type**：`Feature / Tool / Use Case / Alternative Listicle / Single-Competitor Review / Best Listicle / Comparison / Pricing / Case Study`
- **Target URL Slug（统一目录树、小写连字符、末尾 `/`、不带年份）**：
  - 规范示例：`/{product}/tools/{slug}/`、`/{product}/features/{slug}/`、`/{product}/use-cases/{slug}/`、`/blog/{slug}/`
  - 本页路径：`/________________/`
- **Keyword Uniqueness Check**：已在 [全站关键词映射总表](keyword-sheet-template.md) 核对「意图簇 × 市场/语言 → 首选 URL」无冲突（`[ ] 是`）

## 2. TDK 与 H1 草案（严格对齐 [03｜TDK 规范](../03-tdk-and-onpage.md)）

- **SEO Title (`<title>`, 英文参考 ≤ 60 字符 / 桌面约 600px 宽，短而完整即可，主词靠前，英文半角标点)**：
  - Feature / Tool / Use Case 页必须用 `A | Brand` 或 `A: B | Brand`（主首页品牌在前 `Brand | 一句话品类`）
  - 草案：`________________`
- **Meta Description (英文参考 145–160 字符，含主词 + 具体结果 + 软 CTA)**：
  - 草案：`________________`
- **H1（简短贴主词，短落地页可与 `<title>` 核心短语自然一致，长博客建议更精炼）**：
  - 草案：`________________`
- **OG Image（1200×630 px，单张 < 300KB，仅用于封面图字段与 `og:image`，不重复插正文首行）**：`________________`

## 3. 目标市场 SERP 调研（70% 人有我有）

- **SERP Top 10 页型占比（调研日期：`YYYY-MM-DD`）**：`__ 个产品/工具落地页 / __ 个榜单对比博客 / __ 个 UGC 论坛`
- **核心对标 URL（优先选低 DR 排名靠前页，至少 3 个）**：
  1. `https://...`（估算 DR __，核心亮点：____）
  2. `https://...`（估算 DR __，核心亮点：____）
  3. `https://...`（估算 DR __，核心亮点：____）
- **篇幅预期**：
  - Alternative / Comparison / Guide 博客：完整答透共同问题 + 信息增量（英文通常 ≥ 1,000 词，绝不注水）
  - Tool / Feature / Use Case 落地页：首屏可用、步骤推荐 3 步（最多不超过 4 步）、表述精炼
- **必覆盖核心 H2 骨架**：
  - `H2: ...`
  - `H2: ...`
  - `H2: ...`

## 4. 30% 信息增量规划（人有我优 / 人无我有）

- **差异化卖点 / 独有能力（排在 Features 第一排最前面）**：`________________`
- **真实证据清单（严禁编造）**：
  - [ ] 自家产品真实操作截图（素材库编号/路径，配与 `<html lang>` 一致的 `alt`）
  - [ ] 竞品官网价格与核对日期（`YYYY-MM-DD`）
  - [ ] 实测记录（日期、版本/套餐、测试环境、输入、关键设置、原始输出与局限性）
  - [ ] 第三方用户评价（Reddit / Trustpilot / G2 可点击来源）
- **新增子话题 / FAQ（来自 PAA / Reddit / Bing Fan-out）**：
  1. `________________`
  2. `________________`
  3. `________________`

## 5. 转化、埋点与内链规划

- **首屏 / 文中 CTA 与转化埋点**：`cta_click` → `cta_type`: `________________` / `entry`: `________________`
- **出站内链（≥ 3 条，至少 1 条指功能/工具/定价转化页）**：
  1. 功能/工具/定价页：`[描述性锚文本](/path/)`
  2. 同类页 B1：`[描述性锚文本](/path/)`（**上线当天回 B1 补回链**）
  3. 同类页 B2：`[描述性锚文本](/path/)`（**上线当天回 B2 补回链**）
- **上线前必过**：完整跑通 [09｜发布前 / 发布后红线 Checklist](../09-prepublish-checklist.md)（英文半角标点、事实价格与实测留痕、0 Schema Error、SSR 无 JS 可读、移动端 390px 验收）。

---

← 返回章节：[05｜页面规划、内容创作 SOP 与 pSEO](../05-content-and-pseo.md) · [返回目录](../../README.md) · 门禁：[09｜发布前红线 Checklist](../09-prepublish-checklist.md) →
