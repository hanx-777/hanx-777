# AGENTS.md — Repository & Research Map for `@hanx-777`

> Curated index of research publications, upstream open-source contributions, and personal repositories under [github.com/hanx-777](https://github.com/hanx-777).

## 1. Research Publications

| Venue | Title | Links |
| --- | --- | --- |
| ICLR 2027 (Main) | **CovRA: LoRA Rank Allocation via Conditional Marginal Gain** | [OpenReview](https://openreview.net/forum?id=Cmoq84uVjS) · [Blog Deep-Dive](https://hanx-777.github.io/posts/covra-iclr-2027/) · Code (releasing upon publication) |

## 2. Upstream Open-Source Contributions

| Repository | PR | Status | Summary |
| --- | --- | --- | --- |
| `docling-project/docling` | [#6390](https://github.com/docling-project/docling/pull/6390) | Merged (`2026-12-30`) | Convert OOXML `<m:borderBox>` boxed equations to LaTeX in `docling/backend/docx/latex/omml.py` with Word & PPTX tests |
| `bytedance/deer-flow` | [#9946](https://github.com/bytedance/deer-flow/pull/9946) | Open (CI green) | Close CRLF heredocs in `skillscan/orchestrator.py` before scanning following shell code, with parametrized LF/CRLF tests |

## 3. Verifiable AI4Education Platforms

| Repository | Stack | Focus | Key Entry Docs | License |
| --- | --- | --- | --- | --- |
| [`hanx-777/magic`](https://github.com/hanx-777/magic) | Next.js, TypeScript, Pyodide WASM, SQLite FTS5 | CS education platform with deterministic WASM Python judge, `[S#]`/`[E#]` citation verification, and async teacher generation | `README.md`, `PROJECT_OVERVIEW.md`, `docs/product/agent-infrastructure-architecture.md` | MIT |
| [`hanx-777/STEMotion`](https://github.com/hanx-777/STEMotion) | Next.js 16, React 19, TypeScript, TF-IDF RAG | Subject-guided RAG (`skill.yaml`) & multi-agent HTML/SVG/Canvas interactive physics mechanics lab (`XH202620`) | `README.md`, `docs/restructure_migration_summary.md` | MIT |

## 4. Zero-Backend Browser Extensions (Chrome MV3)

| Repository | Stack | Focus | Key Entry Docs |
| --- | --- | --- | --- |
| [`hanx-777/PromptQueue`](https://github.com/hanx-777/PromptQueue) | TypeScript, Vite, Chrome MV3, Shadow DOM | Visible-DOM prompt queue & reusable workflow sidebar for ChatGPT, Gemini, and Claude (no API key or cookies) | `README.md`, `PRIVACY.md` |
| [`hanx-777/HiddenFind`](https://github.com/hanx-777/HiddenFind) | TypeScript, Chrome MV3, Vitest | On-demand `activeTab` hidden/collapsed DOM search with reversible property-level reveal and restore | `README.md`, `PRIVACY.md` |

## 5. Creative Assets & Study Archive

| Repository | Focus | Notes |
| --- | --- | --- |
| [`hanx-777/weiweimei`](https://github.com/hanx-777/weiweimei) | Codex v2 animated desktop pet sprite pack (`9` actions, `16` directions, `8×11` grid) | Rebuilt with alpha-aware Lanczos scaling; source skin credits in `README.md` |
| [`hanx-777/ccnu-dangke-past-exams`](https://github.com/hanx-777/ccnu-dangke-past-exams) | Unofficial CCNU study notes & past exam papers | Public study reference; excluded from homepage pins |

## 6. Blog & Profile Automation

- **Tech Blog**: [`hanx-777/hanx-777.github.io`](https://github.com/hanx-777/hanx-777.github.io) — Astro + Fuwari static blog (`https://hanx-777.github.io`), with `/research/` portfolio page and `/rss.xml`.
- **Profile Sync**: `.github/workflows/blog-post-workflow.yml` pulls `/rss.xml` daily into `README.md`.
