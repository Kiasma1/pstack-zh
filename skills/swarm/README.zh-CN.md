# 分头检查，汇成一份报告 · `swarm`

适合把互不依赖的工作拆开，例如让几位助手分别检查图片加载、滑动手感和收藏对象。也可让多个助手做同一题，再按统一标准选择。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/swarm`。安装本仓库的技能后，Codex 输入 `$swarm`。

```text
/swarm 请只读检查钱谱的翻图功能，分三路看手势冲突、旧图覆盖和误收藏。每一路给出证据，最后合并报告，标出缺少真机验证的部分。
```

**你可以期待什么**　应看到每个范围的检查结果、问题证据和缺口。若有一路没完成，该处会标成未检查，不能计为通过。

**使用提醒**　适合可以分开的工作。多个助手都在修改同一个文件时，要先拆开写入位置。并行会增加模型调用，简单问题直接问通常更合适。

## 英文原句与中文解读

### 1. 先说清怎么算做完，以及最终交付什么。

> State the done predicate and the artifact or report the swarm must return.

**这样写的用意**　例如三路都要给代码位置和复现办法，缺一路就要标出来。

### 2. 可以分任务，也可以多人做同一题。竞赛要预先说好如何选结果。

> Partition into slices, race N workers on identical briefs, or mix both.

**这样写的用意**　前者追求覆盖面，后者适合同一问题有不同解法时比较效果。

### 3. 需要写文件时，每个助手使用独立的位置。

> Give each worker its own writable output when it writes.

**这样写的用意**　减少互相覆盖，测量时还要指明同一个版本和同一种方法。

### 4. 每份分工都要独立讲清目标、范围、验证办法和要交回的内容。

> Every brief stands alone.

**这样写的用意**　官方流程使用 Cursor 的本地或云端助手。检查时先确认实际分工和工作位置。

### 5. 没有结果的部分保留为缺口。

> A gap does not count as a pass.

**这样写的用意**　有人中途退出或缺少关键证据时，就得说明哪些结论还不能下。

### 6. 最后只交一份汇总报告。

> Return one consolidated in-chat report

**这样写的用意**　按范围列出结论、问题和缺失项，避免让你自己拼接几段对话。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$arena`](../arena/README.zh-CN.md) · [`$architect`](../architect/README.zh-CN.md) · [`$interrogate`](../interrogate/README.zh-CN.md)
