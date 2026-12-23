# Methodology — 2027 U.S. RV Length Limits Aggregate Study

## Inputs

Catalog release `v7` (generated 2026-12-18T14:59:45.932Z), containing 4,036 directory campground records and their published equipment-limit aggregates sourced from official federal and state records. Only aggregate `equipment` facts attached to campground records are used here; no raw campsite rows are exported.

## Units and comparators

- Internal comparisons use exact decimal micrometres: `1 ft = 304.8 mm` and `1 in = 25.4 mm`.
- A strict cap (`<`) excludes a rig equal to the limit.
- An inclusive cap (`≤`) accepts a rig equal to the limit, flagged as **zero margin** because any measured addition excludes it.
- Display rounding is never fed back into comparisons.

## Denominators by rig type

1. **Travel trailer** — campgrounds with a published `trailer` equipment cap.
2. **Motorhome** — campgrounds with a published `motorhome` cap; if absent, a generic `rv` cap is used. A generic RV cap is never applied to a travel trailer.
3. Campgrounds without a published cap for the selected rig type are excluded from that rig's denominator. Unknown is never treated as a pass.

## Aggregation

For each rig length in {20, 25, 30, 35, 40} ft and each rig type, we report: campgrounds with a published cap, count passing, pass rate (percent, one decimal), rejected count, and zero-margin exact-cap count. State tables aggregate directory campground count, published-cap counts and 30 ft pass rates.

## Reproduction

Run `node --import tsx scripts/build-public-rv-length-study.ts` in the CampGauge repository at the same catalog release. The script deterministically emits the CSV files in this directory from the published catalog index.

## Limitations

- Campground-level caps are a first filter; a specific campsite may have a tighter limit.
- This study does not evaluate season, booking-release timing, live availability, road access, hookups or vehicle combination rules.
- **Live availability not checked.**

**No claim to original U.S. Government works.**
