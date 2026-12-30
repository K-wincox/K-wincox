<div align="center">
  <img src="assets/banner.svg" alt="Weikang Kong — AI for Biology, multimodal protein design, and scientific evaluation" width="100%">
</div>

<h3 align="center">Hi, I'm Weikang Kong (孔维康) 👋</h3>

<p align="center">
  <strong>Direct PhD student in Pathogen Biology</strong><br>
  Peking Union Medical College × Changping Laboratory<br>
  <em>AI for Biology · Multimodal Protein Design · Scientific Evaluation</em>
</p>

<p align="center">
  <a href="https://k-wincox.github.io/"><img src="https://img.shields.io/badge/Website-k--wincox.github.io-087366?style=flat-square&logo=Google-Chrome&logoColor=white" alt="Personal website"></a>
  <a href="https://github.com/K-wincox/PaperEvidence"><img src="https://img.shields.io/badge/Project-Paper%20Evidence-26394F?style=flat-square&logo=GitHub&logoColor=white" alt="Paper Evidence repository"></a>
  <a href="https://k-wincox.github.io/paper-evidence/"><img src="https://img.shields.io/badge/Live%20demo-Paper%20Evidence-087366?style=flat-square&logo=Read-the-Docs&logoColor=white" alt="Paper Evidence live demo"></a>
  <a href="https://github.com/K-wincox/LabBuddy"><img src="https://img.shields.io/badge/Open%20source-LabBuddy-D77842?style=flat-square&logo=Flutter&logoColor=white" alt="LabBuddy"></a>
</p>

---

## About

I work at the intersection of **wet-lab biology, multimodal protein modeling, and scientific evaluation**. My research focuses on **unknown pathogen receptor discovery** and **multimodal protein design**.

I like turning messy research steps into small, evidence-first systems: tools that keep provenance visible, benchmarks that separate retrieval from evidence judgment, and workflows that make the next analysis easier to reproduce. Unpublished research stays private while it is in progress; the projects below are public-safe tools, demos, and engineering overviews.

## Public research projects

### Paper Evidence · scientific evaluation

A compact biomedical evaluation pilot that separates **figure retrieval**, **source attribution**, **claim verification**, and **deterministic replay**.

- **Scope:** 84 unique PMIDs → 30 papers → 24 caption-bearing papers → 122 figure units
- **Benchmark:** 46 figure-location queries + 14 paired evidence-judgment items
- **Signal:** BM25 improves top-1 figure retrieval from `28/46` to `38/46`; includes a 0–2 rubric, counterexamples, and a Python replay script
- **Stack:** `Python` · `BM25` · `JavaScript` · `JSON / CSV`
- **Links:** [Live demo](https://k-wincox.github.io/paper-evidence/) · [Source & replay](https://github.com/K-wincox/PaperEvidence)

<p align="center">
  <a href="https://k-wincox.github.io/paper-evidence/"><img src="https://raw.githubusercontent.com/K-wincox/PaperEvidence/main/preview.png" alt="Paper Evidence interactive demo" width="760"></a>
</p>

### LabBuddy · wet-lab software

A local-first mobile companion for wet-lab researchers, built around the high-frequency moments at the bench: protocols, timers, calculations, inventory, notes, and experiment records.

- **Workflow:** protocol library → scaled reagent amounts → bench schedule → parallel timers → experiment record → shareable result card
- **Platforms:** native `SwiftUI` iOS prototype + `Flutter` Android client
- **Engineering:** local-first data, JSON backup/restore, OCR-assisted protocol drafts, low-stock inventory warnings
- **Release:** public `v1.0.1` with Android APK and iOS prototype package
- **Links:** [GitHub](https://github.com/K-wincox/LabBuddy) · [Release v1.0.1](https://github.com/K-wincox/LabBuddy/releases/tag/v1.0.1)

### BioWorkflowHub · research workflow infrastructure

A registry-driven bioinformatics workflow hub built around reproducible contracts, validation, provenance, and AI-assisted execution.

- **Workflows:** 7 `Snakemake` / `Python` pipelines — phylogenetic tree, pairwise alignment, multiple alignment, NCBI genome acquisition, RNA-seq alignment, prokaryotic genome annotation, and protein functional annotation
- **Support:** 11 plotting templates, 9 validation cases, capability registry, versioned manifests, run logs, warnings, and deterministic checks
- **Engineering:** input/config validation, immutable runs, failure records, toolchain readiness checks, and contract-based execution
- **Stack:** `Python` · `Snakemake` · `YAML / JSON` · `pytest`
- **Overview:** [Public-safe architecture overview](https://github.com/K-wincox/BioWorkflowHub-Overview)
- **Status:** full engineering source remains private while in progress

## Interactive demos

Public-safe front-end prototypes built with illustrative data only:

- **Bio4Science Loop** — [Open demo](https://k-wincox.github.io/bio4science/) — raw observation → QC → workflow plan → evidence judgment → next experiment.
- **MagicMirror** — [Open demo](https://k-wincox.github.io/magicmirror/) — AI-first wardrobe concept with scenarios, sample garments, explainable recommendations, and feedback.
- **Kawen OS** — [Open demo](https://k-wincox.github.io/kawen/) — continuity-first personal AI OS concept: Daily Situation Board, agent work, decision queue, and night closeout.

> These demos use synthetic examples only. They do not include personal photos, private memories, real wardrobes, or unpublished research data.

## How I build with AI

I use **Codex** as a daily implementation partner for code generation, refactoring, testing, and repository hygiene, and use **Claude** for planning convergence and review. Scientific claims, experimental context, and final judgment stay under human review.

- **Small verifiable loops:** schema → deterministic checks → tests → clear review gate.
- **Evidence before intuition:** preserve sources, status, and uncertainty; do not turn missing evidence into a negative label.
- **AI as leverage, not authority:** use agents to accelerate implementation while keeping provenance and approval boundaries explicit.
- **Tooling follows the task:** Python/R/PyTorch for analysis and modeling; SwiftUI/Flutter/Go/TypeScript when a research workflow needs an interface.

## Toolbox

| Area | Things I use |
| --- | --- |
| **Languages & ML** | `Python` · `R` · `PyTorch` · `PyTorch DDP` · `scikit-learn` · `Linux` · `Git` |
| **Protein & structure** | `AlphaFold 3` · `ESMFold2` · `ProteinMPNN` · `RFdiffusion3` · `MMseqs2` · `Foldseek` · `PyRosetta` · `FoldX` · `PyMOL` · `PDB / UniProt` |
| **Agents & workflows** | `Codex` · `Claude Code` · `MCP` · `Snakemake` · multi-agent task isolation · human-in-the-loop review · deterministic verifiers |
| **Product engineering** | `TypeScript` · `SwiftUI` · `Flutter` · `Go` · `Next.js` · `PostgreSQL` · `SQLite` · `Cloudflare Workers` |

## Links

- [Personal site](https://k-wincox.github.io/)
- [Paper Evidence · live demo](https://k-wincox.github.io/paper-evidence/)
- [Paper Evidence · source and replay](https://github.com/K-wincox/PaperEvidence)
- [LabBuddy · open source](https://github.com/K-wincox/LabBuddy)
- [BioWorkflowHub · public overview](https://github.com/K-wincox/BioWorkflowHub-Overview)
- [Bio4Science Loop · demo](https://k-wincox.github.io/bio4science/)
- [MagicMirror · demo](https://k-wincox.github.io/magicmirror/)
- [Kawen OS · demo](https://k-wincox.github.io/kawen/)
- [GitHub](https://github.com/K-wincox)

> Only public-safe tools, demos, and project summaries are listed here. Unpublished research remains private.
