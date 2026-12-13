# Exeter 11671 · EXE and Guernsey

[Illumina and Krona table](illumina.tsv) · [Nanopore summary](nanopore.tsv) · [Deposit crosswalk](deposit_links.tsv)

## Linking facility records to deposits

All 13 X0052 sample labels recur in the P0183 PAY52038 NanoPlot summary. Matching complete labels after removing punctuation, underscores and spaces gives seven matches in the [Vibrio inventory](../genome_submissions.tsv) and five in the [separate Pseudomonas and Ectopseudomonas records](../RELATED_PSEUDOMONAS_DEPOSITS.md). Guernsey is included by name without inferring a sampling location. EXE_22_2024_B has no match in either list. This does not establish whether it was deposited elsewhere.

The crosswalk preserves leading zeroes and replicate suffixes. It connects labels to BioSamples and WGS projects without asserting which reads entered an assembly. No accession or release status has been changed.

Nanopore read N50 spans 2,888–17,439 bp. For example, EXE_02_2024_3B1 and 3B2 have distinct reported yields of 149 and 357 Mb. Keep these records separate.

## Reading the tables

The Illumina table joins the facility sequencing QC HTML and corresponding Krona HTML by full sample ID within each run. Per-mate duplication, GC, average length and sequence counts come from raw R1_001 and R2_001 rows in MultiQC General Statistics. Where available, sample fastp rows give the percentage of bases at Q30 or higher after filtering and the percentage of reads passing filters. Values retain display precision. Blank cells indicate unavailable fields.

Krona columns are the Root and “No hits” counts in dataset order. The denominator is the number screened, which can differ between reports. A no-hit count does not measure contamination or identify an organism.

NanoPlot columns use fields 1–4, 6, 8, 10 and 11 of the project 11671 P0183 summary CSV. Its header repeats a quality field and omits trailing columns. Both ambiguous quality columns are omitted. The last two values report the percentage of reads above Q10 and their yield in megabases.
