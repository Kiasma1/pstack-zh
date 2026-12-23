# 写清技术说明和操作教程 · `technical-writing`

写安装指南、使用教程、项目介绍或评审说明时，用它先区分读者是想学、想完成任务、想查资料，还是想理解原因。

## 怎样调用

**手动调用**　Cursor 输入 `/technical-writing`。安装本仓库的技能后，Codex 输入 `$technical-writing`。

```text
$technical-writing 请对照当前应用和已有说明，写一份给第一次使用钱谱的人看的导入教程。每步告诉我点哪里、应该看到什么，数据风险要提前写。
```

**你可以期待什么**　得到可以逐步照做的教程，真实入口和预期画面相互对应，原理说明可以单独查。

**使用提醒**　它侧重文档结构和操作顺序。已有结构清楚的文字只需去掉套话时，用 unslop 更直接。

## 英文原句与中文解读

### 1. 文件、命令、参数和按钮要用真实名称。

> Write the real symbol, file, flag, or command name, not a synonym or a description of it.

**这样写的用意**　读者能按原名找到文件，也能直接复制命令。

### 2. 每篇选一种写法。教程带人做出成果，操作指南解决任务，参考资料方便查找，原理说明解释来龙去脉。

> One document, one mode.

**这样写的用意**　安装流程放在操作指南，复杂的设计取舍另写一页并链接过去。

### 3. 先写适用条件，再说该做什么，常见情况优先。

> Put the condition before the instruction and the common case first.

**这样写的用意**　“如果已经有收藏记录，先备份”要写在导入之前。

### 4. 每句话只安排一个动作，按顺序的步骤用编号。

> One instruction per sentence.

**这样写的用意**　拆开“选文件”“确认预览”“开始导入”，读者能逐步核对。

### 5. 同一对象从头到尾只用一个名字。

> Call each thing by one name, everywhere.

**这样写的用意**　同一个目录在前文叫“备份目录”，后文就别忽然改叫“存档区”。

### 6. 技术文档还要去掉空话，项目提交说明也要精炼。按钮等产品文案按产品自己的规范处理。

> Product UI strings are not documentation.

**这样写的用意**　改教程时核实页面上的实际按钮名，避免顺手另起名字。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$unslop`](../unslop/README.zh-CN.md) · [`$no-comments`](../no-comments/README.zh-CN.md) · [`$no-prose`](../no-prose/README.zh-CN.md)
