---
title: "让 Gemini Neon 指挥 GPT-6.3 Astra 干活：我做了个 Antigravity 原生插件"
date: 2026-12-14
draft: false
tags: ["Antigravity", "Gemini Neon", "GPT-6.3 Astra", "Codex", "MCP", "AI Agent"]
categories: ["AI", "工具"]
description: "Gemini Neon 规划强、GPT-6.3 Astra 写代码稳。AGY Codex 让 Antigravity 提需求和验收，把实施和只读审查交给本机 Codex：任务有编号，能等一批、能取消、重启找回，改动有清单。模型随便换。"
---

规划交给 Antigravity 里的 Gemini Neon，写代码交给 Codex 里的 GPT-6.3 Astra。理由不难理解——Neon 拆需求、审美在线、查资料顺手；Astra 干长任务和代码活更稳，但视觉和审美不是它的强项，有时候还过于保守、防御性太强。于是“让 Neon 指挥 Astra”几乎成了默认答案。

让我真正开始动手的，是 Antigravity 的 Orchestrator。

它是模型选择器里的一个双模型模式：规划和审查交给一个更强的模型（比如 Gemini 4 Neon、Gemini 4 Carbon），搜索、改文件、构建和测试交给一个更快的执行模型（默认 Gemini 4 Hydrogen，也可以换成 Neon 或 Claude Sonnet 5.5）。在 CLI 里用 `/model` 选 Orchestrator，v1.5.14 之后还能按 Tab 分别指定 Planner 和 Executor。

看到这个设计的时候我冒出一个念头：既然 Antigravity 内部已经能把“规划”和“执行”拆成两个模型，为什么不把执行这一端换成 Codex？让 Neon 继续想清楚和验收，让 Astra 去写代码、跑测试、做审查——只是它们本来不在一个工具里，中间需要一座桥。

真在项目里这么干，你会发现分工是分了，人却成了搬运工。需求要从 agy 复制到 codex，相关文件得重新指一遍；提交之后盯着终端猜它跑到哪了，中途想停又怕停在一半；最后还得自己 diff 一遍，才知道它究竟动了哪些文件。

AGY Codex 就是冲着这段搬运来的。它不是一个新模型，也不是要把谁换掉——你继续在 Antigravity 里提需求、看结果、做验收，实施和只读审查交给本机 Codex。

![在 Antigravity 里两个 Codex 任务并行跑完测试](https://raw.githubusercontent.com/liusheng22/agy-codex/main/assets/agy-codex-demo.gif)

## 用起来是什么感觉

**你说一次，Codex 那边就有个任务。** 任务带编号，能查状态、等结果。几个互不相关的活可以一起等；不想要了直接取消，不用去终端里找进程。

**断了也不怕。** 结果和 Codex 会话 ID 落在本地记录里。MCP 服务重启之后，用 `list_codex_jobs` 和 `get_codex_result` 接着查就行。

**改了什么不用猜。** 任务结束会列出实际改动的文件。apply 任务可以跑在独立的 Git worktree 里，当前工作区不会被弄脏；写到声明范围之外会明确报出来。

**审查就是审查。** 让 Codex 看改动时，底层走 `codex exec review`，diff 由 git 算好，它只负责挑问题，不会顺手改你的代码。

**模型是参数，不是绑定。** 今天 Neon 指挥的是 GPT-6.3 Astra；明天想换别的，改 Codex 配置就行。AGY Codex 只是把 `model` 传给 `codex exec`，不传就读取你本机的配置。

**进度在状态栏里。** agy 1.5.30 的状态栏会显示当前 Codex 任务，不用再切窗口盯终端。

## 怎么用

```bash
agy plugin install https://github.com/liusheng22/agy-codex
agy plugin list
```

然后照常对 Antigravity 说话：

> 把这个 bug 修了，补上测试，跑完告诉我结果。

Antigravity 通过 MCP 把任务交给本机 Codex，返回一个任务 ID。你可以接着聊别的，过会儿再问结果。

不用插件也行，任何 MCP 客户端都能接：

```bash
pip install agy-codex
# 或免安装
uvx agy-codex-mcp
```

想审查改动，直接指定模式：

```
start_codex(
  workdir = "/你的项目",
  mode = "review",
  review_base = "main"
)
```

`review_base` 换成 `review_commit` 就是审某个提交；两个都不传，审的是未提交的改动。

## 你可能关心的问题

> Q：Gemini Neon 指挥 GPT-6.3 Astra 是什么意思？

就是让擅长规划和验收的 Gemini Neon 留在 Antigravity，把实施和审查交给 Codex 里的 GPT-6.3 Astra。AGY Codex 是这两头之间的桥。

> Q：这跟 Antigravity 自带的 Orchestrator 是什么关系？

Orchestrator 是在一个对话里让两个模型分工：规划模型看代码、定方案、做审查，执行模型改文件、跑构建和测试。AGY Codex 把“执行”这一端换成了本机的 Codex CLI，任务跨工具派发，带编号、能取消、重启后还能找回。

> Q：怎么在 Antigravity 里用 GPT-6.3 Astra 写代码？

装好插件就行。`model` 只是传给 `codex exec` 的参数，不传就读取本机 Codex 的配置。我这边配的是 `gpt-6.3-astra`，所以现在跑的就是它。换模型只改 Codex 配置，不用动插件。

> Q：必须订阅 ChatGPT 吗？自定义 API 端点能用吗？

可以。AGY Codex 不读取也不改写 Codex 的凭据，只是启动 `codex`，沿用你已有的服务商、模型和 key。

> Q：任务中断了，结果还能找回吗？

能。每个任务都有本地 JSONL 记录，MCP 服务重启后照样能查回结果和保存的 `session_id`。

> Q：Codex 审查会不会改我的代码？

不会。`mode: review` 用只读 sandbox，底层是 `codex exec review`，只输出发现的问题。

> Q：需要联网服务或额外账号吗？

不需要。MCP 服务在本机以 stdio 方式运行，不上传 prompt，也不做 API 中转；Codex 沿用你已有的登录态和 key。

项目地址：<https://github.com/liusheng22/agy-codex>。用着不顺手的地方，直接提 Issue。
