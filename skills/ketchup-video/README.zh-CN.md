# 把本轮进展做成字幕短片 · `ketchup-video`

比较改版前后、解释一个流程或回顾一组操作时，把已有证据做成无声横屏短片，待决定的事放在视频下面。

## 怎样调用

**手动调用**　Cursor 输入 `/ketchup-video`。安装本仓库的技能后，Codex 输入 `$ketchup-video`。

```text
$ketchup-video 请用这段对话已有的改版前后截图做一段中文字幕短片，讲清钱谱精读卡发生了什么变化，把需要我确认的事项列在视频下面。
```

**你可以期待什么**　如果有足够素材和渲染工具，视频会用相同位置的标记指出改动，字幕放在画面下方。没有截图的界面会注明缺图。

**使用提醒**　它依赖 `$ketchup` 的回顾规则和本地视频渲染条件。若渲染失败，会告知失败并列出待决定项。只要文字可以直接用 `$ketchup`。

## 英文原句与中文解读

### 1. 回顾过程保持只读，仅允许在项目仓库外写入和渲染这段视频。

> Writing and rendering the video, outside the repo, is the one exception to its read-only rule.

**这样写的用意**　避免汇报产生的中间文件混入项目提交。

### 2. 用任务已有的截图、录屏、文件差异和数据来讲。

> Use the screenshots, recordings, diffs, and data the work produced

**这样写的用意**　前后对比需要真实变化。只凭对话猜出的界面不能当成演示。

### 3. 最多十页，一页讲一个变化。

> Use at most 10 slides, and fewer is better.

**这样写的用意**　同一张图逐步标出重点，观众看得出哪里变了。

### 4. 每页放一行简短字幕，单独留出字幕区。

> Give each slide one short subtitle line

**这样写的用意**　字幕要讲清图中变化意味着什么，避开钱币边缘和按钮。

### 5. 交付前逐页检查成片里的可读性和停留时间。

> Before you embed the video, check the rendered file.

**这样写的用意**　原文要求每新增三个词至少留一秒阅读。淡入淡出的时间要分开算。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$ketchup`](../ketchup/README.zh-CN.md) · [`$recall`](../recall/README.zh-CN.md)
