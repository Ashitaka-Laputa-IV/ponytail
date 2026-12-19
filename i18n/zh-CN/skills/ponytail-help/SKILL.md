---
name: ponytail-help
description: >
  ponytail 级别、skill 与命令的速查表。一次性展示。
  用于 /ponytail-help、“ponytail help”、“怎么用 ponytail”。
---

# Ponytail 帮助

被调用时展示这张速查卡。一次性，不要切换模式、不要写标志文件，也不要持久化任何东西。

## 级别

| 级别 | 触发方式 | 会改变什么 |
|------|---------|-----------|
| **Lite** | `/ponytail lite` | 用户要什么就做什么，并用一行点出更小的方案。 |
| **Full** | `/ponytail` | 最小且完整的改动，在逻辑需要时补一个检查，回复里写明跳过了什么以及任何风险。默认。 |
| **Ultra** | `/ponytail ultra` | 连需求本身也质疑，动手前先顶回去。 |

级别会一直保持，直到被更改或会话结束。

## Skills

| Skill | 触发方式 | 作用 |
|-------|---------|------|
| **ponytail** | `/ponytail` | 偷懒模式本身：最少的新代码，清楚的回复，写明跳过的工作和风险。 |
| **ponytail-review** | `/ponytail-review` | 审查一次 diff 的质量：bug、安全、负载、缺失测试、速度、可删之处。每条发现都说明会出什么问题、怎么修。 |
| **ponytail-audit** | `/ponytail-audit` | 对整个仓库做同样的质量审查，并按优先级排序。 |
| **ponytail-debt** | `/ponytail-debt` | 把 `shortcut:` 注释收集成可追踪的清单。 |
| **ponytail-gain** | `/ponytail-gain` | 实测收益计分板：更少代码、更低成本、更快速度。 |
| **ponytail-task-to-pr** | `/ponytail-task-to-pr` | 输入一个任务，输出一个审查过的 GitHub PR：写代码、开 PR，然后一轮轮审查直到没有遗留问题。只在你调用时运行。 |
| **ponytail-help** | `/ponytail-help` | 就是这张卡片。 |

在 Codex CLI 和 IDE 扩展中，用 `$ponytail:ponytail`、`$ponytail:ponytail-review` 或
`$ponytail:ponytail-help` 调用 skill。Claude Code 和 OpenCode 用上面的斜杠命令形式
（OpenCode 会把它们全部作为斜杠命令提供）。

## 停用

说“stop ponytail”或“normal mode”。随时可以用 `/ponytail` 重新开启。
`/ponytail off` 也可以。

## 信息栏（Claude Code）

`/ponytail band` 隐藏提示框上方的信息栏，同一个命令会把它调回来。
`/ponytail band on` 和 `/ponytail band off` 直接指定开关。级别保持不变。
`/ponytail band import` 把你过去的 Claude Code 会话（成本、智能体时间、token）加入看板。

## 配置默认模式

默认模式 = `full`，每个会话自动启用。修改方式：

**环境变量**（优先级最高）：
```bash
export PONYTAIL_DEFAULT_MODE=ultra
```

**配置文件**（`~/.config/ponytail/config.json`，Windows：`%APPDATA%\ponytail\config.json`）：
```json
{ "defaultMode": "lite" }
```

设为 `"off"` 可关闭会话启动时的自动激活，需要时再用 `/ponytail` 手动开启。

解析顺序：环境变量 > 配置文件 > `full`。

## 更新

一次性开启自动更新：打开 `/plugin`，进入 Marketplaces，选 ponytail，Enable auto-update。
之后 Claude Code 会在启动时拉取新版本（出现提示时运行 `/reload-plugins`）。
手动刷新：先 `/plugin marketplace update ponytail`，再 `/reload-plugins`。

如果 `/plugin` 不被识别，说明你的 Claude Code 版本过旧。更新它
（`npm install -g @anthropic-ai/claude-code@latest`，或 `brew upgrade claude-code`）
然后重启。其他宿主走各自的更新流程。

## 更多

完整文档与示例：https://github.com/DietrichGebert/ponytail
