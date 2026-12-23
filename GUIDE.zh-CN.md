# pstack 中文使用指南

不知道选哪个时，先在 Cursor 里输入 `/poteto-help`，说出你想做的事。下面每个技能名都能点开，里面有中文示例、预期结果和英文原句解读。

[首页与安装方法](README.md) · [实战教程 · 怎样组合使用 reframe 和 sharpen](REFRAME-SHARPEN.zh-CN.md) · [pstack 来源仓库](https://github.com/cursor/plugins/tree/main/pstack)

## 第一次用，从这几句开始

下面是 Codex 写法。使用 Cursor 时，把开头的 `$` 换成 `/`。原版的一些工作流程依赖 Cursor 的子助手、会话路径或工具。

| 你遇到的情况 | 可以直接发给 Codex |
| --- | --- |
| AI 说得太专业 | `$bro 请用中文把上一条回答讲得直白一点。` |
| 只知道哪里不好用 | `$reframe 图片左右滑动不舒服。请帮我找准术语，改写成需求，先不改代码。` |
| 想听懂一个功能 | `$teach 请用中文讲清点开图片后发生了什么，从最简单的一步开始。` |
| 刚回到正在进行的对话 | `$ketchup 现在做到了哪里，有什么需要我决定？` |
| 项目隔几天才继续 | `$recall 只查当前项目，回顾最近一周图片加载优化的进展。` |

## 怎么触发

- **59 个手动入口**。在 Codex 输入 `$` 加英文名，例如 `$reframe`。技能之间也可以互相引用。上游文档中的 `/teach` 在这里写作 `$teach`。
- **1 个可自动匹配的入口**。`$setup-pstack` 也能按配置模型和预算的需求匹配。仅安装不会写入模型设置。
- **24 条工作原则**已包含在 60 个技能中。它们通常由 `$poteto-mode` 按需读取，也可以单独点名。只问用法用 `$poteto-help`，要执行一套流程再用 `$poteto-mode`。

## 按场景查找

说明书里的钱谱场景用于演示提问方法。请按项目实际情况替换示例中的现象和次数，尤其是涉及故障、性能和历史记录的部分。

### 先选入口

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 不知道用哪个技能时先问它 | [`$poteto-help`](skills/poteto-help/README.zh-CN.md) |
| 按任务选择一套工作流程 | [`$poteto-mode`](skills/poteto-mode/README.zh-CN.md) |
| 选择各个任务用的模型和推理强度 | [`$setup-pstack`](skills/setup-pstack/README.zh-CN.md) |

### 想说清需求，或看懂别人写的东西

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 把模糊的感觉改写成专业需求 | [`$reframe`](skills/reframe/README.zh-CN.md) |
| 把原来的任务问得更深入 | [`$sharpen`](skills/sharpen/README.zh-CN.md) |
| 先让 AI 复述你的目标 | [`$in-your-own-words`](skills/in-your-own-words/README.zh-CN.md) |
| 把上一条回答讲得更直白 | [`$bro`](skills/bro/README.zh-CN.md) |
| 弄懂功能现在怎么运作 | [`$how`](skills/how/README.zh-CN.md) |
| 查当初为什么这样设计 | [`$why`](skills/why/README.zh-CN.md) |
| 听懂一个功能怎么运转、为什么这样设计 | [`$teach`](skills/teach/README.zh-CN.md) |

### 想知道进度，或把经验留下来

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 离开一会儿后，快速看进展 | [`$ketchup`](skills/ketchup/README.zh-CN.md) |
| 把本轮进展做成字幕短片 | [`$ketchup-video`](skills/ketchup-video/README.zh-CN.md) |
| 从多段旧对话找回工作进度 | [`$recall`](skills/recall/README.zh-CN.md) |
| 记录关键决定和证据 | [`$show-me-your-work`](skills/show-me-your-work/README.zh-CN.md) |
| 把这次纠正变成下次能用的改进 | [`$reflect`](skills/reflect/README.zh-CN.md) |
| 把工作习惯整理成个人技能 | [`$automate-me`](skills/automate-me/README.zh-CN.md) |

### 选方案、查影响、分头做

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 先设计，再动手 | [`$architect`](skills/architect/README.zh-CN.md) |
| 让多份方案同场比较 | [`$arena`](skills/arena/README.zh-CN.md) |
| 查清改动会波及哪里 | [`$blast-radius`](skills/blast-radius/README.zh-CN.md) |
| 用实际复现来挑问题 | [`$interrogate`](skills/interrogate/README.zh-CN.md) |
| 分头检查，汇成一份报告 | [`$swarm`](skills/swarm/README.zh-CN.md) |
| 给复杂任务设计可核查的步骤 | [`$figure-it-out`](skills/figure-it-out/README.zh-CN.md) |

### 写代码、检查性能和精简文字

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 先用测试重现故障，再修复 | [`$tdd`](skills/tdd/README.zh-CN.md) |
| 检查提速数据是否可信 | [`$benchmark-checklist`](skills/benchmark-checklist/README.zh-CN.md) |
| 让反复出现的错误更难再犯 | [`$correct`](skills/correct/README.zh-CN.md) |
| 让 TypeScript 更早发现错误 | [`$typescript-best-practices`](skills/typescript-best-practices/README.zh-CN.md) |
| 写清技术说明和操作教程 | [`$technical-writing`](skills/technical-writing/README.zh-CN.md) |
| 去掉套话，保留原意 | [`$unslop`](skills/unslop/README.zh-CN.md) |
| 审查代码注释 | [`$no-comments`](skills/no-comments/README.zh-CN.md) |
| 用实验证据精简 AI 指令 | [`$no-prose`](skills/no-prose/README.zh-CN.md) |

### 让验证可以复用，或连接外部工具

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 创建应用验收技能 | [`$create-verification-skill`](skills/create-verification-skill/README.zh-CN.md) |
| 复查应用验收步骤 | [`$maintain-verification-skill`](skills/maintain-verification-skill/README.zh-CN.md) |
| 创建形式化验证技能 | [`$create-formal-verification-skill`](skills/create-formal-verification-skill/README.zh-CN.md) |
| 让形式化验证跟上代码变化 | [`$maintain-formal-verification-skill`](skills/maintain-formal-verification-skill/README.zh-CN.md) |
| 把状态变化和证明画成图 | [`$statechart`](skills/statechart/README.zh-CN.md) |
| 为机器人设计按钮控制页 | [`$make-bot-ui`](skills/make-bot-ui/README.zh-CN.md) |

### 原则 · 先选对要解决的问题

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 先优化最常用的操作 | [`$principle-experience-first`](skills/principle-experience-first/README.zh-CN.md) |
| 按最终目标安排迁移 | [`$principle-outcome-oriented-execution`](skills/principle-outcome-oriented-execution/README.zh-CN.md) |
| 验证共同假设 | [`$principle-attack-the-premise`](skills/principle-attack-the-premise/README.zh-CN.md) |
| 先打好数据基础 | [`$principle-foundational-thinking`](skills/principle-foundational-thinking/README.zh-CN.md) |
| 从新需求重新考虑设计 | [`$principle-redesign-from-first-principles`](skills/principle-redesign-from-first-principles/README.zh-CN.md) |
| 并排试用几个设计 | [`$principle-exhaust-the-design-space`](skills/principle-exhaust-the-design-space/README.zh-CN.md) |

### 原则 · 让设计更容易维护

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 把业务规则放进数据结构 | [`$principle-model-the-domain`](skills/principle-model-the-domain/README.zh-CN.md) |
| 在数据入口做检查 | [`$principle-boundary-discipline`](skills/principle-boundary-discipline/README.zh-CN.md) |
| 让类型提前拦住误用 | [`$principle-type-system-discipline`](skills/principle-type-system-discipline/README.zh-CN.md) |
| 让操作中断后也能安全重跑 | [`$principle-make-operations-idempotent`](skills/principle-make-operations-idempotent/README.zh-CN.md) |
| 并行写入时先分开存 | [`$principle-separate-before-serializing-shared-state`](skills/principle-separate-before-serializing-shared-state/README.zh-CN.md) |
| 迁完使用方再移除旧接口 | [`$principle-migrate-callers-then-delete-legacy-apis`](skills/principle-migrate-callers-then-delete-legacy-apis/README.zh-CN.md) |

### 原则 · 用证据检查结果

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 追到最早出错的地方 | [`$principle-fix-root-causes`](skills/principle-fix-root-causes/README.zh-CN.md) |
| 直接验证交付物 | [`$principle-prove-it-works`](skills/principle-prove-it-works/README.zh-CN.md) |
| 测试用户能观察到的行为 | [`$principle-test-behavior-not-implementation`](skills/principle-test-behavior-not-implementation/README.zh-CN.md) |
| 解释测量结果 | [`$principle-explain-the-number`](skills/principle-explain-the-number/README.zh-CN.md) |
| 每完成一小步就验证 | [`$principle-sequence-verifiable-units`](skills/principle-sequence-verifiable-units/README.zh-CN.md) |
| 让重复出错的地方自动受检 | [`$principle-encode-lessons-in-structure`](skills/principle-encode-lessons-in-structure/README.zh-CN.md) |

### 原则 · 减少不必要的工作

| 你想做的事 | 点开中文说明书 |
| --- | --- |
| 先精简再扩展 | [`$principle-subtract-before-you-add`](skills/principle-subtract-before-you-add/README.zh-CN.md) |
| 用最小改动解决问题 | [`$principle-laziness-protocol`](skills/principle-laziness-protocol/README.zh-CN.md) |
| 把复杂操作做成小工具 | [`$principle-build-the-lever`](skills/principle-build-the-lever/README.zh-CN.md) |
| 控制对话中的资料量 | [`$principle-guard-the-context-window`](skills/principle-guard-the-context-window/README.zh-CN.md) |
| 让代码更容易追踪 | [`$principle-minimize-reader-load`](skills/principle-minimize-reader-load/README.zh-CN.md) |
| 可逆的常规工作先推进 | [`$principle-never-block-on-the-human`](skills/principle-never-block-on-the-human/README.zh-CN.md) |

[上游英文指南](docs/guide/README.md) · [返回首页](README.md)
