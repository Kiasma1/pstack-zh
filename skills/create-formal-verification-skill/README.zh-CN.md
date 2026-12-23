# 创建形式化验证技能 · `create-formal-verification-skill`

有些故障只在两个操作恰好撞在一起时出现。它把项目的一条关键要求写成可重复检查的规则，并为项目生成专用技能。

## 怎样调用

**手动调用**　Cursor 输入 `/create-formal-verification-skill`。安装本仓库的技能后，Codex 输入 `$create-formal-verification-skill`。

```text
$create-formal-verification-skill 请为钱谱的快速换图创建项目验证技能，检查两次请求无论谁先完成，都只显示当前选中的钱币。只在临时副本做故障演示。
```

**你可以期待什么**　拿到项目专用技能、复跑方法、验证范围和一次能抓住串图的演示。若真实代码已有问题，还应看到复现步骤。

**使用提醒**　两次请求的模型通过，只能说明已检查范围内的结论。界面质量和打开速度需要另行实测。

## 英文原句与中文解读

### 1. 先查你点名的问题。没点名时，优先找一旦出错损失大、常规测试又很难碰到的情况。

> If the user named an area or a bug, start there.

**这样写的用意**　比如快速换图时，上一张图可能最后才加载完。

### 2. 用小模型检查给定范围内的各种操作顺序，常用工具是 TLA+。其他问题可以选能直接检查代码的工具。

> Whether events can happen in a bad order usually suits a model checker over a small model of the design

**这样写的用意**　如果只能生成许多输入测试真实代码，要说明证据能覆盖到哪里。

### 3. 模型每一步都要在真实代码里找到依据。

> Every part of the model or proof points to code that a reviewer can open.

**这样写的用意**　取图和显示之间若能切换钱币，就要把取图和显示分开描述。

### 4. 发现违规情况就按应用里的说法写清触发步骤，保留原检查标准。

> When the current code breaks the property, report it with the counterexample in the code's terms.

**这样写的用意**　比如先打开甲、再打开乙、乙先显示、甲晚到并盖住乙。这个顺序就是一条反例。

### 5. 把受检查的文件和上次核对的代码版本写进新技能，附上可复跑的命令和工具版本。

> Put the coverage record and the sync commit in the skill

**这样写的用意**　方便下次定位要复查的地方。TLA+ 的检查结果可以用 `statechart` 看图。

### 6. 在临时副本里故意制造错误，确认技能能抓到它，恢复后再跑一次。

> It must catch the break.

**这样写的用意**　只看到检查成功，还不知道出错时能否报警。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$maintain-formal-verification-skill`](../maintain-formal-verification-skill/README.zh-CN.md) · [`$statechart`](../statechart/README.zh-CN.md)
