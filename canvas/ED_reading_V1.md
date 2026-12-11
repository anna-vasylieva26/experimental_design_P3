# 1. Question and objective

*What biological or biomedical question is being asked? Is the purpose
descriptive, exploratory, hypothesis-testing or predictive?*

**Question:** Does adding a whole-blood leukocyte-derived
gene-expression profile of patients to clinical variables such as age,
sex, and diabetes improve the prediction of 28-day mortality or ICU
admission compared with clinical variables alone?

**Objective:** Predictive modelling and confounder sensitivity analysis
using a public clinical--omics cohort.

# 2. Hypothesis, prediction and measured outcome 

*State the hypothesis and a prediction that could challenge it. What is
measured, in what units and at what time?*

**Null hypothesis (H0):** Adding the whole-blood leukocyte-derived
gene-expression profile to age, sex, and diabetes does not improve the
model's ability to distinguish patients who die within 28 days from
those who survive. The AUROC of the clinical-plus-expression model
equals that of the clinical-only model; therefore, ΔAUROC = 0.

**Alternative hypothesis:** Adding gene expression improves the model's
ability to distinguish patients who die within 28 days from those who
survive. The AUROC of the clinical-plus-expression model is higher than
that of the clinical-only model; therefore, ΔAUROC \> 0.

**Prediction task:** Predict a binary outcome --- death within 28 days
(yes/no) --- using three groups of predictors:

1.  **Clinical variables:** age, sex, and diabetes.
2.  **Molecular variables:** gene-expression profiles.
3.  **Integrated model:** clinical and molecular variables combined.

**Challenge criterion:** Adding molecular features must produce an
improvement in AUROC over the clinical-only model that exceeds its
confidence interval.

# 3. Units and sample size 

*What is the biological unit? What receives an independently allocated
treatment, or is sampled? What is actually measured? Counts at each
level; scope of inference.*

**Observational unit:** A whole-blood sample from one critically ill
patient with sepsis, collected within 24 hours of ICU admission. N = 479
patients with a defined 28-day outcome (114 deaths and 365 survivors),
selected from the 802 records in GSE65682.

**Unit of inference:** Adults (\>18 years old) with sepsis admitted to
an ICU, similar to the patients in the MARS consortium cohort
(GSE65682).

No treatment was assigned by the researchers. This is a secondary-data
analysis using observations from whole-blood samples of ICU patients,
together with their recorded diagnoses and outcomes (death or survival).

## Cohort overview

  --------------------------------------------------------------------------
  **Cohort**        **GSE65682**        **GSE272769**     **GSE185263**
  ----------------- ------------------- ----------------- ------------------
  **Role in         Main cohort for     Model validation  Model validation
  analysis**        modelling                             

  **Description**   Whole-blood         Whole-blood       Whole-blood
                    gene-expression     gene-expression   RNA-sequencing
                    profiles from       profiles from 161 data from patients
                    critically ill ICU  critically ill    with
                    patients. Blood was patients with     early/pre-sepsis
                    collected at ICU    sepsis. Samples   or sepsis,
                    admission and       were collected    collected at four
                    during the ICU      within 24 hours   emergency
                    stay. Genome-wide   of ICU admission. departments and
                    expression was      Affymetrix Human  one ICU. Clinical
                    measured using      Gene 2.1 ST       information
                    Affymetrix HG-U219  microarrays were  includes disease
                    microarrays.        used. Clinical    severity, organ
                    Clinical            information       dysfunction,
                    information         includes age,     mortality, and
                    includes infection, sex, septic       sepsis-related
                    pneumonia,          shock, neutrophil endotypes.
                    thrombocytopenia,   count, and 30-day 
                    and patient         survival.         
                    characteristics.                      

  **Outcome         Death within 28     Death within 30   In-hospital death
  definition**      days                days              

  **Rows in package 802 / 479 (114      161 / 161 (60     392 / 345 (52
  / patients in     deaths)             deaths)           deaths)
  analysis**                                              
  --------------------------------------------------------------------------

## Initial dataset and filtering

**Initial dataset:** 802 records in GSE65682.

**Data filtering:**

-   802 records after joining clinical and gene-expression data by GEO
    sample identifier (GSM).
-   42 healthy controls excluded.
-   281 ICU patients without a recorded 28-day outcome excluded.
-   479 ICU patients with an available 28-day outcome retained for
    analysis.

**Final analysis cohort:** 479 patients, including 114 deaths and 365
survivors.

## Quality assessment

The dataset contains 380 Gold, 88 Silver, and 11 Bronze records. Gold
and Silver records are retained in the primary analysis; Bronze records
are excluded. Gold-only and all-record analyses are planned as
sensitivity checks.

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
