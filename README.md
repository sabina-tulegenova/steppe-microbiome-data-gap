# Soil microbiome data coverage of Kazakhstan: a dated snapshot

A reproducible audit of public repository holdings for soil microbiomes of
Kazakhstan, with emphasis on North Kazakhstan Region.

| | |
|---|---|
| **Snapshot date** | 2026-12-14 |
| **Author** | Sabina Tulegenova, M. Kozybayev North Kazakhstan University |
| **DOI** | [10.5281/zenodo.25190960](https://doi.org/10.5281/zenodo.25190960) |
| **DOI** | 10.5281/zenodo.25190960 |
| **License** | CC BY 4.0 |

## Rationale

Kazakhstan is the ninth-largest country by land area and a major wheat
exporter. Its steppe and dry-steppe soils underpin regional food production
and are subject to drought and salinization. This audit establishes the
baseline of what is publicly available before primary data collection — and,
equally, what is not.

## Key findings

**1. Bacterial 16S amplicon data from Kazakh soils exist.**
PRJNA1366808 (Lanzhou University, registered 2025-11-20) comprises 33
BioSamples with paired 16S and ITS libraries (66 SRA experiments, 3 Gbases)
along a 43.6–54.3 °N transect. Three points fall within North Kazakhstan
Region, the northernmost at 54.347 °N — approximately 60 km from Petropavl.
Sampling density is on the order of three points per oblast.

**2. Metadata completeness is the principal constraint.**
In PRJNA1366808 the collection date is recorded as `missing`, isolation
source as `soil` without qualification, and no depth, horizon, soil type or
land-use attributes are present; the generic *Metagenome or environmental
v1.0* package is used rather than MIxS/MIMARKS. Community composition
therefore cannot be linked to season, horizon or agroecosystem.

**3. Agroecological shotgun projects resolve to a single coordinate.**
PRJNA1333381 (n=9, grant AP23487280) and PRJNA1436766 (n=48, 306 Gbases),
both submitted by National Laboratory Astana, map to 51.10 °N 71.26 °E in
Akmola Region. The former reports depth and elevation as *not applicable*
and nine consecutive single-day collection dates in January, when soils in
northern Kazakhstan are frozen.

**4. Curated resources hold no Kazakh soil data.**
MGnify contains two samples with `geo_loc_name = Kazakhstan`; both are
assigned to biome `root:Engineered:Wastewater` with null values for
environment biome, feature and material.

**5. Public strain deposits are few and thematically narrow.**
BacDive lists 18 strains with Country = KAZ out of 102,187 entries (0.018%):
myxobacteria, five *Streptomyces* isolates and other actinomycetes, two
*Ensifer meliloti* isolates, and industrially relevant extremophiles. No
strain in any resource searched is characterized for plant-growth-promoting
traits, drought tolerance or salinity tolerance, and none is documented as
originating from North Kazakhstan Region.

**6. The Eurasian steppe belt is represented at both extremes but not at its
centre.** Inner Mongolia returns 13,074 records and Mongolia 20,450;
chernozem-associated soils 2,779. The central Kazakh sector is covered by a
single reconnaissance transect.

## Resources searched

| Resource | Coverage | Note |
|---|---|---|
| NCBI SRA | complete | 7 queries; 743 runs resolved to 17 BioProjects |
| MGnify | complete | 2 samples |
| `ena_samples_20261214.tsv` | ENA Portal | sample-level search, tax_id 410658, country Kazakhstan; fields: sample_accession, sample_description, tax_id, country |
| BacDive | complete for `Country` | isolation source not among exported fields |
| CNCB-NGDC (GSA) | incomplete | keyword filtering did not apply |
| VKM, ATCC, JCM, CGMCC, GCM | not searched | — |

## Contents

- `gap-analysis.md` — full report: search strategy, screening criteria,
  project-level classification, findings and limitations
- `queries/queries_20261214.md` — every query string, reproducible
- `data/snapshots/20261214/` — raw exports, unmodified

## Scope and interpretation

Deposition in international culture collections is voluntary and incurs
cost; absence of deposits does not establish absence of isolates held in
institutional or national collections. Habitat assignments for BacDive
strains are inferred from taxonomy and are not documented in the export.
Assignment of coordinates to administrative regions is the author's
geographic interpretation; the source metadata state only "Kazakhstan".

Repository contents grow continuously. Figures are expected to diverge from
this snapshot over time, which is why the snapshot is dated.

## Citation

See `CITATION.cff`. When citing BacDive-derived figures, please also cite
the BacDive database (doi:10.1093/nar/gkae959).

## License

Text and data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Third-party exports in `data/` remain subject to the terms of their
originating repositories.
