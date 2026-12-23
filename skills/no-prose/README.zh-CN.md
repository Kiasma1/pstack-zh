# 用实验证据精简 AI 指令 · `no-prose`

项目规则和技能越来越多时，用它判断哪些指令真正有帮助。完整流程会改文件、增加自动检查并删除不达标的内容，运行成本较高。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/no-prose`。安装本仓库的技能后，Codex 输入 `$no-prose`。

```text
/no-prose 请只读盘点项目的 AGENTS.md。把每条规则归类，保留原件保护、备份和发布授权约定。不要修改、删除或运行盲测。
```

**你可以期待什么**　逐条给出建议和自动检查例子。没有实跑对照实验时，不应声称删除某条不会影响质量。

**使用提醒**　只想听建议时，明确要求只读审计。深度盲测需要明确授权、额外资源和隔离环境。

## 英文原句与中文解读

### 1. 确定范围，记录文件大小，逐条区分重复信息、能自动检查的要求和需要人判断的约定。

> Scope defaults to the repository root, or to the directories and files the caller names.

**这样写的用意**　一份文件可能既有重复说明，也有不可缺少的发布授权规则。

### 2. 先把能检查的规则做成类型限制或测试，用违规样例确认会失败，再删被替代的说明。

> Verify each new check fails on a real violation, then delete the replaced prose completely.

**这样写的用意**　比如导出不能覆盖原件，先用同名文件演示检查确实能拦住误覆盖。

### 3. 保护操作、风险和权限的条款，只有替代机制经过验证后才考虑精简。

> Keep operational, risk, and policy guardrails until real enforcing code exists and passes verification.

**这样写的用意**　只有实现计划时，仍需保留原备份和恢复约定。

### 4. 提前选一两个真实任务，写好客观评分方法、压力测试和保留门槛。

> Pre-register the prune rule before running any arm.

**这样写的用意**　避免看完结果再临时调整标准。

### 5. 完整指令、只留领域规则、最小根指令三组各独立跑三次，其他条件一致。

> Run 3 fresh isolated replicates per condition

**这样写的用意**　一个任务就要九次运行，还要核查实际打开的文件和各组间是否泄漏信息。

### 6. 去掉分支、提交编号和说明，用实际改动和成品评分，配合自动测试及另一家模型独立评判。

> Grade blinded diffs and built artifacts only.

**这样写的用意**　看每组成绩、波动、从未打开的文件和额外说明的实际作用。

### 7. 完整流程按预定标准删减，重复错误交给自动检查。

> Convert every recurring failure mode seen across replicates into a test, type, or lint instead of adding new prose.

**这样写的用意**　单个短文件仅剩少量必须靠判断的安全条款时可提前结束。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$technical-writing`](../technical-writing/README.zh-CN.md) · [`$unslop`](../unslop/README.zh-CN.md) · [`$no-comments`](../no-comments/README.zh-CN.md)
