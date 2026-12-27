# 斯坦福 CS329Z · Engineering AI Agents（2026 秋）中文讲义

来源：[cs329z.stanford.edu](https://cs329z.stanford.edu/) · 原课件见日程链接

在线阅读：<https://xbsheng.github.io/stanford-cs329z/>

## 课程笔记

已整理 19 讲，含 17 讲公开课件笔记与 2 场客座录像导读。

**基础与全景**

- [1 · 导论：什么是 Agentic 系统？](docs/notes/lecture-01-intro-agentic-systems.md)
- [2 · 给构建者的 LLM](docs/notes/lecture-02-llms-for-builders.md)

**构建模块**

- [3 · RAG：把证据放进上下文](docs/notes/lecture-03-rag.md)
- [4 · Tool Use：把语言变成动作](docs/notes/lecture-04-tool-use.md)

**框架与设计**

- [5 · 框架与编排：抽象换来了什么](docs/notes/lecture-05-frameworks.md)
- [6 · 设计模式与 Scaffold](docs/notes/lecture-06-design-patterns.md)
- [7 · Agent 记忆：跨会话的连续性](docs/notes/lecture-07-memory.md)

**系统与优化**

- [8 · 多智能体：协调的成本](docs/notes/lecture-08-multi-agent.md)
- [9 · 优化：用数据换行为](docs/notes/lecture-09-optimization.md)

**客座讲座**

- [10 · Terminal-Bench：在终端里考 agent](docs/notes/lecture-10-terminal-bench.md)

**Agent 数据**

- [11 · Agent 数据从哪里来](docs/notes/lecture-11-agent-data.md)
- [12 · 数据选择与质量](docs/notes/lecture-12-data-quality.md)

**评测与基础设施**

- [13 · 评测基础与基准设计](docs/notes/lecture-13-benchmark-design.md)
- [15 · LLM 裁判与评测基础设施](docs/notes/lecture-15-evaluation-infrastructure.md)

**安全与应用**

- [17 · Agent 安全与护栏](docs/notes/lecture-17-agent-safety.md)
- [18 · Coding 与软件工程 Agent](docs/notes/lecture-18-coding-agents.md)
- [19 · 主动型 Agent](docs/notes/lecture-19-proactive-agents.md)

## 精华版

19 讲各有一张 5 分钟速读卡，另有 95 分钟学习路线、系统栈与跨讲对照表：[精华版总览](docs/essence/index.md)。

在线阅读时，顶部可在「详细讲义」与「精华版」之间切换；每一讲的两种版本页一一对应。

## 课程安排

| 讲 | 日期 | 主题 | 材料 |
|---|---|---|---|
| [1](docs/notes/lecture-01-intro-agentic-systems.md) | Wed Sep 23 | Introduction — What Are Agentic Systems? | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf) · [录像](https://youtu.be/DGI4vucR71w) |
| [2](docs/notes/lecture-02-llms-for-builders.md) | Mon Sep 28 | LLMs for Builders | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf) · [录像](https://youtu.be/Vr1NzH8bT44) |
| [3](docs/notes/lecture-03-rag.md) | Wed Sep 30 | Retrieval-Augmented Generation (RAG) | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf) · [录像](https://youtu.be/psLc-46GqY0) |
| [4](docs/notes/lecture-04-tool-use.md) | Mon Oct 5 | Tool Use & Function Calling | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf) · [录像](https://youtu.be/s0S38lz6O7M) |
| [5](docs/notes/lecture-05-frameworks.md) | Wed Oct 7 | Frameworks & Orchestration | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf) · [录像](https://youtu.be/q0Q-Hy8TTps) |
| [6](docs/notes/lecture-06-design-patterns.md) | Mon Oct 12 | Agent Design Patterns & Scaffolds | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf) · [录像](https://youtu.be/JC_pLC5EX_w) |
| [7](docs/notes/lecture-07-memory.md) | Wed Oct 14 | Agent Memory Architectures | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf) · [录像](https://youtu.be/qh5tP6PBZ6U) |
| [8](docs/notes/lecture-08-multi-agent.md) | Mon Oct 19 | Multi-Agent Systems | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf) · [录像](https://youtu.be/TlX_ft_PQIM) |
| [9](docs/notes/lecture-09-optimization.md) | Wed Oct 21 | Optimization | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf) · [录像](https://youtu.be/e_m99aR7_3Q) |
| [10](docs/notes/lecture-10-terminal-bench.md) | Mon Oct 26 | Guest Lecture: Terminal-Bench | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf) · [录像](https://youtu.be/7GW-9ug2nvw) |
| [11](docs/notes/lecture-11-agent-data.md) | Wed Oct 28 | What Data Do Agents Need? | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf) · [录像](https://youtu.be/HbgZFwWj4vY) |
| [12](docs/notes/lecture-12-data-quality.md) | Mon Nov 2 | Data Selection & Quality | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf) · [录像](https://youtu.be/y2cwbmOy12U) |
| [13](docs/notes/lecture-13-benchmark-design.md) | Wed Nov 4 | Evaluation Fundamentals & Benchmark Design | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf) · [录像](https://youtu.be/_iVIugwpiUI) |
| [14](docs/notes/lecture-14-andrew-ng.md) | Mon Nov 9 | Fireside Chat with Andrew Ng | [录像](https://youtu.be/aDHf1r6ZZRA) |
| [15](docs/notes/lecture-15-evaluation-infrastructure.md) | Wed Nov 11 | LLM-as-Judge & Evaluation Infrastructure | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf) · [录像](https://youtu.be/J61-q-mk9y0) |
| [16](docs/notes/lecture-16-swe-bench.md) | Mon Nov 16 | Guest Lecture: SWE-bench | [录像](https://youtu.be/heiGKFgvJvk) |
| [17](docs/notes/lecture-17-agent-safety.md) | Wed Nov 18 | Agent Safety & Guardrails | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf) · [录像](https://youtu.be/svGRZtwuUs4) |
| [18](docs/notes/lecture-18-coding-agents.md) | Mon Nov 30 | Coding & Software Agents | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf) · [录像](https://youtu.be/kx6314HoVPI) |
| [19](docs/notes/lecture-19-proactive-agents.md) | Wed Dec 2 | Proactive Agents | [Slides](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf) · [录像](https://youtu.be/qGPH0rxoBwE) |
| — | Wed Dec 9 | Final Project Demo Day | 课表列出 · 暂无公开材料 |

11 月 9 日 Andrew Ng 炉边谈话与 11 月 16 日 SWE-bench 客座讲座均有录像与中文导读。12 月 9 日 Demo Day 的时间见官方安排，课表未附公开材料。

## 项目结构

```
.
├── docs/
│   ├── .vitepress/
│   │   ├── config.mts          # 站点配置（base、nav、搜索、KaTeX）
│   │   ├── course.ts           # 课程模块与讲次数据，驱动侧栏与表格
│   │   └── theme/              # 主题：品牌色、组件、样式
│   ├── notes/                  # 详细讲义
│   ├── essence/                # 5 分钟速读卡
│   ├── public/images/          # 渲染后的 slide WebP
│   ├── index.md                # 首页
│   └── schedule.md             # 课程日程与截止日期
├── slides/                     # 原始 PDF 课件
├── scripts/
│   ├── render_slides.py        # PDF → WebP
│   ├── make_assets.py          # logo / favicon / OG 图片
│   └── check-docs.mjs          # 构建产物检查
└── .github/workflows/deploy.yml
```

## 说明

- 本站是课程公开材料的中文二次整理，不替代原始课件；公式、数字与引用以 slides 为准。
- 课程材料版权归 Stanford University 与各位讲者所有，本站仅用于学习交流。
- 站点主题、讲义与速读卡由 AI 辅助整理，如有错误欢迎提 issue 或在 GitHub 上直接编辑。
