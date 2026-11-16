# Tune Wiki

> 状态：索引 · 适用版本 1.35.3 · 最后核对 2026-11-16

> 本 wiki 是 **代码的结构化导览**：帮你快速定位「什么住在哪、谁拥有什么」。
> 规则与设计决策的权威来源是仓库根的 `AGENTS.md` 与 `docs/`；wiki 只做地图，不复制规则原文。

**Tune** 是一款紧凑的本地与在线音乐播放器（Flutter），当前 `1.35.3+63`（`Pocket`，2026-11-16），主验收平台为 Linux 桌面。

## 页面索引

每页首行都声明自己的**状态**（`入口` / `规范` / 索引页式约定）与最后核对日期；长页带目录。

| 页面 | 内容 |
| --- | --- |
| [README.md](https://github.com/pengtang1024/tune/blob/develop/README.md) | 项目概述、一分钟速查、源码布局、核心设计决策 |
| [architecture.md](https://github.com/pengtang1024/tune/blob/develop/architecture.md) | 分层与依赖方向、启动与播放链路、状态归属、持久化地图 |
| [modules.md](https://github.com/pengtang1024/tune/blob/develop/modules.md) | 13 个 feature + 全局服务层 + shared/core 的职责 |
| [key-classes.md](https://github.com/pengtang1024/tune/blob/develop/key-classes.md) | 关键类与函数：controller、service、domain 模型 |
| [dependencies.md](https://github.com/pengtang1024/tune/blob/develop/dependencies.md) | 第三方依赖清单与内部依赖方向 |
| [getting-started.md](https://github.com/pengtang1024/tune/blob/develop/getting-started.md) | 环境、启动、构建、门禁、打包发布 |

## 一分钟速查

```bash
flutter pub get
flutter run -d linux
./tool/check.sh --l10n --tools --docs   # 提交前门禁：gen-l10n + analyze + 用例 + 截图探针 + 文档结构
```

## 参与贡献与治理

规则只维护一份，都在主仓（不是这个 wiki 仓）：

| 要做的事 | 去哪 |
| --- | --- |
| 开发环境、分支模型、门禁、提 PR | [CONTRIBUTING.md](https://github.com/pengtang1024/tune/blob/develop/CONTRIBUTING.md) |
| 谁负责、怎么决策、怎么发布 | [GOVERNANCE.md](https://github.com/pengtang1024/tune/blob/develop/GOVERNANCE.md) |
| 报安全漏洞（请走私密渠道，不要开 issue） | [SECURITY.md](https://github.com/pengtang1024/tune/blob/develop/SECURITY.md) |
| 提问、求助、提需求 | [SUPPORT.md](https://github.com/pengtang1024/tune/blob/develop/SUPPORT.md) |
| 参与前必须遵守的行为准则 | [CODE_OF_CONDUCT.md](https://github.com/pengtang1024/tune/blob/develop/CODE_OF_CONDUCT.md) |
| 想知道某份设计文档算不算规范、该不该读 | [docs/README.md](https://github.com/pengtang1024/tune/blob/develop/docs/README.md) |
| 写文档：结构、状态行、目录与密度 | [docs/document-style.md](https://github.com/pengtang1024/tune/blob/develop/docs/document-style.md) |
| 用不了、要排障（现象 → 原因 → 怎么确认 → 怎么处理） | [docs/troubleshooting.md](https://github.com/pengtang1024/tune/blob/develop/docs/troubleshooting.md) |
| 自动化门禁 | [.github/workflows/ci.yml](https://github.com/pengtang1024/tune/blob/develop/.github/workflows/ci.yml) |

## 维护约定

- 本 wiki 是地图，**不是规则源**；规则冲突时以仓库 `AGENTS.md` 与 `docs/` 为准。
- 改动代码结构、模块职责或依赖后，同步更新对应页面（`docs/` 有变化时优先改 `docs/`）。
- 页面文件与主仓 `wiki/` 目录保持同名同内容；这个 wiki 仓是从那里生成的副本。
- 页面用简体中文写，命令与路径保留原文；每页保留首行状态、长页目录与末尾「相关文档」。
- 改完 wiki 后跑 `./tool/check.sh --docs`，它按 `docs/document-style.md` 校验结构与链接。
