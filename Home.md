# Tune Code Wiki

> 本 wiki 是代码的结构化导览：帮读者快速定位「什么住在哪、谁拥有什么」。
> 规则与设计决策的权威来源是仓库根目录的 `AGENTS.md` 与 `docs/`；本 wiki 只做地图。

**Tune** 是一款紧凑的本地与在线音乐播放器，使用 Flutter 开发，当前版本 `1.32.0+52`
（代号 `Pocket`，2026-11-15）。主验收平台为 Linux 桌面；Windows / Android / iOS 保留
工程入口，macOS 与 Web 已移除。

## 页面索引

| 页面 | 内容 |
| --- | --- |
| [README.md](README.md) | 项目概述、Wiki 索引、一分钟速查、源码布局与核心设计决策 |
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

- 分层：`presentation → application → domain / data`；状态只有一个 controller 持有。
- 库不入内存：`LibraryState.songs` 始终是 SQLite 读出的 1000 行窗口。
- 音源 = 类型（适配器代码）+ 实例（读者的一条配置）；30 个注册类型 / 30 个适配器文件。
- 自动更新读仓库根静态清单 `version.json`，后台约 1 h 一次，失败退避 30min→1h→2h 封顶。

## 维护约定

- 本 wiki 与仓库根目录 `wiki/` 同步；改动先落在根 `wiki/`，再生成远端副本。
- 远端 wiki 上不使用本地绝对路径链接，相关源码位置用行内代码标注。
- 跨页链接保持 `xxx.md` 相对形式；设计决策不在这里复制，去 `AGENTS.md` 与 `docs/`。
