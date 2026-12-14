# Files

- [Dataset IDs and query vocabulary](dataset-vocabulary.md) - Socrata dataset IDs per school year, the literal grade codes and student-group spellings the OSPI datasets store, display-label maps, and year-based aliasing, all owned by config/settings.py. Use it before changing any dataset ID, grade, student group, or school-year default.
- [Improvement benchmarks analysis](improvement-benchmarks-analysis.md) - The offline analysis/ toolkit that regenerates the figures in docs/improvement-benchmarks.md - CLI sections, file roles, the year-to-dataset map, data-shaping traps (per-year datasets, NULL strings, NaN-skipping min, grade-level scope) and its separation from the runtime Streamlit app.
