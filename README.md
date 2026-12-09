# Observatório de Escolas

**English** | [Português](README.pt-BR.md)

**An end-to-end Microsoft Fabric project on public Brazilian education data: from raw government files to a semantic model that a report, an AI agent and an ML notebook all read from.**

Microsoft Fabric · Lakehouse (PySpark) · Warehouse (T-SQL) · Direct Lake semantic model · Power BI · Fabric data agent · Semantic Link

> 🚧 **Work in progress.** Setup is done (Git integration, protected `main`, Fabric workspace linked to this repo) and the first milestone has started. The [roadmap](#roadmap) shows what is built and what is next. This README describes the target design and is updated as each milestone lands.

## The question

**Which schools deliver more learning than their socioeconomic context predicts, and what sets them apart?**

It is a "positive deviance" question. Raw rankings mostly reward schools that serve wealthier students; the useful signal is the gap between the result a school gets and the result its context would predict. That gap is the residual of a regression, so the question needs ML, and it needs a model people can trust before anyone reads the residual.

## Who it is for

| Audience | What they decide with it |
|---|---|
| State education department manager | Where to intervene first, and which schools to learn from |
| Public-policy analyst | Why some schools outperform, and whether what works there can be replicated in a different context |

## Architecture

```mermaid
flowchart LR
  subgraph Sources
    INEP[INEP: School Census,<br/>IDEB and INSE by school]
    IBGE[IBGE: municipalities API]
  end
  subgraph Lakehouse
    Bronze[Bronze<br/>files as they came]
    Silver[Silver<br/>typed Delta tables]
  end
  subgraph Warehouse
    Gold[Gold<br/>star schema]
    QA[QA tests<br/>fail the pipeline]
  end
  Model[Semantic model<br/>Direct Lake, TMDL in Git]
  Report[Report]
  Agent[Fabric data agent]
  ML[Semantic Link notebook<br/>regression]

  INEP --> Bronze --> Silver --> Gold
  IBGE --> Silver
  Gold --> QA
  Gold --> Model
  Model --> Report
  Model --> Agent
  Model --> ML
  ML -. residual .-> Gold
```

The semantic model is the center: one definition per metric, every measure described, row-level security by state. The report, the agent and the ML notebook all consume that same contract, so a number means the same thing wherever it shows up. The regression's residual ("above or below expected") goes back to the gold layer and appears in the report like any other measure.

| Layer | Item | Convention |
|---|---|---|
| Bronze | `lh_observatorio`, `Files/bronze/<source>/<edition>/` | Immutable; each load logged |
| Silver | `silver_*` Delta tables | PySpark; idempotent loads with `replaceWhere` per edition |
| Gold | `wh_observatorio`, schemas `gold` and `qa` | Star schema loaded by `gold.sp_carga @edicao`; `qa.sp_testes` throws on a critical failure |
| Orchestration | `pl_bronze`, `pl_orquestracao` | Parameterized by edition |
| Model | Direct Lake semantic model | Every measure described; RLS by state; versioned as TMDL |
| Consumption | Report, data agent, Semantic Link notebook | Descriptive visual titles, because the agent reads them |

**Grain.** `gold.fato_ideb`: school × stage × edition. `gold.fato_escola_edicao`: school × edition (infrastructure, enrollment, socioeconomic level). Dimensions: school, municipality, stage, edition.

## Roadmap

| | Milestone | Done when |
|---|---|---|
| ✅ | **Setup**: repo, branch protection, Fabric workspace synced to `dev` | Workspace items commit to this repo |
| 🔄 | **1. Foundation**: bronze and silver for the 2023 edition | Typed Delta tables, no duplicate school codes |
| ⬜ | **2. Gold and quality**: star schema, T-SQL load, data tests, orchestrated pipeline | A scheduled pipeline that fails when a critical test fails |
| ⬜ | **3. Model and report**: Direct Lake model, RLS, report, dev → prod deployment pipeline | Model in TMDL, report published |
| ⬜ | **4. Agent**: Fabric data agent, 20-question test set before and after Prep for AI | Accuracy measured both times, error types logged |
| ⬜ | **5. ML**: regression of IDEB on socioeconomic level and infrastructure, via Semantic Link | "Above expected" page in the report, answerable by the agent |

Milestone 4 is the point of the project: the agent's accuracy on the same questions, before and after the semantic model is prepared for AI (descriptions, synonyms, instructions, verified answers). The bet is that the bottleneck for AI on data is the quality of the model, not the agent, and this measures it.

## Design decisions

- **Vertical slice first.** The 2023 edition goes from source to report before 2021 and 2025 enter through the pipeline. The 2025 School Census changed structure (the microdata was split into tables), which makes it a real schema-drift exercise.
- **Every load is idempotent.** Git integration stores item definitions, never data, so any environment must be rebuildable from the source by rerunning the pipeline.
- **Tests stop the pipeline.** Uniqueness, nulls, referential integrity and value ranges are written to a results table; a critical failure throws, and nothing downstream refreshes.
- **The report is designed with the agent in mind.** The data agent uses visual metadata to ground its answers, so visual titles are written as descriptions, not labels.
- **The public portfolio doesn't depend on a live capacity.** The case is shown through this README, screenshots and an Import-mode copy of the report, so it stays up when the Fabric capacity is paused.

Decisions and their reasons are logged in [`docs/decisoes.md`](docs/decisoes.md) (in Portuguese).

## Data

All sources are public: [INEP](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos) (School Census microdata, IDEB by school, INSE socioeconomic indicator by school) and the [IBGE localities API](https://servicodados.ibge.gov.br/api/docs/localidades). No personal data is used; the grain stops at the school.

## Repository

```
fabric/            Fabric items synced by Git integration (definitions only, never data)
docs/decisoes.md   scope and technical decision log
CLAUDE.md          project rules, for people and for the agent
```

**Git flow.** `main` is protected and only receives a pull request at the end of each milestone. `dev` is the default branch and is linked to the development workspace. Work happens on short `feat/*` and `docs/*` branches merged into `dev` by pull request, with conventional commits.
