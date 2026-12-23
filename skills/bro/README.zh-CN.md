# 把上一条回答讲得更直白 · `bro`

当 AI 刚说了一堆术语，你想听一句好懂的解释时，紧接着用它。

## 怎样调用

**手动调用**　Cursor 输入 `/bro`。安装本仓库的技能后，Codex 输入 `$bro`。

```text
$bro 刚才你说的“解码”和“缓存未命中”我没听懂。用两句大白话重新说一遍。
```

**你可以期待什么**　如果上一条说的是排查方向，你会读到类似“这张图可能得重新读，再处理成屏幕能显示的样子。还要测一下才知道哪一步慢。”

**使用提醒**　bro 负责简化 AI 刚给你的回答。想让 AI 复述它理解的用户需求，用 in-your-own-words。

## 英文原句与中文解读

### 1. 让 AI 重新说一遍它自己的上一条回复。

> Restate your last message.

**这样写的用意**　上一条回复刚解释了图片缓存，这次就接着讲同一件事。

### 2. 去掉行话，把前因后果说清楚。

> Stop using jargon and speak coherently.

**这样写的用意**　例如把“缓存未命中”解释为“之前没存下这张图，这次得重新读取”。

### 3. 像平时聊天一样，用更短、更自然的话说出原意。

> State it more simply and concisely, like one human talking to another.

**这样写的用意**　保留关键结论和不确定之处，省下读者查词的时间。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$in-your-own-words`](../in-your-own-words/README.zh-CN.md) · [`$reframe`](../reframe/README.zh-CN.md) · [`$sharpen`](../sharpen/README.zh-CN.md)
