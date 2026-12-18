---
title: "2026年国内API中转站深度对比测评：六家平台的模型、价格、发票与接入怎么选？"
headline: "2026年六家API中转站对比：模型覆盖、公开价格、发票和接入"
description: "截至2026年12月18日：对照88code、reclaude、easyrouter、zenmux、crun、GalaxisRouter六家。看模型从哪来、公开价目页链到哪，以及页面有没有写开发票；近72小时服务可用性附了中转查截图，不当成长期承诺。单价以各站当时页面为准，下单前再对一下。"
summary: "六家中转站对照：模型从哪来、怎么接入、公开价格页和发票。近 72 小时服务可用性看中转查，只覆盖这三天。"
date: 2026-05-28
lastmod: 2026-12-18
updatedDate: 2026-12-18
translationKey: "api-zhongjuanzhan-duibi-ceping-2026"
featureimage: "images/api-web/api-web-compare-cover.jpg"
tags: ["API中转站", "Claude", "ChatGPT", "AI工具", "开发者"]
categories: ["工具"]
robots: "index,follow,max-image-preview:large"
showHero: true
showSummary: true
showTableOfContents: true
showReadingTime: true
showDateUpdated: true
---

2026 年六家国内 API 中转站，按模型、价格、发票和接入来选：一个 Key 调很多模型选 [zenmux](https://zenmux.ai/?utm_source=jerrykik.github.io&utm_medium=referral&utm_campaign=api-zhongjuanzhan-duibi-ceping-2026)，视频和图像选 [crun](https://crun.ai/zh?utm_source=jerrykik.github.io&utm_medium=referral&utm_campaign=api-zhongjuanzhan-duibi-ceping-2026)，Claude Code / Codex 要人民币和发票选 [GalaxisRouter](https://galaxisrouter.com/sign-up?aff=GQEv)。

## 中转站是什么？为什么开发者需要它？

OpenAI、Claude 的官方域名在国内经常打不开，官方又多半只收海外信用卡，注册还要海外手机号。中转站给你一个 Base URL 和一把 Key，用来调 GPT、Claude、Gemini，有的还能调图像和视频。

官方 Claude Opus 用得猛，一天几十到上百美元都有。中转站靠批量采购、企业协议或地区价差打折，宣传里常见三折到一折。真实单价以各站价目页为准。

用之前先知道这几件事：

- 付了 Opus 的钱，跑出来的可能是 Haiku 或别的模型。本站另有一篇 [低价买 Claude Token 和中转站怎么赚钱](/articles/how-to-buy-cheap-claude-tokens-china-transfer-station-2026/)。
- 号池类在官方收紧风控时更容易断。
- 有的站会留 Prompt 和输出，拿去训练或倒卖。超低价站更常见这种做法。
- 没授权就转售境外模型 API，在数据出境和生成式 AI 监管上有法律风险，见 [API 转售的法律风险](/articles/ai-suanli-tao-li-api-zhuan-shou-hui-chan-falv-fengxian-2026/)。能核对到来源的聚合站，比纯号池好查。

---

## 用什么标准来测评？

三件事：

- **模型和来源**：覆盖哪些模型；Key 是官方或授权渠道，还是号池、逆向。来源决定以后还能不能查、会不会突然断。近 72 小时服务可用性看中转查。
- **怎么接**：文档里有没有示例；能不能自己建 Key，兼容 OpenAI 或 Anthropic；充值和用量在不在同一张后台里。
- **怎么收费**：按 Token、包月，还是先充积分。宣传折扣和页面上的单价分开看。
- **发票和售后**：公开页写没写发票、客服或质保。

---

## Claude Code垂直平台测评（号池类）

这两家主要给重度用 Claude Code 的人，靠共享 Max/Pro 额度或号池把价格压低。共享账号的限制和风控，可以对照 [ChatGPT Plus 共享和合租](/articles/chatgpt-plus-shared-account-risks-limits-guide-2026/)。号池在官方收紧风控时容易断，Anthropic 加上身份和活体验证之后更明显，见 [Claude 实名验证](/articles/claude-identity-verification-openai-assist-analysis-2026/)。

### [88code.org](https://www.88code.ai/?utm_source=jerrykik.github.io&utm_medium=referral&utm_campaign=api-zhongjuanzhan-duibi-ceping-2026)
![88code.org](images/api-web/88-code.webp)
- **来源**：号池。2026-12-18 公开在售套餐写的是 Claude Code 和 Codex。
- **接入**：能建 API Key，按 Token 扣。文档大多是截图。
- **价格**：公开在售接口只有三档按量，更新时间 2026-03-10：¥66 对应 $180，¥998 对应 $3200，¥5288 对应 $18000。说明里写 CC 目前动态 2–3 倍率。文档站套餐页仍标 2025-11-15，上面还有 PLUS ¥198、PRO ¥398、MAX ¥698，和这个接口对不上。以登录后结算页为准。我自己用的时候经常不可用。
- **推荐指数：★☆☆☆☆**，只适合短期试。

### [reclaude.ai](https://reclaude.ai/?utm_source=jerrykik.github.io&utm_medium=referral&utm_campaign=api-zhongjuanzhan-duibi-ceping-2026)
![reclaude.ai](images/api-web/reclaude.webp)
- **来源**：号池拼车，共享官方订阅账号，直连 Claude。高峰期会受风控影响。
- **接入**：必须装 ReClaude 客户端。Claude Code，以及 Claude 桌面端的 Chat / Cowork / Design；文档还写了 VS Code 和 Cursor。不能拿普通 API Key 按 token 自己调。
- **价格**：官网和文档一致，文档最后修改 2026-12-08。Max 两人拼车 ¥800/月，独享 Max ¥1500/月，独享 Ultra ¥2800/月。按订阅额度计费。按量套餐 2026-10-28 下线。Codex 是另一套组织，不在这三档里。文档写了封号换号质保。
- **推荐指数：★★★☆☆**。能接受必须用客户端的人可以看。

号池能把价格压得很低，中断也多。预算紧、断了能等的人可以用；要一直在线的生产调用，别放在这里。

---

## 通用多模型聚合平台测评（更推荐）

这四家对外说对接官方或授权渠道，接口按 OpenAI 那套来，模型比号池多，适合接到自己的程序里。

### [easyrouter.io](https://easyrouter.io/?utm_source=jerrykik.github.io&utm_medium=referral&utm_campaign=api-zhongjuanzhan-duibi-ceping-2026)
![easyrouter.io](images/api-web/easyrouter.webp)
- **来源**：页面上写的是云厂商合作。
- **接入**：标准 API，建 Key 就能用，后台看得清用量。
- **模型与价格**：2026-12-18 价格页公开 143 个模型，名称见后面的模型对照。`gpt-5.1-codex` 现价输入 **$1.25 / 1M**、输出 **$10 / 1M**。写到 2026/5/30 的 8.5 折不在这张表上。全表在 [价格页](https://easyrouter.io/pricing)。
- **推荐指数：★★★☆☆**。

### [zenmux.ai](https://zenmux.ai/?utm_source=jerrykik.github.io&utm_medium=referral&utm_campaign=api-zhongjuanzhan-duibi-ceping-2026)
![zenmux.ai](images/api-web/zenmux.webp)
- **来源**：页面写官方或授权渠道。定价页写 100+ 模型，名称见模型对照，含图像和视频。多提供商切换和边缘加速是他们自己的说法，我没有做长期压测。
- **接入**：一个 Key 走 OpenAI、Anthropic、Google Vertex。有网页聊天，也能生图、生视频。后台能看 Token 和费用。定价页写可接 Claude Code / Codex。
- **价格**：Builder 月费 $0 / $20 / $100 / $200，限流 10–15 次/分钟，页上写这档不用于生产。按量另计，充值赠 10% 额度。单价在 [模型列表](https://zenmux.ai/models)。他们写了补偿：输出幻觉、延迟高或效果差。规则以文档为准。
- **推荐指数：★★★★★**。要一个 Key 管很多模型、又希望来源能对上官方渠道时，我把它放在前面。

### [crun.ai](https://crun.ai/zh?utm_source=jerrykik.github.io&utm_medium=referral&utm_campaign=api-zhongjuanzhan-duibi-ceping-2026)
![crun.ai](images/api-web/crun.webp)
- **来源**：多家厂商 API 聚合。视频、图像、3D 的名称见模型对照。
- **接入**：按 OpenAI 接口，改地址就能迁。有监控、日志和调试，也有网页聊天。
- **价格**：充值按美元。$5 为 200 积分/$，$50 省 3%（206 积分/$），$500 省 6%（212），$1250 省 12%（224）。站点写过最高省 70%，这是宣传，我没有逐项对过账单。
- **推荐指数：★★★★☆**。视频、图像调用多的时候更对口。

### [GalaxisRouter](https://galaxisrouter.com/sign-up?aff=GQEv)
![GalaxisRouter](images/api-web/galaxisrouter.jpg)
- **来源**：一个 Key 调 Claude 和 GPT，兼容 OpenAI / Anthropic。Claude 通道、Codex 通道各一个折扣，同一通道里折扣相同。名称见模型对照。
- **接入**：Windows 10/11、macOS 12+。下载客户端，登录后点「一键接入」。Claude Code、Codex 和两边的桌面版都能开。Cursor、Cline、Roo Code 按页内教程填自定义 API。自己的程序改一行地址。
- **价格**：1 元 = 1 美元额度，按用量扣，没有月费，余额用完就停。微信、支付宝可充。2026-12-18 首页汇率 7.30，Claude 通道 **3 折**，Codex 通道 **0.7 折**。注册有体验额度。逐模型价以首页当时的表为准。
- **发票**：页面写了增值税普票、专票和对公。
- **推荐指数：★★★★☆**。要跑 Claude Code / Codex，又要用人民币、要发票的人，看这家。

---

## 六家对照

| 平台 | 来源 | 模型 | 怎么接 | 计费 | 价格 | 推荐 | 适合 |
|---|---|---|---|---|---|---|---|
| 88code.org | 号池，常不可用 | Claude Code、Codex | 截图文档 | 按 Token | 在售三档按量：¥66/$180、¥998/$3200、¥5288/$18000 | ★☆☆☆☆ | 短期试 |
| reclaude.ai | 号池拼车 | Claude Code 和桌面端 | 必须客户端 | 月套餐 | 两人拼车 ¥800，独享 Max ¥1500，独享 Ultra ¥2800；按量已下线 | ★★★☆☆ | 能接受客户端的 Claude 用户 |
| easyrouter.io | 云厂商合作 | Claude、GPT、Codex、Gemini、DeepSeek | 建 Key 即用 | 按 Token | gpt-5.1-codex 现价 $1.25 / $10，8.5 折已不在表上 | ★★★☆☆ | 要接近官方价 |
| zenmux.ai | 页面写官方或授权 | Claude、GPT、Codex、Gemini、DeepSeek | 一个 Key，多协议 | 月费 $0–$200，或按量 | 按量充值赠 10%；模型单价看模型页 | ★★★★★ | 一个 Key 管很多模型 |
| crun.ai | 多家 API 聚合 | Claude、GPT、Gemini、DeepSeek | OpenAI 接口 | 美元换积分 | $5 起，最高档省 12%；「省 70%」是站方宣传 | ★★★★☆ | 视频、图像多 |
| GalaxisRouter | 客户端一键接入 | Claude、GPT、Codex | 桌面客户端 | 1 元 = 1 美元额度 | Claude 3.0 折，Codex 0.7 折，页面汇率 7.30 | ★★★★☆ | 人民币结算，还要发票 |

> 星级按来源、接入和当时看到的价格打。号池断得多，星就低。单价以各站页面为准。

## 模型对照（截至 2026-12-18）

| 平台 | Claude | GPT | Codex | Gemini | DeepSeek |
|---|---|---|---|---|---|
| 88code | 支持 | 未列出 | 支持 | 未列出 | 未列出 |
| reclaude | 支持 | 未列出 | 支持 | 未列出 | 未列出 |
| easyrouter | 支持 | 支持 | 支持 | 支持 | 支持 |
| zenmux | 支持 | 支持 | 支持 | 支持 | 支持 |
| crun | 支持 | 支持 | 未列出 | 支持 | 支持 |
| GalaxisRouter | 支持 | 支持 | 支持 | 未列出 | 未列出 |

上面五列以外，公开目录里还有这些名称：

| 平台 | 其他模型 |
|---|---|
| 88code | 无 |
| reclaude | 无 |
| easyrouter | Grok、GLM、Kimi、Qwen、Wan、Veo、HappyHorse |
| zenmux | Flux、Kling、Wan、Seedance、HappyWan、Muse、Nano Banana、Veo |
| crun | Veo、Wan、Seedance、Kling、PixVerse、MAGI、Tripo、混元、Nano Banana |
| GalaxisRouter | 无 |

## 价格页和发票（截至 2026-12-18）

单价会变。这张表只写去哪看价、公开页有没有写发票。

| 平台 | 价格页 | 发票 |
|---|---|---|
| 88code | 文档包月表和在售接口对不上，金额见上面对照表。<a href="https://docs.88code.org/88code/pricing.html" rel="nofollow">套餐说明</a>标 2025-11-15。以登录后结算页为准。 | 公开页没有发票说明，是否支持不确定。页面上写的售后是 QQ 群或一对一技术支持。 |
| reclaude | 三档月费见对照表。文档修改于 2026-12-08：<a href="https://docs.reclaude.ai/account/subscription" rel="nofollow">订阅说明</a>。活动以 <a href="https://reclaude.ai/" rel="nofollow">reclaude.ai</a> 套餐页为准。 | 支持。订单详情可申请电子发票，普通发票或专用发票，说明见 <a href="https://docs.reclaude.ai/account/billing" rel="nofollow">账单</a>。另有封号换号质保。 |
| easyrouter | 模型单价：<a href="https://easyrouter.io/pricing" rel="nofollow">easyrouter.io/pricing</a>。读法见 <a href="https://docs.easyrouter.io/zh/docs/guide/pricing" rel="nofollow">定价文档</a>。 | 支持下载电子发票。已支付订单在控制台「充积分 \| 账单」里下，见 <a href="https://docs.easyrouter.io/zh/docs/guide/billing" rel="nofollow">充值与支付</a>。客服邮箱 `service@easyrouter.io`。 |
| zenmux | 套餐：<a href="https://zenmux.ai/pricing" rel="nofollow">zenmux.ai/pricing</a>。模型单价：<a href="https://zenmux.ai/models" rel="nofollow">模型列表</a>。 | 文档写明充值或订阅后，可在 Billing 下载 PDF 发票：<a href="https://zenmux.ai/docs/zh/guide/invoice.html" rel="nofollow">下载发票</a>。技术支持 `support@zenmux.ai`，商务 `bd@zenmux.ai`。 |
| crun | 积分和模型价：<a href="https://crun.ai/zh/pricing" rel="nofollow">crun.ai/zh/pricing</a>。模型目录：<a href="https://crun.ai/zh/models" rel="nofollow">crun.ai/zh/models</a>。 | 公开价格页没有发票说明，是否支持不确定。 |
| GalaxisRouter | 首页逐模型价，不用登录：<a href="https://galaxisrouter.com/" rel="nofollow">galaxisrouter.com</a>。 | 页面写明可开增值税普通发票和专用发票，也支持对公。在客户端提交，或走页内「商务与开票」。 |

---

## 中转查：近 72 小时服务可用性

上面六家按模型、价格、售后和发票打星。服务可用性不进星级，这一项用 <a href="https://zhongzhuancha.com/transit" rel="nofollow">中转查</a> 的标准：近 72 小时，真实补全请求有没有做完。

![中转查总榜，2026-12-18 打开](images/api-web/zhongzhuancha.png)

中转查的评估标准：

- **可用**：规定时间内返回了完整回答，超时但最后返回了，也算可用。登录失败、模型不支持、请求报错算失败。`可用率 =（按时成功 + 慢但成功）÷ 全部请求`
- **按模型**：GPT、Claude、Gemini 分开计。同一模型有多条通道时，通过次数相加，再除以请求次数相加。没监测，或一次都没通过，写 N/A。
- **首字延迟**：单独列，不进可用率。多条通道按各自通过次数加权，四舍五入到毫秒。
- **众测**：另一项，不并进可用率。有标准答案的题，做对计 1，做对一半计 0.5，再除以已判题数。画图题不计。
- **排序**：可用率从高到低；相同则请求次数多的在前；再相同按站名。

---

## 选型建议（2026年12月）

| 你要做什么 | 看哪家 | 原因 |
|---|---|---|
| Claude Code，预算很紧，断了能等 | reclaude（短期）或 zenmux | reclaude 必须用客户端，价格低；zenmux 来源写的是官方或授权渠道 |
| 一个 Key 调很多模型，接到自己的程序 | **zenmux.ai** | 模型多，按量和订阅都有，文档写了补偿 |
| 视频、图像调用多 | **crun.ai** | 多模态目录长，按积分阶梯计价 |
| 价格接近官方，接口直接建 Key | easyrouter.io | 云厂商合作渠道，按 Token |
| Claude Code / Codex，人民币按量，还要发票 | **GalaxisRouter** | 客户端一键接入，Claude 3 折、Codex 0.7 折，页面写了普票、专票和对公 |

{{< warning-box title="下单前我一般先做这几步" level="warning" >}}

1. 来源对得上官方或授权渠道的，优先看 zenmux、crun、easyrouter 这一类。转售的法律边界见 [API 转售的法律风险](/articles/ai-suanli-tao-li-api-zhuan-shou-hui-chan-falv-fengxian-2026/)。
2. 长期写「1 元百万 Token」「无限额度」、又说不清 Key 从哪来的号池，我不放进生产。
3. **前期别大量充值。** 先小额充一笔，稳定用一个月，看输出效果和请求成功率，再决定要不要加钱。这个模型如果在中转查里有样本，一个月里也可以对照近 72 小时的通过次数。后台对账顺手看一下。
4. 重要项目准备 2 到 3 把 Key，一家断了还能切。
5. 活动价看页面上的截止日期，过期的（比如 easyrouter 写到 2026/5/30 的那档）不要再当现价。不着急的话，可以等常见的大型节假日活动，或者限时秒杀再买。

{{< /warning-box >}}

---

## 小结

中转站省的是海外卡和网络，换来的是你要自己核对来源、单价和发票。号池和日志被留用的情况，见 [低价 Claude Token](/articles/how-to-buy-cheap-claude-tokens-china-transfer-station-2026/)。

一个 Key 调很多模型，我先看 [zenmux.ai](https://zenmux.ai/?utm_source=jerrykik.github.io&utm_medium=referral&utm_campaign=api-zhongjuanzhan-duibi-ceping-2026)。视频和图像多，看 [crun.ai](https://crun.ai/zh?utm_source=jerrykik.github.io&utm_medium=referral&utm_campaign=api-zhongjuanzhan-duibi-ceping-2026)。Claude Code、Codex 要用人民币和发票，看 [GalaxisRouter](https://galaxisrouter.com/sign-up?aff=GQEv)。已经在监测里的站，再打开 <a href="https://zhongzhuancha.com/transit" rel="nofollow">中转查</a> 看近 72 小时服务可用性，别只看宣传折扣。
