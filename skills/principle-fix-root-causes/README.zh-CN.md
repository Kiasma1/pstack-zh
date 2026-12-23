# 追到最早出错的地方 · `principle-fix-root-causes`

沿实际发生的步骤回溯，定位最早做错判断或漏处理正常情况的位置。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-fix-root-causes`。安装本仓库的技能后，Codex 输入 `$principle-fix-root-causes`。其他技能也可能根据任务引用这条原则。

```text
$principle-fix-root-causes 请排查钱谱快速切换后收藏到上一枚的原因，用测试数据重现并追踪编号首次不一致的环节。
```

**你可以期待什么**　能看到重现步骤、首次出错的位置和证据，并知道评级等操作是否受影响。

**使用提醒**　重试后碰巧成功，仍要解释第一次为什么失败。

## 英文原句与中文解读

### 1. 先重现问题，逐步追问。线索断了就补记录，观察当时的值。

> Reproduce first. Ask "why" until the answer is a wrong decision in the code. When stuck, instrument and read the actual state.

**这样写的用意**　切币后收藏错位，可以记录当前编号、画面编号和收藏编号。

### 2. 判断异常情况是否本来就允许。允许就正确处理，异常就追查来源。

> Ask whether the state that triggered the symptom is legitimate.

**这样写的用意**　未导入原图时缺图很正常。同一枚钱币意外得到两个编号，就要查编号来源。

### 3. 查找并修复其他位置的同类错误。

> Fix the pattern, not the instance. Find every place with the same fault.

**这样写的用意**　收藏和评级可能都在快速切换后拿到上一次的编号。

### 4. 如果关键线索很难找到，建议增加成本低的长期观测方法。

> If the deciding fact took a deep dig, propose the cheap, always-on signal that would have shown it at first look.

**这样写的用意**　例如画面和操作对象不一致时，记一次不含藏品详情的异常计数。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
