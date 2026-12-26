# Evan Zhang (`@xdlkc`)

[English](./README.md) | 简体中文

**AI 基础设施与 Agent 工程师** · 北京  
打造本地优先的 AI Agent 运行底座、面向智能体的系统语言与原生 macOS 工具。早年从事 Java 后端开发，当前主力技术栈为 Rust、Swift、TypeScript 与 Python。

[技术博客](https://xdlkc.github.io) · [模型性价比榜单](https://xdlkc.github.io/models/) · [AIHOT 资讯看板](https://xdlkc.github.io/news/) · [wimness@163.com](mailto:wimness@163.com)

## 从这里开始

| 你想做什么 | 项目 |
| --- | --- |
| 在本机统一接入模型，查看调用记录 | [Loom](https://github.com/xdlkc/loom#readme) |
| 让多个编程助手接力处理任务，核对交付结果 | [Trestle](https://github.com/xdlkc/trestle#readme) · [Nexus](https://github.com/xdlkc/nexus#readme) |
| 阅读双语网页，或为会议生成双语字幕 | [Gloss](https://github.com/xdlkc/gloss#readme) · [Verba](https://github.com/xdlkc/verba#readme) |
| 在 Blender 里查看西电南校区的三维场景和相机轨迹 | [长安光影](https://github.com/xdlkc/Xidian-Film/blob/main/README.zh-CN.md) |

---

## 整体架构与协作脉络

我的工程实践将**隔离性、可观测性与显式验证**作为核心底座原则：把模型凭据收敛于单一本机网关内，让长期任务脉络与验收回执脱离易逝的对话会话，并用轻量原生工具承接真实工作流。

```mermaid
flowchart TB
  subgraph Control["任务脉络与控制面"]
    T["trestle: 任务规范与验收回执"] -->|"结构化交接"| N["nexus: Agent 控制面"]
  end

  subgraph Surface["桌面控制、原生应用与评测"]
    FS["freesky: macOS 桌面操控"]
    VB["verba: 实时双语字幕与纪要"]
    GL["gloss: 双语对照阅读器"]
    SL["sillage: 网关盲测审计"]
  end

  subgraph Gateway["本地推理与链路观测"]
    L["loom: 本地统一模型网关"]
  end

  subgraph Foundation["语言与工程治理底座"]
    V["vitro: 面向智能体的系统语言"]
    LS["lstack: 技能套件与仓库护栏"]
  end

  N -->|"桌面操作执行"| FS
  N -->|"智能体推理"| L
  VB -->|"本地推理"| L
  GL -->|"本地推理"| L
  SL -->|"路由家族校验"| L
  V -.->|"可验证语言底座"| N
  LS -.->|"共享规则与钩子"| T
  LS -.->|"仓库工程护栏"| N
```

---

## 三大核心拼图

### 01 · 智能体运行底座与语言

面向本地优先的智能体编排底座、统一模型网关与可验证的编程语言基础。

| 项目 | 标签 | 简介 |
| --- | --- | --- |
| [`nexus`](https://github.com/xdlkc/nexus) | `Rust` · `Agent` | 常驻运行的 AI Agent 控制面，在聊天工具与 GitHub 间调度隔离工作的编程智能体。 |
| [`loom`](https://github.com/xdlkc/loom) | `Rust` · `Gateway` | 纯本地运行的统一模型网关，内置链路可观测性，为本地应用与智能体提供统一推理入口。 |
| [`vitro`](https://github.com/xdlkc/vitro) | `Rust` · `Language` | 面向智能体的系统编程语言，以显式副作用、契约约束与毫秒级本地校验为核心。 |

### 02 · 本地优先原生应用

轻量、尊重隐私的原生 macOS 与日常应用，把 AI 能力自然融入工作与真实生活。

| 项目 | 标签 | 简介 |
| --- | --- | --- |
| [`freesky`](https://github.com/xdlkc/freesky) | `Swift` · `macOS` | 原生 macOS 后台 Computer Use 引擎，让任意 AI Agent 安全执行不抢占焦点的桌面操作。 |
| [`verba`](https://github.com/xdlkc/verba) | `Rust` · `macOS` | 基于 Loom 的本地优先 macOS 实时双语字幕与结构化会议纪要工具，支持拼音检索与笔记同步。 |
| [`sprout`](https://github.com/xdlkc/sprout) | `WeChat` · `Rust` | 离线优先的微信首年育儿手记与多模态 AI 陪伴助手，面向真实家庭场景长期打磨（[架构手记](https://xdlkc.github.io/sprout-agent-harness/)）。 |

### 03 · 工作流、验证与研究

与代码仓库解耦的任务验证、可复用智能体技能，以及模型与 Harness 的实证评测方法。

| 项目 | 标签 | 简介 |
| --- | --- | --- |
| [`trestle`](https://github.com/xdlkc/trestle) | `Rust` · `Verification` | 本地优先的任务工作台，让任务谱系、交接上下文与交付验收凭证独立于具体代码仓库。 |
| [`lstack`](https://github.com/xdlkc/lstack) | `Skills` · `Workflow` | 跨主流 AI 编程工具复用的个人 Agent Skills 套件与仓库工程治理规则。 |
| [`sillage`](https://github.com/xdlkc/sillage) | `Python` · `Eval` | 面向统一大模型网关的纯文本输出指纹与盲测模型家族验证工具。 |

---

## 精选技术写作与实时看板

长篇系统架构拆解、工程备忘录与配套语音精讲持续发布于 **[xdlkc.github.io](https://xdlkc.github.io)**（[博客仓库](https://github.com/xdlkc/xdlkc.github.io)）。

### 精选文章

- **[DeepSeek Harness 深度拆解：两套内核，以及 12,293 次提交留下的设计轨迹](https://xdlkc.github.io/deepseek-harness/)**（配交互式浏览器与语音精讲）— 基于提交记录的 DeepSeek Harness 双内核架构解析。
- **[Sprout（安芽记）架构手记：离线优先微信育儿小程序与无状态 Rust Agent Harness 的边界设计](https://xdlkc.github.io/sprout-agent-harness/)**（配语音精讲）— 离线本地存储与无状态 AI Agent 的边界实践。
- **[从 AGENTS.md 到确定性护栏：Lauren Tan 谈高吞吐 Agent 时代的工程约束体系](https://xdlkc.github.io/2026/11/18/all-code-is-slop-agent-harness-pyramid/)**（配语音精讲）— 为何软性提示规则会在规模化后失效，以及确定性护栏如何兜底。
- **[我不想让 AI 替我读书，于是做了一个“AI 书童”](https://xdlkc.github.io/2026/05/11/ai-book-attendant-notebooklm-workflow/)** — [`notebooklm-workflow`](https://github.com/xdlkc/notebooklm-workflow) 背后的工作流工程设计。
- **[Karpathy 的 LLM Wiki：从“检索信息”到“编译知识”](https://xdlkc.github.io/2026/04/11/karpathy-llm-wiki-deep-dive/)** — 从无状态检索走向持续维护的 Markdown 知识库（[`evan-llm-wiki`](https://github.com/xdlkc/evan-llm-wiki)）。
- **[龙虾壳下藏着什么？有人在改骨头，有人在换心脏：拆开 OpenClaw 工作区](https://xdlkc.github.io/2026/02/28/openclaw-agent-architecture-tech-memo/)** — 横向拆解三家大厂如何重构灵魂层、规则层与工具层提示架构。

### 实时数据看板

- **[模型能力与性价比帕累托前沿榜单](https://xdlkc.github.io/models/)** — 跨推理、编程与智能体基准的校准能力与成本效率追踪。
- **[AIHOT 多行业资讯聚合看板](https://xdlkc.github.io/news/)** — 每日自动化同步的 AI 与技术工程动态汇总。

---

## 开源协作与上游贡献

- [`alibaba/ROCK`](https://github.com/alibaba/ROCK) — 参与强化学习沙箱环境与 Agent SDK 工具链上游协作，并配套维护 [`rock-marketplace`](https://github.com/xdlkc/rock-marketplace)。
- [`alibaba/rtp-llm`](https://github.com/alibaba/rtp-llm) — 参与阿里高性能大模型推理引擎的上游贡献。

---

<details>
<summary>更多 2026 年项目（13 个公开，10 个私有）</summary>

### Agent 编排与 ROCK / Harbor 工具链

| 仓库 | 简介 |
| --- | --- |
| [`harness-swarm`](https://github.com/xdlkc/harness-swarm) | 交互式 CLI 与 Codex 插件，将 9 款编程 Harness 调度至独立 Git worktree 并统一会话历史。 |
| [`shuttle`](https://github.com/xdlkc/shuttle) | 本地后台守护进程，通过可恢复队列将 GitHub Issue 与 PR 自动分派给本地编程 Agent 并生成草稿 PR。 |
| `mini-codex` （私有） | 独立实现的 Rust 编程智能体 CLI、终端界面与原生 macOS 桌面工作区，支持远程 SSH 与 MCP。 |
| [`rock-marketplace`](https://github.com/xdlkc/rock-marketplace) | 面向 ROCK 沙箱、Harbor 基准评测与智能体调试的统一 Claude Code 插件套件。 |
| [`rock-agents`](https://github.com/xdlkc/rock-agents) | 面向 ROCK Agent SDK 工作流与沙箱任务调试的专用 Claude Code 插件集。 |
| `rock-cli-skills` （私有） | 用于管理 ROCK 沙箱实例的独立 `rockcli` 技能与操作参考包。 |

### 原生应用与浏览器效率工具

| 仓库 | 简介 |
| --- | --- |
| [`gloss`](https://github.com/xdlkc/gloss) | 轻量级浏览器扩展，提供保持原有排版的双语对照翻译与 AI 读写侧边栏。 |
| [`stillpin`](https://github.com/xdlkc/stillpin) | 本地优先的 macOS 区域截图、不可逆像素打码与桌面悬浮贴图工具。 |
| [`vestige`](https://github.com/xdlkc/vestige) | 原生 macOS 菜单栏剪贴板管理工具，支持全局快捷键唤起、模糊搜索与本地历史留存。 |
| [`scribeleaf`](https://github.com/xdlkc/scribeleaf) | 原生 macOS Markdown 编辑器，支持实时预览、自定义主题与多格式文档导出。 |

### Skills 生态、研究拆解与实验项目

| 仓库 | 简介 |
| --- | --- |
| `SkillHub` （私有） | 本地 Web 版技能管理台，支持编目、检视、差异对比并向 73 款编程智能体一键同步技能。 |
| [`deepseek-harness-explained`](https://github.com/xdlkc/deepseek-harness-explained) | 基于提交记录的 DeepSeek Harness 架构拆解与无密钥会话回放实验（[阅读原文](https://xdlkc.github.io/deepseek-harness/)）。 |
| `uncle-bob-harness` （私有） | 仓外运行的 TypeScript 有限状态机 Harness 插件，以分阶段质量门禁约束代码输出。 |
| [`notebooklm-workflow`](https://github.com/xdlkc/notebooklm-workflow) | 模块化 Google NotebookLM 自动化技能集，覆盖阅读导入、内容生成与演示文稿质检（[工程手记](https://xdlkc.github.io/2026/05/11/ai-book-attendant-notebooklm-workflow/)）。 |
| [`evan-llm-wiki`](https://github.com/xdlkc/evan-llm-wiki) | 基于队列驱动的 Markdown 知识编译工具集，辅助智能体持续维护知识库（[阅读原文](https://xdlkc.github.io/2026/04/11/karpathy-llm-wiki-deep-dive/)）。 |
| `skill-dissector` （私有） | 从六个维度剖析其他 Agent Skill 工作机制的分析技能，严格区分实测事实与推测结论。 |
| `AgentForge` （私有） | 规约驱动开发（SDD）技能包，内置结构化需求模板与自动校验脚本。 |
| [`save-and-summary-anything`](https://github.com/xdlkc/save-and-summary-anything) | 网页文章归档工具，自动保存干净的本地 Markdown、媒体素材与结构化摘要。 |
| [`terminal-visual-qa`](https://github.com/xdlkc/terminal-visual-qa) | 面向 macOS 智能体工作流的隔离终端截图验收技能，不打断当前终端操作。 |
| `ai-video-production` （私有） | 多模型协作 AI 短片制作流水线，在生成视频前先行拦截分镜与脚本问题。 |
| `llm-texas-holdem` （私有） | 支持多大模型与 CLI 智能体同桌对战的无限注德州扑克竞技场，附完整对局回放。 |
| `maoxuan` （私有） | 提炼自经典文献的十项智能体分析与决策思维技能包。 |
| `ai-trading-clone` （私有） | 含 SVG 金融图表的策略广场与研报详情静态 React 界面复刻。 |

</details>
