# 解释测量结果 · `principle-explain-the-number`

根据耗时、速度或评分做决定前，先想清多大变化才值得行动，再查数字实际测到了什么。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-explain-the-number`。安装本仓库的技能后，Codex 输入 `$principle-explain-the-number`。其他技能也可能根据任务引用这条原则。

```text
$principle-explain-the-number 新版钱谱打开图片好像快了三成。请设计对照测试，区分首次与再次打开，说明什么证据能支持这个说法。
```

**你可以期待什么**　能看出两组处理哪些图、各测几次、耗时差多少、波动多大以及限制条件。

**使用提醒**　缺实测记录时，三成是待验证的猜测。

## 英文原句与中文解读

### 1. 测前写下能改变决定的结果和正常波动范围。波动比改进还大时先排查。

> Name the result that would change it, and the noise floor. Stop when the run-to-run spread is larger than the effect.

**这样写的用意**　同一版每次相差几十毫秒时，快几毫秒不足以说明改进有效。

### 2. 从运行记录或计数找出限制速度的资源或代码路径。

> Name the resource or code path that bounds the result, from a profile or counters taken during a run.

**这样写的用意**　若时间主要花在解码上，就能解释继续加快读取的收益为何有限。

### 3. 用证据逐项排查报错、跳过任务、缓存和对照条件等干扰。

> **List what else the number could be measuring** (errors, skipped or cached work, code that never ran, an untuned side, noise, a piece too small to matter) and rule out each one with evidence.

**这样写的用意**　一批图片显示更快，也可能是其中几张读取失败。

### 4. 报告运行次数、波动和瓶颈，测性能时核对基准测试清单。

> Keep the run count, the spread, and the limiter with the number.

**这样写的用意**　比较 AI 评分时，还要看各次是否做完相同任务，换模型后差异是否还在。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$benchmark-checklist`](../benchmark-checklist/README.zh-CN.md)
