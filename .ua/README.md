# ThinkRail 中文知识图谱

本图谱由 [Understand-Anything 2.9.8](https://github.com/Egonex-AI/Understand-Anything/tree/b232f356446295e4eaa05b9b285e08ce5cd5e8a0) 的 `/understand` 技能生成。分析基线是 `study-notes` 的合并提交 [fc38af29](https://github.com/AManHasNoName12138/thinkrail/commit/fc38af294dc5ee48616711bd67c939a11e9208fc)，包含 [JetBrains/thinkrail 的 bacf9370](https://github.com/JetBrains/thinkrail/commit/bacf9370397711e22e2f277ba81d2a932db90d58)。图谱数据的提交在基线之后。

## 从哪里开始读

ThinkRail 在宿主进程内运行 pi。pi 管理模型、技能、压缩、费用和会话状态，宿主把这些状态通过类型化协议提供给 Web 客户端。下面的箭头表示模块的依赖或组合关系。

```mermaid
flowchart TD
    CLI[apps/cli 命令行启动器] --> Host[packages/server Bun 宿主]
    Desktop[apps/desktop 原生启动器] --> Host
    Host --> Pi[pi 进程内会话]
    Host --> Wire[packages/contracts 类型化协议]
    Web[apps/web React 客户端] --> Wire
    Web --> Presentation[ui / resource-renderers / locales]
    Host --> Spec[spec-graph 规范工具]
    Host --> AgentTools[pi 扩展与委派能力]
    Host --> ServerExtensions[ThinkRail 扩展 server 端]
    Web --> WebExtensions[ThinkRail 扩展 web 端]
    Website[apps/website 公共网站] --> Analytics[website-analytics]
```

如果想从这次同步的功能入手，可以沿两条路径读源码。

- **JetBrains AI 登录与额度**。从 [集成规范](../central-integration.md) 看完整生命周期，再看 [命令行适配器](../packages/shared/src/jbcentral.ts) 如何识别 Air CLI、[宿主](../packages/server/src/auth/jbcentral.ts) 如何发布状态，以及 [设置卡片](../apps/web/src/panels/JetBrainsAiCard.tsx) 如何展示结果。命令行程序改名为 `air`，协议和代码仍沿用 `jbcentral`。
- **资源卡片的折叠行为**。从 [资源规范](../apps/web/src/chat/resources/SPEC.md) 进入 [SectionHeader.tsx](../apps/web/src/chat/resources/SectionHeader.tsx)，对照 [ResourcesRoster.tsx](../apps/web/src/chat/resources/ResourcesRoster.tsx) 和 [测试](../apps/web/src/chat/resources/resources.test.tsx)，观察默认展开条件改变时如何清理旧选择。

在已安装 Understand-Anything 的环境中检出 `study-notes`，从仓库根目录运行以下命令打开图谱。

```text
/understand-dashboard .
```

Dashboard 读取 [knowledge-graph.json](knowledge-graph.json) 和 [code-lessons.json](code-lessons.json)。可按架构层搜索文件、沿关系跳转，或在导览中按实际源码行号阅读讲解。需要重新分析时，在仓库根目录运行 `/understand . --full --language zh`。

## 阅读导览

| 步骤 | 主题 | 源码与规范 |
| ---: | --- | --- |
| 1 | 认识 ThinkRail | [README.md](../README.md) |
| 2 | 两种启动入口 | [bootstrap.ts](../apps/cli/src/bootstrap.ts)、[src/index.ts](../apps/desktop/src/index.ts) |
| 3 | 启动本地宿主 | [boot.ts](../packages/server/src/host/boot.ts)、[server.ts](../packages/server/src/host/server.ts) |
| 4 | 追踪一次请求 | [wsProtocol.ts](../packages/contracts/src/wsProtocol.ts)、[handlers.ts](../packages/server/src/host/handlers.ts) |
| 5 | 进入 pi 会话 | [agentSessionManager.ts](../packages/server/src/agent/agentSessionManager.ts) |
| 6 | 确定工作区归属 | [workspaces.ts](../packages/server/src/workspaces/workspaces.ts) |
| 7 | 挂载 Web 工作台 | [main.tsx](../apps/web/src/main.tsx) |
| 8 | 恢复断线请求 | [transport.ts](../apps/web/src/transport/transport.ts) |
| 9 | 同步界面状态 | [appStore.ts](../apps/web/src/store/appStore.ts) |
| 10 | 理解 SPEC 图谱 | [spec-graph/SPEC.md](../packages/spec-graph/SPEC.md) |
| 11 | 把工具接入界面 | [ask-user-question/SPEC.md](../thinkrail-extensions/ask-user-question/SPEC.md)、[toolRegistry.tsx](../apps/web/src/chat/toolRegistry.tsx) |
| 12 | 调整资源分组折叠 | [SectionHeader.tsx](../apps/web/src/chat/resources/SectionHeader.tsx)、[ResourcesRoster.tsx](../apps/web/src/chat/resources/ResourcesRoster.tsx) |
| 13 | 用历史记录验证 | [chat-resources.spec.ts](../e2e/chat-resources.spec.ts) |

[旧版中文入门指南](../docs/UA_ONBOARDING.md) 记录的是 [bcbc187b](https://github.com/AManHasNoName12138/thinkrail/commit/bcbc187b67814b4ef11b45f94d4e098f0878a7b0) 的阅读路径。本文和 Dashboard 对应本次同步后的源码。

## 架构分层

查找共享状态时，可以先看 [store/index.ts](../apps/web/src/store/index.ts)。扫描清单中有 288 个文件直接导入这个入口。要追踪客户端请求如何分派到宿主模块，可从 [host/handlers.ts](../packages/server/src/host/handlers.ts) 的 59 条内部导入向下查找。这里统计的是静态导入次数，不代表运行频率。

| 层 | 文件数 | 职责 |
| --- | ---: | --- |
| 产品与架构 | 20 | 介绍 ThinkRail 如何结合 Git 工作树、规格与技能组织并行开发，并提供安装说明、架构导读和贡献指南。 |
| 启动器与系统支持 | 132 | CLI 和 Electrobun 桌面应用共用本地宿主与进程管理工具，分别通过浏览器和带原生菜单、通知及缩放控制的 WebView 打开工作台。 |
| 协议与扩展契约 | 41 | 约定客户端与宿主之间的 WebSocket 方法、事件频道和版本要求，定义扩展在浏览器与服务端声明工具、面板和查询的方式。 |
| 引擎宿主 | 592 | Bun 宿主通过 HTTP 和 WebSocket 接收请求，管理进程内的 pi 会话、项目和 Git 工作树，并提供文件、终端及技能编辑服务。 |
| Web 客户端 | 1,102 | React 工作台通过 WebSocket 接收宿主事件，用 Zustand 管理并行会话、资源卡片与标签页，并保存布局和交互偏好。 |
| 共享呈现与国际化 | 267 | 为工作台和 Web 扩展提供共用的界面组件、文件与差异渲染器，以及多语言词典和 React 翻译接口。 |
| pi 能力与规范工具 | 328 | 为 pi 提供规格图谱、会话分析、子代理委派、后台命令与待办工具，并包含独立的 DAG 调度和工作流技能。 |
| ThinkRail 扩展与 SDK | 308 | 将 pi 工具和服务端查询接入 ThinkRail 的交互面板、会话洞察与项目概览，并提供扩展 SDK、构建工具和示例。 |
| 公共网站与归因 | 167 | 通过 Astro 发布官网、博客、文档和扩展目录，管理访客的分析授权，并用 Cloudflare D1 保存下载归因记录和请求配额。 |
| 工程验证与交付 | 425 | 管理仓库构建配置、依赖补丁和设计审计，通过 GitHub Actions 运行端到端测试、验证安装包、部署官网并发布 pi 包与扩展 SDK。 |

## 覆盖范围与验证

| 检查项 | 数量 |
| --- | ---: |
| 已覆盖文件 / 扫描文件 | 3,382 / 3,382 |
| 节点 / 关系 | 13,104 / 31,434 |
| 内部导入 | 7,461 |
| 官方提取的应收录符号 / 已匹配 | 9,237 / 9,237 |
| 架构层 / 层内分组 / 导览步骤 | 10 / 60 / 13 |
| 逐段讲解的文件 / 段落 | 18 / 148 |
| 仅含概述的文件 | 3,364 |
| 已核对内容的结构指纹 | 3,382 |

扫描覆盖源码、测试、SPEC、配置、网站和示例。基线有 3,572 个跟踪文件，其中 182 个按技能默认规则排除，另有 8 个生成文件通过 [忽略规则](.understandignore) 排除，避免重复索引图谱自身。

文件级节点中，1,292 个有结合源码或使用位置撰写的中文说明，覆盖扫描范围内相对旧基线新增或修改的全部 1,007 个文件。另有 2,090 个文件使用结构摘要。节点的 `analysisLevel` 分别为 `semantic` 和 `structural`。文件的用途说明不代表其中每个符号都已逐一审查。官方解析器对 80 个文件未输出结构，这些文件仍有节点和说明。

图谱已通过官方 schema 与内联校验，并核对节点和关系唯一性、全部内部导入、符号归属、源码范围、分层、导览和讲解锚点。200 个节点没有确认的静态关系，可在所属架构层查找。完整统计、格式限制和警告见 [分析报告](analysis-report.json)。

## 如何理解关系

| 关系 | 含义 |
| --- | --- |
| `contains`、`exports` | 文件或类包含的符号，以及文件公开导出的符号 |
| `imports` | 官方解析器确认的项目内部导入，已与[扫描清单](intermediate/scan-result.json)逐条核对 |
| `calls` | 可绑定到同一文件内已收录符号的直接调用，未推断运行时分派 |
| `depends_on` | 工作区清单、配置继承、站点组件和其他显式依赖，补充未解析为内部路径的包名 |
| `tested_by` | 从生产代码指向测试，依据导入或路径约定建立，不能据此推断实际测试覆盖率 |
| `documents`、`related` | 文档链接、模块规范与入口、规范间的显式引用 |
| `configures`、`triggers` | 包清单声明的入口与脚本，以及工作流引用的任务 |
| `defines_schema` | 归因数据库迁移中定义的表 |

[元数据](meta.json) 和 [文件指纹](fingerprints.json) 为后续增量分析保留基线。临时批次、运行脚本和缓存不进入提交。
