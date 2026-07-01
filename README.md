# dbt-ai-guide

**From Fragmented Data to Governed BI**

A **prompt library + config template** for building a production dbt project with an AI coding agent. You provide [`requirements.md`](requirements.md); the agent discovers schema and builds through phased prompts (0–8). Swap `requirements.md` for a new client — the methodology stays the same.

**Reusable flow:** extract → dbt via AI prompts → Power BI report → feedback loop  
**Case study:** [Zension](https://github.com/Zahid-Abbas-Ali-Baig/zension-dbt-experiment-v3) | Agent + dbt-ai-guide

## Presentation

Open [`From Fragmented Data to Governed BI(Presentation).html`](From%20Fragmented%20Data%20to%20Governed%20BI(Presentation).html) in a browser — slide deck for the full ETL → dbt → Power BI → feedback story.

## End-to-end flow demo video

[End-to-end flow demo on Dailymotion](https://www.dailymotion.com/video/kSSNftPglf84NsHpZ94) — screen recording of the full flow (extract → dbt prompts → Power BI → proof-case report). Also embedded on **Frame 29** of the presentation deck.

---

## The Story — Four Chapters

| Chapter | What | Outcome |
| ------- | ---- | ------- |
| **1. Extract** | Extraction and Load landing zone | Unified Postgres schema |
| **2. dbt Prompts** | Marts via dbt-ai-guide | Governed star schema + semantic layer |
| **3. Power BI** | Report & PBIP | Executive + detail pages |
| **4. Feedback** | Two-pass re-run loop | Governed changes, not ad-hoc fixes |

### Human gates required

1. Approve `design_brief.md`
2. Confirm Desktop import (mart tables + relationships + refresh)
3. Approve Phase 8 wireframe
4. Approve feedback Pass 1 before Pass 2 implements

---

## End-to-End Context: Three Repos, One Pipeline

| Role | Repository | Link |
| ---- | ---------- | ---- |
| **Data pipe** | Extraction and Load | [github.com/Zahid-Abbas-Ali-Baig/etl](https://github.com/Zahid-Abbas-Ali-Baig/etl) |
| **Source of truth** | **dbt-ai-guide** (this repo) | [github.com/Zahid-Abbas-Ali-Baig/dbt-ai-guide](https://github.com/Zahid-Abbas-Ali-Baig/dbt-ai-guide) |
| **Proof case** | zension-dbt-experiment-v3 | [github.com/Zahid-Abbas-Ali-Baig/zension-dbt-experiment-v3](https://github.com/Zahid-Abbas-Ali-Baig/zension-dbt-experiment-v3) |

The proof case validates the prompts on real multi-source data. Your client reuses the exact same kit (dbt-ai-guide).

---

## Traditional vs AI-assisted

Same architecture, different operator.

| Step | Traditional (manual) | AI-assisted (this flow) |
| ---- | -------------------- | ----------------------- |
| **Extraction and Load** | `python run.py` (scripted) | Same |
| **Discovery / design** | Analyst profiles schema manually | Agent + MCPs draft `design_brief.md` |
| **`_sources.yml`** | Data engineer-written YAML | **codegen** `generate_source` |
| **Staging** | Data engineer-written `stg_*.sql` | Agent + `generate_base_model` |
| **Marts / semantic** | Senior modeler (Kimball design) | Agent + skills from **approved brief** |
| **Power BI** | Analyst builds every measure/visual | Analyst imports → Agent DAX → approve wireframe |
| **Changes** | Direct SQL fixes by data engineer | `client_feedback.md` → two-pass re-run |

---

## Chapter 1 — Extract (upstream)

Python Extraction and Load → unified Postgres landing zone.

```
Configure .env (JSON) → python run.py → auto-discover tables → extract & transform → upsert to Postgres
```

- **Zero per-table config** — naming convention standardized to `{source}_{table}` across all inbound data.
- **Unified landing** — all sources land in one `PG_TARGET_SCHEMA`, tagged with sync metadata.

| Pattern | Generic example | Case study: Zension |
| ------- | --------------- | ------------------- |
| **Source prefix** | `{source}_{table}` | `crm_*`, `payments_*` |
| **Source A** | MySQL operational DB | MySQL CRM |
| **Source B** | PostgreSQL service DB | PostgreSQL Payments |
| **Target warehouse** | One `PG_TARGET_SCHEMA` | schema: `source` |

Repo: [github.com/Zahid-Abbas-Ali-Baig/etl](https://github.com/Zahid-Abbas-Ali-Baig/etl)

---

## Chapter 2 — dbt-ai-guide (this repo)

Not a repo you browse — the **prompt kit you run**.

### The kit (5 markdown files)

| File | Role |
| ---- | ---- |
| [`config.md`](config.md) | Connection, paths, `BI_PBIP_DIR` |
| [`requirements.md`](requirements.md) | Business questions (no SQL, no table lists) |
| [`design_brief.md`](design_brief.md) | Phase 1 output — **the build contract** |
| [`client_feedback.md`](client_feedback.md) | Client review intake + phases to re-run |
| [`dbt_ai_agent_prompts_generalized.md`](dbt_ai_agent_prompts_generalized.md) | All prompts (0–8 + Feedback Re-run) |

### The rules

- **Phases 0→8 + Feedback Re-run:** copy-paste into Agent; logged in `AI_EXECUTION_LOG.md`.
- **Strict rule:** Agent implements **approved `design_brief.md` only** (reads from disk, not chat history).
- Swap `requirements.md` for a new client — methodology stays exactly the same.

### `requirements.md` — business input

Written by analyst/stakeholder **before any AI coding**:

- Business goals, pain points, business questions, and constraints
- **No table lists. No SQL. No schema diagrams.**
- Feeds Phase 1 only (agent discovers schema separately via MCP)

### `design_brief.md` — the build contract

Phase 1 output → human approval required → Phases 2→8 implement this file only.

**What it contains:**

- KPI/metric definitions with grains
- Source → staging → mart mapping
- Join paths and mart list (`fct`, `dim`, `bridge`)
- Semantic layer metrics + BI page map

**Critical rules:**

- **STOP gate:** human must set `Status: approved` before Phase 2
- **Disk truth:** agent reads approved brief from disk, not chat history
- **Feedback Pass 1:** updates brief and **stops** before Pass 2 implements

### Phases 0→7

| Phase | What you do | Key output |
| ----- | ----------- | ---------- |
| **0 Bootstrap** | Attach `config.md` | dbt project, profiles, packages |
| **1 Discovery** | Schema discovery + MCP profiling | `design_brief.md` — **STOP & APPROVE** |
| **2 Sources** | `generate_source` codegen macro | `_sources.yml` |
| **3 Staging** | Staging models (no joins) | `stg_source__*` |
| **4 Intermediate** | Intermediate (all joins) | `int_*` views |
| **5 Marts** | Mart star schema | `fct_*`, `dim_*`, `bridge_*` |
| **6 Semantic** | Semantic layer + docs | Governed metrics (Zension: 36) |
| **7 Validate** | `dbt build` → fix/log failures → validate grain → check semantic layer | Tests pass (Zension: 206 pass, 45 warn) |

### Building the layers

```
Source Schema → Staging (no joins) → Intermediate (all joins) → Marts (star schema) → Semantic metrics → Power BI
```

| Layer | Rule |
| ----- | ---- |
| **Staging** | Clean source tables — strictly no joins (`stg_source__*`) |
| **Intermediate** | Owns all join logic across tables (`int_*`) |
| **Marts** | Star schema Power BI imports (`fct_*`, `dim_*`, `bridge_*`) |

### MCPs + skills at each dbt layer

| Layer | Phase | MCPs | Agent skills / codegen |
| ----- | ----- | ---- | ---------------------- |
| **Source** (`_sources.yml`) | 2 | Postgres MCP | **`generate_source`** (codegen) |
| **Staging** (no joins) | 3 | Postgres MCP | **`generate_base_model`** (codegen) |
| **Intermediate** (all joins) | 4 | Postgres MCP | `using-dbt-for-analytics-engineering` |
| **Marts** (star schema) | 5 | Postgres MCP | `using-dbt-for-analytics-engineering` |
| **Semantic layer** | 6 | — | `building-dbt-semantic-layer` |
| **Validation** | 7 | Postgres MCP | `running-dbt-commands` (`dbt build`) |

**MCPs (eyes on live data):** Postgres MCP profiles landing and checks grains; MySQL MCP inspects ambiguous source FK paths; Power BI MCP validates measures + queryRefs (Phase 8).

**Skills (hands on CLI):** `using-dbt-for-analytics-engineering`, `running-dbt-commands`, `building-dbt-semantic-layer`.

### Traceability: brief to dashboard

If it's on the dashboard, it's in the brief.

```
business question (requirements.md)
  → design_brief.md metric definition
  → source table → staging → intermediate → mart
  → semantic metric → DAX measure → Power BI page
```

Phase 8 wireframe maps to brief → report pages → human approves before visuals.  
**Case study (Zension):** brief metrics → 40 DAX measures → 7 pages.

### Mart layer — what Phase 5 produces

Generic pattern: `fct_*` • `dim_*` • `bridge_*` grouped by subject area.

| Subject area | Typical mart types |
| ------------ | ------------------ |
| Sales & orders | fact_orders, dim_products, dim_channels |
| Finance & payments | fact_invoices, fact_payments, dim_methods |
| Subscriptions | fact_subscriptions, bridge_product_links |
| Customers | dim_customers, dim_programs |

**Case study (Zension):** 24 mart models, 23 semantic models, 36 governed metrics.

### Validation — catching AI drift before BI

- **`dbt build --select staging+`** — all tests must pass before BI delivery
- **Grain checks** — row count = distinct primary key (1:1 grain checks)
- **AI drift example** — wrong FK join caught by relationship tests and fixed before entering BI

**Case study (Zension):** 206 tests pass at error severity (45 warn on documented source DQ orphan FKs). 13 relationship tests downgraded after design-brief alignment. Fixed pre-BI.

---

## Chapter 3 — Power BI

Human setup + Phase 8 agent prompt.

### Two-part handoff: human then agent

| 1. Human setup | 2. Agent Phase 8 |
| -------------- | ---------------- |
| Create PBIP folder | Run Phase 8 prompt in Agent |
| Import mart tables (`public_marts`) | MCP reads TMDL & writes KPIs |
| Wire relationships | **Proposes wireframe** |
| Confirm data refresh works | Generates page visual JSON (post-approval) |

### Phase 8 deliverables

- **Wireframe human approval** — required before visuals (every engagement)
- **MCP ConnectFolder validation** — checks tables, measures, relationships, queryRefs
- **Governed `_KPIs.tmdl`** — aligns strictly to metrics from `design_brief.md`

**Case study (Zension):** wireframe approved 2026-06-30 → 40 measures → 7 pages → 106 visuals.

### Page design rule (reusable pattern)

| Page type | Rule |
| --------- | ---- |
| **Executive** | Totals and time trends only — strictly no dimensional breakdowns |
| **Detail** | Breakdowns by dimension (partner, program, product, customer segment) |

**Golden rule:** every visual maps to a governed metric from `design_brief.md`. Same pattern applies to any business.

---

## Chapter 4 — Feedback loop

Governed changes, not ad-hoc fixes.

```
Deliver v1 → client_feedback.md → Pass 1 (docs only & STOP) → approve brief → Pass 2 (implement & deliver)
```

| Stage | Trigger | Changes applied |
| ----- | ------- | --------------- |
| **Pass 1** | Default Feedback Re-run | Docs only (`requirements.md`, `design_brief.md`) |
| **Pass 2** | Explicit phrase + approval | dbt models + BI execution |

**Why two-pass matters:**

- **Traceable** — every change tracks from `client_feedback.md` → `design_brief.md` → implementation
- **No ad-hoc fixes** — direct fixes on production models are banned; governed re-runs only
- **Maintainability** — v2, v3, and beyond use the exact same dbt-ai-guide kit

> Same flow, any business — requirements change, methodology doesn't.

---

## Initial build

1. Fill [`requirements.md`](requirements.md) and [`config.md`](config.md).
2. Run **Phase 0** → **Phase 1** → approve [`design_brief.md`](design_brief.md).
3. Run **Phases 2–8** (dbt build + PBIP delivery). **Before Phase 8 (human):** create `BI_PBIP_DIR` and save an empty `.pbip` into that folder in Power BI Desktop — do not run Phase 8 until done.
4. Deliver to client.

## Client feedback (after review)

1. **Client** sends what is wrong or how a metric should be defined.
2. **Data engineer + analyst** fill [`client_feedback.md`](client_feedback.md) — what they said, agreed fix, which phases to re-run.
3. Run the **Feedback Re-run** prompt (in [`dbt_ai_agent_prompts_generalized.md`](dbt_ai_agent_prompts_generalized.md)) with `config.md`, `requirements.md`, `design_brief.md`, and `client_feedback.md` attached — **pass 1** updates both docs; sets `Status: pending approval` on **design_brief.md only**; **stops**.
4. **Review** both docs; set `Status: approved` on **design_brief.md** only, then run **Feedback Re-run** again — **pass 2** implements from the **approved design brief** (dbt + BI).
5. Deliver again. Repeat until sign-off.

The team owns `client_feedback.md`. `requirements.md` carries business context (no status field). **Implementation follows `design_brief.md` only** after you approve it.

---

## Results — what the flow delivered

| Layer | Outcome |
| ----- | ------- |
| **Extraction and Load** | Multi-source data unified in one landing schema (Zension: CRM + Payments) |
| **dbt-ai-guide** | Governed star schema + semantic layer (Zension: 36 metrics, 206 tests pass / 45 warn) |
| **Power BI** | Executive + detail report (Zension: 7 pages, 40 measures, 106 visuals) |
| **Accountability** | Full audit trail logged in `AI_EXECUTION_LOG.md` |
| **Maintainability** | Repeatable feedback loop via Feedback Re-run protocol |

---

## Future scope

| Direction | Goal |
| --------- | ---- |
| **Harden the feedback loop** | Enforce STOP gates in tooling, structured change intake, mandatory test gate before re-publish |
| **One-click AI agent runs** | Wrap dbt-ai-guide phases in an SDK/automation layer with human approval at each gate (brief, wireframe, feedback Pass 1) |
| **Unified data refresh** | Automatic ETL sync triggers dbt build when source data updates; alert on failure or test regression |
