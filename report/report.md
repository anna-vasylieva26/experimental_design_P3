---
title: "Does blood gene expression add to age, sex and diabetes in predicting 28-day death in sepsis?"
subtitle: "BI27 Experimental Design and Data Reproducibility · Project 3 · Team 3: Anna Vasylieva (@anna-vasylieva26), Tetiana Symonenko (@tetianasymonenko), Rostyslav Sydorenko (@sol0rid) · https://github.com/anna-vasylieva26/experimental_design_P3, tag report-v1 · December 2026"
---

# 1. Summary

We ask whether whole-blood gene expression at ICU admission adds to age, sex and diabetes in predicting death within 28 days. This is a predictive, observational design: three models (clinical, expression, both) compared on the same patients against a baseline. The data are public GEO microarray data of the MARS cohort (GSE65682), with GSE272769 and GSE185263 as external checks. The audit reproduced every checkpoint number: 802 samples, 479 ICU patients with a 28-day outcome and 114 deaths, 0 lost at the join; after a quality rule fixed in advance the primary set is 468 patients and 109 deaths. The arrays were processed on 14 dates that are tied to enrolment period, so the plan keeps whole dates in one fold, chooses at most 10 genes inside the training part, and reports the paired AUROC difference with a bootstrap interval. The main limit: one cohort, a weak clinical baseline and expression that was already batch-corrected by the authors.

# 2. Question and reference study

**Question.** Does blood gene expression at ICU admission add to age, sex and diabetes in predicting death within 28 days? The objective is predictive: we want to know how well death can be ranked for new patients, not why they die.

**Scicluna et al. 2017** (the study behind GSE65682) included consecutive sepsis patients of two Dutch ICUs in 2011-2012 (discovery 306, first validation 216) and 265 UK patients with pneumonia (second validation). Admission blood was profiled on genome-wide microarrays, and unsupervised clustering found four endotypes (Mars1-4). A 140-gene signature reproduced the endotypes in both validation cohorts, and only Mars1 was consistently tied to higher 28-day mortality. Their question was endotypes, not mortality prediction, and they checked it in cohorts not used for discovery.

**Sweeney et al. 2018** built 30-day mortality models from 12 public discovery cohorts. Three groups built models independently on the same training data, so the result did not depend on one analyst, and the models were validated in separate community-acquired and hospital-acquired infection cohorts. Adding the expression models to clinical severity scores improved prediction. GSE65682 was not among their cohorts.

**What we take and change.** From Scicluna we take the cohort, the admission sample and the 28-day outcome; their endotype labels are in our package only as DO_NOT_USE columns, because they were made from the expression data. From Sweeney we take the question "does expression add to clinical variables" and testing on other cohorts. We change two things: one cohort for development with a split by processing date, and a rule for "no clear gain" fixed before any result.

# 3. Study design

**Units.** The observational unit is one patient's blood sample at ICU admission (one GSM). The unit of inference is adult ICU patients with sepsis like those in MARS. Nothing was assigned to anyone, so there is no experimental unit. n = 479 patients with a 28-day outcome and 114 deaths (primary set 468 and 109); the deaths set the precision, not the 802 rows.

**Comparison and design type.** Three models on the same patients: clinical only, expression only, both, against the overall death rate. The design is observational with found blocks: processing date in GSE65682 and collection site in GSE185263.

**Confounding.** Processing date travels with enrolment period. Table 1 (from results/confounding_tables.md) shows that 21 March holds only discovery patients (45 and 0) and 3 April almost only (37 and 2); the authors' groups come from enrolment. Death proportion goes from 1/17 to 13/32 across dates (chi-square p = 0.48, so no clear date effect on outcome, but date and period cannot be separated). This threatens the main comparison: if genes still carry the date or period, a gain of the expression model could be a batch signal. The 42 healthy controls were processed only on dates from 13 March. In GSE185263 the only ICU site (Toronto) has 20/80 deaths against 32/265 in emergency rooms, so site and level of care travel together. Age can also confound the expression signal; steroids, blood cell counts, baseline severity and hospital, which could too, are not recorded.

| Processing date | Patients | Died | Discovery / validation |
|-------------------------|---------------|---------------|-------------------------|
| 22 Jan | 34 | 5 | 6 / 28 |
| 20 Mar | 32 | 13 | 20 / 12 |
| 21 Mar | 45 | 12 | 45 / 0 |
| 27 Mar | 17 | 1 | 8 / 9 |
| 3 Apr | 39 | 7 | 37 / 2 |
| All 14 dates | 479 | 114 | 263 / 216 |

: Table 1. Selected processing dates by outcome and by the authors' group (GSE65682, 479 patients).

**Clustering.** A whole processing date stays in one fold; in GSE185263 a site is reported as a unit. Only the admission sample is used, because a predictor must be known at time zero and a later sample would carry information from after admission; the package has no patient ID, so repeats cannot be ruled out.

**The missing experiment.** A new cohort of ICU sepsis patients from several hospitals: blood within 24 h of admission, RNA-seq, samples assigned to plates and runs at random with a recorded seed, stratified by hospital and month, the same reference RNA on every plate; SOFA, steroids and cell counts recorded at admission. The GSE65682 model is frozen and tested once on it.

# 4. Data generation

| Question | Microarray: GSE65682, GSE272769 | RNA-seq: GSE185263 | Clinical record (all) |
|------------|----------------------------------------|--------------------------------|----------------|
| Material | whole blood in PAXgene tubes at ICU admission (GSE65682); within 24 h of ICU admission (GSE272769) | whole blood; time of draw not stated | patient record at admission; outcome after |
| Technology | Affymetrix HG-U219, GPL13667; HuGene 2.1 ST, GPL17692 | Illumina HiSeq 2500, GPL16791; read length and pairing not stated in our notes | - |
| Depth | 24,646 probes after the authors' filter (of 49,386); 53,617 probes | 1.1 to 35.6 million counted reads, median 7.9 M, 4 samples < 2 M | - |
| Outcome | death within 28 days; 30 days | in-hospital death, window not stated | time zero = ICU admission |
| Files | CEL per sample (GEO), series matrix; package: 802 × 1,500 and 161 × 1,500 tables (8.3 and 1.7 MB) | FASTQ (SRA), counts; package: raw counts and log2CPM 392 × 1,500 (2.1 and 4.1 MB) | clinical CSVs, 7 to 84 kB |

: Table 2. How each data layer was made. "Not stated" means the record is silent.

**What each technology cannot do.** A microarray measures only transcripts with a probe on the chip, saturates at high signal and is noisy near background; it misses unannotated transcripts and splice variants, and 751 probes read more than one gene. RNA-seq sees anything sequenced, but raw counts cannot be compared across samples (library size varies 30-fold here), and in whole blood globin reads can fill the library; whether globin was removed is not stated. For our question both are adequate, because the question is ranking of known genes, but the platforms cannot be mixed in one model.

**New data.** We would use RNA-seq for every sample: PAXgene blood, globin and rRNA depletion, 25 million paired-end reads (resequence below 10 M), ERCC spike-ins, and random assignment to plates with the date, plate, kit lot and run recorded.

# 5. Processing pipeline

![Figure 1. Pipeline from raw files to the analysis table. All steps up to the analysis table were done by the authors before deposit.](../docs/pipeline_omage_step8.jpg)

| Step | Tool and version | Input → output | What we look at | Pass rule (fixed in advance) |
|---------------|-------------------------|---------------|-------------------|--------------------------|
| Array QC | arrayQualityMetrics; authors: affy 1.36.1 | CEL → QC report | intensity distributions, correlation to median | qc_corr_to_median < 0.90 = Bronze |
| RMA normalisation | oligo or affy rma(); authors: affy 1.36.1 | CEL → log2 matrix | boxplots, MA plots | md5 must match MANIFEST; re-run only compared |
| Probe to gene | annotation package; authors: genefilter | probes → genes | probes with several genes | 1,500 probe IDs all in probe table; multi-gene probes flagged |
| Batch check | sva / ComBat; authors: sva 3.4.0 | matrix → PCA by date | samples grouping by date | no sample dropped for date; whole date in one fold |
| Read QC, trimming | FastQC, MultiQC, fastp; authors: FastQC 0.11.7 | FASTQ → reports | base quality, adapters | FastQC fail flag; < 85% bases kept flagged |
| Alignment, counts | nf-core/rnaseq: STAR or Salmon; authors: STAR 2.6.0a, GRCh38.92 | FASTQ → counts | unique mapping rate, globin share | < 75% uniquely mapped flagged |
| Normalisation, PCA | edgeR log2CPM, PCA | counts → log2CPM | library size, PC1/PC2 | < 2 M reads = Bronze; > 3 SD on PC1/2 flagged |
| Analysis table | R or Python join on GSM | clinical + genes → table | NA values, GSM order | stop if any key unmatched |

: Table 3. Condensed pipeline table; the full one with reasons is docs/pipeline_table.md.

RNA-seq would run in nf-core/rnaseq, which fixes tool versions and writes a version report; the microarray part would be one R script with sessionInfo() saved next to the output. The quality tier is decided at the analysis-table step: the technical flag from array QC or library size is combined with clinical completeness. Patients are lost at the filters (healthy, no outcome) and when Bronze leaves the primary set.

# 6. Data sources, quality and FAIR

| Source | Identifier and version | Date | Licence | Level |
|----------|----------------------|------------------------|--------------------------|------------------|
| GEO (NCBI) | GSE65682, GPL13667; 802 samples | package frozen 21 Nov 2026, md5 in data/MANIFEST_md5.txt | NCBI places no restrictions; submitters may claim rights; cite GSE and paper | processed (RMA, ComBat) and derived (1,500 genes) |
| GEO (NCBI) | GSE272769, GPL17692; 161 samples | same | same | processed and derived |
| GEO (NCBI) | GSE185263, GPL16791; 392 samples | same | same | derived (counts, log2CPM, 1,500 genes) |

: Table 4. Sources. File-level details: docs/data_inventory.md.

**Quality rule** (fixed 2026-12-04, docs/quality_rule.md): Bronze if outcome, age or sex is missing or qc_corr_to_median < 0.90; Silver if only diabetes is missing; otherwise Gold. Result among the 479: Gold 380 (85 deaths), Silver 88 (24), Bronze 11 (5). Primary set Gold + Silver, diabetes "not recorded" as its own level.

| Step | Type | Rows before → after | Lost | Deaths left | Who was lost |
|--------------------------------------|---------|-----------------|------|----------|--------------------|
| 1 Join clinical + expression on GSM | JOIN | 802 → 802 | 0 | 114 | nobody |
| 2 Remove healthy controls | FILTER | 802 → 760 | 42 | 114 | no sepsis outcome |
| 3 Remove ICU without 28-day outcome | FILTER | 760 → 479 | 281 | 114 | outcome not in GEO |
| 4 Check in_analysis_set = 1 | CHECK | 479 → 479 | 0 | 114 | same patients |
| 5 Bronze out of primary set | FILTER | 479 → 468 | 11 | 109 | low array quality |

: Table 5. Funnel (results/funnel.csv).

**Data audit.** All checkpoint numbers matched (data/checkpoint_table.md): 802 rows and 22 columns, 42 healthy, 281 without outcome, 479 with outcome, 114 deaths, 89 missing diabetes, 1,501 expression columns, 24,646 probes (24,553 with a symbol), 14 dates, Gold/Silver/Bronze 380/88/11; GSE272769 161 and 60; GSE185263 392, 345 and 52. Columns that must not be used: the two DO_NOT_USE columns (made from expression) and SOFA_24h_after_admission_NOT_BASELINE (24 h after admission).

**FAIR (GSE65682).** F: a persistent GEO accession, searchable at NCBI, with a summary and design. A: downloadable over HTTPS without login. I: documented series-matrix and CEL formats and a GPL platform record, but clinical fields are free text. R: processing text and PubMed link give provenance, but no explicit licence and no patient ID or hospital, which weakens reuse. These are patient data: no direct identifiers, but age, sex, diagnosis and dates together could narrow down a person, so we do not link them to other sources, try to re-identify anyone, or upload them anywhere new.

# 7. Analysis plan

**Analysis table.** One row per patient (468 in the primary set), outcome death_28d (1 = died within 28 days of ICU admission, 0 = survived), predictors age, sex, diabetes and 1,494 candidate genes (the 1,500 minus 6 sex-chromosome genes); full dictionary in docs/data_dictionary.md. Not used as predictors: DO_NOT_USE columns, SOFA, group, days_to_event_28d (part of the outcome), batch and quality columns, IDs, and the mostly blank pneumonia, thrombocytopenia and infection columns.

**Baseline and models.** Baseline: the overall death rate for everyone (AUROC 0.5). Then logistic regression with age, sex, diabetes; ridge logistic regression with 10 genes; and ridge with both.

**Validation.** Cross-validation grouped by processing date: 14 dates in 7 folds of 2, 10 repeats (seeds 2026-2035). The test fold is put aside first; gene ranking (t-test), choosing the top 10, scaling and the penalty (inner CV, also by date) happen only in the training part. Negative controls: shuffled outcome and random numbers as genes must give AUROC 0.5 (stop if > 0.60); a run with genes chosen before the split is kept only as a contrast. The final models are then applied without refitting to GSE272769 and GSE185263, using age, sex and the 568 and 599 shared genes, with each cohort reported on its own, including calibration.

**Measure and events.** AUROC of out-of-fold predictions; 95% interval by paired bootstrap (2,000 resamples) of AUROC(both) - AUROC(clinical). With 109 deaths, 3 clinical predictors give 36 deaths per predictor, but 1,494 candidate genes give 0.07, so genes can enter only through selection inside the fold and shrinkage; 13 kept predictors give 8.4. With 114 deaths an AUROC of 0.75 has an interval of 0.69-0.81 (Hanley-McNeil table in the guide), so a gain is only called clear when the interval of the paired difference excludes 0.

| Model | AUROC (95% CI) | Difference vs clinical (95% CI) | Interval includes 0? |
|----------------------------------|--------------------|------------------------------|----------------|
| Baseline (death rate) | 0.50 | - | - |
| Clinical (age, sex, diabetes) | | - | - |
| Expression (10 genes) | | | |
| Clinical + expression | | | |

: Table 6. Empty primary results table (468 patients, 109 deaths). All six tables and the figure list are in results/empty_tables.md: negative controls, events per variable, external check (with platform and outcome per cohort) and the sensitivity check. Figure F1 is a PCA of the genes coloured by processing date.

**Sensitivity check.** The same difference in the Gold-only set (380 patients, 85 deaths), to see whether the 88 patients without a diabetes record change the result.

# 8. Claim and limits

"This study could support that, in adult ICU sepsis patients of the MARS cohort (GSE65682: 479 patients, 114 deaths within 28 days; primary set 468 and 109), a model with admission blood expression added to age, sex and diabetes ranks deaths above survivors [better / not clearly better] than the clinical model alone, but could not establish that these genes cause death, that the model works in other hospitals, outcome windows or platforms, or that it is ready for clinical use."

**No clear gain** (decided now): the 95% interval of AUROC(both) - AUROC(clinical) includes 0. This is a valid result and we will not change genes, model, set or split after seeing it.

**Alternative explanations the design cannot rule out:** processing date and enrolment period travel together, and the authors' ComBat correction cannot be checked; the cell mix (neutrophil share rises in sicker patients) is not measured; steroids before the draw are not specified; there is no baseline severity score, so genes may only measure how sick the patient is and our weak baseline makes any marker look useful; the two MARS hospitals are not identified; the 1,500 genes were chosen by variance on all patients before our split. It is not a mechanism because nothing was assigned, and not clinical readiness because there is one cohort, internal validation only and no calibrated bedside test.

# 9. Reproducibility and AI

**Repository.** Layout data/, canvas/ (v0 unchanged, then v1), docs/, results/, report/; the README says what is where. To rebuild: the frozen package and its md5 list, the steps in the README (How to rerun) that recount the checkpoint table, funnel and tiers by hand, the data dictionary, the dated decision log, the seeds (2026 for shuffling, folds and bootstrap; 2026-2035 for repeats) and the parameters above. Analysis tool versions are OPEN: they are recorded with sessionInfo() when the plan is run.

**Review.** OPEN: what the reviewing team asks in the final session and what we change.

**AI declaration.**

In this project we used Claude AI agent to assist in scope structuring and organizing step-by-step implementation, clarifying on the reference study and experimental design concepts and building documents templates. 
Data audit and tables counts check were done manually. Facts about the reference studies were checked against the published papers. We reviewed and edited all drafted text before using it 
It couldn't open all GEO pages, so data properties, like platform, etc. were derived manually.

# References

Scicluna BP et al. (2017) Classification of patients with sepsis according to blood genomic endotype: a prospective cohort study. Lancet Respir Med 5:816-826. GEO GSE65682.

Sweeney TE et al. (2018) A community approach to mortality prediction in sepsis via gene expression analysis. Nat Commun 9:694. doi:10.1038/s41467-018-03078-2.

GEO GSE272769 (PubMed 41738283); GEO GSE185263 (PubMed 35027333); GEO data disclaimer, https://www.ncbi.nlm.nih.gov/geo/info/disclaimer.html.

Tools: affy, oligo, arrayQualityMetrics, sva (Bioconductor); FastQC; MultiQC (Ewels et al. 2016); fastp (Chen et al. 2018); STAR (Dobin et al. 2013); Salmon (Patro et al. 2017); nf-core/rnaseq (Ewels et al. 2020); edgeR (Robinson et al. 2010); glmnet and pROC (CRAN).

Concepts: Wilkinson MD et al. (2016) The FAIR Guiding Principles, Sci Data 3:160018; Riley RD et al. (2020) Calculating the sample size required for developing a clinical prediction model, BMJ m441; Broman KW, Woo KH (2018) Data organization in spreadsheets, Am Stat; Altman N, Krzywinski M (2015) Association, correlation and causation, Nat Methods.
