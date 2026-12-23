# 让类型提前拦住误用 · `principle-type-system-discipline`

设计数据和函数参数时，把容易混淆的含义和不可能出现的组合交给编译器检查。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-type-system-discipline`。安装本仓库的技能后，Codex 输入 `$principle-type-system-discipline`。其他技能也可能根据任务引用这条原则。

```text
$principle-type-system-discipline 钱谱里页码和钱币编号都是整数，偶尔会传反。请给出能提前发现这种错误的最小类型设计和正反样例。
```

**你可以期待什么**　正常调用通过检查，调换两项时能发现错误，外部输入也有明确验证入口。

**使用提醒**　类型检查能区分页码和编号，实际页码是否存在仍需结合书目数据核对。

## 英文原句与中文解读

### 1. 让无效状态、传错参数或漏处理新情况在代码检查时就暴露。

> Make the compiler reject impossible states, mismatched primitives, and unhandled variants.

**这样写的用意**　给导入结果新增“取消”时，界面应被提醒补上对应处理。

### 2. 同样是数字或文字，只要含义不同，就分别定义类型，创建时验证一次。

> If two arguments share a primitive type but mean different things, give each its own type.

**这样写的用意**　原书页码和藏品编号不能互换。

### 3. 文件、网络、设置和数据库内容先经过入口解析，确认格式后再交给程序。

> External data is untyped until parsed.

**这样写的用意**　读到非数字页码时先说明具体行号。

### 4. 已有权威格式定义时，直接据此生成类型，避免手工维护两份。

> When a schema file owns a shape, derive the type from it instead of hand-rolling a parallel one.

**这样写的用意**　导入格式新增字段时，相关类型也能一起更新。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$typescript-best-practices`](../typescript-best-practices/README.zh-CN.md)
