# 离开一会儿后，快速看进展 · `ketchup`

同一段对话里，AI 已经做了好几步，你只想知道进展、剩下的事，以及哪些决定需要自己来做。

## 怎样调用

**手动调用**　Cursor 输入 `/ketchup`。安装本仓库的技能后，Codex 输入 `$ketchup`。

```text
$ketchup 我刚回来。请用中文告诉我，自从我说要修复翻图卡顿之后，有哪些结果，还有什么需要我拍板？
```

**你可以期待什么**　先说有没有待决定的事，再用已有截图或几句短话说明变化。若只有模拟测试通过，应单列手机实测还没做。

**使用提醒**　这条只回顾当前对话。想从多个旧对话找回一个项目的进度，用 `$recall`。

## 英文原句与中文解读

### 1. 从你发出这次请求之前的上一条消息算起，梳理这段对话里的变化。

> Catch the user up on what changed in this chat since the last message they wrote before `/ketchup`

**这样写的用意**　助手的通知和分工回报不会把起点往后挪。

### 2. 只读核对当前进展，使用已经有的证据。

> Keep this turn read-only.

**这样写的用意**　查看检查结果可以，启动一次新构建或向外发消息就超出了这次回顾的范围。

### 3. 只列真正需要你决定或操作的事。

> An action item is a call or step only the user can take

**这样写的用意**　过去还没处理的授权也算。AI 能自行验证的项目留给它跟进。

### 4. 开头先告诉你是否有事情待定，再简要汇报进度。

> Open with one short sentence that names what waits on the user, or says nothing does.

**这样写的用意**　有多个选项时，逐项交代收益、代价和推荐理由，方便你当场决定。

### 5. 数字要有依据，没有实际截图就说明缺图。

> Never invent a number, and never draw or generate a picture of a screen you did not capture.

**这样写的用意**　用示意图解释关系可以，不能让你把设想中的画面当成测试截图。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$ketchup-video`](../ketchup-video/README.zh-CN.md) · [`$recall`](../recall/README.zh-CN.md)
