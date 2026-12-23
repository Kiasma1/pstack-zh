# 先打好数据基础 · `principle-foundational-thinking`

动手加功能前，先弄清要存什么、最常怎样查、哪些步骤能共享准备工作。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-foundational-thinking`。安装本仓库的技能后，Codex 输入 `$principle-foundational-thinking`。其他技能也可能根据任务引用这条原则。

```text
$principle-foundational-thinking 请规划钱谱多书检索的数据组织和实施顺序，考虑按编号找图、按朝代筛选和同时导入。
```

**你可以期待什么**　能看到数据样例、主要查询方式、并发处理和每一步检查点。

**使用提醒**　先把关键数据想清楚即可，远期功能可以等有实际需要再设计。

## 英文原句与中文解读

### 1. 先定义核心数据，根据最常见的读写方式选择组织形式，统一共用结构。

> Get the data shape right before writing logic.

**这样写的用意**　按钱币编号频繁找图时，可以让编号直接对应图片清单。

### 2. 如果几个任务同时改同一份数据会互相影响，先隔离它们。

> Before sharing state between actors, ask what happens if another actor modifies it concurrently.

**这样写的用意**　导入时先在单独的清单里整理新图。

### 3. 先清理废弃代码，再做好共用类型和自动测试。每次提交集中解决一件事。

> Keep commits small and single-purpose.

**这样写的用意**　先验证编号查图，再接入精读和对比页，出错更容易定位。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
