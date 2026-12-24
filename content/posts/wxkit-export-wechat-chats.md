---
title: "如何在本机导出微信聊天记录"
date: 2026-12-10
draft: false
series: ["wxkit"]
series_weight: 3
categories: ["微信"]
tags: ["wxkit","数据导出","JSONL"]
description: "按会话和时间导出 Markdown、HTML 或 JSONL，读懂导出回执，分清漏读消息、正文解码失败与附件缺失。"
---

我会把一次导出分成两个验收步骤。先看文件能不能打开，再看最后一条消息的日期、几条关键引用和随附的图片。前一步很快，后一步才决定这份文件能不能当存档。

## 选账号，再选会话

从 [wxkit 项目页](https://github.com/liusheng22/wxkit) 安装命令行工具，在微信数据目录之外建一个本地工作目录。避开会自动同步到网盘的位置。

```sh
wxkit accounts --json
wxkit status --json
wxkit sessions list --json --limit 20
```

上面后两条按单账号写。多账号时，从 `status` 起每条命令都加上 `--wxid 账号目录名`。会话列表只取了前 20 项，找不到目标时先核实是否需要继续翻页。

已有可用凭据时，离线查询和导出不需要与微信进程交互。若状态不完整，请先查看[版本和风险说明](/posts/wxkit-security-privacy-faq/)。手机上独有的消息无法靠桌面端导出补齐。

## 先试一小段

把下面的“会话ID”换成列表里的标识。先看起始日期和参与者，确认没有选中同名群。

```sh
wxkit messages list --chat '会话ID' --since 2026-12-01 --json
wxkit messages export --chat '会话ID' --since 2026-12-01 \
  --format md --out ./chat.md --no-overwrite --json
```

整理成笔记时我选 Markdown，留给家人翻阅时选 HTML。需要按条做统计或定期续写时选 JSONL。`--no-overwrite` 会拒绝覆盖已有目标，`--json` 输出的是这次操作的回执，聊天内容在 `--out` 指定的文件里。

## 把照片和语音一起带走

```sh
wxkit messages export --chat '会话ID' --since 2026-12-01 \
  --format html --with-media --out ./chat.html --no-overwrite --json
```

HTML、Markdown 和 JSONL 支持 `--with-media`。把导出文件和配套媒体一起移动，断网后再验证图片和音频能否打开。普通文档另用 `messages attachments` 查找，遇到同名候选先核对大小和路径。撤回通知只能说明发生过撤回，无法由此恢复原文。

## 回执里有四个容易混淆的字段

| 字段 | 怎么判断 |
| --- | --- |
| `messages_complete` | 为真表示这次没有因上限截断，也没有跳过消息库 |
| `decode_error_total` | 无法正常读取正文的条数，缺失或为 null 时情况未知 |
| `media_missing` | 这次没有找到的媒体数 |
| `degraded_media_count` | 只能保留缩略图的图片数 |

所以，即使 `messages_complete` 为真，也可能有两张照片只有缩略图。把这两个结果分开写进归档说明，半年后再看就知道当时缺了什么。

## 以后还要继续追加呢

HTML 适合一次性导出。长期归档可以用增量 JSONL，保留检查点和原文件，避免手动编辑后续写。先用 `wxkit messages export --help` 核实当前版本是否支持 `--resume` 和 `--retry-media`。

重试旧记录时看 `media_recovered` 和 `media_still_missing`，新增记录的缺失数另计。具体参数见[增量续传与媒体重试](https://github.com/liusheng22/wxkit/blob/main/docs/reference/commands.md#增量续传与媒体重试)。
