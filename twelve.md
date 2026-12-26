[← 返回长片](stories.md)

<a id="top"></a>

# 離海十二步 · Twelve Steps from the Sea · Peter Gostev

**GPT-6.3 Astra × C++ · 无对白 · 20 镜 · 02:02.75**

只想试一镜？看[作者的夜市试渲步骤](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/README.md#render-the-night-market)。第 09 镜只有 60 帧，24 fps 下就是 2.5 秒。先观察红伞穿过灯笼时能不能一眼跟住人物，再决定要不要渲染全片。

九十岁的 Mei 拿着七岁画的地图回到香港。铁盒埋在离海十二步的大树下。八十三年过去，海岸线变了。**她该从哪儿迈出第一步？**

[看原片 ↗](https://x.com/petergostev/status/2131526550495588660) · [逐镜看](#cut) · [怎么做的](#build) · [复制拆解指令](#try) · [作者示例与许可](#rights)

> 下文含结局。画面依据作者的 [V3 定剪表](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/cut.json)、[制作笔记](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/PRODUCTION.md)和源码整理。时间由帧数计算，右栏是本页的编导解读。未独立播放或重渲染成片。

<a id="cut"></a>

## 一条路，三个问题

**跟谁走？** 开头六秒多都在看海。红伞出现后，观众才有了跟随的对象。直到 00:13.50，才看到孩子画的地图。[地图上的字](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/keepsakes/keepsakes.cpp#L1604-L1607)给了距离、地点，还签了年龄。最容易忽略的“七岁”，后来决定了一步有多长。

**从哪儿数？** 到 01:05，路面上的铜牌给出了旧海岸线。再等七秒半，Mei 把第一步收短。一个问题用环境解，另一个用身体解。

**她到底在找什么？** 打开铁盒后，故事还留了二十多秒。[盒里的两张纸条](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/keepsakes/keepsakes.cpp#L884-L885)分别写着 Daddy 和 Me。开头地图上的“爸爸的店”，到这里变成了一个能抱住的人。

<details open>
<summary><strong>20 镜时间轴</strong>　起点精确到百分之一秒，帧数取自定剪表</summary>

| 镜号 | 起点 | 帧数 | 画面与动作 | 我会借鉴的处理 |
| --- | --- | ---: | --- | --- |
| 01 | 00:00.00 | 150 | 天色将暗，渡轮驶过维港。 | 先记住海的位置。 |
| 02 | 00:06.25 | 174 | 红伞逆着人群移动。 | 观众有了一个可以追的人。 |
| 03 | 00:13.50 | 144 | 手绘地图标着年龄和爸爸的店。 | 七岁的孩子给九十岁的自己指路。 |
| 04 | 00:19.50 | 108 | 电车上，Mei 抬头。 | 下一镜顺着她的视线看。 |
| 05 | 00:24.00 | 270 | 另一辆电车经过，窗外露出旧街景。 | 同一个露台把两段时间接上。 |
| 06 | 00:35.25 | 138 | 永記鐘錶的卷闸升起。 | 图上画的店真的出现了。 |
| 07 | 00:41.00 | 78 | 镜头靠近表盘。 | 用一根秒针提醒观众时间在走。 |
| 08 | 00:44.25 | 174 | 旧铺变成银行。灯转绿，Mei 站着没走。 | 人停住，城市继续变。 |
| 09 | 00:51.50 | 60 | 红伞穿过成排的红灯。 | 颜色接力，把人带进市场。 |
| 10 | 00:54.00 | 96 | 高楼之间只露出一点水面。 | 找海，开始有了难度。 |
| 10b | 00:58.00 | 84 | 渡轮滑过楼间最后一道缝。 | 开场那片海，现在只剩一条线。 |
| 11 | 01:01.50 | 84 | 回到地图第一行。 | 再读一遍“离海十二步”。 |
| 12 | 01:05.00 | 180 | 画面从海浪转到湿路面的旧海岸线铜牌。 | 从哪儿开始数，终于有了答案。 |
| 12b | 01:12.50 | 114 | 近地拍前五步，第一步收短。 | 换回孩子的步幅。 |
| 13 | 01:17.25 | 174 | 再走七步，抬伞，手摸到树根。 | 换了景别，步数接得上。 |
| 14 | 01:24.50 | 120 | 拨开湿叶，露出画着船的盒盖。 | 只露出盒盖，先不揭晓里面有什么。 |
| 15 | 01:29.50 | 126 | 拇指滑了一下，才抠到盖沿。 | 多等一拍再开盒。 |
| 16 | 01:34.75 | 180 | 阳光照到两枚贝壳，镜头退到双手。 | 两张小纸条提醒我们，盒子属于两个人。 |
| 17 | 01:42.25 | 360 | 海湾回来，Mei 变回小女孩，抱住父亲。 | 找盒子的故事，到这里变成了找人。 |
| 18 | 01:57.25 | 132 | 片名出现，淡出。 | 把当初的地图指示变成片名。 |

</details>

原编号含 10b 和 12b。每镜只累加 `frames`，共 2,946 帧，按 24 帧每秒换算。比如 01:12.50 是 72.5 秒。[制作笔记](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/PRODUCTION.md#the-cut)另外列出了十二次脚跟落地的帧号，前五次在近景，后七次在远景。

<a id="build"></a>

## 三个值得动手试的细节

[作者把工程公开了](https://github.com/petergpt/cpp-3d-styles/tree/main/films/twelve-steps-from-the-sea)。建筑、行人、雨水和摄影机运动都由代码控制，部分光影交给 Metal 做光线追踪。想试改的话，先拿市场那一镜做实验，只有 60 帧。完整工程面向 Apple 芯片的 Mac，Linux 可单独试其中五镜。

1. **先问故事。** [OpenAI 展示页](https://developers.openai.com/showcase/twelve-steps-from-the-sea)公布了开场请求。作者先定下雨中的香港、无对白和 C++ 逐帧渲染，要求先讨论一个简短故事，再动手做画面。这个阶段先拿一句话考自己，观众能说清主角为什么非走这趟路吗？
2. **让两个年代共用几个位置。** [路口段落](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/PRODUCTION.md#the-crossing)里，00:46.04 至 00:48.29，两条街沿同一条摄影机轨迹变化。留住路沿、屋脊、门牌和红伞，再让钟表铺换成银行。拍自己的版本时，可以先固定机位拍两次同一扇门，只改门后的人和陈设。
3. **让观众看完那个动作。** [结尾笔记](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/PRODUCTION.md#the-ending)里，16、17 镜共用摄影机运动、手势和焦点轨迹。两镜合计 22.5 秒。01:47 左右，海先回来。白发变回童年的短发，父亲才出现。直到 01:53，她才抱住他。

[作者的制作记录](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/PRODUCTION.md#render-the-4k-master-and-screening-copy)显示，V3 沿用了 13 镜，替换了 7 镜，其中 6 镜从数步一直连到拥抱。若只够改一段，我也会先改观众能不能看懂她为什么缩短步子。

<a id="try"></a>

## 拿自己的片子试一遍

**本页自写的中文指令**，适合连同自己有权使用的短片、粗剪或分镜表一起提交。

```text
请当我的剪辑搭档，拆解我附的短片或分镜表。先说明能读到哪些材料，无法看到的画面和声音留空。

先根据开头 15 秒，写下观众此时最可能追问的一个问题。再看全片，用一句话说清主角的目标、阻碍和最后的选择。列出后来回答开场问题的具体动作。若故事从未回答，请指出来。

按实际切点列出镜号、起止时间、可见动作、观众新知道的事。把事实和你的解释分列。若只有分镜表，用表内的帧率与实际剪入帧数累计时间，别编造时间码。

找一个开头出现、结尾含义改变的东西。指出它前后出现的位置。试着拿掉中间一个镜头，解释观众会失去哪条线索。如果没有损失，告诉我可以省下几秒。

最后只提一次改剪。保持我的人物、场景和总时长，写清从哪儿让出几秒、给哪个动作多留几秒，再出一道可以问第一次看片观众的问题，用来判断改剪有没有用。不要直接生成新片。
```

<a id="rights"></a>

## 作者原词与授权

[开场请求原文](https://developers.openai.com/showcase/twelve-steps-from-the-sea)见 **Write a wordless story**。未在影片目录中找到这段文字的授权版本，本文只概述和链接。

<details>
<summary><strong>展开作者给出的单镜修改指令和 MIT 许可</strong></summary>

下面是[作者仓库里的练习](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/README.md#give-your-agent-a-first-edit)。只改第 09 镜红伞的颜色，先检查同一帧的前后对比。这段英文是修改练习，不能当成整部影片的生成提示。

> Open `films/twelve-steps-from-the-sea` in the cpp-3d-styles repo. Render frame 30 of shot 09 and keep a copy. In a working copy, turn Mei’s umbrella deep blue. Keep the market lamps red, preserve the camera and rain, then render the same frame and show me both. Only render shot 09 with sound once the change looks right.

[项目说明](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/README.md#licence)明确将这部原创影片、原声、音效、目录中的源码和文档纳入 [MIT 许可](https://github.com/petergpt/cpp-3d-styles/blob/21d98c164488e72c8a36d21b4824247d39ea9118/films/twelve-steps-from-the-sea/LICENSE)。工具和系统字体各有自己的条款。以下保留原许可全文。

```text
MIT License

Copyright (c) 2026 petergpt and contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

[返回长片](stories.md) · [回到顶部](#top)
