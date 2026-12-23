# 给复杂任务设计可核查的步骤 · `figure-it-out`

大任务没有现成做法，或将来要回看每个决定的依据时，先定验收条件和工作顺序，再逐步试验。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/figure-it-out`。安装本仓库的技能后，Codex 输入 `$figure-it-out`。

```text
/figure-it-out 钱谱准备更换图片索引。请设计分阶段试验，先用隔离样本验证旧编号和图片仍能一一对应。保留原始资料，每阶段记录依据和未解决的问题。
```

**你可以期待什么**　得到步骤、检查严格程度及理由、决策记录的位置，以及通过和仍待确认的事项。样本结果与整库验收分开说明。

**使用提醒**　这是一个会继续执行方案的技能。若只要计划，可以明确写“只做方案，暂不运行或修改”。

## 英文原句与中文解读

### 1. 先参考 poteto-mode 的原则，为这次任务单独设计工作流程。

> When the task matches no playbook, design one.

**这样写的用意**　例如重做图片索引时，先说明哪些文件会变、数据量有多大、怎样才算成功。

### 2. 要把完成条件写成实际能检查、出错时也能判失败的要求。

> The definition of done as a falsifiable predicate

**这样写的用意**　“每枚钱币打开后仍对应原来的图片”可以逐项核对。高风险步骤要安排更多检查，长时间工作开始前应先说明取舍。

### 3. 把任务拆成可以单独交付的小步，先验证最没把握、影响最大的地方。

> Sequence riskiest-unknown-first.

**这样写的用意**　先用一小批旧编号排查兼容性。只有互不干扰的部分才适合分开并行做。

### 4. 动手前就备好检查工具，记下原来的结果。

> Build the verification harness before the work, with the baseline captured from the pre-change state

**这样写的用意**　例如先保存每枚钱币与图片的对应表，改完才有可靠的对照。

### 5. 每步先说猜想，再做最小改动并测量真实结果。有帮助就保留，没改善就撤回该次试验。

> Each unit is an experiment.

**这样写的用意**　把每一步分别标成已验证、未验证或证据不足。检查结果好得出奇时也要看看检查方法是否有漏洞。

### 6. 用 show-me-your-work 边做边记下决定和依据。

> Log the run via the **show-me-your-work** skill.

**这样写的用意**　下次回来，你能读到为什么放弃一种做法，避免重复试错。

### 7. 最后在真实产品上，按起初定好的完成条件整体再验一次。

> Check the whole against the Phase A predicate on the real product

**这样写的用意**　索引核对成功后，还要用实际应用打开图片，标出没有机会验证的部分。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$show-me-your-work`](../show-me-your-work/README.zh-CN.md) · [`$blast-radius`](../blast-radius/README.zh-CN.md)
