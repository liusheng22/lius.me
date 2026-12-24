---
title: "微信年度报告：用 AI 生成自己的年度聊天回顾"
date: 2026-12-21
draft: false
series: ["wxkit"]
series_weight: 6
categories: ["微信"]
tags: ["wxkit","年度报告","Agent Skills"]
description: "从一份本地统计生成离线年报，选模板、核对活跃天数和收发总数，再决定哪些画面适合分享。"
---

一年发了多少条消息，很难靠印象猜准。比起总数，我更想知道一年里哪几天特别安静，周末和工作日的聊天节奏又差多少。

这份回顾由 [wxkit](https://github.com/liusheng22/wxkit) 和配套 Skill 生成，属于个人统计，与微信官方无关。**文中两张图都来自合成数据样例**，不含真实聊天内容。

![时光来信模板封面，合成样例共 50,490 条消息](/images/posts/wxkit-annual-report/dreamy-story-page-0-1440.jpg)

## 从一句请求开始

先按[接入说明](/posts/wxkit-agent-wechat-mcp/)确认账号和本机可读范围。需要生成网页时，安装[配套 Skill](https://github.com/liusheng22/skills/tree/main/skills/wxkit)。它负责排版，命令行负责统计。

```sh
npx skills add liusheng22/skills --skill wxkit -g
```

我会把范围和限制写在同一段里。

> 用 wxkit 做一份 2026 年的微信年度报告，按东八区统计，选“时光来信”模板，保存为离线 HTML。先只做统计，不读正文、不做词云。表情只用本机已有图片，不联网补图。告诉我文件位置、覆盖日期、漏读的库和核对结果。

如果模型服务在云端，先确认客户端会发出哪些结果。需要数据全程留在本机时，选本地模型和离线环境。能断网打开网页，只说明成品可以离线阅读。

## 核对数字，再看排版

命令行可以单独拿到统计结果。

```sh
wxkit report --year 2026 --tz +08:00 --json
```

我通常检查三件事。

1. 收到、发出、发送者未知，这三部分合起来能否对上消息总数。
2. 每日、每月汇总能否互相核对。跨年夜的消息尤其容易受时区影响。
3. 只统计了电脑上能读到的记录。年中换过电脑、库不完整或年份还没结束，都应把实际截止日期写清楚。

![合成样例的活跃日统计，全年 361 天有消息，连续活跃最长 199 天](/images/posts/wxkit-annual-report/dreamy-story-page-3-1440.jpg)

同一份样例里，50,490 条消息除以 361 个活跃日，日均约 139.9 条。换成全年的 365 天，日均约 138.3 条。两个数都对，区别在于有没有把安静的四天算进去。

## 选模板，还是只看一段聊天

[九套在线样例](https://github.com/liusheng22/wxkit/blob/main/docs/guides/annual-report-examples.md)用同一组虚构内容展示不同排版。想翻相册，可以看[年度画册](https://s.lius.me/wxkit/annual/2026/editorial-gallery-sample.html)。想逐项对照统计，可以看[极客遥测](https://s.lius.me/wxkit/annual/2026/telemetry-dark-sample.html)。本文用的是[时光来信](https://s.lius.me/wxkit/annual/2026/dreamy-story-sample.html)。

只看一次旅行或一个群，给 `report` 加上 `--chat`，用 `--since`、`--until` 限定区间，去掉 `--year`。自定义区间和单会话可选 `telemetry-dark`。有重名先确认会话。

## 分享前关掉网页，单独看一遍要发的图

词云需要额外抽样正文，要求生成时要保留抽样范围和实际条数。默认补齐常发表情可能访问微信图床，要求只用本机图片时，缺图的位置可以只保留次数。

网页上的隐私开关只改变显示。**原 HTML 仍然嵌有数据和图片**。我会另外导出一张海报，放大检查昵称、群名、头像、表情和词云，只分享检查过的那一张。
