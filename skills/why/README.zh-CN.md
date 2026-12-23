# 查当初为什么这样设计 · `why`

遇到一个看不懂的数字或设计决定时，用提交记录、合并讨论和当时的说明，找出选择背后的原因。

## 怎样调用

**手动调用**　Cursor 输入 `/why`。安装本仓库的技能后，Codex 输入 `$why`。

```text
$why 为什么精读卡把横滑门槛设为 40？请查引入和调整这个数值时的历史记录，用中文区分作者原话、你的推断和仍然未知的部分。
```

**你可以期待什么**　若记录只有代码改动，没有原因，回答应说明这个数值何时出现、能确认什么，以及为何仍不知道选它的理由。

**使用提醒**　想了解手指松开后代码怎样判断换币，请用 `$how`。如果项目没有保留历史，单靠当前文件常常无法还原设计动机。

## 英文原句与中文解读

### 1. 沿时间顺序查引入这项设计的提交、合并讨论和后续调整。线索少时再找其他记录。

> Answer from the record, not the code: read the commits and PR discussions that introduced the target and each later change, and other sources if the trail is thin.

**这样写的用意**　当前代码能告诉你门槛是多少，选择这个数字的理由可能只写在讨论里。

### 2. 引用作者真正写过的话，单列推断和仍然无解的问题。

> Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.

**这样写的用意**　缺少用户测试记录时，不能断言 40 是实测最优值。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$how`](../how/README.zh-CN.md) · [`$teach`](../teach/README.zh-CN.md)
