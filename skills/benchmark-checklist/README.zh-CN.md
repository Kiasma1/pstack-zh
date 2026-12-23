# 检查提速数据是否可信 · `benchmark-checklist`

看到“速度快了很多”时，用它核对计时方法、比较条件和真实结果，判断改动是否真的帮用户节省时间。

## 怎样调用

**手动调用**　Cursor 输入 `/benchmark-checklist`。安装本仓库的技能后，Codex 输入 `$benchmark-checklist`。

```text
$benchmark-checklist 请用同一台设备和同一批钱币图片，对照新旧两版从点击到高清图显示的耗时。首次和重复打开分开统计，报告失败次数和波动。缺少设备或版本就写明限制。
```

**你可以期待什么**　能看出每种场景分别测了几次、结果是否正确、典型等待时间和波动范围，以及证据能否支持提速结论。

**使用提醒**　明确只要粗略估计时，可以只跑一次并注明，仍要检查错误和真实完成情况。选型或判断哪个版本更快，需要正式对照。

## 英文原句与中文解读

### 1. 先写出准备检验的具体说法，读计时脚本，查清测了什么、漏了什么、机器当时忙不忙。

> Write down the claim you expect to make

**这样写的用意**　例如明确测量从点击钱币到高清图显示的全过程，单独读取文件的时间只能说明其中一部分。

### 2. 找出最拖慢速度的环节，另跑一轮定位原因，避免诊断工具干扰正式计时。

> Name the limiter.

**这样写的用意**　如果时间主要花在解码图片，换一块更快的硬盘可能收效很小。

### 3. 两边都要按真实使用方式设置好，核对版本、数据量和缓存状态，再检查结果有没有超出硬件或耗时占比允许的上限。

> Run every side the way production runs it

**这样写的用意**　旧版首次打开、新版重复打开会偏向新版。先把首次与再次打开分开测。

### 4. 统计失败、超时和重试，还要确认结果内容正确。

> Count failures and non-success responses, and check that outputs are correct, not just present.

**这样写的用意**　一张图没加载出来也可能很快结束。看错钱币或只出现了缩略图，都不能当成高清图加载成功。

### 5. 正式比较时两边交替各跑至少 5 次，公布中位数和波动范围。

> Run each side at least 5 times, alternating (A, B, A, B, and so on)

**这样写的用意**　把用时从小到大排序，中间值反映典型情况。差距小于平时的波动时，应报告未测出稳定差异。

### 6. 同时核实用户实际等待的完整过程，确保计时结束前工作确实已完成。

> Confirm the work ran inside the timed region

**这样写的用意**　点击发出加载请求时就停表，会漏掉后续读图、解码和显示的等待。

### 7. 先说更快、更慢、没测出差异或证据不足，再给单位、次数、范围和瓶颈。

> Lead with the verdict: faster, slower, no measurable difference, or inconclusive.

**这样写的用意**　如果有一边设置不当、没确认工作完成或无法核对错误，说明缺口，暂缓判胜负。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$principle-explain-the-number`](../principle-explain-the-number/README.zh-CN.md)
