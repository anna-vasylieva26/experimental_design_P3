# Step 10. Empty results tables and figures

Drawn on 2026-12-09, before any result exists. No number cell is filled. The plan is in docs/analysis_plan.md and it doesn't change after the tables are filled.

The primary result will be the difference in AUROC between the clinical + expression model and the clinical-only model, on the same 468 patients and the same folds.

AUROC values: out-of-fold predictions, mean over 10 repeats of date-grouped CV. 95% CI: paired bootstrap, 2,000 resamples, seed 2026.

## Table 1. AUROC of each model (GSE65682, Gold + Silver: 468 patients, 109 deaths in 28 days)

| Model | Predictors | AUROC | 95% CI |
|---|---|---|---|
| 0. Baseline | overall death rate | 0.50 | - |
| 1. Clinical only | age, sex, diabetes | | |
| 2. Expression only | 10 genes chosen in the training part | | |
| 3. Clinical + expression | age, sex, diabetes + 10 genes | | |

## Table 2. Paired differences (same patients, same folds)

| Comparison | AUROC difference | 95% CI | Interval includes zero? | Reading |
|---|---|---|---|---|
| 3 - 1 (primary) | | | | clear gain / no clear gain |
| 2 - 1 | | | | |
| 3 - 2 | | | | |

## Table 3. Negative controls

| Control | Model | Expected | Observed AUROC | Pass? |
|---|---|---|---|---|
| Shuffled outcome | 1. Clinical only | 0.5 | | |
| Shuffled outcome | 2. Expression only | 0.5 | | |
| Shuffled outcome | 3. Clinical + expression | 0.5 | | |
| Random numbers as genes | 2. Expression only | 0.5 | | |
| Random numbers as genes | 3. Clinical + expression | inside the 95% interval of model 1 | | |
| Genes chosen before the split (contrast only) | 2. Expression only | clearly above 0.5 | | not a pass/fail, shows the leak |

Pass = AUROC <= 0.60. If any shuffled or random check fails we stop and don't report Table 1 and 2 as valid.

## Table 4. Events per variable (primary set, 109 deaths)

| Model | Candidate predictors | Predictors kept | Deaths per candidate | Deaths per kept predictor |
|---|---|---|---|---|
| 0. Baseline | 0 | 0 | - | - |
| 1. Clinical only | 3 | 3 | 36 | 36 |
| 2. Expression only | 1,494 | 10 | 0.07 | 10.9 |
| 3. Clinical + expression | 1,497 | 13 | 0.07 | 8.4 |

These are design numbers, not results, so they are filled in now.

## Table 5. External check (reduced models: age + sex + shared genes, fitted once on GSE65682, no refitting)

| Cohort | Outcome | Platform | Patients / deaths | Shared genes | AUROC clinical (age + sex) | AUROC clinical + expression | Difference (95% CI) | Mean predicted risk vs observed |
|---|---|---|---|---|---|---|---|---|
| GSE65682 (development, CV) | death within 28 days | Affymetrix HG-U219 microarray | 468 / 109 | 1,500 | | | | |
| GSE272769 | death within 30 days | Affymetrix HuGene 2.1 ST microarray | 161 / 60 | 568 | | | | |
| GSE185263, all sites | in-hospital death | RNA-seq, Illumina HiSeq 2500 | 345 / 52 | 599 | | | | |
| GSE185263, emergency rooms | in-hospital death | RNA-seq | 265 / 32 | 599 | | | | |
| GSE185263, Toronto ICU | in-hospital death | RNA-seq | 80 / 20 | 599 | | | | |

Rows are never pooled: the outcome windows and the platforms differ.

## Table 6. Sensitivity check (fixed on 2026-12-09)

Setting changed: the analysis set. Compared: the primary difference 3 - 1.

| Analysis set | Patients / deaths | AUROC model 1 | AUROC model 3 | Difference 3 - 1 | 95% CI | Interval includes zero? |
|---|---|---|---|---|---|---|
| Primary: Gold + Silver | 468 / 109 | | | | | |
| Sensitivity: Gold only | 380 / 85 | | | | | |
| Second sensitivity: all tiers | 479 / 114 | | | | | |

If a sensitivity result points another way than the primary, we report both and don't pick the better one.

## Figures (planned)

| Figure | What it shows | Why |
|---|---|---|
| F1 | PCA of the 1,500 genes for the 479 patients, points coloured by processing date (second panel: coloured by outcome) | shows if the genes still group by date after the authors' ComBat correction |
| F2 | ROC curves of models 1, 2 and 3 (out-of-fold, primary set) | the main comparison |
| F3 | Bootstrap distribution of AUROC(3) - AUROC(1) with 0 marked | shows whether the interval includes 0 |
| F4 | Calibration: mean predicted risk vs observed death rate in each cohort | external check, the outcome rates differ |
| F5 | Pipeline from raw files to the analysis table (docs/pipeline_omage_step8.jpg) | already drawn, step 8 |
