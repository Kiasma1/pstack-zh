# 每完成一小步就验证 · `principle-sequence-verifiable-units`

批量修改或迁移时，把工作分成可单独检查的小批次，验证通过后再向前推进。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-sequence-verifiable-units`。安装本仓库的技能后，Codex 输入 `$principle-sequence-verifiable-units`。其他技能也可能根据任务引用这条原则。

```text
$principle-sequence-verifiable-units 请为分批转换扫描页命名设计实施计划，每批列出原始清单、唯一改动、检查和停止条件。
```

**你可以期待什么**　每批有明确输入和验收标准，能定位首个失败批次。

**使用提醒**　每步通过不代表整体正确，最后还要核对跨批次遗漏和重复。

## 英文原句与中文解读

### 1. 每一步结束都要能判断是否合格。出现失败时先查清这一批。

> Order work as small units that each end in a state you can check, and do not advance until the current one is green.

**这样写的用意**　先确认一本书的页码和图片都对，再处理下一本。

### 2. 从已知正确的状态开始，每次只改一件事。自动工具完成后也要逐批验证。

> Run the per-unit check even when a tool does the edits.

**这样写的用意**　脚本运行成功仍要核对实际处理的文件数。

### 3. 按方便复核的顺序交付。先展示能复现故障的测试再修复，先记原结果再比较改动。

> Deliver in the order that proves the work: the failing test first, then the fix. The subtraction before the reshape. The baseline before the treatment.

**这样写的用意**　别人能独立确认问题原来存在、修改后确实消失。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
