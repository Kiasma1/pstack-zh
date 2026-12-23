# 审查代码注释 · `no-comments`

当一段代码依赖许多注释解释例外、提醒别人别改时，用它找出哪里可以简化。完整流程会删注释、改代码。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/no-comments`。安装本仓库的技能后，Codex 输入 `$no-comments`。

```text
/no-comments 只读审查导入模块本次改动的注释。按可删、需保留和待核实分类，重点看原图保护。禁止修改或删除任何内容。
```

**你可以期待什么**　看到每条建议的理由、外部规则依据和能替代提醒的测试。文件保持原样。

**使用提醒**　它看的是程序里的注释。写给 AI 的规则文件适合另做指令审计。

## 英文原句与中文解读

### 1. 优先看指定的文件或改动。没指定时会比较当前内容和基础分支，包含未提交的修改。

> Use the caller's files or diff.

**这样写的用意**　点名文件，可以避免碰到其他人没做完的工作。

### 2. 让独立助手专看注释，再检查它的报告和实际改动。重要警告要追踪历史原因。

> Inspect its report and diff.

**这样写的用意**　官方流程可能删除依据尚未查清的注释。若涉及外部规则，建议像上面的示例一样先限定为只读审查。

### 3. 复杂问题先画设计草图，再在指定范围内做最小修复。

> Implement the smallest root-cause fix in scope.

**这样写的用意**　反复提醒先检查权限，可以考虑统一检查入口。

### 4. 涉及约束时，提出用类型限制、测试或自动检查替代文字的办法，实施前等你同意。

> Wait for interactive approval.

**这样写的用意**　例如把导入前后原图的校验值做对比。

### 5. 即使没有批准增加检查，原流程仍可能删除部分约束注释，并报告规则尚未落实。

> Otherwise delete, report the constraint open, and sketch out-of-scope work.

**这样写的用意**　只想听建议时，要明确只读和保留原文。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$technical-writing`](../technical-writing/README.zh-CN.md) · [`$unslop`](../unslop/README.zh-CN.md) · [`$no-prose`](../no-prose/README.zh-CN.md)
