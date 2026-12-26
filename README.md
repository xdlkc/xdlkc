# Evan Zhang (`@xdlkc`)

English | [简体中文](./README.zh-CN.md)

**AI Agent Infrastructure & Local-First Systems Engineer** · Beijing  
Building local-first AI agent runtimes, an agent-first systems language, and native macOS tools. Previously a Java backend engineer; now mostly working in Rust, Swift, TypeScript, and Python.

[Blog](https://xdlkc.github.io) · [Models Leaderboard](https://xdlkc.github.io/models/) · [AIHOT News](https://xdlkc.github.io/news/) · [wimness@163.com](mailto:wimness@163.com)

## Start here

| What you want to do | Project |
| --- | --- |
| Route model requests locally and inspect traces | [Loom](https://github.com/xdlkc/loom#readme) |
| Hand work between coding agents and verify delivery | [Trestle](https://github.com/xdlkc/trestle#readme) · [Nexus](https://github.com/xdlkc/nexus#readme) |
| Read bilingual web pages or caption a meeting | [Gloss](https://github.com/xdlkc/gloss#readme) · [Verba](https://github.com/xdlkc/verba#readme) |
| Explore Xidian University’s south campus and camera paths in Blender | [Xidian Film](https://github.com/xdlkc/Xidian-Film#readme) |

---

## How the Stack Fits Together

My engineering work focuses on treating **isolation, observability, and verification** as primitives: keeping model credentials inside a single local gateway, separating long-lived task specs and delivery receipts from ephemeral agent sessions, and wrapping workflows in fast native tools.

```mermaid
flowchart TB
  subgraph Control["Specs & Control Plane"]
    T["trestle: Specs & Receipts"] -->|"Structured handoffs"| N["nexus: Agent Control Plane"]
  end

  subgraph Surface["Execution, Native Apps & Eval"]
    FS["freesky: macOS Computer Use"]
    VB["verba: Live Subtitles & Notes"]
    GL["gloss: Bilingual Reader"]
    SL["sillage: Blind Gateway Audit"]
  end

  subgraph Gateway["Local Inference & Traces"]
    L["loom: Local Model Gateway"]
  end

  subgraph Foundation["Language & Governance Substrate"]
    V["vitro: Agent-First Language"]
    LS["lstack: Skills & Governance"]
  end

  N -->|"Desktop control"| FS
  N -->|"Agent inference"| L
  VB -->|"Local inference"| L
  GL -->|"Local inference"| L
  SL -->|"Route verification"| L
  V -.->|"Verifiable substrate"| N
  LS -.->|"Shared rules & hooks"| T
  LS -.->|"Repo guardrails"| N
```

---

## Core Ecosystem

### 01 · Agent Runtime & Language

Local-first foundations for orchestrating coding agents, unifying model inference, and making generated code verifiable.

| Project | Tags | Summary |
| --- | --- | --- |
| [`nexus`](https://github.com/xdlkc/nexus) | `Rust` · `Agent` | Always-on AI agent control plane orchestrating isolated coding workers across chat and GitHub. |
| [`loom`](https://github.com/xdlkc/loom) | `Rust` · `Gateway` | Local-only unified model gateway with built-in trace observability powering downstream apps and agents. |
| [`vitro`](https://github.com/xdlkc/vitro) | `Rust` · `Language` | Agent-first systems programming language built around explicit side effects, contracts, and fast local verification. |

### 02 · Local-First Native Craft

Fast, privacy-respecting macOS and everyday apps that bring AI capabilities smoothly into daily work and family life.

| Project | Tags | Summary |
| --- | --- | --- |
| [`freesky`](https://github.com/xdlkc/freesky) | `Swift` · `macOS` | Native macOS background Computer Use engine giving any AI agent safe, focus-free desktop control. |
| [`verba`](https://github.com/xdlkc/verba) | `Rust` · `macOS` | Local-first macOS live bilingual subtitles and structured meeting notes powered by Loom. |
| [`sprout`](https://github.com/xdlkc/sprout) | `WeChat` · `Rust` | Offline-first baby care journal and multimodal AI companion built for real family life ([Architecture Memo](https://xdlkc.github.io/sprout-agent-harness/)). |

### 03 · Workflows, Verification & Research

Decoupled task verification, reusable agent skills, and empirical methods for auditing models and harnesses.

| Project | Tags | Summary |
| --- | --- | --- |
| [`trestle`](https://github.com/xdlkc/trestle) | `Rust` · `Verification` | Local-first task workbench keeping specs, handoffs, and verification receipts decoupled from codebases. |
| [`lstack`](https://github.com/xdlkc/lstack) | `Skills` · `Workflow` | Reusable Agent Skills and repository governance hooks shared across modern AI coding tools. |
| [`sillage`](https://github.com/xdlkc/sillage) | `Python` · `Eval` | Text fingerprinting and blind model-family verification for auditing unified LLM gateways. |

---

## Featured Writing & Living Boards

Long-form architecture teardowns, field memos, and audio companions are published at **[xdlkc.github.io](https://xdlkc.github.io)** ([blog repository](https://github.com/xdlkc/xdlkc.github.io)).

### Selected Essays

- **[DeepSeek Harness Deep Dive: Two Kernels and 12,293 Commits](https://xdlkc.github.io/deepseek-harness/)** *(ZH, with interactive explorer & audio)* — Commit-backed architectural teardown of DeepSeek Harness.
- **[Sprout Architecture Memo: Offline-First Mini-Program & Stateless Rust Agent Harness](https://xdlkc.github.io/sprout-agent-harness/)** *(ZH, with audio)* — Boundary design between local-first mobile storage and stateless AI agents.
- **[From AGENTS.md to Deterministic Guardrails: High-Throughput Agent Engineering](https://xdlkc.github.io/2026/11/18/all-code-is-slop-agent-harness-pyramid/)** *(ZH, with audio)* — Why prose rules fail at scale and deterministic checks must carry the load.
- **[I Built an "AI Book Attendant" Instead of Letting AI Read for Me](https://xdlkc.github.io/2026/05/11/ai-book-attendant-notebooklm-workflow/)** *(ZH)* — Engineering write-up behind [`notebooklm-workflow`](https://github.com/xdlkc/notebooklm-workflow).
- **[Karpathy's LLM Wiki: From Retrieving Information to Compiling Knowledge](https://xdlkc.github.io/2026/04/11/karpathy-llm-wiki-deep-dive/)** *(ZH)* — Moving from stateless retrieval to persistent Markdown knowledge bases ([`evan-llm-wiki`](https://github.com/xdlkc/evan-llm-wiki)).
- **[Dissecting the OpenClaw Workspace: Soul, Rules, and Tools](https://xdlkc.github.io/2026/02/28/openclaw-agent-architecture-tech-memo/)** *(ZH)* — Comparative reverse-engineering of prompt architecture across Kimi, GLM, and MiniMax.

### Living Boards

- **[Models Leaderboard & Pareto Value Frontier](https://xdlkc.github.io/models/)** — Calibrated model performance and cost-efficiency tracking across reasoning, coding, and agent benchmarks.
- **[AIHOT Multi-Industry News Curator](https://xdlkc.github.io/news/)** — Automated daily engineering and AI industry intelligence board.

---

## Open Source & Upstream

- [`alibaba/ROCK`](https://github.com/alibaba/ROCK) — Upstream contributions on reinforcement learning sandbox environments and agent SDK tooling, paired with [`rock-marketplace`](https://github.com/xdlkc/rock-marketplace).
- [`alibaba/rtp-llm`](https://github.com/alibaba/rtp-llm) — Contributions to Alibaba's high-performance LLM inference engine.

---

<details>
<summary>More 2026 projects (13 public, 10 private)</summary>

### Agent Orchestration & Harbor / ROCK Tooling

| Repository | Description |
| --- | --- |
| [`harness-swarm`](https://github.com/xdlkc/harness-swarm) | Interactive CLI and Codex plugin dispatching 9 coding harnesses into isolated Git worktrees with unified session history. |
| [`shuttle`](https://github.com/xdlkc/shuttle) | Local background daemon routing GitHub issues and PRs to coding agents via a recoverable queue and draft PRs. |
| `mini-codex` *(private)* | Independent Rust coding agent CLI, terminal UI, and native macOS desktop workspace with remote SSH and MCP support. |
| [`rock-marketplace`](https://github.com/xdlkc/rock-marketplace) | Unified Claude Code plugin bundle for ROCK sandboxes, Harbor benchmarks, and agent debugging. |
| [`rock-agents`](https://github.com/xdlkc/rock-agents) | Specialized Claude Code plugins for ROCK Agent SDK workflows and sandbox job debugging. |
| `rock-cli-skills` *(private)* | Standalone `rockcli` skill and reference guide for managing ROCK sandbox instances. |

### Native Apps & Browser Utilities

| Repository | Description |
| --- | --- |
| [`gloss`](https://github.com/xdlkc/gloss) | Lightweight browser extension for layout-preserving bilingual translation and an AI reading & writing sidebar. |
| [`stillpin`](https://github.com/xdlkc/stillpin) | Local macOS region capture, permanent pixel redaction, and floating reference pin utility. |
| [`vestige`](https://github.com/xdlkc/vestige) | Native macOS menu bar clipboard manager with instant global recall, fuzzy search, and local history. |
| [`scribeleaf`](https://github.com/xdlkc/scribeleaf) | Native macOS Markdown editor with live preview, custom themes, and multi-format document export. |

### Skills, Research & Experiments

| Repository | Description |
| --- | --- |
| `SkillHub` *(private)* | Local web registry for cataloging, inspecting, diffing, and syncing skills across 73 coding agents. |
| [`deepseek-harness-explained`](https://github.com/xdlkc/deepseek-harness-explained) | Evidence-backed architectural teardown and keyless session replay of DeepSeek Harness ([Deep Dive](https://xdlkc.github.io/deepseek-harness/)). |
| `uncle-bob-harness` *(private)* | Out-of-tree TypeScript finite-state harness plugin enforcing staged code quality gates. |
| [`notebooklm-workflow`](https://github.com/xdlkc/notebooklm-workflow) | Modular Google NotebookLM automation skills for reading, studio synthesis, and deck QA ([Write-up](https://xdlkc.github.io/2026/05/11/ai-book-attendant-notebooklm-workflow/)). |
| [`evan-llm-wiki`](https://github.com/xdlkc/evan-llm-wiki) | Queue-driven Markdown knowledge compilation toolkit for coding agents ([Deep Dive](https://xdlkc.github.io/2026/04/11/karpathy-llm-wiki-deep-dive/)). |
| `skill-dissector` *(private)* | Six-layer analytical skill that inspects how other Agent Skills work and verifies observed vs inferred behavior. |
| `AgentForge` *(private)* | Spec-Driven Development skill package with structured requirement templates and validation scripts. |
| [`save-and-summary-anything`](https://github.com/xdlkc/save-and-summary-anything) | Web article archiver saving clean local Markdown, media, and structured summaries. |
| [`terminal-visual-qa`](https://github.com/xdlkc/terminal-visual-qa) | Isolated terminal screenshot verification skill for macOS agent workflows. |
| `ai-video-production` *(private)* | Multi-model short-film pipeline engineered to catch storyboard errors before video generation. |
| `llm-texas-holdem` *(private)* | Multi-LLM and CLI-agent No-Limit Texas Hold'em arena with full replay logs. |
| `maoxuan` *(private)* | Ten analytical and strategic thinking skills for AI agents distilled from classic essays. |
| `ai-trading-clone` *(private)* | Static React strategy plaza and research dashboard UI replica with SVG financial charts. |

</details>
