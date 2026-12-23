# 创建应用验收技能 · `create-verification-skill`

第一次想让 AI 像用户一样打开应用、试用功能并留证时用。它会给当前项目建立一套以后还能重跑的验收步骤。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/create-verification-skill`。安装本仓库的技能后，Codex 输入 `$create-verification-skill`。

```text
/create-verification-skill 给钱谱创建项目验收技能，列出搜索、打开大图和收藏的验收方法，在隔离测试库里跑通收藏并留证。保护正式数据。
```

**你可以期待什么**　项目里应有 `verify-…` 技能、功能索引和三项操作说明。收藏要有实测证据，其余两项标明是否已跑。

**使用提醒**　生成时只要求实跑一项。今后逐项复查已有功能，用 `maintain-verification-skill`。

## 英文原句与中文解读

### 1. 先查项目里已有的启动命令、用户入口、测试工具和数据隔离方式。

> Answer these from the codebase and only ask the user what you cannot observe

**这样写的用意**　如果无法隔离真实收藏库，要先说明限制，避免同时操作同一份数据。

### 2. 等应用真的能用。新技能还要提供只读检查，确认版本和登录状态等前提。

> Ready means usable, not just that a process answers.

**这样写的用意**　窗口出现时，目录可能还没加载完。

### 3. 用控件名称、命令提示或路径定位操作目标。

> Prefer stable handles (ARIA labels, data attributes, prompt strings, route paths) over coordinates and tab order.

**这样写的用意**　窗口变宽后，按“收藏”按钮依然可靠，固定像素位置可能已变。

### 4. 同时记录操作和结果，核对文件、数据库等真实变化。

> capture the action and the resulting state, not just the final screen

**这样写的用意**　星标亮了，还要确认重开后收藏记录仍在。

### 5. 起步选三到五个主要功能，写清入口、操作、验收条件和容易卡住的地方。

> aim for the top 3-5 to start, from routes, commands, menus, or docs

**这样写的用意**　样本数据不足时记录原因，保留原验收条件。

### 6. 交付前照着新技能跑通至少一项，清理本次创建的实例和临时状态，再检查证据是否还在。

> After cleanup, confirm the evidence still exists at the named location

**这样写的用意**　这样下次接手的人可以复跑，也能找到上次的证据。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$tdd`](../tdd/README.zh-CN.md) · [`$maintain-verification-skill`](../maintain-verification-skill/README.zh-CN.md)
