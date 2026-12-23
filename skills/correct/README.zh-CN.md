# 让反复出现的错误更难再犯 · `correct`

同一个项目里，AI 已经多次犯过类似错误时，找出共同原因，尽量让代码和自动检查直接挡住错误。

## 怎样调用

**手动调用**　Cursor 输入 `/correct`。安装本仓库的技能后，Codex 输入 `$correct`。

```text
$correct 钱谱新增书籍时已经两次漏掉搜索目录。请先核对这两次记录，判断能否共用书单，再用旧错误演示检查怎样发现漏项。先给方案，不提交。
```

**你可以期待什么**　每类重复问题有历史证据、推荐的解决办法和验证方式。若不能从结构上消除，也能看出还需要什么检查。

**使用提醒**　完整流程可能修改代码、项目规则和测试并创建提交。只想了解原因时，请注明只读分析。

## 英文原句与中文解读

### 1. 从近期修改、撤销记录、评审和项目规则里查找同类错误，至少发生两次才算反复出现。

> A class counts once it has happened twice.

**这样写的用意**　例如两次加新书都漏了更新搜索目录，先找出这两次具体记录。

### 2. 先从结构上消除容易走错的路，尽量让每份数据只有一个维护位置。

> Give each piece of state one owner and each task one supported way.

**这样写的用意**　让书架和搜索目录从同一份书单生成，就省去了来回核对。

### 3. 其次用类型限制错误写法。仍然能写错时，增加自动检查，并在报错里说明应该改用什么。

> If bad code still compiles, add a lint or CI check whose error names the file, type, or function to use instead.

**这样写的用意**　项目中已有大量旧问题时，可以先阻止新增同类错误。

### 4. 用实际行为验证规则。单纯换了内部写法，不应让测试误报。

> Test the behavior.

**这样写的用意**　新增一本书后，去书架和搜索页都查一遍。只有需要人判断的部分才留在说明里。

### 5. 优先解决最常犯的问题，每类单独提交。重现过去的错误，确认新检查抓得住，再在本机和自动流程中运行同一条检查。

> Prove each new check fails on a real past mistake.

**这样写的用意**　只测修好的版本，无法知道检查遇到旧问题时会不会照样通过。

### 6. 把还需要保留的约定和对应检查列在一起，结构上已消除的问题就删去旧提醒。

> Last, keep a table in the agent instruction file that pairs each rule with what enforces it.

**这样写的用意**　例外要注明原因、有效期和谁批准了它，避免临时放行变成长期漏洞。

---

[英文执行规则](SKILL.md) · [Codex 触发设置](agents/openai.yaml)

相关说明书　[`$reflect`](../reflect/README.zh-CN.md) · [`$automate-me`](../automate-me/README.zh-CN.md)
