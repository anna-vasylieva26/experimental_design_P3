Table 1. Processing date by 28-day outcome (GSE65682, 479 analysis patients)
Source: GSE65682_batch_by_outcome.csv

| Processing date | Analysis patients | Survived | Died | Proportion died |
|:----------------|------------------:|---------:|-----:|----------------:|
| 22 Jan | 34 | 29 | 5 | 0.147 |
| 6 Feb | 40 | 30 | 10 | 0.250 |
| 13 Feb | 37 | 26 | 11 | 0.297 |
| 5 Mar | 40 | 31 | 9 | 0.225 |
| 7 Mar | 42 | 32 | 10 | 0.238 |
| 12 Mar | 38 | 30 | 8 | 0.211 |
| 13 Mar | 42 | 30 | 12 | 0.286 |
| 14 Mar | 31 | 23 | 8 | 0.258 |
| 19 Mar | 31 | 25 | 6 | 0.194 |
| 20 Mar | 32 | 19 | 13 | 0.406 |
| 21 Mar | 45 | 33 | 12 | 0.267 |
| 26 Mar | 11 | 9 | 2 | 0.182 |
| 27 Mar | 17 | 16 | 1 | 0.059 |
| 3 Apr | 39 | 32 | 7 | 0.179 |
| **Total (14 dates)** | **479** | **365** | **114** | **0.238** |

Chi-square on date * outcome: 12.56, 13 df, p = 0.48.

What travels together? Processing date and outcome: the deaths proportion ranges from 1 of 17 (March 27th, 0.059) to 13 out of 32 (March 20th, 0.406). The test finds no clear evidence of a date effect, but with only 114 deaths this is not the same as "no effect".

Table 2. Processing date by the authors' group (GSE65682, 479 analysis patients)

Source: GSE65682_clinical_802.csv column DO_NOT_USE_endotype_cohort.
| Processing date | Discovery | Validation | Total |
|:----------------|----------:|-----------:|------:|
| 22 Jan | 6 | 28 | 34 |
| 6 Feb | 24 | 16 | 40 |
| 13 Feb | 19 | 18 | 37 |
| 5 Mar | 17 | 23 | 40 |
| 7 Mar | 18 | 24 | 42 |
| 12 Mar | 16 | 22 | 38 |
| 13 Mar | 14 | 28 | 42 |
| 14 Mar | 14 | 17 | 31 |
| 19 Mar | 17 | 14 | 31 |
| 20 Mar | 20 | 12 | 32 |
| 21 Mar | 45 | 0 | 45 |
| 26 Mar | 8 | 3 | 11 |
| 27 Mar | 8 | 9 | 17 |
| 3 Apr | 37 | 2 | 39 |
| **Total** | **263** | **216** | **479** |

The three dates named in the guide match: 21 March (45 and 0), 3 April (37 and 2), 22 January (6 and 28).

What travels together? Processing date and author validation/discovery splits. March 21st is entirely discovery and April 3rd almost entirely discovery. January 22nd is mostly validation. The authors' groups sit on different dates, and since the groups come from enrolment, date is probably tied to enrolment period as well.

Table 2b. Processing date by group, all 802 samples (where the 42 healthy controls sit)
| Processing date | ICU | Healthy | Total |
|:----------------|----:|--------:|------:|
| 22 Jan | 51 | 0 | 51 |
| 6 Feb | 60 | 0 | 60 |
| 13 Feb | 54 | 0 | 54 |
| 5 Mar | 69 | 0 | 69 |
| 7 Mar | 64 | 0 | 64 |
| 12 Mar | 57 | 0 | 57 |
| 13 Mar | 57 | 2 | 59 |
| 14 Mar | 51 | 7 | 58 |
| 19 Mar | 52 | 11 | 63 |
| 20 Mar | 53 | 9 | 62 |
| 21 Mar | 65 | 0 | 65 |
| 26 Mar | 23 | 7 | 30 |
| 27 Mar | 42 | 4 | 46 |
| 3 Apr | 62 | 2 | 64 |
| **Total** | **760** | **42** | **802** |

What travels together? Healthy controls appear on 7 of the 8 dates from March 13th to April 3rd; March 21st has none. None were processed in the first six dates. This is why the controls are removed from the prognostic analysis, and a model that sees "late date" could separate healthy from ICU without any biology.

Table 3. Site by outcome (GSE185263, 345 analysis patients, in-hospital death)
Source: GSE185263_site_by_outcome.csv

| Location | Site | Analysis patients | Survived | Died | Proportion died |
|:---------|:-----|------------------:|---------:|-----:|----------------:|
| Australia | Emergency Room | 84 | 75 | 9 | 0.107 |
| Colombia | Emergency Room | 66 | 59 | 7 | 0.106 |
| Netherlands | Emergency Room | 104 | 88 | 16 | 0.154 |
| Vancouver | Emergency Room | 11 | 11 | 0 | 0.000 |
| Toronto | ICU | 80 | 60 | 20 | 0.250 |
| Emergency-room sites together | | 265 | 233 | 32 | 0.121 |
| **Total** | | **345** | **293** | **52** | **0.151** |

Of the 392 samples, 47 are not analysis patients: 44 healthy/pre-surgical controls plus 1 from Colombia and 2 from Toronto excluded for other reasons.

What travels together? Toronto is the only ICU site and it also has the highest death rate, so site, care level and country can't be told apart. Vancouver has only 11 patients and no deaths, so it cannot contribute a usable AUROC if held out as its own fold.

## Confounders the data do not hold: 
1. Steroids before the blood draw: not specified. 
2. Neutrophil fraction / cell mix: not specified. 
3. Also not specified in the package: hospital of enrolment in GSE65682.
4. Severity score at baseline: not specified (the only SOFA column in GSE185263 is measured 24 hours after admission and flagged DO NOT USE).

What my stay together in a split: 
1. Processing date (GSE65682): hold whole dates in one fold.
2. Collection site (GSE185263): hold whole sites in one fold.
3. Patients with more than one sample: only the admission sample of each patient is used. Caveat: the package has no patient ID (sample_code is unique, 802 distinct values), so repeats cannot be checked from the files.

Sex gene:
In GSE65682_selected_genes_top1500.csv, XIST is rank 1 by variance (13.58). Y-linked genes are also high: RPS4Y1 (rank 4), EIF1AY (15), DDX3Y (39), KDM5D (728), UTY (839). This is sex, a covariate that is already in the clinical model, not biology of death.