# 把业务规则放进数据结构 · `principle-model-the-domain`

每加一个功能就得再补一串判断，或几个开关必须同步切换时，重新整理业务状态。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-model-the-domain`。安装本仓库的技能后，Codex 输入 `$principle-model-the-domain`。其他技能也可能根据任务引用这条原则。

```text
$principle-model-the-domain 钱谱导入页偶尔同时显示完成和失败。请梳理可能状态、允许的转换和应排除的组合。
```

**你可以期待什么**　得到一份状态表，能解释成功、失败、取消和重试时界面分别显示什么。

**使用提醒**　新结构要实际减少矛盾或重复分支，光换一套名称没有帮助。

## 英文原句与中文解读

### 1. 让数据本身只允许合理的组合，减少补救性的判断。

> The right structure makes invalid states unrepresentable and deletes branches.

**这样写的用意**　导入任务只能处于等待、进行中、成功或失败中的一种。

### 2. 有阶段的流程用状态和转换规则表达。查找、排队和分类则选择与用途匹配的结构。

> Reach for a state machine instead of scattered booleans or phase checks

**这样写的用意**　先规定失败后可以重试，成功后不能再次自动执行。

### 3. 规则清楚、局部且稳定时保留简单写法。

> Do not force it.

**这样写的用意**　只控制一个面板展开或收起的开关足够直观。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
