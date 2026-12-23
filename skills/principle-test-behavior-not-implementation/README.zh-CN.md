# 测试用户能观察到的行为 · `principle-test-behavior-not-implementation`

写测试或审核现有测试时，检查它能否抓住真实功能错误，同时允许内部实现正常改变。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-test-behavior-not-implementation`。安装本仓库的技能后，Codex 输入 `$principle-test-behavior-not-implementation`。其他技能也可能根据任务引用这条原则。

```text
$principle-test-behavior-not-implementation 请检查钱谱横滑测试，确保短拖不换币、有效横滑换一枚，内部手势函数改名也不影响判断。
```

**你可以期待什么**　能看到正反样例，错误行为会被测试捕获，内部调整不影响原有验收。

**使用提醒**　外部服务收到什么属于可观察行为。内部辅助函数被调用几次通常只反映写法。

## 英文原句与中文解读

### 1. 从对外入口操作，核对返回值、错误类型、能重新读取的状态和外部效果。

> A test is a claim about what users of the code can observe through its interface

**这样写的用意**　点收藏后重开清单，应当看到正确的编号。

### 2. 假设故意返回错值、漏做或多做一次，测试应该能发现。

> If the test still passes, it proves nothing.

**这样写的用意**　预期编号从样例要求得出，避免让同一个可能出错的函数算答案。

### 3. 若只调整内部步骤而结果完全一样，测试应当继续通过。

> If the test fails, it is pinned to the implementation.

**这样写的用意**　更换保存函数名称时，用户看到的收藏结果应保持一致。

### 4. 检查禁止发生的情况时，配一个确实应当发生的对照样例。

> Pair "this never happens" with a case where it does happen.

**这样写的用意**　短拖不换币，足够长的横拖则要切到下一枚。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
