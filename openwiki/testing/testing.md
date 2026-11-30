---
type: Testing Guide
title: Test suite map and validation commands
description: Which pytest files cover which behavior (chat tools, settings vocabulary, data-client resilience, models, metric helpers), how to run them narrowly, and what is untested (pages, charts, ChatAgent, analysis).
tags: [pytest, testing, validation]
openwiki:
  roles: [testing]
  change_kinds: [tests]
  test_paths: [tests/test_tools.py, tests/test_grade_levels.py, tests/test_combined.py, tests/test_data_resilience.py, tests/test_models.py, tests/test_client_helpers.py]
  validation_commands: ["pytest tests/ -q", "pytest tests/test_tools.py -q"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:14:53.212Z
sources:
  - id: openwiki-source-05ccef8d4cf1698187f20464
    resource: repo://pyproject.toml
  - id: openwiki-source-90d95d5c334bf37ccc2f78ee
    resource: repo://src/chat/tools.py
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
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:14:53.212Z" }
---

# Test suite map and validation commands

The suite is six pytest modules under `tests/` with 32 test classes and 132 test functions. pytest is configured in `pyproject.toml` with `testpaths = ["tests"]` and `pythonpath = ["."]`, so run commands from the repository root; the imports `src.*` and `config.settings` resolve from there. No test uses `pytest.mark.parametrize`, so the counts below are one per test function.

Everything is offline. Network access is mocked with `unittest.mock`: the Socrata client is replaced through `patch.object(OSPIClient, "client", new_callable=PropertyMock)` or by patching `_query`, and chat tool tests patch `src.chat.tools.get_client`. No test calls the live OSPI or data.wa.gov API, so a passing run says nothing about current upstream data. The one exception to "mocked" is `tests/test_grade_levels.py`, which compares the settings against hard-coded snapshots of values seen in the 2023-24 and 2024-25 datasets; it does not query the API.

Full run: `pytest tests/ -q` (quiet; failures print in full). CI does not run tests; see [Deployment and CI](../operations/deployment-and-ci.md).

## Test map

| File | Classes (tests) | Behavior covered | Source under test |
|---|---|---|---|
| `tests/test_tools.py` | 3 (24) | Chat tool schemas, Gemini conversion, per-tool output formatting, unknown tool | [`src/chat/tools.py`](../workflows/chat-agent.md) |
| `tests/test_grade_levels.py` | 6 (23) | Grade codes vs labels, round-trip, student-group constants, student-group labels and per-year aliases | `config/settings.py` ([vocabulary](../domain/dataset-vocabulary.md)) |
| `tests/test_combined.py` | 5 (19) | `METRICS` and `SCHOOL_METRICS` shape, label/format helpers, NaN and None to "N/A" | `src/data/combined.py` ([Correlations](../workflows/streamlit-pages.md#correlations-pages4_correlationspy)) |
| `tests/test_data_resilience.py` | 6 (19) | `_query` error handling, zero and None enrollment, dynamic F-196 year range, `_paginated_get`, `validate_datasets`, lookup by code | `src/data/client.py`, `src/data/combined.py` |
| `tests/test_client_helpers.py` | 3 (25) | `_safe_float`, `_safe_percent`, `_safe_int` parsing | `src/data/client.py` |
| `tests/test_models.py` | 9 (22) | Dataclass defaults, `display_name`, `proficiency_rate` fallback to levels, suppression defaults | `src/data/models.py` |

Totals: 32 classes and 132 tests. Re-count with `grep -c "def test_" tests/*.py` if the files change.

### What each file pins down

- **`test_tools.py`** asserts that `TOOL_SCHEMAS` has 8 entries with the expected names, and that `GEMINI_TOOLS` is a `types.Tool` with one declaration per schema. The `organization_type` enum (`School`, `District`) survives conversion. `TestExecuteTool` has a no-results and a with-results case for search, assessment, demographics, graduation, staffing and spending, plus a spending-trend case and the `Unknown tool` fallback. Output tests assert on fragments such as `55.0%`, `$15,000` and `18.5:1`, not on whole strings.
- **`test_grade_levels.py`** asserts that `GRADE_LEVELS` contains only API codes such as `03` and `All Grades`, that `All Grades` comes first, and that codes stay in numeric order. It checks that `grade_label` and `grade_code` round-trip and pass unknown values through. For student groups it asserts that core and extended lists do not overlap, and that the "Two Or More Races" alias switches after 2022-23 and the "Native Hawaiian" alias switches after 2023-24. The module docstring explains why: the datasets store `gradelevel` as codes, so a label query matches zero rows.
- **`test_combined.py`** asserts `len(METRICS) == 19` and `len(SCHOOL_METRICS) == 10`, that every entry has `label`, `category` and `format`, and that school metrics exclude `per_pupil_expenditure` and `graduation_rate_4yr` and are a subset of `METRICS`. Format helpers return `${:,.0f}`, `{:.1f}%`, `{:,}` and `:1` forms, and both `nan` and `None` format as `N/A`. Unknown keys return the key itself for labels and `{}` for formats.
- **`test_data_resilience.py`** covers these behaviors:
  - `_query` returns `[]` on a `ConnectionError` and on any other exception, and returns data on success.
  - `get_demographics` gives `percent_of_total = None` when enrollment is `0` or `None`, and `50.0` for 500 of 1000.
  - `get_spending_trend` detects `per_pupil_YY-YY` columns beyond the old hard-coded range (e.g. `25-26`) and returns `{}` when none match.
  - `_paginated_get` stops at one short page, stops at `max_total`, returns partial results when a later page raises, and returns `[]` for an empty first page.
  - `validate_datasets` reports `True` for every dataset when all calls succeed, and a `False` entry when one fails.
  - `get_district_by_code` and `get_school_by_code` return a model when found and `None` when not.

  These tests call the undecorated function through `OSPIClient.get_demographics.__wrapped__` (and the same for the other cached methods) to bypass the Streamlit cache, so they need no Streamlit runtime.
- **`test_client_helpers.py`** pins the parsing rules: `_safe_percent` multiplies values between 0 and 1 by 100 and returns values above 1 unchanged, so `0.5` gives `50.0` and `52.0` stays `52.0`. Unparseable strings such as `"N/A"` and `"N<10"` return `None`. `_safe_int` truncates `"100.5"` to `100`.
- **`test_models.py`** covers `School.display_name` (`Lincoln High (Seattle SD)`), `District.display_name`, `organization_id`, default `organization_type`, `AssessmentData.proficiency_rate` (prefers `percent_met_standard`, falls back to levels 3 plus 4, and is `None` with no data), and the spending, staffing and comparison-entity defaults.

## Suppression coverage

Two tests touch the [suppression rules](../concepts/data-suppression-and-missing-values.md), and both are shallow:

- `tests/test_models.py` (`TestAssessmentData.test_suppression_defaults`) asserts `is_suppressed is False` and `suppression_reason == ""` by default. It does not test how the flag is set from source data.
- `tests/test_tools.py` (`TestExecuteTool.test_assessment_suppressed_data`) asserts only that the word `suppressed` appears in the output. It does not check the `(suppressed*)` marker or the `n<10` footnote, so changing that wording will not fail a test.

## Gaps

- **No tests for Streamlit pages** (`app.py`, `pages/`). UI changes need a manual check with `streamlit run app.py`.
- **No tests for `src/viz/charts.py`.** Chart output, the `None`-to-zero behavior in the achievement chart, and the suppression annotation are unverified.
- **No tests for `ChatAgent`** (`src/chat/agent.py`). Nothing exercises the Gemini call loop or the tool-calling path of `ChatAgent`; the tests call `execute_tool` directly, bypassing the agent.
- **No tests for `analysis/`**, the offline package.
- **`analyze_correlation` in `execute_tool`** (`src/chat/tools.py`) has no output test. `test_tool_names` checks only that the name is in `TOOL_SCHEMAS`. The correlation and R-squared lines, the strength wording, the top-5 list and the highlighted-district block are untested. Add a test that patches `src.data.combined.get_all_district_data` if you change them.
- **`get_spending_data` with `include_categories`** has no test. The trend path is tested; the per-category block is not.
- **Suppression wording** is not pinned by any test (see above).

Before adding a test, read the module it covers; the modules named above are the source of truth for behavior.

## Narrow checks by change

Run these from the repository root. Each command matches a `tests/` path that `testpaths` collects.

- Chat tool or schema: `pytest tests/test_tools.py -q`. For only the execution tests: `pytest tests/test_tools.py::TestExecuteTool -q`.
- Grade or student-group constants: `pytest tests/test_grade_levels.py -q` (asserts query values are API codes, not display labels).
- Metric registry: `pytest tests/test_combined.py -q`. The hard-coded counts 19 and 10 must be updated when metrics are added or removed.
- Client parsing or pagination: `pytest tests/test_data_resilience.py tests/test_client_helpers.py -q`.
- Dataclass defaults or display names: `pytest tests/test_models.py -q`.
- Lint (not a test, but part of the validation set): `ruff check .`.
