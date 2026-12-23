# 复查应用验收步骤 · `maintain-verification-skill`

项目已有验收技能和功能清单，界面或入口改过之后，用它逐项复查说明和自动操作脚本是否还管用。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/maintain-verification-skill`。安装本仓库的技能后，Codex 输入 `$maintain-verification-skill`。

```text
/maintain-verification-skill 复查钱谱现有验收技能，在隔离测试库里逐项实测。只修说明和脚本，产品缺陷单列，先不要推送。
```

**你可以期待什么**　得到功能覆盖情况、无法到达的入口及原因、修正过的脚本和复测证据。

**使用提醒**　如果还没有带功能清单的验收技能，用 `create-verification-skill` 建立。

## 英文原句与中文解读

### 1. 改动限于验收技能目录，先检查功能索引有没有漏项、重项或失效链接。

> Only edit the verification skill's own directory

**这样写的用意**　若有多套验收技能，先选清要维护哪套。

### 2. 按功能分工读源码，找可疑差异，整理实际操作的方法。

> One read-only subagent per feature file, launched concurrently.

**这样写的用意**　查源码的助手只读，操作交给同一个协调者，避免同时点同一窗口。

### 3. 源码没看出问题，每项功能也要至少实际试一次。

> Required even when source looks clean.

**这样写的用意**　首次操作和失败后检查应用状态。遇到权限阻碍要写明条件和试过的入口。

### 4. 收尾后保留证据，清理本次产生的临时状态。

> evidence captured so far survives every cleanup

**这样写的用意**　留下能复查的截图，避免结束用户原本在运行的实例。

### 5. 说明写错就改说明，脚本失效就修好重试，产品坏了就单独报告。

> App behavior that's actually broken → product gap

**这样写的用意**　收藏重开后消失，不能把验收标准改成“只要点亮就算通过”。

### 6. 无改动或受阻时报告实际覆盖范围。若允许提交，已证实的修订合为一个合并请求。

> For clean or blocked: no PR, report the outcome and the coverage honestly.

**这样写的用意**　你能看出哪些功能真的跑过，哪些被卡住。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$tdd`](../tdd/README.zh-CN.md) · [`$create-verification-skill`](../create-verification-skill/README.zh-CN.md)
