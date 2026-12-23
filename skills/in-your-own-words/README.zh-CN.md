# 先让 AI 复述你的目标 · `in-your-own-words`

需求说了好几轮，担心 AI 理解偏了时，在动手前请它用自己的话复述一遍。

## 怎样调用

**手动调用**　Cursor 输入 `/in-your-own-words`。安装本仓库的技能后，Codex 输入 `$in-your-own-words`。

```text
$in-your-own-words 我说想更快比较两枚钱币，主要是反复缩放和找同一个字太麻烦。先复述你理解的目标和困难，暂时别设计方案。
```

**你可以期待什么**　得到一小段能直接核对的需求理解，点出你要比对同一处笔画，以及每次都得重新定位的麻烦。

**使用提醒**　这个技能复述你的目标。若刚才 AI 的回答太难懂，用 bro 让它重说自己的回答。

## 英文原句与中文解读

### 1. 用自己的话说清用户想达到什么结果，以及希望解决的具体问题。

> Restate in your own words what you think the user's goals are and what problem they're trying to solve.

**这样写的用意**　例如“我想更快比较两枚钱的笔画”可能只需要减少来回切图的操作。复述后你就能判断 AI 有没有误解成给所有图片提速。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$reframe`](../reframe/README.zh-CN.md) · [`$sharpen`](../sharpen/README.zh-CN.md) · [`$bro`](../bro/README.zh-CN.md)
