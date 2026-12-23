# 用最小改动解决问题 · `principle-laziness-protocol`

修小问题却越写越多时，找出重复判断和可以省下的额外步骤。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-laziness-protocol`。安装本仓库的技能后，Codex 输入 `$principle-laziness-protocol`。其他技能也可能根据任务引用这条原则。

```text
$principle-laziness-protocol 钱谱导出按钮和快捷键的可用条件不同。请找出重复判断，给出覆盖两个入口的最小修复。
```

**你可以期待什么**　两种入口处理相同数据时行为一致，其他功能保持原状。

**使用提醒**　最小改动仍需覆盖所有受影响的入口，不能只把一个按钮藏起来。

## 英文原句与中文解读

### 1. 同一项决定集中做一次，其他地方只使用判断结果。

> Consolidate decisions.

**这样写的用意**　是否可以导出由一处计算，按钮和快捷键共用这个结果。

### 2. 改动范围以完整解决问题为限，少加没有实际用途的层次。

> Make the smallest change that solves the problem.

**这样写的用意**　两个入口只差一个条件时，先复用已有判断。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
