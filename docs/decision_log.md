# Decision log

Every choice that could change a result, with the date, decided before results exist. Report §6, §7; canvas field 9.

| Date | Step | Decision | Alternatives considered | Reason | Who |
|---|---|---|---|---|---|
| 2026-12-03 | 3 | Excluded columns: <br>DO_NOT_USE_endotype_cohort<br>DO_NOT_USE_endotype_class | Include in analysis as predictors | Can't be used as predictors for designed model -  these are categories derived from expression analysis and partially answer the question on outcome (authors' designed sepsis patients cohorts) | Tetiana |
| 2026-12-04 | 5 | Quality rule and tiers chosen:<br>Bronze: outcome, age or sex missing, or qc_corr_to_median < 0.90 (low expression-array quality). Result: 11 patients, excluded from the main analysis.<br>Silver: diabetes missing, but otherwise good. Result: 88 patients, kept in the main analysis with "not recorded" as its own diabetes level.<br>Gold: everything else. Result: 380 patients.<br><br>Main analysis: Gold + Silver<br>Sensitivity analysis 1: Gold only - to justify that absence of diabetes diagnosis at admission doesn't link to outcome and can be included in the model<br><br>Sensitivity analysis 2: all tiers - to justify dropping low-quality records for noise but not as inconvenient patients that distort expected outcome results | Dropping Silver tier from main analysis | Dropping Silver would remove 88 patients from analysis with no evidence that this will improve modelling results (has any effect on outcome prediction) | Tetiana |

## Still to decide

- Step 9: Split and what stays together
- Step 9: Gene selection and models
- Step 10: Sensitivity check
- Step 11: Rule for "no clear gain"
