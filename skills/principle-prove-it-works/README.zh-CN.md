# 直接验证交付物 · `principle-prove-it-works`

准备宣布完成前，从使用者真正会打开的入口，检查最终结果是否符合要求。

## 怎样调用

**手动调用**　Cursor 输入 `/principle-prove-it-works`。安装本仓库的技能后，Codex 输入 `$principle-prove-it-works`。其他技能也可能根据任务引用这条原则。

```text
$principle-prove-it-works 请验证钱谱导出的收藏清单，直接打开成品，核对总数、前三条和末条记录，再说明未验证项。
```

**你可以期待什么**　报告实际文件、比对依据和差异，区分抽查与逐行核验。

**使用提醒**　无法接触设备或成品时，应标明缺失的证据，保留已经完成的检查。

## 英文原句与中文解读

### 1. 运行功能、读取实际结果，检查具体改动。编译通过只能说明程序能构建。

> Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff.

**这样写的用意**　打开导出的表格，核对内容和顺序，不能仅凭文件时间判断。

### 2. 发现异常时先排除检查手段本身出错的可能。

> When a check fails, suspect the observation method before the system.

**这样写的用意**　确认打开的是刚导出的表格，排除同名旧文件。

### 3. 尽可能做成可重复的检查，展示结果，需要长期审计时再保存完整记录。

> Script the check when you can.

**这样写的用意**　逐行比较编号和来源，下次更新也能同样检查。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$poteto-mode`](../poteto-mode/README.zh-CN.md)
