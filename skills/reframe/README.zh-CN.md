# reframe 中文说明书

**知道哪里不好用，却说不清该怎么改？** 用 `$reframe` 描述你遇到的情况。它会帮你分清可能的问题，教你专业说法，再把原话改写成一段可以交给 AI 的需求。

## 1. 怎么用

**手动调用**　Cursor 输入 `/reframe`。安装本仓库的技能后，Codex 输入 `$reframe`。示例使用 Codex 写法。

```text
$reframe 我想让钱谱的图片浏览体验更好，左右滑动更舒服，图片打开更快。请用中文解释，保留英文术语，先不要改代码。
```

**什么时候用？** 当你想说“更顺”“更快”“更好找”，但还说不清具体要改什么时，最适合用它。已经确定要把按钮文字从“查看”改为“查看原图”时，直接说改动就够了。

**怎样让回答更贴近实际？** 补充你在哪个页面、做了什么、看到了什么。比如“在手机精读卡上，手指拖到一半停住，图片还在原地。松手后才换到下一枚”。你不需要先猜技术原因。

## 2. 用钱谱看懂它能帮你做什么

一句“左右滑动不舒服”，可以通过三个小动作说得更清楚。

| 你可以这样试 | 如果看到这种现象 | 就可以用这个词提需求 |
| --- | --- | --- |
| 拖到一半，手指停住 | 图片留在原地，松手才换图 | **跟手拖动（Interactive Drag）**。手指停在哪，图片就停在哪。 |
| 慢慢拖过半个屏幕 | 图片跟着走，却一顿一顿 | **掉帧（Jank）**。记录滑动时哪些画面没能及时画出来。 |
| 点开大图，退出后再打开同一张 | 第一次等得久，第二次明显更快 | **图片加载延迟（Image Loading Latency）**。分别计时首次打开和再次打开。 |

这三种现象可以同时出现。上表是帮助你描述体验的例子，具体原因还要靠代码和实测确认。

**改写后的需求示例**

> 在手机精读卡上实现跟手拖动。慢拖时露出相邻钱币，拖回原位再松手就取消切换，快速轻扫一次只换一枚。点开大图时先显示同一枚钱币的预览图，高清图就绪后再替换。分别记录从点击到看到预览、到看清钱文的时间。连续快滑后，图片、编号和收藏对象必须对应同一枚钱币。

改写后，你可以逐项试出哪些地方已经改好。比如“手指停住时图片也停住”和“松手后换图很快”就能分开验收。

## 3. 英文原文逐段对照

下面按 [SKILL.md](SKILL.md) 的正文顺序解释。每段先给原文，再讲它要求 AI 做什么，以及这条要求有什么用。

### ① 先看你的项目

> Teach the operator the expert words for what they are building. Start from their own files, code and description, not a summary.

**中文**　教使用者掌握与手头项目有关的专业词汇。先看本人的文件、代码和原始描述，避免只靠二手摘要判断。

**用意**　“滑动”在精读卡上可能指换币，在放大图里可能指移动图片。先找到你操作的页面，才能选对词。

### ② 一句话有多种解释时，先分清问题

> If their description could name more than one problem, first list the two or three problems it could be, each with the one term that names it and the sign that would tell it apart from the others. Then teach the words for the most likely one and say why you picked it.

**中文**　如果描述可能指向多个问题，先列出两三个可能性。每个都给出一个术语和一个能区分它们的迹象，再重点讲最可能的那个，并说明依据。

**用意**　先用“手指停住时，图片在哪？”这样能直接观察的现象，区分跟手性和掉帧，减少改错方向的机会。

### ③ 学会拿术语提要求

> 1. Give 8 to 12 terms, ranked by how much each would change what gets built. For each, give the word and its meaning in one plain sentence, the part of their description it names, one real project, paper or system that uses it that way, with a link, and what it lets them ask an agent for.

**中文**　给出 8～12 个术语，按它们对最终成果的影响从大到小排列。每个词用一句大白话解释，指出它对应原话的哪一部分，附一个确实这样使用它的项目、论文或系统链接，再示范怎么用它向 AI 提要求。

**用意**　学会“预加载”后，你就可以说“我看第 100 枚时，提前准备第 99 和第 101 枚的预览图”。这比“再快一点”更容易执行和检查。

### ④ 借用其他行业的办法

> 2. Pick 2 or 3 neighboring fields that solved the same shape of problem under other names. For each, say what carries over, where the analogy breaks, and which terms come back.

**中文**　找两三个解决过类似问题、叫法却不同的领域。分别讲清哪些方法可以借用、哪些地方不适用，以及哪些术语值得带回自己的项目。

**用意**　钱谱可以向短视频应用学“提前准备下一项”。短视频常按播放时长控制缓冲量，钱谱则更适合考虑预先准备几张图、占用多少内存。

### ⑤ 提醒你遗漏的风险

> 3. Name what they didn't mention but should care about.

**中文**　指出使用者没有提到、却值得关注的事项。

**用意**　快速翻阅后，上一枚的高清图可能更晚才加载完。要防止它盖住当前图片，尤其要检查此时点收藏究竟收藏了哪一枚。

### ⑥ 用新词重写需求

> 4. Rewrite their description with the new words.

**中文**　用刚学到的专业词汇重新表达原来的需求。

**用意**　把术语变成能试、能判断的行为。你可以把第 2 节的改写示例交给 AI，按自己的实际需要删改。

### ⑦ 查证引用，删掉凑数的内容

> Open every link and confirm it uses the term that way. Cut any citation you can't confirm. No padding.

**中文**　逐个打开链接，确认来源确实这样使用该术语。删掉无法核实的引用，避免凑字数。

**用意**　你点开参考资料时，应该能看到它怎样解决类似问题。比如介绍“相邻图片预加载”时，参考资料应能解释如何提前准备图片。

## 4. 可直接复制的其他用法

**想学会描述一个模糊的感受**

```text
$reframe 我在钱谱里找一枚以前看过的钱币，总要点很多次。请先帮我区分是搜索、筛选还是浏览记录的问题，再用中文解释相关术语，最后给我一段可直接使用的需求。
```

**想让 AI 先帮你想清楚方案**

```text
$reframe 我想把两枚钱币放在一起比较同一个字的笔画。请参考其他领域的做法，讲清哪些适合钱谱，哪些不适合。把我明确提出的要求和你补充的建议分开写，先不改代码。
```

---

本说明书供人阅读。英文执行规则保存在 [SKILL.md](SKILL.md)，本仓库附加的 Codex 手动触发设置见 [agents/openai.yaml](agents/openai.yaml) 中的 `allow_implicit_invocation: false`。更新英文版后，可按第 3 节的引文逐段核对中文说明。
