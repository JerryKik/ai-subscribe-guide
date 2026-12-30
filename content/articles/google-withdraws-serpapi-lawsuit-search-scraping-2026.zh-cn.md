---
title: "Google 撤诉 SerpApi：两次驳回之后，搜索数据抓取的法律争议还没结束"
headline: "Google 撤诉 SerpApi 之后，搜索数据抓取的法律争议还在"
description: "2026年12月17日，Google主动撤回对SerpApi的诉讼并保留再诉权。此前两次驳回都不是最终判决。本文对照加州案与Reddit在纽约提起的诉讼，说明SearchGuard授权争议、登录后抓取可能碰到的条款问题，以及12月16日起未登录翻页限制（截至2026-12-21）。"
summary: "2026年12月17日，Google主动撤回对SerpApi的诉讼并保留再诉权。此前两次驳回都不是最终判决。本文对照加州案与Reddit在纽约提起的诉讼，说明SearchGuard授权争议、登录后抓取可能碰到的条款问题，以及12月16日起未登录翻页限制（截至2026-12-21）。"
date: 2026-12-21
lastmod: 2026-12-21
updatedDate: 2026-12-21
translationKey: "google-withdraws-serpapi-lawsuit-search-scraping-2026"
tags: ["Google", "SerpApi", "SearchGuard", "数据抓取", "法律风险"]
categories: ["安全警示"]
robots: "index,follow,max-image-preview:large"
featureimage: "images/subscribe/google-withdraws-serpapi-lawsuit-cover.jpg"
showHero: true
heroStyle: "basic"
showSummary: true
showTableOfContents: true
showReadingTime: true
showDateUpdated: true
images:
  - images/subscribe/google-withdraws-serpapi-lawsuit-cover.jpg
---

2026 年 12 月 17 日，Google 主动撤回了对搜索数据抓取公司 SerpApi 的诉讼，保留了再次起诉的权利。此前两次“驳回”是法院处理驳回动议的结果，这一次“撤诉”则是 Google 自己作出的决定。**这三个节点都不能当作法院已经判定 SerpApi 的抓取方式合法。**

为什么还要看 Reddit 提起的另一起诉讼？两案都提到 Google 的反抓取系统 SearchGuard，但主张权利的人和他们要保护的内容不同。下文按原稿截至 2026 年 12 月 21 日的案卷记录比较两案。

另一个容易混淆的问题是访问限制。下面的截图记录了 12 月 16 日起观察到的现象：桌面端未登录用户翻到第 4 页时遇到了登录提示。这张图能说明当时的访问条件，不能说明法院如何认定抓取行为。

![桌面端未登录用户打开 Google 搜索第 4 页时看到的登录提示](images/subscribe/google-search-page4-login-prompt.jpg)

> **说明**：本文是对公开案卷、法院裁定和当事方声明的整理，不构成法律意见。诉状里的数字和指控，只代表起诉方的说法。截至 2026-12-21，以下信息以文中列出的公开来源为准。

## 案件经过

### 2025 年 12 月 19 日：Google 起诉 SerpApi

Google 在加州北区联邦地区法院起诉 SerpApi，案号 4:25-cv-10826-YGR，主审法官是 Yvonne Gonzalez Rogers。

诉由只有两项，都依据《数字千年版权法》（DMCA）：一项指控 SerpApi 规避保护版权内容的技术措施，另一项指控它提供用于规避的工具或服务。三版诉状都没有提出违约主张。案卷见 <a href="https://www.courtlistener.com/docket/72059948/google-llc-v-serpapi-llc/" rel="nofollow">Google 诉 SerpApi</a>。

Google 当天在 <a href="https://blog.google/innovation-and-ai/technology/safety-security/serpapi-lawsuit/" rel="nofollow">官方博客</a> 中写道，起诉 SerpApi 是因为它规避了保护搜索结果中他人版权内容的安全措施。这套措施名为 SearchGuard。Google 诉状写明它于 2025 年 1 月上线，会向来源不明的查询发出 JavaScript 挑战，用来确认请求来自真人。

### 2026 年 7 月 20 日：第一次驳回

法院部分准许了 SerpApi 的驳回动议，裁定见 <a href="https://storage.courtlistener.com/recap/gov.uscourts.cand.461513/gov.uscourts.cand.461513.42.0.pdf" rel="nofollow">2026 年 7 月 20 日驳回裁定</a>。

对于 SearchGuard 所保护、但不含任何版权内容的搜索结果，两项 DMCA 主张被驳回，并且不允许再修改。对于含有版权内容的搜索结果，两项主张也被驳回，但允许 Google 修改诉状。法院的理由是，Google 没有提出足以推断 SearchGuard 是“经版权所有者授权”部署的事实。

### 2026 年 11 月 9 日：第二次驳回

Google 在 8 月 10 日提交了第一次修改诉状，列举了与若干内容方的协议，包括与 Reddit 的许可协议。

11 月 9 日，法院再次驳回两项 DMCA 主张，允许修改，但修改只能针对裁定指出的缺陷。裁定写明：如果 Google 不在期限内提交新诉状，案件将被永久驳回。见 <a href="https://storage.courtlistener.com/recap/gov.uscourts.cand.461513/gov.uscourts.cand.461513.62.0.pdf" rel="nofollow">2026 年 11 月 9 日驳回裁定</a>。

涉及 Reddit 内容的部分，法院认为 Google 没有充分说明这些内容受版权保护。Reddit 请求 Google 采取技术保护措施这一点，法院认为足以推断 Reddit 授权了 Google。但 Google 没有说明，Reddit 有权代表用户去授权保护用户发布的内容。涉及其他授权内容、歌词、商家图片和用户生成内容的部分，也因为授权方面的事实不足而被驳回。

### 12 月 10 日：第三版诉状

法院后来把修改期限延到 12 月 10 日。Google 当天提交第二次修改诉状，仍然只有两项 DMCA 主张。见 <a href="https://storage.courtlistener.com/recap/gov.uscourts.cand.461513/gov.uscourts.cand.461513.65.0.pdf" rel="nofollow">第二次修改诉状</a>。

这一版点名了 Getty Images 和 Musixmatch，分别对应知识面板中的图片和歌词，并继续主张 Reddit 内容。附件里有四组结果页示例：含 Getty 图片的结果、含 Musixmatch 歌词的结果、含 Reddit 内容的结果，以及含用户提交的评论或照片的结果。

### 12 月 17 日：Google 主动撤诉

第三版诉状提交一周后，Google 依据联邦民事诉讼规则第 41(a)(1)(A)(i) 条主动撤诉。撤诉覆盖第二次修改诉状中的全部主张，性质是保留再诉权的撤诉。通知原文见 <a href="https://storage.courtlistener.com/recap/gov.uscourts.cand.461513/gov.uscourts.cand.461513.66.0.pdf" rel="nofollow">撤诉通知</a>。12 月 18 日，案卷记录案件终止。

Google 发言人 Ned Adriance 表示，公司仍致力于保护自身服务和合作方免受未经授权的访问，并会在其他类似案件继续推进时保留法律选项。Google 没有说明撤诉原因。声明见 <a href="https://www.theverge.com/tech/1059110/google-drops-its-copyright-lawsuit-against-web-scraper-serpapi" rel="nofollow">The Verge 对撤诉的报道</a>。

SerpApi 创始人兼首席执行官 Julien Khaleghy 则说，Google 起诉是为了威慑规模更小的竞争者，等到需要为其主张辩护时选择了离开，并称撤诉等于承认案件从来没有依据。

他自己在 12 月 18 日的 <a href="https://serpapi.com/blog/google-v-serpapi-google-drops-its-lawsuit/" rel="nofollow">博客</a> 中也写道，撤诉通知不是判决，Google 在其中没有作出任何让步。因此，CEO 所说的“承认没有依据”是 SerpApi 一方的看法，法院没有作出这一认定。

## Reddit 为什么也起诉 SerpApi

Reddit 比 Google 更早起诉。2025 年 10 月 22 日，它在纽约南区联邦地区法院提起诉讼，案号 1:25-cv-08736-PAE，主审法官是 Paul A. Engelmayer。被告是 SerpApi、Oxylabs、AWMProxy 和 Perplexity。案卷见 <a href="https://www.courtlistener.com/docket/71720563/reddit-inc-v-serpapi-llc/" rel="nofollow">Reddit 诉 SerpApi 等</a>。

Reddit 的说法是，这些公司在无法直接大量获取 Reddit 内容的情况下，转而绕过 Google 的保护措施，从搜索结果里拿走含有 Reddit 内容的页面。诉状用了一个比喻：就像抢银行的人知道进不了金库，于是去抢运钞车。

诉状还写了两件具体的事。Reddit 称，它在 2024 年 5 月向 Perplexity 发出过停止侵权函。它还称，自己建了一个只有 Google 能爬取的测试帖，其中放了一个不常见的字符串，并通过 robots.txt 只允许 Google 的爬虫访问。Reddit 称，几个小时后，用这个字符串在 Perplexity 上查询，就能得到这篇帖子的内容。这些都是 Reddit 的指控。

另一个常被引用的数字是“近 30 亿”。Reddit 在起诉状和第一次修改诉状中都称，2025 年 7 月的两周内，SerpApi、Oxylabs 和 AWMProxy 绕过 Google 的技术控制措施，未经授权自动访问了近 30 亿个含有 Reddit 文字、链接、图片和视频的搜索结果页。

这是 Reddit 的指控，法院还没有认定这一数字。原文只点了这三家抓取公司，没有把 Perplexity 算进去。

2026 年 7 月 31 日，法院大体上驳回了 SerpApi 和 Perplexity 的驳回动议。针对两家公司的规避技术措施主张、针对 SerpApi 的提供规避工具主张，以及针对两家公司的纽约州民事共谋主张，得以继续审理。

针对 SerpApi 的另一项 DMCA 主张，以及针对两家公司的不当得利和不正当竞争主张，则被驳回。裁定见 <a href="https://storage.courtlistener.com/recap/gov.uscourts.nysd.651592/gov.uscourts.nysd.651592.104.0.pdf" rel="nofollow">2026 年 7 月 31 日意见</a>。

8 月 28 日，SerpApi 提交答辩，并依据《谢尔曼法》第 2 条反诉 Reddit 垄断和企图垄断。

12 月 2 日，法院对 Oxylabs 作出类似裁定：两项规避相关主张继续审理，另一项 DMCA 主张以及不当得利、不正当竞争主张被驳回。见 <a href="https://storage.courtlistener.com/recap/gov.uscourts.nysd.651592/gov.uscourts.nysd.651592.204.0.pdf" rel="nofollow">2026 年 12 月 2 日意见</a>。

截至 2026-12-21 打开案卷时，最后一条已知提交日期仍是 12 月 14 日。Reddit 案仍在证据开示阶段，没有最终判决。

## 同样是 SearchGuard，为什么两个案子走向不同

差别主要在 DMCA 对“授权”的要求，以及起诉方站在什么位置。

DMCA 第 1201 条保护的，是版权所有者设置、或经版权所有者授权设置的技术措施。加州法院在 7 月 20 日认为，Google 没有提出事实，可以推断 SearchGuard 是经版权所有者授权部署的。Google 展示的很多内容来自别人，它自己是获得授权展示内容的一方，这些内容的版权所有者另有其人。早期诉状只笼统提到许可，没有说明许可条款是否授权它用 SearchGuard 保护这些内容。

Reddit 的位置不同。纽约法院在 7 月 31 日认为，Reddit 的诉状足以说明，用户通过用户协议和公开内容政策授权 Reddit 保护他们的内容，也足以说明 Reddit 授权 Google 部署保护措施。这只是驳回动议阶段对起诉是否成立的判断，法院还没有最终认定授权关系成立。Reddit 与 Google 的合同当时也没有提交给法院。

两个法院还互相作了区分。纽约法院指出，Google 案被驳回，是因为那个案子自己的诉状写法。加州法院在 11 月 9 日的裁定中引用了纽约法院的意见，并指出 Google 没有像 Reddit 那样说明自己从用户处获得了授权。

公开可见，也不等于没有版权。SerpApi 和 Perplexity 曾辩称，SearchGuard 拦截的是自动访问，真人用户仍能顺利看到同样的内容。纽约法院没有接受这一辩护，认为 SearchGuard 并没有让结果页变成可以随意读取，并指出 DMCA 没有把针对批量访问的保护措施排除在外。不过，内容是否受版权保护，仍要看它本身是否具有原创性，不能因为公开就一概而论。

两个案子都没有就实体问题作出最终判决。纽约案只走到了“指控足以继续审理”这一步，加州案则以 Google 主动撤诉结束。

## 如果改用账号登录抓取，争议会落在哪里

如果第三方不再绕过未登录状态下的拦截，而是用账号登录后再抓取，争议的重心可能会变。登录之后，更直接的问题往往是有没有违反服务条款、有没有越过访问限制。这是根据已有判例和条款作出的分析。目前没有法院就登录后抓取 Google 搜索结果作出判决。

hiQ Labs 诉 LinkedIn 提供了一个参照。2022 年 11 月 4 日，法院在违约问题上部分作出简易判决，认定 hiQ 雇用的兼职人员用虚假身份注册 LinkedIn 账号，违反了用户协议，hiQ 要为此负责。见 <a href="https://www.courtlistener.com/opinion/11312504/hiq-labs-inc-v-linkedin-corporation/" rel="nofollow">hiQ 诉 LinkedIn 简易判决</a>。

2022 年 12 月 8 日，双方达成同意判决：hiQ 向 LinkedIn 支付 50 万美元，并被永久禁止违反 LinkedIn 用户协议访问和使用该网站，包括未经书面许可用自动方式访问或复制数据，无论是否登录账号。这是双方同意的结果，法院没有在实体审理后作出这一判决，没有先例效力。

Meta 诉 Bright Data 则说明，登录与否会影响条款是否适用。2024 年 1 月 23 日，加州北区法院认为，没有证据表明 Bright Data 抓取的不只是公开数据，也没有证据表明它用自己的账号抓取，因此它是未登录的访客，不受用户条款约束。

法院还认为，用自动程序绕过验证码，不同于访问有密码保护的网站。见 <a href="https://storage.courtlistener.com/recap/gov.uscourts.cand.406956/gov.uscourts.cand.406956.181.0.pdf" rel="nofollow">Meta 诉 Bright Data 裁定</a>。

Google 现行 <a href="https://policies.google.com/terms?hl=en-US" rel="nofollow">服务条款</a> 页面标注 2026 年 7 月 30 日生效，2026-12-21 打开时仍是这一版。条款禁止垃圾请求、入侵，以及绕过 Google 的系统或保护措施；禁止创建虚假账号或虚假内容；禁止为了违反条款而隐瞒或谎报身份。关于自动访问，条款禁止的是违反网页上机器可读指令的自动访问，例如 robots.txt 不允许的爬取。条款没有禁止一切自动访问。

SerpApi 对登录限制的说法是，它只收集 Google 公开的结果，无法收集登录之后才能看到的结果，因为它不使用 Google 账号访问搜索。这一说法见 <a href="https://www.seroundtable.com/google-search-login-30-results-42783.html" rel="nofollow">Search Engine Roundtable 对登录限制的报道</a>。

所以，批量用账号登录去抓取，更可能被放进违约、虚假身份和绕过保护措施这些框架里讨论。能不能成立，要看具体怎么登录、用的是谁的账号、有没有隐瞒身份。这种做法目前没有被法院认定违法，也无法据此预测 Google 如果再起诉会赢还是会输。

## 诉讼之外：Google 在技术上继续收紧

诉讼之外，2026 年下半年 Google 对搜索结果的技术限制明显增多。

6 月 23 日，有人在 X 上发现，部分结果链接被改写成 google.com/goto 跳转，点击后才到真实页面。8 月 26 日，这种跳转大范围推开，Google 确认正在部署技术措施应对不断变化的滥用形式。对抓取方来说，要拿到真实地址，往往得再请求一次跳转。

登录和等待页也多次出现在测试中。8 月 3 日，有测试在无痕模式下翻过前几页后看到“请登录以验证你是真人，并查看更多结果”。9 月 1 日出现过不要求登录、但要等按钮可点的“Verifying your request”页面。11 月中旬，又有测试在第一次搜索时就被要求登录。

12 月 16 日起，桌面端未登录用户从第 4 页开始看到登录提示，提示文字是“Sign in to verify you're a human and see more results.”。Google 确认第三页之后需要登录，理由是打击垃圾内容和滥用，其中包括自动抓取。

这项限制是否覆盖全球，报道没有说清。手机端是否受影响，说法也不一致。

Android Authority 和 The Verge 的测试显示手机浏览器没有受影响，但 Keyword.com 称在手机端测试中也遇到了登录页。The Verge 同时写明，报道没有确认这项限制是否全球生效。见 <a href="https://www.theverge.com/tech/1057988/google-is-limiting-search-results-for-users-who-arent-signed-in" rel="nofollow">The Verge 对未登录限制的报道</a>。

对依赖 Google 排名数据的工具，公开说法并不一样，而且几天内就有更新。

Ahrefs 在 12 月 18 日称第 30 名之后的排名暂时不显示。Semrush 的 Organic Research 暂停一天后，于 12 月 17 日开始恢复，其 Position Tracking 称仍照常采集前 100 名。

AccuRanker 在 12 月 16 日称第 31 到 100 名暂时沿用上次的数据，12 月 17 日又更新说暂时修好了，第 4 到 10 页重新采集，但没有说明怎么做到的。Keyword.com 截至其页面标注的 12 月 16 日更新，仍只跟踪前 30 名，低于 30 名的沿用上次排名。SerpApi 称无法提供第 3 页之后的结果。

这些都是各家自己的说法。截至 2026-12-21，我没有逐家复测。

12 月 16 日的限制比 Google 撤诉早一天。目前没有任何来源证实这两件事有因果关系，SerpApi 首席执行官也表示不知道两者是否有关。

Google 撤诉，结束的是这一次诉讼。撤诉保留了再次起诉的权利，Google 也表示会保留法律选项。Reddit 起诉 SerpApi 等公司的案件仍在审理。同一套 SearchGuard，在两个法院、两种起诉方位置下，走到了不同阶段。登录之后再抓取会碰到什么法律问题，目前也还没有针对 Google 的判决。
