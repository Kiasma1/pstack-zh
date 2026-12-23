# 先优化最常用的操作 · `principle-experience-first`

在加功能和打磨体验之间拿不定主意时，从使用者最在意的任务出发确定优先级。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-experience-first`。安装本仓库的技能后，Codex 输入 `$principle-experience-first`。其他技能也可能根据任务引用这条原则。

```text
$principle-experience-first 我想给钱谱精读页加六个按钮。请按连续看图和快速收藏这两个动作，给出保留、收起或暂缓的理由。
```

**你可以期待什么**　能看出各按钮对主要任务的帮助和干扰，以及如何用原型验证。

**使用提醒**　这条原则用来定目标。安排数据、测试和开发顺序可看基础设计原则。

## 英文原句与中文解读

### 1. 每个按钮都要能说明它帮人做什么。优先交付少量打磨好的功能。

> Every feature, control, and option must be justified

**这样写的用意**　精读时常用看图、切币和收藏，其他工具可以收起。

### 2. 先做原型，试过再正式开发。

> Prototype before committing (design decisions are cheaper in throwaway HTML than production code)

**这样写的用意**　用一张能点的示意页试拇指能否够到收藏按钮。

### 3. 打磨切换、对齐、间距、操作反馈和错误提示。

> Get the details right (transitions, alignment, spacing, feedback, error states)

**这样写的用意**　收藏后立刻能辨认结果，保存失败要看得懂怎样重试。

### 4. 也要考虑使用接口的同事和维护代码的人。

> The engineer who maintains the code next is a user too.

**这样写的用意**　统一管理收藏状态，能减少各页面显示不一致的问题。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
