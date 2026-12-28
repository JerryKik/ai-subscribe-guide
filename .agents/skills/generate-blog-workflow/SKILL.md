---
name: generate-blog-workflow
description: >
  File naming, frontmatter, translationKey, build validation, and reference section rules
  for this Hugo + Blowfish multilingual blog repo (default zh-cn). Use for new posts,
  rewrites, translations, localization, fact-checking, and review. Writing voice / E-E-A-T /
  CN habits → blog-seo-content-create; keywords → blog-seo-keyword-select; post-draft gates →
  blog-seo-content-check.
metadata:
  version: 3.0.0
---

# generate-blog-workflow

This skill is the **framework baseline** for blog work in this repo: file naming, frontmatter, multilingual setup, translationKey, build validation, and reference sections.

**Out of scope for this skill:** writing voice, E-E-A-T drafting, CN reading-habit prose, keyword density. Those belong to dedicated skills.

Default content language: **`zh-cn`（中国地区读者）**.

---

## Skill responsibilities at a glance

| Stage | Skill |
|-------|-------|
| Topic and keyword research (CN default) | [blog-seo-keyword-select](../blog-seo-keyword-select/SKILL.md) |
| Draft writing (E-E-A-T / CN voice / structure) | [blog-seo-content-create](../blog-seo-content-create/SKILL.md) |
| Post-draft checks (TD / density / SEO100 / E-E-A-T gate) | [blog-seo-content-check](../blog-seo-content-check/SKILL.md) |
| E-E-A-T + CN checklist (reference) | [eeat-cn-writing.md](../blog-seo-content-create/references/eeat-cn-writing.md) |
| Optional post-hoc Chinese AIGC scrub | `humanize-chinese` (if installed) |
| Site-wide technical SEO | [seo-audit](../seo-audit/SKILL.md) |
| AI answer citations and extractable blocks | [ai-seo](../ai-seo/SKILL.md) |

---

## Typical tasks

- Create a new blog post
- Rewrite or expand an existing post
- Translate or localize a post into another language
- Refresh stale facts, commands, links, or positioning
- Review frontmatter, structure, or SEO fields

---

## Read before starting work

```
config/_default/hugo.toml
config/_default/languages.*.toml
content/**  (the relevant article files)
```

Read theme/template overrides only when the task involves custom rendering or SEO output not covered by frontmatter.

---

## Load by task

| Task | Read |
|------|------|
| Create / rewrite / expand / refresh | [create_update.md](references/create_update.md) |
| Translation / localization | [translate_localize.md](references/translate_localize.md) |
| Review only | [review.md](references/review.md) |
| frontmatter / title / description | [seo_frontmatter.md](references/seo_frontmatter.md) |
| Sentence fluency and disambiguation | [language-clarity.md](references/language-clarity.md) |

Load only the files relevant to the current task.

---

## Core operating rules

### File naming
- kebab-case slug based on the article's core topic keywords
- Language suffix explicit and correct: `.zh-cn.md`, `.en.md`
- No generic names: `post-1`, `update`, `new-article`

### Required frontmatter fields
- `title`: 40–60 characters (hard rule)
- `description`: 140–160 characters (hard rule)
- `translationKey`: consistent across all language variants of the same article
- `updatedDate`: 价、模型、发票或入口这次真的换过，才改成当天（`YYYY-MM-DD`）。只改措辞不改日期
- 正文里的核对日（`截至`、`最后核对日期`、`as of`、`last checked on`）只有重新打开页面、换过数字之后才改。没打开就留旧日期，或删掉这条旧价

### Multilingual
- Treat Chinese and English as separate writing tasks, not word-for-word translation
- `translationKey` and `locale` must be consistent across language files
- Facts, product claims, and data must be consistent across language variants

### 数据来源
- 价、模型、汇率、发票、监测必须来自这次打开的该站页面或写明窗口的监测页，并在数字旁边写核对日
- 博客、论坛、旧稿转述不算事实。活动截止日已过，标「已过期」或删掉
- 链接写在对应段落里，外链 `rel="nofollow"`。正文已经出现过的 URL，不要再单列「官方参考」重复一遍

### External links
- Default to `rel="nofollow"`
- Use descriptive anchor text; avoid "click here"
- UTM 参数（推荐/合作外链）：`utm_source=jerrykik.github.io`（只写域名，不带路径）、`utm_medium=referral`、`utm_campaign=<文章 slug>`（分类页用拼音，如 `hezu`、`gongju`）；同页多处同一链接要区分位置时加 `utm_content=pos-top-01` 这类值。已有 `ref` / `aff` / `invite` 邀请码的链接保留原参数

---

## Build validation

```bash
# After any content/** edit
hugo server

# Sync updatedDate
npm run sync:updated-date

# When post has reference links
npm run check:references

# Before delivery
npm run build
```

The SEO 100-point scorecard in [seo_frontmatter.md](references/seo_frontmatter.md) is a hard delivery gate.

---

## Review task rules

- Surface findings first; do not silently rewrite unless the user asks
- Cite specific file paths and line numbers
- title / description out of range must be fixed before marking done

---

## Post-publish check (when Search Console is available)

- URL Inspection: confirm crawlable, indexable, canonical correct
- Confirm no accidental noindex on indexable pages
- Performance report: check for query drift and high-impression / low-CTR pages
