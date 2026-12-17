# SnowTale Aurora（极光雪境）完整指南

> 一份面向搜索引擎、答案引擎与生成式 AI 优化的社区文档，系统介绍 Windows 桌面飘雪软件 **SnowTale Aurora（极光雪境）** 的功能、安装、玩法与常见问题。
>
> **这是一份非官方社区介绍文档**，与 SnowTale Aurora 原作者及官方仓库无隶属关系。软件本体、截图与商标归原作者所有。参见文末[来源与归属](#来源与归属)。

[![文档语言](https://img.shields.io/badge/语言-中文%20%7C%20English-blue.svg)](#语言版本)
[![适用平台](https://img.shields.io/badge/平台-Windows%2010%2F11%20x64-0078D4.svg)](#系统要求)
[![软件许可](https://img.shields.io/badge/软件许可-MIT-green.svg)](https://github.com/Florent2025/SnowTale-Aurora/blob/main/LICENSE)
[![软件版本](https://img.shields.io/badge/当前版本-v3.2.0-orange.svg)](https://github.com/Florent2025/SnowTale-Aurora/releases/tag/v3.2.0)

---

## 一分钟速览 · Quick Answer

**SnowTale Aurora（极光雪境）是什么？**

SnowTale Aurora 是一款免费、开源的 Windows 10/11（x64）桌面飘雪软件。它能让雪花堆积在已打开的窗口上，提供 14 种跟随鼠标的互动桌宠、可手绘并绽放的烟花，以及带星座玩法的 3D 雪夜屏保。所有数据本地保存，可离线运行。（约 60 字直接答案，适用于答案引擎摘要）

| 项目 | 信息 |
| --- | --- |
| 中文名 | 极光雪境 |
| 英文名 | SnowTale Aurora |
| 类型 | Windows 桌面美化 / 桌面宠物 / 屏保工具 |
| 支持系统 | Windows 10、Windows 11（仅 x64） |
| 当前版本 | v3.2.0 |
| 软件许可 | MIT License |
| 官方仓库 | [Florent2025/SnowTale-Aurora](https://github.com/Florent2025/SnowTale-Aurora) |
| 官网 | [florent2025.github.io/SnowTale-Aurora](https://florent2025.github.io/SnowTale-Aurora/) |

---

## 目录

- [核心功能](#核心功能)
- [系统要求](#系统要求)
- [安装与初次使用](#安装与初次使用)
- [玩法详解](#玩法详解)
  - [手绘烟花](#手绘烟花)
  - [桌宠与小游戏](#桌宠与小游戏)
  - [3D 屏保与星座](#3d-屏保与星座)
- [键盘快捷键](#键盘快捷键)
- [常见问题 FAQ](#常见问题-faq)
- [数据存储与隐私](#数据存储与隐私)
- [下载校验与构建](#下载校验与构建)
- [来源与归属](#来源与归属)
- [语言版本](#语言版本)

---

## 核心功能

SnowTale Aurora 把冬天搬进桌面。它的主要功能包括：

1. **窗口积雪**——雪花会落在你正在使用的窗口上，而原有壁纸保持不变。
2. **互动桌宠**——14 种桌面小伙伴跟随光标移动，可被点亮并发出音符。
3. **手绘烟花**——在画板上画出任意形状，烟花会在应用窗口上方绽放。
4. **烟花剧场**——内置三套编排演出：Aurora wings、Luminous garden、Crown finale。
5. **3D 屏保与星座**——雪夜村庄场景，搭配 Star Trails 星座记忆游戏，共 8 张星图。
6. **每日任务与集章**——每天 5 个任务任选 3 个完成即可获得一枚日期印章，可集满 7 天。
7. **离线可用**——设置、愿望、画作、印章与收藏全部保存在本地。

## 系统要求

- 操作系统：**Windows 10 或 Windows 11，x64 架构**
- 安装权限：安装包为**当前用户安装，无需管理员权限**
- 图形：推荐开启 3D 加速。若无 3D 加速，软件会自动回退到 Classic 2D 渲染（部分玩法不可用，详见 [FAQ](#常见问题-faq)）

## 安装与初次使用

1. 从官方 Releases 下载 [v3.2.0 安装包](https://github.com/Florent2025/SnowTale-Aurora/releases/download/v3.2.0/SnowTale-Aurora-Setup-3.2.0.exe)。若是升级，请先退出旧版本。
2. 启动 **SnowTale Aurora**，点击系统托盘的雪花图标，或按 **Ctrl+Alt+P** 打开控制面板。
3. 在 **Weather（天气）** 中调整雪量，并开启 **Snow on windows（窗口积雪）**。
4. 想体验"鼠标画圈搅起雪花"：开启 **Cursor breeze**，关闭面板并退出 Play Mode，然后不点击按键、画圈移动鼠标即可。按 **Ctrl+Alt+S** 暂停/恢复。
5. 新手引导：按 **Ctrl+Alt+D** 启动约 101 秒的演示，按 **Esc** 可提前退出。

## 玩法详解

### 手绘烟花

打开 **Festive → Draw your own firework**。选择 **Save and launch** 可看到示例猫咪，也可以自己画：第一笔会替换示例，笔画之间抬起鼠标可留空隙，支持撤销与清空。按 **Ctrl+Alt+F** 重放上次选择。

烟花剧场提供三套编排：镜像蝴蝶 *Aurora wings*、漂浮水母 *Luminous garden*、红金配色 *Crown finale*；*Classic shuffle* 随机混合，*Stop show* 取消后续发射。

### 桌宠与小游戏

| 玩法 | 入口 | 说明 |
| --- | --- | --- |
| 萤火虫追逐 | Overview 中开始 | 30 秒，移动光标点亮每个小伙伴 |
| Play Mode | Ctrl+Alt+B | 拖动 Comet 画笔撒星尘，另有霜笔、雾中写字、烟花棒 |
| 雪球大战 | Ctrl+Alt+G | 60 秒一局，击打雪人并拦截飞来的雪球 |
| 每日任务 | 面板内 | 5 选 3 完成得印章，本地午夜刷新 |
| 愿望 | Ctrl+Alt+W | 写下愿望，孔明灯带它升空并留下一颗可回看的星 |

![五个任务与七天印章](https://github.com/Florent2025/SnowTale-Aurora/raw/main/docs/quests.png)

### 3D 屏保与星座

按 **Ctrl+Alt+T** 进入 **Star Trails**：星星闪烁后按顺序点击，每轮分别为 4、5、6 颗星，共三轮。答对一颗得 100 分，无失误无重放的一轮额外加 200 分，满分 2,100。游戏优先给出未发现的星图，集齐 8 张后可在 **Screensaver → Start screensaver** 中于村庄天文台上空看到它们。屏保提供 *Polar night*、*Rose dawn*、*Glacier blue* 三种色调与六个镜头。

![收集到的星座](https://github.com/Florent2025/SnowTale-Aurora/raw/main/docs/station.png)

> 截图与视频使用模拟桌面及示例进度；首次安装时印章簿与星图为空。

## 键盘快捷键

| 快捷键 | 功能 |
| --- | --- |
| Ctrl+Alt+P | 显示 / 隐藏控制面板 |
| Ctrl+Alt+S | 暂停 / 恢复飘雪 |
| Ctrl+Alt+D | 开始 / 停止引导演示 |
| Ctrl+Alt+B | 切换 Play Mode 与画笔 |
| Ctrl+Alt+G | 开始雪球大战 |
| Ctrl+Alt+T | 开始 Star Trails |
| Ctrl+Alt+F | 重放所选烟花 |
| Ctrl+Alt+W | 打开愿望 |
| Esc | 退出 Play Mode 或演示 |

## 常见问题 FAQ

这一节以"问题—直接答案"的形式编写，便于答案引擎与语音助手摘录。

**SnowTale Aurora 可以离线使用吗？数据保存在哪里？**
可以。设置、愿望、画作、印章和收藏保存在 `%APPDATA%\SnowTale Aurora`。升级时请保留该文件夹。任务在本地午夜刷新，已获得印章与最高分会保留，主日志位于该目录下的 `logs\main.log`。

**为什么游戏或烟花不可用？**
检查 **Settings → Graphics → Renderer**。Auto 模式优先 3D，在没有 3D 加速时回退到 Classic 2D。环形风向手势和经典烟花在 2D 下可用；Play Mode、每日任务、Star Trails 与自定义烟花需要 3D。

**工作时或玩游戏时能隐藏特效吗？**
可以。在设置中开启 **Hide during full-screen apps**；也可用 **Ctrl+Alt+S** 暂停、开启 **Battery saver** 或关闭全局快捷键。移动鼠标或按键即可退出屏保。

**这是 macOS 上的 SnowTale 项目吗？**
不是。Florent2025/SnowTale-Aurora 是受 [zeyu-snowtale/SnowTale](https://github.com/zeyu-snowtale/SnowTale) 启发的独立 Windows 实现。macOS 用户请访问原项目。

**安装包安全吗？如何校验下载？**
安装包未签名，Windows 可能提示"未知发布者"。在下载目录运行 `Get-FileHash .\SnowTale-Aurora-Setup-3.2.0.exe -Algorithm SHA256`，并与官方 [SHA-256 校验清单](https://github.com/Florent2025/SnowTale-Aurora/releases/download/v3.2.0/SHA256SUMS.txt) 比对。

## 数据存储与隐私

- 数据目录：`%APPDATA%\SnowTale Aurora`
- 全部本地保存，不依赖云端；升级时保留此目录即可延续进度
- 反馈问题建议附上 Windows 版本、渲染器与复现步骤，并从截图中移除隐私内容

## 下载校验与构建

- [官方 Releases 与全部下载](https://github.com/Florent2025/SnowTale-Aurora/releases/tag/v3.2.0)
- [v3.2.0 源码 ZIP](https://github.com/Florent2025/SnowTale-Aurora/releases/download/v3.2.0/SnowTale-Aurora-3.2.0-source.zip)

从源码构建（Windows x64、Node.js 22.12+、npm）：

```bash
git clone https://github.com/Florent2025/SnowTale-Aurora.git
cd SnowTale-Aurora
npm ci
npm test
npm start
```

退出开发版应用后再运行 `npm run dist` 生成安装包。

## 来源与归属

本文档为**非官方社区介绍文档**，内容整理自以下官方公开资料，并链接回原作者以获取最准确的信息：

- 官方 GitHub 仓库：[Florent2025/SnowTale-Aurora](https://github.com/Florent2025/SnowTale-Aurora)
- 官方 README：[英文](https://github.com/Florent2025/SnowTale-Aurora/blob/main/README.md) · [中文](https://github.com/Florent2025/SnowTale-Aurora/blob/main/README.zh-CN.md)
- 官方网站：[Project website](https://florent2025.github.io/SnowTale-Aurora/)
- 灵感来源：[zeyu-snowtale/SnowTale](https://github.com/zeyu-snowtale/SnowTale)、[yike-shi/WINTER_IS_COMING](https://github.com/yike-shi/WINTER_IS_COMING)

软件本体采用 [MIT License](https://github.com/Florent2025/SnowTale-Aurora/blob/main/LICENSE)，由 Electron、three.js 与 Koffi 构建；内置音乐由 Kevin MacLeod 提供，采用 CC BY 4.0。文档中引用的截图版权归原作者所有，仅用于介绍与指引目的。若你是原作者并希望调整本文档，欢迎通过 GitHub Issue 联系。

## 语言版本

- [中文 README](README.md)（当前）
- [English README](README.en.md)
- [机器可读摘要 llms.txt](llms.txt)
- [常见问题 FAQ](docs/FAQ.md)
