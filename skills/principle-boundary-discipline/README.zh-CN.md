# 在数据入口做检查 · `principle-boundary-discipline`

导入文件、读取设置时，决定哪里该检查输入，哪里能直接使用已检查好的值。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-boundary-discipline`。安装本仓库的技能后，Codex 输入 `$principle-boundary-discipline`。其他技能也可能根据任务引用这条原则。

```text
$principle-boundary-discipline 钱谱从表格导入购藏记录。请划分日期校验、错误提示和按月统计各自的位置，举一条无效日期的例子。
```

**你可以期待什么**　能看出哪一步拦住了坏数据，以及统计函数能接收什么。

**使用提醒**　日期格式合法，仍可能不在选定的统计范围内。业务条件要单独判断。

## 英文原句与中文解读

### 1. 数据进来时先验证，转成程序需要的形式，在入口说明错误。

> Validate, narrow types, and handle errors where data crosses a system boundary (CLI args, config files, external APIs, network).

**这样写的用意**　把表格里的购买日期读成合法日期，失败时指出行号。

### 2. 内部直接使用已经保证有效的值。

> Inside, trust the types: no re-validation and no redundant nil checks.

**这样写的用意**　统计程序不用再猜日期格式。

### 3. 把业务计算写成同样输入得到同样结果的函数，把读文件和画界面留给外层。

> Business logic lives in pure functions with no framework dependencies. The shell that calls them is thin.

**这样写的用意**　换成手机导入时可以沿用相同的统计方法。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$make-bot-ui`](../make-bot-ui/README.zh-CN.md)
