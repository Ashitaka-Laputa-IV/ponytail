---
name: ponytail-task-to-pr
description: >
  把一个任务变成 GitHub PR，然后一轮轮审查并修复，直到没有遗留问题：worktree、分支、
  代码、测试、PR，以及最多 10 轮审查；每轮由一个全新的 ponytail-review 智能体发布
  行内评论，这些评论会被修复、回复并解决。它会推送到 GitHub 并在上面发帖，所以只在
  用户明确点名调用 /ponytail-task-to-pr 时才运行，绝不主动运行。
  可接受工单链接或 ID、纯文本、对话里讨论过的任务，或一个已有 PR 的链接来继续处理该 PR。
disable-model-invocation: true
---

# 从任务到 PR

把一个任务从提出做到一个干净、经过审查的 PR。PR 保持打开，留给用户合并。

需要 git、一个 GitHub 仓库、已登录的 `gh` CLI，以及随 ponytail 一起提供的
`ponytail-review` skill。

## 1. 获取任务

- 参数是一个未关闭 PR 的链接：继续处理那个 PR，不要开新的 PR。任务就是上面还没解决的
  东西。用 `gh pr view <n> --comments` 读它。第 2 步：在 PR 的分支上、已经检出它的
  worktree 里工作（`git worktree list`），没有就新建一个 worktree；不要新建分支。
  跳过第 3 步。第 4 步：从 PR 上已被拒绝的发现填充 decisions 列表，把轮次计数器设为
  该 PR 上已有最高的 `ponytail-review (round N)` 加一，先做 4b 和 4c，再继续 4a。
- 参数是一个 URL 或工单 ID：读取该工单。GitHub issue：
  `gh issue view <n> --comments`。其他系统（BrainJar、Notion、Linear、Jira……）：
  用对应系统的连接器或 MCP 工具。没有对应系统的工具：请用户把工单文本贴过来。
  绝不猜测工单内容。
- 参数是纯文本，或者没有参数：任务就是这段文本加上对话里讨论过的内容。
- 用一两句话复述任务，并用平实的话给出计划。说明计划包括推送分支、打开 PR、发布审查，
  以及在 GitHub 上回复并解决评论。等用户确认开始，再执行这套已批准的流程。
  扩大范围之前先询问。

## 2. worktree 和分支

- 如果当前检出就是一个 linked worktree，直接复用它。比较
  `git rev-parse --path-format=absolute --git-dir --git-common-dir` 给出的绝对路径。
  路径不同就说明它是 linked worktree。
- 否则从最新的默认分支创建一个 worktree：宿主有 worktree 工具就用它，没有就用
  `git worktree add`。如果你的宿主能把 worktree 或 PR 关联到会话（Codex 桌面版：
  `create_attachment`），就关联。
- 一定要新建一个功能分支。仓库有分支命名约定就照它来，否则用
  `feat/<ticket-id>-<short-slug>` 或 `fix/<short-slug>`。

## 3. 实现并打开 PR

- 实现任务。运行仓库已有的测试和 linter。以退出码为准。
- 提交、推送，并用 `gh pr create --body-file "<file>"` 打开 PR。
  遵循仓库的 PR 模板。写清改了什么、为什么改、怎么测试的；如果有工单，附上工单链接。

## 4. 审查循环

维护一个从 1 开始的轮次计数器，以及一份 **decisions** 列表：记录你拒绝的发现和理由。

### 4a. 审查（全新智能体）

每一轮都启动一个没见过当前对话的全新智能体，让它用全新的眼光审查，并等待它的答复：

- Claude Code：用 Agent 工具，general-purpose，不要 fork。
- Codex：用 `spawn_agent`，`fork_turns="none"`。
- 其他带子智能体的宿主：用它自己的子智能体工具，不要带对话。
- 没有子智能体：用你的智能体 CLI 开一次全新的无头运行，带上下面的提示
  （例如 `claude -p` 或 `codex exec`）。如果这也做不到，就只根据 diff 自己审查，
  并在报告里说明这次审查不是独立完成的。

给它的提示词：

> 审查 PR `<url>`。代码已检出在 `<worktree path>`。现在是第 `<N>` 轮审查。
> 不要改任何代码。用户已批准把这次审查发布到 PR 上。
> 1. 对 PR 应用 `ponytail-review` skill：用你的 skill 工具加载它，或者读取
>    `<与当前 skill 同一 skills 文件夹下的 ponytail-review/SKILL.md 路径>`。
> 2. 以下决定已经做出。不要重复报告，除非你有新的具体场景：`<decisions list, or "none">`。
> 3. 把所有发现作为一次 GitHub review 发布，事件为 `COMMENT`：把 JSON
>    `{"event":"COMMENT","body":"...","comments":[{"path":"...","line":N,"side":"RIGHT","body":"..."}]}`
>    写入临时文件，然后运行
>    `gh api repos/{owner}/{repo}/pulls/<n>/reviews --input <file>`。
>    每条发现一条行内评论，放在它对应的行上（范围用 `start_line` 加 `line`）。
>    每条评论正文都以 `**ponytail-review (round <N>): <Must fix|Should fix|Nice to have>**`
>    开头，后面写清该发现的四个部分。
> 4. 只要有一条评论落在 PR diff 之外的行上，GitHub 就会拒绝整次 review。
>    对照 `gh pr diff <n>` 检查每一行。diff 之外的发现放在它所属的最近改动行上，
>    或者写进 review 正文。
> 5. 没有发现：发布一条只有正文的 review，正文为
>    `ponytail-review (round <N>): no findings.`
> 6. 按组回复发现数量，以及 review 的 URL。

### 4b. 收集所有未解决事项

收集所有作者的 review 线程、review 正文和 PR 评论，不只是审查智能体的。

```bash
gh api graphql -F owner='{owner}' -F repo='{repo}' -F pr=<n> -f query='
query($owner:String!,$repo:String!,$pr:Int!){repository(owner:$owner,name:$repo){pullRequest(number:$pr){
  reviewThreads(first:100){nodes{id isResolved isOutdated path line
    comments(first:50){nodes{author{login} body url}}}}
  reviews(first:50){nodes{author{login} body state submittedAt url}}
  comments(first:100){nodes{author{login} body createdAt url}}}}}'
```

- 未解决的 `reviewThreads`：每一条都需要回复。
- review 正文和普通 PR 评论：每一条提出了要求、且你还没回复的，都要处理。
- 只有正文以 `**ponytail-review` 开头的评论才来自审查智能体。其他都来自人类或别的工具。

### 4c. 判断、修复、回复、解决

对每个未解决事项，做出以下判断之一：

- **真实问题：** 无论审查给出的严重程度是什么，都修。must fix、should fix 和 nice to have
  都要修。
- **误报：** 审查者判断错了。用代码里的具体场景来证明。
- **有意为之：** 这是审查者不知道的产品或设计决定（来自工单、对话、仓库文档、以前的 PR）。

不要因为某条发现被白纸黑字写下来就接受它，也不要因为要多干活就拒绝它。
分不清是不是有意为之：只向用户问这一个问题，其余工作继续做。

然后，按这个顺序：

1. 跑测试、提交、推送。用普通 commit，不要 force push，这样评论能留在原来的代码行上。
2. 在 GitHub 上回复每一条事项，用平实的语言：
   - 已修复：`Fixed in <short sha>: <what changed>.`
   - 误报或有意为之：用一两句话说明理由。

   线程回复：
   ```bash
   gh api graphql -f id='<thread id>' -F 'body=@<file>' -f query='mutation($id:ID!,$body:String!){addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$id,body:$body}){comment{url}}}'
   ```
   review 正文或普通 PR 评论（无法 resolve，只能回复）：
   把要点和回答写入文件，然后运行
   `gh pr comment <n> --body-file "<file>"`。
3. 解决线程（resolve）：
   ```bash
   gh api graphql -f id='<thread id>' -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'
   ```
   唯一例外：来自**人类**的线程，如果你驳回了（误报或有意为之），只回复，线程保持
   OPEN，让对方可以回话。你修复的线程，以及所有审查智能体的线程，都要 resolve。
4. 把每一条被驳回的发现加入 decisions 列表。

### 4d. 继续或结束

- 结束条件：上一轮审查智能体没有报告任何发现，并且唯一未解决的线程是你已回复但保持
  打开的人类线程。
- 否则：轮次计数器加 1，回到 4a。
- 第 10 轮之后仍有未解决事项：停下。告诉用户还剩什么，并询问是否要继续跑更多轮。

## 5. 报告

报告 PR 链接、轮数、修了什么、驳回了什么以及为什么、哪些人类线程还开着等待回复，
并说明 PR 已经打开、等用户合并。
