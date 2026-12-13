# Superseded runs (not used in the paper)

Kaggle runs from 6-7 December 2026, before the revision:

- NHANES included ages 20-84 (27,964 people, 5,732 deaths). Ages of 80 and over are top-coded in NHANES (at 85 in
  1999-2006 and at 80 in 2007-2010), so the revision restricts the cohort to ages 20-79 (26,425 people, 4,448 deaths).
- The Cox L2 penalty grid stopped at 1 (small cohorts) or 100 (NHANES); the revision widens it to 1e6 and 1e4.

Kept for transparency only (the notebooks that produced them still write to `results/kaggle-*`). The paper and README use `results/revision/` (tuned) and `results/summary_rsf.json` plus
`results/revision/summary_rsf_nhanes.json` (defaults). `results/summary_tuned.json` is the earlier small-cohort tuned
run with the narrow Cox grid, cited in the paper only for the comparison of grids.
