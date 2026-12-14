# Raw exports — 2026-12-14

Unmodified exports retrieved by the author. Do not edit; supersede by
adding a new dated directory.

| File | Source | Query |
|---|---|---|
| `sra_runinfo_20261214.csv` | NCBI SRA | Q2, Send to → File → RunInfo |
| `ena_samples_20261214.tsv` | ENA Portal | sample-level search, tax_id 410658, country Kazakhstan; fields: sample_accession, sample_description, tax_id, country |
| `advsearch_bacdive_2026-12-14.csv` | BacDive | advanced search, Country contains Kazakhstan, predictions excluded |

## Notes

**BacDive export.** The file carries a header notice that the number of
entries per field is limited to 10 for the overview, with the full record
available through the API or the "Download selection" menu. This caps
multi-valued fields such as collection numbers, not the number of records;
all 18 matching strains are present. Exported fields are designation,
strain number, type-strain flag, species and country — isolation source is
not included, which is why each record was additionally opened
individually (see `gap-analysis.md` §4).

**ENA export.** Contains duplicate accession rows, an artefact of Portal
API pagination. Deduplicate by `sample_accession` before counting.

**Terms of use.** Each export remains subject to the terms of its
originating repository. BacDive-derived figures should be accompanied by
a citation to the BacDive database (doi:10.1093/nar/gkae959).
