# 用实际复现来挑问题 · `interrogate`

准备接受一项改动或设计时，让多个审查者独立尝试找出失败场景，只汇报经过复核的问题。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/interrogate`。安装本仓库的技能后，Codex 输入 `$interrogate`。

```text
/interrogate 请只审查钱谱这次横滑切换的改动，重点试连续快滑后立即收藏会不会选错钱币。使用隔离样本，报告复现命令、实际结果和预期结果，先不修复。
```

**你可以期待什么**　每个已确认的问题都有可复跑的命令、输出和违反的要求。未能复核的猜测单独说明，不算作确认的故障。

**使用提醒**　这类检查会运行代码，最好事先指定隔离样本。没有复现出问题，只能说明本次检查没有发现可证实的故障。

## 英文原句与中文解读

### 1. 只报告检查结果，保留原有实现。

> Report the findings. Do not apply fixes.

**这样写的用意**　先把问题是否存在查清楚，再决定要不要修。

### 2. 优先按你划定的范围检查。没有指定时，从当前分支与基准分支的共同起点查到本地尚未提交的修改。

> The scope is what the user names.

**这样写的用意**　先复述变更目标，意图不清就向你确认。这样才能分清预期行为与故障。

### 3. 把范围内未提交的修改也带到各自独立的工作目录，让多方并行排查。

> Copy the scope's uncommitted changes into each worktree.

**这样写的用意**　每个审查者都能看到同一版改动，各自的试验也不会互相干扰。

### 4. 用真实代码、失败测试或复现脚本验证。设计还没实现时，可用小原型或当前代码做试验。

> Prove each finding with a run against the real code

**这样写的用意**　例如连续快滑后立刻收藏，检查实际收藏的编号是否与最后停下来的钱币相同。

### 5. 把每个报告里的命令重新跑一遍，只保留能复现且确实违背目标的问题。

> Verify each finding per arena Phase F by rerunning its command.

**这样写的用意**　同一根因导致的重复报告合并，其他彼此独立的已证实问题全部保留。

### 6. 若没有问题通过复核，明确说明没有已验证的发现，并列出各审查者被排除的报告数和原因。

> Say "no verified findings" when none survive.

**这样写的用意**　这样你能区分哪些猜测被排除了，哪些条件这次没机会测。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$arena`](../arena/README.zh-CN.md) · [`$architect`](../architect/README.zh-CN.md) · [`$swarm`](../swarm/README.zh-CN.md)
