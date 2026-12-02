# ThinkRail 中文入门指南

本指南面向第一次阅读或参与 ThinkRail 开发的工程师，按 Understand-Anything 的 `understand-onboard` 技能，从现有知识图谱整理出架构、阅读路径和关键文件。

## 1. 项目概览

ThinkRail 是围绕 pi 编码代理构建的智能 IDE。它通过工作区、规范图谱和可复用技能支持规范驱动开发；共享引擎宿主、版本化通信协议和独立 Web 客户端构成产品主干，CLI 与 Electrobun 桌面应用负责启动和交付。

| 项目 | 内容 |
| --- | --- |
| 工作区名称 | `@thinkrail/monorepo` |
| 主要语言 | TypeScript；另有 JavaScript、Astro、CSS、HTML、Shell、PowerShell 和 SQL |
| 文档与配置 | Markdown、JSON / JSONC / JSONL、YAML、TOML；扫描还包含文本、补丁、夹具和音频等格式 |
| 框架与工具 | Bun、React、Zustand、Tailwind CSS、Vite、Astro、Electrobun、Turbo、Playwright、GitHub Actions |
| 图谱规模 | 覆盖 3,212 个扫描文件，包含 12,360 个节点、28,878 条关系 |
| 学习组织 | 10 个架构层、11 步导览；本指南选取 50 个关键文件 |

### 本地开发入口

先准备 **Bun 1.4.4** 和 **Node.js ≥ 22.23.4**，然后在仓库根目录运行：

```bash
bun install
bun run dev
```

`dev` 同时启动宿主和 Web 客户端，`Ctrl+C` 清理开发进程。实际 agent 工作需要可用的 pi 提供者认证；应用数据默认位于 `~/.thinkrail`，也可用 `THINKRAIL_DATA_DIR` 指定。桌面开发使用 `bun run desktop:dev`，仅打包使用 `bun run desktop:build`。安装、版本和运行方式以 [CONTRIBUTING.md](../CONTRIBUTING.md) 与 [package.json](../package.json) 为准。

### 来源、版本与分析深度

- 指南整理日期：2026-12-02。
- 来源图谱：[.ua/knowledge-graph.json](../.ua/knowledge-graph.json)，分析时间为 2026-12-01，源码基线为 [`bcbc187`](https://github.com/AManHasNoName12138/thinkrail/commit/bcbc187b67814b4ef11b45f94d4e098f0878a7b0)。
- 图谱资料提交：[`3ecb5a5`](https://github.com/AManHasNoName12138/thinkrail/commit/3ecb5a5f9dcdaeb9de8db3f4bb6041f16d608744)。生成本指南前已解析并核对源码基线：排除 `.ua/` 派生资料后，该提交与图谱基线没有项目文件差异，工作树也没有待处理源码改动。
- 3,212 个扫描项包括 3,211 个基础提交文件与本次图谱的语言配置。380 个文件级节点有语义说明，2,781 个采用结构摘要，51 个只有元数据索引；本指南沿用该覆盖范围，核心概念另与架构和所属 SPEC 对照。

详细分析边界见 [图谱说明](../.ua/README.md) 和 [分析报告](../.ua/analysis-report.json)。图谱含静态导入、包含、导出、测试和文档关系；裸工作区包名的解析不完整，不能把它当作完整运行时调用图。后续源码改变时，先运行 `/understand` 刷新图谱，再运行 `/understand-onboard` 更新指南。

## 2. 架构分层

先掌握三环：**宿主拥有 pi 与领域状态，contracts 定义跨端协议，Web 客户端消费协议并管理本地视图**。以下箭头表示依赖或组合方向，不表示一次请求的时间顺序。

```mermaid
flowchart TD
    CLI[CLI 启动器] --> Host[Bun 引擎宿主]
    Desktop[Electrobun 桌面启动器] --> Host
    Host --> Pi[进程内 pi]
    Host --> Wire[contracts 类型化协议]
    Web[React Web 客户端] --> Wire
    Web --> View[ui / resource-renderers / locales]
    Host --> ServerExt[扩展 server 端]
    Web --> WebExt[扩展 web 端]
```

图谱的 10 层是阅读分组；真实允许依赖以 [architecture.md](../architecture.md) 和各模块 `SPEC.md` 为准。文件数包括该层内的测试、文档和配置，SQL 表定义子节点不重复计为文件。

| 架构层 | 文件数 | 责任 | 优先入口 |
| --- | ---: | --- | --- |
| 产品与架构 | 18 | 产品目标、架构决策与开发约定。 | [architecture.md](../architecture.md) |
| 启动器与系统支持 | 129 | CLI、原生壳与宿主共用的系统工具；复用同一宿主启动路径。 | [apps/cli/src/bootstrap.ts](../apps/cli/src/bootstrap.ts) |
| 协议与扩展契约 | 41 | 客户端与宿主的协议，以及扩展描述符和安装契约。 | [packages/contracts/SPEC.md](../packages/contracts/SPEC.md) |
| 引擎宿主 | 565 | Bun 服务、pi 集成、项目、工作区、会话、文件、Git 和终端。 | [packages/server/src/host/boot.ts](../packages/server/src/host/boot.ts) |
| Web 客户端 | 1,010 | React 入口、连接、状态投影、会话呈现、面板与工作台。 | [apps/web/src/main.tsx](../apps/web/src/main.tsx) |
| 共享呈现与国际化 | 255 | 界面原语、资源与差异渲染，以及国际化。 | [packages/resource-renderers/SPEC.md](../packages/resource-renderers/SPEC.md) |
| pi 能力与规范工具 | 324 | 规范工具、委派、子代理、DAG、后台命令、工作流与 pi 扩展。 | [packages/spec-graph/SPEC.md](../packages/spec-graph/SPEC.md) |
| ThinkRail 扩展与 SDK | 301 | ThinkRail 扩展两端、发布 SDK 与外部扩展示例。 | [thinkrail-extensions/SPEC.md](../thinkrail-extensions/SPEC.md) |
| 公共网站与归因 | 166 | Astro 官网、内容、扩展目录、下载归因与网站分析。 | [apps/website/SPEC.md](../apps/website/SPEC.md) |
| 工程验证与交付 | 403 | 端到端和产物测试、构建、发布、CI、配置与设计审计。 | [e2e/SPEC.md](../e2e/SPEC.md) |

## 3. 关键概念

### pi 是执行与会话状态的所有者

宿主通过 `createAgentSession` 在进程内运行 pi，由 pi 管理模型、技能、压缩、费用和会话状态。ThinkRail 负责工作区、能力组合、协议和呈现。这个设计接受 agent 与宿主没有进程级崩溃隔离的取舍；增加功能时应沿既有 pi 集成入口工作。依据：[架构](../architecture.md)、[agent 规范](../packages/server/src/agent/SPEC.md)。

### 协议是独立客户端的连接点

`packages/contracts` 定义实体、方法、频道、协议版本、守卫和有限的纯运行时规则。`server.welcome` 携带协议版本，客户端据此判断宿主能力；Web 不依赖 `server` 或 `shared`，浏览器代码也不能值导入 pi。依据：[contracts 规范](../packages/contracts/SPEC.md)、[Web 规范](../apps/web/SPEC.md)。

### 工作区的所有权决定生命周期

项目是 Git 仓库，常规工作区是单独分支上的托管 worktree。`default` 使用项目目录，`external` 使用用户已有 worktree，两者由用户拥有；`chat` 是无项目聊天的非 Git 目录。工作区名称与 Git 分支名也是两个字段，删除、重命名或回收必须按种类执行。依据：[workspaces 规范](../packages/server/src/workspaces/SPEC.md)。

### 快照、增量与客户端局部状态分别处理

客户端先从宿主读取快照，再接收增量事件。store 用连接代、事件修订和原子安装规则拒绝过期异步结果；每个前端窗口的工作台布局、工作区视图和导航注意状态有自己的作用域。改变布局不应改写宿主的终端或会话归属。依据：[store 规范](../apps/web/src/store/SPEC.md)、[layout 规范](../apps/web/src/shell/layout/SPEC.md)。

### 流式事件的含义不能混用

| 事件或操作 | 需要保留的语义 |
| --- | --- |
| `text_delta`、`thinking_delta` | 追加内容 |
| `tool_execution_update.partialResult` | 替换部分结果 |
| `agent_end` | 一次尝试结束，之后仍可能重试、压缩或继续 |
| `agent_settled` | 自动工作的收尾边界 |
| 会话正在 streaming 时的输入 | `prompt()` 会抛错，应按用途使用 `steer()` 或 `followUp()` |

依据：[仓库约定](../AGENTS.md)、[piProtocol.ts](../packages/contracts/src/piProtocol.ts)。

### SPEC 和公共入口约束模块协作

`goal-and-requirements.md` 描述意图，`architecture.md` 描述全局决策，模块 `SPEC.md` 规定责任、公共表面和禁止依赖。兄弟模块通常通过 `index.ts` barrel 互相访问；代码分割或库惯例等例外由规范说明。改变边界或契约时先更新所属 SPEC，再改代码与相应测试。依据：[AGENTS.md](../AGENTS.md)。

### 呈现组件通过契约获得能力

聊天展示组件和工具渲染器保持 props 驱动，`ChatView` 是连接 store 与 transport 的集成边界。共享资源渲染器通过宿主接口获得资源、导航和评审能力；界面文本来自 `packages/locales/en.json` 的键，样式使用语义令牌。依据：[chat 规范](../apps/web/src/chat/SPEC.md)、[资源渲染器规范](../packages/resource-renderers/SPEC.md)、[界面规则](../AGENTS.md)。

### 区分 pi 能力、ThinkRail 扩展与发布 SDK

独立 pi 包实现可复用的 agent 能力，ThinkRail 扩展将能力与 `server`、`web` 两端组合。`extension-api` 是宿主内部的扩展契约；外部作者通过 `extension-sdk` 使用版本化的安装扩展 API，其范围比内置扩展契约小。`pi-thinkrail-workflow` 是工作区内部能力，不能把所有名称带 pi 的包都视为完全独立的公共包。依据：[架构](../architecture.md)、[扩展规范](../thinkrail-extensions/SPEC.md)、[SDK 规范](../packages/extension-sdk/SPEC.md)。

### 产品内置规范图谱与学习图谱各有用途

`packages/spec-graph` 根据项目规范文件构建派生读模型，向 pi 提供八个 `spec_*` 工具，并让宿主读取规范。`.ua/knowledge-graph.json` 则是 Understand-Anything 生成的本仓库代码阅读资料；阅读或修改其中一份数据不会自动更新另一份。依据：[spec-graph 规范](../packages/spec-graph/SPEC.md)、[学习图谱说明](../.ua/README.md)。

## 4. 阅读导览

下面保留来源图谱的 11 步顺序。第一遍把第 1–3 步建立的架构与协议模型带入后续阅读；第 4–8 步连接宿主、工作区和客户端；第 9–11 步学习扩展方式并回到测试验证。

### 1. 先建立三环架构模型

阅读：[architecture.md](../architecture.md)。

从产品拓扑确认宿主、线协议和 Web 客户端的责任。重点记住 pi 在进程内运行、客户端禁止依赖宿主，以及工作区与会话的边界。

读完可自查：一个普通产品功能分别应落到哪几个模块？哪些依赖方向被禁止？

### 2. 沿 CLI 进入共享宿主

阅读：[apps/cli/src/bootstrap.ts](../apps/cli/src/bootstrap.ts)、[packages/server/src/host/boot.ts](../packages/server/src/host/boot.ts)。

CLI 只解析启动选项、组合 bootHost 并打开界面。跟到 bootHost 看环境、日志、端口、服务和退出信号如何统一，使桌面启动器能够复用同一路径。

读完可自查：启动器把哪些选项交给宿主？实际监听端口和退出信号由谁处理？

### 3. 认识会话的线协议

阅读：[packages/contracts/src/piProtocol.ts](../packages/contracts/src/piProtocol.ts)。

阅读 PiEvent、SessionState 与 WireModel：UI 接收宿主投影后的状态与事件。agent_end 结束一次尝试，agent_settled 才表示自动工作收尾，这会影响任何运行完成逻辑。

读完可自查：哪些字段表达正在运行、等待输入和完成？为什么不能用 agent_end 判断最终结束？

### 4. 理解模型运行时的代际切换

阅读：[packages/server/src/agent/piRuntime.ts](../packages/server/src/agent/piRuntime.ts)。

piRuntime 管理 ModelRuntime 的创建、扩展提供者注册、准备与激活，以及有界目录刷新。区分模型运行时目录和具体聊天会话，不把宿主误读成第二套 agent 引擎。

读完可自查：准备候选代与激活候选代为什么分开？目录刷新超时后会保留什么？

### 5. 区分工作区所有权

阅读：[packages/server/src/workspaces/SPEC.md](../packages/server/src/workspaces/SPEC.md)。

从工作区 SPEC 理解托管 worktree、项目 Default、用户已有 external worktree 和无项目 chat 的差别。创建、遗忘和回收行为必须遵守各自所有权，不能仅凭路径推断。

读完可自查：哪些工作区可以由 ThinkRail 回收？已有 worktree 的登记是否意味着所有权转移？

### 6. 从 Web 入口看客户端组装

阅读：[apps/web/src/main.tsx](../apps/web/src/main.tsx)。

main.tsx 初始化主题、字体、传输、偏好和扩展宿主，再在扩展准备流程结束后挂载 React。这里将服务组装与 Shell 呈现连接起来。

读完可自查：主题、连接和扩展在哪一步初始化？扩展准备失败后 React 是否仍会挂载？

### 7. 追踪请求、重连与推送

阅读：[apps/web/src/transport/transport.ts](../apps/web/src/transport/transport.ts)。

WsTransport 保存待定请求帧，重连时发送 resume 并按原 id 重放；回执采用微任务批处理。状态频道可以向新订阅者重放最近值，终端等瞬时频道则被排除。

读完可自查：未决请求如何跨重连恢复？哪些推送频道不应向晚订阅者重放？

### 8. 把宿主事实投影到客户端状态

阅读：[apps/web/src/store/SPEC.md](../apps/web/src/store/SPEC.md)。

阅读 store 的边界和水合规则：宿主拥有领域事实，Zustand 维护客户端投影，工作台布局与导航具有各自局部作用域。理解快照、事件与请求代际如何避免覆盖较新的状态。

读完可自查：连接已建立与欢迎快照已安装有什么区别？旧读取为何不能覆盖较新的事件？

### 9. 理解产品内置的规范图谱

阅读：[packages/spec-graph/SPEC.md](../packages/spec-graph/SPEC.md)。

spec-graph 是 ThinkRail 随会话加载的 pi 能力，包含文件派生读模型、八个 spec 工具和上下文规则。它管理产品项目的规范，与 `.ua/` 中由 Understand-Anything 生成的代码知识图谱是不同用途。

读完可自查：规范文件与派生索引谁是事实来源？spec_update 是否负责编辑正文？

### 10. 沿契约扩展工具与界面

阅读：[packages/extension-api/SPEC.md](../packages/extension-api/SPEC.md)。

extension-api 用声明和 props 将扩展两端接入宿主。注意工具交互由 toolCallId 关联、渲染器不直接访问 store/transport，以及内置扩展契约和已安装 SDK 表面的范围差异。

读完可自查：工具渲染器怎样获得交互能力？哪些内置扩展能力不属于安装扩展 API？

### 11. 用测试确认传输边界

阅读：[apps/web/src/transport/transport.test.ts](../apps/web/src/transport/transport.test.ts)。

最后阅读 transport 测试：握手版本、频道重放、请求恢复、回执修复、帧上限与退避都对应真实协议约束。修改连接行为时，可从这些断言找到最小验证入口。

读完可自查：若重连回执或帧上限行为改变，哪些现有断言应先检查？

12 个导览文件已有 [code-lessons.json](../.ua/code-lessons.json) 中的 55 段中文源码讲解。在安装 Understand-Anything 的 agent 中，从仓库根目录运行 `/understand-dashboard .`，即可结合节点、关系和源码行号阅读。

### 将阅读转为一次小改动

选定一个功能后，先找其 SPEC、公共入口和邻接测试，再沿“契约 → 所属宿主模块 → 客户端投影与呈现”追踪。UI 文字改动同时查 locale 键；布局改动先区分框架、资源与注意状态；安装扩展改动先查 SDK 的版本边界。

验证按变更范围选择，具体要求见 [AGENTS.md](../AGENTS.md) 和 [E2E 规范](../e2e/SPEC.md)：

| 变更范围 | 验证入口 |
| --- | --- |
| 文档与学习资料 | 链接、源码依据、命令和差异检查 |
| 局部实现 | 对应单元测试；根命令为 `bun run test` |
| 依赖、模块边界与静态质量 | `bun run check:deps`、`bun run check:boundaries`、`bun run check:seams`、`bun run lint`、`bun run typecheck` |
| 应用行为或集成 | 迭代时跑聚焦用例，交付前跑一次完整无 agent 的 `bun run e2e` |
| 真实 agent 行为 | 对应 live 用例；完整 `bun run e2e:full` 会调用真实提供者，按仓库规则先获授权 |
| CLI 或桌面交付物 | 所属 artifact-tests 与相应 smoke / artifact E2E，入口见贡献指南 |

## 5. 文件地图

这里选取 50 个入门关键文件，按图谱所属层排列。`simple`、`moderate`、`complex` 原样保留图谱分级；完整文件清单与关系请查看 Dashboard。邻接测试归属于被测试模块的层，统一测试驱动归入工程验证层。

### 产品与架构

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [goal-and-requirements.md](../goal-and-requirements.md) | 产品目标、能力边界与需求，是架构和模块设计的上层依据。 | `complex` |
| [architecture.md](../architecture.md) | 三环拓扑、跨模块决策、依赖方向与全仓库不变量。 | `complex` |
| [AGENTS.md](../AGENTS.md) | 模块协作、pi 集成、前端规则及验证要求。 | `moderate` |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | 环境准备、启动、测试与贡献流程。 | `moderate` |

### 启动器与系统支持

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [apps/cli/src/index.ts](../apps/cli/src/index.ts) | CLI 源码入口，通过 launch("source") 启动。 | `simple` |
| [apps/cli/src/bootstrap.ts](../apps/cli/src/bootstrap.ts) | 解析命令行选项，组合共享宿主并打开浏览器。 | `moderate` |
| [apps/desktop/src/index.ts](../apps/desktop/src/index.ts) | Electrobun 原生应用入口与窗口、平台能力的组合。 | `complex` |
| [apps/desktop/SPEC.md](../apps/desktop/SPEC.md) | 桌面启动、打包运行时、原生呈现与生命周期的边界。 | `complex` |
| [packages/shared/src/spawn.ts](../packages/shared/src/spawn.ts) | 宿主与启动器共用的进程启动及平台行为封装。 | `moderate` |

### 协议与扩展契约

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [packages/contracts/SPEC.md](../packages/contracts/SPEC.md) | 协议方法、频道、特性版本、实体与纯运行时例外的依据。 | `complex` |
| [packages/contracts/src/index.ts](../packages/contracts/src/index.ts) | 客户端与宿主共享的协议公共入口。 | `moderate` |
| [packages/contracts/src/piProtocol.ts](../packages/contracts/src/piProtocol.ts) | pi 事件、会话状态、线消息与纯判断函数。 | `complex` |
| [packages/contracts/src/wsProtocol.ts](../packages/contracts/src/wsProtocol.ts) | WebSocket 协议版本、方法、频道与相关守卫。 | `complex` |
| [packages/extension-api/SPEC.md](../packages/extension-api/SPEC.md) | 扩展两端的内部契约及安装 API 范围。 | `complex` |

### 引擎宿主

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [packages/server/src/host/boot.ts](../packages/server/src/host/boot.ts) | 统一环境准备、服务启动与退出信号处理。 | `moderate` |
| [packages/server/src/host/server.ts](../packages/server/src/host/server.ts) | 创建 Bun HTTP / WebSocket 服务并组合宿主能力。 | `complex` |
| [packages/server/src/host/handlers.ts](../packages/server/src/host/handlers.ts) | 将协议请求连接到宿主所属功能与错误处理。 | `complex` |
| [packages/server/src/agent/agentSessionManager.ts](../packages/server/src/agent/agentSessionManager.ts) | 进程内 pi 会话、准备任务与生命周期集成。 | `complex` |
| [packages/server/src/agent/piRuntime.ts](../packages/server/src/agent/piRuntime.ts) | 模型运行时代际、扩展提供者和目录刷新。 | `complex` |
| [packages/server/src/workspaces/SPEC.md](../packages/server/src/workspaces/SPEC.md) | 工作区种类、所有权、创建、路径定位与事件。 | `complex` |

### Web 客户端

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [apps/web/src/main.tsx](../apps/web/src/main.tsx) | 初始化客户端服务与扩展，挂载 React 根。 | `moderate` |
| [apps/web/src/transport/transport.ts](../apps/web/src/transport/transport.ts) | 类型化请求、推送订阅、重连重放和回执。 | `complex` |
| [apps/web/src/store/appStore.ts](../apps/web/src/store/appStore.ts) | Zustand 状态、原子动作与每会话运行态的实现。 | `complex` |
| [apps/web/src/store/selectors.ts](../apps/web/src/store/selectors.ts) | 连接、能力、工作区和会话等派生状态的共享读取。 | `complex` |
| [apps/web/src/chat/ChatView.tsx](../apps/web/src/chat/ChatView.tsx) | 连接 store 与 transport，组合聊天呈现和交互。 | `complex` |
| [apps/web/src/shell/layout/model.ts](../apps/web/src/shell/layout/model.ts) | 工作台布局变换与校验，区分结构、放置和注意状态。 | `complex` |
| [apps/web/src/transport/transport.test.ts](../apps/web/src/transport/transport.test.ts) | 用受控 WebSocket 验证恢复、回执、帧上限和退避。 | `complex` |

### 共享呈现与国际化

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [packages/ui/SPEC.md](../packages/ui/SPEC.md) | 共享 UI 原语、按钮系统与交互不变量。 | `complex` |
| [packages/resource-renderers/SPEC.md](../packages/resource-renderers/SPEC.md) | 资源、差异与评审呈现的责任及宿主接口。 | `complex` |
| [packages/resource-renderers/src/host.tsx](../packages/resource-renderers/src/host.tsx) | 向渲染器提供宿主能力、偏好、环境与资源作用域。 | `moderate` |
| [packages/locales/en.json](../packages/locales/en.json) | 界面文案的英文基准键目录。 | `complex` |

### pi 能力与规范工具

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [packages/spec-graph/SPEC.md](../packages/spec-graph/SPEC.md) | 规范派生索引、八个 spec 工具与 pi 集成规则。 | `moderate` |
| [packages/spec-graph/index.ts](../packages/spec-graph/index.ts) | 组合规范工具与 before_agent_start 规则的扩展入口。 | `simple` |
| [packages/pi-delegation/SPEC.md](../packages/pi-delegation/SPEC.md) | 受控子会话、所有者、运行句柄与生命周期。 | `complex` |
| [packages/pi-subagents/SPEC.md](../packages/pi-subagents/SPEC.md) | Agent / get_subagent_result 工具和代理定义规则。 | `complex` |
| [pi-extensions/session-insights/SPEC.md](../pi-extensions/session-insights/SPEC.md) | pi 会话轨迹、费用和运行分析的公共边界。 | `complex` |

### ThinkRail 扩展与 SDK

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [thinkrail-extensions/SPEC.md](../thinkrail-extensions/SPEC.md) | ThinkRail 扩展两端、注册组合与安装扩展约束。 | `complex` |
| [thinkrail-extensions/visualize/server/index.ts](../thinkrail-extensions/visualize/server/index.ts) | 为会话注入可视化校验、工作区文件与产物保存服务。 | `simple` |
| [thinkrail-extensions/visualize/web/index.ts](../thinkrail-extensions/visualize/web/index.ts) | 将 visualize 工具连接到可视化卡片与呈现选项。 | `simple` |
| [packages/extension-sdk/SPEC.md](../packages/extension-sdk/SPEC.md) | 外部扩展 API 1.0、构建工具和共享模块承诺。 | `complex` |
| [extension-examples/palette/README.md](../extension-examples/palette/README.md) | 颜色与对比度示例，展示 SDK 扩展的两端组成。 | `simple` |

### 公共网站与归因

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [apps/website/SPEC.md](../apps/website/SPEC.md) | 官网、文档、目录、分析同意、部署与下载归因。 | `complex` |
| [apps/website/src/attribution/protocol.ts](../apps/website/src/attribution/protocol.ts) | 归因数据形状、策略常量及解析校验。 | `moderate` |
| [apps/website/migrations/0001_attribution_claims.sql](../apps/website/migrations/0001_attribution_claims.sql) | 下载归因声明与创建配额的数据约束。 | `moderate` |
| [packages/website-analytics/SPEC.md](../packages/website-analytics/SPEC.md) | 公共网站独立的浏览器分析与同意策略。 | `simple` |

### 工程验证与交付

| 文件 | 作用 | 图谱复杂度 |
| --- | --- | --- |
| [package.json](../package.json) | 工作区包管理器、开发脚本、检查与构建入口。 | `moderate` |
| [.github/workflows/ci.yml](../.github/workflows/ci.yml) | 按变更范围运行 CI 静态门禁和适用测试。 | `complex` |
| [e2e/SPEC.md](../e2e/SPEC.md) | 浏览器测试的运行模式、隔离和调试约定。 | `complex` |
| [e2e/fixtures/app.ts](../e2e/fixtures/app.ts) | 多项 E2E 共用的应用夹具与重置、界面操作工具。 | `complex` |
| [packages/artifact-tests/SPEC.md](../packages/artifact-tests/SPEC.md) | CLI、桌面与安装器验证的独立工作区。 | `moderate` |

## 6. 复杂区域

图谱的文件级分布为 **901 个 simple、1,392 个 moderate、919 个 complex**。这是静态阅读分级，结构摘要节点主要依据文件规模估计，不能据此认定性能瓶颈或维护缺陷。下面从 `complex` 文件中，结合文件规模、静态连接和架构责任选取 12 个阅读重点，并非精确的难度排名。

| 文件 | 当前行数 | 阅读重点 | 先读的约束 |
| --- | ---: | --- | --- |
| [apps/web/src/store/appStore.ts](../apps/web/src/store/appStore.ts) | 5,438 | 状态与动作集中，关注原子更新、连接代和每会话数据的归属。 | [所属 SPEC](../apps/web/src/store/SPEC.md) |
| [packages/server/src/agent/agentSessionManager.ts](../packages/server/src/agent/agentSessionManager.ts) | 3,451 | 会话准备与生命周期交织，先明确 pi 与宿主各自拥有的状态。 | [所属 SPEC](../packages/server/src/agent/SPEC.md) |
| [packages/server/src/host/handlers.ts](../packages/server/src/host/handlers.ts) | 1,961 | 连接多个功能模块的请求处理，注意契约和错误传播。 | [所属 SPEC](../packages/server/src/host/SPEC.md) |
| [packages/contracts/src/wsProtocol.ts](../packages/contracts/src/wsProtocol.ts) | 1,783 | 协议表面较大，改动须同时考虑版本与旧客户端能力判断。 | [所属 SPEC](../packages/contracts/SPEC.md) |
| [apps/web/src/store/selectors.ts](../apps/web/src/store/selectors.ts) | 1,700 | 派生规则被多处共享，先复用已有 selector，避免维护平行状态。 | [所属 SPEC](../apps/web/src/store/SPEC.md) |
| [apps/web/src/shell/layout/model.ts](../apps/web/src/shell/layout/model.ts) | 1,632 | 布局变换须保持放置、选择和框架不变量。 | [所属 SPEC](../apps/web/src/shell/layout/SPEC.md) |
| [packages/server/src/host/server.ts](../packages/server/src/host/server.ts) | 1,425 | 服务组合、连接和生命周期汇合，阅读时沿具体入口缩小范围。 | [所属 SPEC](../packages/server/src/host/SPEC.md) |
| [apps/web/src/chat/ChatView.tsx](../apps/web/src/chat/ChatView.tsx) | 1,250 | 聊天状态与传输的集成点，注意与 props 驱动呈现组件的分界。 | [所属 SPEC](../apps/web/src/chat/SPEC.md) |
| [pi-extensions/session-insights/src/trace.ts](../pi-extensions/session-insights/src/trace.ts) | 1,208 | 会话事件到分析轨迹的整理涉及多种记录形状。 | [所属 SPEC](../pi-extensions/session-insights/SPEC.md) |
| [apps/web/src/chat/ChatTranscript.tsx](../apps/web/src/chat/ChatTranscript.tsx) | 1,029 | 虚拟列表、阅读锚点和流式尾部空间相互影响。 | [所属 SPEC](../apps/web/src/chat/SPEC.md) |
| [e2e/fixtures/app.ts](../e2e/fixtures/app.ts) | 477 | 许多 E2E 复用的夹具，改动影响范围可能超过单个用例。 | [所属 SPEC](../e2e/SPEC.md) |
| [thinkrail-extensions/session-insights/web/trace/model.ts](../thinkrail-extensions/session-insights/web/trace/model.ts) | 386 | 轨迹的界面数据模型，注意与底层会话分析模型的边界。 | [所属 SPEC](../thinkrail-extensions/session-insights/SPEC.md) |

静态连接还可以帮助判断改动波及面。例如，扫描记录中 `store/index.ts` 被 244 个文件导入，而 `e2e/fixtures/app.ts` 被 197 个文件导入。barrel 本身可能很短，其公共表面仍影响很多调用者；这些计数只覆盖官方解析器识别出的内部导入，不能用于推断完整跨包依赖。

处理复杂区域时，先选一个具体用例，沿公共入口、所属 SPEC、状态变化和现有测试阅读。局部修复通常不要求从头理解整个大文件；涉及边界、不变量或协议的改动则需要同步检查相邻层。

---

生成依据：[Understand-Anything 2.9.8 的 understand-onboard 技能](https://github.com/Egonex-AI/Understand-Anything/blob/b232f356446295e4eaa05b9b285e08ce5cd5e8a0/understand-anything-plugin/skills/understand-onboard/SKILL.md)、本仓库知识图谱及文中链接的源码规范。指南是版本化学习资料；实现与 SPEC 发生变化后，应重新核对。
