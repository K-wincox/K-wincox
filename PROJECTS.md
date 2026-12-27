# Project Atlas · Weikang Kong (孔维康)

**22 independent projects across AI4Bio, agent/research infrastructure, and applied AI products.**

Last updated: 2026-12-27

I build systems that make research easier to verify—from wet-lab observations and structural evidence to benchmarks, agents, and products people can actually use.

This atlas counts **main project lines**, not duplicated subdirectories. `FindReceptor` is counted as one research platform even though it contains seven workstreams; `AsymIF` is listed separately because it is maintained as a standalone CLI and evaluation tool. Third-party reference repositories, empty workspaces, and internal templates are excluded.

| Track | Count | Scope |
| --- | ---: | --- |
| AI4Bio & Scientific Software | 10 | Receptor discovery, protein design, scientific evaluation, structural interfaces, workflow automation |
| Agent & Research Infrastructure | 4 | Personal continuity OS, literature-to-publishing pipeline, collaboration protocols, traceable knowledge capture |
| Applied AI & Product Engineering | 8 | Wet-lab mobile tools, wardrobe AI, 3D room design, family apps, creative pipelines, personal finance OS |
| **Total** | **22** | **10 research + 4 infrastructure + 8 products** |

> Only public-safe summaries are published here. Several research and personal repositories remain private because they contain unpublished science or personal data. A walkthrough can be arranged on request.

## AI4Bio & Scientific Software · 10

| # | Project | What it does | Evidence / scale | Access |
| --- | --- | --- | --- | --- |
| 01 | **FindReceptor / ReceptorForge**<br>病毒受体发现与生成式蛋白设计平台 | Structure-informed viral receptor discovery and generative protein design, linking sequence/structure triage, interface mimicry, genome-wide receptor retrieval, binder design, and a wet-lab validation loop. | 7 workstreams · 43 candidate receptors · two-round PCR loop | Private repository |
| 02 | **ViRBind**<br>泛病毒受体识别与证据分级框架 | A pan-virus receptor-recognition research framework that keeps experimental evidence, literature claims, unlabeled backgrounds, and host-range hypotheses in explicitly different evidence tiers. | 1,913 records · 1,049 positives / 864 unlabeled · 59 papers + 45 PDB audited | Research build |
| 03 | **PPI-LLM / Paper Evidence**<br>生物医学图注检索与证据判读评测 | A compact evaluation pilot that separates evidence retrieval, source attribution, claim verification, and abstention—then makes every score replayable. | 46 figure queries · 14 paired judgments · 122 figures from 24 papers · BM25 28/46 → 38/46 | [Public live demo](https://k-wincox.github.io/paper-evidence/) |
| 04 | **ProteinDesign / ProtTeX × Prompteina**<br>多模态蛋白数据审计与结构模型适配 | Sequence–structure–function auditing, homology-leakage checks, and dual-adapter training for multimodal protein representation and structure generation. | 307,536 audited · 248,726 unique sequences · 9.44M adapters · Cα lDDT 0.262 → 0.501 | Research in progress |
| 05 | **AsymIF**<br>蛋白界面比较、证据融合与确定性校验 | A CLI and offline report for comparing protein interfaces without collapsing geometry, contacts, energy, and literature evidence into one uncalibrated score. | 8 families · 42 structures · 119 pairs · 102 unknowns · 72 tests | Standalone tool build |
| 06 | **FaceBind**<br>跨物种 RBD–ACE2 结合与溢出风险建模 | A structure-first modeling effort for cross-species sarbecovirus RBD–ACE2 binding, built around explicit technical gates, curated experimental structures, and falsifiable modeling assumptions. | 470 experimental ACE2 structures · 17 core scripts · two technical gates | Research in progress |
| 07 | **batcov**<br>中华菊头蝠 ACE2 多样性与进化分析 | A reproducible analysis workspace for ACE2 recombination, positive selection, phylogeny, RAISE interface scoring, and publication-ready figures. | GARD/MEME · ACE2–RBD phylogeny · RAISE scoring | Research project |
| 08 | **AF3StructFlow**<br>AlphaFold 3 批量工作流与模板复合物管线 | A reproducible AlphaFold 3 orchestration layer covering MSA, inference, template-only complex generation, multi-seed clustering, and result screening. | Batch MSA + AF3 inference · template-only complexes · multi-seed clustering | Local research workflow |
| 09 | **BioWorkflowHub**<br>可追踪的生信工作流与绘图模板中心 | A registry-driven workflow hub that keeps code, configuration, validation evidence, logs, warnings, and manifests together. | 7 workflows · 11 plotting templates · 9 validation cases | Private repository |
| 10 | **Co-Scientist-agent**<br>七靶点多 Agent 蛋白设计工作台 | A multi-agent design workbench with per-target briefs, isolated task workspaces, independent review, and an auditable record of candidate decisions. | 7 specialist target agents · 100-candidate package · independent review trail | Private repository |

## Agent & Research Infrastructure · 4

| # | Project | What it does | Evidence / scale | Access |
| --- | --- | --- | --- | --- |
| 11 | **Kawen OS**<br>连续性优先的个人数字分身与 Agent 操作系统 | A continuity-first personal AI operating system: memory, daily situation board, decision queues, night closeout, and explicit human approval boundaries. | TypeScript + SQLite core · web dashboard + Feishu bridge · 29 test files | Private repository |
| 12 | **ScholarFlow**<br>从文献发现到精读、证据与发表的科研流水线 | A research knowledge system connecting daily literature discovery, Zotero, Obsidian reviews, evidence notes, and human-reviewed publishing. | Daily discovery · Zotero → Obsidian · reviewed publishing | Local research system |
| 13 | **Orca**<br>个人 AI 协作协议、技能与 Harness 路由层 | A personal AI collaboration layer that separates human, shared, and AI artifacts, routes long-running work across tools, and keeps reusable research skills. | Skills + harness routing · human/shared/AI layers · reusable task templates | Local collaboration infrastructure |
| 14 | **Obsidian Web Import Agent**<br>可追溯网页到 Obsidian 的本地整理 Agent | A local, resumable web-to-Obsidian agent with URL routing, metadata extraction, deduplication, failure logs, source links, and unit tests. | Resumable runs · provenance + failure logs · unit tests | Local utility |

## Applied AI & Product Engineering · 8

| # | Project | What it does | Evidence / scale | Access |
| --- | --- | --- | --- | --- |
| 15 | **LabBuddy**<br>面向湿实验研究者的本地优先移动工作台 | A local-first wet-lab companion for protocols, daily bench scheduling, parallel timers, dilution calculators, inventory, OCR notes, and shareable result cards. | Public v1.0.1 · Android APK + iOS prototype · SwiftUI + Flutter | [Public v1.0.1](https://github.com/K-wincox/LabBuddy) |
| 16 | **MagicMirror**<br>AI 优先的数字衣柜与每日穿搭助手 | An AI-first wardrobe and outfit assistant across a native SwiftUI client, Go API, PWA, and Flutter client, focused on recommendation quality before photoreal try-on. | SwiftUI + Go API · Web PWA + Flutter · multi-client recommendation loop | Private repository |
| 17 | **RoomDesign**<br>户型图到 3D 白模与 AI 装修效果图 MVP | An upload-to-3D-to-render workflow built around a structured room schema rather than images alone: editable white model, furniture, cameras, versions, and A/B renders. | Next.js 15 + R3F · structured 3D scene schema · OpenAI/mock providers | Runnable MVP |
| 18 | **Sweet-Home-Chef / 雪泥厨房**<br>双人家庭菜谱、点餐与采购微信小程序 | A private two-person WeChat mini program covering recipes, meal orders, inventory deduction, restocking, notifications, nutrition estimates, and a meal calendar. | 64 test files · role/guest permissions · recipe → order → inventory loop | Private repository |
| 19 | **Xueni Space / 雪泥-网站**<br>双人故事、小游戏与塔罗的个人网站 | A shared personal web space with collaborative stories, couple mini-games, and an integrated 3D tarot experience, deployed through Cloudflare Workers/Pages. | Shared story space · couple games + tarot · Cloudflare deployment | Personal web build |
| 20 | **AIFilm**<br>AI 影视预演与写实人物生产线 | An AI film production workspace spanning storyboards, Blender white-model previz, ComfyUI pipelines, voice/music tests, lip-sync experiments, and review artifacts. | 15.5s white-model previz · ComfyUI + Blender · voice/music/lip tests | Active production pipeline |
| 21 | **VibeMotionDesign**<br>可读、可复用的设计动效生产系统 | A reusable design-and-motion system with Remotion components, scene schemas, adapter templates, and human-reviewed render loops. | Remotion kit · scene schema · render + review loop | Local design system |
| 22 | **WealthOS**<br>本地优先的个人财务、资产与决策操作系统 | A local-first personal wealth system with an import pipeline, warehouse, budgets, portfolio views, market signals, monthly reports, and explicit data boundaries. | Multi-source warehouse · budgets/portfolio/market dashboards · local-first | Local system |

## What I can own end to end

- **Research problem shaping**: turn an ambiguous biological question into evidence tiers, falsifiable assumptions, and an executable plan.
- **Scientific evaluation**: design verifiable tasks, source-disjoint splits, 0–2 rubrics, counterexamples, and deterministic replay checks.
- **Data quality and leakage auditing**: separate positives from unlabeled backgrounds, preserve `unknown`, and test homology overlap instead of trusting random splits.
- **Multimodal protein modeling**: sequence–structure–function auditing, adapter training, structural comparison, and error analysis with PyTorch, AlphaFold 3, MMseqs2, Foldseek, PyRosetta, and PyMOL.
- **Agentic research engineering**: turn protocols into runnable systems with explicit provenance, human review gates, and reusable skills; I use Codex daily to move from idea to working prototype.

## Public entry points

- Personal site: https://k-wincox.github.io/
- Paper Evidence live demo: https://k-wincox.github.io/paper-evidence/
- LabBuddy (open source): https://github.com/K-wincox/LabBuddy
- Project Atlas web view: https://k-wincox.github.io/projects/

## Incubating — not counted in the 22

- **GEABind** — sequence-only cross-species ACE2 binding/poised-risk model design and data acquisition scripts.
- **Denovo-Protein-Binder** — reusable target-intake → generation → refolding → interface-evaluation pipeline contract.
- **BioSpace / WetLab** — research workspace templates for reproducible analysis and wet-lab records.
- **DeepSeek Harness lab** — local plugin, SuperAgent, and agent-orchestration experiments.

---

Built with a bias toward **evidence, reproducibility, and small systems that people can actually use**.
