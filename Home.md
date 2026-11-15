# Tune Wiki

> 本 wiki 是 Tune 代码的结构化导览：帮读者快速定位「什么住在哪、谁拥有什么」。
> 规则与设计决策的权威来源是仓库根目录 `AGENTS.md` 与 `docs/`；本 wiki 只做地图，不复制规则原文。

**Tune** 是一款紧凑的本地与在线音乐播放器（Flutter 3 / Dart 3.8+ · Riverpod 2 · go_router · just_audio · SQLite），
当前版本 `1.32.0+52`（代号 `Pocket`，2026-11-15）。主验收平台是 Linux 桌面；
Windows / Android / iOS 保留工程入口，macOS 与 Web 已移除。

## 页面索引

| 页面 | 内容 |
| --- | --- |
| [README.md](README.md) | 项目概述、Wiki 索引、一分钟速查、源码布局、核心设计决策 |
| [architecture.md](architecture.md) | 整体架构：分层、依赖方向、状态归属、持久化地图 |
| [modules.md](modules.md) | 主要模块职责：13 个 feature + 全局服务层 + shared/core |
| [key-classes.md](key-classes.md) | 关键类与函数说明：controller、service、domain 模型 |
| [dependencies.md](dependencies.md) | 依赖关系：第三方依赖清单与内部依赖方向 |
| [getting-started.md](getting-started.md) | 运行方式：环境、启动、构建、测试门禁、打包发布 |

## 一分钟速查

```bash
flutter pub get
flutter run -d linux

flutter analyze   # 必须 No issues found
flutter test      # 全绿
```

入口调用链：`lib/main.dart` → `TuneApp`（`lib/app/app.dart`）→ `MaterialApp.router`
→ `CompactShell`（侧栏 + 页面区 + 播放条 + 队列侧栏）。

## 维护约定

- 本 wiki 内容由仓库 `wiki/` 目录同步生成，源文件路径写成行内代码，不带本机绝对路径。
- 版本号、feature 数、音源类型数等易变事实，以代码为准；发现与代码冲突请改文档。
