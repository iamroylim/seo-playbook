# 全站关键词与页面唯一映射总表（模板）

> **使用铁律**：所有产品线、内部运营、外部写手与 AI 产线共用一张总表。**动笔前先查 `Target URL` 与 `Existing URL` 列**——按 `意图簇 × 市场/语言 → 首选 URL` 锁定唯一归属，杜绝站内互抢排名（Keyword Cannibalization）。
>
> **实操提示**：复制到 Google Sheets / Excel / Notion 表格后，请**冻结首行与前两列**；下表中的搜索量、KD 与 DR 均为**教学示例数据**，实操时请替换为实时调研快照。

| Primary Keyword (主词) | Market / Locale | Target URL (规范目标路径) | Existing URL (旧页/冲突页) | Cluster Keywords (~5–10 次词) | Search Intent | Page Type | US SV (示例) | Global SV (示例) | KD (示例) | Low-DR Benchmark URL (美区 Top 10 低 DR 样本) | Conversion Fit | Priority | Status | Owner | SERP Sample Date | Data Source | Merge / Split Rationale & Notes |
|---|---|---|---|---|---|---|---:|---:|---:|---|---|---|---|---|---|---|---|
| `ai product demo video generator` | `US / en` | `/studio/tools/ai-product-demo-video-generator/` | — | `saas demo video maker`, `product walkthrough video ai`, ... | Transactional | Tool | 1,900 | 4,600 | 22 | `https://niche-video.example.com/demo-maker` (DR 34) | High | P0 | Live | Ops A | `2026-04-10` | Ahrefs + US SERP | 蓝海垂直工具词，避开红海大词 `ai video generator`（KD 78） |
| `best tool-x alternatives` | `US / en` | `/blog/tool-x-alternatives/` | — | `tool-x competitors`, `free alternative to tool-x`, ... | Commercial | Alternative Blog | 4,400 | 9,800 | 32 | `https://small-saas.example.org/blog/tool-x-alt` (DR 38) | High | P0 | Drafting | Ops B | `2026-04-10` | Ahrefs + US SERP | 商业意图强，重点补核对日期的官网价格表与 Reddit/G2 评价 |
| `build live streaming app` | `US / en` | `/code/use-cases/live-streaming-app/` | `/blog/how-to-build-live-app/` | `live streaming app builder`, `no code live stream app`, ... | Transactional | Use Case | 800 | 2,100 | 18 | `https://app-kit.example.net/live-stream` (DR 31) | High | P1 | Todo | Ops A | `2026-04-12` | DataForSEO + US SERP | SERP 前 10 多为落地页，建 Use Case 承接；旧博客保留做教程并内链导入 |
| `ai workspace for hr teams` | `US / en` | `/workspace/use-cases/hr-teams/` | — | `best ai tool for hr`, `hr workflow automation`, ... | Commercial | Use Case | 1,100 | 1,600 | 24 | `https://hr-stack.example.com/ai-workspace` (DR 35) | Medium | P1 | Todo | Ops C | `2026-04-12` | GSC + US SERP | 横向按 `[行业/职能]` 扩展，先跑通 3–5 个样板再放量 |

---

## 字段填写说明

1. **Primary Keyword（主词）**：同一搜索意图词簇中美区搜索量最大、表达最自然的词。两个候选词在目标市场 SERP 前 10 有 **≥ 5 个相同结果**时，合并为同一行，并在 `Merge / Split Rationale` 记录原因。
2. **Market / Locale**：使用标准 BCP-47 语种码（如 `US / en`、`MX / es`、`BR / pt-BR`），与 [07｜Technical SEO](../07-technical-seo.md) 的 `hreflang` 保持一致。
3. **Target URL & Existing URL**：统一沿用 [02｜URL 架构](../02-architecture-and-domains.md)（`/{product}/{features|tools|use-cases}/{slug}/`、`/blog/{slug}/`、`/pricing/`、`/docs/{slug}/`，小写连字符、统一尾部 `/`、不带年份）；若站内已有旧页覆盖相近词，填在 `Existing URL` 并注明是合并 301、保留互链还是拆分意图。
4. **Low-DR Benchmark URL**：优先记下目标市场 Top 10 中 **DR 低于我方（如 DR < 50）** 的页面——DR 是第三方估算参考，低 DR 进前 10 说明该词具备“靠内容与意图匹配突围”的调研价值，适合作为“先抄再超”的首要解剖样本。
5. **Conversion Fit**：只填 `High` / `Medium` / `Low`，不编造伪精确打分；上线后按 GA4/产品埋点的真实注册与付费转化校准。
6. **SERP Sample Date & Data Source**：记录调研日期（`YYYY-MM-DD`）与数据来源（如 `Ahrefs`、`DataForSEO`、`GSC`、`Google Trends`），方便半年后复盘 SERP 页型是否发生变化。

---

← 返回章节：[04｜关键词调研与蓝海挖掘](../04-keyword-research.md) · [返回目录](../../README.md) · 下一模板：[SEO 页面创作 Brief 模板](page-brief-template.md) →
