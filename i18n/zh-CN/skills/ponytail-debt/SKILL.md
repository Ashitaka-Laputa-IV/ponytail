---
name: ponytail-debt
description: >
  把每一处 `shortcut:` 注释（以及旧版的 `ponytail:`）汇总成一份技术债清单。一次性报告，
  不改任何东西。用于“ponytail 债务”“ponytail 都推迟了什么”“列出这些捷径”，
  以及 /ponytail-debt。
---

每一处有意为之的 ponytail 捷径，都会用一条 `shortcut:` 注释标明它的上限和升级路径
（旧代码里可能写作 `ponytail:`）。这份 skill 把它们收拢成一份清单，免得某个“先这样”
悄无声息地变成永久方案。

## 扫描

在仓库里 grep 注释标记，跳过 `.git`，以及 `.gitignore` 文件忽略的一切（依赖、构建产物、
缓存，不论什么技术栈）：

`git grep --no-index --exclude-standard -nE '(#|//|/[*]) ?(shortcut|ponytail):'`  （如果你的技术栈用别的注释前缀，补上）

如果用户指定了自己的标记词（`/ponytail-debt TODO`），就改 grep 那个词。

每个命中算清单里的一行。只抓带注释前缀的命中，这样只是提到这套约定的正文不会被收进清单。
跳过并非“推迟处理”的命中，比如关于键盘快捷键的说明。

## 输出

每个标记一行，按文件分组：

`<file>:<line>, <what was simplified>. ceiling: <the limit named>. upgrade: <the trigger to revisit>.`

约定格式是 `shortcut: <上限>, <升级路径>`，所以直接从注释里摘出上限和触发行。
想给每行再加个负责人？用 `git blame -L<line>,<line>`。

标出烂掉的风险：任何没写升级路径或触发条件的标记注释，都打上 `no-trigger` 标签——
正是这些会悄无声息地烂掉。

结尾写 `<N> markers, <M> with no trigger.`。什么都没找到：`No shortcut debt. Clean ledger.`

## 边界

只读并报告，不做任何改动。要持久化保存，先询问，得到同意后把清单写入文件
（例如 `PONYTAIL-DEBT.md`）。一次性任务。
