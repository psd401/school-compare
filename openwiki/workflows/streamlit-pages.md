---
type: Workflow
title: Streamlit pages and chart helpers
description: Behavior of the home, Comparison, Explorer and Correlations Streamlit pages and the shared Plotly chart functions in src/viz/charts.py, including session state keys, URL query param contracts, lazy loading, district-only spending and known stale text.
tags: [streamlit, plotly, comparison, explorer, correlations, session-state, query-params]
openwiki:
  roles: [workflow]
  change_kinds: [ui, charts, session-state]
  source_paths: [pages/1_comparison.py, pages/2_explorer.py, pages/3_chat.py, pages/4_correlations.py, app.py, src/viz/charts.py]
  symbols: [create_achievement_comparison, create_score_distribution, create_correlation_scatter, create_trend_chart, create_multi_entity_trend_chart, create_spending_breakdown_chart, add_suppression_footnote, SUGGESTED_ANALYSES]
  test_paths: [tests/test_combined.py]
  invariants:
    - Comparison allows at most 5 entities in st.session_state.selected_entities.
    - Spending is requested only for District entities.
    - Explorer mirrors type, id and year into st.query_params.
    - Assessment subject selectors offer ELA, Math and Science.
  validation_commands: ["pytest tests/test_combined.py -q"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:14:53.212Z
sources:
  - id: openwiki-source-17dded95897e01ee430228e3
    resource: repo://app.py
  - id: openwiki-source-9934abe07028007daf027492
    resource: repo://pages/1_comparison.py
  - id: openwiki-source-424d1b7f4c3db106e2e45143
    resource: repo://pages/2_explorer.py
  - id: openwiki-source-6640e067252304b63d1016b7
    resource: repo://pages/3_chat.py
  - id: openwiki-source-70c77ebe85be6e88446fa31f
    resource: repo://pages/4_correlations.py
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-c80b28498ec09977eb0f256b
    resource: repo://src/viz/charts.py
  - id: openwiki-source-af1fbccfc0a9f512fa4c0f63
    resource: repo://tests/test_combined.py
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:14:53.212Z" }
---

# Streamlit pages and chart helpers

Every page gets its data through `get_client()` (an `OSPIClient` defined in the excluded `src/data/` package) and draws charts with the functions in `src/viz/charts.py`. The home page, Comparison, Explorer, Chat and Correlations are plain Streamlit scripts. Home, Comparison, Explorer and Chat wrap their rendering in `main()`, while Correlations runs at module level with no `main()` function. Streamlit reruns the whole script on every widget interaction, so the sections below describe what runs on each rerun. There are no automated UI tests for these pages; see [Testing](../testing/testing.md). Architecture context: [overview](../architecture/overview.md).

## Session state and URL contracts

The pages share state through a few named keys. The [Chat page](chat-agent.md) depends on the first three rows, so treat their names and shapes as a contract.

| Store | Key | Written by | Read by | Shape and rules |
|---|---|---|---|---|
| `st.session_state` | `selected_entities` | Comparison sidebar | Comparison, Chat (`_build_page_context`) | List of `{"id", "name", "type"}` dicts; `type` is `"District"` or `"School"`; at most 5 entries. |
| `st.session_state` | `messages` | Chat | Chat | List of `{"role", "content"}` dicts; the Chat page owns it. |
| `st.session_state` | `agent` | Chat | Chat | One `ChatAgent` per browser session, created on first use. |
| `st.session_state` | `x_metric`, `y_metric` | Correlations (defaults and suggestion buttons) | Correlations | Metric keys from the `METRICS` or `SCHOOL_METRICS` registry. Also the keys of the two sidebar selectboxes. |
| `st.session_state` | `cache_warmed` | Home (`app.py`) | Home | Boolean that gates the background cache-warming thread. |
| `st.query_params` | `type`, `id`, `year` | Explorer, after an entity is selected | Explorer (deep link), Chat (`_build_page_context`) | `type` is `"District"` or `"School"`; `id` is the organization id; `year` is a school year such as `2023-24`. |

Widget keys are also part of the contract when a test or a page refers to them. Comparison uses `search_results`, `comp_show_all`, `comp_student_group`, `comp_grade_level`, `comp_subgroup_subject`, `dist_subject`, `grad_cohort`, `trend_subject` and the `remove_{i}` buttons. Explorer uses `explorer_year`, `explorer_show_all`, `explorer_student_group`, `explorer_grade_level`, `explorer_subject`, `explorer_subgroup_subject`, `explorer_subgroup_analysis`, `explorer_grade_breakdown`, `explorer_assessment_trend` and `explorer_grad_trend`. Correlations uses `suggest_{idx}` for the suggestion buttons.

Explorer never reads `selected_entities`, and Comparison never reads the query params. The two pages do not share a selection.

## Home (`app.py`)

The home page does four things on each rerun:

- **Cache warming.** On the first run in a browser session it sets `st.session_state.cache_warmed` and starts a daemon thread that calls `get_all_district_data()` and `get_all_school_data()`. Errors are logged only. The Correlations page calls the same loaders directly.
- **Dataset validation.** It calls `client.validate_datasets()`. Any dataset reported invalid produces a sidebar warning that lists the names. A failure of the check itself is logged, and the page continues.
- **Quick stats.** `_get_homepage_stats()` runs three count or sum queries against the enrollment dataset for the 2024-25 year and shows districts, schools and students. It is cached for 86,400 seconds. On any exception it returns the hardcoded fallbacks 295 districts, 2,400 schools and 1.1 million students, so the metric cards always render.
- **Static intro.** The intro lists the Comparison, Explorer and Chat pages under "Getting Started". It does not list Correlations. The README's Pages section lists all five pages, so the in-app intro is stale.

## Comparison (`pages/1_comparison.py`)

Comparison lets the user build a list of up to five districts or schools and view them side by side.

```mermaid
flowchart TD
  A["Sidebar search and add to selected_entities"] --> B{"Any entities selected?"}
  B -->|No| C["Info message and return"]
  B -->|Yes| D["School year, student group and grade selectors"]
  D --> E["st.status loop over each selected entity"]
  E --> F["Assessment, demographics, graduation and staffing calls"]
  F --> G{"Entity type is District?"}
  G -->|Yes| H["Spending, spending trend, enrollment trend and categories"]
  G -->|No| I["Skip spending calls"]
  H --> J["Seven tabs render from the loaded dicts"]
  I --> J
  J --> K["Subgroup expander and Trends tab run their own loops"]
```

*Comparison loading: the entity loop runs once per rerun, and the spending branch depends only on the entity type.*

- **Sidebar.** The user chooses Districts or Schools, then types a search of at least two characters. The search calls `search_districts` or `search_schools` with `limit=20`. Choosing a result and clicking "Add to Comparison" appends `{"id", "name", "type"}` to `selected_entities` and reruns. The page enforces the 5-entity cap with literal `5` checks. The cap is checked before duplicates. Duplicates are compared as whole dicts, and a duplicate shows "Already added!". Removing an entity pops it from the list. "Clear All" resets the list.
- **Empty state.** With no entities selected, the main area shows an info message and returns before any data call.
- **Controls.** The school year comes from `client.get_available_years()`. The student group list is `STUDENT_GROUPS_CORE`, plus `STUDENT_GROUPS_EXTENDED` when "Show all subgroups" is checked. The grade list is `GRADE_LEVELS`. Labels come from `Settings` (see [dataset vocabulary](../domain/dataset-vocabulary.md)).
- **Loading.** Inside one `st.status` block the page loops over entities and calls `get_assessment_data`, `get_demographics`, `get_graduation_data` and `get_staffing_data`. For District entities only, it also calls `get_spending_data(org_id, school_year[2:])`, `get_spending_trend`, `get_enrollment_trend` and `get_spending_by_category`. The spending year is the school year with the century removed, for example `2023-24` becomes `23-24`.
- **Keying.** Results are stored in dicts keyed by the display name. Two selected entities with the same display name would overwrite each other.
- **Tabs.** There are seven tabs: Achievement, Score Distribution, Demographics, Graduation, Staffing, Spending and Trends.
  - Achievement shows the grouped bar chart and a Subgroup Analysis expander. The expander calls `get_assessment_data` once per entity for each group in `STUDENT_GROUPS_CORE`. It draws a chart only when at least two groups have a non-null proficiency rate. Otherwise it shows "Insufficient subgroup data".
  - Score Distribution has its own subject selector and the stacked performance-level chart.
  - Demographics shows race/ethnicity and program participation charts side by side.
  - Graduation has a Four Year or Five Year radio.
  - Staffing shows a chart and a dataframe with a CSV download.
  - Spending shows an info notice when any school is selected, because spending is reported only at the district level. It shows per-pupil, trend, enrollment and category charts for the districts that have data, plus a table and CSV.
  - Trends has its own subject selector. It loads up to the five most recent years from `available_years`, per entity and per year, and requires at least two years.

Because Streamlit runs the body of every tab and expander on each rerun, the Subgroup Analysis loop and the Trends loop run even when the user does not open them. The Explorer toggles are the only true lazy loads on these pages (see below).

The Achievement and Score Distribution charts keep only rows whose `grade_level` is `All Grades` (see the chart helpers section). With a specific grade selected, those charts are therefore likely to show their empty state. This follows from the chart code. Whether the client returns `All Grades` rows for a grade-specific request is in `src/data/` and is not verified here.

## Explorer (`pages/2_explorer.py`)

Explorer shows one district or school in depth. Its URL is the deep-link mechanism, so a bookmarked or shared URL reopens the same entity.

```mermaid
flowchart TD
  Q["Read type, id and year from query params"] --> S{"Search text has 2 or more chars?"}
  S -->|Yes| R["Search results and selectbox"]
  S -->|No| I{"id param set?"}
  I -->|Yes| G["get_district_by_code or get_school_by_code"]
  I -->|No| N["Info message and return"]
  R --> P{"Entity selected?"}
  G --> P
  P -->|No| N
  P -->|Yes| W["Write type and id to query params"]
  W --> Y["Year selector, then write year to query params"]
  Y --> L["Load assessment, demographics, graduation and staffing"]
```

*Explorer deep link: a search overrides the id param, and the params are written only after an entity is selected.*

- **Deep-link read.** `type` sets the default radio index (`School` selects index 1). `id` is used only when no search is active, through `get_district_by_code` or `get_school_by_code`. `year` sets the default year only when it appears in `available_years`; otherwise the first year is used.
- **Deep-link write.** After an entity is selected, the page writes `type` and `id`. After the year selector renders, it writes `year`. The write happens after the early return, so an empty selection leaves the URL unchanged.
- **Chat dependency.** The Chat page reads the same three params to add an "User was viewing" line to its session context. Renaming a param breaks that link without any error.
- **Controls.** Student group (with the "Show all subgroups" checkbox) and grade level are selected in the main area. They apply to the overview, achievement table and most toggles.
- **Eager loads.** The `st.status` block always loads assessment, demographics, graduation and staffing for the selected entity. For districts it also loads spending, the spending trend and the enrollment trend. The spending category call happens in the spending section. None of these spending calls is behind a toggle.
- **Overview cards.** ELA and Math proficiency come from the assessment rows whose grade matches the selected grade. Graduation uses the Four Year row for `All Students`. Staffing uses the first staffing row.
- **Achievement.** A summary table of the selected grade, with a CSV download and the suppression footnote. The score distribution chart has its own subject selector.
- **Lazy toggles.** These four `st.toggle` switches gate the expensive loops, and each block runs only when its toggle is on:
  - Show Subgroup Analysis: loops over `STUDENT_GROUPS_CORE` for the chosen subject. It draws a proficiency chart and an equity-gap chart in two tabs when at least two groups have data.
  - Show Grade-Level Breakdown: loops over `GRADE_LEVELS[1:]` and the three subjects, one call per combination. It needs at least two grades with data. A caption notes that Science is tested only in grades 5, 8 and 11.
  - Show Assessment Trend: loops over the five most recent years and the three subjects.
  - Show Graduation Trend: appears only when the graduation table has rows. It loops over the five most recent years and removes cohorts without data.
- **Demographics and graduation.** Demographics shows two charts and an enrollment table of race/ethnicity and program rows. Graduation shows a table of `All Students` rows for each cohort.
- **Staffing.** Four metric cards from the first staffing row.
- **Spending (districts only).** The section is absent for schools. For districts it shows three metric cards (per-pupil expenditure, total expenditure and enrollment from F-196), a 10-year spending trend, a 10-year enrollment trend and a program-category breakdown. Without spending data it shows an info message.

## Correlations (`pages/4_correlations.py`)

Correlations is a scatter-plot explorer over one entity level at a time. It loads the whole batch for the chosen level, then filters it in the sidebar.

```mermaid
flowchart TD
  R["Analysis level radio"] --> L{"Level is School?"}
  L -->|No| D["get_all_district_data with METRICS"]
  L -->|Yes| S["get_all_school_data with SCHOOL_METRICS"]
  D --> E{"df is empty?"}
  S --> E
  E -->|Yes| ERR["st.error and st.stop"]
  E -->|No| M["Dropdown options in fixed category order"]
  M --> XY["x_metric and y_metric session state keys"]
  XY --> F["Sidebar filters: ESD, County, Enrollment, District or highlight"]
  F --> C["create_correlation_scatter on filtered_df"]
  C --> V["Chart, CSV download, r and count metrics"]
  SUG["Suggested analysis button"] -->|writes x_metric and y_metric then reruns| XY
```

*Correlations data flow: the level radio selects the loader and metric registry, and the suggestion buttons write the same session keys as the axis selectboxes.*

- **Level and loading.** The radio selects District or School. Each level has its own batch loader and metric registry (`METRICS` or `SCHOOL_METRICS`, from `src/data/combined.py`, which is excluded from this wiki). An empty result shows `st.error` and calls `st.stop()`. The page passes `entity_name_col` and `entity_code_col` (`district_name` and `district_code`, or `school_name` and `school_code`) so one chart function serves both levels.
- **Radio help text is stale.** The help text says the District level includes "12 metrics" and the School level "10 metrics". The registry tests assert 19 entries in `METRICS` and 10 in `SCHOOL_METRICS`, so the District count in the help text is wrong. Update the text when the count changes.
- **Dropdown options.** Metrics are grouped by their `category` into a fixed order: Spending, Achievement, Graduation, Demographics, Staffing, Size. A metric whose category is outside that list is silently left out of both dropdowns.
- **Defaults and validation.** The default X is `per_pupil_expenditure` at the district level and `pct_low_income` at the school level. The default Y is `ela_proficiency`. On each run, a stored value that is not in the current options is reset to the first option. Y falls back to the second option.
- **Suggested analyses.** `SUGGESTED_ANALYSES` holds five pairs: Spending vs ELA, Poverty vs Math, Experience vs ELA, ELL vs Science and Class Size vs Math. A button renders only when both of its metrics are in the current options, so the school level hides the spending pair. Clicking one writes the two session keys and calls `st.rerun()`.
- **Filters.** ESD is a multiselect. County is a multiselect whose options follow the ESD selection. Enrollment is a min and max `number_input` pair. Rows with no enrollment value are kept whatever the range. At the school level a District multiselect is added.
- **Highlighting.** At the district level the user multiselects up to 10 districts to highlight. At the school level one district is chosen, and all of its schools are highlighted.
- **Output.** The scatter is drawn from the filtered frame. Below it are a CSV download of the full filtered frame (all columns, not only the valid pairs), a count of entities with both metrics, Pearson r from pandas `Series.corr` over those valid pairs, and the highlight count. An expander explains the chart. A caption names the data sources.

## Chart helpers (`src/viz/charts.py`)

The chart functions are stateless. Each `create_*` function takes a dict or frame and returns a `go.Figure`. Pages call `st.plotly_chart(fig, width="stretch")`. Shared styling comes from `COLORS` and `ENTITY_COLORS` (the Plotly Set2 sequence). Performance levels 1 to 4 are red, orange, green and blue.

The public functions are `create_achievement_comparison`, `create_score_distribution`, `create_demographics_chart`, `create_program_demographics_chart`, `create_trend_chart`, `create_graduation_chart`, `create_staffing_chart`, `create_spending_chart`, `create_spending_trend_chart`, `create_equity_gap_chart`, `create_spending_breakdown_chart`, `create_enrollment_trend_chart`, `create_subgroup_proficiency_chart`, `create_grade_breakdown_chart`, `create_correlation_scatter` and `create_multi_entity_trend_chart`. `add_suppression_footnote()` returns the footnote text used under suppressed-data tables and charts.

Behaviors that matter when a page or chart changes:

- **Empty states.** Each function that can run out of rows returns `_empty_chart(message)`, a 300-pixel figure with a centered message, instead of raising. `create_correlation_scatter` also returns it when a required column is missing.
- **Grade filter.** The achievement and score-distribution helpers keep only rows whose `grade_level` is `All Grades`.
- **Missing values.** The achievement and score-distribution helpers treat a null proficiency or level percentage as 0. The achievement chart adds an asterisk above suppressed rows, so a suppressed value appears as a zero bar with a marker. The subgroup chart drops null (suppressed) groups instead.
- **Equity gaps.** `create_equity_gap_chart` compares each group with `All Students` by default. If the reference group is missing, the reference value is 0, so each gap equals the raw value.
- **Subgroup coloring.** `create_subgroup_proficiency_chart` colors `All Students` in the primary color, groups at or above the reference rate in green and groups below it in red. It adds a dashed reference line.
- **Trends.** The x-axis of each trend line is built only from the years present in that entity's data, so a missing year is skipped rather than drawn as a gap. `create_multi_entity_trend_chart` also sets `connectgaps=False`, which matters only for null values inside the data.
- **Correlation scatter.** It keeps rows that have both metrics. It needs more than two points to draw the dashed trend line, and it puts R² in the legend. Highlighted entities get a separate trace and label. Tooltip values come from the `x_format` and `y_format` strings, and a value that fails to format is shown as plain text. Formats that contain `$` or `%` also set the axis prefix or suffix.
- **Docstring drift.** The `create_staffing_chart` docstring says it draws a radar chart. The code draws three grouped-bar subplots, one per metric, which is the behavior to rely on.

## Subject selectors

Assessment subject is chosen with literal `st.selectbox` widgets in each place it appears, not from a shared list. Every instance offers `["ELA", "Math", "Science"]`. The instances are Comparison's Subgroup Analysis (`comp_subgroup_subject`), Comparison's Score Distribution (`dist_subject`), Comparison's Trends (`trend_subject`), Explorer's Score Distribution (`explorer_subject`) and Explorer's Subgroup Analysis (`explorer_subgroup_subject`). The Explorer grade breakdown and assessment trend loop over the same three subjects in code. Science is tested only in grades 5, 8 and 11, so Science can be empty for other grades. Vocabulary rules are in [Dataset vocabulary](../domain/dataset-vocabulary.md#literal-values-vs-display-labels); the chat tool's matching enum is in [Chat agent](chat-agent.md#extension-recipes).

## Verification

`tests/test_combined.py` is the only test file that touches these pages' data. It checks that every `METRICS` entry has `label`, `category` and `format` keys, that `METRICS` has 19 entries and `SCHOOL_METRICS` has 10, that school metrics exclude spending and graduation, and the label and format helpers. No test renders a page or calls a chart function. Run `pytest tests/test_combined.py -q` after registry changes. For page or chart changes, run `streamlit run app.py` and exercise the page by hand.

One behavior has not been verified by any test or by a running app. The suggestion buttons on Correlations write `x_metric` and `y_metric` after the sidebar selectboxes that use those keys have already been created in the same run. Streamlit may reject a write to a widget key after that widget is instantiated, so check this path in a browser before changing the buttons.

## Change navigation

- **New chart.** Add a `create_*` function to `charts.py` that takes dicts or dataclass lists, with types from `src.data.models`. Import it from `src.viz.charts` in the page. `src/viz/__init__.py` re-exports only seven charts in `__all__` (achievement comparison, score distribution, demographics, trend, staffing, spending and spending trend). Add the new chart there only if a package-level import is needed. Render it with `st.plotly_chart(fig, width="stretch")`.
- **New metric on Correlations.** Add it to `METRICS`, and to `SCHOOL_METRICS` if it applies at the school level, in `src/data/combined.py`. Then update the exact counts asserted in `tests/test_combined.py` (19 and 10) and the help text on the Correlations radio. Also update the `analyze_correlation` enums in the [chat tools](chat-agent.md#extension-recipes).
- **New per-entity data on Comparison or Explorer.** Add the client call inside the existing loading block so it shares the status indicator. Keep spending calls inside the district branch.
- **New expensive section.** Put it behind an `st.toggle` on Explorer, or inside an expander that the user opens on demand. Note that Streamlit still runs expander and tab bodies on every rerun, so an expander alone does not defer a call. Only a toggle or a conditional branch does.
- **Renaming a query param or session key.** Update the Explorer and the Chat page together, and update this page's contract table.
