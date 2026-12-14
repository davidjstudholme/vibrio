# Environmental and comparative genomics of *Vibrio* from the Teign Estuary

Computational research records associated with a study of estuarine bacterial diversity in Devon, southwest England.

[Exeter 11671 · EXE and Guernsey](exeter-11671/README.md) links sequencing QC to 12 BioSamples across two projects and identifies one unmatched label.

## Associated preprint

Boote, H., Coyle, N., Forde, A., Alexa, I., Burchell, M., Reynolds, S., Studholme, D. J. and Wagley, S. (2026). **Environmental Drivers and Distribution of Pathogenic *Vibrio* Species in the Teign Estuary, UK.** bioRxiv, version 1, posted 1 July 2026. [doi:10.64898/2026.06.30.735665](https://doi.org/10.64898/2026.06.30.735665).

The study involves the University of Exeter, Cefas and Friends of River Teign. The preprint is available under CC BY 4.0; this does not establish a licence for every file in this repository.

## Study overview

The study examined 91 environmental samples collected during 2023–2025, including water, sediment, shellfish and seaweed (Table 1). Whole-genome sequencing was performed on 53 presumptive *Vibrio* isolates, including a historical clinical comparator from Guernsey. Sequencing reads are associated with [NCBI BioProject PRJNA1453982](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1453982).

The preprint documents seasonal environmental variation, diversity of the local *Vibrio* community, the importance of genomic species identification and the relationship between computational annotations and experimental observations. In particular, biochemical identification alone did not reliably distinguish *V. alginolyticus* and *V. diabolicus*.

## Repository guide

| Directory | Scope |
| --- | --- |
| [01_PhaME](01_PhaME/) | Comparative genome records and configurations cited in the preprint |
| [07_cholerae](07_cholerae/) | Species-specific comparative records |
| [10_unicycler](10_unicycler/) | Historical assembly records |
| [12_hybracter](12_hybracter/) | Assembly batches, including an input manifest explicitly cited in the preprint |
| [14_mlst](14_mlst/) | Sequence typing records |
| [15_amrfinderplus](15_amrfinderplus/) | Computational annotation records |
| [16_taxonomy_check](16_taxonomy_check/) | Genome-based taxonomic review |

See [PREPRINT_GUIDE.md](PREPRINT_GUIDE.md) for manuscript-to-repository navigation, reported software versions and limits on correspondence.

## Status and interpretation

Version 1 describes the original study; this repository may contain later analyses. The presence of a file does not establish that it generated a particular published figure. Preserve assembly versions, sample identifiers and software provenance. Computational annotations do not independently establish phenotypes, and environmental detection does not establish individual infection risk.

Cite the preprint and identify the repository commit used. This repository is not the complete experimental record.

## Related resources

- [Bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes): separate assembly provenance resource.
- [NCBI Assembly](https://www.ncbi.nlm.nih.gov/assembly/)
- [LPSN](https://lpsn.dsmz.de/)

## Genome deposits

See [genome submission provenance](GENOME_SUBMISSIONS.md) and the [machine-readable inventory](genome_submissions.tsv) for the 29 Vibrio records reported in GenBank correspondence. [Related Pseudomonas and Ectopseudomonas deposits](RELATED_PSEUDOMONAS_DEPOSITS.md) are documented separately.

---

[David J. Studholme](https://github.com/davidjstudholme) · [Research catalogue](https://github.com/davidjstudholme/davidjstudholme/blob/main/RESEARCH_CATALOGUE.md)
