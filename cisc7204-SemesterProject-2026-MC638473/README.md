# Overall analysis module — CISC7204 semester project (Team 04)

HE Xinhua · MC638473 · CISC7204 Class A · Team 04

This is my part of the six-person semester project: the overall weighted baseline that every
other module compares against.

## Research question

Do employment arrangements differ across occupations with different exposure to language-model
AI, and how large are those differences once the sample is weighted?

Three outcomes are measured: usual part-time work, involuntary part-time work (the official
WKSTAT 21/22 measure) and multiple jobholding. Exposure groups are employment-weighted terciles
of the AI exposure score.

## Dataset source and permissions

- IPUMS CPS Basic Monthly, 2024 extracts (public, registration required): https://cps.ipums.org
- AI exposure ratings from the public `openai/GPTs-are-GPTs` repository, `data/occ_level.csv`
  (occupation-level scores linked through Census 2010 → SOC 2010 → SOC 2018 → O*NET-SOC).
- The shared analysis table used by all six modules is derived from the above and contains no
  personal identifiers; it is not redistributed here.

## Methods and tools

Python, pandas, NumPy, Matplotlib. The module rebuilds the sample, builds the employment-weighted
exposure terciles with fixed cut-offs, computes weighted rates for the three outcomes, reports
High-minus-Low gaps and runs automated validation checks against the stored grouping.

## Key findings

- Usual part-time falls monotonically from 18.58% (low exposure) to 12.57% (high), a gap of
  −6.01 percentage points.
- Involuntary part-time falls by about −2.9 points in the same direction.
- Multiple jobholding is the exception: it peaks in the middle group (6.32%).
- All three high–low gaps keep their sign under every alternative exposure score, which is why
  each number in the report names the score it uses.

![High minus Low gaps](images/gaps.png)
Figure 1. High-minus-Low gaps for the three outcomes; the bars are signed differences in percentage points.
![Weighted rates by exposure group](images/rates_by_exposure_group.png)
Figure 2. Weighted rates by exposure group, each panel with its own valid denominator and the unweighted n printed at the markers.
## Limitation

The design is descriptive and cross-sectional: the gaps describe the supplied 2024 sample and do
not identify a causal effect of AI exposure. Survey-design variables needed for design-based
confidence intervals are not in the extract, and occupational exposure is measured at the
occupation level, not for individual jobs.

## Reproduction

```bash
pip install -r requirements.txt
python run_overall_analysis.py        # or open Overall_Analysis.ipynb and run all cells
```

Inputs: the shared analysis table (`analysis_table.parquet`, 2,466,226 person-months) and the
full-precision overall reference file. Outputs: the rounded rate table, a robustness table, the
two figures above, and `validation_checks.csv` (all checks must pass).
