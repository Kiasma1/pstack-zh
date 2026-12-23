# 记录关键决定和证据 · `show-me-your-work`

任务耗时长或者你想事后核对 AI 为什么选了某个方案时，可以要求它边做边记一张能查证的表。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/show-me-your-work`。安装本仓库的技能后，Codex 输入 `$show-me-your-work`。

```text
/show-me-your-work 对比两种钱谱图片缓存方案时在本地记录关键决定、测试条件和证据。不要上传对话或提交日志，无法独立复核的地方请说明。
```

**你可以期待什么**　本地得到按时间排列的表，能从每次取舍找到测量结果，并看出哪些结论还缺证据。

**使用提醒**　这是可核对的工作记录，只记录实际操作、决定、理由和证据。

## 英文原句与中文解读

### 1. 用一份表格，按时间、阶段、决定、原因、证据和结果六列记录。

> A single TSV file, one row per decision.

**这样写的用意**　证据栏放能打开的文件路径或链接，便于复查截图和测试报告。

### 2. 记录选方案、阶段完成、遇阻、转向和撤回。循环试验每轮一条。

> Log decision points and checkpoints, not every action

**这样写的用意**　放弃一次加载全部大图的决定和内存变化值得记录。

### 3. 换对话或换人接手时算新的一轮。接续旧表时按要求标明交接边界。

> A pickup, a replacement agent, or a new chat starts a new run.

**这样写的用意**　方便区分每次任务作出的决定。

### 4. 默认只在本地保存，通常叫 decisions.tsv。

> By default the log is a working artifact, not committed.

**这样写的用意**　记录里可能包含本机路径和项目资料，分享前先检查。

### 5. 追加更正，保留原行。

> A wrong call gets a new row that supersedes it.

**这样写的用意**　先判断是缓存问题，后来定位到解码慢，应保留这个转变和新证据。

### 6. 交付前只查本轮相关会话，核对证据并补上遗漏的转折。

> Check that each row's evidence resolves and shows what the row claims.

**这样写的用意**　报告要能打开，还要对应这次改动。

### 7. 原流程要求另一家模型独立复核，最后列出评审者和风险。

> Before handing back, spawn a subagent on another vendor's model than the one that did the work.

**这样写的用意**　若工具不支持或资料不允许分享，应注明未做独立复核。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$figure-it-out`](../figure-it-out/README.zh-CN.md) · [`$blast-radius`](../blast-radius/README.zh-CN.md)
