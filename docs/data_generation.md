## STEP 7. How were the data made, and how would you make them? 
| Field | GSE65682 (main) | GSE272769 (external check) | GSE185263 (external check) |
|---|---|---|---|
| Platform type | microarray (probes) | microarray (probes) | RNA-seq (counts) |
| Platform name (GPL / sequencer) | GPL13667 [HG-U219] Affymetrix Human Genome U219 Array | GPL17692 [HuGene-2_1-st] Affymetrix Human Gene 2.1 ST Array [transcript (gene) version] | GPL16791 Illumina HiSeq 2500 (Homo sapiens) |
| Material and when taken (relative to admission) | PAXgene blood RNA was isolated at intensive-care unit (ICU) admission and throughout ICU length-of-stay | whole blood RNA samples collected within 24 hours of admission to the ICU | Whole blood RNA-seq and clinical data. Not stated when the material was taken |
| Depth: probes or reads | 24,646 probes | 53,617 probes | reads counted per sample (4 samples under 2 million) |
| Outcome definition | death within 28 days | death within 30 days | death in hospital |
| Time window / time zero | 28-days time-window; ICU admission | 30-days; ICU admission | Not stated |
| Rows in package / analysis patients | 802 / 479 (114 deaths) | 161 / 161 (60 deaths) | 392 / 345 (52 deaths) |
| Files used | clinical 802 rows; expression 802 × 1,500 genes; probe table; gene list; batch table | clinical 161; expression 161 × 1,500; probe table; gene list | clinical 392; raw counts and log2-CPM 392 × 1,500; gene list; site table |
| What the record does NOT state | | | Time window and time zero |

## Questions
1. What did the authors do to the GSE65682 values before deposit (GEO processing text)?
Raw data scans (.CEL files) were read into the R language and environment for statistical computing (version 2.15.1; R Foundation for Statistical Computing, Vienna, Austria; http://www.R-project.org/). Pre-processing and quality control was performed by using the Affy package version 1.36.1. Array data were background corrected by Robust Multi-array Average, quantiles-normalized and summarized by medianpolish using the expresso function. The resultant 49,386 probe intensities were filtered by means of a 0.5 variance cutoff using the genefilter method to recover 24,646 expressed probes. The occurrence of non-experimental chip effects was evaluated by means of the Surrogate Variable Analysis (R package version 3.4.0) and corrected by the empirical Bayes method ComBat.		
2. What can a microarray not measure that RNA-seq can?
Microarray can only detect transcripts that have a probe on the chip. The used signal is a fluorescence intensity, so it saturates at the top and is noisy near the background at the bottom. With microarrays we can’t detect new or unannotated transcripts, splice variants, or sequence variants. 751 of our GSE65682 probes read more than one gene (cross-hybridization), and the package kept the first symbol. 
3. What can RNA-seq not measure that a microarray can?
RNA-seq technique can see what is sequenced, including unannotated and low-abundance transcripts, with a wider dynamic range. Also the RNA-seq data can’t be compared between samples as raw counts: library size varies 30-fold here (1.1–35.6 M reads). Another problem with the whole-blood samples is that libraries can be filled by globin reads unless globin is removed. The main text we read does not say whether globin was depleted. 

## If we made new data: our decisions and reasons

# Platform. 
Decision: RNA-seq on whole blood in PAXgene tubes, one platform and one protocol for every sample.
Resons: We would be able to see genes without the porbe on a chip. Using one platform in a new study removes the platform difference. The cost of this change is that we would need to add a normalization step

# Reads per sample / depth
Decision: About 25 million reads per sample (paired-end), plus ERCC spike-in RNA. If a sample has fewer than 10 million reads, we sequence it again.
Reasons: In GSE185263 the reads per sample range from 1.1 M to 35.6 M. The middle value is 8 M, and 4 samples have fewer than 2 M. When some samples have so few reads, their gene counts are noisy. If the middle sample has about 25 M reads, almost every sample stays far above the 10 M minimum. 

# Remove globin and ribosomal RNA?
Decision: Yes to both.
Reasons: In whole blood, globin transcripts from red cells can fill a large part of a library. Ribosomal RNA is the large majority of total RNA, so without depletion most reads would carry no information on genes.

# Randomise samples across plates/dates how?
Decision: Yes. Each sample gets a plate and a well by a random number from a recorded seed, in blocks stratified by site and by enrolment month, so no plate holds one site or one period. Every plate carries the same reference sample (one pooled RNA) and one repeated patient sample, to measure plate-to-plate drift.
Reasons: Randomization can help to get rid of batch effects. 

# Which dates, plates, wells are recorded?
Decision: Blood draw date and time, and time since ICU admission; RNA extraction date, operator, kit lot, RNA integrity number; Library preparation date, plate, well, kit lot; Sequencing run, flow cell, lane, sequencing date; Reads counted, mapping rate; Site, patient ID; time in the freezer before RNA extraction
Reasons: This way we can see the batch grouping, know if the samples come from one person. Also some things, like time spent in a freezer can add some covariance

# When are model and gene list frozen (before outcomes)?
Decision: We would lock our choices in three steps. Each step gets a date and a tag in the repository. After the third step nothing changes and any other change should be marked as a new version. 
1. Before the first sample is sequenced: the analysis plan, the quality rule and the minimum-reads rule.
2. Before the validation samples are sequenced: the type of model, the way genes are picked (inside the training part only) and the cut-offs.
3. Before anyone sees the validation outcomes: the final model and the final gene list.
Reasons: Leakage makes results look better than they are. Freezing early makes cheating impossible, not just unlikely.A date on each step lets a reviewer check our work and simplifies the analysis of our data by others. They can see that the rules were fixed before the result, the same idea as the dated quality rule.


