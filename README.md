# eggd_pytmb_config

Controlled pyTMB annotation (dbConfig) config files for the [eggd_pyTMB](https://github.com/eastgenomics/eggd_pyTMB) DNAnexus app, passed to it as the `annotation_yaml` input.

## What is in the config?

[pyTMB](https://github.com/bioinfo-pf-curie/TMB) decides whether a variant counts towards tumour mutational burden from its VEP consequence terms. The config lists which terms are:

- `isCoding` / `isNonCoding`: used by `--filterNonCoding`. A variant is removed if one of its terms is non-coding and none is coding.
- `isSynonymous` / `isNonSynonymous`: used by `--filterSyn`. A variant is removed if one of its terms is synonymous and none is non-synonymous.
- `isSplicing`: used by `--filterSplice`. A variant with any of these terms is removed.

It also names the population allele frequency fields used by `--filterPolym` (`polymDb: gnomad`: `gnomADe_AF`, `gnomADg_AF`).

Terms are matched exactly, including case. Every consequence term that VEP 115 can assign is in `isCoding` or `isNonCoding`; a term in neither would not be removed by the non-coding filter.

`tag: ""` is required by eggd_pyTMB >= 2.0.0, which splits the VEP `CSQ` field into separate INFO tags with `bcftools +split-vep` before running pyTMB.

## Files

| File | For | Notes |
|---|---|---|
| `pyTMB_vep_config_v1.0.0.yaml` | eggd_pyTMB >= 2.0.0, VEP 115 | First controlled version |

## Usage

```
dx run eggd_pyTMB -iannotation_yaml=<project>:<file ID of pyTMB_vep_config_v1.0.0.yaml> ...
```

Use the copy in the assay's reference project (DNAnexus file ID recorded on the file's Documentation Vault page), not a local copy.
