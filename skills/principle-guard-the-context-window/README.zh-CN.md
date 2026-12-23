# 控制对话中的资料量 · `principle-guard-the-context-window`

材料太多、对话太长时，按范围分批阅读，让主对话保留结论和必要证据。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-guard-the-context-window`。安装本仓库的技能后，Codex 输入 `$principle-guard-the-context-window`。其他技能也可能根据任务引用这条原则。

```text
$principle-guard-the-context-window 请分批检查钱谱导入日志，主对话保留错误类型、次数和定位线索，不贴整份日志。
```

**你可以期待什么**　能看出已覆盖的范围、待查批次和可追溯的异常样例。

**使用提醒**　压缩篇幅时保留原始证据的位置和未核实项，避免把抽查看成全查。

## 英文原句与中文解读

### 1. 一次塞进太多材料会挤掉细节，影响推理，甚至中断工作。

> Context overflow degrades reasoning quality, creates compression artifacts, and halts progress.

**这样写的用意**　检查上千条日志时，原样贴完日志可能让之前确定的判断标准被忽略。

### 2. 限定每批处理的文件、对话轮次和工具开销。大量资料可以分工阅读后汇总。

> Limit files per phase, set turn budgets, account for mechanism costs.

**这样写的用意**　每批留下异常编号、关键原句和来源，后续只重读有疑问的部分。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
