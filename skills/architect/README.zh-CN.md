# 先设计，再动手 · `architect`

改动会牵动好几个地方时，先比较两种设计，弄清数据由谁管理、各项操作怎样衔接。

## 怎样调用

**手动调用**　Cursor 输入 `/architect`。安装本仓库的技能后，Codex 输入 `$architect`。

```text
$architect 钱谱的列表、详情和大图都能收藏。请先查清现有收藏记录由谁管理，给我两种保持三处一致的设计和你的推荐，只讨论方案。
```

**你可以期待什么**　能看到三处怎样读写同一枚钱币的收藏状态，以及两种方案各自的代价。

**使用提醒**　适合先定结构。只想弄懂目前点收藏后发生了什么，可以用 how。

## 英文原句与中文解读

### 1. 先查清要动到哪些系统，再画两种草图。每种都要讲清数据长什么样、操作需要哪些输入和输出、各部分分别管什么。

> Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries)

**这样写的用意**　例如收藏状态可以让列表和详情各存一份，也可以交给同一处管理。先比较能提前看出两处显示不一致的风险。

### 2. 优先选每份数据只有一个负责方、每件事有一个统一入口、使用者需要了解的细节最少的方案。

> pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least.

**这样写的用意**　列表点一下收藏，只要告诉统一入口是哪枚钱币，详情页也跟着更新。

### 3. 反复需要临时补救时，重新考虑设计。

> Redesign instead of patching if workarounds repeat.

**这样写的用意**　每加一个页面都得再写一套对账逻辑，往往说明收藏状态的归属还没理清。

### 4. 设计很大或争议较多时，调用 arena，让多方独立提出方案再评选。

> For a large or contested design, run the **arena** skill instead of sketching alone.

**这样写的用意**　多找几种思路能减少遗漏，同时会增加时间和用量。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$arena`](../arena/README.zh-CN.md) · [`$swarm`](../swarm/README.zh-CN.md) · [`$interrogate`](../interrogate/README.zh-CN.md)
