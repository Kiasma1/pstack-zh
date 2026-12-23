# 让 TypeScript 更早发现错误 · `typescript-best-practices`

处理 .ts 或 .tsx 文件时，用它检查数据定义和验证方式，争取在运行之前就发现编号混用、状态矛盾或漏处理的分支。

## 怎样调用

**手动调用**　Cursor 输入 `/typescript-best-practices`。安装本仓库的技能后，Codex 输入 `$typescript-best-practices`。

```text
$typescript-best-practices 只读检查这个 TypeScript 项目里的图片加载状态和外部数据解析。指出哪里可能同时显示错误和成功，给一个最小改法及验证样例。
```

**你可以期待什么**　列出问题位置和触发条件，给出更明确的数据定义、违规输入样例及实际界面复查方法。

**使用提醒**　适用于 TypeScript 项目。钱谱的 Flutter 代码主要使用 Dart，可以借鉴建模方法，但语法和工具要换成 Dart 的。

## 英文原句与中文解读

### 1. 给不同状态一个明确标记，每种状态只带它该有的资料。

> Model variants with a `kind` literal discriminant so impossible states can't be represented.

**这样写的用意**　加载中、加载成功、加载失败分别定义，就能避免同一张图既成功又失败。

### 2. 外部输入先核实，验证通过后标明它的实际用途。

> Validate once at the boundary.

**这样写的用意**　钱币编号和书籍编号可能都是字符串，仍然应能区分。

### 3. 只有确实需要至少一项时，才要求列表非空。

> Strengthen to `NonEmpty<T>` only where the loose type forces

**这样写的用意**　搜索结果可以为空，取第一项的函数则要先处理空列表。

### 4. 外来数据先当作未知内容，优先用项目已有的格式检查工具。

> External data is `unknown`.

**这样写的用意**　导入文件扩展名正确，里面仍可能缺字段。不能靠强行声明类型跳过检查。

### 5. 让编译器在新增状态却漏掉处理分支时提示错误。

> so the compiler errors when a new variant is added.

**这样写的用意**　若新加“等待重试”，原来只认识三种状态的界面就该更新。

### 6. 能实际运行的功能尽量实测，界面要在运行中的应用里验收。

> Don't mock what you can run.

**这样写的用意**　结合能定位具体记录的结构化日志，方便查找问题来源。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$principle-type-system-discipline`](../principle-type-system-discipline/README.zh-CN.md)
