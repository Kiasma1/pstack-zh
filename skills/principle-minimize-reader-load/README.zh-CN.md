# 让代码更容易追踪 · `principle-minimize-reader-load`

想知道一个值从哪来、谁能改它，却要翻很多文件时，用它减少跳转和隐藏状态。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-minimize-reader-load`。安装本仓库的技能后，Codex 输入 `$principle-minimize-reader-load`。其他技能也可能根据任务引用这条原则。

```text
$principle-minimize-reader-load 请梳理钱谱收藏总数从哪里来、哪些操作会改变它，找出可以省去的传递层。
```

**你可以期待什么**　新读者能在约半分钟内定位来源和修改入口，并看懂哪些层可以合并。

**使用提醒**　只负责转交的层可以精简，真正承担权限检查或格式转换的位置有保留价值。

## 英文原句与中文解读

### 1. 合并只会转交参数、没有实际判断的中间层。

> Collapse layers that only forward

**这样写的用意**　点收藏后连续跳转几次才写入记录，可以寻找只传话的步骤。

### 2. 让变化只发生在最小范围，能直接算出的结果就按需计算。

> Shrink state scope

**这样写的用意**　从收藏清单得出总数，可以避免额外维护一个容易失步的数字。

### 3. 在入口说清必须始终成立的条件，供使用者依赖。

> Name an invariant once at the boundary, not in every consumer.

**这样写的用意**　编号在读入时就保证有效，后面各页能按同一规则使用。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
