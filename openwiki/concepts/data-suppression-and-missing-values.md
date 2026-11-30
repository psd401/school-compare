---
type: concept
title: Data suppression, missing values and display rules
description: Cross-cutting rules for how the app, chat tools, charts and offline analysis treat suppressed small-cell data (n<10), missing or NaN values, N/A versus zero, the literal "NULL" strings in OSPI data, and district-only spending. Read before changing any display, tool output or analysis filter.
tags: [data-suppression, missing-values, n-size, display, na, privacy, streamlit, chat-tools, analysis]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:14:53.212Z
sources:
  - id: openwiki-source-490368ade66ca30dfdac4faf
    resource: repo://analysis/benchmarks.py
  - id: openwiki-source-f0c56b251761ff32ca9a68f7
    resource: repo://analysis/fetch.py
  - id: openwiki-source-968204141b3124543370ca68
    resource: repo://analysis/README.md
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
  - id: openwiki-source-08bfe1720e575ccaefec929d
    resource: repo://src/chat/prompts.py
  - id: openwiki-source-90d95d5c334bf37ccc2f78ee
    resource: repo://src/chat/tools.py
  - id: openwiki-source-c80b28498ec09977eb0f256b
    resource: repo://src/viz/charts.py
  - id: openwiki-source-d3c9c57e1b60bfc378d0ee28
    resource: repo://tests/test_models.py
  - id: openwiki-source-329d3340727cbc5339354e77
    resource: repo://tests/test_tools.py
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:14:53.212Z" }
---

# Data suppression, missing values and display rules

This page collects the rules that keep small-cell and missing data from being misread across the stack. The rules are implemented in several layers that do not share one helper, so a change in one layer can silently break an invariant in another. The layers are described in the [architecture overview](../architecture/overview.md) and the page flows are in [Streamlit pages](../workflows/streamlit-pages.md) and [chat agent](../workflows/chat-agent.md). Vocabulary such as "All Students", "Four Year" cohort and performance levels is defined in [dataset vocabulary](../domain/dataset-vocabulary.md).

## Invariants

These are the rules a change must preserve. Where the current code does not fully honor one, the exception is stated in the relevant section below.

1. **Suppressed data is never shown as a real value.** A suppressed row is flagged with `is_suppressed`. The display layer marks it with an asterisk (`*`) or a "suppressed" marker and adds a privacy footnote. It is not presented as a number.
2. **The suppression threshold shown to users is n<10.** The footnote text and the home-page tip both state n<10. The chat tool output uses the same wording.
3. **Missing values render as "N/A" in text surfaces.** Metric cards, summary tables and chat output use "N/A" when a value is absent.
4. **Zero is a real value and must not be confused with missing.** Several text surfaces currently violate this (see [N/A versus zero](#na-versus-zero)).
5. **Analysis treats the OSPI string `"NULL"` as missing, never as a number or a category.** Offline cohort work also applies its own floor, which is not the n<10 display rule (see [Offline analysis](#offline-analysis-null-strings-and-the-cohort-floor)).
6. **Spending is district-only.** School-level views state that spending is not reported and do not show a school figure.

## Where the rules live

The table lists each display surface, what it does with suppressed or missing values, and the evidence.

| Surface | Suppressed handling | Missing handling | Evidence |
|---|---|---|---|
| Home page (`app.py`) | Info tip: "Suppressed data (marked with *) indicates small sample sizes where data is hidden to protect student privacy." | Not applicable | `app.py` lines 130-133 |
| Chat tool `get_assessment_data` | Appends `(suppressed*)` to each suppressed subject and one `*Data suppressed to protect student privacy (n<10)` footnote when any row is suppressed | Omits the rate line when the value is `None` | `src/chat/tools.py` lines 295-311 |
| Chat tool `get_graduation_data` | Same marker and footnote, but only for `All Students` rows | `N/A` when the rate is falsy | `src/chat/tools.py` lines 367-375 |
| Chat tools demographics, staffing, spending | No suppression marker | `N/A` in the text output | `src/chat/tools.py` lines 338-431 |
| Achievement and score-distribution charts | Gray `*` annotation above the bar for suppressed rows | Missing rates are coerced to `0` before plotting | `src/viz/charts.py` lines 52, 72-82, 112 |
| Subgroup proficiency chart | Groups with `None` are removed from the chart | Filtered out | `src/viz/charts.py` lines 657-665 |
| Comparison page | Footnote under the achievement chart; caption naming suppressed subgroups | Spending chart drops falsy values | `pages/1_comparison.py` lines 233, 268-274, 386-389 |
| Explorer page | "Suppressed" Yes/No column; footnote under the table; caption naming suppressed subgroups; info message when most groups are suppressed | `N/A` in metric cards and table cells | `pages/2_explorer.py` lines 206-215, 254-273, 329-337 |
| Correlations page | Not applicable | Caption that spending and graduation are district-only | `pages/4_correlations.py` lines 298-307 |

The chat page and the chat system prompt also tell users and the model that suppressed data is marked with `*`. See `pages/3_chat.py` line 152 and `src/chat/prompts.py` line 23.

## Suppression flag and footnote

Each data model carries an `is_suppressed` boolean and a `suppression_reason` string. Tests assert that both default to "not suppressed" and an empty reason (`tests/test_models.py` lines 117-128). The derivation of `is_suppressed` from the source data is not visible in this repository's readable sources: `src/data/` is excluded by `.openwikiignore`, so the rule that sets it is **unverified** here. The `suppression_indicators` list in `config/datasets.yaml` (`>`, `<`, `*`, `N/A`) is configuration whose consumer could not be confirmed from readable code.

The footnote text has two forms, and they differ on purpose:

- `add_suppression_footnote()` in `src/viz/charts.py` returns `\* Data suppressed to protect student privacy (n<10)`. The backslash escapes the asterisk for Streamlit markdown. Pages call it through `st.caption`.
- The chat tools append `*Data suppressed to protect student privacy (n<10)` without the escape, because the tool output is returned as markdown text to the model and the chat page.

If you change the wording or the threshold, change both forms and the home-page tip together. The current tests check only that the word "suppressed" appears in the chat output (`tests/test_tools.py` lines 170-190); they do not pin the footnote text or the `(suppressed*)` marker, so a wording change will not fail a test.

## Suppression markers in charts

The achievement comparison chart adds a gray `*` annotation at the top of each suppressed bar (`src/viz/charts.py` lines 72-82). The score-distribution chart and the Explorer and Comparison tables carry the same flag as a column or as a footnote, not as a chart annotation.

Subgroup charts take a dict of group to rate where `None` means suppressed. The chart removes those groups and the page then lists them in a caption, for example "Data suppressed for: ..." (`pages/1_comparison.py` lines 268-274, `pages/2_explorer.py` lines 329-335). If fewer than two groups have data, the Explorer shows "Insufficient subgroup data" and the Comparison shows an info message for that entity (`pages/2_explorer.py` line 337, `pages/1_comparison.py` line 276).

## N/A versus zero

The app has two conventions for "no value", and they do not agree.

- **Explicit `None` checks** are the intended pattern. The Explorer metric cards use `if ela_prof is not None` and so only render "N/A" for a genuinely missing value (`pages/2_explorer.py` lines 206-215).
- **Truthiness checks** are common in the text surfaces. Expressions such as `f"{a.proficiency_rate:.1f}%" if a.proficiency_rate else "N/A"` (`pages/2_explorer.py` lines 254-259), the demographic percentages (`src/chat/tools.py` lines 338-347) and graduation rates (line 371) treat a real `0` or `0.0` as missing and print "N/A". A true zero rate would therefore look like missing data. Preserve this only when the change is deliberate; otherwise compare with `is not None`.
- **Charts coerce missing to zero.** The achievement chart and score-distribution chart use `a.proficiency_rate or 0` (`src/viz/charts.py` lines 52 and 112). A suppressed or missing rate becomes a zero-height bar, and only the gray asterisk tells the reader that the value is not a real zero. This is the one place where the "never as zero" invariant is weakened in the visible code.
- The spending chart keeps only truthy per-pupil values (`pages/1_comparison.py` lines 386-389).

The `None` rule for percent-based proficiency is implemented in the unreadable `src/data/models.py`, so it is **unverified** here. What the tests show is that `proficiency_rate` falls back to the sum of level 3 and level 4 when `percent_met_standard` is absent (`tests/test_models.py` lines 96-103), and is `None` when no percentages exist (`tests/test_models.py` lines 105-115).

## Correlation and missing metrics

The `analyze_correlation` branch of the chat tool drops rows that lack either metric before it computes r, and it refuses to report when fewer than three districts remain (`src/chat/tools.py` lines 450-454). Missing district metrics therefore never enter the statistic. This branch has no formatting test (see [testing](../testing/testing.md)).

## District-only spending

Spending comes from OSPI F-196 financial reports and exists only at the district level. The rule is enforced by message rather than by filtering:

- The chat tool `get_spending_data` returns a not-found message that states spending is only available at the district level (`src/chat/tools.py` line 410). Its tool description says the same (line 153).
- The Comparison Spending tab shows an info box when any selected entity is a school (`pages/1_comparison.py` lines 378-381).
- The Correlations page captions the district-only limitation (`pages/4_correlations.py` lines 298-307).

Do not add a school-level spending view without revisiting these messages and the F-196 source.

## Offline analysis: NULL strings and the cohort floor

The `analysis/` tooling is separate from the Streamlit app and is not imported at runtime (see [improvement benchmarks analysis](../domain/improvement-benchmarks-analysis.md)). Its rules are different from the app's:

- OSPI stores suppressed cells as the literal string `"NULL"`. Socrata's `IS NOT NULL` therefore does not remove them. `_numeric()` in `analysis/fetch.py` (lines 116-124) coerces columns with `pd.to_numeric(..., errors="coerce")`, which turns `"NULL"` into NaN and so drops suppressed rows.
- `DataFrame.min(axis=1)` skips NaN by default. `cells()` in `analysis/benchmarks.py` takes the smaller of two years' tested counts to form the cohort, so it first drops rows missing either count (`analysis/benchmarks.py` lines 58-84). Without that step a cell could pass the floor on one year's count alone.
- The analysis floor is `MIN_COHORT = 20` (`analysis/benchmarks.py` line 28), applied to the tested cohort. It is **not** the n<10 display threshold. Do not reuse one constant for the other.

## Tests that guard these rules

| Test | What it protects | Gap |
|---|---|---|
| `tests/test_models.py` suppression defaults | `is_suppressed` default false and empty reason | Does not test how the flag is derived |
| `tests/test_models.py` proficiency fallback and None | Percent-derived proficiency and `None` when empty | Depends on unverified `src/data` code |
| `tests/test_tools.py` suppressed assessment case | Chat output contains "suppressed" | Does not check the marker or the n<10 footnote |
| `tests/test_tools.py` no-results and trend cases | Empty-result messages | Do not cover zero-value or `N/A` rendering |

The analysis tooling has no automated tests in the set this page was built from. Validate its NULL and floor behavior by rerunning `python analysis/benchmarks.py summary size` and checking the output (see [analysis README](../../analysis/README.md)).

## Change checklist

When you change any layer that touches these values:

- Keep the `*` marker and the n<10 wording identical in the chart footnote, the chat footnote, and the home tip.
- Decide explicitly whether a zero is a real value. Use `is not None` for new code.
- Do not coerce a missing rate to zero in a new chart. If a bar must exist, mark it as suppressed or missing rather than plotting zero.
- Keep spending messages district-only when adding school-level views.
- Keep the offline cohort floor separate from the display threshold, and keep the `"NULL"` to NaN conversion before any min or comparison.
- Remember that `src/data/` is not readable from this wiki, so changes there must be verified against the code directly.
