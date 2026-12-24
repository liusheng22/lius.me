---
title: "wxkit：我用 Rust 做了一个给 AI Agent 使用的微信工具箱"
date: 2026-12-19
draft: false
series: ["wxkit"]
series_weight: 1
categories: ["微信"]
tags: ["wxkit","Rust","MCP","AI Agent"]
description: "从找回一条交付确认到盘点微信占用，聊聊 wxkit 的 Rust CLI、39 个 MCP 工具和配套 Skill 各自做什么。"
---

我想找一份群里发过的文件。只记得当时在谈交付，文件改了好几版，最后确认的那版可能还发在另一个群里。

搜“交付”能找到几十条消息。我真正需要的是把几个群里的时间线放在一起，看看哪条是转发，哪条改了日期，那份文件在电脑上还在不在。

这就是我写 [wxkit](https://github.com/liusheng22/wxkit) 的出发点。它是个用 Rust 写的开源工具，面向 macOS、Windows 和 Linux 上的桌面微信 4.x。下面以 [v0.10.1](https://github.com/liusheng22/wxkit/releases/tag/v0.10.1) 为例。

![Codex 调用 wxkit 查找群聊里的讨论并整理反馈](/images/projects/wxkit-mcp-demo.gif)

## 一条问题怎么拆给工具

我把这件事分成三层。**CLI** 负责给出可以重复检查的结果，**MCP** 把这些能力交给 Agent，**Skill** 记录我希望它按什么顺序查、查到哪一步才能下结论。

以开头的问题为例，先搜关键词，再围绕命中消息取上下文，最后按消息编号找附件。群里说了“就用这个”，还得知道“这个”指向哪条消息。只给模型一屏搜索摘要，它很容易把最后一次转发当成最后一次确认。

v0.10.1 提供 **39 个 MCP 工具**。大多数时候，解决一个问题只需要其中几个。

| 想弄清的事 | 用到的工具 | 还得核对什么 |
| --- | --- | --- |
| 交付日期改过几次 | `messages_search`、`messages_context` | 更正、撤销和转发来源 |
| 哪些事等我回复 | `unread`、`relations_awaiting` | 后续是否已经解决 |
| 哪个群占用最多 | `storage_chats`、`storage_files` | 共享文件和未知归属 |
| 做一份年报 | `stats_report` | 时区、统计范围和缺失分片 |

## 第一次运行，先不碰聊天正文

在 macOS 上用 Homebrew 安装，其他平台可以从[项目首页](https://github.com/liusheng22/wxkit#安装与-agent-接入)选对应版本。做查询前，请先看[数据安全与兼容性说明](/posts/wxkit-security-privacy-faq/)。

```sh
brew tap liusheng22/wxkit
brew install wxkit
wxkit --version
wxkit accounts --json
```

只有一个账号时用 `wxkit status --json` 检查本地数据库。多个账号时先选定一个，再给后续命令加上 `--wxid 账号目录名`。账号目录名不一定等于微信界面上看到的个人号。

状态检查只能回答库文件是否存在、当前凭据能否通过首页校验。要判断数据是否齐全，还得看查询实际覆盖哪些分片。如果只是想知道微信占了多少空间，可以直接做媒体盘点。

```sh
wxkit storage summary --media-only
```

## 从一堆文件到一个会话

桌面微信把会话、联系人、消息和资源索引分开存放。文字消息可能分散在多个库中，视频通常按月份落盘，语音又存在数据库里。光靠目录大小，很难知道一个群占了多少空间。

我把读取逻辑放在本地快照上。查消息时同时考虑数据库和 WAL 里已提交的更新，盘点媒体时把磁盘文件与资源索引对照。找不到对应关系的文件单列，不硬塞给某个会话。

这也解释了为什么查询和清理要分开。MCP 只提供清理预览。实际移动文件需要在命令行确认，文件先进入隔离区，保留批次清单以便还原。同卷移动后，磁盘剩余空间通常不会增加。

## 哪些数据可能离开电脑

微信原始记录在本机读取。缓存、搜索索引和导出文件可能有明文，Agent 客户端还有可能把工具结果发给模型服务。需要严格离线时，我会先用 CLI 缩小范围，并检查模型和客户端的网络设置。

想把它接到助手上，可以从 [Claude / Codex 的 MCP 配置](/posts/wxkit-agent-wechat-mcp/) 开始。如果更关心本地文件怎么组织，直接读[五项架构取舍](/posts/wxkit-reverse-engineering-local-db/)。
