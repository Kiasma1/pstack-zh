# 听懂一个功能怎么运转、为什么这样设计 · `teach`

想学习项目原理，又看不懂一长串函数名时，用它从一个实际操作讲起，把运行过程和设计理由串在一起。

## 怎样调用

此流程以 Cursor 为主，可能依赖特定工具、助手或工作区路径。Codex 可以读取技能，执行前请核对当前工具是否支持所需步骤。

**手动调用**　Cursor 输入 `/teach`。安装本仓库的技能后，Codex 输入 `$teach`。

```text
/teach 请用中文教我钱谱点开一张图片后发生了什么，为什么预览图和高清图分开。假设我没学过 Flutter，先讲最容易理解的一层。
```

**你可以期待什么**　可以先听到一两句总解释，再追问读取、解码、显示各自负责什么。查不到设计记录时，合理推断应标明。

**使用提醒**　只想追执行步骤可选 `$how`，想找最初的决策证据可选 `$why`。原文偏向英语，示例里已明确要求中文。

## 英文原句与中文解读

### 1. 它会结合运行过程和决策依据。

> Teach sits on top of `how` and `why`.

**这样写的用意**　小改动可能只需要查其中一项，复杂功能才需要两边一起查。

### 2. 解释设计原因时保留证据的确定程度。

> Keep `why`'s confidence language intact

**这样写的用意**　“可能为了节省内存”不能被讲成作者明确说过的话。

### 3. 先用大白话解释概念，再带回你面前的例子。

> Start with a plain definition.

**这样写的用意**　比如解码就是把文件里的压缩数据还原成能画出来的像素。

### 4. 先给最短的完整解释，等你追问再往下讲。

> Give the smallest complete answer first, a sentence or two

**这样写的用意**　你可以接着问“为什么明明在本地，打开还是慢？”

### 5. 环节较多时，用几张逐步增加内容的图来解释。

> For anything with three or more moving parts, do not draw one diagram with all of them at once.

**这样写的用意**　可以先画读取和解码，再加显示，最后补上第二次打开时怎样走缓存。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$how`](../how/README.zh-CN.md) · [`$why`](../why/README.zh-CN.md)
