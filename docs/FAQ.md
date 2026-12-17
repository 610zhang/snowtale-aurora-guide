# SnowTale Aurora — FAQ（问答知识库）

> 本文件以标准化"问题 / 答案"结构组织，便于搜索引擎、答案引擎（语音助手、精选摘要）与生成式 AI 检索和引用。内容整理自 [官方仓库](https://github.com/Florent2025/SnowTale-Aurora)，为**非官方**社区文档。

## 基础信息

### SnowTale Aurora 是什么？

SnowTale Aurora（极光雪境）是一款免费、开源的 Windows 10/11（x64）桌面飘雪软件。它能让雪花堆积在打开的窗口上，提供 14 种跟随鼠标的互动桌宠、可手绘并绽放的烟花，以及带星座玩法的 3D 雪夜屏保，数据全部本地保存。

### 它支持哪些操作系统？

仅支持 Windows 10 与 Windows 11 的 x64（64 位）版本。安装包为当前用户安装，无需管理员权限。

### 它是免费的吗？

是的。软件免费且开源，代码采用 MIT License。安装包未签名，下载后建议用 SHA-256 校验。

## 安装与使用

### 如何安装？

从官方 Releases 下载 v3.2.0 安装包并运行；若为升级，请先退出旧版本。安装后启动程序，点击托盘雪花或按 Ctrl+Alt+P 打开控制面板。

### 如何让雪花堆积在窗口上？

在控制面板的 Weather（天气）中调高雪量，并开启 Snow on windows（窗口积雪）。原有壁纸不会被替换。

### 如何用鼠标搅起雪花？

开启 Cursor breeze（光标微风），关闭控制面板并退出 Play Mode，然后不按键、画圈移动鼠标。按 Ctrl+Alt+S 可暂停或恢复。

### 有新手引导吗？

有。按 Ctrl+Alt+D 启动约 101 秒的引导演示，按 Esc 可提前退出。

## 功能与玩法

### 怎样画自己的烟花？

打开 Festive → Draw your own firework，选择 Save and launch 查看示例，或直接作画（第一笔会替换示例）。笔画间抬起鼠标可留空隙，支持撤销与清空。按 Ctrl+Alt+F 重放上次选择。

### 烟花剧场有哪些演出？

三套编排：Aurora wings（镜像蝴蝶）、Luminous garden（漂浮水母）、Crown finale（红金配色），另有 Classic shuffle（随机混合）与 Stop show（停止后续发射）。

### Star Trails 怎么计分？

星星闪烁后按顺序点击，三轮分别为 4、5、6 颗星。答对一颗得 100 分，无失误且无重放的轮次额外加 200 分，满分 2,100 分。集齐 8 张星图后可在屏保中查看。

### 每日任务与印章规则是什么？

每天有 5 个任务，完成任意 3 个即可获得一枚日期印章。印章在本地午夜刷新，可连续收集 7 天，已获得印章会保留。

## 故障与隐私

### 为什么游戏或烟花不可用？

检查 Settings → Graphics → Renderer。Auto 模式在没有 3D 加速时会回退到 Classic 2D；环形风向手势与经典烟花在 2D 下可用，但 Play Mode、每日任务、Star Trails 和自定义烟花需要 3D。

### 数据保存在哪里？会上传吗？

不会上传。设置、愿望、画作、印章和收藏全部保存在 `%APPDATA%\SnowTale Aurora`，可离线使用。升级时保留该目录即可延续进度。主日志为目录内的 `logs\main.log`。

### 工作时如何隐藏特效？

在设置中开启 Hide during full-screen apps，或用 Ctrl+Alt+S 暂停、开启 Battery saver、关闭全局快捷键。移动鼠标或按键即可退出屏保。

## 构建

### 如何从源码构建？

需要 Windows x64、Node.js 22.12+ 与 npm：

```bash
git clone https://github.com/Florent2025/SnowTale-Aurora.git
cd SnowTale-Aurora
npm ci
npm test
npm start
```

退出开发版应用后再运行 npm run dist 生成安装包。

---

**来源与归属**：本文档为非官方社区整理，内容源自 [Florent2025/SnowTale-Aurora](https://github.com/Florent2025/SnowTale-Aurora)。软件许可 MIT，内置音乐由 Kevin MacLeod 提供（CC BY 4.0）。截图版权归原作者所有，仅用于介绍目的。
