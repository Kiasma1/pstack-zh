# 从新需求重新考虑设计 · `principle-redesign-from-first-principles`

新增要求牵动多个位置时，先想象这个要求从第一天就存在，再决定现有设计该怎样调整。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-redesign-from-first-principles`。安装本仓库的技能后，Codex 输入 `$principle-redesign-from-first-principles`。其他技能也可能根据任务引用这条原则。

```text
$principle-redesign-from-first-principles 钱谱要支持一枚钱币多张细节图。请从头考虑理想设计，再列出从当前版本逐步过渡的方案。
```

**你可以期待什么**　看到目标结构、受影响的位置，以及每一步如何保留已有图片和收藏。

**使用提醒**　从头思考设计并不要求把项目全部重写。可复用的部分应说明理由。

## 英文原句与中文解读

### 1. 先查清受影响的文件和原有设计。

> Read all affected files and understand the current design

**这样写的用意**　引入一币多图之前，先看导入、列表、精读和导出怎样找图。

### 2. 假如一开始就知道新要求，会怎样设计？

> if we were writing this from scratch with this new requirement, what would we build?

**这样写的用意**　如果每枚都有任意张细节图，图片清单可能比不断加新字段方便。

### 3. 把调整落实到数据定义、引用、文档、示例和设计说明。

> Propagate the change through every reference: types, docs, examples, rationale sections

**这样写的用意**　避免代码已经支持多图，导入范例仍只接受一张。

### 4. 先看清整体，再分批交付。

> Think about the whole redesign, then deliver it incrementally

**这样写的用意**　可以先兼容旧数据，再分步接入图片展示。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
