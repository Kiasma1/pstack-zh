# 把工作习惯整理成个人技能 · `automate-me`

当你经常重复交代沟通风格、操作权限或验收方式时，用它整理一份以 -mode 结尾的个人协作技能。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/automate-me`。安装本仓库的技能后，Codex 输入 `$automate-me`。

```text
/automate-me 只用当前工作区最近两周的对话，整理我对文件备份、汇报方式和验收的长期偏好，给我一份个人模式草稿。先在对话里展示，不落盘、不提交、不发布。
```

**你可以期待什么**　得到一份只含有据可查的长期习惯的草稿。偶尔提到的要求或相互矛盾的偏好会留给你确认。

**使用提醒**　只想固定一个具体流程，例如每周如何导出报表，直接创建专项技能更合适，无需分析整段工作历史。

## 英文原句与中文解读

### 1. 先在项目和个人技能目录里查找你的同名模式，确认更新旧版还是新建。

> Check for an existing skill

**这样写的用意**　更新时从上次修改之后的记录找变化，保留仍然有效的安排。

### 2. 只看当前工作区的对话记录，先找到 Cursor 为这个项目保存对话的位置。

> Use only that path.

**这样写的用意**　避免把其他项目的私人对话或临时约定带进来。

### 3. 把近期记录分成几段交叉核对。至少两段都出现的偏好比较可信，孤立的说法通常舍弃。

> Cross-check across slices before elevating a signal.

**这样写的用意**　一条消息里说过“今天赶时间”，未必代表你以后都希望少做检查。

### 4. 历史记录里可能缺少你的真实意图，用少量选择题和开放问题补齐。

> Mining misses intent that hasn't come up yet.

**这样写的用意**　比如“哪些操作必须先问我”最好由你明确指定，再按沟通、权限、验收等主题整理。

### 5. 新模式默认写入限制自动调用的标记，明确想让它每轮生效时才调整。

> Opt out only if the user explicitly wants their mode to apply on every turn.

**这样写的用意**　写作时可借助技能创建工具和 unslop 精简文字。还要核对目标应用实际支持的触发设置。

### 6. 先交给你读草稿，按你的反馈精简。已有技能只需引用位置。

> Show the draft to the user and take feedback.

**这样写的用意**　你可以指出“先问我”究竟适用于哪些操作，避免所有小事都要停下来询问。

### 7. 原流程最后会在独立工作目录提交变更并发起合并请求。

> Work in a worktree off main. Commit and open a PR. Don't push to main directly.

**这样写的用意**　如果只要个人草稿，可在调用时限定范围。涉及对外发布和个人偏好时，先检查隐私与授权。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$reflect`](../reflect/README.zh-CN.md) · [`$correct`](../correct/README.zh-CN.md)
