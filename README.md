# CSET485 – AI and Society · Assignment #1 (COMPAS)

Reproducible code for building and stress-testing a recidivism model on ProPublica's COMPAS two-year dataset.

- **Roll number:** S24CSEU0770 → dataset **COMPAS** (last digit 0), random seed **770** (last three digits)
- **Split:** 70% train / 30% test, `train_test_split(test_size=0.30, random_state=770)`

## How to reproduce

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace CSET485_A1_COMPAS.ipynb
```

Or open `CSET485_A1_COMPAS.ipynb` in Jupyter and choose **Restart & Run All**. If `data/compas-scores-two-years.csv` is
missing, the notebook downloads it from
[ProPublica's repository](https://github.com/propublica/compas-analysis/raw/master/compas-scores-two-years.csv) and checks its
SHA-256 hash, so every run uses the same input. Two consecutive runs produce a byte-identical `results/key_numbers.json`.

## What the notebook does

| Section | Content |
|---|---|
| 1 | Loading, ProPublica row filters, missing values, encoding, outliers, train-only scaling |
| 2 (Part 1) | Model A = OLS on `decile_score`; Model B = logistic regression on `two_year_recid`; median-vs-0.5 agreement matrix and mismatch diagnostics |
| 3 (Part 2.1) | Subgroup analysis by race (African-American vs Caucasian) with 95% CIs and interaction tests |
| 4 (Part 2.2) | Omitted-variable test: drop `priors_count`, before/after coefficients, % change, auxiliary regression |
| 5 (Part 2.3) | Confident wrong predictions (P ≥ 0.75 & y=0, P ≤ 0.25 & y=1), 50-row sample, profile, calibration check |
| 6 (Part 2.4) | Threshold sweep 0.05–0.95: DP, EO, PP per threshold, DP-vs-EO chart, trade-off costs |
| 7 | All key numbers written to `results/key_numbers.json` |

## Outputs

- `results/` – every table as CSV, plus `key_numbers.json`
- `figures/` – every chart as PNG (150 dpi)

## Choices that differ from the brief's wording

- **Target for Model B.** The brief names `is_recidivist`, but there is no such column. `two_year_recid` is used because COMPAS predicts
  two-year recidivism; `is_recid` also counts 220 people who reoffended only after the two-year window.
- **Row filters.** ProPublica's standard filters are applied (screening within ±30 days of arrest, valid recidivism record, no ordinary
  traffic offences), giving 6,172 rows from 7,214.
- **Fairness chart axes.** The brief fixes both axes at 0–1.5. Thresholds ≥ 0.45 fall outside that range here, so the chart has
  the specified panel (with off-scale points pinned to the edge and listed) and a second full-range panel.
