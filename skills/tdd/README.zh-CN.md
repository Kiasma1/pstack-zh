# 先用测试重现故障，再修复 · `tdd`

如果某个错误能用短小可靠的测试重现，就用它先保留错误证据，再做修复。以后每次改动还能复查同一个问题。

## 怎样调用

**手动调用**　Cursor 输入 `/tdd`。安装本仓库的技能后，Codex 输入 `$tdd`。

```text
$tdd 假设筛选后只剩一枚钱币仍能被横滑切走，请先用现有组件测试尝试复现。确认重现后做最小修复，保留多条结果的滑动行为。
```

**你可以期待什么**　看到修复前的失败原因、修复后的同一测试结果和相邻功能的复查。未能重现时应明确说明。

**使用提醒**　这份技能专注可复现的故障修复。如果每次都得搭一套昂贵环境，可以先找更小的验证方法。

## 英文原句与中文解读

### 1. 说清本来应该怎样、现在怎样，找最短的复现步骤。

> Identify the intended behavior, current behavior, affected path, and smallest observable reproduction.

**这样写的用意**　筛选后只剩一枚钱币，左右滑动应该停在原地。

### 2. 优先沿用项目里最贴近出错功能的测试。

> Prefer the closest unit, component, integration, or regression test already used for that codepath.

**这样写的用意**　已有卡片滑动测试时，在那里补一个场景通常最省事。

### 3. 先写能抓住故障的小测试，检查用户关心的结果。

> Add the smallest focused test that would have caught the bug.

**这样写的用意**　比如比较滑动前后选中的编号，避免依赖某个内部函数名。

### 4. 修复前先跑，确认失败恰好是目标故障引起的。

> Confirm it fails for the intended reason.

**这样写的用意**　图片文件缺失造成的失败无法证明有换币错误。

### 5. 尽量小范围修复，保留相邻功能，再运行同一条测试。

> Make the smallest production change that satisfies the intended behavior while preserving nearby contracts.

**这样写的用意**　单条结果保持不动，多条结果仍应正常切换。

### 6. 若难以做可靠测试，说明原因并提供最接近的实测方法。

> If failing-before evidence could not be demonstrated, state why and describe the closest regression check used instead.

**这样写的用意**　偶发问题可用固定顺序的重放脚本或有明确判定条件的日志检查。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$create-verification-skill`](../create-verification-skill/README.zh-CN.md) · [`$maintain-verification-skill`](../maintain-verification-skill/README.zh-CN.md)
