---
title: "GPT-6.3 Astra做视频靠写代码，不是Sora替代：Codex实测与限制"
headline: "GPT-6.3 做视频，靠的是写代码"
description: "截至2026年12月13日：我对照官方博客与API模型页，又在Codex用GPT-6.3 Astra做了苏州宣传片两版。它做视频靠写代码再渲染出片，不是Sora那种直接吐画面。文里写清Work与Codex入口、适合的动画动效题材、持续模式、成片改法与硬限制，以及Sora停服后为何没有一对一替代。"
summary: "截至2026年12月13日：我对照官方博客与API模型页，又在Codex用GPT-6.3 Astra做了苏州宣传片两版。它做视频靠写代码再渲染出片，不是Sora那种直接吐画面。文里写清Work与Codex入口、适合的动画动效题材、持续模式、成片改法与硬限制，以及Sora停服后为何没有一对一替代。"
date: 2026-12-13
lastmod: 2026-12-13
updatedDate: 2026-12-13
translationKey: "gpt-6-3-astra-code-driven-video-not-sora-2026"
tags: ["GPT-6.3", "Astra", "Codex", "AI视频", "OpenAI"]
categories: ["教程"]
robots: "index,follow,max-image-preview:large"
featureimage: "images/gpt-6-3-astra/pipa.jpg"
showHero: true
heroStyle: "basic"
showSummary: true
showTableOfContents: true
showReadingTime: true
showDateUpdated: true
images:
  - images/gpt-6-3-astra/pipa.jpg
---

12 月 11 日，OpenAI 发了 GPT-6.3 Astra。<a href="https://x.com/OpenAI/status/2131466959531442389" rel="nofollow">官方发布帖</a>配了一段视频，还写明这段也是它做的。我当时心里第一句就是：Sora 的替代来了？

我在 Codex 里做了两版苏州宣传片《一弧姑苏》，又对照了官方博客、API 模型页和帮助中心。**这两版片子都是 GPT-6.3 Astra 先写代码，再由程序渲染出画面。** 如果你想像用 Sora 那样，输入一句话就让视频模型直接生成镜头，两者的做法有很大差别。按当时的官方说明，Sora 停止服务后还没有一对一的替代产品。

先看新版成片，24 秒。建议开着声音看一遍，再静音看一次。第 8.5 秒听到评弹的拨弦声时，留意手指有没有动。第 9 秒看苏扇有没有被画框裁掉，第 10 秒再看镜头如何转到水巷。后面我会把最容易看漏的半秒拆成 12 帧。

<video controls playsinline preload="metadata" poster="/ai-subscribe-guide/media/gpt-6-3-suzhou/bridge.jpg" src="/ai-subscribe-guide/media/gpt-6-3-suzhou/v2.mp4" aria-label="新版《一弧姑苏》，24 秒">
</video>

<a href="/ai-subscribe-guide/media/gpt-6-3-suzhou/v2.mp4">下载新版 MP4</a>

能力、入口、限制这些，以 2026-12-13 我查到的公开资料和这次实测为准。

## 视频是渲染出来的

GPT-6.3 Astra 自己吐出来的是文字。API 模型页写得很死：输入可以是文字、图片和音频，输出只有文字，视频接口 `v1/videos` 也不支持。

画面从哪来？它写代码，工具再渲。<a href="https://openai.com/index/introducing-gpt-6-3-astra/" rel="nofollow">官方博客</a>把进步归到视觉推理和写代码变强。说白了就是：更能贴着分镜走，动作顺一点，某一格不对也能让你改。

开发文档里有一节叫 Code-driven animation，讲的是用 WebGL、Blender 这类工具，靠代码做 2D、3D 动画。文档也补了一句：这些只是例子，别写成必须用它们。

OpenAI 开发者账号说过，发布片是 GPT-6.3 Astra 自己做的，旁边有一点人工协助。员工后来又补：开头钢琴是别人弹的，拼接和剪辑团队也下场了。

还有人描述过流程：写 Python，OpenCV 对齐镜头，FFmpeg 渲染，再逐帧看转场。这是参与者的说法，官方博客没列完整工具单。

「整段视频都是它做的」别听成无人值守。主活它干，人还在旁边定方向、收尾。

## 第一版提示词：一句话能出片，扇面却被裁掉了

最开始我只给了一句话。

> 帮我复刻最近很火的圆弧中国宣传片视频，做一个同款，极具美感的苏州宣传片视频。

第一轮，Codex 在工作区里找到一条潮汕版参考片，照着节奏做了 20 秒。拱桥接黛瓦，荷叶接荷花，蚕茧接丝线。单看几张图，颜色和材质都挺漂亮。连起来播，问题立刻出来。

<video controls playsinline preload="metadata" poster="/ai-subscribe-guide/media/gpt-6-3-suzhou/first.jpg" src="/ai-subscribe-guide/media/gpt-6-3-suzhou/v1.mp4" aria-label="第一版《一弧姑苏》，20 秒">
</video>

<a href="/ai-subscribe-guide/media/gpt-6-3-suzhou/v1.mp4">下载第一版 MP4</a>

就拿苏扇这一镜说。上半屏是深蓝色背景和「苏扇」两个字，下面能看到扇骨折痕、屋顶和半截水巷。可我想看的是扇面上画的苏州。再往下还有什么？画面已经切走了。

![第一版约 9.33 秒的苏扇](/images/gpt-6-3-astra/fan1.jpg)

我当时又问了它一句。

> 为什么这种圆弧下半部分展示都无法完整

它先说底图就不完整，后期缩放也救不回来。后来我把原作项目链接丢过去，Codex 拿**同一张底图**重新取景，右边多露出水面和桥洞——说明第一版确实裁掉了原本就有的内容。可挪完以后，画面里还是缺一条能接到下个镜头的船。

![第一版与同一底图等比重新取景的对照](/images/gpt-6-3-astra/compare.jpg)

取景对照也可以直接看这段 6 秒（里面还有苏绣和昆曲头饰）：

<video controls playsinline preload="metadata" poster="/ai-subscribe-guide/media/gpt-6-3-suzhou/compare.jpg" src="/ai-subscribe-guide/media/gpt-6-3-suzhou/framing.mp4" aria-label="6 秒取景对照">
</video>

<a href="/ai-subscribe-guide/media/gpt-6-3-suzhou/framing.mp4">下载取景对照 MP4</a>

## 第二版提示词：一个 GitHub 链接，换了做法

那个链接指向 <a href="https://github.com/zahT3/china" rel="nofollow">zahT3 开源的《China》项目</a>。我给的指令也很短：

> 你再学习一下

看完取景对照，又补了四个字：

> 给出新版

这一步真正管用的，是终于有了能对照的做法。原作者在<a href="https://github.com/zahT3/china/blob/main/教程.md" rel="nofollow">制作教程</a>里写过一个很像我们第一版的坑：同一句圆弧要求塞给每张图，山、梯田、画卷都会被捏成差不多的形状。

原项目的做法是：先找出物体本身的弧线，再调取景，让弧顶尽量落在画面高度 50.5% 附近。新版用到了原项目的 <a href="https://github.com/zahT3/china/blob/main/china-v5-claude/lock.py" rel="nofollow">lock.py</a>，素材也重新生成过。遇到要保住人物、扇面、建筑的镜头，就单独挪位置。

**苏扇这一镜，最后反而是放松对圆弧的要求才好看。** 新版把扇顶放到画面高度约 41%，下面水巷多留了一截。这次能看见扇子上的船了。下一秒，纸上的拱桥换成水巷里的石桥，船也从一笔墨变成桥下的摇橹船。

![新版第 9 秒的扇面与第 10 秒的水巷](/images/gpt-6-3-astra/transition.jpg)

当然，底图也换了，取景、镜头顺序和配乐都动过。新版变好，不是因为我丢了一个链接就完事。

两版数字对照：

| 成片 | 第一版 | 第二版 |
| --- | --- | --- |
| 时长 | 20 秒 | 24 秒 |
| 镜头数 | 23 | 33 |
| 帧率 | 30 fps | 24 fps |
| 总帧数 | 600 | 576 |
| 画面尺寸 | 1920 × 1080 | 1920 × 1080 |

新版 33 个镜头里，17 个正好半秒，另有 5 个各只有 6 帧。蚕茧加丝线一共半秒，刚好够辨认质感；演员也只给半秒，就很难判断她究竟做了什么。

![评弹、月洞门和金鸡湖三个镜头](/images/gpt-6-3-astra/scenes.jpg)

## 听见了拨弦声，手指动了吗？

新版第 8.5 秒，绿旗袍姑娘坐在窗边，手搭在琵琶上。配乐在这里拨了几下弦。正常速度播，很容易以为自己看见了演奏。

这个镜头从 8.5 秒到 9 秒，每秒 24 帧，一共 12 帧。下面从左到右是第 1、6、12 帧。盯着指尖和琴弦的接触点看：手背上有一道光扫过去，手指几乎一直搭在同一个位置。

![新版评弹镜头，右手局部的首帧、第 6 帧和末帧](/images/gpt-6-3-astra/three.jpg)

全部 12 帧可以看这张拼图：

![评弹镜头右手局部全部 12 帧](/images/gpt-6-3-astra/hands.jpg)

我后来看了渲染代码才明白。前一个琴弦特写里，代码让几根弦短暂振动；切到人物时，用的是一张静态肖像，代码只给它加了移动的光。配乐又刚好在这里拨弦。三条线叠一起，剪辑就能让你「听见」一个画面里根本没发生的动作。

**一句话丢进去，它能交回画面、节奏和声音都齐的短片。你要是把镜头多留给演员两秒，想看清她怎么落指、拨弦、收手，这次的做法就露馅了。**

## 这次 GPT-6.3 到底做了哪部分

我没有自己在剪辑软件里一刀刀剪。Codex 拆分镜，调 ImageGen 出底图，再写 Python，用 OpenCV 做取景、水波、雨丝和镜头运动。拨弦和鼓点是另一个脚本合成的，最后交给 FFmpeg 吐 MP4。

**两版都没有调用专门的视频生成模型。** 片里的苏州也是 AI 画出来的，别拿去当景点实拍资料。

它跟「一句话出真人镜头」根本不是一条路。我这次跑通的是取景、动效和剪辑，不是 Seedance、Sora 那种视频生成。<a href="https://github.com/zahT3/china#怎么做的" rel="nofollow">原作者公开的制作记录</a>里，36 镜中有 14 镜用了 Seedance；我没走那条路。这篇只能说明这套组合做短片成什么样，排不了视频模型的名次。

你要是更关心「从零生成高画质新片」还是「在已有视频上改」，可以对照本站另一篇 [Gemini Omni Flash 与 Veo 的路线对比](/articles/gemini-omni-flash-vs-veo-video-generation-editing-guide-2026/)。

## 在哪里用

帮助中心写得很直：要选 GPT-6.3 Astra，请用 Work 或 Codex。普通聊天窗口的模型列表里没有它。

我这次苏州片就是在 Codex 里做的。底部输入框写着 Work with Codex，右边模型选 GPT-6.3 Astra High。一句话丢进去，它自己跑完再交成片。

![Codex 里选 GPT-6.3 Astra High 做苏州宣传片](/images/gpt-6-3-astra/codex-entry.jpg)

官方博客说，发布当天起向 Plus、Pro、Business、Edu 和 Enterprise 用户，在 ChatGPT 和 Codex 里逐步开放。有的账号可能先在一边看到。Plus 额度紧，做长视频挺吃用量。档位和额度差异，可以先看本站 [ChatGPT 官方订阅指南](/articles/chatgpt-official-subscription-guide-2026/)。

Codex 桌面应用里还有持续模式。选好 GPT-6.3 Astra，点推理滑块旁边的无穷符号就能开。API 里这个模式还是 beta，单个请求最长能跑 24 小时。官方举的例子就是做动画：它自己写个渲染器，灯光调了又调。这个模式会多烧 token。

它也能看你上传的视频，并回答问题。那是看懂视频，跟做出一段视频不是一回事。

## 适合拿它做什么

官方说法、公开案例，再加上我这次苏州片，我觉得它更适合动画、动效和产品介绍：界面动一下、字幕跳一下、转场顺一下。Blender 一类工具也能丢给它搭 3D。已有片子想改节奏、镜头、转场，也可以。渲完了再让它自己回看，挑动作断了、字糊了的地方。

我自己会继续拿它出第一版样片，尤其是试剪。扇面切水巷这种想法，写在分镜表上不好判断；丢到时间线上连两秒，哪里有意思、哪里该重来，一眼就看出来。

要实拍感的真人画面，或者客户片必须看清演员怎么动手，别指望这条路。渲出来的东西更像动画和动效。文旅成片里，关键表演我还是会换成实拍或真视频生成素材，地标和乐器细节也得单独核对。

## 怎么开始（附本次实测提示词）

1. 打开 ChatGPT 的 Work，或者 Codex，在模型列表里选 GPT-6.3 Astra。
2. 把视频说清楚：多长、什么画幅、有哪些镜头、每镜发生什么、镜头怎么动、光线和风格。一句话也能出片，但取景和叙事很容易糊——我第一版就是这样。
3. 要指定格式就直接写，比如输出 1920×1080 的 MP4。
4. 做完以后，让它回看成片，列出问题，再改一轮。我自己的习惯是先静音再暂停：静音看画面能不能自己讲故事，暂停看动作是不是真的发生了。
5. 片子复杂时可以开持续模式，并给一个时间预算。

这次实测实际用过的提示词，按顺序是：

> 帮我复刻最近很火的圆弧中国宣传片视频，做一个同款，极具美感的苏州宣传片视频。

> 为什么这种圆弧下半部分展示都无法完整

> 你再学习一下  
> （附上 <a href="https://github.com/zahT3/china" rel="nofollow">zahT3/china</a> 项目链接）

> 给出新版

## 限制

它不会像视频生成模型那样直接吐画面。成片好不好，看它写的代码，也看当时手里有什么渲染工具。

普通用户在 Work 里能不能直接下载渲好的 MP4，官方没有单独说。公开案例大多在 Codex 里完成，有的还得用本机 Blender 或 FFmpeg。我这次苏州片也是在 Codex 会话里跑完脚本、导出文件的。

时长和分辨率上限，官方也没公布。员工在一条回复里提过 4K ProRes，那是个案，别当成产品规格。

Sora 的网页和 App 在 2026 年 4 月 26 日停了，API 在 9 月 24 日停了。官方写得很清楚：目前没有一对一替代。你要的是「文生真人镜头」，别把 GPT-6.3 Astra 往那个坑里塞。

## 官方参考

1. <a href="https://openai.com/index/introducing-gpt-6-3-astra/" rel="nofollow">Introducing GPT-6.3 Astra</a>
2. <a href="https://developers.openai.com/api/docs/models/gpt-6.3-astra" rel="nofollow">GPT-6.3 Astra 模型页</a>
3. <a href="https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra" rel="nofollow">Using GPT-6.3</a>
4. <a href="https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt" rel="nofollow">Choosing a model in ChatGPT</a>
5. <a href="https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation" rel="nofollow">Sora 停止服务说明</a>
6. <a href="https://x.com/OpenAI/status/2131466959531442389" rel="nofollow">OpenAI 发布帖（含官方视频说明）</a>
7. <a href="https://github.com/zahT3/china" rel="nofollow">zahT3/china（第二版参考项目）</a>
