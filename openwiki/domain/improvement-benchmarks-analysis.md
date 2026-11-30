---
type: Analysis Tooling
title: Improvement benchmarks analysis
description: The offline analysis/ toolkit that regenerates the figures in docs/improvement-benchmarks.md - CLI sections, file roles, the year-to-dataset map, data-shaping traps (per-year datasets, NULL strings, NaN-skipping min, grade-level scope) and its separation from the runtime Streamlit app.
tags: [analysis, benchmarks, statistics, ospi, socrata]
openwiki:
  roles: [domain, workflow]
  change_kinds: [analysis, data-vocabulary]
  source_paths: [analysis/fetch.py, analysis/benchmarks.py, analysis/artifact_data.py, analysis/stats_lite.py, docs/improvement-benchmarks.md, analysis/README.md, config/settings.py]
  symbols: [ASSESSMENT_DATASETS, YEAR_ALIASES, _sanity_check_ids, cells, entity_scores, profile, five_number, spearman_p, build_rows, build_panel]
  invariants:
    - A cell needs a tested cohort of at least 20 in both years; the cohort is the smaller of the two years' counts.
    - Suppressed values are the string "NULL" and are removed by numeric coercion in fetch.py, not by the Socrata query.
    - Nothing under analysis/ is imported by the Streamlit app; the only shared code is config/settings.py.
  validation_commands: ["python analysis/benchmarks.py summary"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:14:53.212Z
sources:
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-74b469cf1fd613f5fb82bf91
    resource: repo://analysis/artifact_data.py
  - id: openwiki-source-490368ade66ca30dfdac4faf
    resource: repo://analysis/benchmarks.py
  - id: openwiki-source-f0c56b251761ff32ca9a68f7
    resource: repo://analysis/fetch.py
  - id: openwiki-source-968204141b3124543370ca68
    resource: repo://analysis/README.md
  - id: openwiki-source-dfd1d767f0239f4f271b2b0a
    resource: repo://analysis/stats_lite.py
  - id: openwiki-source-9c5fc04f7e107f028c450dc9
    resource: repo://config/settings.py
  - id: openwiki-source-60ce2847ba99e84fbd9b3625
    resource: repo://docs/improvement-benchmarks.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:14:53.212Z" }
---

# Improvement benchmarks analysis

`analysis/` is offline tooling. It pulls OSPI assessment and enrollment data from the data.wa.gov Socrata API, caches it under `analysis/out/`, and prints the statistics behind [docs/improvement-benchmarks.md](../../docs/improvement-benchmarks.md). That note is the published narrative; this page describes the code that produces its figures and the traps that make the figures easy to get wrong. [analysis/README.md](../../analysis/README.md) is the short run guide.

The Streamlit app never imports anything under `analysis/`. The project layout in `README.md` says so, and the code agrees: `analysis/` imports `config.settings` (for `DATASET_IDS`, `get_settings`) and nothing from `src/` or `pages/`. The only thing the two sides share is that config module. See [Architecture overview](../architecture/overview.md) for the runtime side.

## Pipeline

```mermaid
flowchart TD
  A["Socrata: four SBAC datasets plus enrollment"] --> B["fetch.assessment and fetch.enrollment"]
  B --> C["analysis/out CSV cache"]
  C --> D["benchmarks.cells"]
  D --> E["entity_scores, profile and names"]
  E --> F["section functions print to stdout"]
  D --> G["artifact_data.build_rows and build_panel"]
  G --> H["data.json and topq.json"]
  F -.-> I["Tables copied by hand into docs/improvement-benchmarks.md"]
```

Caption: the cache is the only shared state between runs; the published note is updated by hand from the printed output.

### Files

| File | Role |
|---|---|
| `fetch.py` | Paginated Socrata pulls, numeric coercion, the CSV cache, the year-to-dataset map (`ASSESSMENT_DATASETS`), the grade and student-group vocabularies, and the Two-or-More-Races alias (`YEAR_ALIASES`). |
| `benchmarks.py` | Shaping (`cells`, `entity_scores`, `profile`, `names`), the band tables, the six `section_*` functions, and the CLI. |
| `artifact_data.py` | Builds `data.json` (observations plus entity table) and `topq.json` (precomputed panel figures) for an external interactive "Typical Year" page. It reuses `cells()` and `entity_scores()` from `benchmarks.py`. |
| `stats_lite.py` | numpy-only rank statistics and tests: `spearman`, `spearman_p`, `wilson`, `binom_sf`, `five_number`, plus `rankdata` and `auc`. |
| `README.md` | Run instructions and the same section table. |

`analysis/out/` holds the cached CSVs (`assessment.csv`, `enrollment.csv`). It is gitignored in the root `.gitignore`, and the cache is regenerable.

### Year-to-dataset map

`fetch.ASSESSMENT_DATASETS` maps each school year to one Socrata dataset:

| School year | Dataset ID |
|---|---|
| 2021-22 | `v928-8kke` |
| 2022-23 | `xh7m-utwp` |
| 2023-24 | `x73g-mrqp` |
| 2024-25 | `h5d9-vgwi` |

The enrollment dataset is `DATASET_IDS["enrollment"]` from `config/settings.py`. Each school year is a separate, non-cumulative dataset. 2019-20 and 2020-21 have no assessment data, so the series starts at 2021-22.

`config/settings.py` only names the two datasets the app queries: `assessment` (`x73g-mrqp`, 2023-24) and `assessment_2024_25` (`h5d9-vgwi`). `fetch._sanity_check_ids()` compares exactly those two keys against the 2023-24 and 2024-25 entries of the map and raises `RuntimeError` on a mismatch. It does not check 2021-22 or 2022-23, which exist only in `fetch.py`. The check runs at the top of `assessment()`, before the cache is read, so it also runs on cached runs. It is not called from `enrollment()`.

## CLI and sections

`benchmarks.py` takes one or more section names, or `all`, plus an optional `--refresh`:

```bash
python analysis/benchmarks.py all          # every section
python analysis/benchmarks.py summary size # just these
python analysis/benchmarks.py all --refresh # re-pull from data.wa.gov first
```

| Section | What it prints |
|---|---|
| `summary` | Five-number summary of one-year change for the latest transition, by level and subject, by grade for schools, threshold shares, and a district 5,000+ block. |
| `size` | School change quartiles by tested-cohort band (20-40 up to over 150). |
| `quartile` | Share of each size band in the top and bottom quartile of entity-level weighted change, with a Spearman correlation between enrollment and change. |
| `persistence` | Whether a top-quartile year repeats in the next year, pooled across year pairs, with a Wilson interval, an exact binomial tail, and a Spearman rho. |
| `validity` | Three checks: starting proficiency against later gain, a statewide-drift null for districts of 1,500+, and grade-band correlations with a permutation p-value. |
| `threeyear` | Districts of 5,000+ by total change from 2021-22 to 2024-25, a grade-band split for districts that cleared +4, and a sustained-gain check. |

Section names are the keys of the `SECTIONS` dict. Every section writes to stdout only. `benchmarks.py` does not write `docs/improvement-benchmarks.md`, so updating the note means copying the printed tables across.

`benchmarks.main()` loads `fetch.assessment()` and `fetch.enrollment()` once, then passes both frames to every requested section. The `--refresh` flag is forwarded to both fetch functions.

## Shaping and the statistical unit

The unit of analysis is an entity by grade by subject by transition, where a transition is a pair of consecutive school years.

- **`cells(assessment, level, group="All Students")`** filters to one organization level and one student group. For each consecutive year pair it inner-joins the two years on `(key, gradelevel, testsubject)`, sets `cohort` to the smaller of the two `count_of_students_expected` values, and sets `delta` to current minus prior proficiency in percentage points. It drops rows with a missing `delta` or `cohort`, then keeps `cohort >= MIN_COHORT` (20).
- **`entity_scores(assessment, level)`** averages `delta` per entity per transition, weighted by `cohort`. It keeps an entity only if it has at least `MIN_CELLS` surviving cells: 2 for schools and 4 for districts. Districts span more grades, so a district score built from one or two cells is not used.
- **`profile(enrollment, level)`** returns `all_students` for each entity from the enrollment extract. This is one enrollment year for all transitions, not a year-matched figure.
- **`names(assessment, level)`** returns display names keyed the same way.

Entity keys are `schoolcode` for schools and `districtcode` for districts, always cast to string. Both sides of a join must use the same cast or the joins silently drop rows.

Section-level rules differ on purpose, and the differences matter when reading the output:

- `section_quartile` sets the top and bottom cut-offs once, from the whole population of scores, and then measures each size band against those cut-offs.
- `section_persistence` recomputes the top-quartile cut inside each size band for each year pair. It skips a pair when the band has fewer than 20 entities. The "repeat" rate is compared with the 25% chance rate, and the reported P is `binom_sf(repeats, total, 0.25)`.
- `section_threeyear` uses the grade-band cell minimums 4 for the overall figure, 2 for elementary and middle, and 1 for grade 10 (which is only one grade).

## Statistical helpers

`stats_lite.py` avoids a scipy dependency. Its functions are:

- `spearman(x, y)`: rank correlation via `np.corrcoef` on tie-averaged ranks.
- `spearman_p(x, y, n=10000, seed=11)`: a two-sided permutation p-value that shuffles `y`. It is a Python loop, so it is slow. `validity` calls it for each ELA-versus-Math and grade-band comparison.
- `wilson(k, n)`: a Wilson score interval returned in percent. It is used because size bands can hold few districts.
- `binom_sf(k, n, p)`: the exact binomial upper tail `P(X >= k)`.
- `five_number(values)`: min, p10, quartiles, median, p90, max, IQR, and mean. It returns `None` when there are fewer than five non-NaN values, and the printers then show "(too few observations)".
- `auc(a, b)`: a Mann-Whitney AUC. It is defined but no current script calls it.

## Artifact outputs

`artifact_data.py --out <dir>` writes two files. Both are deterministic for a given cache.

- **`data.json`** comes from `build_rows`. It has the transition names with a "→" separator, grade codes, subject and level lists, nine display group labels, an entity table (name, district, enrollment, low-income, ELL, students with disabilities, non-white shares, county), and one row per observation. Each row stores proficiency as integer tenths. The `meta` block lists the dataset IDs.
- **`topq.json`** comes from `build_panel`. It holds the top-quartile cut, entity count, enrollment-change correlation, the bands and persistence table, and a prior-proficiency correlation for each transition.

The artifact uses its own band lists, `PANEL_BANDS` and `PERSIST_BANDS`, not `benchmarks.QUARTILE_BANDS`. Its district bands are different: it has a 5,000 cut and a 15,000 top band. Band labels and the transition arrow are display strings the external page reads verbatim, so changing them changes the rendered page. `json.dump` runs with `allow_nan=False`, so a NaN in any value (for example a degenerate correlation) raises instead of writing `NaN`.

Nothing in the repository reads these two files. The docs mention an external artifact, which is outside this repo.

## Things that will bite you

- **Each school year is a separate dataset.** Adding a year means adding its ID to `ASSESSMENT_DATASETS`. The config module has IDs for only two years, so `_sanity_check_ids()` will not catch a bad 2021-22 or 2022-23 ID.
- **The cache does not know the year map changed.** `assessment()` returns the cached CSV whenever `analysis/out/assessment.csv` exists and `--refresh` is not passed. After editing `ASSESSMENT_DATASETS`, run with `--refresh`, or the output will still come from the old pull.
- **Suppressed values are the literal string `"NULL"`.** Socrata's `IS NOT NULL` in the `where` clause does not remove them. `_numeric()` coerces `percentlevel3`, `percentlevel4`, and the counts with `errors="coerce"`, which turns `"NULL"` into NaN. `proficiency` is `(percentlevel3 + percentlevel4) * 100`, so a suppressed level makes it NaN too, and the row is dropped before caching.
- **The NaN-skipping `min` is handled upstream, not in `cells()`.** `DataFrame.min(axis=1)` skips NaN. If a count were NaN in one year, `cohort` would equal the other year's count and a cell could pass the floor on that count alone. The guard is `fetch.assessment()`, which drops rows missing `proficiency` or `count_of_students_expected` before it writes the cache. `cells()` itself does not drop a row with only one count missing. A change that feeds `cells()` from a source other than the cache must preserve that guard.
- **Grade codes are two-digit strings.** Use `"03"` and `"10"`, not `"3rd Grade"`. Grade 11 is not pulled at all. The scope is Smarter Balanced only (`testadministration='SBAC'`), grades 3-8 and 10, and ELA and Math.
- **The nine analysis student groups are a subset of the app's vocabulary.** Several are spelled with a space after the slash, as in `"Hispanic/ Latino of any race(s)"`. Only `"Two Or More Races"` has a year alias here: the API stores `TwoorMoreRaces` for 2021-22 and 2022-23. `fetch.py` does not reuse the app's `STUDENT_GROUP_YEAR_ALIASES`, which also covers Native Hawaiian/Pacific Islander.
- **Enrollment is the latest year only.** `enrollment()` keeps the most recent school year present in the extract and caches it. Size bands for every transition use that one year's enrollment.
- **Run from the repository root.** `assessment()` prints the cache path with `cache.relative_to(Path.cwd())`. Running the script from another directory raises `ValueError` after the CSV is already written, so the next run works from cache.
- **Default `MIN_COHORT` and `MIN_CELLS` are not display rules.** The analysis floor of 20 is unrelated to the app's n<10 suppression. See [Data suppression and missing values](../concepts/data-suppression-and-missing-values.md).
- **Percent proficient is a status measure.** Changes reflect enrollment and testing mix as well as instruction, and the published figures do not adjust for it.

## Relationship to the published note

`docs/improvement-benchmarks.md` is the narrative; its method table, the cohort-size and persistence tables, and the recommendations are the ones this code produces. Treat its numbers as snapshot output of this code at its analysis date, not as live values. When the data changes, rerun the sections and update the note; do not edit figures by hand except to copy newly printed output.

## Change navigation

- **Add a school year.** Add its dataset ID to `ASSESSMENT_DATASETS` in `fetch.py`. Add a `YEAR_ALIASES` entry only if group spellings change. Run `python analysis/benchmarks.py all --refresh`, then copy the printed tables into `docs/improvement-benchmarks.md`. If the app should show the year too, update `config/settings.py` as described in [Dataset vocabulary](dataset-vocabulary.md).
- **Add a student group.** Add it to `STUDENT_GROUPS` and, if the spelling changed, to `YEAR_ALIASES`. Check `artifact_data.GROUP_ORDER` and `GROUP_LABELS` too, because the artifact keeps its own group order.
- **Change a band or threshold.** Change `SIZE_BANDS`, `COHORT_BANDS`, `QUARTILE_BANDS`, or `MIN_COHORT` in `benchmarks.py`. Remember that `artifact_data.PANEL_BANDS` is separate.
- **Add a section.** Write a `section_*` function with the signature `(assessment, enrollment)`, then register it in `SECTIONS`. The CLI choices come from that dict.

## Validation

There are no automated tests for `analysis/`. The test suite does not cover it, as noted in [Testing](../testing/testing.md). Validate a change by running `python analysis/benchmarks.py summary` once the cache exists, and compare the printed figures with the note. The first run downloads about 200,000 rows and is slower without a `SOCRATA_APP_TOKEN`. The `validity` section is the slowest because of the permutation test. Later runs read the CSV cache and finish in seconds.

For the shared Socrata domain and token handling, see [Deployment and CI](../operations/deployment-and-ci.md).
