---
type: workflow
title: New school-year refresh
description: Cross-system procedure for adding a new OSPI school year to WA School Compare - the dataset IDs, year literals, grade and group aliases, benchmark map, prompts, tests and docs that must change together, the silent-failure risks, and what cannot be verified from readable source.
tags: [workflow, school-year, dataset-ids, ospi, socrata, maintenance, validation]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:12:39.228Z
sources:
  - id: openwiki-source-e119253b3c3737247dc63f2a
    resource: repo://.openwikiignore
  - id: openwiki-source-490368ade66ca30dfdac4faf
    resource: repo://analysis/benchmarks.py
  - id: openwiki-source-f0c56b251761ff32ca9a68f7
    resource: repo://analysis/fetch.py
  - id: openwiki-source-968204141b3124543370ca68
    resource: repo://analysis/README.md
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
  - id: openwiki-source-329d3340727cbc5339354e77
    resource: repo://tests/test_tools.py
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:12:39.228Z" }
---

# New school-year refresh

This page is the checklist for adding a new OSPI school year (for example 2025-26) to the comparison app. A school year is not a single constant in this repository. It is spread across dataset IDs, literal year strings in pages and chat tools, a grade and student-group vocabulary, an offline benchmark map, a system prompt, a homepage query, a README table and a test snapshot. Changing one of them and missing another does not raise an error in most cases. The app simply shows fewer rows or the wrong year.

For the vocabulary itself see [Dataset vocabulary](../domain/dataset-vocabulary.md). For the page flows that consume these values see [Streamlit pages](streamlit-pages.md) and [Chat agent](chat-agent.md). For the benchmark series see [Improvement benchmarks analysis](../domain/improvement-benchmarks-analysis.md).

## What is not in this wiki

`.openwikiignore` excludes `data/` and `*.xlsx`, so `src/data/` is outside this wiki. That package holds the Socrata client (`src/data/client.py`), the models, and the combined batch loaders (`src/data/combined.py`). Pages and chat tools call `get_client()` and `get_available_years()` from it. This page does not describe how a year string is routed into a Socrata `$where` clause, how `get_available_years()` builds its list, or what `client.validate_datasets()` checks. A maintainer must read those functions in the code before a refresh. Nothing on this page infers them.

Facts that also cannot be verified here:

- Whether OSPI has published the new year, and under which dataset IDs. The IDs are discovered on data.wa.gov, not in the repository.
- The exact `studentgroup` and `gradelevel` values in the new dataset. The tests compare against hand-copied snapshots, not a live query.
- Whether the spending (F-196) files under `data/f196/` cover the new year. They are excluded from this wiki.

## Touchpoints

| Touchpoint | Location | Current state | What changes for a new year |
|---|---|---|---|
| Dataset IDs | `DATASET_IDS` in `config/settings.py` | Six keys. `assessment` (`x73g-mrqp`) is commented as through 2023-24 and `assessment_2024_25` (`h5d9-vgwi`) as 2024-25 onward. `graduation` and `graduation_2024_25` follow the same pattern. | Add a key named for the new range, following the `_YYYY_YY` suffix convention, and point the app at it. No code or test checks that the suffix pattern is followed. |
| Hand-kept mirror | `config/datasets.yaml` | Repeats the IDs with names, descriptions and field lists. Its header says the IDs may change. | Update the same IDs by hand. No visible Python file opens this YAML. |
| Benchmark year map | `ASSESSMENT_DATASETS` in `analysis/fetch.py` | Four years: 2021-22, 2022-23, 2023-24, 2024-25. | Add one entry per dataset. This is the only place the offline analysis learns a year. |
| Benchmark sanity check | `_sanity_check_ids()` in `analysis/fetch.py` | Compares only the `2023-24` and `2024-25` entries against `DATASET_IDS["assessment"]` and `DATASET_IDS["assessment_2024_25"]`. Raises `RuntimeError` on a mismatch. | The tuple of year and key pairs is hard-coded. A new year is not checked unless the pair list is edited. |
| Student-group alias cut-offs | `STUDENT_GROUP_YEAR_ALIASES` in `config/settings.py` | `Two Or More Races` maps to `("2022-23", "TwoorMoreRaces")` and `Native Hawaiian/Pacific Islander` to `("2023-24", ...)`. | Add or move a cut-off only when a group spelling changes. The comparison is a plain string comparison, so year strings must keep the `YYYY-YY` form. |
| Grade and group vocabulary | `GRADE_LEVELS`, `STUDENT_GROUPS_CORE`, `STUDENT_GROUPS_EXTENDED` in `config/settings.py` | Codes such as `"03"` and spelled-as-stored group names. | Check the new dataset's distinct values. Do not replace a code with a display label. |
| Comparison page fallback | `pages/1_comparison.py` | Year selector uses `client.get_available_years()`, falling back to the literal `["2023-24"]`. | Change the fallback literal. The spending year is derived by slicing (`school_year[2:]`). |
| Explorer page fallback | `pages/2_explorer.py` | Same pattern: `available_years = ["2023-24"]` when the list is empty. A `year` URL parameter is honoured only if it is in the list. | Change the fallback literal in the same way. |
| Chat tool defaults | `src/chat/tools.py` | Each tool has a JSON-schema `default` and a separate `tool_input.get(...)` fallback. Assessment, graduation and staffing default to `2023-24`, demographics to `2024-25`, and spending to the short form `24-25`. Schema descriptions also quote example years. | Change both the schema default and the `.get` fallback for each tool, and the description examples. |
| System prompt | `SYSTEM_PROMPT` in `src/chat/prompts.py` | Spending years are quoted as 2014-15 through 2024-25. The data-year line lists 2021-22 through 2024-25 as current. | Edit the ranges by hand. |
| Homepage stats | `app.py`, `_get_homepage_stats()` | Three queries filter on `schoolyear='2024-25'`. The fallbacks are 295 districts, 2,400 schools and 1,100,000 students. | Change the three `schoolyear` literals. Fallback numbers are not updated by the query. |
| README table | "Data Availability by Year" in `README.md` | Lists a default year per metric. The staffing row says 2024-25, but the chat tool defaults to 2023-24. | Update by hand. The table already disagrees with the code, so it can lag. |
| Test snapshots | `tests/test_grade_levels.py` | `API_GRADE_VALUES` is copied from the 2023-24 and 2024-25 datasets. `API_STUDENT_GROUPS_2024_25` is the only group snapshot. | Re-derive the snapshot from the new dataset when values change. |

`Settings.DEFAULT_YEAR` (`"2023-24"` in `config/settings.py`) is not read by any code in the visible repository. A search for the name finds only its definition. Changing it has no effect. The year defaults above are the literals that matter.

## Refresh flow

```mermaid
flowchart TD
  A["OSPI publishes new year dataset"] --> B["Confirm IDs and distinct values outside the repo"]
  B --> C["DATASET_IDS in config settings"]
  B --> D["config datasets.yaml mirror"]
  B --> E["ASSESSMENT_DATASETS in analysis fetch"]
  B --> F["STUDENT_GROUP_YEAR_ALIASES cut-offs"]
  B --> G["Year fallbacks in pages 1_comparison and 2_explorer"]
  B --> H["Tool defaults and SYSTEM_PROMPT"]
  B --> I["Homepage schoolyear queries in app.py"]
  B --> J["README Data Availability table"]
  C --> K["Test snapshots in test_grade_levels"]
  E --> L["Sanity check pair list in fetch"]
  F --> K
  K --> M["pytest and ruff check"]
  G --> N["Manual streamlit check of Comparison and Explorer"]
  H --> M
  I --> N
  L --> O["Benchmark refresh after publication"]
```

The diagram shows the touchpoints from the table and their validation paths. Dataset IDs and distinct values must come from OSPI or data.wa.gov, not from the repository. The benchmark refresh only runs after OSPI publishes the year.

## Procedure

1. **Wait for publication.** Confirm on data.wa.gov that the assessment, graduation and enrollment datasets exist for the new year and record their IDs. Record which `studentgroup` and `gradelevel` values appear. Do not guess either.
2. **Update the ID map.** Add the new keys to `DATASET_IDS` in `config/settings.py` and mirror the same IDs in `config/datasets.yaml`.
3. **Update the benchmark map.** Add the assessment dataset to `ASSESSMENT_DATASETS` in `analysis/fetch.py`. If the new year should be checked, extend the pair list in `_sanity_check_ids()`.
4. **Check group spellings.** If a group was respelled, add or move a `STUDENT_GROUP_YEAR_ALIASES` cut-off. If the new dataset contains values the code does not offer, update `STUDENT_GROUPS_CORE` or `STUDENT_GROUPS_EXTENDED`.
5. **Update year literals.** Change the fallbacks in `pages/1_comparison.py` and `pages/2_explorer.py`, the defaults and descriptions in `src/chat/tools.py`, the year ranges in `SYSTEM_PROMPT`, and the three `schoolyear` values in `app.py`.
6. **Update the docs.** Edit the README Data Availability table. Update the wiki pages that quote the old year, including [Dataset vocabulary](../domain/dataset-vocabulary.md) and [Architecture overview](../architecture/overview.md).
7. **Update snapshots.** Re-derive `API_GRADE_VALUES` and `API_STUDENT_GROUPS_2024_25` in `tests/test_grade_levels.py` from the new data. Rename the snapshot if the reference year changes, so the comment stays accurate.
8. **Validate** using the sequence below.
9. **Refresh the benchmark** only after publication, as described below.

## Silent failure modes

- **A wrong literal fails silently.** Socrata returns zero rows for a `$where` clause that matches nothing. A stale year default therefore shows "no data" messages, empty charts or zero counts rather than an error. `execute_tool` returns text such as "No assessment data found ... in {year}" when a query is empty. The grade-code note in `config/settings.py` makes the same point for labels: querying with "3rd Grade" matches zero rows.
- **Homepage fallbacks hide failures.** When any homepage query raises or returns no rows, `_get_homepage_stats()` returns the hard-coded 295, 2,400 and 1,100,000 figures. The page looks normal.
- **The benchmark check is partial.** `_sanity_check_ids()` covers only 2023-24 and 2024-25. A bad 2021-22 or 2022-23 ID, or a bad new-year ID, is not caught by it.
- **The benchmark cache ignores map edits.** `assessment()` returns the cached CSV unless `--refresh` is passed. After editing `ASSESSMENT_DATASETS` the old cache is still used.
- **Unread settings look authoritative.** `Settings.DEFAULT_YEAR` and the year literals disagree in the code. Trust the literals in the pages and tools.

## Validation sequence

Run in this order from the repository root:

```bash
pytest tests/test_grade_levels.py tests/test_tools.py -q
ruff check .
streamlit run app.py
```

- The two pytest files cover grade and group vocabulary, aliases and the chat tool output. They are offline and mock the client. They do **not** check year defaults, dataset IDs, the homepage queries or `ASSESSMENT_DATASETS`. A passing run does not prove the new year works.
- In the running app, open **Comparison** and **Explorer** with a live connection. Confirm the School Year selector lists the new year, that an entity returns assessment, demographic and graduation rows, and that the district spending panel loads. Confirm the homepage counts are not the fallback numbers.
- Ask the chat page one assessment question with no year and one with the new year. Confirm the answer names the expected year.

Run the benchmark only after OSPI publishes the year, and only after adding its dataset to `ASSESSMENT_DATASETS`:

```bash
python analysis/benchmarks.py summary
python analysis/benchmarks.py all --refresh
```

`summary` alone reads the cache when one exists. `--refresh` re-pulls every year from data.wa.gov. The analysis README is the authority for the output sections. The benchmark output is copied by hand into the published document, so the docs need a separate edit.

## Ownership

The repository gives no roles for these steps, so the owner is "a maintainer" for every touchpoint above. Changes to `src/data/` and to `.openwikiignore` are maintainer decisions outside this wiki update.
