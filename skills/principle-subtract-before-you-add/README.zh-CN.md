# 先精简再扩展 · `principle-subtract-before-you-add`

加功能或重构之前，先盘点已不用的代码、重复检查和空引用，在简单基础上继续做。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-subtract-before-you-add`。安装本仓库的技能后，Codex 输入 `$principle-subtract-before-you-add`。其他技能也可能根据任务引用这条原则。

```text
$principle-subtract-before-you-add 请先只读检查钱谱筛选功能，列出重复规则、可能失效的入口和证据，再说明新增朝代筛选最少要改哪里。
```

**你可以期待什么**　得到可精简项和需保留项的依据，以及增加功能的顺序。

**使用提醒**　使用次数少未必代表无用。删除前还要核对配置、动态调用和授权范围。

## 英文原句与中文解读

### 1. 先处理已确认无用的部分，再动新功能。

> Sequence removal before construction

**这样写的用意**　添加筛选条件前，先梳理多个页面重复的旧筛选规则。

### 2. 围绕真实使用设计，先保留最少的必要功能，再打磨细节。

> Design for observed usage, not speculative edge cases

**这样写的用意**　只为实际支持的导入格式编写解析和检查。

### 3. 提示词也可精简，合并重复要求，移除没有新内容的引用。

> Simplify prompts (remove redundant instructions, excessive templates)

**这样写的用意**　同一条导出要求分散在三处时，保留一份准确说明。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
