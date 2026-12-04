# Data inventory (Step 3)

Every file of the frozen data package, one row per file. **Version:** frozen 21 Nov 2026. **Licence:** Public GEO data (cite the GSE number and its paper).

**Level:** primary = raw instrument output; processed = after the authors' normalisation; derived = made from other columns or files.

**Flag:** OK / CAUTION / DO NOT USE. Report §6 (sources table); canvas fields 9 and 8.

## Cohort 1 · GSE185263

| File | One row is… | Rows | Columns | Platform | Level | Flag | Reason / note |
|---|---|---|---|---|---|---|---|
| GSE185263_clinical_392.csv | blood sample from a patient of ICU/Emergency room/healthy or pre-surgical at admission | 392 | 14 | GPL16791 Illumina HiSeq 2500 (Homo sapiens) | processed | OK with one column in question | Caution needed for column SOFA_24h_after_admission_NOT_BASELINE |
| GSE185263_log2cpm_top1500_genes.csv | blood sample by GSM id | 392 | 1501 | GPL16791 Illumina HiSeq 2500 (Homo sapiens) | derived | CAUTION | no verification for calculation correctness available |
| GSE185263_raw_counts_top1500_genes.csv | blood sample by GSM id | 392 | 1501 | GPL16791 Illumina HiSeq 2500 (Homo sapiens) | derived | OK |  |
| GSE185263_selected_genes_top1500.csv | gene (Ensembl IDs) ranked by variance in analysis patients | 1500 | 5 | GPL16791 Illumina HiSeq 2500 (Homo sapiens) | derived | CAUTION | no verification for calculation correctness available |
| GSE185263_site_by_outcome.csv | collection site (ICU/Emergency room/healthy or pre-surgical) by collection location (city name) | 8 | 8 | GPL16791 Illumina HiSeq 2500 (Homo sapiens) | derived | OK |  |

## Cohort 2 · GSE272769

| File | One row is… | Rows | Columns | Platform | Level | Flag | Reason / note |
|---|---|---|---|---|---|---|---|
| GSE272769_clinical_161.csv | blood sample from one critically ill sepsis patient at admission to ICU | 161 | 8 | GPL17692 [HuGene-2_1-st] Affymetrix Human Gene 2.1 ST Array [transcript (gene) version] | processed | OK |  |
| GSE272769_expression_top1500_genes.csv | blood sample by GSM id | 161 | 1501 | GPL17692 [HuGene-2_1-st] Affymetrix Human Gene 2.1 ST Array [transcript (gene) version] | derived | CAUTION | no verification for calculation correctness available |
| GSE272769_probe_to_gene_all_probes_in_matrix.csv | probe id matched to a respective target gene/genes | 53617 | 6 | GPL17692 [HuGene-2_1-st] Affymetrix Human Gene 2.1 ST Array [transcript (gene) version] | derived | OK |  |
| GSE272769_selected_genes_top1500.csv | gene (symbol) ranked by variance in analysis patients | 1500 | 4 | GPL17692 [HuGene-2_1-st] Affymetrix Human Gene 2.1 ST Array [transcript (gene) version] | derived | CAUTION | no verification for calculation correctness available |

## Cohort 3 · GSE65682

| File | One row is… | Rows | Columns | Platform | Level | Flag | Reason / note |
|---|---|---|---|---|---|---|---|
| GSE65682_batch_by_outcome.csv | batch date | 14 | 8 | GPL13667 [HG-U219] Affymetrix Human Genome U219 Array | derived | OK |  |
| GSE65682_clinical_802.csv | blood sample of ICU patient at admission | 802 | 22 | GPL13667 [HG-U219] Affymetrix Human Genome U219 Array | processed | OK with 2 columns DO NOT USE |  |
| GSE65682_expression_top1500_genes.csv | blood sample by GSM id | 802 | 1501 | GPL13667 [HG-U219] Affymetrix Human Genome U219 Array | derived | CAUTION | no verification for calculation correctness available |
| GSE65682_probe_to_gene_all_probes_in_matrix.csv | probe id matched to a respective target gene/genes | 24646 | 7 | GPL13667 [HG-U219] Affymetrix Human Genome U219 Array | derived | OK |  |
| GSE65682_selected_genes_top1500.csv | gene (symbol) ranked by variance in analysis patients | 1500 | 4 | GPL13667 [HG-U219] Affymetrix Human Genome U219 Array | derived | CAUTION | no verification for calculation correctness available |

## Columns that must not be used

| Column | In file | What it is | Level | Flag | Why it must not enter the model |
|---|---|---|---|---|---|
| DO_NOT_USE_endotype_cohort | GSE65682_clinical_802.csv | a class the authors made by clustering the expression data in their study | derived | DO NOT USE | it is not a clinical predictor but a result of expression data processing - adding to either model makes no sense |
| DO_NOT_USE_endotype_class | GSE65682_clinical_802.csv | a class the authors made by clustering the expression data in their study | derived | DO NOT USE | it is not a clinical predictor but a result of expression data processing - adding to either model makes no sense |
| SOFA_24h_after_admission_NOT_BASELINE | GSE185263_clinical_392.csv | Sequential Organ Failure Assessment score calculated 24 hours after admission | processed | DO NOT USE | cannot be used as predictor of death at admission |

## Public, identifying, not allowed

- **Public GEO data:** All items are public and accessible by GSE
- **Could identify a person:** No direct identifiers (names, dates of birth, medical record numbers, addresses) are present. The data are de-identified and publicly available through GEO
- **What we are not allowed to do:** Attempting to re-identify participants, claiming the data as our own, or redistributing modified data without attribution

## Why 1,500 genes in the package but 24,646 probes in the probe table

The probe table (24,646 rows) is an annotation file that lists every probe on the microarray and the gene it maps to, with no patient data, while the top1,500-gene expression table is the file that holds the sample values (one row per GSM sample, one column per gene) - 1500 genes were selected by variability among all patients, so only table has expression of a subset of most varied genes in all ~25 k  analyzed genes
