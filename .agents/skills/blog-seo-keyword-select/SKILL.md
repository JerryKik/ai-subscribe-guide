---
name: blog-seo-keyword-select
description: >
  SEO keyword research for blog content — core keyword selection, long-tail expansion,
  and density calculation. Default region/language is China Chinese (zh-cn). Use for
  "what to write to cover search intent," cluster expansion, demand validation. Not for
  site-wide technical audits. Hugo workflow → generate-blog-workflow; writing →
  blog-seo-content-create.
metadata:
  version: 3.0.0
---

# blog-seo-keyword-select

This skill defines **single-article keyword research** and density calculation. It pairs with [generate-blog-workflow](../generate-blog-workflow/SKILL.md) for file and frontmatter rules.

**Default market:** 中国地区中文搜索与表达（`geo=CN`，问法偏百度/微信/知乎/小红书口语）。英文关键词研究仅在用户明确要求 `.en` / 海外意图时切换。

选词服务于**以用户为中心**的一篇文，不服务于「用词堆满一篇」。写作质量与 E-E-A-T 见 [blog-seo-content-create](../blog-seo-content-create/SKILL.md)。

---

## Scope boundary

| Scenario | This skill |
|----------|------------|
| Select core keywords, expand long-tails, align search intent | Yes |
| Validate real discussion with community and trend signals | Yes |
| Keyword density formula and post-draft density check | Yes |
| Site-wide crawl, indexation, CWV, sitemap | No → [seo-audit](../seo-audit/SKILL.md) |
| AI snippet citations and extractable answer blocks | No → [ai-seo](../ai-seo/SKILL.md) |
| TD length compliance and structure script thresholds | No → [blog-seo-content-check](../blog-seo-content-check/SKILL.md) |

---

## Workflow (recommended order)

### 1. Clarify intent and audience

Pick one: informational / comparison / tutorial / opinion.

锁定：

- **语言**：默认 `zh-cn`
- **地区**：默认中国（影响 Trends `geo`、口语问法、竞品名）
- **读者处境**：例如「要付订阅却怕区不对」「想确认是不是 Sora 替代」——问法要比产品名 alone 更具体

### 2. Seed term and core keyword (1–3 terms)

- Core keyword: tightly bound to the page's single topic; should appear in `title` / `headline` and the opening paragraph (exact placement: [seo_frontmatter.md](../generate-blog-workflow/references/seo_frontmatter.md)).
- Prefer **中国用户会搜的词**：含场景、对比、避坑、价格、地区；少用英文 SEO 腔直译（如硬凑「complete guide」式中文）。
- Avoid picking an overly broad term and forcing a long article around it unless the structure genuinely covers the sub-intents.

### 3. Long-tail and topic cluster

- Expand into **疑问句、对比句、场景句**（怎么用 / 和 X 区别 / 值不值 / 会不会封号 / 哪个入口）。
- Prefer long-tails during planning — clearer intent; naturally pull core + related entities.
- Each long-tail maps to **one independently answerable H2 or section** — no floating keywords.
- H2 用中国读者口语，不用「深度解析某某的全面指南」模板壳。

### 4. Sample real discussion (natural phrasing)

Replace the quoted topic and date as needed. Goal: **真实问法与异议**，不是复制帖文。

**中文社区（优先）**

```
site:zhihu.com "你的种子词或核心短语"
site:xiaohongshu.com "你的种子词或核心短语"
```

也可用站内搜索/热议标题，提取：用户原话里的担心、对比对象、失败场景。

**英文社区（仅海外/英文稿需要时）**

```
site:reddit.com "your seed term or core phrase" after:2026-01-01
site:x.com "your seed term or core phrase" after:2026-01-01
```

- Roll `after:YYYY-MM-DD` forward with your research cycle.

### 5. Google Trends（相对热度）

中文默认：

`https://trends.google.com/explore?geo=CN&date=today%203-m&q=YOUR_TERM`

英文/海外再改 `geo=US`（或目标国）。

- Compare 2–5 candidate phrasings.
- Check **Related queries** for long-tails. Trends = **relative interest**, not absolute volume.

### 6. Align with the article draft

- Every core term and long-tail in the deliverable maps to a **planned section or paragraph** — no orphan keywords.
- After writing, density is a **verification**, not a writing-time target. Hand TD/structure to [blog-seo-content-check](../blog-seo-content-check/SKILL.md).

---

## Keyword density: formula and post-draft check

Write the full article first in a natural voice（中文口语、结论先行）. Density is post-draft only.

**Formula**
```
keyword density (%) = (keyword count ÷ total word count) × 100
```

中文可用「字」或分词后的词计；同一篇文章内口径一致即可。更重要的是**朗读是否像人在说话**。

**Reference ranges (primary keyword)**

| Density | Assessment |
|---------|------------|
| ~0.5–2% | Typically natural |
| ~2–3% | Borderline — read aloud |
| >3% | Usually forced; fix densest paragraphs first |

**Post-draft check**

1. Write completely, then count.
2. If clearly above ~3%, rewrite densest spots: synonym, example, or cut repetition.
3. Read aloud: still useful to a friend? If yes, density is fine.

**~2000 汉字量级**：主词出现次数以自然重复为准；宁少勿堆。旧版「20–35 次」不作为中文硬指标。

---

## Deliverable (for writer / next skill)

- **Core keyword(s)** (1–3) + **one-line positioning**（解决谁的什么问题）
- **Long-tail list**（每条映射到计划中的 H2 或 FAQ）
- **Research evidence summary**：从中文社区/Trends 抽出的问法与异议 — 不是原文粘贴
- （可选）**YMYL 标记**：若涉及金钱/账号/安全，提醒写作 skill 提高 Trust 要求

---

## Related skills

| Skill | Purpose |
|-------|---------|
| [generate-blog-workflow](../generate-blog-workflow/SKILL.md) | File naming, multilingual, translationKey, reference section |
| [blog-seo-content-create](../blog-seo-content-create/SKILL.md) | Voice, structure, E-E-A-T, CN reading habits |
| [blog-seo-content-check](../blog-seo-content-check/SKILL.md) | Post-draft TD, density, and script checks |
