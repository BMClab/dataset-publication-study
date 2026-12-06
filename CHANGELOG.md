# Changelog

All notable changes to this study are documented here.

## 0.2.0 — 2026-12-06

### Added
- General format, engine, layout, naming, unit, and coordinate-convention recommendations in [`guide/choosing-formats-and-readers.md`](guide/choosing-formats-and-readers.md), with explicit source labels (`This study`, `Balance study`, `Documentation`).
- Continuous repository checks (`scripts/check_repo.py`, `scripts/compare_public_check.py`), GitHub Actions workflows (`checks.yml`, `public-release-check.yml`), and Dependabot configuration (`.github/dependabot.yml`).
- Repository audit record in [`AUDIT-2026-12-06.md`](AUDIT-2026-12-06.md).

### Changed
- Scoped Polars guidance in the format guide to downloaded files and cited the public Zenodo small-file read failure; added a dated correction note to [`evidence/reports/lab_format_benchmark.md`](evidence/reports/lab_format_benchmark.md) and updated [`evidence/README.md`](evidence/README.md).
- Corrected unit/naming standard citations in the guide (removed erroneous ISO/TS 11239 mapping for UCUM, clarified CF Conventions and Motion-BIDS schemas, reconciled unit grammars, pinned the PPDS v0.1.1 dictionary link, and noted `DELTA_BINARY_PACKED` impact on large `INT64` columns).
- Added dated correction notes to historical evidence reports (`storage_format_discussion.md`, `lab_formats_peer_review.md`, `lab_format_benchmark.md`, `storage_hosting_assessment.md`, `zenodo_access_tests.md`, `storage_benchmark.md`, `reader_benchmark.md`) and updated [`evidence/provenance.json`](evidence/provenance.json).
- Clarified case-study details (`pyarrow` requirement for DuckDB `.pl()`, fourth Plotly weather query, legacy PPDS column naming, damaged-input probe counts) and `README.md` license scope, CI triggers, and pinned PPDS v0.1.1 software DOI.
- Hardened `examples/reader_checks.py`, `evidence/methods/public_release_check.py`, `scripts/compare_public_check.py`, `scripts/check_repo.py`, and CI job timeouts (`timeout-minutes: 15`).

## 0.1.0 — 2026-11-25

- Initial public release of the format/reader guide, toolkit decision standard, worksheet, PPDS worked case, archived benchmark observations and reports, cohort join example, and marimo reader-check notebook ([DOI 10.5281/zenodo.24546053](https://doi.org/10.5281/zenodo.24546053)).
