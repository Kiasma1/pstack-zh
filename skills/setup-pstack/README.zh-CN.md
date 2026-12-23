# 选择各个任务用的模型和推理强度 · `setup-pstack`

希望控制多助手任务的耗时和用量时，用它检查当前能选哪些模型，按编写、审查、验证等角色分配，再决定是否保存。

## 怎样调用

**可以手动点名，也可以自动匹配。** 例如询问怎样设置 pstack 的模型和推理预算。在 Codex 输入 `$setup-pstack`，在 Cursor 输入 `/setup-pstack`。

```text
$setup-pstack 请用中文列出当前 Codex 支持的模型和推理档位，解释 medium 和 small 有什么区别。先预览各角色怎么分配，等我确认再写入。
```

**你可以期待什么**　应先看到角色、可用模型、推理强度和待确认处。确认保存后，Codex 中的 pstack 技能可以在选模型时读取 `~/.agents/pstack-models.md`。

**使用提醒**　只想用 `$reframe` 或 `$bro` 时可以跳过设置。预算是推理强度的相对档位，不保证具体花费。重复配置会重写设置文件，确认前先看差异。

## 英文原句与中文解读

### 1. 先检测当前平台能接受的模型标识，不能仅凭教程里的名字写入。

> Never write a real slug you have not confirmed is available.

**这样写的用意**　不同工具对同一款模型的称呼和可选档位可能不同。

### 2. 读取现有选择，找出需迁移的旧设置。

> If the settings file already exists, read it and treat its `# budget` line and its role values as the current choices.

**这样写的用意**　用户自选的角色要保留，确实淘汰的角色或名称变化要说清。

### 3. 在 large、medium 和 small 三档中选择。

> Offer these three options with these exact labels

**这样写的用意**　large 保持原强度，medium 通常降一级，small 通常降两级，最低到 low。继承当前模型的别名另算。

### 4. 逐项展示角色和分配结果，再让你确认。

> Show every role with its model

**这样写的用意**　有多个评审席位时，人数也影响总用量。支持的情况下可以继承当前对话的模型。

### 5. 校验每个明确指定的模型和推理强度，无法使用就重新选择。

> If a chosen real slug is not available, stop and ask again.

**这样写的用意**　模型出现在英文示例里，不能证明你当前可以调用它。

### 6. 在 Codex 里，pstack 按需读取这份设置。

> In other harnesses, pstack skills read `~/.agents/pstack-models.md` when they pick a model.

**这样写的用意**　这只影响相应技能选择模型的过程。随后可能询问要不要给项目另建验证技能，可以跳过。

---

[英文执行规则](SKILL.md)

相关说明书　[`$poteto-help`](../poteto-help/README.zh-CN.md) · [`$poteto-mode`](../poteto-mode/README.zh-CN.md)
