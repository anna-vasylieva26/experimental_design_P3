# experimental_design_P3
This repository has materials and workflow related to the project 3, experimental design course. 
# BI27 Project 3: Does a blood gene-expression profile add to routine variables in predicting death from sepsis?

## Question

We want to find out whether measuring which genes are active in the blood of
sepsis patients (gene expression) helps predict who will die, better than
using only simple clinical information such as age, sex and diabetes. We
compare a clinical-only model with a clinical + gene expression model on the
same patients. This is a prediction study on observational data, so we can
say how well death can be predicted, but not what causes it.

## Data

We use public data from the NCBI GEO archive that was prepared for us by the
course instructor as a data package (frozen on 21 November 2026). The main
cohort is GSE65682 (whole-blood microarray, 802 samples in the series, 479
ICU patients with a 28-day outcome, 114 deaths). Two further cohorts,
GSE272769 (161 patients, 30-day death) and GSE185263 (345 patients,
in-hospital death), are available as a second look. The files are in the
`data/` folder; the source, date and size of each file are listed in
`data/README.txt` and `data/MANIFEST_md5.txt`. Original sources: GSE65682 (PubMed 28864056), GSE272769 (PubMed 41738283), GSE185263 (PubMed 35027333).

## Team

| Name | GitHub username | Main responsibility |
|---|---|---|
| Anna Vasylieva | @anna-vasylieva26 | Canvas fields 1, 4, 7 (question, comparison structure, replication & precision); data first look and checkpoint table; pitch |
| Tetiana Symonenko | @tetianasymonenko | Canvas fields 2, 5, 8 (hypothesis & outcome, confounders, platform); design reading v0 (canvas/ED_reading_v0.md); AI declaration |
| Rostyslav Sydorenko | @sol0rid | Canvas fields 3, 6, 9, 10 (units, controls & split, reproducibility, claims & limits); repository and README; report assembly |

## Repository structure

| Folder / file | What is inside | Step |
|---|---|---|
| canvas/ | design reading v0 and experimental design canvas (ED_reading_V1.md) | 1, 9-11 |
| data/ | frozen data package, MANIFEST_md5.txt, checkpoint_table.md | 2 |
| docs/data_inventory.md | every file described, DO NOT USE columns | 3 |
| results/funnel.csv | join and filters, patients lost at each step | 4 |
| docs/quality_rule.md | Gold / Silver / Bronze rule, fixed 2026-12-04 | 5 |
| results/confounding_tables.md | what travels together (date, authors' group, site) | 6 |
| docs/data_generation.md | how the data were made, how we would make them | 7 |
| docs/pipeline_table.md | pipeline from raw files to analysis table | 8 |
| docs/analysis_plan.md | models, split, negative controls, events per variable, CI (not run) | 9 |
| results/empty_tables.md | empty results tables, list of figures, sensitivity check | 10 |
| docs/data_dictionary.md | every column of the analysis table: meaning, unit, missing code, source | 9 |
| docs/decision_log.md | every decision with a date | all |
| report/report.md, report/report.docx | the 5-page report (claim and limits: section 8) | 11, 12 |

## How to rerun

Everything was counted in a spreadsheet (Excel or Google Sheets), no code.

1. Download the repository from GitHub (Code > Download ZIP).
2. Check the data: on Windows run `certutil -hashfile data/<file> MD5` for each file and compare with data/MANIFEST_md5.txt. The md5 values are for files with LF line endings as stored on GitHub; if git on your computer changed them to CRLF the values will differ.
3. Open data/GSE65682_clinical_802.csv: 802 rows, 22 columns.
4. Join with data/GSE65682_expression_top1500_genes.csv on GSM (for example with XLOOKUP): 802 matched, 0 lost.
5. Filter group = ICU: 760 rows. Then keep rows where death_28d is not blank: 479 rows, the same as in_analysis_set = 1.
6. Sum of death_28d: 114 deaths, 365 survivors. Blank diabetes: 89.
7. Count sample_QC_tier: Gold 380, Silver 88, Bronze 11 (rule in docs/quality_rule.md). Without Bronze: 468 patients, 109 deaths.
8. Compare with data/checkpoint_table.md and results/funnel.csv.

The models were not run in this project, only planned (docs/analysis_plan.md), so there are no model results to rerun.

## Claim and limits

Our claim applies to the MARS cohort GSE65682 only: 479 ICU patients with a 28-day outcome, 114 deaths (primary analysis 468 patients, 109 deaths). We will say whether adding blood gene expression at ICU admission to age, sex and diabetes gives a clear gain in predicting 28-day death. "Clear gain" means the lower end of the 95% CI of the AUROC difference is above 0. "No clear gain" is an acceptable result.

It is prediction, not cause, and it does not show that the model works in other hospitals. Main limits: weak clinical baseline, data already batch-corrected by the authors, processing date tied to enrolment, no patient ID, no data on steroids or blood cell counts. Full text in report section 8.

## AI declaration

In this project we used Claude AI agent to assist in scope structuring and organizing step-by-step implementation, clarifying on the reference study and experimental design concepts and building documents templates. 
Data audit and tables counts check were done manually. Facts about the reference studies were checked against the published papers. We reviewed and edited all drafted text before using it 
It couldn't open all GEO pages, so data properties, like platform, etc. were derived manually.

## Hand-in

Tag: `report-v1` (work guide, section 7).
