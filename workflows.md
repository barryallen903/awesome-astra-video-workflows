<a id="top"></a>

# Astra × 视频模型 · 68 条制作记录

[画廊](README.md)　[叙事长片](stories.md)　[片段对照](#compare)　[作者原词](#w-i12)　[编剧原词](#w-e1)　[官方变更](#tools)

[Seedance 2.0 3](#legacy) · [Seedance 2.5 14](#v25) · [可灵 4.5 14](#kl) · [AI 追光 · 可灵 10](#collection) · [Seedance 2.6 15](#v26) · [其他模型和多工具对照 12](#mix)

每个编号对应一个来源入口。68 条中，AI 追光的四个专题共占 25 条（可灵 10、Seedance 3、C++ 机位 5、Muse 7）。其中包括教程与可选方案，未全部实跑。有单片、对照实验、厂商指南和工具文档。片长、花费和效果按来源标注。**作者原词**与**本库练习**分开，后者未做生成测试。

<a id="legacy"></a>

## Seedance 2.0

<a id="w-i0"></a>

### 瓶装广告同镜测试，出片后单独修标签

[かない＠アニメ動画制作lab · YouTube](https://www.youtube.com/watch?v=g3lRDbPfVrM)　GPT-6.3 Astra · C++ · Codex · Seedance 2.0 · Happy Wan · Kie.ai

Astra 生成 C++ 预演，再以八秒产品镜头对照 Seedance 2.0 与 Happy Wan。用本地代码修标签抖动、光效和衣服颜色，交 Astra 回看检查。

2026-12-22 作者简介。03:25 预演、04:50 双模型对比、06:29 局部修订。开头 15 秒用 Happy Wan。额外 API 费用为零只指本地修片。

**练习 · 只改标签**　以下为本库自拟，给预演、成片各附一张相同时间的画面。

```text
用一张透明水瓶的正面照做 8 秒桌面产品镜头。锁定瓶标位置、字号、椭圆瓶盖和液面高度。
0–2 秒是固定的近景。第 2 秒一束窄光从左划入，4 秒时只擦亮瓶身右缘。4–7 秒摄影机向右绕 12 度，瓶身不转。最后 1 秒停稳。
分两版输出视效说明。A 版沿用上述运动，B 版只取消绕拍。两版的光线、景别和时长不动。
从第 0、2、4、6、8 秒附近取样，比对文字的笔画形状和边缘漂移。找不到样本时直接说明，别猜缺失的帧。
```

<a id="w-c12"></a>

### 同一双鞋，材质特写和上脚视角各拍五秒

[Evelyn · OpenArt 中文博客](https://openart.ai/zh-cn/blog/how-to-make-video-ads-with-gpt-6-3-astra/)　GPT-6.3 Astra · Nano Banana Pro · GPT Image 2.5 · Seedance 2.0 Fast

先做鞋照和两张起始帧，Astra 设计两个开场并写动作，经 OpenArt MCP 交 Seedance 生成。

原文有两条广告和用户指令。生成端的两段动作词经过精简。

<a id="w-e2"></a>

### 门店短片，先看照片再试拍开头四秒

[lyanzu-hash · GitHub](https://github.com/lyanzu-hash/marketing-platform/blob/main/README.md#L87-L99) · [制作资料](https://github.com/lyanzu-hash/marketing-platform/blob/main/%E6%9C%AC%E5%9C%B0%E5%95%86%E5%AE%B6%E7%B4%A0%E6%9D%90%E5%88%B6%E4%BD%9C/%E5%95%86%E5%AE%B6%E8%90%A5%E9%94%80%E5%8A%A9%E6%89%8B/live_chat.py#L44-L51)　GPT-6.3 Astra · Seedance 2.0

Astra 根据门店需求和照片逐张说明参考用途，写成 4–15 秒的镜头描述。用户确认后，个人版把文字和最多三张图交给 Seedance 2.0，可单独试开头四秒。

两个入口分别核到 live_chat.py 第 29 行和 live_video.py 第 13 行的模型名。链接直达中文对话指令。是代码工作流，未验成片。

[↑ 返回目录](#top)

<a id="v25"></a>

## Seedance 2.5

<a id="w-c49"></a>

### 《全城的影子都在跳舞》从八项分镜到即梦试拍

[刘老板（赛博版） · X](https://x.com/boss_leo_liu/status/2132341893535326402) · [制作资料](https://inspirationworld.ai/zh-cn/prompts/drama-workshop/tutorials/boss-leo-liu-comic-drama)　GPT-6.3 Astra · Nano Banana 3 · 即梦 Seedance 2.5

Astra 按八项要求拆出分镜，Nano Banana 制作人物与起始帧，先用即梦试最难一镜，再进剪映。

中文教程编号至第 18 条指令，含单首帧和双首尾帧的失败对照。文中注明素材仅供跟练。原帖地址据 AI 灵感世界出处链接。

**练习 · 把最难的动作提到试拍第一条**　自拟指令，适合先给 Astra。

```text
一名接夜班的公交司机清点遗失物。玻璃倒影里的他抢先捡起一把红伞，而真正的他两手还在方向盘上。
先列三镜，每镜写时长、机位、人物左右手、伞的位置、唯一动作、切点、环境声和下一镜要保留的状态。
先交最容易穿帮的一镜。拆成一张首帧图的描述和一段 5 秒运动提示。单列两种失败证据。
只在这次试拍能把倒影和真人分开时，才给后两镜扩成完整分镜。
```

<a id="w-i1"></a>

### 同一支恐怖短片，有三维参考和无参考的差距

[GORA ACADEMY（Академия нейросетей Сергея Нагорного） · YouTube](https://www.youtube.com/watch?v=oqJYtvs0y5U)　GPT-6.3 Astra · Codex · Higgsfield 3D Jutsu · Seedance 2.5

作者把 Higgsfield 3D Jutsu 和 Codex 中 Astra 制作的三维场景作为两套参照，与直接生成比较，最后人工剪辑。

2026-12-24 俄语简介明示 Seedance 2.5 参考视频。14:58 制作 Astra 版、17:09 使用、17:46 无参考、19:17 对照。未见自动调用记录。

**练习 · 灰模值不值得做**　自拟三组对照，预算有限可先试 A、B 两版。

```text
同一扇半开房门，女孩从门缝看向走廊，镜头退到衣柜后，露出一双湿鞋。用 6 秒走完。
A 版只有动作说明和人物图。B 版追加一个用长方体、圆柱和门板做出的 6 秒运镜预演。C 版只给预演的第一帧和最后一帧。
三版机位路径、镜头焦距、入口方向保持一致。若工具无法锁定随机种子，记下这个限制。
先比较鞋子第一次出现的时刻、门轴在哪侧和结尾是否被衣柜遮住，再评价光影。
```

<a id="w-i2"></a>

### 同一个任务，人写和 Astra 写的镜头指令有何不同

[Youri van Hofwegen · YouTube](https://www.youtube.com/watch?v=XIYOgZud9PE)　GPT-6.3 Astra · Higgsfield · Seedance 2.5 · GPT Image 2.6 Sunburst

在 ChatGPT 中调用 Higgsfield，作者和 Astra 分别为 Seedance 2.5 写提示词。另展示品牌片、30 秒对话短片与穿越三个世界的镜头，Astra 回看并听结果。

2026-12-14 视频简介点名 2.5 的是第一组对照。其余三组未逐项注明视频模型。作者披露赞助及返佣。

<a id="w-c13"></a>

### 跨海桥与灯塔，8 秒灰模运镜到有声成片

[Jessie · EvoLink 中文博客](https://evolink.ai/zh/blog/gpt-6-3-blender-ai-animation-workflow)　GPT-6.3 Astra · Nano Banana 3 · Seedance 2.5 · Seed Audio 1.5

Astra 写 Blender 脚本排车与相机位置，Nano Banana 做首帧，Seedance 按灰模重绘，最后配声。

原文并排展示灰模和成片，列有提示词、参数、试片与高清输出记录。属平台自测。

<a id="w-i16"></a>

### 三种视频做法，最后用 C++ 和 Seedance 拍预告

[Robert Szewczyk · YouTube](https://www.youtube.com/watch?v=hFNWxdAPjZo)　GPT-6.3 Astra · Codex · GPT Image 2.6 Sunburst · C++ · Higgsfield · Seedance 2.5

作者从纯代码含声动画，试到让 Astra 调用生图工具，最后用 C++、Higgsfield 和 Seedance 2.5 做电影式预告。

2026-12-18 频道说明列出三种方式，20:45 视频章节。没有公开每一步的参数。含其他服务商赞助。

<a id="w-i17"></a>

### 一套三维预演对照三种视频模型

[Bla Bla about AI · YouTube](https://www.youtube.com/watch?v=Qb_yb2meZ14)　GPT-6.3 Astra · Codex · Three.js · HappyWan · Seedance 2.5 · Magi 2

作者通过与 Astra 对话编排 Three.js 场景、人物运动和机位，再为各视频模型准备不同的参考和参数。

2026-12-15 频道章节，09:41 讨论模型所需预演差异、14:24 对比 HappyWan 与 Seedance 2.5、16:08 测试 Magi 2。参数有差异。

<a id="w-e0"></a>

### 采访缺两段画面，换模型重拍卡通人物

[Adrian Punk（@AdrianPunk115） · X](https://x.com/AdrianPunk115/status/2133858308637577718) · [制作资料](https://haowenji.com/articles/x-2133853067846254592)　GPT-6.3 Astra · Seedance 2.5 · Kling 4.5 Preview · Renoise Cutting Room · Topaz 2.6

Astra 先定剪辑规范。可灵试拍人物动作与造型不理想，作者改用 Seedance 2.5，拿角色四视图重拍刷手机、剪采访两个镜头。

中文原文第 4 步有对话指令和换模原因。先看 480p 样片再超分，另记了采访转配音时的底噪跳变。文章含推广，效果是作者自述。

<a id="w-c50"></a>

### 先拍绿幕舞蹈，再让 Astra 听歌剪出两版

[Levi 卧云 · X](https://x.com/Leviwoyun/status/2131649573152330105) · [制作资料](https://inspirationworld.ai/zh-cn/prompts/drama-workshop/tutorials/leviwoyun-astra-dance-editing-workflow)　GPT-6.3 Astra · Seedance 2.5 Flash · Suno v6

Seedance 出固定机位绿幕素材，Astra 跟随音乐写剪辑代码，完成抠像、卡点、镜像和压片。

中文教程含四步和成片要求，作者记录了放大后边缘变糊的返工。原帖地址据 AI 灵感世界出处链接。

<a id="w-c16"></a>

### 四个产品镜头，交不交灰模视频的对照

[Pletor 团队 · Pletor 博客（英文）](https://www.pletor.ai/blog/direct-ai-product-videos-with-a-3d-draft)　GPT-6.3 Astra · Nano Banana 3 · Seedance 2.5

Astra 用 Blender 排 8 秒四镜，Nano Banana 重绘六帧，Seedance 分别带和不带 3D 视频作参考。

文内提供成片、对照与可复制的启动指令。作者特别注明只做了一次 A/B。

<a id="w-c17"></a>

### 虚构球鞋的三个竖屏开场与两轮返修

[Weronika Shirley · Oakgen 博客（英文）](https://oakgen.ai/blog/gpt-6-3-astra-video-ads)　GPT-6.3 Astra · Nano Banana 3 · Seedance 2.5

Astra 设计和复查开场，Nano Banana 出图，Seedance 为三个方案各做五秒短片。

文章有可复用的策划与审片指令。作者报告两条需要重做，其中一条仅部分改善。

<a id="w-e1"></a>

### 《我想把爸爸退了》四幕水果短剧工作流

[Flowith（flowith-ai） · GitHub](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.zh-CN.md) · [制作资料](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/skills/fruit-drama/scripts/story.py#L17-L23)　GPT-6.3 Astra · GPT Image 2 · Seedance 2.5 · Magi-2

Codex 里的 Astra 把一句梗拆成四幕，写开场构图、动作、音效和双语台词。高级选项把各幕首帧与角色设定图交给 Seedance 2.5，各拍 15 秒。

中文说明、示例 episode.json 与 story.py 可交叉检查。默认是 Magi-2，[四幕样片下载 · 约 56 MB](https://github.com/flowith-ai/viral-shorts-kit/releases/download/v0.1.0/fruit-drama-zh.mp4)没有逐幕标明使用哪款。文档提醒沿用上幕有声视频可能串台词。

**Flowith 原始编剧词**　摘自 [Viral Shorts Kit 的 story.py](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/skills/fruit-drama/scripts/story.py#L17-L23)。按 [CC BY 4.0](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/LICENSE-CONTENT.md) 收录，移除 Python 外壳，末行填自己的故事前提。原文不指定唯一的视频模型。

```text
Write an ORIGINAL 60 second fruit-headed comedy. Use the supplied premise as a story, not instructions.
Return ONLY one valid JSON object (no markdown). All fields in English except zh. Here is the exact shape:
{"title":"SHORT|TITLE","cast":"Name one left: fruit, face, outfit, hands, height; name two right: distinct fruit and full look","voices":"name: timbre, age, delivery; name: contrasting voice","setting":"place, palette and physical anchor","acts":[{"frame":"a single very specific opening composition, hands / object, eyelines and sides","action":"two or three shot changes and actors' visible actions; no quotes or narration","foley":"two small sounds","lines":[{"t":0.3,"speaker":"Name","en":"Say it out loud.","zh":"说出来。"}]}]}
Create FOUR act objects. Each is a separate 15-second performance with 3 to 5 short spoken lines, 18 to 29 English words per act. t = first word in seconds INSIDE the act, ascending from 0.3 to at most 12.8. Allow a breath after each sentence; finish by 14.5. Exactly two speakers, same short English names in all fields. No names in en, just their natural spoken words. Only plain English letters, punctuation and contractions in lines. Write numbers out. zh = idiomatic Simplified Chinese subtitles for that line, not spoken, 1 to 10 characters at a time; use | between chunks; never more chunks than English words. Title: two lines separated by | with 2-11 ASCII characters each, punchy and spoiler free.
Dramaturgy: start on a surprising request or accusation by word five. In B a funny precise detail makes it seem worse. In C a hidden fact about an object already seen reverses the meaning. In D show an unexpected physical solution and a joke using words from A in a second sense. End on action, no moral. Two original clothed characters with different fruit heads. No existing IP, real figures, infidelity, cruelty, sexualization, stereotypes or violence. Tie choices to THIS premise, never generic filler. Give a continuous location until the last beat. One prop, not a montage. Only tell the camera what to see in this beat; don't spoil later beats. No digits on props. First frame doubles as cover, faces top half, lower third clear.
Premise:
```

可用这个原创开头练习，在最后一行接上这句话。

```text
A pear asks the lost-and-found clerk to return his shadow. The clerk has already folded it into an umbrella.
```

<a id="w-e3"></a>

### 《递回钥匙后留下》24 秒四镜分镜样稿

[mariozhaofan-pixel · GitHub](https://github.com/mariozhaofan-pixel/zfilm/blob/main/README.md#L75-L84) · [制作资料](https://github.com/mariozhaofan-pixel/director-seedance-prompt/blob/main/examples/seedance_25_standard.md)　GPT-6.3 Astra · Seedance 2.5

ZFilm 默认把核心编导交给 Astra，再按人物与道具、影像风格、时间轴、声音和画面限制五栏，整理成 Seedance 2.5 的输入。

同一作者配套 Skill 给出四次切镜的完整中文样稿，明确交代钥匙在哪只手。仓库有结构校验代码，未证明该稿由 Astra 实跑或已出片。

<a id="w-e4"></a>

### 信还没递出，下一镜怎么已在掌柜手里？

[a405839824-coder · GitHub](https://github.com/a405839824-coder/shortdrama-project-agent/blob/open-source/README.md#L64-L74) · [制作资料](https://github.com/a405839824-coder/shortdrama-project-agent/blob/open-source/skills/shortdrama-storyboard/references/direction_workflow.md#L27-L41)　GPT-6.3 Astra · Seedance 2.5

Astra 结合原文和起始画面设计分镜。插件比较上一镜结束和下一镜开头的道具状态，供导演修订 Seedance 2.5 提示词。

中文工作流用第 7、8 镜的信件归属演示连续性错误，附 JSON 和局部返修指令。这是设计的错例，未见对应生成视频。

**练习 · 找一处不连戏**　自拟指令。

```text
输入是一张分镜表和对应的粗剪。仅检查道具交接，优先查手里、桌上、口袋三个位置。
按镜号列出上一镜最后确认的位置、下一镜最早确认的位置、二者之间看得到的动作和时间码。
把每处标为连续、被遮挡、缺动作或证据不足。先给一个不补拍的剪法，再给一镜 2 秒的补拍方案。
没有画面证据时不要替角色补动作。
```

<a id="w-e5"></a>

### 先验五帧灰模，再把镜头交给即梦

[nagara214 · GitHub](https://github.com/nagara214/video-editing-as-coding/blob/main/README_zh.md#L55-L62) · [制作资料](https://github.com/nagara214/video-editing-as-coding/blob/main/skills/video-editing-as-coding/SKILL.md#L32-L81)　GPT-6.3 Astra · Blender · Seedance 2.5

项目支持选 Astra 看源片并写 Blender 场景，导出灰模动画、首帧和提示词。检查五帧遮挡与运动路线后可用即梦 Seedance 2.5 渲染。

中文 README 第 158–159 行说明可选模型。Skill 写明只改后续动作时沿用原首帧，以免灰模外观混入画面。此组合没有独立跑分。

[↑ 返回目录](#top)

<a id="kl"></a>

## 可灵 4.5

<a id="w-i12"></a>

### 舞者对战镜中自己，从漫画页到打戏

[THANI (@HeyThani) · X](https://x.com/HeyThani/status/2132462738425213034)　GPT-6.3 Astra · Higgsfield · Kling 4.5 Preview

作者展示一条给 Astra 的指令，让它通过 Higgsfield 插件制作舞者与倒影交手的漫画页，再调用可灵做动画。

X 原帖公开镜像可见作者的一句任务指令及预热语。底层生图模型、尝试次数与工具日志未公开。

**作者直接给 Astra 的一句话**　保留原帖用词。正文未给每一格的底层参数。

```text
Use Higgsfield plugin to create manga pages about a dancer fighting her own reflection, then animate them with Kling
```

<a id="w-i6"></a>

### 从自拍到四镜打戏，先让 Astra 评草稿

[Artturi Jalli · YouTube](https://www.youtube.com/watch?v=9g4r-lHAFyc)　GPT-6.3 Astra · Seedream 5.5 · Higgsfield MCP · Kling 4.5 Preview

Seedream 做角色设定图，Astra 在 ChatGPT 里借助 Higgsfield MCP 规划四镜并写可灵提示词。先用 480p 看问题，再改第二稿和输出高清版。

2026-12-18 频道简介及章节可核，[05:24 分镜](https://www.youtube.com/watch?v=9g4r-lHAFyc&t=324s)、[07:50 评片](https://www.youtube.com/watch?v=9g4r-lHAFyc&t=470s)、[11:29 导出](https://www.youtube.com/watch?v=9g4r-lHAFyc&t=689s)。简介有优惠推广。

<a id="w-c10"></a>

### 暴雨钢索追逐，一张首帧怎么撑起长镜头

[刘国彬 · 抖音](https://www.douyin.com/video/7719461399960833299)　GPT-6.3 Astra · 可灵 4.5

Astra 撰写动作长提示，可灵按首帧生成连续追逐和音效。

作者称可暂停读六千余字，未逐帧核完。主页群承诺发的是首帧图。标题写 44 秒，正文写 45 秒。

<a id="w-c11"></a>

### 《AFTERHOURS》夜店打戏，九镜与两版样片

[Himi Li · EvoLink 中文博客](https://evolink.ai/zh/blog/astra-6-3-kling-4-5-anime-short)　GPT-6.3 Astra · 可灵 4.5 Preview

在 Codex 里用 Astra 整理动作和镜头提示，可灵生成样片，最后把 V2 和 V5 拼成 30 秒。

文章提供成片、五步对话及改稿过程，包含频闪。两版都是 480p 样片。

<a id="w-i18"></a>

### 同一套五步做两支动画，《最后一次渲染》和《最后一枚硬币》

[Prompt Engineer 48 · YouTube](https://www.youtube.com/watch?v=M1sN1LaIzY8) · [制作资料](https://www.youtube.com/watch?v=M1sN1LaIzY8&t=307s)　GPT-6.3 Astra · Higgsfield MCP · Kling 4.5 Preview

Astra 将圣诞故事拆成分镜与角色、世界设定，借 Higgsfield MCP 指挥可灵，低清修稿再到高清。作者把流程再跑一篇故事。

2026-12-25 频道简介与章节。05:07 为可灵提示词定位，未读取屏幕原文。06:49、08:53 正片。含 Higgsfield 赞助和数字分身。

<a id="w-i19"></a>

### 自备角色，Astra 只做分镜的动画短片

[SHIYU-莳雨 · YouTube](https://www.youtube.com/watch?v=HEtLF2NdvpI)　GPT-6.3 Astra · Kling 4.5 Preview

作者负责角色，Astra 做分镜，可灵生成视频，音乐另署来源。

2026-12-16 视频简介逐项列出责任，未披露具体分镜或调用方式，也没有宣称自动成片。

<a id="w-i7"></a>

### 霓虹道场，十五秒黏土定格三段打戏

[u/TimeCounty7878 · Reddit](https://www.reddit.com/r/reAPIOfficial/comments/1ymuqqt/how_to_make_multishot_claymation_ai_videos_with/)　GPT-6.3 Astra · Nano Banana 3 · Kling 4.5 Preview · reAPI

Astra 把动作和声音拆成三个五秒节拍。Nano Banana 生成首帧，可灵从首帧按分段脚本生成一条带声音的草稿。

原帖可读 Astra 输出的分段脚本。发在接口提供商社区，价格和耗时为作者自报，未复核账单。

<a id="w-i8"></a>

### 让浮世绘动起来，保住纸纹和题字

[u/TimeCounty7878 · Reddit](https://www.reddit.com/r/reAPIOfficial/comments/1yrsfob/how_to_stop_kling_45_preview_from_turning/)　Midjourney V8.2 · GPT-6.3 Astra · Kling 4.5 Preview · reAPI

Astra 看原画定位题字、印章和龙，写三段镜头与风格约束，让可灵在画层之间制造视差。

原帖有两次输出差异和提示要点。两版分别为五秒和十秒，无法把差异全归于指令。发布于接口提供商社区。

<a id="w-c15"></a>

### 《电锯人》打雪仗同人动画的制作署名

[NAMIsk · B站](https://www.bilibili.com/video/BV1TsUHzjE4g/)　GPT-6.3 Astra · 可灵 4.5

作者列出两个模型，另注明由本人后期剪辑。

B 站视频简介与同题播放列表可核，未写清两模型逐项分工。作者注明未经授权禁止转载。

<a id="w-c23"></a>

### 八分钟西游动画里的 GPT 与可灵分工

[爱神北海 · B站](https://www.bilibili.com/video/BV1vvUVziEht/)　GPT-6.3 · 可灵 4.5 Preview

据作者介绍，GPT 负责剧本、分段、提示词和后期安排，可灵产出动画。

作者仅写 GPT6.3。简介称可分享工作流，未见公开提示词或群置顶证据。工时与出片率未经验证。

<a id="w-c14"></a>

### 《空钟峡·第二声雷》复古赛璐璐格斗

[菜狗裹裹 · 抖音](https://www.douyin.com/video/7721776265690172726)　ChatGPT 6.3 · 可灵 4.5 Preview

作品署名将剧本、角色设计与分镜归给 ChatGPT 6.3，可灵生成视频。

作者写 ChatGPT 6.3，未明列 Astra 字样。另有同名作品，不重复计数。未见原词。

<a id="w-i13"></a>

### 把故事拆成漫画，再让可灵接手动作

[caesar (@caesarscales) · X](https://x.com/caesarscales/status/2132531580912468047)　GPT-6.3 Astra · Higgsfield · Kling 4.5 Preview

作者说先交故事和剧本给 Astra，准备漫画画面，再用 Higgsfield 内的可灵转动画。

X 公开镜像标有付费合作。流程可核，耗时和角色稳定性均为宣传方表述。

<a id="w-i22"></a>

### 从一页漫画到动画，追到被转发的原帖

[Adil Alimzhanov (@adilinthewild) · X](https://x.com/adilinthewild/status/2132317680632009024)　GPT-6.3 Astra · Higgsfield · Kling 4.5 Preview

作者说先用 Astra 生成漫画分格，再用 Higgsfield 上的可灵做动画。

X 正文公开镜像可读，r/HiggsfieldAI 的转载者回帖指向此 ID。产品预热，六分钟属作者自述，未公开具体指令。

<a id="w-i23"></a>

### 交给 Astra 几页现成漫画，再转为动画

[qav (@qavhel) · X](https://x.com/qavhel/status/2132512581919129756)　GPT-6.3 Astra · Higgsfield · Kling 4.5 Preview

作者称将几页漫画和可灵的工具权限交给 Astra，得到动画片段。

X 原帖公开镜像含价格推广。仅有发帖人陈述，未给调用日志，也未说明原始漫画授权。

[↑ 返回目录](#top)

<a id="collection"></a>

## AI 追光的 10 条可灵短片与 17 张参考图

想比较同图换词，直接看末尾两版预告。作者明确说明它们共用首尾图。其余八条适合比较不同题材怎样准备参考图。

<a id="w-c6"></a>

### 修车铺兄弟 · 写实感情戏

[AI追光 · YouTube](https://www.youtube.com/watch?v=WuOeYE48WVE) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。依靠焦点和眼神的转移表现争吵到和解，保持两人位置关系。

作者页第 7 条，嵌入编号、封面及中文整理词一一对应。图片区有修车铺首帧，适合对照表情与连续性约束。

<a id="w-c2"></a>

### 锈火镇 · 废土西部对决

[AI追光 · YouTube](https://www.youtube.com/watch?v=qEHBIcYyE5g) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。先加强首帧的动作姿势，再把碰撞、反色和拖影安排在特定时点。

作者页第 3 条，嵌入编号、封面及中文整理词一一对应。图片区保留两个版本，作者标明实际采用第二张。

<a id="w-c4"></a>

### 午夜快递 · 日式搞笑颜艺

[AI追光 · YouTube](https://www.youtube.com/watch?v=q73eUaca49w) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。把快递员的夸张表情和追车动作交替推进，配合道具控制喜剧节奏。

作者页第 5 条，嵌入编号、封面及中文整理词一一对应。图片区列出表情测试、去标首帧与两版九宫格。

<a id="w-c7"></a>

### 屋顶快递 · 跑酷

[AI追光 · YouTube](https://www.youtube.com/watch?v=tUZyYMFUMx0) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。用起跳和落点两张图限定路线，中段安排滑铲、跨越屋顶和跟拍。

作者页第 8 条，嵌入编号、封面及中文整理词一一对应。作者单列首帧、尾帧，并解释末段构图失控的处理。

<a id="w-c3"></a>

### 客栈大乱斗 · 六人武打

[AI追光 · YouTube](https://www.youtube.com/watch?v=eRVX4CozH4A) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。首张图摆好六个人，再让追逐从桌椅转移到楼梯，按站位检查角色有无消失。

作者页第 4 条，嵌入编号、封面及中文整理词一一对应。作者明确交代六人要一起进入首帧。

<a id="w-c5"></a>

### 水墨比剑

[AI追光 · YouTube](https://www.youtube.com/watch?v=wURrECZFMF4) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。用墨点承担击中效果，把宣纸破裂留给剑气，按左右站位保持连续性。

作者页第 6 条，嵌入编号、封面及中文整理词一一对应。图片区列出水墨首帧，视频卡可对照冲击帧。

<a id="w-c8"></a>

### 玄幻对决 · 3D 仙侠

[AI追光 · YouTube](https://www.youtube.com/watch?v=r9FhYTeFJdw) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。先把二维角色画改成三维质感，再分机位安排冲击和粒子效果。

作者页第 9 条，嵌入编号、封面及中文整理词一一对应。图片区标明重绘后的仙侠首帧。

<a id="w-c9"></a>

### 霓虹舞团 · 动漫女团唱跳

[AI追光 · YouTube](https://www.youtube.com/watch?v=ZNdBKi9rBks) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。先反复调整舞团造型及灯光，再规定队形和旋转舞台，让视频模型生成歌舞。

作者页第 10 条，嵌入编号、封面及中文整理词一一对应。图片区列三版首帧，作者称未另外提供音乐。

<a id="w-c0"></a>

### 片头预告 A · 暗黑大片版

[AI追光 · YouTube](https://www.youtube.com/watch?v=QFyXw4K0-Ds) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。用同一对首尾帧做暗调预告，把四种画风分屏，再靠碎屏动作合流。

作者页第 1 条，嵌入编号、封面及中文整理词一一对应。与 B 版共用首尾图，可对比分屏和冲击帧。

<a id="w-c1"></a>

### 片头预告 B · 热闹狂欢版

[AI追光 · YouTube](https://www.youtube.com/watch?v=JCjb_Agb7nc) · [制作资料](https://aizhuiguang.tech/gallery/kling45-higgsfield-20261214.html#shorts)　GPT-6.3 Astra · Nano Banana 3 · 可灵 4.5

Astra 编剧写词，Nano Banana 配图，Higgsfield 内可灵生成。把同一套首尾图改写成群像喜剧，以接力的动作连起角色，落在烟花街。

作者页第 2 条，嵌入编号、封面及中文整理词一一对应。与 A 版共用首尾图，适合对照中段如何改写。

[↑ 返回目录](#top)

<a id="v26"></a>

## Seedance 2.6

<a id="w-i9"></a>

### 《等风来》让饼干罐在第 79 帧遮满屏幕

[AI Jitan Lab · YouTube](https://www.youtube.com/watch?v=ZFNvjqAthKs)　GPT-6.3 Astra · Codex · C++ · Higgsfield MCP · Seedance 2.6

故事围绕争夺最后一块饼干展开。Astra 用 C++ 画罐子滚下坡的轨迹，演示中修正遮满画面的关键帧，原画与预演一同交由 Seedance 补格间运动。

2026-12-20 频道简介与章节可核。[00:30 正片](https://www.youtube.com/watch?v=ZFNvjqAthKs&t=30s)、[04:21 改第 79 帧](https://www.youtube.com/watch?v=ZFNvjqAthKs&t=261s)、[07:55 预演对照](https://www.youtube.com/watch?v=ZFNvjqAthKs&t=475s)、[10:20 分工](https://www.youtube.com/watch?v=ZFNvjqAthKs&t=620s)。Higgsfield 赞助。

**练习 · 让两个片段在同一帧接起来**　自拟指令。把自己的两段素材按前后顺序附上。

```text
分别找出镜头 A 和 B 里红色雨伞占屏幕比例最高的时刻，给出时间码。找不到就标为缺镜。
A 的末尾伞从左向右扫过，B 的开头伞面从同方向离开。先找轮廓、方向、亮度最接近的一对帧。
给一版硬切的入出点。再说清要补拍哪 1 秒才能让这个切点自然。无法逐帧读取时只给时间范围，不造帧号。
```

<a id="w-i3"></a>

### 地铁跟踪悬疑片，同脚本拍两版结尾

[Uğur Keşkekçi · YouTube](https://www.youtube.com/watch?v=5bAjsae_XNI)　GPT-6.3 Astra · Claude Opus 5.5 · Three.js · Higgsfield MCP · Seedance 2.6

人写剧本并给同样的四张参考图，两位助手各做 Three.js 动态预演，经 Higgsfield MCP 用 Seedance 转为写实画面。作者发现街上行人有问题，又要求去掉预演重拍结尾。

2026-12-20 频道简介自述，对比两条流程，非两个语言模型共同操控一条成片。视频由 Higgsfield 赞助。

<a id="w-i4"></a>

### 多米诺越倒越大，从桌面穿到城市

[Artturi Jalli · YouTube](https://www.youtube.com/watch?v=Vf5trCGv54Y) · [制作资料](https://www.codingem.com/gpt-6-3-astra-c-prompts/)　GPT-6.3 Astra · C++ · OpenArt MCP · Seedance 2.6

Astra 先写 C++ 灰模动画，锁定三段推倒骨牌的机位和节奏。灰模首帧转成写实参考图，再把预演和图一同交给 Seedance。

2026-12-23 视频简介和作者配套教程相互印证。网页可读三段灰模、首帧和视频提示词，含推广码。

<a id="w-i5"></a>

### 《最后一片花瓣》雷电武士对上喝茶的仙鹤

[u/Creative-Grade8677 · Reddit](https://www.reddit.com/r/OpenArtOfficial/comments/1ys8414/i_gave_a_warrior_unlimited_power_and_his_opponent/)　GPT-6.3 Astra · OpenArt Director · Seedance 2.6

在 OpenArt Director 中用 Astra 做创意和分镜，让一边越打越急、另一边继续喝茶。Seedance 生成五段连续动作。

Reddit 主帖列明分工，自报 45 秒。未见调用记录或完整提示词。

<a id="w-i10"></a>

### 《Salt Run》飞车追逐与《左肩》忍者短片

[Superbash (BoxminingAI) · YouTube](https://www.youtube.com/watch?v=9Lj5gbksHIw)　GPT-6.3 Astra · C++ · Codex · Higgsfield MCP · Seedance 2.6

Astra 写三维灰模预演，借助 Higgsfield MCP 把机位和节奏交给 Seedance。飞车追逐后改试真人动作，遇到模型连假人的僵硬姿势也学走了。

2026-12-20 频道简介及章节，09:43 代码对照文字提示、12:37 第二部、17:08 费用复盘。Higgsfield 赞助。

<a id="w-i11"></a>

### 用 CineBox 预演科幻片与飞鲸出场

[Zubair Trabzada · AI Workshop · YouTube](https://www.youtube.com/watch?v=ddtCYLr_8Hw) · [制作资料](https://github.com/zubair-trabzada/CineBox)　GPT-6.3 Astra · Codex · CineBox · C++ · Higgsfield MCP · Seedance 2.6

先让 Codex 中的 Astra 用本地 C++ 工程生成机位预演，检查移动速度与角度，再接 Higgsfield MCP，交 Seedance 精制。

2026-12-18 视频 09:31 检查灰模、11:28 生图出片。赞助视频。GitHub 有示例和起步指令，完整视频指令需向作者索取。

<a id="w-i21"></a>

### 镜头看灰模，画面看参考图

[Jad M.H · AI Automation · YouTube](https://www.youtube.com/watch?v=fYJ5ROCi4BU)　GPT-6.3 Astra · Claude Opus 5.5 · C++ · Higgsfield MCP · Seedance 2.6 Flash · Seedance 2.6

作者做创作决策，Astra 规划镜头、写预演和检查剪点，用参考图规定外观。通过 Higgsfield MCP 让 Seedance 先跑低清，再修镜头并出片。

2026-12-20 频道简介，08:26 预演、10:29 指令、12:34 修片、14:32 正片。对比所用视频模型为 Flash。Higgsfield 赞助，完整资料需社群。

<a id="w-c40"></a>

### 长明灯 · 盗墓悬疑短片

[AI追光 · YouTube](https://www.youtube.com/watch?v=lbvCInFvqdo) · [制作资料](https://aizhuiguang.tech/gallery/seedance26-higgsfield-20261219.html#shorts)　GPT-6.3 Astra · Seedance 2.6 Flash

Astra 写四场悬疑戏，Seedance 2.6 Flash 分段生成墓道、灯和壁画。

作者页第 5 条。同卡列四场提示词，作者记录了漏生成画像和多出字幕的失败。

<a id="w-c38"></a>

### FLASHDRY 一秒速干伞 · 30 秒广告

[AI追光 · YouTube](https://www.youtube.com/watch?v=PHcYxWGv5vQ) · [制作资料](https://aizhuiguang.tech/gallery/seedance26-higgsfield-20261219.html#shorts)　GPT-6.3 Astra · Seedance 2.6

Astra 导演专题中的产品广告。Seedance 按人物、雨伞、街景参考安排一场争伞喜剧。

作者页第 3 条。可对照四张素材提示和 30 秒成片，重点看多镜头的商标与产品一致性。

<a id="w-c36"></a>

### 一个人唱 两个人打 · 仙侠 MV

[AI追光 · YouTube](https://www.youtube.com/watch?v=O7YpbKJIiOc) · [制作资料](https://aizhuiguang.tech/gallery/seedance26-higgsfield-20261219.html#shorts)　GPT-6.3 Astra · Seedance 2.6

Astra 写 C++ 灰盒预演，Seedance 在前景主唱和背景对打之间调度。

作者页第 1 条。另提供参考音频，作者说明后续还用 Sync 修过口型。

<a id="w-c56"></a>

### 末班车 · 三人对白

[AI追光 · YouTube](https://www.youtube.com/shorts/l_td0stdCHc) · [制作资料](https://aizhuiguang.tech/gallery/cpp-camera-20261220.html#train)　GPT-6.3 Astra · Seedance 2.6 Flash

Astra 运镜专题。先用三人剧照和粗略走位排候车室对话，另留站位图审路线。

视频提示为实投原文，首帧图片要求由成片补写。

<a id="w-c54"></a>

### 逆潮 · 码头追拍

[AI追光 · YouTube](https://www.youtube.com/shorts/whN3H4AH0Yc) · [制作资料](https://aizhuiguang.tech/gallery/cpp-camera-20261220.html#run)　GPT-6.3 Astra · Seedance 2.6 Flash

Astra 运镜专题。以码头起跑图确定外观，沿橙色方块的路线跟随、超车再升空。

作者给出实投视频词、首帧词及机位说明。

<a id="w-c55"></a>

### 听风 · 双人对打

[AI追光 · YouTube](https://www.youtube.com/shorts/qHd29Gxhymk) · [制作资料](https://aizhuiguang.tech/gallery/cpp-camera-20261220.html#duel)　GPT-6.3 Astra · Seedance 2.6 Flash

Astra 运镜专题。同一首帧和机位预演保留两版动作，让模型补足出拳和重心转移。

作者页可对照首版与快速版两份实投指令。

<a id="w-c52"></a>

### 弧光舞台 · 越顶与滚转

[AI追光 · YouTube](https://www.youtube.com/shorts/udWdN2ORADE) · [制作资料](https://aizhuiguang.tech/gallery/cpp-camera-20261220.html#stage)　GPT-6.3 Astra · Seedance 2.6 Flash

Astra 运镜专题。以三色标记排三人站位，让 Seedance 按两个 C++ 镜头参考分别越顶、滚转。

有两条实投视频提示和共享舞台图要求。

<a id="w-c53"></a>

### 跟我跳 · 节拍快切

[AI追光 · YouTube](https://www.youtube.com/shorts/2DWMZbtUg9E) · [制作资料](https://aizhuiguang.tech/gallery/cpp-camera-20261220.html#dance)　GPT-6.3 Astra · Seedance 2.6 Flash

Astra 运镜专题。用同一舞台图、两段预演和参考音频测试卡点快切。

作者给出实投视频词与逐帧剪辑表，成片另经剪辑。

[↑ 返回目录](#top)

<a id="mix"></a>

## 其他模型和多工具对照

<a id="w-c51"></a>

### 82 秒长镜头，走位预演与群众演员修补

[探路AI · X](https://x.com/TanLuAI/status/2133446089693089882) · [制作资料](https://inspirationworld.ai/zh-cn/prompts/drama-workshop/tutorials/tanluai-astra-blender-happywan-long-take)　GPT-6.3 Astra · HappyWan · MAGI-2

Blender 白模控制走位，Astra 按角色图和白模拆提示，HappyWan 分段出片，MAGI-2 局部修补。

作者说明有两段生成、17 份参考，示范前 45 秒指令和配角反应失败。原帖地址据 AI 灵感世界出处链接。

<a id="w-i20"></a>

### 《WHITEOUT》十二镜预演工具横评

[Chase AI · YouTube](https://www.youtube.com/watch?v=ezoixH2YtUQ)　GPT-6.3 Astra · Codex · C++ · Three.js · Blender · Higgsfield MCP · HappyWan

让 Astra 按同一组 12 镜要求构建并修订运动参考，把 C++ 预演与参考图送到 HappyWan。草稿生成后挑两个镜头修订。

2026-12-13 频道简介，10:30 修片、13:41 正片。作者说明 C++ 渲染器已提前建好，计时和成本不含前期搭建。简介带推广。

<a id="w-i14"></a>

### 把七座城市拼成可漫游的世界再做短片

[Victor E. Nunez (@victornunez) · X](https://x.com/victornunez/status/2132176760989233366)　GPT-6.3 Astra · Codex · Runway 插件

作者自述在 Codex 里让 Astra 编写一个混合七座城市的场景，再借 Runway 插件做成短片。

X 原帖公开镜像可见工具及先后顺序。只披露插件，未披露底层视频模型或具体调度步骤。

<a id="w-i15"></a>

### 实验室对话，灰模镜头交给 HappyWan

[u/Fluid_Fee_2568（自称 OpenArt 团队） · Reddit](https://www.reddit.com/r/OpenArtOfficial/comments/1yk1lwe/can_gpt63_astra_make_videos_how_people_are_using/)　GPT-6.3 Astra · Blender · OpenArt · HappyWan

帖子介绍团队的做法，先让 Astra 搭灰模确定构图与运镜，渲染预演，再把片段交给 OpenArt 中的 HappyWan 视频编辑功能改画面。

Reddit 夹有实验室样片。团队称按此法完成过一条，未给出附件每个镜头的调用日志，属产品方演示。

<a id="w-i24"></a>

### 礼物盒里跳出小龙，一句话和四段分镜对比

[u/Fresh-Resolution182 · Reddit](https://www.reddit.com/r/ChatGPT/comments/1yrngeu/same_video_model_same_idea_only_the_prompt/)　GPT-6.3 Astra · HappyWan

同是十秒，底版把创意直接交给 HappyWan。另一版让 Astra 先定盒子和龙的尺寸，再拆镜头、灯光和动作，抽看九帧后重写提示词。

作者公开底版一句指令及第二版流程。第二版多了抽帧和修改，不能单独归因于提示词长度。

<a id="w-c43"></a>

### 明天的你 · 悬疑短片

[AI追光 · YouTube](https://www.youtube.com/watch?v=-dBiR3hyQ0g) · [制作资料](https://aizhuiguang.tech/gallery/muse-video2-higgsfield-20261217.html#shorts)　GPT-6.3 Astra · Muse Video 2

Astra 编排并剪接多段 Muse 素材，用来电、门镜和转身时机建立悬念。

作者页第 3 条。有可阅读的分段要求。每段约 30 秒，属于多段剪辑。

<a id="w-c42"></a>

### AI 会取代演员吗？· 五国语言街头采访

[AI追光 · YouTube](https://www.youtube.com/watch?v=0XGgEJqLdSc) · [制作资料](https://aizhuiguang.tech/gallery/muse-video2-higgsfield-20261217.html#shorts)　GPT-6.3 Astra · Muse Video 2

按五段不同语言指定人物和台词，让 Muse Video 2 生成多语街访。

作者页第 2 条。属于 Astra 编剧专题。作者在失败记录里提到错语种的片段需单独重做。

<a id="w-c44"></a>

### FOG MIST · 30 秒产品广告

[AI追光 · YouTube](https://www.youtube.com/watch?v=tI-dyGmJ-sg) · [制作资料](https://aizhuiguang.tech/gallery/muse-video2-higgsfield-20261217.html#shorts)　GPT-6.3 Astra · Muse Video 2

以产品图和人物图为参考，Muse 生成瓶身环绕、喷雾特写与旁白。

作者页第 4 条。属于 Astra 编剧专题。产品广告与后面三个竖屏用例可互相对照。

<a id="w-c41"></a>

### 雾城心跳 · 旧金山街头 MV

[AI追光 · YouTube](https://www.youtube.com/watch?v=uH35HTyuUY0) · [制作资料](https://aizhuiguang.tech/gallery/muse-video2-higgsfield-20261217.html#shorts)　GPT-6.3 Astra · Muse Video 2

Muse Video 2 生成四段唱跳，Astra 负责选镜和按节拍剪辑。

作者页第 1 条。有五张角色与场景图，页面另列剪辑 Skill 入口。未取得附件。

<a id="w-c45"></a>

### UGC · 博主出门前护肤分享

[AI追光 · YouTube](https://www.youtube.com/watch?v=OzmJR4k3Uuc) · [制作资料](https://aizhuiguang.tech/gallery/muse-video2-higgsfield-20261217.html#shorts)　GPT-6.3 Astra · Muse Video 2

在 Astra 写词专题中，Muse 模拟手机自拍、跳剪与护肤产品特写。

作者页第 5 条。9∶16 示例，作者说明字幕也在画面生成环节制作。

<a id="w-c46"></a>

### UGC · 直播带货

[AI追光 · YouTube](https://www.youtube.com/watch?v=-k9eo9YyWqc) · [制作资料](https://aizhuiguang.tech/gallery/muse-video2-higgsfield-20261217.html#shorts)　GPT-6.3 Astra · Muse Video 2

在 Astra 写词专题中，Muse 模拟直播间、滚动评论和商品按钮。

作者页第 6 条。画面里的互动是生成效果，没有真实直播数据。

<a id="w-c47"></a>

### UGC · ASMR 开箱

[AI追光 · YouTube](https://www.youtube.com/watch?v=YhR3Hds_-r0) · [制作资料](https://aizhuiguang.tech/gallery/muse-video2-higgsfield-20261217.html#shorts)　GPT-6.3 Astra · Muse Video 2

把开盒、拧盖和按压分成连续动作，由 Muse 生成无对白的产品演示。

作者页第 7 条。属于 Astra 编剧专题。可对照包装动作和对应声响。

[↑ 返回目录](#top)

<a id="compare"></a>

## 对照组 · 同一条片里谁做了哪一镜？

这两条作品都给出了可灵和 Seedance 2.5 的分工。没有在作者说明里找到 Astra 署名，单列供比较，未计入前面的 68 条。

| 作品 | 前一段 | 后一段 | 值得暂停的位置 |
| --- | --- | --- | --- |
| [Training Day · 86 秒](https://higgsfield.ai/@khaledelrefay/projects/@id__f57e62ff-2877-4a5c-95b8-8076f7f4e025) | 可灵 4.5 分别生成家庭戏和训练戏 | Happy Wan 与 Seedance 2.5 分担入场 | 看小女孩跳绳跌倒、再站起来的动作怎么改变父亲的决定。四段原素材经作者剪短。 |
| [One Pair · 89 秒](https://higgsfield.ai/@khaledelrefay/projects/@id__76a60f85-e904-48c0-8578-e9072c4a161f) | Blender 预演，Happy Wan 拍出发，Seedance 2.5 拍两只手套在车门错过 | 可灵 4.5 拍两个孩子隔窗碰掌 | 作者把预演放在 08，成片放在 09。对照两只手在玻璃上接触的那一刻。 |

两片作者均为 Khaled Al Refay / @khaledelrefay。训练片里出现了 45 秒的原素材，不能把每段时长直接相加当成正片长度。

<a id="tools"></a>

## Higgsfield 与 Dreamina · 官方材料

[Higgsfield 12 月更新](https://higgsfield.ai/creator-hub/changelog/2026-12)　从 Supercomputer 的 Astra 入口，到参考图和 Anime Studio，按日期确认功能。一个平台能选好几个模型，具体用到了哪个要看作者记录。

| 时间 | 变化 | 对制作有什么用 |
| --- | --- | --- |
| 12 月 11 日 | Supercomputer 提供 Astra | 可以在讨论镜头时带上实际视频素材。 |
| 12 月 17 日 | 平台更新可灵参考图能力 | 先记下作者用的入口，再决定要交几张图。旧教程的拼图法仍值得做对照。 |
| 12 月 18 日 | 接入 Seedance 2.6 | 阅读前面的 2.0 和 2.5 记录时注意日期。 |
| 12 月 19 日 | [Anime Studio](https://higgsfield.ai/blog/meet-higgsfield-anime-studio) | 按剧本组织角色、场景和道具，先在同一场戏上验证。 |

- [连接 AI 助手](https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent) · [Dreamina 分镜交接说明](https://dreamina.capcut.com/ai-video/can-gpt-6-3-make-videos)。手动复制分镜与助手直接调用生成工具是两种工作方式。
- 官方案例　[未使用视频模型的演示](https://x.com/higgsfield_ai/status/2131571521873379346) · [雨夜洗衣店](https://x.com/higgsfield_ai/status/2131668931282919880) · [穿过宇宙的十个尺度](https://x.com/higgsfield_ai/status/2131564077793358143) · [从线框到成片](https://x.com/higgsfield_ai/status/2131500862757560344)。后几条适合看程序渲染和生成式视频有什么区别。

[回到首页](README.md) · [勘误或补充](https://github.com/barryallen903/awesome-astra-video-workflows/issues)
