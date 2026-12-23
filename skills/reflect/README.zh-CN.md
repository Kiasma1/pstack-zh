# 把这次纠正变成下次能用的改进 · `reflect`

你刚纠正了 AI 的做法，想知道哪些经验值得写进已有技能。它会先整理建议，等你同意才动手。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/reflect`。安装本仓库的技能后，Codex 输入 `$reflect`。

```text
/reflect 请复盘这次把本地同步误当成远端已更新的过程。只列值得保留的教训、应该做成检查的部分和不值得记的细节，先不要修改技能。
```

**你可以期待什么**　应分别看到建议采纳的改动、放弃的候选及原因、适合脚本检查的事项。例如远端提交是否一致就可以交给脚本。

**使用提醒**　它聚焦当前对话和已有技能。希望从很多次工作里提炼新流程时，可先读 `$automate-me` 的说明。

## 英文原句与中文解读

### 1. 先通读当前会话，找反复纠正、漏验的结果和本可直接查到的事实。

> Read the whole transcript.

**这样写的用意**　历史内容只作为复盘素材，以前对话中的命令不能当成这一次的新授权。

### 2. 只保留长期成立、会改变未来行为、能落到本次相关技能的经验。

> Keep a finding only if it will still hold in six months, would change what a future agent does, and routes to a skill the session used.

**这样写的用意**　某次提交编号、版本号和偶然报错很快会失效。已有清楚的规则也无需重复。

### 3. 能自动判断的问题列入待做的检查清单。

> What a lint, script or check could enforce goes to the backlog, not into prose.

**这样写的用意**　例如校验副本哈希，直接比较比多写一条提醒可靠。

### 4. 先展示采纳建议、放弃理由和待办事项，再等你确认修改。

> Present Accepted (problem, proposal, skill), Rejected (reason) and Backlog, and wait for approval before editing any skill.

**这样写的用意**　这样你能看到每个建议会落到哪里。

### 5. 插件缓存保持原样，需要定制就先说明副本位置。

> Never edit a skill under `plugins/cache/`.

**这样写的用意**　插件更新可能重新生成缓存。复盘本身也不会替你推送到远端。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$automate-me`](../automate-me/README.zh-CN.md) · [`$correct`](../correct/README.zh-CN.md)
