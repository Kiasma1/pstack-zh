# 让形式化验证跟上代码变化 · `maintain-formal-verification-skill`

产品改过流程、合并过代码之后，用它检查原来的验证模型还像不像现在的程序。哪怕旧检查一直通过，也值得核对。

## 怎样调用

**手动调用**　Cursor 输入 `/maintain-formal-verification-skill`。安装本仓库的技能后，Codex 输入 `$maintain-formal-verification-skill`。

```text
$maintain-formal-verification-skill 图片加载拆成预览图和高清图两步后，请复核原防串图模型。只更新验证材料，区分真实缺陷和模型过时。
```

**你可以期待什么**　逐项看到仍一致、已更新、发现缺陷或受阻的结论，附更新依据、重跑结果、故障演示或反例。

**使用提醒**　尚无模型或证明时，先用 `create-formal-verification-skill`。

## 英文原句与中文解读

### 1. 默认只调整模型、检查脚本、规则和相应技能。

> Edit only the verification

**这样写的用意**　发现产品故障时单独报告，保留真实失败现场。

### 2. 找到验证技能和上次核对的版本，先按原样跑一遍。

> Run each check once before you change anything, and record the result.

**这样写的用意**　旧模型通过，只说明旧模型里的规则仍成立。

### 3. 追踪被改名、拆开、搬走的函数，以及也能改同一份数据的新入口。

> Also look for code that moved

**这样写的用意**　如果详情页也能换图，模型就要覆盖新入口。

### 4. 只有找到明确的需求变更依据，才改原先要保证的规则。

> Change a property only for a promise that changed on purpose.

**这样写的用意**　若加载分成两步，先更新步骤，保留“图和编号一致”的要求。

### 5. 失败时逐步核对真实代码能否走出这条路径。通过时，临时制造错误确认还能报警。

> If a step cannot happen in the code, the verification is wrong.

**这样写的用意**　区分模型凭空多出一条路径，还是程序真有机会串图。

### 6. 只把实际核对的版本记为新同步点，复跑技能并说明盲区。

> Do not move the sync commit for a blocked check

**这样写的用意**　工具缺失的项目保留上次记录，下次能接着查。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$create-formal-verification-skill`](../create-formal-verification-skill/README.zh-CN.md) · [`$statechart`](../statechart/README.zh-CN.md)
