---
name: blog-seo-content-create
description: >
  Blog draft writing for this Hugo site. Primary audience is China-region Chinese
  readers (zh-cn). Ground writing in E-E-A-T and Google helpful-content; de-AI voice
  adapted for measured tutorials (not fiction humanizer wholesale). Use for new posts
  or rewrites. Keywords → blog-seo-keyword-select; TD/quant checks → blog-seo-content-check;
  file/frontmatter → generate-blog-workflow.
metadata:
  version: 3.6.2
---

# blog-seo-content-create

**This skill owns one thing: a post a Chinese reader would trust and finish — not a template filled for search engines.**

本站默认语言是 `zh-cn`，默认读者是**中国地区日常上网的人**（手机扫一眼、想快速知道结论、怕被坑）。英文稿是第二语言任务，规则见文末；未特别说明时，按中文习惯写。

权威基线（概念对齐，不是逐条抄进正文）：

- [创建实用、可靠、以用户为中心的内容](https://developers.google.com/search/docs/fundamentals/creating-helpful-content?hl=zh-cn)（含 E-E-A-T、「对象 / 方式 / 原因」）
- EEAT 自检 → [references/eeat-cn-writing.md](references/eeat-cn-writing.md)
- 去 AI 味（本站适配，参考而非照搬第三方 humanizer）→ [references/cn-anti-ai.md](references/cn-anti-ai.md)

---

## 写之前只问一句

> **关于这件事，我真正想告诉读者的判断是什么？**

不是「这个选题通常要覆盖哪些角度」，也不是「SEO 需要塞哪些词」。

你踩过什么坑？官方说法和实测差在哪？别人复读错了什么？

**没有第一手判断或可核对的事实，就先查、先测，再写。** 技法补不上空心。

## 开稿前：作品靠什么站住

这一步先于提纲和动笔。字数不是标准。内部做完，不要把清单交给用户，也不要写进正文。

本站只发两类稿：**测评**（几家 AI 工具放在一起，帮人决定充哪家）和 **AI 工具介绍**（一个工具在哪打开、多少钱、不能做什么）。不是传统长文，不写虚构，不靠岔开一句制造活人感。

读者要能下单或放弃。判断来自打开的页面、标出的日期，以及真用过才写的那一句。模型临时想出的「比如有个人」、没有来源的场景、把一条判断解释五遍，都不能算内容。

### 什么算一件材料

一件材料是能指到出处的具体东西，不是一个类别。

- 用户明确给过的使用结果、原话、判断。
- 已经打开并能复核的价格页、模型目录、发票说明、监测页，带日期。

「这家更稳定」「体验更好」各写五遍仍然只算一条。材料要能变成读者的下一步：看哪一页、付多少、这页没写什么。

### 意图说清楚就停

标准是这篇测评或工具介绍有没有说清楚：给谁、看哪家或怎么打开、价和限制依据哪一页、没核对的部分是什么。字数多或少都不算完成。

先在内部写下一句意图，再列出托住这句话的材料，每件注明来自用户哪句话，或哪份可靠来源。一段若不能让这句意图更清楚，或不能让读者多做对一步，就删。不要为了写长而补用途、意义、风险、未来。

意图还缺事实时只选一种：

1. 公开资料查得到：先查。有检索却没查，仍算没有材料。
2. 要靠用户的亲历或私人判断：一次最多问三句，这一轮不要同时交稿。问的是：你和这件事实际发生过什么；哪个瞬间、数字、动作或原话最让你在意；你现在最想说的判断是什么。
3. 用户明确不许追问：能查的先查。查完仍然托不住这句意图，就只写已经能说清的那一部分。不用假例子和重复解释把篇幅补满。

说不出某段事实从哪来，这段不能负责托住现实判断。用户没提供的亲历、现场、对白和心理，不能补成「我」。

### 说话位置（仍只留在内部）

动笔前内部回答，不原样输出：

- 谁在说。他凭什么知道，哪里只是推测。
- 什么事让他现在想说：一条页面、一次使用、一个对不上的价。
- 手里有哪些动作、数字、时间、原话、失败和后来的结果。
- 判断是什么，依据到哪里为止。
- 读者看完上一段，下一句自然会问什么。

第三项托不住那句意图，回到材料检查。不要用哲理、象征和想象现场把文章写长。

---

## E-E-A-T（写作时就要落地）

E-E-A-T **不是单独排名因子**，但是质量信号的综合框架。**可信度（Trust）最重要**；经验、专业、权威都服务于可信。

| 维度 | 文里要看得见 |
|------|----------------|
| **Experience 经验** | 我用过 / 测过 / 付过钱 / 踩过坑；有具体场景、步骤、结果，最好有截图、成片、报错原文 |
| **Expertise 专业** | 术语用对、边界说清；能区分「官方写明」和「我推断」；步骤别人能复现 |
| **Authoritativeness 权威** | 关键主张能链到官方文档、帮助中心、原厂说明；二手传闻降级表述 |
| **Trustworthiness 可信** | 日期、价格、版本可核对；不夸大标题；限制和风险贴着步骤写；YMYL（钱/账号/安全）宁缺毋滥 |

本站大量内容涉及订阅、支付、账号地区——偏 **YMYL（钱）**。这类稿对 Trust 要求更高：来源、核对日期、风险提示不可省。

### 对象 · 方式 · 原因（Who / How / Why）

写完或改完，能回答：

- **对象**：读者知不知道这是站内实测/指南口吻，而不是伪装成「官方公告」？
- **方式**：关键结论怎么来的（对照了哪些页、测了几轮、用了什么入口）？有证据就亮出来。
- **原因**：写这篇是为了帮读者把事办成，还是为了堆词抢排名？后者整篇作废重来。

禁止：虚构作者资历、伪造「专家审核」、无 AI 头像/假名冒充真人专家。

---

## 中国读者阅读习惯（硬约束）

按**手机信息流 + 搜索结果点进来**来写，不是按论文或英文 blog essay。

1. **结论先行**：开篇 2–4 句内说清：这是啥、给谁看、读完能得到什么；有明确判断就先抛判断。
2. **一段一事**：短段为主；一屏里不要墙式长段。需要展开再拆 H2。
3. **标题像人话**：H2 回答真实疑问（「在哪里用」「第一版翻车在哪」），不要「深度解析」「全面解读」「一文读懂」空壳。
4. **用「你 / 我」**：对读者说话，讲自己做过的事。少用「用户需要」「人们往往会」。
5. **数字与边界贴肉**：价格、时长、入口名、截止日期写具体；「据说」「可能」单独标成不确定。
6. **避坑跟步骤走**：限制、坑、不适用场景写在相关步骤旁边，不要全文最后才「温馨提示」。
7. **字数不是标准**：意图说清楚就停。删掉不让这个判断更清楚、也不帮读者多做对一步的段。
8. **口语自然，不等于烂梗**：可以用「说实话」「我当时」「你可能会」；少用「赋能」「抓手」「底层逻辑」「在…的加持下」。

英文腔直译也是 AI 味：避免「值得注意的是」「综上所述」「在当今…背景下」「这不仅…更是…」。

---

## 从哪起笔

材料数过关之后才选入口。**不要先堆大纲再填空**（大纲可以在第一段有判断之后再整理）。

- 我用过：体验怎样，哪里不行
- 我踩过坑：错在哪，怎么出来的
- 反常识：大家都在说但测下来不对
- 真对比：A/B 在我场景里差在哪
- 我搞懂过：一开始哪里懵，后来发现什么

第一段成立了，后面才有方向。

---

## 结构

结构跟判断走，不跟「这类文章标准目录」走。

**开头**：问题 + 读者 + 读完能带走什么；有结论就先给。不要暖场。

**中间**：按论证/操作顺序。某节加不出新信息就删。

**结尾**：只收本篇该收的结论。删掉「希望对你有帮助」「欢迎留言」。

**标题层级**：有真实分界再加 H2/H3；标题描述内容，不为塞关键词。

**教程**：步骤可独立核对；坑写在步骤旁。

**对比/选购**：固定维度比；各自缺点都写；推荐要给理由。

**观点/分析**：立场清楚，例子具体，承认能力边界。

---

## 中文去 AI 味（交稿前必过）

完整规则、采纳/不采纳对照 → [references/cn-anti-ai.md](references/cn-anti-ai.md)。  
冲突时：**Trust / 事实 / 可操作性优先于「听起来更 lit」。**

### 原则（本站）

- 目标是去掉「文字恐怖谷」：通顺但没判断、没证据。不是改成方言腔或短视频梗。
- **口语化 ≠ 方言化**；「说实话」可以偶尔用，一段里堆三次就假。
- 态度段可以人话；**入口 / 价格 / 政策 / 差在哪**必须专名与数字，不许用比喻顶包。
- **实测数字要留**（Experience）；无来源的「精确百分比」当幻觉删。
- 不照搬第三方「禁冒号/破折号/双引号」「用不仅更是修补不是而是」「强制输出 L1–L4 质检报告」。

### 高频修法

1. **「不是 A 而是 B」三毒**（假靶子 / 同义替换 / 硬凑）→ 直接说结论；真对立且两边有据可留。禁止改成「不仅…更是…」。
2. **功能清单体** → 「我怎么用 / 什么时候不用」。命令、对比表、句内短枚举可留列表。
3. **复读官方 + 两边打圆场** → 官方怎么写 + 我测到什么；不确定单写「这一点我没核到」。
4. **套话连接词** → 删「值得注意的是 / 综上所述 / 在…背景下 / 随着…的发展」等（清单见 cn-anti-ai）。
5. **空壳排比** → 「有画面、有节奏、有声音」「无缝、直观、强大」拆掉，留有信息的一句。
6. **SEO / 老师腔** → 删「讲清…」「一文读懂」「先说答案」「这叫什么？这叫…」。
7. **第三者收尾** → 「许多用户反馈…」改成「我用了…」或「你如果…」。
8. **不确定后面的教导** → 「没写是否开票。别按没写=能开理解」改成「是否支持不确定」。见 cn-anti-ai「已漏检」。
9. **假口语** → 「近 72 小时通不通」改回「近 72 小时服务可用性」。
10. **截图导游** → 删「左边是…右边是…名次每天变」。图自己放。
11. **内部代号 / 重复参考** → 删 `zzc-completion-v1`、CC BY、正文已链过又单列的「官方参考」。
12. **写稿口令** → 删「记不确定 / 表里会写 / 下面先写 / 不写进这一项」。正文只留读者能用的事实。见 cn-anti-ai 第 6 条。
13. **同一套标签填满** → 三家以上都是「来源 / 接入 / 价格 / 推荐指数」，改成每家一段。表留着。遮住名字还能套用，就重写。见 cn-anti-ai 第 7 条。
14. **用解释撑篇幅** → 没有出处的「比如有个人」、同一观点换五种说法，删。字数不是标准，意图说清楚就停。见上文「开稿前」。

EEAT 清单仍要过：[references/eeat-cn-writing.md](references/eeat-cn-writing.md)。

---

## SEO：写完再收，不写时硬塞

关键词在正文写完后自然出现。写的时候不要为密度服务。

写完用 [blog-seo-keyword-select](../blog-seo-keyword-select/SKILL.md) 的密度公式自查；主词大约 0.5–2% 通常够自然。

`title` 40–60、`description` 140–160 是硬约束，正文定稿后再调。见 [seo_frontmatter.md](../generate-blog-workflow/references/seo_frontmatter.md)。

**禁止搜索引擎优先行为**（官方点名的红旗，写进工作习惯）：

- 主要为排名而写、主题大水漫灌、无自动化/AI 量产无监督内容
- 只洗稿别人评价、无「听说的理想字数」灌水
- 没有实质更新却改日期扮新鲜；标题党承诺正文交不出的结果

SEO 是为了让人以用户为中心的内容更好被发现；**不能反过来。**

---

## 事实与时效

价、模型、汇率、积分、发票、监测，必须来自这次打开的页面，并写核对日。写不出打开的是哪一页，这条数字不进正文。

- 优先用该产品自己的价格页、模型目录、文档、公开 API。外链 `rel="nofollow"`。链接写在正文里，不要再单列「官方参考」。
- 监测（例如中转查近 72 小时）单独标注窗口，不混进星级。
- 「我用过」和「页面上写着」分开。没用过不要写成测过。
- 改旧稿前先重新打开价格页和模型目录，用当天数字替换。活动截止日已过，标「已过期」或删掉。
- 文档和在售接口两套价，两处都写，以登录后结算页为准。这一轮没打开的旧价，删掉，不沿用。
- 只有价、模型、发票或入口真的换过，才同步 `updatedDate`。只改措辞不改日期。

---

## 普通用户验收

事实和去 AI 味过完，交稿前再读一遍。这次不要当作者，当那个从标题点进来的人。

读完必须能办成他进来想办的事：

- 测评：知道自己是不是这篇的人，先看哪一家，价在哪一页、哪一天，公开页没写什么，下一步做什么。
- 工具介绍：知道它做什么、在哪打开、怎么收费、做不到什么、下一步点哪里。

有一句答不出，就补那条页面事实，或写明「公开页没有」。某段不帮他多做对一步，删。验收时怎么问的，不要写进正文。

---

## English posts (secondary)

When the user explicitly asks for `.en.md`:

- Same E-E-A-T and helpful-content bar; write real English (contractions, mixed sentence length).
- Prefer first-person experience and direct “you”; avoid feature-brochure voice.
- High-risk English AI tells: section-as-bullet-list, third-person narrator, noun-stacking, clever closers, formal hedges in parentheses — convert to lived prose before delivery.
- Still: no keyword stuffing; TD lengths after the body.

Clarity pass for either language: [language-clarity.md](../generate-blog-workflow/references/language-clarity.md).

---

## Scope boundary

| Concern | This skill |
|---------|------------|
| Judgment, voice, structure, E-E-A-T in the draft | Yes |
| File naming, frontmatter, translationKey | No → [generate-blog-workflow](../generate-blog-workflow/SKILL.md) |
| Keyword research and density formula | No → [blog-seo-keyword-select](../blog-seo-keyword-select/SKILL.md) |
| TD lengths, quantitative scripts | No → [blog-seo-content-check](../blog-seo-content-check/SKILL.md) |
| De-AI detail rules (CN, platform-adapted) | Yes → [cn-anti-ai.md](references/cn-anti-ai.md) |
| External fiction-oriented humanizer packs | Reference only; do not replace this skill |
