# 弄懂功能现在怎么运作 · `how`

想看懂点一个按钮之后发生了什么，或者不知道某项功能应该放在哪个模块时，用它沿实际代码查一遍。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/how`。安装本仓库的技能后，Codex 输入 `$how`。

```text
/how 请只读钱谱手机端的代码，用我能看懂的中文讲讲从点缩略图到看见高清图，依次发生了什么。请标出负责读图和显示的文件。
```

**你可以期待什么**　能沿着一次点击看清数据经过哪些地方、分别由谁处理，以及下一步应去哪里看代码。

**使用提醒**　how 解释当前实现。要查当时为什么选这种做法，可以接着用 why。

## 英文原句与中文解读

### 1. 从当前项目的代码里寻找运行过程。

> Explore the codebase to answer "how does X work?" questions.

**这样写的用意**　比如从点击钱币缩略图开始，追到读取图片、显示大图的步骤。

### 2. 范围不清时，先说明自己按哪种理解去查，你可以随时纠正。

> If the scope is ambiguous, state your interpretation and explore. The user can redirect.

**这样写的用意**　指出要看手机精读卡还是桌面详情页，就能缩小范围。

### 3. 交给一个只读助手完成调查和讲解。环境不支持分派时，由当前助手直接完成。

> Spawn one Task subagent with `subagent_type: generalPurpose` and `readonly: true` that explores and explains in one pass.

**这样写的用意**　原文默认读者有开发经验。刚入门时，可以要求结合屏幕上看得到的操作，用中文解释。

### 4. 保留调查结果，只做少量润色和背景补充。

> Present the subagent's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.

**这样写的用意**　你可以核对关键文件和执行顺序，后续再追问其中某一步。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$why`](../why/README.zh-CN.md) · [`$teach`](../teach/README.zh-CN.md)
