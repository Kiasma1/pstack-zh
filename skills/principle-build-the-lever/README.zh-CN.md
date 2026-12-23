# 把复杂操作做成小工具 · `principle-build-the-lever`

哪怕只做一次，只要手工处理费力又难复核，就把操作或检查做成能重跑的小工具。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-build-the-lever`。安装本仓库的技能后，Codex 输入 `$principle-build-the-lever`。其他技能也可能根据任务引用这条原则。

```text
$principle-build-the-lever 请用手工核对过的清单作样例，写个只读小工具，检查扫描页是否缺号或重号，再重复运行验证。
```

**你可以期待什么**　拿到可重跑的工具、使用方法和样例对比结果。原件保持不变。

**使用提醒**　是否建立长期维护的独立命令行工具，仍按项目规则判断。

## 英文原句与中文解读

### 1. 手工完成一个样例，写工具跑同一样例，对照结果并确认重跑安全。

> Do the first unit by hand, then build the tool and prove it by rerunning it on that unit. Make it safe to rerun.

**这样写的用意**　手工核对一本书的缺页清单，给脚本一个已知答案。

### 2. 有明确规则时优先让工具统一执行。确需分工时，将做法、验收和边界写进一份执行者只读的技能。

> A deterministic tool beats fan-out.

**这样写的用意**　同一套页码规则可以避免各批次对封面是否计页得出不同结论。

### 3. 留下能完成操作或验证结果的最小文件。要长期用的工具随项目保存。

> Build the smallest script that does or proves the job, never a framework.

**这样写的用意**　检查缺页时，一个列出缺漏和重复页码的脚本就够了。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
