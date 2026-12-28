---
type: Quickstart
title: WA School Compare wiki quickstart
description: Entry point to the OpenWiki for the WA School Compare Streamlit app - what the app is, the wiki map, a task-routing table (including the new school-year workflow) with source entry points, tests and validation commands, key facts, and the backlog of areas the wiki does not cover (src/data/).
tags: [quickstart, streamlit, ospi, navigation, routing]
openwiki:
  roles: [repository]
  validation_commands: ["pytest tests/ -q", "ruff check ."]
sources:
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-fcd036c2eed7840036a7155d
    resource: repo://.github/workflows/requirements-sync.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-e119253b3c3737247dc63f2a
    resource: repo://.openwikiignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-490368ade66ca30dfdac4faf
    resource: repo://analysis/benchmarks.py
  - id: openwiki-source-968204141b3124543370ca68
    resource: repo://analysis/README.md
  - id: openwiki-source-17dded95897e01ee430228e3
    resource: repo://app.py
  - id: openwiki-source-9c5fc04f7e107f028c450dc9
    resource: repo://config/settings.py
  - id: openwiki-source-9934abe07028007daf027492
    resource: repo://pages/1_comparison.py
  - id: openwiki-source-424d1b7f4c3db106e2e45143
    resource: repo://pages/2_explorer.py
  - id: openwiki-source-6640e067252304b63d1016b7
    resource: repo://pages/3_chat.py
  - id: openwiki-source-70c77ebe85be6e88446fa31f
    resource: repo://pages/4_correlations.py
  - id: openwiki-source-05ccef8d4cf1698187f20464
    resource: repo://pyproject.toml
  - id: openwiki-source-4a0d984fddb3179a226812cf
    resource: repo://src/chat/agent.py
  - id: openwiki-source-90d95d5c334bf37ccc2f78ee
    resource: repo://src/chat/tools.py
  - id: openwiki-source-c80b28498ec09977eb0f256b
    resource: repo://src/viz/charts.py
  - id: openwiki-source-f8a9d69cd1dbca11d32f50ca
    resource: repo://tests/test_client_helpers.py
  - id: openwiki-source-af1fbccfc0a9f512fa4c0f63
    resource: repo://tests/test_combined.py
  - id: openwiki-source-53eaf854b116889f40bce63d
    resource: repo://tests/test_data_resilience.py
  - id: openwiki-source-d0511882044cf63d6ecbe87a
    resource: repo://tests/test_grade_levels.py
  - id: openwiki-source-d3c9c57e1b60bfc378d0ee28
    resource: repo://tests/test_models.py
  - id: openwiki-source-329d3340727cbc5339354e77
    resource: repo://tests/test_tools.py
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:12:39.228Z" }
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:12:39.228Z
---

# WA School Compare - wiki quickstart

WA School Compare is a Streamlit app that compares Washington State schools and districts (achievement, demographics, graduation, staffing, district spending) using public OSPI data from the data.wa.gov Socrata API and local F-196 spending files. It has a Gemini-powered chat page and an offline analysis toolkit. Source code and tests are authoritative; the project [README](../README.md) is the human intro, and [AGENTS.md](../AGENTS.md) describes when to use this wiki.

Use this page as a router: find your change area in the table below, open the linked page only for the context you need, then confirm against the listed source and tests.

## Wiki map

- [Architecture overview](architecture/overview.md): layers, data flow, caching, session state, constraints.
- [Data suppression, missing values and display rules](concepts/data-suppression-and-missing-values.md): suppressed small cells (n<10), missing or NaN values, N/A versus zero, and the literal `NULL` strings in analysis inputs.
- [Streamlit pages and charts](workflows/streamlit-pages.md): home, Comparison, Explorer, Correlations, and the shared chart helpers.
- [Chat agent](workflows/chat-agent.md): Gemini function-calling loop and the eight tools.
- [Dataset IDs and query vocabulary](domain/dataset-vocabulary.md): dataset IDs, grade codes, student-group spellings, year aliases.
- [New school-year refresh](workflows/new-school-year-refresh.md): cross-system checklist for adding an OSPI school year (dataset IDs, year literals, alias cut-offs, benchmark map, prompts, tests, docs).
- [Improvement benchmarks analysis](domain/improvement-benchmarks-analysis.md): offline `analysis/` scripts and the figures they regenerate.
- [Setup, deployment and CI](operations/deployment-and-ci.md): env vars, Streamlit Cloud, dev container, workflows.
- [Testing](testing/testing.md): test map and narrow commands.

```mermaid
flowchart LR
    User([Browser]) --> App["app.py (home)"]
    App --> Pages["pages/1-4 (Comparison, Explorer, Chat, Correlations)"]
    Pages --> Charts["src/viz/charts.py"]
    Pages --> Data["src/data/ (excluded from wiki)"]
    Pages --> Chat["src/chat/agent.py + tools.py"]
    Chat --> Data
    Chat --> Gemini[(Gemini API)]
    Data --> Socrata[(data.wa.gov Socrata)]
    Settings["config/settings.py"] --> App
    Settings --> Pages
    Settings --> Chat
    Analysis["analysis/ (offline, not imported)"] -.-> Socrata
```

## Task routing

| Change area | Page | Entry points | Key symbols | Tests | Minimal validation |
|---|---|---|---|---|---|
| Add/change a chat tool | [Chat agent](workflows/chat-agent.md) | `src/chat/tools.py`, `src/chat/prompts.py` | `TOOL_SCHEMAS`, `execute_tool`, `GEMINI_TOOLS`, `SYSTEM_PROMPT` | `tests/test_tools.py` | `pytest tests/test_tools.py -q` |
| Change chat loop / session context | [Chat agent](workflows/chat-agent.md) | `src/chat/agent.py`, `pages/3_chat.py` | `ChatAgent.chat`, `_build_page_context` (in `pages/3_chat.py`) | none (manual) | `streamlit run app.py` |
| Suppression, n<10, N/A vs zero | [Data suppression and display rules](concepts/data-suppression-and-missing-values.md) | `src/viz/charts.py`, `pages/1_comparison.py`, `pages/2_explorer.py`, `src/chat/tools.py` | `add_suppression_footnote`, `is_suppressed` | `tests/test_tools.py` (suppressed case), `tests/test_models.py` (suppression defaults) | `pytest tests/test_tools.py -q` |
| Changing a school year: new dataset IDs, year defaults, alias cut-offs | [New school-year refresh](workflows/new-school-year-refresh.md), then [Dataset vocabulary](domain/dataset-vocabulary.md) | `config/settings.py` (`DATASET_IDS`, `STUDENT_GROUP_YEAR_ALIASES`, `DEFAULT_YEAR`), `pages/`, `src/chat/prompts.py`, `analysis/benchmarks.py` | `DATASET_IDS`, `STUDENT_GROUP_YEAR_ALIASES`, `student_group_for_year` | `tests/test_grade_levels.py` | `pytest tests/test_grade_levels.py -q` |
| Grade/group/subgroup values, dataset ID lookups | [Dataset vocabulary](domain/dataset-vocabulary.md) | `config/settings.py` (`config/datasets.yaml` is referenced only by a comment there) | `DATASET_IDS`, `GRADE_LEVELS`, `STUDENT_GROUP_YEAR_ALIASES`, `grade_code`, `student_group_for_year` | `tests/test_grade_levels.py` | `pytest tests/test_grade_levels.py -q` |
| Comparison / Explorer UI | [Streamlit pages](workflows/streamlit-pages.md) | `pages/1_comparison.py`, `pages/2_explorer.py` | `selected_entities`, `st.query_params` | none (manual) | `streamlit run app.py` |
| Correlation metrics / scatter | [Streamlit pages](workflows/streamlit-pages.md), [Chat agent](workflows/chat-agent.md) | `pages/4_correlations.py`, `src/viz/charts.py`, `src/data/combined.py` (excluded) | `create_correlation_scatter`, `METRICS`, `SCHOOL_METRICS` (defined in the excluded module) | `tests/test_combined.py` | `pytest tests/test_combined.py -q` |
| Chart functions | [Streamlit pages](workflows/streamlit-pages.md) | `src/viz/charts.py` | `create_*`, `add_suppression_footnote` | none (manual) | `streamlit run app.py` |
| Data client behavior, models | [Architecture](architecture/overview.md), [Testing](testing/testing.md) | `src/data/` (excluded from wiki; see backlog) | client and model symbols live in the excluded package | `tests/test_data_resilience.py`, `tests/test_client_helpers.py`, `tests/test_models.py` | `pytest tests/test_data_resilience.py -q` |
| Home page stats / cache warming | [Architecture](architecture/overview.md) | `app.py` | `_get_homepage_stats`, `main` | none (manual) | `streamlit run app.py` |
| Benchmark analysis | [Improvement benchmarks](domain/improvement-benchmarks-analysis.md) | `analysis/benchmarks.py`, `analysis/fetch.py`, `analysis/artifact_data.py` | `cells`, `ASSESSMENT_DATASETS` | none | `python analysis/benchmarks.py summary` |
| Env vars, deploy, CI, dev container | [Deployment and CI](operations/deployment-and-ci.md) | `pyproject.toml`, `.streamlit/config.toml`, `.devcontainer/devcontainer.json`, `.github/workflows/`, `.github/dependabot.yml` | - | - | `ruff check .` |

Expensive or conditional: `python analysis/benchmarks.py all --refresh` re-downloads about 200k assessment rows (run only after OSPI publishes a new year). Live-API behavior is not covered by tests.

## Validation commands

Both commands come from the dev tooling in `pyproject.toml`: `pytest` collects from `tests/` with `.` on the import path, and `ruff` uses line length 100, target `py311`, and rules `E`, `F`, `I`, `UP` with `E501` ignored. The `dev` dependency group (pytest, pytest-cov, ruff) is installed by `uv sync --frozen`. Do not use `pip install -e`: `pyproject.toml` has no `[build-system]` table, so there is no editable install ([Setup, deployment and CI](operations/deployment-and-ci.md)).

- Full suite: `pytest tests/ -q`
- Lint: `ruff check .`
- Narrow: the per-row commands in the table above. Run `streamlit run app.py` for UI changes, since no test renders a page.

No GitHub Actions workflow runs `pytest` or `ruff`. The five workflows in `.github/workflows/` are Claude review on pull requests, security scanning, the OpenWiki update (on push to `main`, a weekly schedule and manual dispatch), `requirements-sync` (checks that `requirements.txt` matches `uv.lock`), and Dependabot auto-merge. So run both commands locally before pushing.

## Key facts

- The app is a multipage Streamlit app: `app.py` is the home page and `pages/` holds Comparison, Explorer, Chat and Correlations.
- Spending (F-196) exists only for districts. The Explorer spending section and the Correlations spending metric are gated to District.
- Query values must be the literal dataset strings (`"03"`, `"Hispanic/ Latino of any race(s)"`), not display labels. Use `Settings` helpers to convert between them ([Dataset vocabulary](domain/dataset-vocabulary.md#settings-and-secrets)).
- Suppressed small cells (n<10) are footnoted with `*` rather than shown as zero; see [Data suppression and display rules](concepts/data-suppression-and-missing-values.md) for the full rule set.
- The Comparison cap of 5 entities is hard-coded in `pages/1_comparison.py`. `Settings.MAX_COMPARISON_ENTITIES` and `Settings.DEFAULT_YEAR` are defined in `config/settings.py` but no page or chat tool reads them, so changing them alone has no effect.
- Assessment subjects are `ELA`, `Math`, and `Science`; the Explorer page says Science is tested only in grades 5, 8, and 11 ([Streamlit pages](workflows/streamlit-pages.md#subject-selectors)).
- The analysis toolkit is offline. It is not imported by the app and is run from the command line ([Improvement benchmarks](domain/improvement-benchmarks-analysis.md)).

## Backlog

- `src/data/` (Socrata client, dataclass models, and the `combined.py` metric registry): this path is excluded by the `data/` pattern in `.openwikiignore`, so the wiki does not document it. The app still imports `src.data.client` and `src.data.combined`, so pages and the chat tools are documented only through their consumers and through the tests that cover this package. Changing the ignore rules is a maintainer decision outside this wiki update.
- `config/datasets.yaml`: the only reference in visible code is a comment in `config/settings.py` saying `DATASET_IDS` is loaded from it. Any loader would sit in the excluded `src/data/`, so treat `DATASET_IDS` in `settings.py` as the value the app uses.
- Live Socrata and Gemini behavior: not covered by tests and not reproducible offline.
