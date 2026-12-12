# Guide to the Teign Estuary preprint

[Repository overview](README.md) · [Preprint version 1](https://doi.org/10.64898/2026.06.30.735665) · [BioProject PRJNA1453982](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1453982)

This guide is based on the full 55-page preprint posted 1 July 2026. Page numbers refer to version 1. It distinguishes manuscript statements from the current repository inventory.

## Study design and scientific context

The manuscript reports environmental sampling across 2023–2025, with 91 samples and whole-genome sequencing of 53 presumptive *Vibrio* isolates, including a historical Guernsey comparator. Table 1 (page 10) summarises the environmental samples. Figure 1 documents temperature observations; Figures 2–3 describe environmental enumeration and seasonal patterns. Figure 4 (page 14) presents genomic classification and diversity. Figure 5 and Table 2 address experimental observations and genomic annotations. These experimental datasets are not claimed to be reproduced in this repository.

## Manuscript-to-repository navigation

| Manuscript section | Repository record | Relationship |
| --- | --- | --- |
| Genome assembly, pp. 34–35 | [Unicycler records](10_unicycler/) | Method described; exact assembly-to-manuscript mapping pending |
| Genome assembly, p. 35 | [Hybracter batch manifest](12_hybracter/P0213_250813_11813/02_hybracter/hybracter.input.csv) | Explicitly cited in manuscript |
| Genus-wide phylogenomics, pp. 35–36; Fig. 4 | [PhaME configurations](01_PhaME/05_phame/) | Explicitly cited directory |
| Sequence typing, p. 35; Fig. 4C | [MLST results](14_mlst/mlst_results.tsv) | Relevant retained table; exact figure input not verified |
| Genomic annotations, p. 36; Table 2 | [Annotation records](15_amrfinderplus/) | Related results; exact table derivation not verified |
| Genome-based species identification, p. 35 | [Taxonomic review](16_taxonomy_check/) | Related research; snapshot correspondence not verified |

## Reported software

The following versions are transcribed from the preprint Methods (pp. 34–36). They describe the manuscript, not necessarily every later run in GitHub.

| Software | Version |
| --- | --- |
| Trim Galore | 0.6.10 |
| Filtlong | 0.2.1 |
| Unicycler | 0.5.1 |
| Hybracter | 0.11.2 |
| QUAST | 5.0.2 |
| CheckM | 1.2.4 |
| Sylph | 2.3 |
| FastANI | 1.33 |
| MLST | 2.33.1 |
| PhaME | 1.0.3 |
| FastTree | 2 |
| NCBI Datasets | 18.28.0 |
| MashTree | 1.4.6 |
| Mash | 2.3 |
| Microreact | 293 |
| R | 4.4.3 |
| AMRFinderPlus | 4.2.7 |

The manuscript additionally reports TYGS for species identification and NCBI PGAP annotation following submission. Supplementary Table S4 records sequencing methods for individual isolates.

## Reconciliation still outstanding

- Establish an exact versioned assembly manifest for the manuscript cohort.
- Distinguish later repository analyses from the version 1 analysis snapshot.
- Verify the precise source files used for each manuscript figure and table.

No analytical results or accession inventories were changed in preparing this guide.

## Submission reconciliation update

See [genome submission provenance](GENOME_SUBMISSIONS.md) for a partial correspondence-derived inventory of 29 records. Exact manuscript-to-assembly reconciliation remains outstanding.
