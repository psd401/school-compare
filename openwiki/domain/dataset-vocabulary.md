---
type: Domain Reference
title: Dataset IDs and query vocabulary
description: Socrata dataset IDs per school year, the literal grade codes and student-group spellings the OSPI datasets store, display-label maps, and year-based aliasing, all owned by config/settings.py. Use it before changing any dataset ID, grade, student group, or school-year default.
tags: [ospi, socrata, settings, vocabulary, dataset-ids, grade-levels, student-groups]
openwiki:
  roles: [domain]
  change_kinds: [config, data-vocabulary]
  source_paths: [config/settings.py, config/datasets.yaml, analysis/fetch.py, src/chat/tools.py, tests/test_grade_levels.py]
  symbols: [Settings, get_settings, DATASET_IDS, GRADE_LEVELS, GRADE_LABELS, STUDENT_GROUPS_CORE, STUDENT_GROUPS_EXTENDED, STUDENT_GROUP_LABELS, STUDENT_GROUP_YEAR_ALIASES, grade_code, grade_label, student_group_for_year, ASSESSMENT_DATASETS, _sanity_check_ids]
  test_paths: [tests/test_grade_levels.py]
  invariants:
    - GRADE_LEVELS and student-group lists hold literal API values, never display labels.
    - Two student-group names use older spellings in older years.
  validation_commands: ["pytest tests/test_grade_levels.py -q"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:12:39.228Z
sources:
  - id: openwiki-source-e119253b3c3737247dc63f2a
    resource: repo://.openwikiignore
  - id: openwiki-source-f0c56b251761ff32ca9a68f7
    resource: repo://analysis/fetch.py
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
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-08bfe1720e575ccaefec929d
    resource: repo://src/chat/prompts.py
  - id: openwiki-source-90d95d5c334bf37ccc2f78ee
    resource: repo://src/chat/tools.py
  - id: openwiki-source-d0511882044cf63d6ecbe87a
    resource: repo://tests/test_grade_levels.py
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:12:39.228Z" }
---

# Dataset IDs and query vocabulary

`config/settings.py` is the single source of truth, on the app side, for how the app talks to OSPI datasets: which Socrata dataset holds which school year, the literal `gradelevel` and `studentgroup` strings the API expects, the display labels shown in the UI, and the year-based spelling aliases. Getting a string wrong here does not raise. Socrata returns zero rows (for example, querying `"3rd Grade"` matches nothing), so the page to consult is this one whenever a value is added, renamed, or re-pointed.

Scope limits for this page:

- `src/data/` is excluded from the wiki (the `data/` pattern in `.openwikiignore` matches it at any depth). Year routing in `src/data/client.py` is therefore not visible here, and every statement below about how values reach Socrata is limited to what the visible callers pass.
- F-196 spending is not on Socrata. It comes from local files under `data/`, which is also excluded and was not read for this page.
- Credentials come from `.env` and Streamlit secrets. Neither was read, and no token values are recorded here. Only the names of the environment variables appear below.

## Datasets

`DATASET_IDS` in `config/settings.py` is the map the code uses. Its comment says it is "loaded from config/datasets.yaml but kept here as fallback", but no Python file reads the YAML (see below).

| Key | ID | Notes |
|---|---|---|
| `assessment` | `x73g-mrqp` | Labelled "through 2023-24" in the comment. `analysis/fetch.py` maps 2023-24 to this ID. |
| `assessment_2024_25` | `h5d9-vgwi` | 2024-25 onward. |
| `enrollment` | `2rwv-gs2e` | Demographics and headcounts. |
| `graduation` | `76iv-8ed4` | Labelled "through 2023-24". |
| `graduation_2024_25` | `isxb-523t` | 2024-25 onward. |
| `teachers` | `yp28-ks6d` | Staffing. |

Each school year is its own Socrata dataset. The tables are not cumulative: `analysis/fetch.py` says so explicitly and lists one ID per year. The app queries only the two newest assessment datasets, through the `assessment` and `assessment_2024_25` keys. `SOCRATA_DOMAIN = "data.wa.gov"` is the single domain constant.

Historical assessment IDs appear only in `analysis/fetch.py`. Its `ASSESSMENT_DATASETS` map covers 2021-22 (`v928-8kke`), 2022-23 (`xh7m-utwp`), 2023-24 (`x73g-mrqp`) and 2024-25 (`h5d9-vgwi`). `_sanity_check_ids()` runs at the top of `assessment()` and raises `RuntimeError` if the 2023-24 and 2024-25 entries drift from `DATASET_IDS`. It does not check the two older years and is not called from `enrollment()`. See [Improvement benchmarks analysis](improvement-benchmarks-analysis.md) for how the series is used.

### `config/datasets.yaml` is a documentation mirror

`config/datasets.yaml` repeats the dataset IDs and adds field lists, a `directory` dataset (`fhxx-d5zv`, which appears in no Python constant), and group, subject, and suppression lists. No Python file in the visible repository opens it. The only reference is the comment in `settings.py`. Keep it in sync by hand when a dataset changes, but do not treat it as configuration the app reads.

Its spellings are not the literal API values. For example, it lists `"Two or More Races"`, `"Native Hawaiian/Other Pacific Islander"`, and `"Gender X"`, while the settings lists use `"Two Or More Races"` and `"Native Hawaiian/Pacific Islander"`. Copying a student-group name from the YAML into a query would match zero rows. Take spellings from `settings.py`, and check them against the dataset.

### Year defaults are not centralized

Default school years are literals at call sites. `Settings.DEFAULT_YEAR` is not one of them.

- **Chat tool defaults** in `src/chat/tools.py`: `get_assessment_data` 2023-24, `get_demographics` 2024-25, `get_graduation_data` 2023-24, `get_staffing_data` 2023-24, and `get_spending_data` `24-25` in the short `YY-YY` form. The same literals appear as fallbacks in each handler (for example, `tool_input.get("school_year", "2023-24")`).
- **Pages**: `pages/1_comparison.py` and `pages/2_explorer.py` take the year list from `client.get_available_years()`. When that list is empty they fall back to the literal `["2023-24"]`. Otherwise the first entry is the default. Explorer also honours a `year` deep link when it is in the list.
- **Homepage and chat prompt**: `app.py` hard-codes `schoolyear='2024-25'` in its district and school queries, and `SYSTEM_PROMPT` in `src/chat/prompts.py` states "Available years: 2014-15 through 2024-25". Neither reads a settings constant, so both move with each new school year.
- **README** "Data Availability by Year" table: assessment and graduation 2023-24, demographics, staffing and spending 2024-25. It disagrees with the chat tool for staffing, which defaults to 2023-24 in code. Treat the README table as documentation that can lag the code.
- **`Settings.DEFAULT_YEAR = "2023-24"` and `Settings.MAX_COMPARISON_ENTITIES = 5`** are defined in `config/settings.py` and read by nothing in the repository. A search for both names finds only their definitions. Changing them alone does not change behavior. The Comparison cap of five is a literal in `pages/1_comparison.py`. Treat both settings as statements of intent until a caller reads them.

## Literal values vs display labels

The rule is simple: **query values are the literal strings the dataset stores; labels are for display only.** Pages put the literal in the option list and attach a label formatter (`format_func`), so the widget shows the label and the query uses the literal.

### Grades

- `GRADE_LEVELS = ["All Grades", "03", "04", "05", "06", "07", "08", "10", "11"]` holds zero-padded `gradelevel` codes, with `All Grades` first. `analysis/fetch.py` uses its own grade list, which also drops `11` (a retake population that does not survive its cell-size floor).
- `GRADE_LABELS` maps each code to a label such as `"3rd Grade"`. It is used only for display.
- `Settings.grade_label(code)` returns the label and passes unknown codes through. `Settings.grade_code(label)` maps a label back to its code, returns a code unchanged, and passes unknown input through.
- Pages use `grade_label` as the `format_func` of the grade selector in both Comparison and Explorer. The chat tool `get_assessment_data` calls `grade_code` on its input before querying. Its `grade_level` schema is an enum of the nine literal codes, so the call is a defensive normalization for a model that emits a label anyway.

### Student groups

- `STUDENT_GROUPS_CORE` (8 entries) and `STUDENT_GROUPS_EXTENDED` (10 entries) hold the literal `studentgroup` strings, including irregular spacing such as `"Hispanic/ Latino of any race(s)"` and `"Black/ African American"`. Core begins with `"All Students"`.
- Comparison and Explorer offer the core list, plus the extended list when "Show all subgroups" is checked. Their subgroup analysis loops over `STUDENT_GROUPS_CORE`.
- `STUDENT_GROUP_LABELS` holds four tidy display names (for example `"Black/African American"`). `student_group_label(group)` returns the mapped label and passes other names through. Both page selectors use it as `format_func`.
- The `get_assessment_data` schema in `src/chat/tools.py` repeats the 18 core and extended names as text. Keep that text in sync by hand.

### Year aliases

`STUDENT_GROUP_YEAR_ALIASES` maps a current name to a pair of (last school year that used the older spelling, older spelling):

- `"Two Or More Races"` → `("2022-23", "TwoorMoreRaces")`.
- `"Native Hawaiian/Pacific Islander"` → `("2023-24", "Native Hawaiian/ Other Pacific Islander")`.

`student_group_for_year(group, school_year)` returns the older spelling when `school_year <= cut-off`, using plain string comparison. That comparison is correct only because school years use the fixed `YYYY-YY` format. Otherwise it returns the group unchanged.

Visible callers do not use it. Its only references are in `tests/test_grade_levels.py`. The chat tool `get_assessment_data` passes the requested `student_group` straight to `client.get_assessment_data` without applying the alias. Whether the data layer in `src/data/` applies the alias before querying is **unverified** here, because that code is excluded. Until someone confirms it, a 2023-24 query for the Native Hawaiian group, or a 2021-22 query for Two Or More Races, may need the older spelling and could return zero rows.

`analysis/fetch.py` keeps its own `YEAR_ALIASES`, which maps only `"Two Or More Races"` for 2021-22 and 2022-23. It normalizes those rows back to the current name inside `assessment()`. It does not reuse the app's alias map.

### Spending years

Spending uses the short `YY-YY` form (`"24-25"`). Comparison and Explorer derive it with `school_year[2:]`, so `"2023-24"` becomes `"23-24"`. The chat spending tool takes the same short form and its schema gives coverage as 14-15 through 24-25.

## Settings and secrets

`config/settings.py` calls `load_dotenv()` at import and reads these names from the environment: `SOCRATA_APP_TOKEN`, `GOOGLE_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`. The properties `has_socrata_token`, `has_google_key`, and `has_anthropic_key` check whether a value is present. `OPENAI_API_KEY` has no `has_` property, and no visible module outside `config/settings.py` reads `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`. Treat the Anthropic and OpenAI settings as reserved.

The LLM settings are `LLM_MODEL = "gemini-3-flash-preview"`, `LLM_MAX_TOKENS = 4096` and `LLM_TEMPERATURE = 0.3`. `get_settings()` is `lru_cache`d, so an environment change after the first call is not seen. Never commit values. See [Deployment and CI](../operations/deployment-and-ci.md).

## Change navigation

- **Adding a school year**: follow [New school-year refresh](../workflows/new-school-year-refresh.md). In this vocabulary the affected pieces are the dataset IDs in `DATASET_IDS` and `config/datasets.yaml`, the `ASSESSMENT_DATASETS` map and `_sanity_check_ids` in `analysis/fetch.py`, the alias cut-offs in `STUDENT_GROUP_YEAR_ALIASES`, the per-tool year literals in `src/chat/tools.py`, the page fallbacks and the `year` list in `pages/`, the literal `2024-25` filters in `app.py`, the year range in `SYSTEM_PROMPT` in `src/chat/prompts.py`, the README Data Availability table, and the snapshots in `tests/test_grade_levels.py`.
- **Adding a student group**: put the literal API spelling in the core or extended list, and add a label to `STUDENT_GROUP_LABELS` only if the spelling needs tidying. Then update the `student_group` description in the `get_assessment_data` schema in `src/chat/tools.py`, and check [Chat agent](../workflows/chat-agent.md). If the spelling changed across years, add an alias entry too.
- **Adding a grade**: add the zero-padded code to `GRADE_LEVELS` and a label to `GRADE_LABELS`, and update the `grade_level` enum in `src/chat/tools.py`. Keep numeric order, because the test checks it.
- **Adding a subject**: subject values are hard-coded in several places rather than read from one constant. These are the Comparison and Explorer selectors, the `create_achievement_comparison` default in `src/viz/charts.py`, and the `get_assessment_data` enum in `src/chat/tools.py`. Keep them in sync. See [Streamlit pages](../workflows/streamlit-pages.md#subject-selectors) and [Chat agent](../workflows/chat-agent.md#extension-recipes).
- **Pages that render these lists**: [Streamlit pages](../workflows/streamlit-pages.md).

## Tests

`tests/test_grade_levels.py` runs offline and pins the constants to snapshots:

- Grade values: the `GRADE_LEVELS` entries must be a subset of a snapshot taken from `SELECT DISTINCT gradelevel` on the 2023-24 and 2024-25 datasets. The module also asserts that `All Grades` comes first, that no display label leaks into the list, that every code has a label, and that codes stay in numeric order.
- Code and label conversion: round trips, pass-through for unknown values, and `All Grades` unchanged.
- Student groups: the offered groups must be a subset of the 2024-25 snapshot (which excludes the "Non-*" complement groups), `All Students` comes first, and core and extended do not overlap.
- Labels and aliases: `student_group_label` tidies the four mapped names and passes others through. `student_group_for_year` returns the older spelling through the cut-off and the current spelling after it, for both aliases.

The 2024-25 snapshot is the only group snapshot. Nothing in the test file checks the 2023-24 group list. Validate with:

```bash
pytest tests/test_grade_levels.py -q
```

For how the test module fits the rest of the suite, see [Testing](../testing/testing.md). For what the values mean in a query result, see [Data suppression and missing values](../concepts/data-suppression-and-missing-values.md).
