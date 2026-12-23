# pstack 中文指南

**把一句模糊的需求，变成能够验证的任务。** pstack 是 [Lauren Tan（Poteto）](https://x.com/poteto) 编写的一套 AI 协作技能，覆盖需求分析、技术学习、方案设计、代码审查和结果验证。

本仓库为社区整理的中文适配版。原作来自 **[Cursor 官方仓库 · cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)**，实际采用 **[backnotprop/pstack 多工具适配版](https://github.com/backnotprop/pstack)**。60 个技能各有一份中文说明书，包含调用方法、示例、英文原句和中文解读。

[查找 60 个技能](GUIDE.zh-CN.md) · [看 reframe 和 sharpen 的实战教程](REFRAME-SHARPEN.zh-CN.md) · [阅读上游英文说明](README.en.md)

## 先试哪一个？

下面使用 Codex 写法。在 Cursor 里，把开头的 `$` 换成 `/`。

| 你的情况 | 在 Codex 中试试 | 中文说明 |
| --- | --- | --- |
| AI 刚才的话我没看懂 | `$bro 用两句大白话重讲刚才的回答。` | [简化回答](skills/bro/README.zh-CN.md) |
| 有想法，但说不清楚 | `$reframe 翻图时总觉得卡，帮我分清可能的问题。` | [找准术语](skills/reframe/README.zh-CN.md) |
| 目标定了，想把任务做扎实 | `$sharpen 把“加快打开大图”改写成可以实测的需求。` | [细化方法与验收](skills/sharpen/README.zh-CN.md) |
| 想看懂一个功能 | `$teach 请用中文讲讲点开图片后发生了什么，为什么这样设计。` | [学习项目原理](skills/teach/README.zh-CN.md) |
| 想知道刚才做到了哪一步 | `$ketchup 汇报进展，列出需要我决定的事项。` | [回顾当前对话](skills/ketchup/README.zh-CN.md) |
| 不知道该选哪个 | `$poteto-help 我想复查这次改动，推荐哪个技能？先只介绍用法。` | [挑选技能](skills/poteto-help/README.zh-CN.md) |

## 安装与调用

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

### Cursor · 使用官方插件

按[原作者的安装说明](https://github.com/cursor/plugins/tree/main/pstack#install)，在 Cursor 聊天中输入以下命令。

```text
/add-plugin pstack
```

这条命令安装 Cursor 官方版。用 `/技能名` 调用，配套的[中文说明书](GUIDE.zh-CN.md)可以在线阅读。

### 适配版改了什么？

同一个任务在不同工具里的做法会有差别。比如回顾项目时，Cursor 和 Codex 保存对话的位置不同。适配版告诉助手该去哪里查。

| 场景 | Cursor | Codex |
| --- | --- | --- |
| 找回近期工作 | `/recall` 读取当前项目的会话目录 | `$recall` 在按日期保存的会话里筛选当前工作目录 |
| 配置模型 | `/setup-pstack` 写入 `~/.cursor/rules/pstack-models.mdc` | `$setup-pstack` 写入 `~/.agents/pstack-models.md`，由相关技能按需读取 |
| 改写需求 | `/reframe`、`/sharpen` | `$reframe`、`$sharpen`，英文执行规则与原版相同 |

**触发方式**　59 个技能默认需要手动点名，也可以在工作流程中被引用。[`setup-pstack`](skills/setup-pstack/README.zh-CN.md) 还可以按配置需求自动匹配。安装不会自动修改模型设置。云端任务、外部服务和多模型评审能否运行，取决于当前工具及账号具备的能力。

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
- 采用 [backnotprop/pstack 的固定版本 `8dc8b6a`](https://github.com/backnotprop/pstack/tree/8dc8b6a4d148e04599f0f09ea5043e7a8f87a343)，对应 pstack 0.15.51。保留适配版的[英文说明](README.en.md)、代码、资源及 [MIT 许可证](LICENSE)。
- 本仓库补充中文导航、60 份中文说明书和实战教程。上游附带的 [Benny 自动化](automations/benny/README.md) 供 Cursor 单独配置，不计入 60 个常规技能。
