# dbt AI Prompt Library — Client-Driven Analytics Engineering

> **Purpose:** A reusable, domain-agnostic prompt library for building production-ready dbt projects using AI coding agents (Cursor, Claude Code, Copilot, etc.), dbt Agent Skills, and the `dbt-labs/codegen` plugin.
>
> **Single project input:** Attach or reference one freeform requirements document ([`requirements.md`](requirements.md)). The AI extracts domain context, business questions, and schema hints from that document. Nothing else is pre-configured.

---

## How to Use This Library

1. Copy and fill [`requirements.md`](requirements.md) — goals, domain background, business questions, pain points, and any schema or source-system hints.
2. Fill in `[config.md](config.md)` — one file for all project variables (`PROJECT_ROOT`, connection details, `ENABLE_SEMANTIC_LAYER`, etc.).
3. Run **Phase 0 — Minimal Bootstrap** with `config.md` only (skip if `dbt_project.yml`, `profiles.yml`, and `dbt deps` already succeed).
4. Run **Phase 1** with `config.md` and `requirements.md` attached. Phase 1 writes the draft Design Brief to `DESIGN_BRIEF_DOC`.
5. **Edit and approve** [`design_brief.md`](design_brief.md) — correct errors, set `Status: approved`, then continue.
6. Run Phases 2–8 in sequence. Attach `config.md`, `requirements.md`, and `design_brief.md` for each phase. Each build phase reads the approved Design Brief from disk — not hardcoded table lists.
7. **Before Phase 8 (human step — required):** Create `BI_PBIP_DIR`, save a `.pbip` with TMDL enabled, **import all Design Brief §8 mart tables** (plus any §9 extras) from the proved mart schema (`BI_SEMANTIC_SCHEMA` — often `{profiles_schema}_{MARTS_SCHEMA}`), and **refresh until all tables load**. Close Desktop and save. **Human does not wire relationships.** **Do not run Phase 8 until refresh succeeds.**
8. Run **Phase 8 — BI Delivery** after Phase 7 and the human Desktop import. The agent wires **`relationships.tmdl`** per Design Brief §8, adds **`_KPIs` measures**, a **wireframe for human approval**, then **report pages/visuals** — not mart `tables/*.tmdl` partitions.
9. Deliver to client. When the client sends changes, the **data engineer and analyst** fill [`client_feedback.md`](client_feedback.md), then run **Feedback Re-run Pass 1** (docs only — no Pass 2 phrase), approve `design_brief.md`, then **Feedback Re-run Pass 2** (with explicit confirmation phrase).
10. Log every run in the **AI Execution Log** at the bottom.

> **Initial build:** Phase 0 → Phase 1 → approve `design_brief.md` → Phases 2–6 → Phase 7 → human Desktop **mart import only** → Phase 8 (relationships + KPIs + report) → deliver.
>
> **Client feedback:** Client comments → team fills `client_feedback.md` → **Feedback Re-run Pass 1** (agent resets Status, updates docs, stops) → human approves `design_brief.md` → **Feedback Re-run Pass 2** (message includes e.g. `Design brief is approved — continue with Pass 2`) → deliver again.

```mermaid
flowchart TD
    ConfigMd[config.md]
    ReqDoc[requirements.md]
    BriefDoc[design_brief.md]
    Phase0[Phase0_MinimalBootstrap]
    Phase1[Phase1_Discovery_DesignBrief]
    Gate{HumanApproval}
    Phase2[Phase2_Sources]
    Phase3[Phase3_Staging]
    Phase4[Phase4_Intermediate]
    Phase5[Phase5_Marts]
    Phase6[Phase6_Semantic_Docs]
    Phase7[Phase7_Validation]

    ConfigMd --> Phase0
    Phase0 --> Phase1
    ConfigMd --> Phase1
    ReqDoc --> Phase1
    Phase1 --> BriefDoc
    BriefDoc --> Gate
    Gate -->|approved| Phase2
    Phase2 --> Phase3
    Phase3 --> Phase4
    Phase4 --> Phase5
    Phase5 --> Phase6
    Phase6 --> Phase7
    Phase7 --> HumanPBIP[Human_Desktop_mart_import]
    HumanPBIP --> Phase8[Phase8_KPIs_and_report]
    Phase8 --> Deliver[Deliver_to_client]
```

### Client feedback (post-delivery)

```mermaid
flowchart TD
    Client[Client sends changes]
    Team[DE plus analyst fill client_feedback.md]
    RerunDocs[Feedback Re-run — docs only]
    Gate{Human approves design_brief?}
    RerunImpl[Feedback Re-run — implement phases]
    Ship[Deliver next version]

    Client --> Team --> RerunDocs --> Gate
    Gate -->|pending approval| RerunDocs
    Gate -->|approved| RerunImpl --> Ship
    Ship --> Client
```



---

## Project Config

All connection and project identity variables live in `[config.md](config.md)`.

Read `config.md` at the start of every phase and substitute values into commands and file paths.

> **v1 scope:** One `SOURCE_NAME` and one `SCHEMA_NAME` per engagement. Requirements may describe multiple upstream systems in prose; live discovery uses `SCHEMA_NAME` from config.

> **Landed data as source of truth:** After ETL, `SCHEMA_NAME` in the warehouse (typically Postgres) is the **only** schema the agent profiles for discovery, viability checks, and KPI attribution. Do not assume access to upstream operational databases during Phases 1–8.

---

## Skill Reference Matrix


| Skill                                 | Used In                              |
| ------------------------------------- | ------------------------------------ |
| `using-dbt-for-analytics-engineering` | Phase 0, 1, 2, 3, 4, 5, 6, 7, 8, Feedback Re-run |
| `running-dbt-commands`                | Phase 0, 1, 2, 3, 6, 7, Feedback Re-run       |
| `building-dbt-semantic-layer`         | Phase 6 (when enabled)                        |
| Power BI Modeling MCP (when available)| Phase 8, Feedback Re-run (Phase 8 listed)     |


> **Client feedback:** One **Feedback Re-run** prompt after the team fills `client_feedback.md`.

> Install dbt Agent Skills:
>
> ```bash
> npx skills add dbt-labs/dbt-agent-skills/skills/dbt
> ```

---

## Layer Naming Conventions (Fixed)

AI infers `{entity}`, `{source}`, and `{raw_table}` from the requirements doc and discovered schema. The framework enforces these prefixes and responsibilities only.


| Layer          | Pattern                                | Example                                                    | Responsibility                                                                                                    |
| -------------- | -------------------------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Staging        | `stg_{source}__{raw_table}`            | `stg_{source}__{raw_table}`                                | 1:1 source grain; clean, rename, cast columns only — **no joins**                                                 |
| Intermediate   | `int_{entity}__{relationship_or_verb}` | `int_{fact}__{dim}_enriched`, `int_{left}__{right}_joined` | **All relationship logic**: FK joins, bridge resolution, grain enrichment, orphan handling, pre-mart aggregations |
| Marts (fact)   | `fct_{entity}`                         | `fct_{entity}`                                             | Presentation-ready fact at declared grain                                                                         |
| Marts (dim)    | `dim_{entity}`                         | `dim_{entity}`                                             | Presentation-ready dimension; attributes + optional rollups from intermediate                                     |
| Marts (bridge) | `bridge_{entity}`                      | `bridge_{entity}`                                          | Many-to-many or associative tables for star schema                                                                |


**Layer rules:**

- **Staging** — one model per source table; never join across tables.
- **Intermediate** — every cross-table join, FK validation, and grain enrichment happens here before marts.
- **Marts** — consume intermediate outputs; light presentation logic only (e.g. segmentation CASE). **No new joins that bypass intermediate.**

### Intermediate Model Types


| Type           | Naming pattern                   | Purpose                                   |
| -------------- | -------------------------------- | ----------------------------------------- |
| Join / enrich  | `int_{fact}__{dim}_enriched`     | Attach dimension attributes to fact grain |
| Bridge resolve | `int_{left}__{right}_joined`     | Resolve many-to-many via bridge table     |
| Aggregate prep | `int_{entity}__{metric}_summary` | Roll up measures before mart              |
| Reconcile      | `int_{metric}__reconciled`       | Cross-source or cross-fact alignment      |


### Table Classification Rules (AI applies in Phase 1)


| Classification | Criteria                                                                       |
| -------------- | ------------------------------------------------------------------------------ |
| **Fact**       | Transactional or event grain; contains measures; FKs point to dimensions       |
| **Dimension**  | Descriptive attributes; relatively stable entity grain                         |
| **Bridge**     | Resolves many-to-many between two entities (line items, allocations, mappings) |


---

## Project Structure

Engagement folder (`PROJECT_ROOT`, default `.`):

```text
./
├── config.md
├── requirements.md
├── design_brief.md
├── client_feedback.md                 # filled by DE/analyst after client review
├── AI_EXECUTION_LOG.md                  # optional per-engagement log
├── dbt_project.yml
├── packages.yml
├── profiles.yml
├── models/
│   ├── staging/<SOURCE_NAME>/
│   │   ├── _sources.yml
│   │   ├── _stg_<SOURCE_NAME>__models.yml
│   │   └── stg_<SOURCE_NAME>__{raw_table}.sql
│   ├── intermediate/
│   │   └── int_{entity}__{relationship_or_verb}.sql
│   ├── marts/
│   │   ├── {subject_area}/
│   │   │   ├── fct_{entity}.sql
│   │   │   ├── dim_{entity}.sql
│   │   │   └── bridge_{entity}.sql
│   │   └── _marts__models.yml
│   └── semantic/                    # when ENABLE_SEMANTIC_LAYER: true
│       └── semantic_models.yml
├── powerbi-project/                 # BI_PBIP_DIR — human imports marts; agent adds relationships + _KPIs + report
│   ├── {{project}}.pbip             # entry file (links to Report + SemanticModel)
│   ├── {{project}}.SemanticModel/
│   │   └── definition/              # TMDL: human = mart tables/*.tmdl; agent = relationships.tmdl + _KPIs.tmdl
│   └── {{project}}.Report/
│       └── definition/              # pages.json, page.json, visual.json (agent)
└── README.md
```

> `<PROJECT_NAME>`, `<SOURCE_NAME>`, `PROJECT_ROOT` — substitute from `[config.md](config.md)`.

---

## Design Brief Template (Phase 1 Output → `DESIGN_BRIEF_DOC`)

Phase 1 writes this document to `DESIGN_BRIEF_DOC` from config (default `design_brief.md`). Phases 2–7 must read the **approved** file as the single source of truth. Do not invent tables, relationships, or model names not listed here.

# Design Brief — 

**Status:** pending approval

> PROJECT_NAME from config.md

## 1. Domain Summary



## 2. Business Questions → KPI Map


| Business Question | Proposed KPI / Metric | Target Grain |
| ----------------- | --------------------- | ------------ |
|                   |                       |              |


## 3. Source Inventory


| Raw Table | Row Grain | PK Column(s) | Classification (fact / dim / bridge) |
| --------- | --------- | ------------ | ------------------------------------ |
|           |           |              |                                      |


## 3.5 KPI Attribute Sourcing & Landed-Data Viability

> **Purpose:** Prove that breakdown dimensions needed for business questions can be answered from **landed** data in `SCHEMA_NAME` — not from ER diagrams alone. Populate one row per breakdown KPI inferred from `REQUIREMENTS_DOC` (compare / rank / top / by / which language).

| Business Question (from requirements) | Breakdown Attributes (inferred) | KPI Grain | Candidate Path (discovered) | Landed-Data Stats (SCHEMA_NAME) | Chosen Primary Path | Fallback Path | BI Viability (pass / fail / waiver) |
| --------------------------------------- | ------------------------------- | --------- | --------------------------- | ------------------------------- | ------------------- | ------------- | ----------------------------------- |
|                                         |                                 |           |                             |                                 |                     |               |                                     |

**Landed-data stats to record per candidate path (Postgres / warehouse only):**

- Char/string FK tri-state on the fact grain: `NULL` count, empty-after-trim count, non-empty count — never treat `IS NOT NULL` as populated.
- Join-success rate: rows on KPI grain where the breakdown attribute resolves non-blank after the join.
- Distinct non-blank values on the KPI filter grain (when the KPI will use a category chart or grouped table).

**Selection rules:**

- Choose the primary path with the **highest viable join-success rate** on landed data, not the shortest ER edge.
- If the primary path has zero non-empty FK values, document a fallback path or flag as an **open question** — do not approve without human waiver.
- Compare **all** plausible paths when the same attribute could come from more than one discovered join chain.

Optional thresholds from `config.md`: `KPI_BREAKDOWN_MIN_POPULATED_PCT`, `KPI_BREAKDOWN_MIN_DISTINCT`.


## 4. Relationship Graph


| From Table | To Table | Join Key | Cardinality | Orphan Count (from dbt show) |
| ---------- | -------- | -------- | ----------- | ---------------------------- |
|            |          |          |             |                              |


## 5. Column Standardization Plan


| Source Table | Source Column | Staging Column | Transformation |
| ------------ | ------------- | -------------- | -------------- |
|              |               |                |                |


## 6. Staging Model List


| Staging Model   | Source Table | Notes |
| --------------- | ------------ | ----- |
| stg_{raw_table} |              |       |


## 7. Relationship Resolution Plan (Intermediate)


| Intermediate Model   | Type                                  | Inputs (staging refs) | Join Keys | Output Grain |
| -------------------- | ------------------------------------- | --------------------- | --------- | ------------ |
| int_{entity}__{verb} | join / bridge / aggregate / reconcile |                       |           |              |


## 8. Mart Star Schema


| Mart Model      | Type   | Primary Intermediate Input(s) | Grain | Subject Area Folder |
| --------------- | ------ | ----------------------------- | ----- | ------------------- |
| fct_{entity}    | fact   |                               |       |                     |
| dim_{entity}    | dim    |                               |       |                     |
| bridge_{entity} | bridge |                               |       |                     |

### BI date strategy (Power BI)

> One row per engagement. Drives mart date-role columns and agent Phase 8 `relationships.tmdl` wiring — not only dbt/MetricFlow.

| Setting | Value |
| ------- | ----- |
| Conformed date dim | `dim_{date}` (or `none` if fact-native only) |
| Strategy | `conformed_dim` \| `fact_native` — from config `BI_DATE_STRATEGY` or inferred from requirements |
| Conformed dim key column | e.g. `{period_start_key}` or `{date_day_key}` on the conformed date dim |
| Fact date role columns | One row per fact with time trends — e.g. `fct_{entity}.{date_role_column}` (date type, same grain as strategy) |

**Rules:**

- Importing a conformed date dim **does not** create fact relationships — §8 **Power BI relationships** must list every fact→date path the **agent** will wire in Phase 8.
- **`conformed_dim`:** trend visuals and cross-fact date slicers use the conformed dim; facts expose a **date** role column that joins to the conformed key (not a string label column unless both sides match type and §8 documents it).
- **`fact_native`:** trend visuals use each fact's date role column on the same table as the measure; do not put conformed dim columns on chart Category unless §8 documents an active relationship.
- Do not mix strategies on one trend visual (conformed dim Category + measure from a fact with no §8 relationship row to that dim).

### Power BI relationships (agent Phase 8 wiring)

> Complete matrix the agent implements in `relationships.tmdl` — **not** only entity slicers copied from `requirements.md`. Every active row must exist in TMDL before trend/breakdown visuals ship.

**Dim connectivity rule (all `dim_*`, not only date):**

- For every `dim_{entity}` in the §8 mart list used in BI (slicers, breakdowns, filters, trend axes), §8 must list **at least one** active fact → dim row: `fct_{*}[{fk_column}]` → `dim_{*}[{pk_column}]`.
- Derive rows from **fact FK columns** discovered in Phase 1 — do not copy only the slicer lines named in `requirements.md`.
- If a `dim_*` is imported but **not** used in BI (dbt snapshots, semantic layer only), mark it in §8: **`BI role: dbt-only`** — no Power BI relationship required.
- An imported `dim_*` with no §8 relationship rows and no `BI role: dbt-only` flag is an **orphan dim** — block Phase 1 approval until fixed or explicitly waived.

| From (fact) | To (dim) | From column | To column | Active | Notes |
| ----------- | -------- | ----------- | --------- | ------ | ----- |
| `fct_{entity}` | `dim_{entity}` | `{fk_column}` | `{pk_column}` | yes | entity / slicer FK |
| `fct_{entity}` | `dim_{date}` | `{date_role_column}` | `{conformed_date_key}` | yes | only when BI date strategy = `conformed_dim` |

Add one row per fact that needs entity filters. Add one row per fact with time trends when strategy is `conformed_dim`.

### Dim BI role inventory (optional §8 subsection)

| Dim mart | BI role | Connected by (fact → dim rows) |
| -------- | ------- | ------------------------------ |
| `dim_{entity}` | `filter` / `breakdown` / `dbt-only` | list §8 relationship rows or `none — dbt-only` |


## 9. Semantic Metrics List


| Metric Name | Type (simple / ratio / derived) | Base Mart Model | Measure / Formula | Filter |
| ----------- | ------------------------------- | --------------- | ----------------- | ------ |
|             |                                 |                 |                   |        |


## 10. Work Batches (max 3 tables per codegen call)


| Batch | Tables | Phase   |
| ----- | ------ | ------- |
| 1     |        | sources |
| 2     |        | sources |
| ...   |        | staging |


### Approval Gate

After Phase 1, the agent must:

1. Write the complete Design Brief to `DESIGN_BRIEF_DOC` with `Status: pending approval` at the top — no `_sources.yml`, staging SQL, or mart models yet.
2. Write as plain Markdown in the file (not chat-only, not wrapped in code fences).
3. Present open questions or ambiguities found during discovery.
4. **Stop and wait** for the human to edit `DESIGN_BRIEF_DOC`, correct errors, set `Status: approved`, then proceed to Phase 2.

**Human approval checklist (breakdown KPIs):**

- [ ] §3.5 complete for every business question that needs a dimensional breakdown (inferred from requirements — no new requirements.md sections).
- [ ] Char-FK tri-state documented for FKs on each chosen KPI path.
- [ ] Primary attribution path selected by **landed-data viability**, not diagram alone.
- [ ] Zero-viability primary paths have a documented fallback or explicit waiver in §3.5.

**Human approval checklist (BI relationships + dim connectivity):**

- [ ] §8 **BI date strategy** is explicit (`conformed_dim` or `fact_native`) and matches whether a conformed date dim exists in the mart list.
- [ ] §8 **Power BI relationships** lists **every** fact→dim path needed for §2 slicers **and** time trends — including fact date-role → conformed date dim when strategy is `conformed_dim`.
- [ ] No trend KPI in §2 relies on a conformed dim column that is missing from the §8 relationship matrix.
- [ ] Every `dim_*` imported for BI has **≥1** fact relationship row in §8 (no orphan dims).
- [ ] Any `dim_*` without Power BI relationships is explicitly marked **`BI role: dbt-only`** in §8.

**After client feedback (Feedback Re-run Pass 1):** Always set `Status: pending approval` on **DESIGN_BRIEF_DOC first** — even if it still says `approved` from the initial build — then update `REQUIREMENTS_DOC` (business context, no status field) and `DESIGN_BRIEF_DOC` (technical KPI map); stop. Pass 2 requires explicit human confirmation in the message **and** `Status: approved` on **DESIGN_BRIEF_DOC** before any dbt or BI changes. **Implementation always follows the approved Design Brief** — not requirements.md alone.

---

## Phase Prompt Convention

Every phase prompt assumes the agent has read:

1. `[config.md](config.md)` — project variables (`PROJECT_ROOT`, `PROJECT_NAME`, `SCHEMA_NAME`, `SOURCE_NAME`, `MARTS_SCHEMA`, `ENABLE_SEMANTIC_LAYER`, `BI_PBIP_DIR`, `BI_TOOL`, connection details, etc.)
2. Requirements document — path from `REQUIREMENTS_DOC` in config.md (Phase 1+ only; Phase 0 uses config only)
3. Design Brief file — path from `DESIGN_BRIEF_DOC` (Phases 2–8 and Feedback Re-run; must have `Status: approved` before Phase 2)
4. Client feedback file — path from `CLIENT_FEEDBACK_DOC` (**Feedback Re-run** only; filled by the team before running)

Each phase prompt opens with:

```
Read config.md and substitute all project variables.
```

Phases 1–8, 1b, and 10 also open with:

```
Read the requirements document at REQUIREMENTS_DOC.
```

Phases 2–8 and Feedback Re-run also open with:

```
Read DESIGN_BRIEF_DOC. Verify Status is approved before building. Use §3.5 for breakdown attribution paths when implementing joins (Phase 4) or validating mart columns (Phase 7–8).
```

Feedback Re-run also opens with:

```
Read CLIENT_FEEDBACK_DOC. Execute only the phases listed under "Phases to re-run this cycle".
```

**Feedback Re-run — default is Pass 1 (docs).** Run Pass 2 only when the human message explicitly requests implementation (e.g. `Design brief is approved — continue with Pass 2`) and `DESIGN_BRIEF_DOC` shows `Status: approved`. Do not skip Pass 1 because Status is still `approved` from the initial build.

**Feedback Re-run Pass 2 only:**

```
Read DESIGN_BRIEF_DOC. Verify Status is approved before changing dbt SQL, semantic layer, or BI assets.
Implementation follows DESIGN_BRIEF_DOC only (requirements.md is context, not the build spec).
```

---

## PHASE 0 — Minimal Bootstrap

**Skills:** `using-dbt-for-analytics-engineering`, `running-dbt-commands`
**Output:** `dbt_project.yml`, `packages.yml`, `profiles.yml`, empty `models/` folder structure; `dbt deps` succeeds
**Prerequisite:** `[config.md](config.md)` filled in
**Skip when:** Project already has working `dbt_project.yml`, `profiles.yml`, and `dbt deps` / `dbt debug` succeed

```
You are an analytics engineer using the using-dbt-for-analytics-engineering and running-dbt-commands skills.

Read config.md and substitute all project variables. Do not read requirements.md in this phase.

Create minimal dbt project bootstrap only under PROJECT_ROOT (current directory: `.`) — config and empty folders. No sources, no models, no SQL.

If the project directory is completely empty, you may run `dbt init` to create the base folder, then delete `models/example/` and any sample files. Prefer writing files directly when the directory already exists.

Using config.md:

1. dbt_project.yml (at PROJECT_ROOT)
   - Project name: PROJECT_NAME
   - Materializations: staging → view (schema STAGING_SCHEMA), intermediate → view (schema INTERMEDIATE_SCHEMA), marts → table (schema MARTS_SCHEMA)
   - Model paths: models. Target path: target.

2. packages.yml
   - dbt-labs/codegen version 0.14.0
   - dbt-labs/dbt_utils version >=1.0.0 <2.0.0

3. profiles.yml
   - Profile name: PROJECT_NAME
   - Adapter: WAREHOUSE_TYPE (default postgres connection block; include commented blocks for snowflake, redshift, bigquery if not postgres)
   - host: DB_HOST, port: DB_PORT, dbname: DATABASE_NAME, user: DB_USER, password: DB_PASSWORD, threads: DB_THREADS

4. Create empty folder structure (no SQL files):
   - models/staging/SOURCE_NAME/
   - models/intermediate/
   - models/marts/
   - models/semantic/ (even when ENABLE_SEMANTIC_LAYER is false)

5. Run: dbt deps
6. Confirm: dbt debug (or dbt parse) succeeds and warehouse connection is valid.

Do not create _sources.yml or any model SQL. Proceed to Phase 1 after bootstrap succeeds.
```

---

## PHASE 1 — Discovery & Design Brief

**Skills:** `using-dbt-for-analytics-engineering`, `running-dbt-commands`
**Output:** `DESIGN_BRIEF_DOC` with full Design Brief (all template sections, including §3.5) — `Status: pending approval`
**Prerequisite:** `[config.md](config.md)` filled in; requirements document; **Phase 0 bootstrap complete** (`dbt deps` succeeded)

```
You are an analytics engineer using the using-dbt-for-analytics-engineering and running-dbt-commands skills.

Read config.md and substitute all project variables. Read the requirements document at REQUIREMENTS_DOC.

Read the requirements document in full. Extract: domain context, business goals, pain points, business questions, and any named source systems or schemas.

Prerequisite check: confirm dbt_project.yml, profiles.yml, and packages (codegen) are installed. If not, run Phase 0 first.

Using config.md values, discover the live schema in **SCHEMA_NAME** (landed warehouse data — the agent's only source for viability profiling):

1. Run codegen for the full source schema:
   dbt run-operation generate_source --args '{
     "schema_name": "<SCHEMA_NAME>",
     "database_name": "<DATABASE_NAME>",
     "generate_columns": true
   }'

2. For every table you will model, follow the 6-step discovery process from the using-dbt-for-analytics-engineering skill (discovering-data reference):
   - Inventory objects
   - Sample raw data with dbt show
   - Confirm grain (what one row represents)
   - Profile nulls and distinct counts on PKs and FKs
   - Validate relationships — check orphan FK counts with dbt show
   - Document findings

   **Additional FK viability profiling (mandatory for KPI paths):**
   - For every char/string FK on tables in the KPI traceability path: report **NULL**, **empty-after-trim**, and **non-empty** counts. Never treat `IS NOT NULL` as "populated."
   - Recompute orphan FK counts **after** treating empty strings as null (`nullif(trim(fk), '')`).
   - When a type/status column segments the fact grain, profile FK population **by segment** where relevant.

3. Classify each table as fact, dimension, or bridge using the classification rules in this prompt library.

4. Infer the relationship graph: PKs, FKs, join keys, cardinality. Quantify orphan counts where FKs exist.

5. **Infer breakdown KPIs from REQUIREMENTS_DOC** (no changes to requirements.md):
   - Parse business questions for compare / rank / top / by / which / share-by language.
   - For each, infer required breakdown attributes and KPI grain.
   - Discover **all candidate join paths** on landed data that could supply each attribute.
   - Compare join-success rates across paths; document every candidate in §3.5.
   - Select primary (+ optional fallback) path by **highest viability on SCHEMA_NAME**, not ER convenience.
   - If no path meets optional thresholds from config (`KPI_BREAKDOWN_MIN_POPULATED_PCT`, `KPI_BREAKDOWN_MIN_DISTINCT`), stop with open questions — do not proceed to Phase 2 without human waiver.

5b. **Infer time / trend KPIs and BI date strategy** (no changes to requirements.md):
   - Parse reporting preferences and business questions for monthly / weekly / daily / quarter / trend / over-time language.
   - If a conformed date dim (`dim_{date}` or equivalent) is in the proposed star schema, set §8 **BI date strategy** from config `BI_DATE_STRATEGY` when present; else default to `conformed_dim` when the date dim exists, else `fact_native`.
   - For each fact with time trends, document one **date role column** (prefer `date` period-start on the fact) in §8 BI date strategy.
   - Populate §8 **Power BI relationships** with **every** fact→dim path for slicers **and** fact date-role → conformed dim key when strategy is `conformed_dim`. Do **not** limit this section to entity slicers named in requirements.md only.

5c. **Dim connectivity inventory** (no changes to requirements.md):
   - List every `dim_*` in the proposed §8 mart star schema.
   - For each dim, identify which `fct_*` marts expose a matching FK column (profile tri-state on landed data where FK quality matters).
   - For each dim used in BI (slicer, breakdown, filter, trend axis): add **≥1** fact→dim row to §8 **Power BI relationships**.
   - For dims used only in dbt/semantic layer: mark **`BI role: dbt-only`** in §8 — no relationship row required.
   - Flag **orphan dims** (imported to BI with no relationship rows and no `dbt-only` flag) as open questions — do not approve Phase 1 until resolved or waived.

6. Propose column standardization (renames, casts, derived flags) using domain language from the requirements doc — not generic assumptions.
   - List every char FK that requires `nullif(trim(column), '')` in §5 (discovered from schema — not a fixed column list).

7. Draft the full Design Brief (all template sections). Include:
   - §3.5 KPI attribute sourcing with landed-data stats for every breakdown KPI
   - §8 **BI date strategy**, **Dim BI role inventory**, and **Power BI relationships** matrix (all entity FKs + date spine when `conformed_dim`; no orphan `dim_*`)
   - relationship_resolution_plan: every intermediate model needed before marts — **implementing §3.5 chosen paths**
   - star_schema: every fct_, dim_, and bridge_ mart with grains and subject area folders
   - semantic metrics mapped to business questions from the requirements doc
   - work_batches: group tables in batches of 3 max for codegen calls

8. Draft a KPI traceability matrix (business question → source → staging → intermediate → mart → metric).

9. Write the complete Design Brief to DESIGN_BRIEF_DOC (plain markdown file). Set `Status: pending approval` at the top.

STOP HERE. Do not create _sources.yml, staging SQL, intermediate SQL, or mart models until DESIGN_BRIEF_DOC has `Status: approved`.
```

---

## PHASE 2 — Source Definitions

**Skills:** `running-dbt-commands`, `using-dbt-for-analytics-engineering`
**Output:** `models/staging/<SOURCE_NAME>/_sources.yml` (SOURCE_NAME from config.md)
**Prerequisite:** `DESIGN_BRIEF_DOC` has `Status: approved`; Phase 0 bootstrap complete

```
You are an analytics engineer using the running-dbt-commands and using-dbt-for-analytics-engineering skills.

Read config.md and substitute all project variables. Read the requirements document at REQUIREMENTS_DOC.
Read DESIGN_BRIEF_DOC. Verify Status is approved before building.

Use work_batches for sources and source inventory from DESIGN_BRIEF_DOC.

For each batch in DESIGN_BRIEF_DOC work_batches (sources phase):

1. Run codegen:
   dbt run-operation generate_source --args '{
     "schema_name": "<SCHEMA_NAME>",
     "database_name": "<DATABASE_NAME>",
     "table_names": [<tables from current batch>],
     "generate_columns": true
   }'

2. Build or append source blocks in models/staging/<SOURCE_NAME>/_sources.yml:
   - source name: SOURCE_NAME (from config.md)
   - Business-focused table descriptions tied to domain summary in DESIGN_BRIEF_DOC
   - Column documentation in plain English
   - unique + not_null tests on PKs from relationship graph
   - relationships + not_null tests on FKs from relationship graph
   - accepted_values tests on status/type columns — use values discovered via dbt show, not guessed

Do not invent tables not in DESIGN_BRIEF_DOC source inventory.
After all batches: run dbt compile and confirm _sources.yml parses.
```

---

## PHASE 3 — Staging Models

**Skills:** `running-dbt-commands`, `using-dbt-for-analytics-engineering`
**Output:** `stg_<SOURCE_NAME>__{raw_table}.sql` per DESIGN_BRIEF_DOC; `_stg_<SOURCE_NAME>__models.yml` (SOURCE_NAME from config.md)
**Prerequisite:** Phase 2 complete; `_sources.yml` compiles

```
You are an analytics engineer using the running-dbt-commands and using-dbt-for-analytics-engineering skills.

Read config.md and substitute all project variables. Read the requirements document at REQUIREMENTS_DOC.
Read DESIGN_BRIEF_DOC. Verify Status is approved before building.

Read staging model list and column standardization plan from DESIGN_BRIEF_DOC.

For each staging model in DESIGN_BRIEF_DOC (use work_batches for staging, max 3 tables per batch):

1. Run codegen per table:
   dbt run-operation generate_base_model --args '{
     "source_name": "<SOURCE_NAME>",
     "table_name": "<raw_table>"
   }'

2. Transform into models/staging/<SOURCE_NAME>/stg_<SOURCE_NAME>__<raw_table>.sql:
   - Apply renames, casts, and derived flags from column standardization plan
   - Apply `nullif(trim(column), '')` on **every** char FK listed in Design Brief §5 — Phase 3 is incomplete if any listed FK is still raw pass-through
   - Retain source grain — one row in, one row out
   - Do not implement joins across tables

3. After all staging SQL files exist, generate documentation:
   dbt run-operation generate_model_yaml --args '{
     "model_names": [<all stg model names from DESIGN_BRIEF_DOC>]
   }'

4. Build models/staging/<SOURCE_NAME>/_stg_<SOURCE_NAME>__models.yml:
   - Semantic descriptions tied to domain summary
   - Column documentation for every field
   - unique + not_null on PKs; relationships tests on FKs to other stg_ models
   - accepted_values on status/type columns from discovered values

Run dbt compile, then dbt test --select staging. Fix failures before Phase 4.
```

---

## PHASE 4 — Intermediate Relationship Layer

**Skills:** `using-dbt-for-analytics-engineering`
**Output:** All models in DESIGN_BRIEF_DOC `relationship_resolution_plan`
**Prerequisite:** Phase 3 complete; staging tests pass

```
You are an analytics engineer using the using-dbt-for-analytics-engineering skill.

Read config.md and substitute all project variables. Read the requirements document at REQUIREMENTS_DOC.
Read DESIGN_BRIEF_DOC. Verify Status is approved before building.

Read relationship resolution plan, relationship graph, and **§3.5 KPI attribute sourcing** from DESIGN_BRIEF_DOC.

Build every intermediate model listed in DESIGN_BRIEF_DOC. This phase owns ALL cross-table logic.

For each intermediate model:

1. Join / enrich (int_{fact}__{dim}_enriched):
   - Join staging fact to staging dimension on validated FK from relationship graph
   - Expose has_valid_{fk} flag or filter orphans per DESIGN_BRIEF_DOC orphan counts
   - **Breakdown attributes** (dimensions used in §3.5 / §9 / BI category charts) must follow the **chosen primary path** from §3.5; implement documented **fallback** paths with `coalesce(primary_attr, fallback_attr)` when §3.5 defines them
   - Do not join auxiliary tables without surfacing the attribute the KPI needs from that join

2. Bridge resolve (int_{left}__{right}_joined):
   - Join bridge table to both parent entities
   - Preserve bridge grain; attach attributes from both sides

3. Aggregate prep (int_{entity}__{metric}_summary):
   - Roll up measures needed by dim or fct marts in DESIGN_BRIEF_DOC star schema
   - Group by entity PK; expose volume, financial, and temporal metrics as needed by KPI map

4. Reconcile (int_{metric}__reconciled):
   - Align measures across related facts when KPI map requires it
   - Document reconciliation logic in model description

Rules:
- Use {{ ref() }} for all staging and intermediate references — never source()
- Never skip to marts with raw staging joins — all cross-table logic lives here
- Validate join results with dbt show; confirm grain matches DESIGN_BRIEF_DOC output grain column
- After each enrich model that supplies §3.5 breakdown columns: validate on landed data that breakdown attributes are **not entirely null/empty** on the declared grain (inline SQL or dbt show). Log failures in AI_EXECUTION_LOG — do not proceed to Phase 5 silently if §3.5 marked pass but attributes are blank
- Run dbt compile after each model; run dbt test --select intermediate when YAML exists

Output all intermediate SQL files listed in DESIGN_BRIEF_DOC.
```

---

## PHASE 5 — Mart Models

**Skills:** `using-dbt-for-analytics-engineering`
**Output:** `fct_{entity}.sql`, `dim_{entity}.sql`, `bridge_{entity}.sql` per DESIGN_BRIEF_DOC star schema
**Prerequisite:** Phase 4 complete

```
You are an analytics engineer using the using-dbt-for-analytics-engineering skill.

Read config.md and substitute all project variables. Read the requirements document at REQUIREMENTS_DOC.
Read DESIGN_BRIEF_DOC. Verify Status is approved before building.

Read mart star schema section and **§3.5 breakdown columns** from DESIGN_BRIEF_DOC.

Build every mart model listed. Use naming conventions: fct_{entity}, dim_{entity}, bridge_{entity}.

For each mart:

1. fct_{entity}:
   - Consume intermediate enriched fact outputs — not raw staging joins
   - Grain: as declared in DESIGN_BRIEF_DOC star schema
   - Retain FK columns for dimension joins in BI tools
   - Include breakdown attributes from §3.5 chosen (and fallback) paths on the fact where the KPI map requires them
   - Materialization: table

2. dim_{entity}:
   - Base attributes from staging dimension model
   - Behavioral rollups from intermediate aggregate models where DESIGN_BRIEF_DOC specifies
   - Optional segmentation column using CASE logic derived from KPI map and requirements doc — not hardcoded tiers
   - Materialization: table

3. bridge_{entity}:
   - Consume intermediate bridge resolution output
   - Preserve associative grain from DESIGN_BRIEF_DOC
   - Materialization: table

Rules:
- Organize files under subject area folders from DESIGN_BRIEF_DOC star schema
- No new joins that bypass intermediate models
- Use {{ ref() }} only
- Run dbt compile; validate grain with dbt show per mart

Output all mart SQL files.
```

---

## PHASE 6 — Semantic Layer & Documentation

**Skills:** `building-dbt-semantic-layer` (when enabled), `running-dbt-commands`, `using-dbt-for-analytics-engineering`
**Output:** `_marts__models.yml`, project `README.md`, completed KPI traceability matrix; `semantic_models.yml` when `ENABLE_SEMANTIC_LAYER: true`
**Prerequisite:** Phase 5 complete

```
You are an analytics engineer using the building-dbt-semantic-layer, running-dbt-commands, and using-dbt-for-analytics-engineering skills.

Read config.md and substitute all project variables. Read ENABLE_SEMANTIC_LAYER.
Read the requirements document at REQUIREMENTS_DOC.
Read DESIGN_BRIEF_DOC. Verify Status is approved before building.

Read semantic metrics list and KPI map from DESIGN_BRIEF_DOC.

If ENABLE_SEMANTIC_LAYER is true:

1. models/semantic/semantic_models.yml
   - Register all fct_ and dim_ marts from DESIGN_BRIEF_DOC star schema
   - Define every metric from DESIGN_BRIEF_DOC section 9
   - For each metric: type (simple / ratio / derived), measure, filter, label, business glossary description
   - Configure entities, dimensions, measures, grains, and join paths per MetricFlow spec

If ENABLE_SEMANTIC_LAYER is false:
   - Skip models/semantic/semantic_models.yml
   - Note in README and KPI matrix: metrics are BI-defined, no semantic layer

2. models/marts/_marts__models.yml
   - Run codegen:
     dbt run-operation generate_model_yaml --args '{
       "model_names": [<all fct_, dim_, bridge_ model names from DESIGN_BRIEF_DOC>]
     }'
   - Enrich with semantic descriptions and KPI linkage from DESIGN_BRIEF_DOC
   - unique + not_null on PKs; relationships tests on FKs between marts

3. README.md — project runbook:
   - Problem statement from requirements doc domain summary
   - Completed KPI traceability matrix (staging → intermediate → mart → metric)
   - Layer map: staging → intermediate → marts → semantic (or note semantic skipped)
   - Environment setup: dbt deps, profiles.yml, warehouse connection, PROJECT_ROOT
   - Execution commands: dbt run, dbt test, dbt build
   - Agent skills and phase sequence used
   - Codegen macro reference

4. Finalize KPI traceability matrix with actual model names from this project.
   - When ENABLE_SEMANTIC_LAYER is false, use "N/A — BI-defined" in Semantic Metric column

Run dbt compile. When ENABLE_SEMANTIC_LAYER is true, validate semantic layer config parses.
```

---

## PHASE 7 — Final Validation

**Skills:** `running-dbt-commands`, `using-dbt-for-analytics-engineering`
**Output:** Passing `dbt build`, grain checks, updated AI Execution Log
**Prerequisite:** Phase 6 complete

```
You are an analytics engineer using the running-dbt-commands and using-dbt-for-analytics-engineering skills.

Read config.md and substitute all project variables.
Read the requirements document at REQUIREMENTS_DOC.
Read DESIGN_BRIEF_DOC.

1. Run dbt build --select staging+ (or full project if small enough)
2. Fix any compile or test failures, or document blockers in the AI Execution Log
3. Run dbt show on one fct_ mart and one dim_ mart to confirm grain matches DESIGN_BRIEF_DOC
4. **KPI attribute smoke tests (BI blocker):** For every mart column listed in §3.5 as a breakdown attribute (or used as a category/group-by in §9 / Phase 8 wireframe):
   - On the KPI filter grain in MARTS_SCHEMA, measure: total rows, non-empty-after-trim count, distinct non-empty count
   - Compare to optional thresholds in config: `KPI_BREAKDOWN_MIN_POPULATED_PCT`, `KPI_BREAKDOWN_MIN_DISTINCT`
   - Log each column as **pass**, **fail**, or **waiver** (with human quote) in AI_EXECUTION_LOG
   - If any breakdown column **fails** without waiver, document as **Phase 8 blocker** — do not treat Phase 7 as complete for BI delivery
4b. **Date role smoke tests (BI blocker when §8 BI date strategy = `conformed_dim` or trends use fact-native month columns):** For every fact **date role column** in §8 BI date strategy:
   - On the KPI filter grain, measure non-null date count and distinct month count
   - Log **pass** if trends can be sliced meaningfully; **fail** if >95% null on the KPI grain without waiver
5. When ENABLE_SEMANTIC_LAYER is true, confirm semantic_models.yml compiles
6. Update the AI Execution Log row for Phase 7 with results, hallucinations found, manual corrections, and §3.5 attribute smoke-test summary

Do not add new models or change DESIGN_BRIEF_DOC in this phase — validation and fixes only.
```

---

## PHASE 8 — BI Delivery

**Skills:** `using-dbt-for-analytics-engineering` (read KPI map); Power BI Modeling MCP when available
**Output:** `relationships.tmdl` per Design Brief §8, governed `_KPIs` DAX measures, and report pages/visuals in the PBIP under `BI_PBIP_DIR`
**Prerequisite:** Phase 7 `dbt build` pass; **human Desktop mart import complete** — all §8 mart tables refresh successfully (see human note below)

> **Workflow:** The **human imports marts only** in Power BI Desktop (tables + refresh). The **agent** wires `relationships.tmdl` from Design Brief §8, then adds `_KPIs` and report JSON. The agent does **not** generate mart `tables/*.tmdl` partition M-queries.

> **Human (before paste — not part of agent prompt):**
> 1. Create `BI_PBIP_DIR` if missing. Enable **Preview features → Store semantic model using TMDL format**.
> 2. Save a `.pbip` into `BI_PBIP_DIR` (creates linked `.Report/` and `.SemanticModel/`).
> 3. **Get Data** → warehouse connector → database from `config.md` → schema **`BI_SEMANTIC_SCHEMA`** (prove via dbt/`pg_tables` — often `{profiles_schema}_{MARTS_SCHEMA}`).
> 4. Import every table in Design Brief **§8** plus §9 extras. Skip staging/intermediate/raw. **Do not wire relationships** — that is agent Phase 8 scope.
> 5. **Refresh all** until clean. Save. Close Desktop.
> 6. Tell the agent: **`Desktop import OK — continue Phase 8`** (or paste first refresh error if blocked).
> 7. Review the agent **wireframe** (Step 2.5); reply **`Wireframe approved`** or request changes before visuals are generated.

### Agent prompt — copy everything inside the fence below

```
You are an analytics engineer delivering the governed Power BI layer on top of human-imported dbt marts.

Read config.md and substitute project variables. Read BI_TOOL and BI_PBIP_DIR.
BI_TOOL must be powerbi for this library version.
Read REQUIREMENTS_DOC and DESIGN_BRIEF_DOC — §2 KPI map, §3.5 KPI attribute sourcing, §8 mart star schema (**BI date strategy** + **Power BI relationships**), and §9 semantic metrics.

---

## Division of labor (strict)

| Owner | Responsibility |
| ----- | -------------- |
| **Human (Desktop)** | PBIP scaffold, mart table import from `BI_SEMANTIC_SCHEMA`, refresh until clean |
| **Agent** | `relationships.tmdl` per §8, `_KPIs` DAX measures, report `pages/` + `visuals/` JSON, `model.tmdl` refs |

**Agent must NOT:**
- Create or edit `tables/*.tmdl` for mart tables (partitions, columns, types)
- Run schema-discovery codegen scripts (`_tmp_gen_*.py`, `scripts/generate_pbip*`) or blind relationship inference outside §8
- Rewrite ODBC partition SQL on human-imported tables

**Agent must:**
- Implement every **active** row in Design Brief §8 **Power BI relationships** in `relationships.tmdl` before wireframe/visuals that depend on those paths
- Grep human-imported `tables/*.tmdl` for exact entity and `sourceColumn` names — Desktop may prefix schema (e.g. `{schema}_marts fct_{entity}`)

**Agent may:**
- Read existing TMDL to grep exact `sourceColumn` / measure names
- Run MCP ConnectFolder on `...SemanticModel/definition/` (parse only)
- Mark §8 relationship rows **inactive** in TMDL when brief documents ambiguity, high blank keys, or `PFE_XL_USERELATIONSHIP_AMBIGUOUS_PATH` — log reason in execution log

---

## Write scope (strict)

Create and update ONLY:
- `{PBIP_PROJECT}.SemanticModel/definition/relationships.tmdl`
- `{PBIP_PROJECT}.SemanticModel/definition/tables/_KPIs.tmdl`
- `{PBIP_PROJECT}.SemanticModel/definition/model.tmdl` — add `ref table _KPIs` and `ref relationships` if missing
- `{PBIP_PROJECT}.Report/definition/` — `pages/pages.json`, `pages/{pageId}/page.json`, `pages/{pageId}/visuals/{visualId}/visual.json`

Do NOT add BI deliverables elsewhere. Edit TMDL/JSON directly or via Power BI Modeling MCP when available.

---

## Step 0 — Verify human import gate (mandatory STOP if not met)

1. Resolve `PBIP_PROJECT` from disk: sole `.pbip` in `BI_PBIP_DIR` with linked `.Report` + `.SemanticModel/definition/model.tmdl` (ignore stale config comments).
2. Confirm `{PBIP_PROJECT}.Report/definition.pbir` → `../{PBIP_PROJECT}.SemanticModel`.
3. Confirm mart tables exist: `SemanticModel/definition/tables/` contains §8 `fct_*`, `dim_*`, `bridge_*` TMDL files **written by Desktop** (not agent-empty scaffold).
4. **Human confirmation required:** message must include **`Desktop import OK`**, **`Refresh OK`**, or equivalent quote. If only errors pasted, **STOP** — advise human on the **first** native import/refresh error; do not generate partitions.

If scaffold missing or no mart tables on disk, STOP. Tell human to complete the human steps in the Phase 8 header above.

---

## Step 1 — Read the imported model (read-only on mart tables)

Before wiring relationships or writing measures:
1. List tables and columns from `SemanticModel/definition/tables/*.tmdl` (exclude `_KPIs` if present).
2. Note flag column types (boolean vs numeric) — match DAX filters to what Desktop imported (`= 1` / `= 0` for numeric flags).
3. Record exact TMDL **entity** names and `sourceColumn` values — use these in `relationships.tmdl` and report JSON.
4. Read §8 **BI date strategy** and **Power BI relationships** matrix.
5. Do **not** change mart table `tables/*.tmdl`.

---

## Step 1.5 — Wire relationships (mandatory before wireframe/visuals)

Create or update `{PBIP_PROJECT}.SemanticModel/definition/relationships.tmdl` from Design Brief §8 **Power BI relationships**:

1. One relationship per **active** §8 row — many-to-one from fact → dim (or fact → conformed date dim).
2. Use exact entity/column names from Step 1 — not design-brief shorthand if Desktop prefixed table names.
3. Match column **data types** on both sides (date role → date key when `conformed_dim`).
4. When §8 **BI date strategy** = `conformed_dim`: wire each fact `{date_role_column}` → `dim_{date}[{conformed_date_key}]`. If Desktop auto-created hidden auto-date links on the same fact column, prefer the §8 conformed path for model semantics; deactivate duplicate paths only when documented in §8 or execution log to avoid `PFE_XL_USERELATIONSHIP_AMBIGUOUS_PATH`.
5. Skip or mark **inactive** rows where §8 notes high blank rate on the "one" side of the relationship.
6. Add `ref relationships` to `model.tmdl` if missing.
7. Grep result: every active §8 row has a matching `fromColumn` / `toColumn` pair in TMDL. When `conformed_dim`, at least one fact→`dim_{date}` path must exist before using conformed dim on trend axes.
8. **Dim connectivity audit:** For each `dim_*` in §8 **without** `BI role: dbt-only`, grep `relationships.tmdl` for ≥1 active relationship with `toColumn` on that dim's `{pk_column}`. **STOP** if any BI-facing dim is still isolated (orphan dim). Log: dims wired / dims `dbt-only` / any deferrals.

Do not invent relationships not listed in §8 without updating the brief (Feedback Pass 1) or human waiver on the wireframe.

---

## Step 2 — Create governed `_KPIs` measures

Create or update `{PBIP_PROJECT}.SemanticModel/definition/tables/_KPIs.tmdl`.

For every KPI in Design Brief §9:
1. One DAX measure per KPI — never raw column sums in visuals.
2. Match `semantic_models.yml` when `ENABLE_SEMANTIC_LAYER` is true; else Design Brief §9 formulas.
3. `DIVIDE(..., 0)` or `IF(denominator = 0, 0, ...)` for ratios — never BLANK when client expects zero (e.g. Pre-order Share → 0%).
4. Quarter-scoped measures (Churn Rate, Upgrade Rate, `fct_subscription_monthly_snapshots`):
   - `VAR EffectiveQuarter = SELECTEDVALUE(fct_subscription_monthly_snapshots[snapshot_quarter], CALCULATE(MAX(...), ALL(fct_subscription_monthly_snapshots[snapshot_quarter])))`
   - Filter to `EffectiveQuarter` inside `CALCULATE` — never unfiltered lifetime churn
   - Executive page: `snapshot_quarter` slicer when §9 requires
5. Cross-table measures: prefer active §8 relationships first. Use `TREATAS` / `USERELATIONSHIP` only for §8 rows marked inactive or documented alternate paths — do not skip Step 1.5 and rely on DAX workarounds.
6. Display folders from REQUIREMENTS_DOC / §2 subject areas.

`_KPIs` partition: empty import table acceptable (`Table.FromRows({})`).

Add `ref table _KPIs` to `model.tmdl` if missing.

Note gaps early (e.g. `sla_breach_count`, Zoho recognized revenue, credit-note **value**, region for SLA) — add measures only when columns exist in human-imported TMDL; otherwise list as **deferred** on the wireframe.

---

## Step 2.5 — Report analytics & wireframe (mandatory STOP for human approval)

**Do not write `visual.json` until the human approves the wireframe.** Cards-only layouts are insufficient unless the wireframe explicitly marks a question as card-only.

### 2.5.1 Derive pages from analysis (not from a fixed template)

1. Read **REQUIREMENTS_DOC** business questions and **DESIGN_BRIEF_DOC** §2: grain, subject area, primary KPI per question.
2. Read **§3.5** and **§8**: which breakdown dimensions exist on each fact — grep human-imported `tables/*.tmdl`; use **exact** Desktop entity names. **Only use category/group-by columns that passed Phase 7 attribute smoke tests** or are listed as **deferred/waiver** in the execution log.
2b. **Date axis rule (§8 BI date strategy):**
   - **`conformed_dim`:** trend Category = conformed dim column **only if** Step 1.5 created an active path from the measure's base fact to that dim; prefer documented `{conformed_date_key}` over string label columns unless types match and §8 documents the join.
   - **`fact_native`:** trend Category = the fact's **date role column** on the same table as the measure.
   - **Never** put a conformed dim column on Category with a measure from a fact that has no active §8 relationship row — fix Step 1.5 or mark visual **deferred**.
3. For each question, decide:
   - **Roll-up** (single number) → `cardVisual` on Executive and/or detail page
   - **Trend over time** → `lineChart` or `areaChart` (Category = date/month/quarter column)
   - **Compare categories** → `clusteredColumnChart` or `clusteredBarChart` (Category = dim attribute; Y = `_KPIs` measure)
   - **Part-to-whole** → `donutChart` or `100% stackedBarChart` (status mix, order type)
   - **Detail rows** → `tableEx` (SKU rankings, refund/credit-note detail, program limit table)
   - **Filters** → `slicer` (dropdown/list; quarter slicer on `snapshot_quarter` where §9 requires)

4. Map **one page per §2 subject area** (minimum six): Executive Summary | Sales & Orders | Subscriptions | Finance & Payments | Customers | Operations & Partners. Executive answers cross-cutting monthly/quarterly rollups; detail pages answer full question grains.

### 2.5.2 Visual-type selection rules

| Analytical need | Preferred `visualType` | `queryState` buckets |
| --------------- | ---------------------- | -------------------- |
| Single KPI | `cardVisual` | `Data` (not legacy `card` / `Values`) |
| Metric over time | `lineChart` | `Category` + `Y` (no `sortDefinition` on time) |
| Rank / compare partners, programs, SKUs | `clusteredBarChart` or `clusteredColumnChart` | `Category` + `Y`; optional `sortDefinition` desc on measure |
| Status / mix share | `donutChart` | `Category` + `Y` |
| Multi-metric comparison by month | `lineChart` or `clusteredColumnChart` | multiple measures in `Y` |
| Top-N detail | `tableEx` | `Values` — dimensions + `_KPIs` measures |
| Page filter | `slicer` | `Values` |

**Every business question (Q1–Q15) must appear on the wireframe** as at least one visual (card, chart, or table). A question with multiple grains (e.g. Q1: partner × program × month) needs **multiple visuals** or one chart + supporting table — not a single card.

### 2.5.3 Wireframe deliverable (present to human before Step 3)

Output a markdown table per page:

| Page | Visual title | Type | Answers (Q#) | Fields / measures (exact TMDL names) | Slicers on page |
| ---- | ------------ | ---- | ------------ | ------------------------------------ | --------------- |

Include estimated visual count per page. List **deferred** items (missing columns, Phase 7 attribute smoke-test failures, inactive relationships needed, pending Product definitions).

**Category / breakdown field rule:** Every chart `Category` or table dimension column in the wireframe must reference a mart column that **passed Phase 7 attribute smoke tests** (≥ `KPI_BREAKDOWN_MIN_DISTINCT` distinct non-empty values unless waived). If a planned breakdown column failed, mark the visual **deferred** and propose an alternate field from §3.5 or document waiver — do not wire visuals to columns known to be entirely blank.

**STOP.** Ask human to reply **`Wireframe approved`** with edits, or paste add/remove/change rows. Do not generate report JSON until approved.

---

## Step 3 — Build report pages and visuals (after wireframe approval)

Implement only the **approved** wireframe. Deliverable is PBIP report JSON — not a `.txt` handoff.

Inside `{PBIP_PROJECT}.Report/definition/`:
1. `pages/pages.json` — `pageOrder`, `activePageName`
2. `pages/{pageId}/page.json` — `displayName`, width (1280), height (720+ if needed)
3. `pages/{pageId}/visuals/{visualId}/visual.json` — match `report.json` `themeCollection.baseTheme.reportVersionAtImport.visual` (often **2.9.0**); schema `visualContainer/{version}/schema.json`

**PBIR binding rules:**
- KPI tiles: `visualType: "cardVisual"`, bucket **`Data`**, projections include `"active": true`
- Measures: Entity `_KPIs`, Property = exact measure name from `_KPIs.tmdl`
- Columns / slicers: `Property` and `queryRef` must match exact TMDL entity/column — grep `tables/*.tmdl`
- `visual.json` **`name`** must equal the parent folder name (hash)
- Put `$schema` as a valid top-level key (never stripped by shell escaping)
- Formatting keys live under `objects[].properties` — not as siblings of `properties`
- Include `visualContainerObjects.visualHeader` on charts/tables for Service compatibility

**Layout:** stable hex page IDs; explicit `x`, `y`, `width`, `height` on every visual; slicers top row; KPI cards second row on detail pages; charts/tables lower — avoid overlap.

**Wireframe pattern (generic — derive fields from §2/§8 and human TMDL, not from a fixed project):**

| Page type | Typical visuals |
| --------- | ---------------- |
| **Executive** | period slicer; rollup `cardVisual` KPIs; `lineChart` primary metrics by §8 date axis; `clusteredBarChart` top entity attribute |
| **Subject detail** | entity slicers from §8; question KPI cards; trend by §8 date axis; breakdown bar/donut by §3.5-viable attribute; `tableEx` for detail grain |

Human may add/remove rows before **`Wireframe approved`**.

---

## Step 4 — Validate (before handoff)

1. Every §9 metric has a measure in `_KPIs.tmdl` (or documented deferral on wireframe).
2. Every REQUIREMENTS_DOC business question maps to **at least one** visual on the wireframe and on disk.
3. No page is **card-only** unless wireframe marked the page as rollup-only (Executive may be card-heavy but must include ≥1 trend or comparison chart).
4. Every chart **Category** / table breakdown column maps to a column that **passed Phase 7 attribute smoke tests** or is explicitly **deferred** on the wireframe with waiver.
4b. Every **time-trend** chart Category follows §8 **BI date strategy** and has a verified relationship path in `relationships.tmdl` when using `conformed_dim`.
4c. **No orphan `dim_*`:** every dim in §8 without `BI role: dbt-only` has ≥1 incoming fact relationship in `relationships.tmdl`.
5. Report link: `definition.pbir` → `../{PBIP_PROJECT}.SemanticModel`.
6. Visual field grep: every `Property` / `queryRef` in report JSON exists in semantic model TMDL.
7. MCP available: ConnectFolder on `SemanticModel/definition/` — relationships, `_KPIs`, and mart tables parse (offline only).
8. Log §8 relationship count wired vs matrix; note any inactive rows and ambiguous-path deferrals.

### Human handoff (final)

Ask human to:
1. Re-open `{PBIP_PROJECT}.pbip` in Desktop.
2. Confirm relationships from §8 appear in Model view and refresh still succeeds.
3. Confirm no `PFE_XL_USERELATIONSHIP_AMBIGUOUS_PATH` on key slicers/trends (or accept documented inactive paths).
4. Spot-check KPIs that depend on period scope per §9.
5. Reply **`Phase 8 OK`** or paste issues.

If visuals are blank: (1) check Phase 7 attribute smoke-test log; (2) grep field names against TMDL — fix `queryRef` or defer visual; (3) confirm Step 1.5 wired the §8 path for that visual's entities; (4) do not rewrite mart partitions without a Design Brief change.

---

## Known pitfalls (agent scope)

1. Editing human `tables/*.tmdl` partitions → ODBC / refresh regressions. **Do not.**
2. Blind relationship codegen from schema discovery → ambiguous paths. Wire **only** from approved §8 matrix; one row at a time; deactivate per brief when ambiguous.
3. Ratio measures without zero fallback → blank cards. Use `DIVIDE(..., 0)`.
4. Unfiltered snapshot churn → ~2× quarterly rate. Quarter-scope per §9.
5. Visual `queryRef` ≠ TMDL column name → empty visual. Grep before write.
6. `snapshot_quarter` single-value error → use two-argument `SELECTEDVALUE` + `ALL()` default.
7. Flag columns imported as numeric → DAX uses `= 1` / `= 0`, not `TRUE()` / `FALSE()`.
8. TMDL at SemanticModel root → must stay under `definition/` only.
9. MCP ConnectFolder on SemanticModel root → use `...SemanticModel/definition/`.
10. Cascaded "Load was cancelled by previous table" → human fixes **first** table error during import (not agent partition rewrites).
11. Defaulting to **card-only** pages → violates breakdown grains; run Step 2.5 wireframe and get **`Wireframe approved`** before JSON.
12. Legacy `card` + `Values` or schema **2.7.0** when report theme expects **2.9.0** → blank/broken tiles; use `cardVisual` + `Data`, match `report.json` visual schema version.
13. **Assuming an FK is populated because the column exists** → profile tri-state on landed data in Phase 1 §3.5; empty string ≠ NULL.
14. **Choosing the shortest ER path without join-success rates** → compare all candidate paths on SCHEMA_NAME; implement the viable path in Phase 4.
15. **Validating financial KPIs in Phase 7 but not breakdown dimensions** → run attribute smoke tests before Phase 8; one blank category bar means the path failed §3.5.
16. **Conformed date dim imported but Step 1.5 skipped** → dim sits isolated while facts link only to auto-date hierarchies. Wire fact `{date_role_column}` → `dim_{date}[{conformed_date_key}]` per §8 before conformed-dim trend axes.
17. **Mixed date strategy on one visual** → conformed dim on Category + measure from a fact with no §8 relationship to that dim. Follow §8 strategy; fix Step 1.5 or use fact date role column.
18. **Orphan entity dim imported** → `dim_{entity}` in the model with no fact→dim path; customer/partner/program slicers and dim attributes on visuals will not filter measures. Wire per §8 or mark `BI role: dbt-only` and remove from slicer/breakdown wireframe.

---

## Step 5 — Log

Update AI_EXECUTION_LOG Phase 8 row: `PBIP_PROJECT`, human import confirmation (quote), §8 relationships wired count (active/inactive), **dim connectivity audit** (wired / `dbt-only` / orphan), wireframe approval (quote or pending), mart table count, `_KPIs` measure count, report pages/visuals count by type, business-question visual coverage checklist, Phase 7 §3.5 attribute smoke-test cross-check for breakdown visuals, ConnectFolder result (parse only), human Phase 8 sign-off (quote or pending). Do not rewrite mart partitions.
```

> **End of Phase 8 agent prompt**

> **Deprecated (agent must not do):** Auto-generating mart `tables/*.tmdl` with warehouse partition SQL, **blind** `relationships.tmdl` codegen from schema discovery, schema-discovery approval gates, and ODBC pitfall cast matrices. Those caused refresh failures; **human Desktop import** replaces partition codegen. **Approved §8 relationship wiring by the agent is required** — not deprecated.

---

## Client feedback

After delivery, the **client** sends corrections. The **data engineer and analyst** document them in `CLIENT_FEEDBACK_DOC` — no separate agent phase for intake.

### Team workflow (manual)

1. Client says what is wrong or how a metric should be defined.
2. Fill [`client_feedback.md`](client_feedback.md): **What the client said** → **Agreed fix** → **Phases** (use the phase guide in that file).
3. Write the union of phase numbers under **Phases to re-run this cycle**.
4. Run **Feedback Re-run** with `config.md`, `requirements.md`, `design_brief.md`, and `client_feedback.md` attached — **no Pass 2 phrase in the message**. Agent runs Pass 1: sets `design_brief.md` to `Status: pending approval` **first** (even if it still says `approved` from the initial build), updates both docs per client feedback, then **stops**.
5. **Review** `requirements.md` and `design_brief.md`; correct errors; set `Status: approved` on **design_brief.md** only.
6. **Re-run Feedback Re-run** with an explicit Pass 2 phrase in the message (e.g. `Design brief is approved — continue with Pass 2`). Re-attach this prompt with that confirmation.
7. Agent runs Pass 2: implements listed phases 3–8 from the **approved design brief**; skips re-discovery unless new tables are named.
8. Deliver again. Repeat from step 1 if the client sends more changes.

### Phase guide (for the Phases column)

| Phase | Re-run when |
| ----- | ----------- |
| **1** | KPI definition, grain, or **breakdown attribution path** changed → update `requirements.md` (business) and `design_brief.md` §2, **§3.5**, and §9 (technical); **approve design_brief.md** before code |
| **3** | Staging filters or status flags changed |
| **4** | Joins, reconciliation, or intermediate logic changed |
| **5** | Mart columns or grain changed |
| **6** | Semantic layer metrics changed (`ENABLE_SEMANTIC_LAYER: true`) |
| **7** | Run `dbt build` + tests — include whenever 3–6 ran |
| **8** | BI `relationships.tmdl` per §8, `_KPIs` measures, report pages/visuals — **preserve** human-imported `tables/*.tmdl`; agent edits `relationships.tmdl`, `_KPIs.tmdl`, and report JSON |

Pick the **minimum** phases. Do not restart Phase 0. Re-run Phase 2 only if new source tables are required.

---

## FEEDBACK RE-RUN — After client review

**Skills:** `using-dbt-for-analytics-engineering`, `running-dbt-commands` (+ BI tool if Phase 8 listed)
**Prerequisite:** `CLIENT_FEEDBACK_DOC` filled by the team; **Phases to re-run this cycle** is set
**Output:** Updated docs (pass 1) or updated code + passing `dbt build` (pass 2); updated execution log

> **Two passes per feedback cycle** — attach the same prompt both times:
>
> | Pass | When it runs | What the agent does |
> | ---- | ------------ | ------------------- |
> | **Pass 1 (docs)** | **Default** — every time you run Feedback Re-run **unless** your message explicitly requests Pass 2 | Set `DESIGN_BRIEF_DOC` to `Status: pending approval` **first**, update `REQUIREMENTS_DOC` + `DESIGN_BRIEF_DOC` per `CLIENT_FEEDBACK_DOC`, **stop** |
> | **Pass 2 (implement)** | Only when your message says e.g. `Design brief is approved — continue with Pass 2` **and** `DESIGN_BRIEF_DOC` shows `Status: approved` | Run listed phases 3–8 from the approved Design Brief; no doc rewrites |
>
> **Important:** `DESIGN_BRIEF_DOC` may still show `approved` from the initial build. That does **not** mean Pass 1 is done for this feedback cycle. On the first Feedback Re-run after client review, the agent **always** runs Pass 1 unless you explicitly ask for Pass 2 in the same message.

```
You are an analytics engineer implementing client feedback from a completed delivery.

Read config.md and substitute all project variables.
Read CLIENT_FEEDBACK_DOC — every row in Changes, and the "Phases to re-run this cycle" list.
Read REQUIREMENTS_DOC and DESIGN_BRIEF_DOC.

## Step 0 — Which pass? (read the human message first)

`REQUIREMENTS_DOC` has no status field — update it on Pass 1 for business context only. **All dbt and BI implementation follows DESIGN_BRIEF_DOC.**

**Run Pass 2** only when **both** are true:
1. The human message explicitly requests implementation (e.g. `Design brief is approved — continue with Pass 2`, `approved — continue`, `continue with Pass 2`)
2. `DESIGN_BRIEF_DOC` shows `**Status:** approved`

**Otherwise run Pass 1** — including when:
- This is the first Feedback Re-run after the team filled `CLIENT_FEEDBACK_DOC`
- `DESIGN_BRIEF_DOC` still shows `**Status:** approved` from the initial delivery (reset it in Pass 1 step 1)
- The human attached this prompt without an explicit Pass 2 confirmation phrase

Do **not** skip Pass 1 because Status is already `approved`. Do **not** ask the human to confirm before running Pass 1. Do **not** change dbt SQL, semantic layer, or BI assets on Pass 1.

---

### Pass 1 — Documentation only (default)

Do **not** modify dbt models, tests, semantic_models.yml, or BI assets. Do **not** run dbt build.

1. **First action — reset approval gate:** Set the top line of `DESIGN_BRIEF_DOC` to:
   `**Status:** pending approval`
   Do this **before** editing any other content — even if the file already says `approved` from the initial build or a prior cycle.

2. Apply **every** change row in `CLIENT_FEEDBACK_DOC` to documentation only:
   - **REQUIREMENTS_DOC:** business questions, constraints, and notes when definitions changed (no `Status` line on this file)
   - **DESIGN_BRIEF_DOC:** §2, §3.5, and §9 (and §5–§8 when staging, intermediate, mart, or semantic definitions changed). When client feedback reports **empty or wrong breakdown charts**, re-profile landed data in §3.5 and update chosen attribution paths — do not change requirements.md unless the **business definition** of the KPI changed. When feedback reports **time trends not filtering**, **blank date axes**, **isolated dims in Model view** (conformed date dim or entity dims such as customer), or **slicers that do not filter**, update §8 **Dim BI role inventory** and **Power BI relationships**; agent re-runs Phase 8 Step 1.5 on Pass 2.

3. Present a concise summary: what changed per KPI row in each doc, open confirmations flagged in `CLIENT_FEEDBACK_DOC`, and which implementation phases will run after approval (from "Phases to re-run this cycle").

4. **STOP.** Tell the human exactly:
   - Review `REQUIREMENTS_DOC` and `DESIGN_BRIEF_DOC` (`DESIGN_BRIEF_DOC` must still show `Status: pending approval`)
   - Correct any errors in place
   - Set `**Status:** approved` on `DESIGN_BRIEF_DOC`
   - **Re-run this Feedback Re-run prompt** with an explicit confirmation in the message, e.g. `Design brief is approved — continue with Pass 2`

---

### Pass 2 — Implement (human confirmed + Status approved)

Do **not** modify `REQUIREMENTS_DOC` or `DESIGN_BRIEF_DOC` except to fix errors found during build. Do **not** reset Status to `pending approval`.

Verify every `CLIENT_FEEDBACK_DOC` change row is reflected in the approved Design Brief. If docs are out of sync with agreed fixes, run Pass 1 instead (reset Status, update docs, stop) — do not change code.

1. Phase 1 (documentation) is already complete — do not re-run full schema discovery unless `CLIENT_FEEDBACK_DOC` names **new source tables** not in `DESIGN_BRIEF_DOC` §3.

2. Execute only the phases listed under "Phases to re-run this cycle" **except Phase 1**, in ascending order. Build strictly from `DESIGN_BRIEF_DOC` (Phases 3–8 per library prompts).

3. When Phase 7 is listed: run `dbt build` for the affected subgraph (prefer `--select` on changed models).

4. When Phase 8 is listed: **preserve** human-imported mart `tables/*.tmdl`. Update `relationships.tmdl` per §8, `_KPIs.tmdl`, and report JSON per `DESIGN_BRIEF_DOC` §9 and §2. Run **Step 2.5 wireframe** and require human **`Wireframe approved`** before writing visual JSON. Grep human-imported TMDL for exact column names. Require human `Desktop import OK` / `Refresh OK` before first Phase 8 run. Re-apply Phase 8 Step 4 validation (relationship coverage, Q visual coverage, measure count, field grep, ConnectFolder parse).

5. Log results in `AI_EXECUTION_LOG` (feedback cycle summary, models touched, validation queries).

If client feedback is ambiguous, stop and ask the team to clarify `CLIENT_FEEDBACK_DOC` before changing docs or code.
```

---

## KPI Traceability Matrix Template

Populate during Phase 1 (draft in DESIGN_BRIEF_DOC) and finalize in Phase 6 (or Phase 7 when semantic layer disabled).


| Business Question | Source Tables | Staging Models | Intermediate Model | Mart Model | Semantic Metric |
| ----------------- | ------------- | -------------- | ------------------ | ---------- | --------------- |
|                   |               |                |                    |            |                 |


---

## AI Execution Log

Track every phase run. Documenting AI reliability is part of the deliverable.


| Phase | Skill(s) Used                                 | Output                                                | Hallucinations Found | Manual Corrections |
| ----- | --------------------------------------------- | ----------------------------------------------------- | -------------------- | ------------------ |
| 0     | analytics-eng + run-commands                  | Minimal bootstrap (config + empty folders + dbt deps) |                      |                    |
| 1     | analytics-eng + run-commands                  | DESIGN_BRIEF_DOC (pending approval)                   |                      |                    |
| 2     | run-commands + analytics-eng                  | _sources.yml                                          |                      |                    |
| 3     | run-commands + analytics-eng                  | staging SQL + _stg_models.yml                         |                      |                    |
| 4     | analytics-eng                                 | intermediate SQL (relationship layer)                 |                      |                    |
| 5     | analytics-eng                                 | fct_ / dim_ / bridge_ marts                           |                      |                    |
| 6     | semantic-layer + run-commands + analytics-eng | semantic_models.yml (if enabled), _marts__models.yml, README.md |          |                    |
| 7     | run-commands + analytics-eng                  | dbt build pass, grain validation, execution log       |                      |                    |
| 8     | analytics-eng + Power BI MCP / TMDL           | PBIP `_KPIs` + report pages/visuals (human imports marts) |                   |                    |
| F1    | analytics-eng                                 | Feedback Re-run pass 1 — docs pending approval        |                      |                    |
| F2    | analytics-eng + run-commands                  | Feedback Re-run pass 2 — implement per `client_feedback.md` |              |                    |


---

## Quick Reference: Codegen Macros


| Task                              | Macro                 | Used In                              |
| --------------------------------- | --------------------- | ------------------------------------ |
| Scaffold source YAML from live DB | `generate_source`     | Phase 1 (discovery), Phase 2 (build) |
| Scaffold staging SQL from source  | `generate_base_model` | Phase 3                              |
| Scaffold model YAML documentation | `generate_model_yaml` | Phase 3, Phase 6                     |


```bash
# Substitute SCHEMA_NAME, DATABASE_NAME, SOURCE_NAME from config.md

# Full schema discovery (Phase 1)
dbt run-operation generate_source --args '{
  "schema_name": "<SCHEMA_NAME>",
  "database_name": "<DATABASE_NAME>",
  "generate_columns": true
}'

# Batch source generation (Phase 2)
dbt run-operation generate_source --args '{
  "schema_name": "<SCHEMA_NAME>",
  "database_name": "<DATABASE_NAME>",
  "table_names": ["table_a", "table_b", "table_c"],
  "generate_columns": true
}'

# Staging base model (Phase 3)
dbt run-operation generate_base_model --args '{
  "source_name": "<SOURCE_NAME>",
  "table_name": "table_a"
}'

# Model YAML docs (Phase 3, Phase 6)
dbt run-operation generate_model_yaml --args '{
  "model_names": ["model_a", "model_b"]
}'
```

---

## Tips for AI-Assisted Workflows

**Prompting**

- Always declare the skill at the top: `You are an analytics engineer using the <skill> skill.`
- Separate codegen (run command, capture output) from build (use output to write files). Agents do better when these are explicit.
- Batch codegen calls at 3 tables max to limit context drift.
- Phases 2–7 must read `DESIGN_BRIEF_DOC` with `Status: approved` — never re-infer tables or relationships mid-build.
- Read `[config.md](config.md)` at the start of every phase — do not hardcode connection values in prompts.

**Validation**

- Run `dbt compile` after every phase.
- Run `dbt test --select staging` after Phase 3 before building intermediate models.
- Run `dbt show` to verify grain and join cardinality after Phase 4 and Phase 5.
- Run `dbt build --select staging+` in Phase 7 as the final integration check.
- Run **§3.5 KPI attribute smoke tests** in Phase 7 before Phase 8 — financial reconciliation alone is not sufficient.
- Never trust boolean flags or accepted_values the AI derives — verify against live data.

**Common Hallucinations to Watch For**

- Wrong join keys (plausible column names that do not exist or are not FKs)
- Invented column names not in source schema
- Incorrect accepted_values lists (guessed status codes)
- Skipping intermediate and joining staging directly in marts
- MetricFlow join path or grain errors
- Financial formulas not supported by requirements doc or discovered data
- **Assuming a foreign-key column is populated because it exists in the schema**
- **Choosing the most obvious ER join path without landed-data join-success rates (§3.5)**
- **Treating char FK empty strings as valid join keys** (`IS NOT NULL` ≠ populated)
- **Joining a lookup table in SQL but taking breakdown attributes from a different dead path**

**When to Override AI**

- Any financial calculation — verify formula against requirements document
- FK relationships — confirm keys and orphan rates in the warehouse before accepting
- Semantic layer grain — review against actual BI query patterns
- Design Brief classification — correct fact / dim / bridge labels in DESIGN_BRIEF_DOC before Phase 2
- Client feedback — team fills `client_feedback.md` first; run **Feedback Re-run** twice (docs → approve → implement)

**Client feedback**

- No separate intake agent phase — DE/analyst own `client_feedback.md`
- List the minimum phases to re-run; do not rebuild 0–7 unless necessary
- **Pass 1 is the default** on Feedback Re-run — agent resets `Status: pending approval` on **design_brief.md first** (even if still `approved` from initial build), updates docs, stops
- **Pass 2** only when the human message explicitly says e.g. `Design brief is approved — continue with Pass 2` and **design_brief.md** shows `Status: approved`

---

## Future Extension: Warehouse MCP Discovery

This library uses **dbt codegen** for schema discovery. When Postgres or Redshift MCP servers are available, an optional Phase 1 supplement can list schemas, tables, and columns via MCP on **SCHEMA_NAME** (landed warehouse data) before running `generate_source` — **after Phase 0 bootstrap**. MCP replaces manual schema inspection only, not the approval gate or naming conventions.

**Do not require upstream operational database access** (e.g. original MySQL/CRM) in phase prompts — after ETL, `SCHEMA_NAME` is the source of truth for §3.5 viability profiling.

MCP is **optional**. Client feedback uses `client_feedback.md` plus **Feedback Re-run** — no automated audit required.

```text
Initial build:
  Phase 0 → 1 → approve design_brief → 2–7 → human Desktop mart import → 8 (KPIs + report) → deliver

Client feedback:
  client comments → team fills client_feedback.md → Feedback Re-run Pass 1 (reset Status, update docs, stop) → human approves design_brief → Feedback Re-run Pass 2 (explicit phrase in message) → deliver
```

Do not use MCP and codegen in conflicting ways — MCP informs the relationship graph; codegen scaffolds YAML and SQL.