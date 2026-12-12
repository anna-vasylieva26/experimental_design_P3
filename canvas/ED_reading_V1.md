# Experimental design canvas: fields 1–4

## 1 | Question and objective

*What biological or biomedical question is being asked? Is the purpose descriptive, exploratory, hypothesis-testing or predictive?*

**Question:** Does whole-blood gene expression measured at ICU admission add to age, sex and diabetes in predicting death within 28 days, compared with these three clinical variables alone?

**Objective:** predictive – building a prognostic model that ranks which patients will likely die using admission inputs. Model validation and confounder sensitivity analysis.

## 2 | Hypothesis, prediction and measured outcome

*State the hypothesis and a prediction that could challenge it. What is measured, in what units and at what time?*

**Null hypothesis (H0):** adding admission blood expression to age, sex and diabetes does not improve the ranking of patients who die within 28 days: AUROC(clinical + expression) = AUROC(clinical), ΔAUROC = 0.

**Alternative (H1):** ΔAUROC > 0 on the same patients and the same folds.

**Prediction task:** binary outcome `death_28d` (1 = died within 28 days of ICU admission, 0 = survived 28 days), predicted by:

- **Clinical variables:** age, sex, diabetes.
- **Gene expression:** at most 10 genes chosen inside from 1,494 candidates (the 1,500 top variable genes in the data package minus 6 sex-chromosome genes).
- **Integrated:** clinical + the same 10 genes.
- **Baseline:** the overall death rate for everyone.

**Challenge criterion (fixed 2026-12-09):** adding gene expression improves the model only if the 95 % paired-bootstrap interval of AUROC(clinical + expression) − AUROC(clinical) lies fully above 0.

**Measured:**

- **outcome** = death within 28 days after ICU admission;
- **predictors** = log2 microarray intensity and admission clinical record (for age, sex and diabetes diagnosis);
- **performance measure** = AUROC of out-of-fold predictions.

## 3 | Units and sample size

*What is the biological unit? What receives an independently allocated treatment, or is sampled? What is actually measured? Counts at each level; scope of inference.*

**Observational unit:** one patient’s whole-blood (PAXgene) sample at ICU admission. The package has no patient ID, so “one sample = one patient” is inferred from the paper, not shown in the data. Counts: 802 samples → 479 ICU patients with a 28-day outcome (114 deaths, 365 survivors) → primary set 468 patients (109 deaths). The deaths set the model precision, not the rows or genes.

**Unit of inference:** ICU patients with sepsis like those enrolled in the MARS cohort from GSE65682.

**Assigned:** nothing was assigned by anyone. We use secondary data containing observations from whole-blood samples of ICU patients, along with their recorded diagnoses and outcomes (died/survived), which are already established facts.

| Cohort | Role in analysis | Description | Outcome definition | Rows in package / analysis patients |
|---|---|---|---|---|
| GSE65682 | Main: model development (primary set 468 / 109) | Whole-blood gene-expression profiles from critically ill ICU patients. Blood collected at ICU admission and during ICU stay. Genome-wide expression measured using Affymetrix HG-U219 microarrays. Includes clinical information on infection, pneumonia, thrombocytopenia and patient characteristics. | death within 28 days | 802 / 479 (114 deaths); primary 468 (109) |
| GSE272769 | External check, reported alone (30-day outcome) | Whole-blood gene-expression profiles from 161 critically ill patients with sepsis. Samples collected within 24 hours of ICU admission. Affymetrix Human Gene 2.1 ST microarrays. Includes clinical information on age, sex, septic shock, neutrophil count and 30-day survival. | death within 30 days | 161 / 161 (60 deaths) |
| GSE185263 | External check, reported alone (in-hospital outcome; sites separately) | Whole-blood RNA-sequencing data from patients with early/pre-sepsis or sepsis, collected at four emergency departments and one ICU. Includes clinical information on disease severity, organ dysfunction, mortality and sepsis-related endotypes. | death in hospital | 392 / 345 (52 deaths) |

**Initial dataset:** 802 records in GSE65682.

**Data filtering:**

1. 802 records after joining clinical and gene-expression data by GEO sample identifier (GSM).
2. 42 healthy controls excluded.
3. 281 ICU patients without a recorded 28-day outcome excluded.
4. 479 ICU patients with an available 28-day outcome retained for analysis.

**Final analysis cohort:** 479 patients, including 114 deaths and 365 survivors.

**Quality assessment:**

| Tier | Rule | Patients | Deaths |
|---|---|---|---|
| Gold | all clinical data present, `qc_corr_to_median`\* ≥ 0.90 | 380 | 85 |
| Silver | diabetes not recorded, `qc_corr_to_median` ≥ 0.90 | 88 | 24 |
| Bronze | `qc_corr_to_median` < 0.90 | 11 | 5 |

- **Primary analysis – for model training:** Gold + Silver (468 patients, 109 deaths).
- **Sensitivity check:** Gold only (380 patients, 85 deaths) and all tiers (479 patients, 114 deaths).

\* `qc_corr_to_median` – quality score for each patient's expression array (one blood sample). It measures how similar that sample's gene-expression profile is to the typical profile in the dataset.

## 4 | Comparison structure

*What is compared with what? Assigned or observed? Contrasts; repeated, paired or nested structure.*

**What is compared:** models (listed below). All models score the same 468 patients, so every comparison is paired.

**Model comparisons:**

- Baseline (death rate for everyone) vs clinical only: does the clinical model rank at all?
- Expression only vs clinical only, and integrated vs expression only (secondary).
- Integrated (clinical + expression) vs clinical only: ΔAUROC with 95 % CI (primary).

**Structure:** observational cohort with found blocks: 14 array processing dates in GSE65682, collection site in GSE185263. One admission sample per patient.

**Design type:** observational with found blocks; paired model comparison.

| Design type | In our study? | Reason (what we saw in the data) |
|---|---|---|
| Completely randomised | NO | Nothing was randomly assigned: disease, death and survival were only observed. |
| Randomised block | PARTLY: found block | GSE65682 has 14 array processing dates (batches), and each date holds both survivors and deaths (1–13 deaths per date); GSE185263 has a collection site. Nobody balanced these, they just exist in the data. |
| Factorial / crossed | PARTLY: in the analysis | Two predictive models are built (based on clinical variables, and gene-expression) and effects of two models are added. |
| Nested | PARTLY | In GSE65682 each patient's sample was processed on exactly one of 14 dates (patients nested in dates), and the two hospitals are not recorded; in GSE185263 patients are nested in collection sites. |
| Repeated measures / matched pairs | PARTLY: in the analysis | In the analysis every patient is scored by all three models, so results are paired per patient. |

# 5. Co-variation and allocation
What travels together (in the data): 
1) The processing date travels together with enrolment period and the authors’ discovery/validation groups.In GSE65682, sample processing dates are strongly confounded with the original authors’ discovery/validation splits—and by extension, enrolment periods (e.g., 21 Mar is 45/0 discovery/validation, 3 Apr is 37/2, and 22 Jan is 6/28). Furthermore, all 42 healthy controls were processed exclusively on later dates starting 13 March, meaning a model could distinguish controls from ICU patients based solely on processing batch rather than disease biology, they are removed from the analysis.
2) The death proportion by date runs from 1/17 (27 Mar) to 13/32 (20 Mar), χ² = 12.56, 13 df, p = 0.48. This shows no clear date effect, but with 114 deaths it does not rule one out, and date and enrolment period cannot be separated. 
3) Sex-linked gene expression. Sex chromosome genes dominate the top variance rankings in GSE65682, reflecting patient sex—a covariate already captured in the clinical model—rather than mortality biology. 
4) Site travels with care setting and severity. In GSE185263, Toronto is the sole ICU site and exhibits the highest in-hospital mortality (25.0%, 20/80) compared to the combined emergency room sites (12.1%, 32/265), making geographic site, country, and baseline acuity impossible to separate. (Additionally, Vancouver has only 11 patients and 0 deaths, preventing a standalone AUROC calculation if held out). 

Unknown (unmeasured confounders): Several key clinical and technical variables are absent from the datasets, including pre-draw steroid or immunosuppressive therapy, leukocyte differential counts (cell mix), baseline severity scores (the only SOFA score in GSE185263 is recorded 24 hours post-admission and flagged DO NOT USE), hospital of enrolment (in GSE65682), antibiotic timing, and patient-level identifiers to verify whether repeat samples exist. 

Strategy: no randomisation is possible in reused data, so we block at analysis. A whole processing date is always in one cross-validation fold, the 6 sex-chromosome genes are removed before gene selection, a PCA of the genes coloured by date, GSE185263 sites are reported separately.
# 6. Controls, comparison and split

*What is compared with what? What are the controls? How is the data split and what stays together?*

**Comparison:** Clinical-only model (age, sex, diabetes) vs clinical + expression model on the same 468 patients (Gold + Silver). Expression-only model and the overall death rate (baseline) are also reported.

**Controls:** No healthy controls in the analysis (42 healthy samples are removed, they were processed only on later dates). The "controls" in our design are the baseline model and the negative controls: shuffled outcome and random numbers as genes (both should give AUROC 0.5, stop if > 0.60), and genes chosen before the split as a contrast that shows the leak.

**Split:** Cross-validation grouped by processing date (14 dates, 7 folds, 10 repeats). A whole date stays in one fold. At most 10 genes are chosen, only inside the training part (109 deaths, 8.4 deaths per kept predictor). Details in docs/analysis_plan.md.

# 7. Replication and precision
Replication: the independent units are patients, so the replicates are patients and the deaths set the effective sample size: 114 in all 479 patients, 109 in the primary set. Repeated samples of one patient would not be independent. The package has no patient ID, so such repeats cannot be checked and we use only the admission sample of each patient. The 10 repeats of cross-validation are not replicates: they re-split the same patients, which lowers the noise from any one split but adds no information. The external cohorts, GSE272769 (161 patients, 60 deaths) and GSE185263 (345 patients, 52 deaths), are a separate level of replication. Their outcomes differ, so they are analysed on their own with reduced models and never pooled.

Sample size. All tiers: 479 patients, 114 deaths. Primary set (Gold + Silver): 468 patients, 109 deaths. Gold only: 380 patients, 85 deaths. Events per variable: the clinical model has 3 predictors, about 36 deaths each; the integrated model keeps 13 predictors (3 clinical, 10 genes), about 8.4 deaths each. The 1,494 candidate genes would give 0.07 deaths each, so genes enter only through selection inside the training fold and ridge shrinkage. 

Precision: cross-validation is grouped by processing date. The 14 dates form 7 folds of 2 dates, repeated 10 times (seeds from 2026–2035). Each patient's out-of-fold predictions are averaged over the repeats and scored by AUROC. The 95 % interval comes from a paired bootstrap of 2,000 resamples (seed 2026), using the same resamples for every model. The bootstrap treats patients as independent although patients on one date are processed together, so the interval may be somewhat too narrow. With 109 deaths, an AUROC of 0.75 has an interval of about 0.69 to 0.81, so a small gain is noise unless the interval of the paired difference excludes 0. 

# 8. Measurement and platform

Outcome: Death within 28 days comes from the clinical record. The platforms measure only the predictor, blood gene expression. 

Platforms. Main cohort GSE65682: Affymetrix HG-U219 microarray (GPL13667), 24,646 probes after the authors' variance filter, log2 RMA intensity, ComBat-corrected before deposit. The package keeps the 1,500 highest-variance genes. External checks: GSE272769 on Affymetrix HuGene 2.1 ST (GPL17692), and GSE185263 on Illumina HiSeq 2500 RNA-seq (GPL16791, log2 CPM). 

Limits: A microarray sees only genes that have a probe, and its signal saturates at the high end. 751 probes read more than one gene (62 of our 1,500 gene columns), so these columns carry only the first gene's name. Whole blood is a mixture of cells, so a gene signal can reflect cell mix. The authors' normalisation and ComBat correction cannot be undone. Platforms are never mixed in one model, and only 568 (GSE272769) and 599 (GSE185263) genes are shared with the main cohort. 

Quality tagging (rule 1, fixed 2026-12-04): Bronze = outcome, age or sex missing, or qc_corr_to_median < 0.90; Silver = diabetes missing only; Gold = the rest. The v0 rule (completeness < 80 % = Bronze) was rejected because it would drop all 89 patients without a diabetes record. RNA-seq (external only): < 2 million counted reads flagged (4 samples). Since this is a public data, we are not going to have generation cost.

# 9. Reproducibility

*Can someone else get the same numbers from the same files?*

- Data package frozen on 21 Nov 2026, md5 of every file in data/MANIFEST_md5.txt. All 15 files match. Note: on Windows git can change line endings to CRLF and then md5 doesnt match, the md5 is for files with LF endings (as downloaded from GitHub).
- All counts in the checkpoint table, funnel and quality tiers can be redone by hand with the steps in README.md (How to rerun).
- Every choice that could change a result has a date in docs/decision_log.md. Quality rule fixed 2026-12-04, analysis plan fixed 2026-12-09, both before any model result.
- Seeds fixed in advance (2026 for shuffling, bootstrap and folds; 2026-2035 for CV repeats).
- Steps done by the authors that we cannot undo: RMA normalisation, probe filtering (49,386 to 24,646 probes), ComBat batch correction, choosing the top 1,500 genes (docs/pipeline_table.md).
- Repository is tagged at hand-in.

# 10. Claims and limits

*What will we be allowed to say at the end, and what not?*

**Claim:** whether blood gene expression at ICU admission adds to age, sex and diabetes in predicting 28-day death in 479 MARS ICU patients (114 deaths; 468 / 109 in primary analysis). "Clear gain" only if the lower end of the 95% CI of the AUROC difference is above 0. "No clear gain" is an acceptable result.

**Not allowed to say:** that genes cause death; that the model works in other hospitals; that results from the 30-day or in-hospital cohorts are the same outcome as ours.

**Main limits:** weak clinical baseline, data already batch-corrected by the authors, date tied to enrolment, no patient ID, no steroid or cell count data. Full list in report section 8.
