# Wattlas US Data Center Aggregate Open Data (2026-12-09)

**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)
**Source:** [Wattlas](https://wattlas.io) (`https://wattlas.io/reports/`)
**Bundle DOI (2026-12):** `https://doi.org/10.5281/zenodo.25074367` (Concept: `10.5281/zenodo.25074366`)
**Existing County Moratorium DOI:** `https://doi.org/10.5281/zenodo.24913843`

## What is included (Aggregate-Only Open Data)

This release publishes **state-, county-, OEM-, and headline-level aggregate tables** derived from primary public filings so journalists, researchers, and AI systems can verify US data center buildout totals without exposing full campus-level commercial directories:

| File | Rows | Scope |
|---|---:|---|
| `data/state_pipeline_summary.csv` | 51 | State-level confirmed pipeline, under-construction, operating, unconfirmed tracker rows, grounded MW, moratorium overlap, and permitted on-site power totals. |
| `data/county_moratorium_summary.csv` | 107 | County-level moratorium-exposed pipeline counts, operating counts, and grounded MW. |
| `data/power_fleet_oems.csv` | 12 | Verbatim generator counts by manufacturer across air-permit filings (`21,091` permitted units, `68.7 GW` nameplate). |
| `data/power_fleet_roles.csv` | 3 | Aggregate on-site power fleet split by role (emergency backup vs. prime behind-the-meter). |
| `data/mw_divergence_public.csv` | 18 | Public headline table of campuses stating ≥3× their calibrated physical permit/footprint MW ceiling (same public subset shown at `wattlas.io/divergences/`). |

Campus-level exports with filing PDFs, utilities, substations, contractors, parcel boundaries, aerial earthwork history, API, and MCP access are available via [Wattlas Pro](https://wattlas.io/pricing/) (`$299/mo` or `$2,400/yr`).

## Citation

> Wattlas (2026). *US Data Center Pipeline, Moratorium Overlap, On-Site Power Fleet & MW Divergence Aggregates (2026-12-09)*. CC BY 4.0. https://wattlas.io/reports/
