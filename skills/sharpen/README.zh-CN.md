# 把原来的任务问得更深入 · `sharpen`

目标已经清楚，但担心 AI 只给出表面建议时，用它把同一件事写成更讲究方法和证据的提示词。

## 怎样调用

**手动调用**　Cursor 输入 `/sharpen`。安装本仓库的技能后，Codex 输入 `$sharpen`。

```text
$sharpen 请把“让钱谱打开大图更快”改写成一段有原始数据、对照方法和验收依据的提示词。只改写需求，范围限定在打开大图。
```

**你可以期待什么**　得到一段可复制的新提示词，明确先看什么、如何做小规模试验、怎样判断改善，以及哪些偏好需要你决定。

**使用提醒**　sharpen 深化已确定的任务。还不知道自己的感受对应哪个专业问题时，先用 reframe。

## 英文原句与中文解读

### 1. 找出专业人士会补做的关键步骤。

> Say what a top professional in this field would do here that I'm not asking for.

**这样写的用意**　比如调整图片加载速度前，先分开测首次打开和重复打开。

### 2. 指出最值得先看的原始材料。

> Name the rawest material they would start from instead of what has already been digested for me.

**这样写的用意**　例如读取设备上的计时记录和原始样本，减少二手总结遗漏信息的风险。

### 3. 列明实际要用的方法和工具。

> Name the specific methods and tools they would use.

**这样写的用意**　比如在同一台手机上交替测新旧版本，记录每次从点击到高清图出现的时间。

### 4. 给出独立于双方主观看法的验收依据。

> Say what, other than you or me, would show the result is right.

**这样写的用意**　核对每次显示的是正确的高清图，再比较用时，避免把少加载了内容当成提速。

### 5. 把前面四点写回一段能直接交给 AI 的需求。

> Then rewrite my prompt to ask for exactly that.

**这样写的用意**　保留原先目标，不顺手扩展到搜索、收藏等其他功能。

### 6. 新提示词要让执行者对能实测的选项做小样，用结果推荐方案。需要凭偏好决定的部分留给你。

> Have the rewritten prompt ask the agent to prototype any choice an experiment can settle and recommend an option based on what it observed. Leave product or preference choices that no experiment can settle for me to make.

**这样写的用意**　程序能测出哪种方式等得更短，预览图切换时你更喜欢哪种视觉效果则由你选。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$in-your-own-words`](../in-your-own-words/README.zh-CN.md) · [`$reframe`](../reframe/README.zh-CN.md) · [`$bro`](../bro/README.zh-CN.md)
