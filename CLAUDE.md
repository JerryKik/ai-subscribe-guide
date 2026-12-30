# Repository Collaboration Guide (Workspace Agent)

This template is designed for quickly building a **Hugo + Blowfish** multilingual content site.

**Default audience:** China-region Chinese readers (`zh-cn`). Writing must follow **E-E-A-T** (Experience, Expertise, Authoritativeness, Trustworthiness — Trust heaviest) and everyday Chinese reading habits (conclusion first, short scanable sections, concrete evidence). See `.agents/skills/blog-seo-content-create/SKILL.md`.

## What this file is for

- A **skill index** and **task routing** guide for agents working in this repo.
- A default, repeatable workflow to go from idea → draft → quality gate → publish.

## Default content workflow (recommended order)

1. **Keyword & intent** (CN phrasing, `geo=CN`): `.agents/skills/blog-seo-keyword-select/SKILL.md`
2. **交际目的和起草**。先读 [linguistic-writing-refiner](skills/linguistic-writing-refiner/SKILL.md)，明确读者、问题、证据和表达意图。本站选材、实测、E-E-A-T 与内容定位沿用 [.agents/skills/blog-seo-content-create/SKILL.md](.agents/skills/blog-seo-content-create/SKILL.md)。
3. **语言审校**。按上述语言 Skill 检查语义、语法、语用、篇章和读者可能的误解。单独审稿、翻译或润色也从这里进入。审稿默认只给诊断。
4. **Post-draft checks** (TD / SEO100 / E-E-A-T gate): `.agents/skills/blog-seo-content-check/SKILL.md`
5. **File naming / frontmatter / multilingual / build validation**: `.agents/skills/generate-blog-workflow/SKILL.md`. 修改标题、摘要或表格后，再独立检查其中的条件、来源与结论。

语言表达有冲突时以 linguistic-writing-refiner 为准。本站旧版 [中文编辑案例](.agents/skills/blog-seo-content-create/references/cn-anti-ai.md) 只供诊断参考。人称、禁词、句式、段长和重复次数均不能单独决定改写。保留事实核查、[E-E-A-T 自检](.agents/skills/blog-seo-content-create/references/eeat-cn-writing.md) 与 SEO 检查，不能为满足形式要求改变事实或虚构经验。

## Skills included in this template

- `skills/linguistic-writing-refiner/`
- `.agents/skills/blog-seo-keyword-select/`
- `.agents/skills/blog-seo-content-create/`
- `.agents/skills/blog-seo-content-check/`
- `.agents/skills/generate-blog-workflow/`
- `.agents/skills/scripts/` (helpers such as `article_seo_eval.py`)

## Hugo site “core config” locations

- **Site config**: `config/_default/`
- **Theme module**: `config/_default/module.toml`
- **Theme params**: `config/_default/params.toml`
- **Menus**: `config/_default/menus.*.toml`
- **Languages**: `config/_default/languages.*.toml`
- **Custom styling**: `assets/css/custom.css` and `assets/css/schemes/*.css`

## Images

- The user supplies final image files (already in webp). Copy them into `assets/images/` as-is.
- Do not convert, re-encode, or recompress images (no `cwebp`, `sips`, etc.); each lossy pass visibly degrades text in covers.

## Build validation

```bash
cd /Users/zhangjane/home_work_space/ai-subscribe-guide
hugo
hugo server
```
