# AGENTS.md — Repository Map for `@hanx-777`

> Curated index of public repositories under [github.com/hanx-777](https://github.com/hanx-777) for developers and coding agents.

## 1. Verifiable AI4Education Platforms

| Repository | Stack | Focus | Key Entry Docs | License |
| --- | --- | --- | --- | --- |
| [`hanx-777/magic`](https://github.com/hanx-777/magic) | Next.js, TypeScript, Pyodide WASM, SQLite FTS5 | CS education platform with deterministic WASM Python judge, `[S#]`/`[E#]` citation verification, and async teacher generation | `README.md`, `PROJECT_OVERVIEW.md`, `docs/product/agent-infrastructure-architecture.md` | MIT |
| [`hanx-777/STEMotion`](https://github.com/hanx-777/STEMotion) | Next.js 16, React 19, TypeScript, TF-IDF RAG | Subject-guided RAG (`skill.yaml`) & multi-agent HTML/SVG/Canvas interactive physics mechanics lab (`XH202620`) | `README.md`, `docs/restructure_migration_summary.md` | MIT |

## 2. Zero-Backend Browser Extensions (Chrome MV3)

| Repository | Stack | Focus | Key Entry Docs |
| --- | --- | --- | --- |
| [`hanx-777/PromptQueue`](https://github.com/hanx-777/PromptQueue) | TypeScript, Vite, Chrome MV3, Shadow DOM | Visible-DOM prompt queue & reusable workflow sidebar for ChatGPT, Gemini, and Claude (no API key or cookies) | `README.md`, `PRIVACY.md` |
| [`hanx-777/HiddenFind`](https://github.com/hanx-777/HiddenFind) | TypeScript, Chrome MV3, Vitest | On-demand `activeTab` hidden/collapsed DOM search with reversible property-level reveal and restore | `README.md`, `PRIVACY.md` |

## 3. Creative Assets & Study Archive

| Repository | Focus | Notes |
| --- | --- | --- |
| [`hanx-777/weiweimei`](https://github.com/hanx-777/weiweimei) | Codex v2 animated desktop pet sprite pack (`9` actions, `16` directions, `8×11` grid) | Rebuilt with alpha-aware Lanczos scaling; source skin credits in `README.md` |
| [`hanx-777/ccnu-dangke-past-exams`](https://github.com/hanx-777/ccnu-dangke-past-exams) | Unofficial CCNU study notes & past exam papers | Public study reference; excluded from homepage pins |

## 4. Blog & Profile Automation

- **Tech Blog**: [`hanx-777/hanx-777.github.io`](https://github.com/hanx-777/hanx-777.github.io) — Astro + Fuwari static blog (`https://hanx-777.github.io`), exporting `/rss.xml`.
- **Profile Sync**: `.github/workflows/blog-post-workflow.yml` pulls `/rss.xml` daily into `README.md`.
