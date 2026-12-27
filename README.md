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
  <a href="https://k-wincox.github.io/projects/"><img src="https://img.shields.io/badge/Atlas-22%20projects-19343D?style=flat-square&logo=BookStack&logoColor=white" alt="22 project atlas"></a>
  <a href="https://k-wincox.github.io/paper-evidence/"><img src="https://img.shields.io/badge/Live%20demo-Paper%20Evidence-26394F?style=flat-square&logo=Read-the-Docs&logoColor=white" alt="Paper Evidence demo"></a>
  <a href="https://github.com/K-wincox/LabBuddy"><img src="https://img.shields.io/badge/Open%20source-LabBuddy-D77842?style=flat-square&logo=Flutter&logoColor=white" alt="LabBuddy"></a>
</p>

---

## The short version

I work at the boundary of **wet-lab biology, multimodal protein modeling, and scientific evaluation**. My research focuses on **unknown pathogen receptor discovery** and **multimodal protein design**, but one design pattern runs through everything I build: *make evidence traceable, make failure visible, and make the next iteration cheaper than the last.*

I have built **22 independent projects**: **10** AI4Bio / scientific-software projects, **4** agent and research-infrastructure systems, and **8** applied AI / product builds. A selected set is public or demo-ready; several research repositories remain private until their science or data boundaries are safe to publish.

## What I bring

- **Biology depth + builder instinct** — I can move from primer design and PCR to structure analysis, data auditing, model training, and a working CLI without stopping at a handoff.
- **Evaluation as a product** — I design tasks, answerability gates, 0–2 rubrics, counterexamples, source-disjoint splits, and deterministic verifiers, not just a single accuracy number.
- **Evidence-grade data quality** — I separate positives from unlabeled backgrounds, preserve `unknown`, and test homology or source leakage before trusting a score.
- **End-to-end prototyping** — I use Codex as a daily coding partner to turn messy research protocols into small runnable systems with tests, logs, and human review gates; then I inspect the output rather than trusting the first draft.

## Selected work

| Project | What it is | Signature evidence |
| --- | --- | --- |
| **[Paper Evidence](https://k-wincox.github.io/paper-evidence/)** | Figure-retrieval and evidence-judgment benchmark with a deterministic replay | 46 figure queries · 14 paired judgments · 122 figures · [live demo](https://k-wincox.github.io/paper-evidence/) |
| **FindReceptor / ReceptorForge** | Structure-informed viral receptor discovery, generative binder design, and wet-lab loop | 7 workstreams · 43 candidate receptors · two-round PCR loop · *private research* |
| **ViRBind** | Pan-virus receptor-recognition framework with explicit evidence tiers | 1,913 records · 1,049 positives / 864 unlabeled · 59 papers + 45 PDB audited |
| **ProteinDesign** | Multimodal protein data audit and ProtTeX × Prompteina adapter training | 307,536 audited · 248,726 unique sequences · 9.44M adapters · homology-aware evaluation |
| **AsymIF** | Structural interface comparison with evidence fusion and explicit unknowns | 8 families · 42 PDB structures · 119 pairs · 102 unknowns · 72 tests |
| **BioWorkflowHub** | Registry-driven bioinformatics workflows with logs, manifests, and validation | 7 workflows · 11 plotting templates · 9 validation cases |
| **[LabBuddy](https://github.com/K-wincox/LabBuddy)** | Local-first wet-lab companion: protocols, timers, calculations, inventory, OCR notes | [Public v1.0.1](https://github.com/K-wincox/LabBuddy/releases/tag/v1.0.1) · Android APK + iOS prototype |
| **Kawen OS** | Continuity-first personal digital twin / chief-of-staff with human approval boundaries | TypeScript + SQLite · web dashboard + Feishu bridge · 29 test files · *private* |
| **RoomDesign / MagicMirror** | Applied-AI product engineering: 3D room design and multi-client wardrobe assistant | Next.js + R3F; SwiftUI + Go + PWA + Flutter |

## Project map · 22 independent projects

| Track | Count | Projects |
| --- | ---: | --- |
| **AI4Bio & scientific software** | 10 | FindReceptor / ReceptorForge · ViRBind · PPI-LLM / Paper Evidence · ProteinDesign · AsymIF · FaceBind · batcov · AF3StructFlow · BioWorkflowHub · Co-Scientist-agent |
| **Agent & research infrastructure** | 4 | Kawen OS · ScholarFlow · Orca · Obsidian Web Import Agent |
| **Applied AI & product engineering** | 8 | LabBuddy · MagicMirror · RoomDesign · Sweet-Home-Chef / 雪泥厨房 · Xueni Space / 雪泥-网站 · AIFilm · VibeMotionDesign · WealthOS |
| **Total** | **22** | **[Full Project Atlas →](https://github.com/K-wincox/K-wincox/blob/main/PROJECTS.md)** · **[Web version →](https://k-wincox.github.io/projects/)** |

> Counted by **main project line**, not duplicated subdirectories. `FindReceptor` contains seven workstreams and counts as one platform; `AsymIF` is listed separately because it is maintained as a standalone CLI/evaluation tool. Third-party reference repos, empty workspaces, and internal templates are excluded.

## How I work

1. **Evidence before intuition.** A confident answer is not enough; the claim has to point to a source, a measurement, or a test.
2. **Reproducible by default.** If a result matters, it gets a script, a manifest, a test, or a replay path.
3. **Human review is a feature.** Good systems make uncertainty, authorization, and risky actions explicit rather than hiding them behind autonomy.
4. **Small loop, real artifact.** I prefer a narrow workflow that actually runs over a broad architecture that only sounds complete.

## Toolbox

| Area | Things I use |
| --- | --- |
| **Languages & ML** | `Python` · `R` · `PyTorch` · `PyTorch DDP` · `scikit-learn` · `Linux` · `Git` |
| **Protein & structure** | `AlphaFold 3` · `ESMFold2` · `ProtTeX / Prompteina` · `RFdiffusion3` · `ProteinMPNN` · `MMseqs2` · `Foldseek` · `PyRosetta` · `FoldX` · `PyMOL` · `PDB / UniProt` |
| **Agents & workflows** | `Codex` · `MCP` · `Snakemake` · multi-agent task isolation · human-in-the-loop review · deterministic verifiers |
| **Product engineering** | `TypeScript` · `SwiftUI` · `Flutter` · `Go` · `Next.js` · `PostgreSQL` · `SQLite` · `Cloudflare Workers` |

## Now

- Turning biomedical evidence evaluation into a reusable **verifier-first agent benchmark**.
- Studying **leakage-aware evaluation and training** for multimodal protein models.
- Building **Kawen OS** as a continuity-first personal agent system with explicit authority boundaries.
- Open to research internships in **AI4Science, LLM for Science, AI4Bio, protein design, and scientific benchmarking**.

<p align="center">
  <a href="https://k-wincox.github.io/">🌐 Personal site</a> ·
  <a href="https://k-wincox.github.io/projects/">🗂️ 22-project atlas</a> ·
  <a href="https://k-wincox.github.io/paper-evidence/">🧪 Paper Evidence</a> ·
  <a href="https://github.com/K-wincox">💻 GitHub</a>
</p>
