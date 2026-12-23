# 按最终目标安排迁移 · `principle-outcome-oriented-execution`

有明确阶段的大改造中，先约定何时验收、哪些中间状态可以暂时不可用，减少用完就扔的兼容代码。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-outcome-oriented-execution`。安装本仓库的技能后，Codex 输入 `$principle-outcome-oriented-execution`。其他技能也可能根据任务引用这条原则。

```text
$principle-outcome-oriented-execution 计划用测试副本更换钱谱索引格式。请划定可短时中断的功能、阶段检查、回退办法和最终验收。
```

**你可以期待什么**　能看出哪些功能可以暂时停用、何时必须恢复，以及如何证明迁移完整。

**使用提醒**　只适合有明确边界和恢复路径的改造。持续供人使用的正式版要另外安排切换。

## 英文原句与中文解读

### 1. 提前圈定可接受的短暂故障，限定范围，准备恢复办法。

> Intermediate breakage is acceptable when it is planned, scoped, and reversible

**这样写的用意**　在隔离副本里调整索引格式时，可以约定重建完成前搜索暂不可用。

### 2. 迁移过程中持续检查正在修改的关键部分。

> Keep high-signal checks for actively touched areas while migrating

**这样写的用意**　每换一批索引，都核对编号与原图的对应关系。

### 3. 最后既要检查代码，也要在运行中的成品上完整验证。

> Require full static and runtime verification at plan completion

**这样写的用意**　打开新版，实测按编号查图和收藏能否恢复。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
