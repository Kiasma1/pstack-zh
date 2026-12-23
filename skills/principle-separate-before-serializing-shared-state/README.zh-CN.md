# 并行写入时先分开存 · `principle-separate-before-serializing-shared-state`

多个任务可能同时写同一个文件或记录时，先判断它们能否各写各的。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-separate-before-serializing-shared-state`。安装本仓库的技能后，Codex 输入 `$principle-separate-before-serializing-shared-state`。其他技能也可能根据任务引用这条原则。

```text
$principle-separate-before-serializing-shared-state 两本钱谱同时导入时进度偶尔倒退。请检查它们是否在覆盖同一文件，并设计并行写入验证。
```

**你可以期待什么**　能区分独立进度和确实需要统一更新的内容，检查两本书最终记录是否都完整。

**使用提醒**　多个任务都要修改同一项库存时，分开写完简单合并可能仍有冲突。

## 英文原句与中文解读

### 1. 独立结果分开保存，等读取时再汇总。

> Default to giving each actor its own file, key, branch, or state directory, and merge only where the state is read.

**这样写的用意**　不同书籍的导入进度各写一份，展示时合并。

### 2. 两个任务即使各改一个字段，只要写的是同一份文件，就可能相互覆盖。

> Two workers writing their own field into one `state.json` is still shared mutation.

**这样写的用意**　后写入的任务可能用旧副本抹掉另一本书刚更新的进度。

### 3. 确实只能共同写一处时，用锁、单一写入者或串行步骤保证顺序。

> Instructions are not concurrency control

**这样写的用意**　只叮嘱几个任务不要撞在一起，无法约束实际运行时机。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
