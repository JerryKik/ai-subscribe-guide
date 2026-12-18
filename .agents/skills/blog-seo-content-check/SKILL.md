---
name: blog-seo-content-check
description: >
  Post-draft quantitative and gate checks for blog articles — TD lengths, structure,
  density proxies, SEO 100 scorecard, and E-E-A-T / CN-readability checklist handoff.
  Does not rewrite voice from scratch — that belongs to blog-seo-content-create.
  Site-wide SEO → seo-audit.
metadata:
  version: 3.0.0
---

# blog-seo-content-check

This skill handles **post-draft gates**: whether a single Markdown/Hugo article meets the repo's SEO, structure, and trust standards.

**Out of scope:** inventing the article's judgment or voice. If it reads like a brochure or AI fill-in, send it back to [blog-seo-content-create](../blog-seo-content-create/SKILL.md) — do not "patch tone" with synonyms only.

Default locale for this site: **zh-cn / 中国读者**.

---

## Scope boundary

| Concern | This skill |
|---------|------------|
| TD length compliance and semantic alignment on a single post | Yes |
| Quantitative structure metrics (paragraph length, list ratio, intro length, etc.) | Yes (script) |
| SEO 100 scorecard + E-E-A-T checklist pass/fail note | Yes (gate) |
| Site-wide crawl, indexation, speed, sitemap | No → [seo-audit](../seo-audit/SKILL.md) |
| AI search engine citation and extractability | No → [ai-seo](../ai-seo/SKILL.md) |
| Full rewrite for human voice / E-E-A-T | No → [blog-seo-content-create](../blog-seo-content-create/SKILL.md) |

---

## TD check (required)

- `title`: **40–60** characters (hard rule — must rewrite if out of range)
- `description`: **140–160** characters (hard rule — must rewrite if out of range)
- `title` and `headline` share the same core keyword meaning
- `description` does not exaggerate or contradict the body；中文 description 要像人话摘要，不要「讲清…并进一步说明」式 SEO 填空
- Sync `updatedDate` / `lastmod` whenever SEO fields are edited

Full rules: [seo_frontmatter.md](../generate-blog-workflow/references/seo_frontmatter.md)

---

## Structure check (required)

- Body starts at `##`; heading hierarchy is logical (h2 → h3, no skipped levels)
- Opening screen makes clear: what problem this solves, who it is for, **and the main judgment if the article has one**（结论先行）
- 价、模型、发票、汇率链到该站自己的页面，并写核对日。正文里已经有的链接不再单列「官方参考」
- 旧价、已过期活动、博客或论坛转述的数字，未在本次打开的页面上复核，不能当现价留下

---

## E-E-A-T / CN readability gate (required)

Before marking delivery done, run the checklist in:

[eeat-cn-writing.md](../blog-seo-content-create/references/eeat-cn-writing.md)

Minimum bar:

- Trust: 核对日期、来源是这次打开的该站页面；过期价已换或已标过期；YMYL（钱/账号）有风险边界
- Experience: 有可感知的一手叙述或可核对证据，不是纯汇编
- CN habits: 结论在前、短段、H2 像人话、避坑贴步骤
- De-AI（本站适配）: [cn-anti-ai.md](../blog-seo-content-create/references/cn-anti-ai.md) 短清单；勿用第三方「禁标点 / 删实测数字 / 输出 L1–L4 报告」替代改稿
- 普通用户：只看标题和正文。测评要能答出「是不是我的情况、先看哪家、价在哪一页、页上没写什么、下一步做什么」。工具介绍要能答出「做什么、在哪打开、怎么收费、做不到什么、下一步点哪里」。有一句答不出 → 退回，不交付

Fail any critical Trust item，或普通用户读完仍办不成他进来要办的事 → block delivery until fixed in the draft skill.

---

## Quantitative script

`article_seo_eval.py` outputs structure and density proxy metrics plus optional baseline regression comparison. See:

- [ARTICLE_SEO_EVAL.md](../scripts/ARTICLE_SEO_EVAL.md)

```bash
python3 .agents/skills/scripts/article_seo_eval.py \
  --file content/articles/your-article.zh-cn.md
```

**Live page checks** (rendered HTML: H1, `<title>`, meta description, canonical, URL slug):

- [CHECK_PAGE_SEO.md](../scripts/CHECK_PAGE_SEO.md)

```bash
python3 .agents/skills/scripts/check-page.py \
  https://your-site.example/path/to/article/ \
  --keyword "primary keyword"
```

**Frontmatter TD length** (draft, before publish):

```bash
python3 .agents/skills/scripts/td_frontmatter_check.py \
  --file content/articles/your-article.zh-cn.md
```

Dependencies: `requirements-seo-check.txt` (`requests` required for `check-page.py`).

**Note:** `seo_skill_threshold_check.py` validates SKILL.md document structure, not article content. Do not use it as an article AI-score checker.

---

## SEO 100-point scorecard

Must pass the scorecard in [seo_frontmatter.md](../generate-blog-workflow/references/seo_frontmatter.md) before delivery. Any failing item must be fixed first.

Required output note:

- Short checklist with each rubric line pass/fail
- E-E-A-T / CN gate: pass/fail with one-line evidence
- If all pass: `SEO score: 100/100`

---

## Related skills

| Stage | Skill |
|-------|-------|
| Keyword selection | [blog-seo-keyword-select](../blog-seo-keyword-select/SKILL.md) |
| Draft writing (E-E-A-T + CN voice) | [blog-seo-content-create](../blog-seo-content-create/SKILL.md) |
| Site-wide SEO | [seo-audit](../seo-audit/SKILL.md) |
| AI visibility and citability | [ai-seo](../ai-seo/SKILL.md) |
