# Taxonomic review records

[Repository overview and preprint citation](../README.md)

The preprint highlights the value of genome-based identification where conventional identification is ambiguous. This directory preserves related taxonomic review records; its exact relationship to the manuscript remains to be reconciled.

## Provenance and interpretation

Preserve original sample identifiers, assembly versions and software provenance when reusing records. Names in filenames may be provisional. The retained records do not necessarily constitute a complete or independently validated analysis.

## Associated study

Boote et al. (2026), Environmental Drivers and Distribution of Pathogenic *Vibrio* Species in the Teign Estuary, UK. [bioRxiv version 1](https://doi.org/10.64898/2026.06.30.735665).

## Manuscript correspondence

The preprint discusses discrepancies between biochemical identification and genome-based classification and reports ongoing inconsistencies in public database labels. The Methods (p. 35) describe TYGS and FastANI 1.33 for species identification. This directory is related to that taxonomic research, but its exact analysis date and relationship to the preprint snapshot have not been verified.

See [the preprint guide](../PREPRINT_GUIDE.md).

## Recorded procedure

The recorded procedure obtains NCBI assembly metadata in JSON Lines format and uses jq to tabulate the database-reported best ANI matches and taxonomic status fields for the three named taxa. This is an audit of reported metadata, not a newly calculated ANI analysis.

Source: [commands.sh](commands.sh). The commands have not been rerun or independently validated for this documentation.
