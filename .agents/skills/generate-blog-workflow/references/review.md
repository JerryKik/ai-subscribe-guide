# Blog Review Workflow

Use this reference when the user asks to review, audit, inspect, or sanity-check a blog post.

## Review posture

- Findings first.
- Prioritize bugs, factual risk, behavioral regressions, stale guidance, broken commands, broken links, and SEO or localization issues.
- Do not lead with a summary.
- Do not rewrite content unless the user asks for edits after the review.

## Review order

1. 普通用户验收
   - 只看标题和正文，当成从搜索点进来的人，不当成作者
   - 测评：是不是我的情况、先看哪家、价在哪一页和哪一天、公开页没写什么、下一步做什么。有一句答不出，记为阻塞
   - 工具介绍：做什么、在哪打开、怎么收费、做不到什么、下一步点哪里。有一句答不出，记为阻塞
   - 某段不帮读者多做对一步，记为可删。不要先评文笔
2. Fact stability
   - Has anything time-sensitive potentially changed?
   - Are versions, commands, links, or product capabilities stated too absolutely?
3. Operational correctness
   - Are commands plausible and in the right order?
   - Are config paths, files, and auth flows described correctly?
4. Structure and readability
   - Does the `h1 -> h2 -> h3` structure reflect the actual argument?
   - Are any sections thin, duplicated, or mechanically split?
   - For posts in any language, check sentence-level ambiguity (unclear referents, overloaded long sentences, missing subject/object) using `language-clarity.md`.
5. Frontmatter and multilingual integrity
   - `locale`, `translationKey`, `title`, `headline`, `description`, `summary`, dates
   - 价、模型、发票或入口这次真的换过，`updatedDate` 才是当天。只改措辞却改了日期，记为问题
   - locale-specific `title` / `description` length limits, including hard caps
   - Cross-language consistency without literal translation artifacts
6. SEO basics
   - `title` / `headline` relation and single-intent consistency
   - clarity and uniqueness of `description`
   - hard-cap violations on `title` or `description` are findings, not style nits
   - first-screen content matches the search promise (no bait-and-switch)
   - links are crawlable (`<a href>`) and anchor text is descriptive
   - image alt text is meaningful where images carry information
   - external links defaulting to `rel="nofollow"`
   - likely canonical/hreflang/structured-data implications if relevant to the change
7. 数据来源与时效
   - 价、模型、发票、汇率能点到该站自己的页面，并写了核对日
   - 博客、论坛或旧稿里的数字，这次没打开页面复核，不算现价
   - 活动截止日已过却仍写成在售价，记为必须改
   - 正文已经出现过的 URL 又在文末「官方参考」列一遍，记为重复，删掉这一节

## Findings format

- Order by severity.
- Use file paths and line numbers.
- Explain the consequence, not just the symptom.
- If no findings are discovered, say so explicitly and mention any residual risk or verification gap.

## Typical issue patterns

- Reader is sent to the wrong config or auth file
- A command path is outdated or no longer canonical
- The article treats a conditional fact as universal
- The post adds keyword-heavy filler that does not help the intended reader
- Multilingual variants drift in meaning or over-translate
- `title` and `h1` no longer describe the same page
- English or Japanese `title` exceeds 70 characters, or `description` exceeds 160 characters
- 价格或模型没有这次打开的页面和核对日，或过期活动仍被写成现价
- Canonical/hreflang is internally inconsistent or missing `x-default` where expected
