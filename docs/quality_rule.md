# Quality rule (Step 5)

**Rule fixed on 2026-12-04, before any model result.** Report §6 (quality rule); canvas fields 8 and 9. All counts are in the analysis set (479 patients, 114 deaths in 28 days).

## 1. Missing clinical values

| Column | Missing | …survived | …died | Death rate if missing | Death rate if present | Reading |
|---|---|---|---|---|---|---|
| diabetes | 89 | 65 | 24 | 27.0% | 23.1% | doesn't look tied to outcome |
| pneumonia_dx | 296 | 222 | 74 | 25.0% | 21.9% | doesn't look tied to outcome |
| age | 0 | 0 | 0 | n/a | 23.8% | no missing values |
| sex | 0 | 0 | 0 | n/a | 23.8% | no missing values |

Diabetes - gap in the record (no positive or negative diagnosis fixed). Pneumonia_dx - probably not gap, blank means no diagnosis entered because there was no pneumonia.

## 2. Low-quality arrays

11 of the 479 patients have `qc_corr_to_median` < 0.90 (lowest 0.82). All 11 form the Bronze tier below.

## 3. Deaths by processing date

| Processing date | Patients | Died | Survived | Death proportion |
|---|---|---|---|---|
| 2013-01-22 | 34 | 5 | 29 | 14.7% |
| 2013-02-06 | 40 | 10 | 30 | 25.0% |
| 2013-02-13 | 37 | 11 | 26 | 29.7% |
| 2013-03-05 | 40 | 9 | 31 | 22.5% |
| 2013-03-07 | 42 | 10 | 32 | 23.8% |
| 2013-03-12 | 38 | 8 | 30 | 21.1% |
| 2013-03-13 | 42 | 12 | 30 | 28.6% |
| 2013-03-14 | 31 | 8 | 23 | 25.8% |
| 2013-03-19 | 31 | 6 | 25 | 19.4% |
| 2013-03-20 | 32 | 13 | 19 | 40.6% |
| 2013-03-21 | 45 | 12 | 33 | 26.7% |
| 2013-03-26 | 11 | 2 | 9 | 18.2% |
| 2013-03-27 | 17 | 1 | 16 | 5.9% |
| 2013-04-03 | 39 | 7 | 32 | 17.9% |
| Total | 479 | 114 | 365 | 23.8% |

Deaths per date match the packaged `GSE65682_batch_by_outcome.csv`.

**Pattern:** Outcome is not balanced between dates - death proportion goes from 6% on 27 March to 41% on 20 March

## 4. Gold / Silver / Bronze rule

### Candidate rules

| Rule | Bronze when… | Silver when… | Gold | Silver | Bronze | Note |
|---|---|---|---|---|---|---|
| Rule 1: project guide | outcome, age or sex missing, OR qc_corr_to_median < 0.90 | diabetes missing (otherwise Gold) | 380 | 88 | 11 | Expected counts in the 479 (guide). |
| Rule 2: canvas v0 | completeness_score < 0.80, OR qc_corr_to_median < 0.90 | none (missing diabetes is already Bronze) | 380 | 0 | 99 | DERIVED from package: 89 missing diabetes + 11 low quality − 1 overlap |

### Our counts with the chosen rule

| Tier | Expected (guide) | Our count | Match |
|---|---|---|---|
| Gold | 380 | 380 | match |
| Silver | 88 | 88 | match |
| Bronze | 11 | 11 | match |
| Total | 479 | 479 | match |

### Decision

| Item | Decision |
|---|---|
| Rule chosen | Rule 1 chosen for data assessment adequacy and consistency with the guide (to keep track on data matching) |
| Rule rejected and why | Rule 2 rejected because in this dataset completeness score of less than 0.8 fully correlated with missing diabetes observations and would remove 89 patients (27% of whom died) without evidence that the missing diabetes data is tied to outcome |
| Tiers in the PRIMARY analysis | Gold + Silver (with a note for diabetes is not recorded) |
| Tiers in the SENSITIVITY analysis | Sensitivity 1 - only Gold (to check if dropping missing diabetes observations would affect result) <br>Sensitivity 2 - all tiers (to check if removing Bronze tier affected modelling result) |
| Date the rule was fixed | 2026-12-04 |
