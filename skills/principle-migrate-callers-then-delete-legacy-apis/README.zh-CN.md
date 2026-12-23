# 迁完使用方再移除旧接口 · `principle-migrate-callers-then-delete-legacy-apis`

替换项目内部功能入口时，把所有使用位置和测试一并迁过去，减少长期维护两套入口的负担。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-migrate-callers-then-delete-legacy-apis`。安装本仓库的技能后，Codex 输入 `$principle-migrate-callers-then-delete-legacy-apis`。其他技能也可能根据任务引用这条原则。

```text
$principle-migrate-callers-then-delete-legacy-apis 请检查钱谱内部旧查图函数有哪些使用者，拟定迁移顺序和验收办法，先不删除。
```

**你可以期待什么**　列出旧入口的使用位置、外部依赖风险、替换方式和移除条件。

**使用提醒**　搜索函数名之外，也要检查配置引用和运行时才查找的入口。

## 英文原句与中文解读

### 1. 按新接口约定更新测试，淘汰只检查旧内部步骤的测试。

> Update tests to assert the new contract, and delete tests that only protect pre-refactor implementation details

**这样写的用意**　旧查图函数被替换后，仍要验证给定编号能查到正确的图。

### 2. 先确认没有外部使用者依赖旧用法，且项目允许相关位置一起改。

> No external users depend on backward compatibility

**这样写的用意**　如果独立插件还在使用旧接口，就需要另做过渡计划。

### 3. 适合借重构简化内部接口的场景。

> The new API is part of a simplification or refactor initiative

**这样写的用意**　统一列表页和详情页的查图入口后，可以省掉重复维护。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
