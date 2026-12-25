# SEO Playbook

> **AI 产品与 SaaS 实战 SEO 手册**  
> *A practical, opinionated SEO handbook for AI tools, SaaS products, and multi-product websites.*

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Chapters: 01--09](https://img.shields.io/badge/Chapters-01--09-10b981.svg)
![Templates: Ready](https://img.shields.io/badge/Templates-Keyword%20Sheet%20%2B%20Brief-6366f1.svg)
![Verified: 2026-12](https://img.shields.io/badge/Last%20Verified-2026--12-f59e0b.svg)

<p align="center">
  <img src="docs/assets/01-seo-flywheel.svg" alt="SEO 增长闭环全景图" width="960" />
</p>

---

## 30 分钟上手任务（直接拿去用）

挑一个你产品里**已经上线、最核心的功能**，按以下 3 步跑完闭环：
1. 复制 [全站关键词映射表模板](docs/templates/keyword-sheet-template.md) 到电子表格，冻结首行，按 [04｜蓝海挖词](docs/04-keyword-research.md) 锁定 1 个主词簇和 3 个低 DR 对标页；
2. 填完 [页面创作 Brief 模板](docs/templates/page-brief-template.md)，对照 [03｜TDK 规范与好坏对照](docs/03-tdk-and-onpage.md) 定好 Title、Description、H1 与 30% 信息增量；
3. 按 [07｜技术 SEO 代码片段](docs/07-technical-seo.md) 与 [09｜发布前红线 Checklist](docs/09-prepublish-checklist.md) 逐项验收上线，并在 30 天内按 [08｜归因与巡检](docs/08-measurement-and-indexing.md) 复盘。

---

## 为什么值得 Star：5 条最反常识的一线结论

1. **工具页 Title 千万别顺手加 `Best`**：`AI Video Generator` 是交易/工具意图，加上 `Best` 会立刻变成测评榜单意图，把你的工具页送去和测评博客硬碰硬。
2. **先做低竞争高转化长尾，再攻头部大词（农村包围城市）**：别按搜索量绝对值排期，按「转化意图 × 美区 Top 10 是否存在低 DR 小站」排。
3. **正常搬迁做单跳 301，但受罚垃圾页绝不整站 301**：健康改域按 Google 指南 1:1 映射保权重；但历史低质垃圾页只做 `noindex` / `404` / `410` 清理，不把问题带进干净新站。
4. **Sitemap 故障宁可保留旧快照或返回 `503`，绝不返回残缺 `200`**：同时严禁在 `robots.txt` 封禁渲染所需 JS/CSS，也不要在退索引期间先 `Disallow` 挡住爬虫读 `noindex`。
5. **周报按 `Page (URL)` 看 Money Page，而不是按词堆报表**：GSC 曝光/点击与 GA4 会话/注册是两套系统，按「页面 × 日期 × 市场」聚合对照，识别真正带来注册与付费的页面再放大投入。

> **口径说明**：本手册是面向全球英文/多语出海实战（以美区 Google SERP 为主要基准）的工程与增长判断，**不是** Google 官方排名公式。遇到具体实现以第 `07` 章生产代码、第 `09` 章发布清单与引用的 Google 官方文档为准（本版核对日期：**2026-12**）。

---

## 适合谁 / 不适合谁

- **适合**：AI 工具开发者、出海 SaaS 团队、独立开发者（Indie Hackers）、增长运营、全栈工程师。
- **不适合**：寻找黑帽/灰帽快排、批量站群农场，或纯国内百度 SEO 教程的读者。

---

## 手册目录（`docs/`）

| 章节 | 文档 | 核心内容 |
|---|---|---|
| 01 | [底层心法、术语速查与 AI Search 边界](docs/01-foundations.md) | 30 秒核心术语卡（词根/主词/词簇/意图）、系统公式、AIO 重排、务实版 AI Search/GEO 指南、10 条反常识结论 |
| 02 | [多产品架构、Entity 与域名策略](docs/02-architecture-and-domains.md) | 统一 URL 树、多产品 Entity 分工、三类迁移场景（301 / noindex / 410）、游客模式与防 Cloaking 红线 |
| 03 | [TDK、H1/H2 与品牌名露出规范](docs/03-tdk-and-onpage.md) | SERP 解剖图、全页型 TDK 矩阵、6 组好坏对照表、6 大底层 WHY、Heading 层级与文风规范 |
| 04 | [关键词研究与“农村包围城市”蓝海挖词](docs/04-keyword-research.md) | 主词 vs 词簇初筛、6 大挖词方向、三维度筛选、DR < 50 词找站→站找词循环、**零预算独立开发者免费工具盒** |
| 05 | [页面规划、内容创作 SOP 与 pSEO](docs/05-content-and-pseo.md) | 页型 ROI 金字塔、Feature / Tool / Use Case 划界、落地页 10 模块骨架、三大高 ROI 博客范本、pSEO 四步放量门禁 |
| 06 | [导航架构、内链引导与合规外链建设](docs/06-linking-and-authority.md) | 同域导航传权、反对黄页式 Footer、单页内链与双向回链、**产品驱动自然获链（Linkable Assets）** 与合规外链策略 |
| 07 | [Technical SEO 基建、生产代码与 12 大踩坑](docs/07-technical-seo.md) | 4 阶段索引管道图、**5 套可直接复制的生产代码（`<head>` / JSON-LD / `robots.txt` / 响应头 / `/docs` 反代）**、2026 Schema 政策更新与 12 大踩坑 |
| 08 | [数据埋点、收录治理与 Money Page 归因](docs/08-measurement-and-indexing.md) | GSC + GA4 + Bing AI Performance + Clarity 矩阵、通用埋点与防 `gclid` 误判、**新站 0–180 天预期与 30 天分流时间轴** |
| 09 | [SEO 页面发布前 / 发布后红线 Checklist](docs/09-prepublish-checklist.md) | 唯一发布验收入口：⛔ 一票否决红线 vs ○ 建议优化 + 上线后 T+0～T+30 巡检闭环 |
| 模板 | [全站关键词映射表模板](docs/templates/keyword-sheet-template.md) · [页面创作 Brief 模板](docs/templates/page-brief-template.md) | 复制到电子表格即可开跑的团队标准模板 |

---

## 用 Agent 处理具体页面

配套的 [`$seo-playbook`](skills/seo-playbook/SKILL.md) 可以独立安装。在要使用它的项目目录运行以下命令，把路径换成本地手册仓库的位置。

```bash
npx skills add /path/to/seo-playbook --skill seo-playbook
```

提供产品能力、目标市场和已有页面，就可以直接问。

> $seo-playbook 我们做美国英语市场，已有 /studio/tools/photo-to-video/。用户上传商品图后能预览短片，导出需订阅。photo to video maker、image to video 和 best image to video tools 应该建几页？请给出取舍、工具页 TDK 和横评文章提纲。

也可以贴出对比表的 HTML 和转换后的 Markdown，让它检查价格、套餐与导出限制是否串列。

## 推荐阅读路线

- **5 分钟建立全局框架**：读 `01` → `03`（第 2、3 节）
- **准备建新站 / 改官网结构**：读 `02` → `03` → `07`
- **开始做关键词规划与内容生产**：读 `04` → `05` → `06` → 套用 `docs/templates/`
- **页面上线前自检与上线后复盘**：直接执行 `09` + `08`

---

## 公开权威参考

- [Google Search Central Documentation](https://developers.google.com/search/docs) — Title Link、Snippet、Site Move、JS SEO、AI Optimization、Spam Policies
- [Google Search Console](https://search.google.com/search-console/about) · [Bing Webmaster Tools](https://www.bing.com/webmasters/about) · [Microsoft Clarity](https://clarity.microsoft.com/) · [PageSpeed Insights](https://pagespeed.web.dev/)
- [Ahrefs: SEO Beginner's Guide](https://ahrefs.com/seo) · [web.dev Core Web Vitals](https://web.dev/articles/vitals)

---

## 纠错与 Roadmap

SEO 规则与搜索产品持续演进。如果你在真实站点中发现本手册存在过时或偏差，欢迎携带 **示例 URL、核对日期与可复现证据** 提交 Issue 或 PR。

- [x] 完整 SEO 实战手册（01–09 章 + 生产代码 + 模板 + 6 张浅色系 16:9 SVG 信息图）
- [x] 配套可安装 [Agent Skill](skills/seo-playbook/SKILL.md)（兼容 `npx skills add`）
- [ ] 英文版手册（`docs/en/`）

## License

[MIT](LICENSE) © 2026 Roy Lim
