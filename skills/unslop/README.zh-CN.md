# 去掉套话，保留原意 · `unslop`

当 AI 写出的介绍、答复或更新说明听起来很热闹，却看不出实际变化时，用它把文字改得直接、具体。

## 怎样调用

**手动调用**　Cursor 输入 `/unslop`。安装本仓库的技能后，Codex 输入 `$unslop`。

```text
$unslop 把这句改成中文更新说明，去掉套话，保留未验证的部分。“我们重磅升级了看图体验，新增大图预览功能，真机速度仍待验证。”
```

**你可以期待什么**　可以改为“打开大图时会先显示预览。真机加载速度还没测。”

**使用提醒**　原文里有些规则专门处理英语习惯。中文重点看事实是否准确、能否一遍读懂，保留必要的条件和不确定性。

## 英文原句与中文解读

### 1. 先保持事实和原来的语气，再改表达。

> Preserve meaning and match the intended tone.

**这样写的用意**　发给朋友和写给项目用户，可以保留不同的口吻。

### 2. 能核实的观点写明来源，空泛的权威背书去掉。

> Name the source or delete.

**这样写的用意**　“专家普遍认为”如果没有可查来源，就别用来装点结论。

### 3. 同一件事可以重复用同一个词。

> One name per thing. Repeat it.

**这样写的用意**　同一个功能统一叫“收藏”，别再轮流叫“珍藏”和“标记”。

### 4. 减少装饰性表情、重复标签、程式化开场和机械总结。

> No decorative emojis.

**这样写的用意**　更新说明可以开头就写这次改了什么。

### 5. 写清做了什么、有何依据。没有测量数据时不用编数字。

> Name the mechanism or the number.

**这样写的用意**　把“体验全面升级”换成“打开大图时先显示预览”，前提是这个功能已经实现。

### 6. 每句话说清一件事，长句拆开，让读者看清谁做了什么。

> One idea per sentence.

**这样写的用意**　把已经完成的改动和仍待测试的结果分开写。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$technical-writing`](../technical-writing/README.zh-CN.md) · [`$no-comments`](../no-comments/README.zh-CN.md) · [`$no-prose`](../no-prose/README.zh-CN.md)
