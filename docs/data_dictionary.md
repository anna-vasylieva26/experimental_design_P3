# Data dictionary of the analysis table

The analysis table: GSE65682_clinical_802.csv joined with GSE65682_expression_top1500_genes.csv on GSM, then filtered to in_analysis_set = 1 (479 rows) and to Gold + Silver for the primary analysis (468 rows). See results/funnel.csv. One row = one patient's ICU admission blood sample.

| Column | Meaning | Type | Unit or allowed values | Missing written as | Source | Role in analysis |
|---|---|---|---|---|---|---|
| GSM | GEO sample accession | identifier | GSM + 7 digits, unique | never missing | both files | join key, not a predictor |
| death_28d | Died within 28 days of ICU admission | category | 1 = died, 0 = survived | blank = no 28-day outcome (281 ICU + 42 healthy, all removed) | clinical file | outcome |
| age | Age at ICU admission | number (whole) | years, 17 to 89 in the 479 | blank (0 of 479) | clinical file | predictor |
| sex | Sex as recorded | category | male, female | blank (0 of 479) | clinical file | predictor |
| diabetes | Diabetes recorded at admission | category | DM, No_DM; blank becomes "not recorded" | blank (89 of 479; 88 in the primary 468) | clinical file | predictor, "not recorded" is its own level |
| batch_date | Processing date of the array | date | YYYY-MM-DD, 14 dates from 2013-01-22 to 2013-04-03 | never missing | inferred from the GEO sample title by the package builder | only to build the folds |
| sample_QC_tier | Quality tier | category | Gold, Silver, Bronze | never missing in the 479 | rule in docs/quality_rule.md (fixed 2026-12-04), recomputed by us, 0 differences | only to choose the set |
| qc_corr_to_median | Correlation of the array to the median array | number (decimal) | 0 to 1; < 0.90 = Bronze | never missing | clinical file | only for the tier |
| XIST ... (1,500 gene columns) | Expression of one gene, highest-variance probe per gene symbol | number (decimal) | log2 intensity after RMA and ComBat by the authors | never missing | expression file; probe in GSE65682_selected_genes_top1500.csv | candidate predictors (6 sex chromosome genes removed, 1,494 left) |

Columns of the clinical file that are not in the analysis table, and why: docs/analysis_plan.md section 2.

Notes:
- 62 of the 1,500 gene columns come from probes that read more than one gene (751 such probes in the platform). The column name is only the first gene symbol. Kept but flagged.
- Values in the gene columns were normalised and batch-corrected by the authors before deposit and can't be undone (docs/pipeline_table.md).
