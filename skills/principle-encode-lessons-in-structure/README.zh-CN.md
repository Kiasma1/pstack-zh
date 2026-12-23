# 让重复出错的地方自动受检 · `principle-encode-lessons-in-structure`

同一问题提醒过两次时，先想能否用检查、数据标记或脚本防止重犯。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-encode-lessons-in-structure`。安装本仓库的技能后，Codex 输入 `$principle-encode-lessons-in-structure`。其他技能也可能根据任务引用这条原则。

```text
$principle-encode-lessons-in-structure 钱谱导出时已两次漏掉原书页码。请找出能自动拦住遗漏的地方，用有页码和缺页码的样例验证。
```

**你可以期待什么**　有效记录能导出，缺失记录能定位到条目，需人工判断的例外单列。

**使用提醒**　能检查有没有页码，不代表能判断引用这一页是否恰当。

## 英文原句与中文解读

### 1. 依赖人工判断的经验，放到容易看到的位置，再给一个做错的例子。

> If the lesson needs judgment and cannot be encoded, make the instruction more prominent and add an example of the failure mode.

**这样写的用意**　钱币断代依据是否充分，可以展示容易被误判的反例。

### 2. 程序能执行的规则就交给程序，无需重复写同一条提醒。

> If the fix is structural, only use the structural fix.

**这样写的用意**　缺来源页码就不能通过导出检查，比反复提醒可靠。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
