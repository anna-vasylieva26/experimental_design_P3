# Step 9. Analysis plan (on paper, not run)

Plan fixed on 2026-12-09, before any model is fitted. Nothing here was run. We write down what we would do, so the choices can't be changed after seeing results. Report section 7.

The split is grouped by processing date; gene selection happens only inside the training part; we do not use the DO_NOT_USE columns, SOFA, group or batch columns as predictors because they carry the answer, come from after admission or are technical.

## 1. The analysis table

One row per patient, admission sample only (the package has one sample per GSM and no patient ID, see limits). Full column list with units and missing codes: docs/data_dictionary.md.

- Cohort: GSE65682, analysis set (in_analysis_set = 1): 479 patients, 114 deaths within 28 days.
- Primary set: Gold + Silver = 468 patients, 109 deaths. The 11 Bronze patients (5 deaths) are out (docs/quality_rule.md, results/funnel.csv step 5).
- Outcome: death_28d, 1 = died within 28 days of ICU admission, 0 = survived 28 days. Time zero = ICU admission (blood draw).
- Columns that may enter as predictors: age (years), sex (male/female), diabetes (DM / No_DM / not recorded), the 1,500 genes (log2 intensity) minus 6 sex chromosome genes = 1,494 candidate genes.
- Columns kept but never predictors: GSM (key), batch_date (only to build the folds), sample_QC_tier (only to choose the set).

## 2. Columns that must not be used

| Column | File | Why not |
|---|---|---|
| DO_NOT_USE_endotype_cohort | GSE65682 clinical | authors' discovery/validation group, tied to processing date |
| DO_NOT_USE_endotype_class | GSE65682 clinical | made by the authors from the expression data, puts the answer inside the question |
| SOFA_24h_after_admission_NOT_BASELINE | GSE185263 clinical | measured 24 h after admission, not known at the blood draw |
| group | GSE65682 clinical | ICU or healthy; healthy controls are removed, and in all 802 samples group travels with late dates |
| days_to_event_28d | GSE65682 clinical | part of the outcome (leakage) |
| in_analysis_set, exclusion_reason | GSE65682 clinical | made from outcome availability |
| batch_date, plate_well | GSE65682 clinical | technical, used only to make the split |
| sample_QC_tier, completeness_score, qc_corr_to_median | GSE65682 clinical | quality info, used only to choose the set |
| GSM, sample_code | GSE65682 clinical | IDs |
| pneumonia_dx, abdominal_sepsis_group, thrombocytopenia, icu_acquired_infection, icu_acq_infection_paired | GSE65682 clinical | not in the models: blank in 296, 430, 384, 158 and 457 of 479 patients and the meaning of blank is not stated |

Sex chromosome genes in the 1,500 list (XIST, RPS4Y1, EIF1AY, DDX3Y, KDM5D, UTY) are removed before gene selection. They measure sex, which is already in the clinical model.

## 3. Baseline and three models (same patients, same folds)

| Model | Predictors | Method |
|---|---|---|
| 0. Baseline | none, every patient gets the overall death rate of the training part (109/468 = 23.3% in the full primary set) | no fitting, AUROC = 0.5 |
| 1. Clinical only | age, sex, diabetes | logistic regression |
| 2. Expression only | 10 genes chosen inside the training part | logistic regression with ridge (L2) penalty |
| 3. Clinical + expression | age, sex, diabetes + the same 10 genes | logistic regression with ridge penalty |

## 4. How many events (deaths) are enough

| Model | Candidate predictors | Predictors kept | Deaths per candidate | Deaths per kept predictor |
|---|---|---|---|---|
| 1. Clinical only | 3 | 3 | 109/3 = 36 | 36 |
| 2. Expression only | 1,494 | 10 | 0.07 | 10.9 |
| 3. Clinical + expression | 1,497 | 13 | 0.07 | 8.4 |

(Guide numbers with all 114 deaths: 3 predictors = 38 per predictor, 1,503 predictors = 0.076.)

What it means: genes cannot go into the model freely. We keep at most 10 genes, so the full model has 8.4 deaths per kept predictor (109/13), and the ridge penalty shrinks the coefficients further. Choosing 10 of 1,494 genes is still a search over many candidates, that's why the selection must be inside the training part and why the shuffled-outcome check is needed. A training part holds 6 of the 7 folds, on average 93 deaths; the exact number depends on the dates in the test fold.

Precision: with 114 deaths an AUROC of 0.75 has a 95% interval of 0.69 to 0.81 (Hanley-McNeil table in the guide), so a difference between models is only called a gain when the 95% interval of the paired difference excludes 0.

## 5. Split and where each step happens

- Cross-validation grouped by processing date. The 14 dates go into 7 folds, 2 dates per fold, at random with seed 2026. Repeated 10 times (seeds 2026 to 2035).
- A whole processing date is always in one fold, never split. Date is tied to enrolment period and to the authors' groups (results/confounding_tables.md).
- In each repeat, the test fold is put aside first, before any step that uses the data. Only then, on the training part only: ranking genes by t-test (died vs survived), keeping the top 10, scaling (mean and SD from the training part), choosing the ridge penalty by inner CV that is also grouped by date (the 12 training dates in 4 groups of 3).
- The test fold is only used to get predicted probabilities. Out-of-fold predictions for all 468 patients are put together and one AUROC is computed per model and repeat. We don't average AUROC per fold because small dates (26 Mar: 11 patients, 27 Mar: 17) have very few deaths.
- The external cohorts (section 8) are not touched until the final models are fixed.

## 6. Leakage controls (negative controls)

| Control | What we do | Expected | Rule (fixed now) |
|---|---|---|---|
| Shuffled outcome | shuffle death_28d among the 468 (seed 2026) and run the whole pipeline again, gene selection included | AUROC 0.5 for every model | any mean AUROC > 0.60: stop and look for leakage |
| Random numbers as genes | replace the 1,500 genes by random numbers from N(0,1), real outcome | expression-only 0.5; model 3 inside the 95% interval of model 1 | expression-only > 0.60: stop and look for leakage |
| Genes chosen before the split (contrast only) | random numbers as genes, but the top 10 chosen on all 468 patients before the split | clearly above 0.5 (guide demo with 20 genes: 0.849, vs 0.527 inside the folds) | never reported as a result, only shows what the leak would do |

## 7. Measure and interval

- Measure: AUROC of the out-of-fold predictions.
- For each patient we take the mean predicted probability over the 10 repeats.
- Interval: paired bootstrap on these predictions, 2,000 resamples of the 468 patients (seed 2026), 2.5% and 97.5% percentiles = 95% CI. The same resamples are used for every model, so the differences are paired.
- Primary result: AUROC(model 3) - AUROC(model 1) with its 95% CI. Secondary: model 2 - model 1 and model 3 - model 2.
- Decision rule: "clear gain" only if the 95% CI of model 3 - model 1 is fully above 0. If the interval includes 0: "no clear gain".

## 8. External check (secondary, each cohort reported on its own)

The final models are fitted once on all 468 patients and then applied to the other cohorts without refitting.

| Cohort | Patients / deaths | Outcome | Platform | Clinical available | Genes shared with our 1,500 |
|---|---|---|---|---|---|
| GSE272769 | 161 / 60 | death within 30 days | microarray, Affymetrix HuGene 2.1 ST (GPL17692) | age, sex (no diabetes) | 568 |
| GSE185263 | 345 / 52 | in-hospital death, window not stated | RNA-seq, Illumina HiSeq 2500 (GPL16791), log2CPM | age, sex (no diabetes) | 599 |

- Diabetes is missing and only part of the genes are shared, so for the external check we fit reduced models on GSE65682: clinical = age + sex, the 10 genes chosen only from the shared ones.
- Each gene is z-scored inside each cohort before the model is applied (different platforms have different scales).
- We report AUROC and calibration-in-the-large (mean predicted risk vs observed death rate). Even a model that ranks well will be off in calibration: 23.8% died in GSE65682, 37.3% in GSE272769 (60/161), 15.1% in GSE185263 (52/345).
- In GSE185263 site and care level travel together (Toronto is the only ICU site), so we also report the emergency-room sites and Toronto ICU separately. There is no split in the external cohorts, they are only for testing.
- The three outcomes (28-day, 30-day, in-hospital) are never pooled.

## 9. Sensitivity check (fixed now)

Main sensitivity check: the same primary difference (model 3 - model 1) in the Gold-only set (380 patients, 85 deaths). It tests whether the 88 patients with diabetes "not recorded" change the result. Second one, from quality_rule.md: all tiers (479, 114).

## OPEN

- Tool versions for the analysis (R, glmnet, pROC) are recorded with sessionInfo() at run time; the analysis was not run.
