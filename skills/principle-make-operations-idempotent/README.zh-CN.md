# 让操作中断后也能安全重跑 · `principle-make-operations-idempotent`

导入、备份或更新可能被打断时，确保多次运行和一次顺利完成得到同样的结果。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-make-operations-idempotent`。安装本仓库的技能后，Codex 输入 `$principle-make-operations-idempotent`。其他技能也可能根据任务引用这条原则。

```text
$principle-make-operations-idempotent 请用样例图片验证批量导入，连续运行两次，再在写索引前中断并重试。
```

**你可以期待什么**　每张图最终只有一条正确索引，文件完整，无重复记录。

**使用提醒**　临时文件也可能属于正在运行的任务，确认已经失效后才可清理。

## 英文原句与中文解读

### 1. 重跑时先对比实际情况和目标，只补差异。

> Read the current state, compare it to the goal, and apply only the difference.

**这样写的用意**　已完成且内容正确的图片不用再次复制。

### 2. 先写到临时位置，写完再改成正式名称。下次启动时要能辨认上次遗留的半成品。

> Write to a temporary path and rename it into place.

**这样写的用意**　未写完的文件不会被当成完整图片。

### 3. 除了连续跑两遍，还要考虑在各步骤中断后能否自行核对、恢复。

> What if the previous run crashed at every possible point?

**这样写的用意**　分别模拟复制中断和复制完成却没写索引。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
