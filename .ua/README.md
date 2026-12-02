# ThinkRail 中文知识图谱

本目录由 [Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) 的 `/understand` 技能生成，用于从架构、文件、符号和测试关系阅读 ThinkRail。

- 分析版本：[`bcbc187b67814b4ef11b45f94d4e098f0878a7b0`](https://github.com/AManHasNoName12138/thinkrail/commit/bcbc187b67814b4ef11b45f94d4e098f0878a7b0)。这是被分析的源码提交，生成图谱的提交在它之后。
- 技能版本：2.9.8，源码版本 [`b232f356446295e4eaa05b9b285e08ce5cd5e8a0`](https://github.com/Egonex-AI/Understand-Anything/tree/b232f356446295e4eaa05b9b285e08ce5cd5e8a0)。
- 范围：整个仓库，保留产品源码、单元测试、E2E、SPEC、配置、网站和示例；使用技能默认排除规则，无额外缩小范围。
- 输出语言：简体中文；标识符、路径和通用技术术语保留原文。

## 语义覆盖范围

全量结构图谱已经生成；逐文件深度语义分析因代理用量限制未全部完成。文件级节点中，380 个保留详细或定向核对的语义说明，2,781 个使用结构摘要，51 个仅保留元数据索引。12 个核心导览文件另有源码行号对应的中文讲解。

每个节点的 `analysisLevel` 字段区分 `semantic`、`structural` 和 `metadata`。这些标记与报告中的计数公开分析深度，不将结构提取等同于完整语义审查。

## 查看方式

首次阅读项目可先看 [ThinkRail 中文入门指南](../docs/UA_ONBOARDING.md)，按架构分层、关键概念和 11 步导览进入源码。

检出 `study-notes` 分支后，在已安装 Understand-Anything 的 agent 中运行：

```text
/understand-dashboard .
```

Dashboard 会读取本目录的 [knowledge-graph.json](knowledge-graph.json) 和 [code-lessons.json](code-lessons.json)。可按架构层浏览、搜索节点、查看源码关系，再沿导览阅读核心文件。启动时使用工具打印的完整访问地址（包含访问令牌）；图谱不依赖本次运行的临时绝对路径。

如需针对后续源码重新分析，在仓库根目录运行：

```text
/understand . --full --language zh
```

本目录使用上游当前的 `.ua/` 格式。`config.json` 保存语言偏好，未安装自动提交钩子，也未开启自动更新。

## 规模与验证

| 项目 | 数量 |
| --- | ---: |
| 扫描并覆盖的文件 | 3,212 |
| 节点 | 12,360 |
| 关系 | 28,878 |
| 完整保留的内部导入 | 6,883 |
| 官方提取的应收录符号 / 已匹配 | 8,666 / 8,666 |
| 架构层 / 阅读步骤 | 10 / 11 |
| 逐段讲解文件 / 段落 | 12 / 55 |
| 其他文件概述 | 3,200 |
| 结构指纹 | 3,212 |

通过官方图谱 schema、官方内联审查，以及文件覆盖、符号覆盖、全部导入边、唯一 ID、引用、源码行号、分层和讲解锚点校验。无阻断错误；保留 272 个无已确认静态关系的孤立节点作为提示。

扫描清单包含 3,211 个基础提交文件和本次语言配置 `.ua/config.json`。基础提交其余 167 个文件按默认规则排除。此变更仅添加学习资料，未运行产品测试。

完整统计、检查结果和解析限制见 [analysis-report.json](analysis-report.json)。

## 架构入口

ThinkRail 将 `pi` 嵌入宿主进程。`pi` 拥有模型、技能、压缩、费用和会话状态；ThinkRail 管理工作区、协议和界面。下图的箭头表示依赖或组合关系，不表示每次请求的执行顺序。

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

建议先阅读 [architecture.md](../architecture.md) 和 [goal-and-requirements.md](../goal-and-requirements.md)，再沿图谱的 `tour` 进入实现。仓库各模块的 `SPEC.md` 是边界和设计约束的原始依据；图谱是辅助阅读的派生数据。

| 想理解的问题 | 入口 |
| --- | --- |
| CLI 如何启动同一个宿主 | [bootstrap.ts](../apps/cli/src/bootstrap.ts)、[host](../packages/server/src/host/SPEC.md) |
| 客户端如何挂载、连接和恢复 | [main.tsx](../apps/web/src/main.tsx)、[transport](../apps/web/src/transport/SPEC.md)、[store](../apps/web/src/store/SPEC.md) |
| 宿主与客户端约定什么 | [contracts](../packages/contracts/SPEC.md) |
| 项目、工作区与会话如何分工 | [projects](../packages/server/src/projects/SPEC.md)、[workspaces](../packages/server/src/workspaces/SPEC.md)、[agent](../packages/server/src/agent/SPEC.md) |
| 规范知识如何进入 agent | [spec-graph](../packages/spec-graph/SPEC.md) |
| 扩展如何连接工具与界面 | [extension-api](../packages/extension-api/SPEC.md)、[ThinkRail extensions](../thinkrail-extensions/SPEC.md) |

阅读时注意三个约束：客户端先读取宿主快照再接收增量；`text_delta` / `thinking_delta` 追加内容，而 `tool_execution_update.partialResult` 替换内容；自动运行以 `agent_settled` 收尾，`agent_end` 可能只结束一次尝试。

## 图中关系的含义

- `contains` / `exports`：文件或类包含的符号，以及公开导出的符号。
- `imports`：技能的官方解析器确认的项目内部导入；全部扫描导入在合并后逐条核对。
- `calls` / `depends_on`：有源码或清单依据的调用与依赖；包清单依赖附有声明来源，区分运行依赖和开发依赖。
- `tested_by`：从生产代码指向测试文件。
- `documents` / `related`：文档链接、模块 SPEC 与公开入口，以及 SPEC 的显式交叉引用。
- `configures`：包导出或配置所控制的入口。

图谱是静态阅读索引，不是完整运行时调用图。官方导入解析器将未匹配 tsconfig 路径的裸包名视作外部依赖，因此工作区包之间另用包清单的 `depends_on` 关系补充；这不等于逐个解析了所有跨包符号调用。Astro、部分脚本、补丁和二进制测试素材等格式的结构支持有差异，详情列在分析报告中。摘要和导览由源码辅助分析生成，遇到歧义应回到对应源码和 SPEC。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `knowledge-graph.json` | Dashboard 图谱：项目、节点、边、架构层、分组和导览 |
| `code-lessons.json` | 核心导览文件的逐段中文讲解，以及其他文件的概述 |
| `analysis-report.json` | 覆盖率、校验、版本来源和已知限制 |
| `meta.json` | 被分析源码版本和分析时间 |
| `fingerprints.json` | 官方脚本生成的结构指纹，用于后续增量分析 |
| `intermediate/scan-result.json` | 官方文件清单和导入映射，供后续增量处理复用 |
| `.understandignore` | 用户已确认的分析范围配置 |

临时脚本、批次中间文件和清理后的暂存目录由本目录 `.gitignore` 排除，不进入提交。
