# 2027 U.S. RV Length Limits — Aggregate Study

[![DOI](https://zenodo.org/badge/github/1508132208.svg)](https://doi.org/10.5281/zenodo.25552831)

**Publisher:** CampGauge (campgauge.com) · **Catalog release:** v7 · **Catalog generated:** 2026-12-18T14:59:45.932Z
**Canonical report:** https://campgauge.com/reports/2027-rv-length-limits/

## What this is

An original, reproducible **aggregate analysis** of published length limits in the CampGauge catalog. It answers one question: for campgrounds that publish an equipment-length cap, what share still accept a 20, 25, 30, 35 or 40 ft rig?

Headline 30 ft findings (published caps only):

| Rig type | Campgrounds with a published cap | Pass at 30 ft | Pass rate | Rejected |
|---|---:|---:|---:|---:|
| Travel trailer | 209 | 176 | 84.2% | 33 |
| Motorhome (motorhome cap, else generic RV cap) | 236 | 214 | 90.7% | 22 |

## Files

- `summary-by-length.csv` — 20/25/30/35/40 ft survival counts for both rig types.
- `summary-by-state.csv` — per-state directory counts, published-cap counts and 30 ft pass rates.
- `methodology.md` — exact definitions, comparators and separation rules.
- `CITATION.cff` — citation metadata for media, researchers and repositories.
- `LICENSE-STUDY-CC-BY-4.0.txt` — license for CampGauge's original aggregate tables and text.

## Boundaries you must respect

- **No raw records.** This package contains only CampGauge-computed aggregate statistics. It does not redistribute any campground-level or campsite-level RIDB / Recreation.gov / NPS records, and no raw source file is included.
- **Published caps only.** Campgrounds with no published cap for a rig type are excluded from that denominator. An unpublished limit is never counted as a pass or as unlimited.
- **Rig types are not interchangeable.** A travel trailer is checked only against a published trailer cap. A generic RV cap is used for a motorhome only when no motorhome-specific cap exists, and is never applied to a trailer.
- **Exact comparators.** Inclusive `≤` limits accept an exact match; strict `<` limits do not. A rig exactly at an inclusive cap has zero length margin.
- **Not live availability.** Live availability not checked. Passing a published length cap does not confirm a site is open, available, reachable or suitable for your specific vehicle.

## Source statements

- **No claim to original U.S. Government works.** Underlying Recreation.gov / RIDB and NPS data are U.S. Government works; CampGauge claims no copyright in them and does not imply government endorsement.
- CampGauge original analysis, tables and documentation: CC BY 4.0 (see `LICENSE-STUDY-CC-BY-4.0.txt`).
