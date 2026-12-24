---
title: "Expo 模板入门指南：从 0 到可运行"
date: 2026-01-16
draft: false
series: ["frontend"]
categories: ["React Native"]
tags: ["Expo","React Native","Expo Router","NativeWind"]
description: "用 Expo Router 和 NativeWind 模板启动 React Native 项目，从一个可点击的页面验证路由、样式和热更新。"
---

拿到一个 React Native 模板，我习惯先做两件小事。改掉首页的一行字，再加一个能点进去的页面。前者能验证开发服务器和热更新，后者能顺手把路由、样式和交互都走一遍。

[这个 Expo 模板](https://github.com/liusheng22/expo-template) 已经配好 Expo Router、NativeWind、ESLint 和 Prettier，还放了一组可以单独打开的组件示例。下面从空目录开始。

## 创建项目

先准备好 Node.js 和 npm，在你打算存放项目的上级目录里执行。

```sh
npx create-expo-app MyApp --template liusheng22/expo-template
cd MyApp
npm install
npm run start
```

最后一条启动开发服务器，保持终端开着。若创建工具不识别仓库简写，可以直接从上述仓库下载源码，进入包含 `package.json` 的目录，再执行最后两条命令。

## 选一台设备打开

第一次试跑可以先按 `w` 在浏览器打开 Web 端。用真机时，让手机和电脑在同一局域网，使用与项目 SDK 兼容的 Expo Go 扫码。

- macOS 上装好 Xcode 和模拟器后，按 `i` 启动 iOS 模拟器。
- 已配置 Android SDK 并启动模拟器时，按 `a` 打开 Android。
- 如果依赖需要 Expo Go 未包含的原生模块，就要准备对应的开发构建。

看到页面后，改一处已有的标题并保存。屏幕上的文字能跟着变，再继续下面的步骤。

## 用一个页面串起路由和样式

Expo Router 根据 `app/` 下的文件组织路由。新建 `app/hello.tsx`，写一个能计数的按钮。

```tsx
import { useState } from 'react'
import { Pressable, Text, View } from 'react-native'

export default function Hello() {
  const [count, setCount] = useState(0)

  return (
    <View className="flex-1 items-center justify-center bg-white">
      <Pressable
        accessibilityRole="button"
        className="rounded-lg bg-black px-5 py-3"
        onPress={() => setCount(value => value + 1)}
      >
        <Text className="text-white">已点击 {count} 次</Text>
      </Pressable>
    </View>
  )
}
```

在当前首页文件的顶部引入 `Link`，把链接放进已有的页面容器。

```tsx
import { Link } from 'expo-router'

// 放进首页组件返回的 JSX 中
<Link href="/hello">打开计数示例</Link>
```

点进去，能看到居中的黑色按钮，连续点两次显示“已点击 2 次”，再返回首页。这样就分别验证了文件路由、NativeWind 和 React 状态更新。

## 接下来从哪里改

`app/(tabs)/demo/` 把 Pressable、TextInput、SectionList、ScrollView 和弹窗等示例拆成了独立页面。比如要做一个分组列表，先看 SectionList 的空态和刷新交互，再把需要的部分搬到业务页。

可以复用的组件放在 `components/`，存储等通用逻辑放在 `lib/`，主题和常量看 `constants/`。移除示例时同步检查入口链接和布局注册。准备发布前，再到 `app.json` 核对应用名、iOS bundle identifier 和 Android 包名。

真机连不上时，先看终端有没有收到请求。没有请求先查网络隔离和防火墙；有请求但报模块缺失，就回到项目目录检查依赖安装和 SDK 兼容性。
