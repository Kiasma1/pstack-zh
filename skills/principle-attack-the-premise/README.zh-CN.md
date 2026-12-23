# 验证共同假设 · `principle-attack-the-premise`

依赖同一假设的两次修复都没通过相同检查时，先查这个假设。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-attack-the-premise`。安装本仓库的技能后，Codex 输入 `$principle-attack-the-premise`。其他技能也可能根据任务引用这条原则。

```text
$principle-attack-the-premise 钱谱切币反应慢，加缓存和预加载都没解决。请找出两次改动的共同假设，设计一项能推翻它的检查。
```

**你可以期待什么**　看到明确的假设、正反两种预期和实测证据。缺设备时标出待测项。

**使用提醒**　两次改动碰到不同问题时，先确认是否卡在同一项验收上。

## 英文原句与中文解读

### 1. 用一句话写出几次改动共享的前提。

> Write the premise down: the one sentence every failed fix assumed.

**这样写的用意**　调大缓存和提前读图都可能假定切换慢是因为图片没准备好。

### 2. 再改之前找一项能区分猜测对错的观察，实际验证它。

> Find an observation that would come out differently if the premise were false, and make it.

**这样写的用意**　已加载的图也要等松手才动，就该查手势处理。

### 3. 看失败案例有何共性，改变造成这些失败的条件。

> Look at how the failures are distributed, not only at how large they are.

**这样写的用意**　分开记录首次打开、再次打开和连续横滑，避免平均值掩盖差异。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
