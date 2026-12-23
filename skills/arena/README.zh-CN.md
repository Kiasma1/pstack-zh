# 让多份方案同场比较 · `arena`

设计方向还没定时，让多个助手独立做同一道题，再按事先确定的标准选出一份，吸收其他方案的长处。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/arena`。安装本仓库的技能后，Codex 输入 `$arena`。

```text
/arena 请让至少两个助手各自在独立目录里设计钱谱双币对比页的手机原型，支持切换正背面。评选后交付一版，说明取舍并在窄屏验证。保留原项目。
```

**你可以期待什么**　拿到一份整合后的原型，附评选依据、独立复评是否完成、采用了哪些改动以及窄屏验收结果。

**使用提醒**　需要能并行工作的助手，原规则要求至少两位候选者。实际可用模型受当前环境限制，多份制作和评审也会增加用量。

## 英文原句与中文解读

### 1. 明确要交付什么。所有候选者拿到同一份任务说明。

> Every candidate gets the same prompt, so the prompt is the contract.

**这样写的用意**　同样设计钱币对比页，屏幕宽度、钱币数量和可用操作应当一致。

### 2. 评选人提前列出 3～6 条可打分的标准，只把任务交给候选者。

> Derive the rubric, 3-6 concrete gradeable criteria for what success looks like on *this* task.

**这样写的用意**　例如切换正背面需要几步、窄屏能否看清编号。提前定标准可以避免看完作品再为喜欢的方案改规则。

### 3. 每位候选者有单独的输出位置，并行制作并说明取舍。

> Give each candidate its own output location

**这样写的用意**　文件互相隔离。有人没交出结果时，注明缺席，再看其他人的作品。

### 4. 逐份看完、逐项评分。条件允许时另请不同厂商的模型只读复评，意见有分歧就核对双方理由。

> Read every candidate end to end before picking.

**这样写的用意**　如果无法安排独立评审，要交代这一步缺失，便于你判断结论的分量。

### 5. 挑一份以后容易扩展、又能守住关键要求的作品做底稿。

> Pick the base a future maintainer can extend most easily without breaking invariants.

**这样写的用意**　得分相近时，看看哪份更容易增加新操作，同时保持两枚钱币的编号和图片对应。

### 6. 重看其他方案，只把值得保留的细节融进底稿。

> Walk each losing candidate once more for what is worth porting into the base

**这样写的用意**　几份方案一致时可以直接采用共识。差异大到无法比较时，先澄清题意再重做。

### 7. 合成后的成品要重新验收，并简述选择、借鉴、舍弃和验证的结果。

> Verify the synthesized artifact like any other output

**这样写的用意**　各个原型单独好用，合起来仍可能遮挡按钮，必须再试一次。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$architect`](../architect/README.zh-CN.md) · [`$swarm`](../swarm/README.zh-CN.md) · [`$interrogate`](../interrogate/README.zh-CN.md)
