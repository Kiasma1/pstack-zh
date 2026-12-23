# 从多段旧对话找回工作进度 · `recall`

项目放了几天，记不清讨论到哪儿了。它把近期对话、实际代码状态和能查到的相关记录放在一起，找出现在该接哪一步。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/recall`。安装本仓库的技能后，Codex 输入 `$recall`。

```text
/recall 请只回顾当前项目最近七天有关图片预加载的工作。列出做完的部分、还没验证的假设和最值得先做的一步，不读其他项目的会话。
```

**你可以期待什么**　会给出简短概况、每条工作的状态、反复出现的问题和一个下一步。有记录的结论能追到来源，查不到的部分会注明。

**使用提醒**　只想知道离开这段聊天后做了什么，用 `$ketchup` 更快。回顾内容可能含私密信息，分享前检查路径、对话标识和内部链接。

## 英文原句与中文解读

### 1. 先限定主题、项目和时间，只读相关记录。

> Read only what the in-scope threads need, then stop.

**这样写的用意**　如果你已经提供足够完整的交接内容，可以直接据此继续。

### 2. 从 Cursor 为当前项目保存的对话中寻找记录，按范围筛选。

> Transcripts live at `~/.cursor/projects/<slug>/agent-transcripts/<uuid>/<uuid>.jsonl`

**这样写的用意**　同名文件可能分属不同项目。换过目录时也可能漏掉旧记录。

### 3. 先说清查找范围，未指定时间时通常查最近七天。

> Lock the scope before searching.

**这样写的用意**　要查整个月就直接给日期，避免误把最近几天当成全部。

### 4. 问到具体功能时，结合可用的代码提交、问题记录等来源交叉检查。

> Sweep the shared record whenever the topic names a feature, file, subsystem, area, or bug.

**这样写的用意**　例如聊天里说已修复，后来却有一次回退，单看旧聊天容易误判。

### 5. 回到当前状态核实重要结论。

> Verify against live state.

**这样写的用意**　能读到的历史线索不一定仍然成立。

### 6. 最后给出一个可以执行的下一步。

> The single most useful next action, concrete.

**这样写的用意**　例如拿相同图片在手机上测第一次和第二次打开时间。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$ketchup`](../ketchup/README.zh-CN.md) · [`$ketchup-video`](../ketchup-video/README.zh-CN.md)
