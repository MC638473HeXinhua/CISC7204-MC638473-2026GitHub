# HE Xinhua — Data Science Portfolio

MC638473 · CISC7204 Class A · University of Macau

I work on weighted survey data: building analysis tables, checking that subgroup figures reconcile
with the overall baseline, and turning the results into figures a non-specialist can read.

## Skills

- Python (pandas, NumPy, Matplotlib), Jupyter
- Survey weighting and subgroup reconciliation
- Data validation: automated checks, SHA-256 manifests, reproducible runs
- Git and GitHub Pages

## Project showcase

### Overall analysis module — CISC7204 semester project (Team 04)

**Research question.** Do employment arrangements differ across occupations with different
exposure to language-model AI, and how large are those differences once the sample is weighted?

**Status.** Completed as part of the six-person team project; the report and the 13-minute
storytelling video were submitted in December 2026.

**Findings.** Usual part-time work falls from 18.58% in the low-exposure group to 12.57% in the
high-exposure group, a gap of −6.01 percentage points. Involuntary part-time falls by about
−2.9 points in the same direction. Multiple jobholding is the exception: it peaks in the middle
group at 6.32%. All three high–low gaps keep their sign under every alternative exposure score.

![High minus Low gaps](cisc7204-SemesterProject-2026-MC638473/images/gaps.png)

The figure reads left to right by exposure group; the bar under each panel is the signed gap,
so the reader does not have to subtract the numbers by hand.

![Weighted rates by exposure group](cisc7204-SemesterProject-2026-MC638473/images/rates_by_exposure_group.png)

Each panel uses its own valid denominator and prints the unweighted n at each marker, so a
six-point fall cannot be made to look like a collapse.

**Limitation.** The design is descriptive and cross-sectional. The gaps describe the 2024 sample
and do not identify a causal effect of AI exposure; survey-design variables needed for
design-based intervals are not in the extract.

**Project repository.** [View the code and README](https://github.com/MC638473HeXinhua/CISC7204-MC638473-2026GitHub/tree/main/cisc7204-SemesterProject-2026-MC638473)

## Feedback and improvement

Peer feedback: "The two figures are readable, but a reader who opens the page cold does not know
what the bars mean or why there are three panels. Add one sentence under each figure."

Improvement: added a short interpretation under both figures on this page and in the project
README, and added the axis meaning to the README description.
Commit: `Improve figure captions and explain project findings`

## Other coursework

- [Assignment 01 — Module 01–05 labs and Module 06 final project](https://github.com/MC638473HeXinhua/CISC7204-MC638473-2026GitHub/tree/main/cisc7204-Assgn01-2026-MC638473)
- [Assignment 02 — Modules 01–05 labs](https://github.com/MC638473HeXinhua/CISC7204-MC638473-2026GitHub/tree/main/cisc7204-Assign02-2026-MC638473)

## Contact

mc63847@um.edu.mo
