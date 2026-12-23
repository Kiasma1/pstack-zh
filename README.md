# pstack 中文指南

**把一句模糊的需求，变成能够验证的任务。** pstack 是 [Lauren Tan（Poteto）](https://x.com/poteto) 编写的一套 AI 协作技能，覆盖需求分析、技术学习、方案设计、代码审查和结果验证。

这是社区整理的中文版本。源码直接取自 **[Cursor 官方仓库 · cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)**。60 个技能各有一份中文说明书，包含调用方法、示例、英文原句和中文解读。

[查找 60 个技能](GUIDE.zh-CN.md) · [看 reframe 和 sharpen 的实战教程](REFRAME-SHARPEN.zh-CN.md) · [阅读上游英文说明](README.en.md)

## 先试哪一个？

| 你的情况 | 在 Cursor 中试试 | 中文说明 |
| --- | --- | --- |
| AI 刚才的话我没看懂 | `/bro 用两句大白话重讲刚才的回答。` | [简化回答](skills/bro/README.zh-CN.md) |
| 有想法，但说不清楚 | `/reframe 翻图时总觉得卡，帮我分清可能的问题。` | [找准术语](skills/reframe/README.zh-CN.md) |
| 目标定了，想把任务做扎实 | `/sharpen 把“加快打开大图”改写成可以实测的需求。` | [细化方法与验收](skills/sharpen/README.zh-CN.md) |
| 想看懂一个功能 | `/teach 请用中文讲讲点开图片后发生了什么，为什么这样设计。` | [学习项目原理](skills/teach/README.zh-CN.md) |
| 想知道刚才做到了哪一步 | `/ketchup 汇报进展，列出需要我决定的事项。` | [回顾当前对话](skills/ketchup/README.zh-CN.md) |
| 不知道该选哪个 | `/poteto-help 我想复查这次改动，推荐哪个技能？先只介绍用法。` | [挑选技能](skills/poteto-help/README.zh-CN.md) |

## 安装与调用

### Cursor · 使用官方插件

按[原作者的安装说明](README.en.md#install)，在 Cursor 聊天中输入以下命令。

```text
/add-plugin pstack
```

安装后用 `/技能名` 调用。官方插件提供原版工作流程，配套中文说明可以在[本仓库的导航页](GUIDE.zh-CN.md)在线阅读。

### Codex · 安装附带中文说明的技能

**让 Codex 帮你安装**　复制下面这段话到新对话。

```text
请从 https://github.com/Kiasma1/pstack-zh 的 skills/ 目录安装全部 60 个技能到我的个人 Codex 技能目录。
保留中文说明书、英文执行规则、配置、脚本和参考资料。
先检查同名技能，已有的跳过并列出差异。只安装 skills/ 下的内容，保留现有模型配置。
安装后检查识别到的技能数量，告诉我怎样使用 reframe 和 sharpen。
```

**自己用命令安装**　准备好 Git、Node.js 和 npm。若已有同名技能，请先备份，或用上面的提示词逐项核对。

```sh
git clone --depth 1 https://github.com/Kiasma1/pstack-zh.git
npm exec --yes --package=skills -- skills add ./pstack-zh/skills -a codex -g --skill "*" --copy --no-telemetry
```

只想试两个技能，把 `--skill "*"` 换成 `--skill reframe sharpen`。安装后在 Codex 新对话里输入 `$` 选择技能，例如 `$reframe`。

**使用范围**　原版为 Cursor 设计。教程中的 `/技能名` 在 Codex 里写成 `$技能名`。本仓库给 59 个手动技能附加了 Codex 触发配置。[`setup-pstack`](skills/setup-pstack/README.zh-CN.md) 也可按描述匹配，它配置的是 Cursor 的模型规则。依赖 Cursor 子助手、云环境和会话记录的流程，在其他工具中可能只能完成部分步骤。

## 两个技能怎么一起用？

先用 `reframe` 找准问题。比如你说“图片浏览不舒服”，它可以帮你区分手指拖动时图片不跟手、移动时掉帧、点开后等待太久。

```text
$reframe 我觉得钱币图片翻起来不顺。请列出几种可能的原因，
每种给一个我能亲手做的小测试。只分析需求，先不改代码。
```

试过后，如果最困扰你的是点开图片后很久才能看清钱文，就用 `sharpen` 把这个目标写具体。

```text
$sharpen 这次只缩短从点击图片到看清钱文的时间。
请把需求改写成一份任务，写清原始材料、对照方法和验收标准，保留原图清晰度。
```

确认改写后的范围，再让执行助手动手。目标本来就明确时，可以直接用第二步。

[完整案例 · 图片加载优化与万历通宝河手重钱研究](REFRAME-SHARPEN.zh-CN.md)

## 来源与许可

- 原作者为 **Lauren Tan（Poteto）**，原项目位于 [cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack)。
- 本次采用 [pstack 0.15.51 的固定源码版本](https://github.com/cursor/plugins/tree/48669ee2546d78385e7ef9373fa389050f03b910/pstack)。原版 README 保存为 [README.en.md](README.en.md)，保留英文技能、脚本、资源和 [MIT 许可证](LICENSE)。
- 中文导航、各技能的中文说明书、实战教程和 Codex 手动触发配置由本仓库补充。上游附带的 [Benny 自动化](automations/benny/README.md) 供 Cursor 单独配置，不计入 60 个常规技能。
