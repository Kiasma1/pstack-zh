# 不知道用哪个技能时先问它 · `poteto-help`

刚接触 pstack 或者看到好几个相近的名字时，告诉它你遇到的具体场景，它会帮你选入口，给出一句可以照着发的需求。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/poteto-help`。安装本仓库的技能后，Codex 输入 `$poteto-help`。

```text
/poteto-help 我想弄懂钱谱为什么有时点开图片会慢。哪个技能适合查现在的流程，哪个适合查当初为什么这样设计？请用中文回答，先只推荐。
```

**你可以期待什么**　会解释 `$how` 与 `$why` 的分工。若两个问题都想弄懂，可以推荐 `$teach`，给出一条示例和出处。

**使用提醒**　提问时带上“先只推荐”。直接要求执行某项工作时，原文会引向 `$poteto-mode`，可能开始消耗较多时间和模型额度。

## 英文原句与中文解读

### 1. 回答 pstack 的使用问题，给出可直接发送的提示词和参考出处。

> Answer the user's question about pstack, hand them a prompt they can send, and link the file the answer came from.

**这样写的用意**　光知道一个陌生名字还不够，你要能马上试一次。

### 2. 咨询时先讲清楚怎么用，把执行留到你决定以后。

> For a help question, don't start the work.

**这样写的用意**　问“怎样复查改动”不等于已经授权修改项目。

### 3. 引用某个技能之前先读它自己的规则。

> Read the file you route to before you quote it

**这样写的用意**　导航可能比技能更新得慢。遇到冲突，用具体技能的说明核对。

### 4. 只核实会改变建议的现状。

> Check the state that changes the answer, and mention it only when it does

**这样写的用意**　例如你问怎样验证界面，就要看项目是否已有能操作真实应用的工具。

### 5. 先给结论，通常只附一条最合适的示范。

> Lead with the answer.

**这样写的用意**　如果你想看完整菜单，可以明确说“按用途列出所有选择”。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md) · [`$setup-pstack`](../setup-pstack/README.zh-CN.md)
