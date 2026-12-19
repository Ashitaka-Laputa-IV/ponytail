---
name: ponytail-gain
description: >
  展示基准测试测得的 ponytail 收益（代码、成本、速度）。一次性展示。
  用于 /ponytail-gain、“ponytail 省下了什么”、“ponytail 的影响”。
---

# Ponytail 收益

被调用时展示这块计分板。一次性：不要改动模式、不要写标志文件，也不要持久化任何东西。

数字来自 Ponytail 5 已发布的 agentic 基准测试：无头 Claude Code（Opus 5.5，默认 effort）
跑 39 个任务（真实 FastAPI + React 仓库里的功能工单、bug 修复、安全与隐私案例、小型应用），
每个任务跑 5 次，对照同一个不带该 skill 的智能体。其中 18 个任务带有正确性和安全性隐藏检查。
每个数字是各任务中位数的几何平均值。这些数字是实测结果，不是根据当前仓库算出来的。
来源：`benchmarks/results/2026-10-07-agentic.md` 和 README。

## 计分板

用纯 ASCII 条形渲染。条长表示 ponytail 相当于无 skill 基线的比例；标签里写精确数字：

```
  ponytail gain           benchmark · 39 tasks × 5 runs · Opus 5.5

  no-skill        ████████████████████  100%
  Lines of code   █████████···········   47%   ▼ 53%
  Output tokens   ███████████·········   55%   ▼ 45%
  Cost            ███████████████·····   74%   ▼ 26%
  Time            ████████████········   59%   ▼ 41%
  Hidden checks passed   97%  (no-skill 96%)
  Tests where the logic needs one   98%  (no-skill 68%)

  This repo:  /ponytail-debt  (shortcuts you deferred)
              /ponytail-audit (what's still cuttable)
```

## 诚实边界

这些是基准测试的平均值，不是这个仓库的数字。
绝不要打印针对单个仓库的节省数字（“你在这里省了 X 行 / X 个 token”）：没写出来的版本从未
存在过，所以在真实仓库里根本没有可相减的基线。唯一真实的单仓库数字来自 `/ponytail-debt`
（逐条数出来的清单），这张卡片会指向那里，而不是凭空编一个。

## 边界

一次性展示。不改任何文件，也不切换模式。
