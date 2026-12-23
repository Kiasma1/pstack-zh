# 把状态变化和证明画成图 · `statechart`

想知道什么操作顺序会触发错误，或者想看懂 Lean 4 数学证明依赖哪些结论时用。它能检查模型或证明，再画出关系图。

## 怎样调用

**手动调用**　Cursor 输入 `/statechart`。安装本仓库的技能后，Codex 输入 `$statechart`。

```text
$statechart 用 TLA+ 模拟钱谱连续点开甲、乙两枚钱币的过程。检查甲图晚到会不会覆盖乙图，用中文画最短出错路径。需要联网安装工具时先说明。
```

**你可以期待什么**　得到模型假设、检查范围、状态图或反例、复跑命令和实际复现情况。未运行的步骤单列。

**使用提醒**　想以后每次改动都检查同一条要求，可以用 create-formal-verification-skill 建成项目技能。

## 英文原句与中文解读

### 1. TLA+ 描述系统怎样变化，Lean 4 检查结论如何被证明。输出目录必须为空或新建。

> The first positional argument picks TLA+ or Lean 4 mode.

**这样写的用意**　Windows 原生环境要用支持的 Node 版本。Lean 模式要求 4.34.1 版工具，宜在项目临时副本运行。

### 2. 第一次检查 TLA+ 需要联网准备模型检查工具 TLC 和 Java。

> The first TLA+ run installs TLC and Java with mise and needs network access.

**这样写的用意**　安装技能后可能仍需准备额外工具。

### 3. 把确认过、要求始终成立的条件写成规则。

> Write each rule the operator agrees to as an `INVARIANT`.

**这样写的用意**　例如只要显示了图片，图片对应的编号就应与当前选中编号一致。

### 4. 用你看得到的状态和动作标图，精简箭头，保留出错路径。

> Label states with what the operator sees or cares about

**这样写的用意**　用“正在等图”“切到乙”“甲图晚到”标记。区分一定出错和部分情况下出错。

### 5. Lean 模式的图不能把没有证明的环节画成已通过。

> A view can never change trust classes or turn an unproven branch green.

**这样写的用意**　查看依赖图和证明树时，注意缺口、额外假设和失败步骤。

### 6. TLA+ 原始检查超过 500 个状态时只画出错路径，没有发现违规时可能没有图文件。

> Above 500 states, the command draws only bug paths and writes no `chart.mmd` when no rule breaks.

**这样写的用意**　要看报告里哪些条件被检查，哪些被跳过。

### 7. 按模型给出的最短出错路径逐步验证真实代码。复现不了时优先检查模型。

> When a TLA+ model describes code, replay each bug path against the real code as a test or live repro, one step per action.

**这样写的用意**　图里有串图路径，仍需在应用里确认。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$create-formal-verification-skill`](../create-formal-verification-skill/README.zh-CN.md) · [`$maintain-formal-verification-skill`](../maintain-formal-verification-skill/README.zh-CN.md)
