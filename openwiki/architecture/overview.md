---
type: Architecture Overview
title: WA School Compare architecture overview
description: How the Streamlit app, page scripts, shared data client boundary, chart helpers, Gemini chat agent and offline analysis fit together, including caching, session state, failure fallbacks and the district-only spending constraint.
tags: [streamlit, architecture, socrata, ospi, gemini, plotly, session-state]
relatedPages:
  - ../workflows/new-school-year-refresh.md
  - ../domain/dataset-vocabulary.md
  - ../workflows/streamlit-pages.md
  - ../workflows/chat-agent.md
  - ../concepts/data-suppression-and-missing-values.md
  - ../operations/deployment-and-ci.md
  - ../quickstart.md
  - ../testing/testing.md
  - ../domain/improvement-benchmarks-analysis.md
openwiki:
  roles: [architecture]
  change_kinds: [lifecycle, data-flow]
  source_paths: [app.py, pages/1_comparison.py, pages/2_explorer.py, pages/3_chat.py, pages/4_correlations.py, config/settings.py, config/datasets.yaml, src/viz/charts.py, src/chat/agent.py, src/chat/tools.py, src/chat/prompts.py]
  symbols: [main, _get_homepage_stats, get_client, get_settings, ChatAgent, execute_tool, _build_page_context]
  test_paths: [tests/test_combined.py, tests/test_data_resilience.py, tests/test_tools.py, tests/test_grade_levels.py]
  validation_commands: ["pytest tests/ -q"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:12:39.228Z
sources:
  - id: openwiki-source-17dded95897e01ee430228e3
    resource: repo://app.py
  - id: openwiki-source-aa793f0f6cb5aaf9cbbf6fad
    resource: repo://config/datasets.yaml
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
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-4a0d984fddb3179a226812cf
    resource: repo://src/chat/agent.py
  - id: openwiki-source-08bfe1720e575ccaefec929d
    resource: repo://src/chat/prompts.py
  - id: openwiki-source-90d95d5c334bf37ccc2f78ee
    resource: repo://src/chat/tools.py
  - id: openwiki-source-c80b28498ec09977eb0f256b
    resource: repo://src/viz/charts.py
  - id: openwiki-source-af1fbccfc0a9f512fa4c0f63
    resource: repo://tests/test_combined.py
  - id: openwiki-source-53eaf854b116889f40bce63d
    resource: repo://tests/test_data_resilience.py
  - id: openwiki-source-d0511882044cf63d6ecbe87a
    resource: repo://tests/test_grade_levels.py
  - id: openwiki-source-329d3340727cbc5339354e77
    resource: repo://tests/test_tools.py
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:12:39.228Z" }
---

# Architecture overview

WA School Compare is a single-process **Streamlit** app. `app.py` is the entry script and its home page; Streamlit's multipage convention runs `pages/*.py` as separate scripts. The app reads public Washington OSPI data from the data.wa.gov Socrata API plus local F-196 spending files and renders it with Plotly. It has no database and no backend service of its own. The only external network dependencies visible from this wiki are the Socrata API and the Gemini API used by the chat page.

```mermaid
flowchart LR
  subgraph UI["Streamlit pages"]
    A["app.py home"]
    P1["pages/1_comparison.py"]
    P2["pages/2_explorer.py"]
    P3["pages/3_chat.py"]
    P4["pages/4_correlations.py"]
  end
  C["src/data/client.py OSPIClient via get_client"]
  CB["src/data/combined.py batch frames"]
  V["src/viz/charts.py figure builders"]
  AG["src/chat/agent.py ChatAgent"]
  PR["src/chat/prompts.py SYSTEM_PROMPT"]
  T["src/chat/tools.py execute_tool"]
  CFG["config/settings.py get_settings"]
  S["data.wa.gov Socrata and local F-196 files"]
  G["Gemini API"]
  A --> C
  A --> CB
  P1 --> C
  P2 --> C
  P4 --> CB
  P1 --> V
  P2 --> V
  P4 --> V
  P3 --> AG
  AG --> PR
  AG --> T
  AG --> G
  T --> C
  T --> CB
  C --> S
  CFG -.-> A
  CFG -.-> P1
  CFG -.-> AG
```

*Runtime dependency graph. Solid arrows are calls observed in page and tool code; Streamlit's sidebar navigation between pages is not drawn. `src/data/` is described only from its callers (see Scope boundary).*

## Layers and ownership

| Layer | Files | Responsibility |
|---|---|---|
| Entry / home | `app.py` | Page config, live homepage stats, background cache warming, dataset validation banner |
| Pages | `pages/1_comparison.py`, `2_explorer.py`, `3_chat.py`, `4_correlations.py` | One script per page; see [Streamlit pages](../workflows/streamlit-pages.md) and [Chat agent](../workflows/chat-agent.md) |
| Charts | `src/viz/charts.py` | `create_*` and helper functions that build Plotly figures from dicts, lists, DataFrames or model dataclasses. No Streamlit or data-client calls |
| Chat | `src/chat/` | `ChatAgent` (Gemini function-calling loop), `tools.py` (tool schemas and `execute_tool`), `prompts.py` (system prompt) |
| Config | `config/settings.py`, `config/datasets.yaml` | Settings from environment, `DATASET_IDS`, grade and subgroup vocabulary. See [Dataset vocabulary](../domain/dataset-vocabulary.md) and, for dataset IDs and year defaults that change each school year, [New school-year refresh](../workflows/new-school-year-refresh.md) |
| Data access | `src/data/{client,models,combined}.py` | `OSPIClient`, dataclasses, district and school batch frames. Excluded from this wiki by `.openwikiignore` (pattern `data/`); not inspected |
| Offline analysis | `analysis/`, `docs/` | Not imported at runtime. See [Improvement benchmarks](../domain/improvement-benchmarks-analysis.md) |

## Startup and the home page

`app.py` calls `st.set_page_config` at import, then `main()` runs on each Streamlit rerun. On the first run in a browser session, `main()` sets `st.session_state.cache_warmed` and starts a daemon thread that calls `get_all_district_data()` and `get_all_school_data()`, so that later Correlations and chat analysis calls can reuse the loaded batches. Errors in that thread are logged only.

On every render, `main()` calls `client.validate_datasets()`. Any dataset that is not valid is named in a sidebar warning ("Data sources unavailable: ..."). A failure of the check itself is logged and does not stop the page. Whether `validate_datasets()` is itself cached is decided inside `src/data` and is not verified here.

The home stats come from `_get_homepage_stats()`, decorated with `@st.cache_data(ttl=86400, show_spinner=False)`. It runs three count queries against `DATASET_IDS["enrollment"]` for 2024-25 through `client._query` (a private method). If a query returns no rows, or any exception is raised, it returns the hard-coded fallbacks **295** districts, **2,400** schools and **1,100,000** students. Because `OSPIClient._query` returns `[]` on API errors (see [Caching and failure behavior](#caching-and-failure-behavior)), a failed Socrata call usually takes the empty-result fallback path, not the exception path. The home page therefore can show the fallback numbers without any warning in the logs.

## Pages and the data client boundary

Each page script calls `get_client()` from `src.data.client` and invokes client methods directly (`search_districts`, `search_schools`, `get_assessment_data`, `get_demographics`, `get_graduation_data`, `get_staffing_data`, `get_spending_data`, `get_spending_trend`, `get_enrollment_trend`, `get_spending_by_category`, `get_available_years`, `get_district_by_code`, `get_school_by_code`). The Correlations page reads whole-state batch frames from `src.data.combined` instead. Chat tools use the same two entry points. Pages never call Socrata directly, and charts never fetch data.

Each Streamlit rerun re-executes the page script, so the call count grows with the selection. For example, the Comparison page issues assessment, demographic, graduation and staffing calls for every selected entity, adds spending, trend, enrollment and category calls for districts, and makes eight more assessment calls per entity inside the Subgroup Analysis expander. The client read methods appear to be wrapped by Streamlit's cache decorator (the tests bypass it through `__wrapped__`). Their TTLs and cache keys are defined in `src/data` and are not verified here.

## Chat agent lifecycle

The Chat page first checks `settings.has_google_key`. Without `GOOGLE_API_KEY` it shows an error and an information box, then returns before creating any agent. With a key, it creates one `ChatAgent` per Streamlit session and stores it in `st.session_state.agent`. The conversation itself lives in `st.session_state.messages`. `ChatAgent` holds no history of its own.

On each user message, the page builds a history list from all earlier messages and passes it, the prompt, and a page-context string to `ChatAgent.chat`. `chat()` then builds a fresh Gemini chat session with that history, sends the message, and runs a tool loop:

```mermaid
sequenceDiagram
  participant U as User
  participant CP as Chat page
  participant AG as ChatAgent
  participant G as Gemini API
  participant T as execute_tool
  U->>CP: submit question
  CP->>AG: chat(prompt, history, context)
  AG->>G: send_message with history
  G-->>AG: response
  loop while response has function_calls
    AG-->>CP: Fetching data marker
    AG->>T: first function call only
    T-->>AG: markdown result
    AG->>G: send_message with function response
    G-->>AG: response
  end
  AG-->>CP: response text
  CP->>U: render streamed reply
```

*Chat turn: the agent yields text chunks to the page, runs at most one tool per model response, and repeats until the model returns text without a function call.*

Several details matter when changing this flow:

- Only `response.function_calls[0]` is executed for each response. If Gemini returns several calls in one response, the rest are ignored for that round.
- A tool result is returned to the model as a markdown string inside `{"result": ...}`. Tools do not return structured data.
- If `context` is non-empty, the system instruction for that call is `SYSTEM_PROMPT` plus the context. The context is built from session state and query params (see [Session state](#session-state-is-the-cross-page-bus)).
- Model settings come from `config/settings.py`: `gemini-3-flash-preview`, temperature 0.3, and a 4096 output-token limit.
- An exception anywhere in a turn, including one raised by `execute_tool`, propagates to the page. The page shows "Sorry, I encountered an error: ..." as the assistant reply and stores that text in history. `execute_tool` does not catch exceptions.

`ChatAgent.get_response()` is a non-streaming wrapper around `chat()`. The Chat page does not call it.

## Session state is the cross-page bus

Streamlit session state carries context between pages:

- **Comparison** writes `st.session_state.selected_entities`, a list of `{id, name, type}` dicts capped at 5 by a hard-coded limit. The Chat page reads the names of these entities.
- **Explorer** writes `type`, `id` and `year` to `st.query_params` on every successful render. It also reads them back on load to pre-select the year and to load an entity directly by code when no search is active.
- **Chat** builds its page context in `_build_page_context()` from `selected_entities` and the Explorer query params. The result is passed to the agent as `[SESSION CONTEXT] ... [END CONTEXT]`, which is appended to the system prompt for that turn only.
- **Correlations** stores `x_metric` and `y_metric` in session state so the suggested-analysis buttons can set both axes before a rerun.

The 5-entity limit is a literal in `pages/1_comparison.py`. The `Settings.MAX_COMPARISON_ENTITIES` constant is not referenced there, so changing it alone has no effect.

## District-only spending constraint

F-196 spending data exists only at the district level. The rule appears in each layer:

- Comparison and Explorer call the spending methods (`get_spending_data`, `get_spending_trend`, `get_enrollment_trend`, `get_spending_by_category`) only when the entity type is `District`. The Comparison page shows an information note when schools are selected.
- The Chat system prompt says spending is "ONLY available at the DISTRICT level", and the `get_spending_data` tool description says so too. The tool's no-data message repeats the rule.

Spending years use the short form. Comparison and Explorer derive it with `school_year[2:]`, so `"2023-24"` becomes `"23-24"`. The chat tool expects the same short form and defaults to `"24-25"`.

## Caching and failure behavior

- `Settings.CACHE_TTL_SECONDS` is 86400 (24 hours). No code in the repository references it. The Streamlit cache decorator on `_get_homepage_stats` uses a literal `ttl=86400` instead.
- `OSPIClient._query` returns `[]` on any API error. Tests verify this for connection errors, generic exceptions, and success. Pages and tools therefore see "no data" rather than a crash. The UI then shows warnings such as "No assessment data available" or "Insufficient subgroup data".
- Chart helpers fail soft too. With no rows, each `create_*` function returns an empty figure with a centred message from `_empty_chart()`.
- Settings are read once. `config/settings.py` loads `.env` and reads environment variables as class attributes at import. `get_settings()` returns one cached instance. Changing an environment variable therefore needs a process restart.

## Charts and suppression

`src/viz/charts.py` is a set of figure builders. Its only project imports are the dataclasses in `src/data/models.py`. Each builder returns a `plotly.graph_objects.Figure`. The achievement chart marks suppressed rows with a `*` annotation. Comparison and Explorer print `add_suppression_footnote()` beneath some charts and tables; the text reads "Data suppressed to protect student privacy (n<10)". Chat tool outputs add a `(suppressed*)` marker and the same privacy note. For the meaning of suppression and missing values, see [Data suppression and missing values](../concepts/data-suppression-and-missing-values.md).

## Correlations and the chat analysis tool

The Correlations page loads the district or school batch frame from `src.data.combined`. It stops with an error if the frame is empty. It uses `METRICS` for the district view and `SCHOOL_METRICS` for the school view, which excludes spending and graduation. Its scatter plot comes from `create_correlation_scatter`.

The `analyze_correlation` tool uses the same district batch (`get_all_district_data`). It requires at least three districts that have both metrics, and reports a Pearson `r` and an R-squared from a first-degree polynomial fit. The tool's `x_metric` and `y_metric` arguments are limited by enum lists in `TOOL_SCHEMAS`. Adding a metric therefore means changing `src/data/combined.py` and both enum lists in `src/chat/tools.py` together. See [Chat agent](../workflows/chat-agent.md#extension-recipes) for the recipe.

## Runtime configuration and dependencies

- `pyproject.toml` requires Python 3.11 or later. Runtime dependencies are `streamlit`, `pandas`, `plotly`, `sodapy`, `google-genai`, `python-dotenv`, `pyyaml` and `openpyxl`. The `dev` dependency group (a PEP 735 `[dependency-groups]` table, not an extra) adds `pytest`, `pytest-cov` and `ruff`. The file has no `[build-system]` table because the project is a flat Streamlit app run from source, not an installable package.
- `config/settings.py` reads `SOCRATA_APP_TOKEN`, `GOOGLE_API_KEY`, `ANTHROPIC_API_KEY` and `OPENAI_API_KEY`. `GOOGLE_API_KEY` gates the Chat page and configures the Gemini client. The Anthropic and OpenAI keys are reserved: no code outside `Settings` references them. How `SOCRATA_APP_TOKEN` is applied is inside `src/data` and is not verified here.
- `config/datasets.yaml` is a documentation mirror. The comment in `settings.py` says `DATASET_IDS` is loaded from it, but no Python file in the repository reads it. `DATASET_IDS` in `config/settings.py` is the map the code uses. Keep both in sync when a dataset changes, as described in [Dataset vocabulary](../domain/dataset-vocabulary.md) and [New school-year refresh](../workflows/new-school-year-refresh.md).
- Year defaults are not centralized. `Settings.DEFAULT_YEAR` is `"2023-24"`, but no code references it. The Comparison and Explorer pages hard-code `"2023-24"` as the fallback year list when no years are available. The chat tools hard-code their own defaults in both the schema and `execute_tool`: `2023-24` for assessment, graduation and staffing, `2024-25` for demographics, and the short form `24-25` for spending. The homepage stats in `app.py` query `2024-25` directly, and the year ranges quoted in `SYSTEM_PROMPT` are plain text. `STUDENT_GROUP_YEAR_ALIASES` holds its own cut-off years. Changing the school year therefore means editing each of these literals; see [New school-year refresh](../workflows/new-school-year-refresh.md).
- Deployment and the CI setup are covered in [Deployment and CI](../operations/deployment-and-ci.md). For a first local run, see [Quickstart](../quickstart.md).

## Tests that matter

- `tests/test_data_resilience.py` checks that `_query` returns `[]` on errors, the zero-enrollment percentage fix, the dynamic F-196 year columns, and pagination.
- `tests/test_tools.py` checks the eight tool schemas, the Gemini tool conversion, and the formatted output of `execute_tool` for search, assessment and suppression cases.
- `tests/test_combined.py` and `tests/test_grade_levels.py` pin the metric counts and the grade-code vocabulary.
- No test imports `app.py` or a page script. Page behavior is checked by hand with `streamlit run app.py`. See [Testing](../testing/testing.md).

## Change navigation

- Read this page first when a change spans more than one page, touches caching, or crosses the data/UI boundary.
- Adding a metric end to end touches `src/data/combined.py` (`METRICS` and `SCHOOL_METRICS`), the enum lists in `analyze_correlation`, and the Correlations page text if it lists counts.
- Adding a dataset or school year means updating `DATASET_IDS` and `config/datasets.yaml` together, then following [Dataset vocabulary](../domain/dataset-vocabulary.md). The school-year roll-over touchpoints are `DATASET_IDS`, the year literals in `pages/1_comparison.py`, `pages/2_explorer.py`, `src/chat/tools.py` and the `app.py` homepage query, the year ranges in `src/chat/prompts.py`, and the `STUDENT_GROUP_YEAR_ALIASES` cut-offs. The step-by-step procedure is in [New school-year refresh](../workflows/new-school-year-refresh.md).
- Each page builds its own sidebar and status widgets. For the page-by-page pattern see [Streamlit pages](../workflows/streamlit-pages.md).
- Narrow validation: `pytest tests/test_combined.py tests/test_data_resilience.py -q`. Run `pytest tests/ -q` for the full set.

## Scope boundary

`src/data/` matches the ignore rule `data/` and was not inspected. It is described here only as seen from callers and tests: the methods named above and the batch functions `get_all_district_data` and `get_all_school_data`. Any claim about its internals, cache keys, TTLs or the Socrata query logic is unverified. Analysis material under `analysis/` and `docs/` is offline and is not part of the runtime graph.
