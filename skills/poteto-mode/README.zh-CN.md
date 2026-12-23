# 按任务选择一套工作流程 · `poteto-mode`

一个任务横跨定位、修改、验证等好几步时，用它协调多个技能。可以在开头明确目标、允许改动的范围和完成标准。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/poteto-mode`。安装本仓库的技能后，Codex 输入 `$poteto-mode`。

```text
/poteto-mode 请只读排查钱谱连续快滑后偶尔显示旧图的原因。先列出证据和复现步骤，区分已确认的事实和猜测。不要改文件、发布消息或提交代码。
```

**你可以期待什么**　应先明确要复现的现象，再选排查流程，给出复现条件、最早出错的位置或缺少的证据。即使没有复现，也要说清实际检查到哪一步。

**使用提醒**　这套模式可能调起多个子任务，包含提交、发布等操作流程。调用前说清允许做什么。安装本身不会让它接管所有聊天，也没有替你配置其他模型。

## 英文原句与中文解读

### 1. 它通过相邻目录找到配套技能。

> Bundled skills live at `../<name>/SKILL.md` from this file

**这样写的用意**　只复制这个文件夹会缺少分工、写作和验收等入口，整套安装能保留它们之间的引用。

### 2. 能用小实验分出高下的方案，先用原型验证。

> A fork you could settle by running something

**这样写的用意**　例如比较两个尺寸的预览图，可以在同一批图片上测打开时间和内存。

### 3. 用到某个工作原则时，先读对应的 `principle-*` 文件。

> Read the leaf skill in full for any principle you apply.

**这样写的用意**　汇报时要指出这条原则改变了哪一个具体决定。

### 4. 原文要求对强制推送、部署、删除数据等难以撤销的操作先停下来。

> Always pause

**这样写的用意**　仍要遵守你在当前对话和项目里规定的权限，不能据此扩大授权。

### 5. 主助手负责复核子任务交回的结果。

> You own every subagent's work.

**这样写的用意**　多个助手得出的结论如果不一致，要回到证据核实。

### 6. 汇报时区分实测结果、推断和猜测。

> Give each claim its evidence or a label (measured, inferred, or guess).

**这样写的用意**　看见代码里有缓存，并不能直接证明真机翻图快了。

### 7. 根据任务选择具体步骤，例如查错、优化性能或做界面对比。

> Match the task to a playbook

**这样写的用意**　任务太大或没有合适流程时，原文会交给 `$figure-it-out` 设计验证办法。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-help`](../poteto-help/README.zh-CN.md) · [`$setup-pstack`](../setup-pstack/README.zh-CN.md)
