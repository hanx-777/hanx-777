<img alt="Welcome to my profile! — lxw (@hanx-777)" src="./assets/banner-light.svg" width="100%" />

<p align="center">
  <a href="https://openreview.net/forum?id=Cmoq84uVjS"><img src="https://img.shields.io/badge/ICLR_2027-CovRA_(First_Author)-C96442?style=flat-square" alt="ICLR 2027 CovRA" /></a>
  <a href="https://github.com/docling-project/docling/pull/6390"><img src="https://img.shields.io/badge/Contributor-docling_(72k★)-211E1B?style=flat-square&logo=github&logoColor=F6F2EA" alt="Docling Contributor" /></a>
  <a href="https://hanx-777.github.io/research/"><img src="https://img.shields.io/badge/Research_%26_PRs-Portfolio-575046?style=flat-square" alt="Research and PRs" /></a>
  <a href="https://hanx-777.github.io"><img src="https://img.shields.io/badge/blog-hanx--777.github.io-B8863B?style=flat-square&logo=astro&logoColor=F6F2EA" alt="blog" /></a>
</p>

<img alt="Tech wall" src="./assets/techwall-light.svg" width="100%" />

<p align="center"><sub>Hi, I'm <b>lxw</b> — researching <b>PEFT / LoRA rank allocation</b>, shipping <b>root-cause PRs</b> to open-source AI tooling, and building <b>verifiable agent systems</b>.</sub></p>

| Property | Data |
| :-- | :-- |
| **Research** | ![ICLR 2027](https://img.shields.io/badge/-ICLR_2027_First_Author-C96442?style=flat-square) ![PEFT](https://img.shields.io/badge/-PEFT_·_LoRA-211E1B?style=flat-square) ![PyTorch](https://img.shields.io/badge/-PyTorch-575046?style=flat-square&logo=pytorch&logoColor=F6F2EA) ![Patent](https://img.shields.io/badge/-Patent_Filed-B8863B?style=flat-square) |
| **Upstream OSS** | ![Docling](https://img.shields.io/badge/-docling_%236390_MERGED-C96442?style=flat-square&logo=github&logoColor=F6F2EA) ![DeerFlow](https://img.shields.io/badge/-deer--flow_%239946_OPEN-575046?style=flat-square&logo=github&logoColor=F6F2EA) |
| **Systems** | ![Python](https://img.shields.io/badge/-Python-C96442?style=flat-square&logo=python&logoColor=F6F2EA) ![TypeScript](https://img.shields.io/badge/-TypeScript-211E1B?style=flat-square&logo=typescript&logoColor=F6F2EA) ![Next.js](https://img.shields.io/badge/-Next.js-575046?style=flat-square&logo=nextdotjs&logoColor=F6F2EA) ![FTS5 RAG](https://img.shields.io/badge/-SQLite_FTS5_RAG-B8863B?style=flat-square&logo=sqlite&logoColor=F6F2EA) ![Pyodide](https://img.shields.io/badge/-Pyodide_WASM-211E1B?style=flat-square&logo=webassembly&logoColor=F6F2EA) |
| **Verification** | ![Pytest](https://img.shields.io/badge/-Pytest-575046?style=flat-square&logo=pytest&logoColor=F6F2EA) ![Vitest](https://img.shields.io/badge/-Vitest-B8863B?style=flat-square&logo=vitest&logoColor=F6F2EA) ![Playwright](https://img.shields.io/badge/-Playwright-211E1B?style=flat-square&logo=playwright&logoColor=F6F2EA) ![Docker](https://img.shields.io/badge/-Docker-C96442?style=flat-square&logo=docker&logoColor=F6F2EA) |

### Research · 论文发表

| Venue | Paper | Key Findings & Links |
| :-- | :-- | :-- |
| ![ICLR 2027](https://img.shields.io/badge/ICLR_2027-C96442?style=flat-square) | [**CovRA: LoRA Rank Allocation via Conditional Marginal Gain**](https://openreview.net/forum?id=Cmoq84uVjS) | 揭示“参数正交 ≠ 样本响应独立”，用符号拆分响应空间 Schur 补度量条件边际增益；同参数预算下 Llama-3.1 GSM8K **+5.16 pp**、恒定 α/r 消融纯估值增益 **+1.23 pp**（125/128 模块存在显著响应冗余） · [OpenReview](https://openreview.net/forum?id=Cmoq84uVjS) · [机理与代码深挖](https://hanx-777.github.io/posts/covra-iclr-2027/) |

### Upstream Open-Source PRs · 上游社区贡献

| Status | Repository & PR | One line |
| :-- | :-- | :-- |
| ![Merged](https://img.shields.io/badge/MERGED-C96442?style=flat-square) | [**docling-project/docling #6390**](https://github.com/docling-project/docling/pull/6390) *(72k★)* | 对齐 OOXML `CT_OnOff` 规范支持 `<m:borderBox>` 盒式公式转 LaTeX 并补齐 Word/PPTX 测试，10 小时零修改一次合入。 |
| ![Open](https://img.shields.io/badge/OPEN-B8863B?style=flat-square) | [**bytedance/deer-flow #9946**](https://github.com/bytedance/deer-flow/pull/9946) | 修复安全扫描器在 CRLF 换行下未闭合 heredoc 导致后续恶意 shell 代码被跳过的绕过边界（CLA & CI 全绿）。 |

### Verifiable AI Systems · 核心自研系统

| Repo | One line |
| :-- | :-- |
| [**magic**](https://github.com/hanx-777/magic) | 面向编程教育的可验证智能体平台：Pyodide WASM 确定性判题 + FTS5 引用核验 + 108 单测 & 4 E2E。 |
| [**STEMotion**](https://github.com/hanx-777/STEMotion) | 基于学科 Skill 与本地 RAG 的物理力学助学助教与多 Agent 交互实验平台。 |

<details>
<summary>Browser Utilities · Chrome MV3 小工具 (2)</summary>

| Repo | One line |
| :-- | :-- |
| [**PromptQueue**](https://github.com/hanx-777/PromptQueue) | ChatGPT / Gemini / Claude 网页端零后端提示词工作流队列。 |
| [**HiddenFind**](https://github.com/hanx-777/HiddenFind) | 找出 `Ctrl+F` 搜不到的折叠与隐藏 DOM 文本并支持可逆还原。 |

</details>

> 完整论文、PR 解剖与仓库地图：[hanx-777.github.io/research](https://hanx-777.github.io/research/) · [AGENTS.md](./AGENTS.md)

### Technical Writing · 深度笔记

<!-- BLOG-POST-LIST:START -->- [CovRA &lpar;ICLR 2027&rpar; 深度拆解：LoRA 秩分配中的响应重叠、α/r 缩放陷阱与条件边际增益](https://hanx-777.github.io/posts/covra-iclr-2027/) — `2026-12-30`
- [上游 PR 源码解剖：Docling &lpar;#6390&rpar; OOXML 盒式公式解析与 DeerFlow &lpar;#9946&rpar; CRLF 安全扫描绕过](https://hanx-777.github.io/posts/oss-prs-docling-and-deerflow/) — `2026-12-30`
- [从 OpenMAIC 到 MAGIC：用 Pyodide WASM 与可溯源 RAG 构建可验证编程教育智能体](https://hanx-777.github.io/posts/magic-verifiable-ai-education/) — `2026-12-11`
- [零 API Key 纯 DOM 驱动：PromptQueue 与 HiddenFind 浏览器扩展工程实践](https://hanx-777.github.io/posts/zero-backend-chrome-mv3-engineering/) — `2026-12-10`
<!-- BLOG-POST-LIST:END -->

<p align="center">
  <a href="https://hanx-777.github.io"><img src="https://img.shields.io/badge/Site-hanx--777.github.io-C96442?style=for-the-badge&logo=astro&logoColor=F6F2EA" alt="Site" /></a>
  <a href="https://hanx-777.github.io/research/"><img src="https://img.shields.io/badge/Research-%26_PRs-575046?style=for-the-badge" alt="Research and PRs" /></a>
  <a href="https://openreview.net/forum?id=Cmoq84uVjS"><img src="https://img.shields.io/badge/OpenReview-CovRA-211E1B?style=for-the-badge" alt="OpenReview" /></a>
  <a href="https://hanx-777.github.io/rss.xml"><img src="https://img.shields.io/badge/RSS-Feed-B8863B?style=for-the-badge&logo=rss&logoColor=F6F2EA" alt="RSS" /></a>
</p>

<img alt="Contribution snake" src="https://raw.githubusercontent.com/hanx-777/hanx-777/output/github-snake.svg" width="100%" />

<img alt="Build things that can be inspected, executed, and trusted." src="./assets/colophon-light.svg" width="100%" />
